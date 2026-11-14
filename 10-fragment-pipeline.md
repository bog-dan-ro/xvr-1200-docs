# 10. Cougar fragment pipeline: depth, stencil, blend, logic op, stipple, scissor, MSAA, accumulation, fast clear

This chapter documents the per-fragment state of the Cougar rasterizer/fragment
chip pair: which register holds each piece of OpenGL fragment state, what the
bit fields are, how the registers are transported to the device, and what the
hardware actually does with them where that had to be measured rather than read
out of a vendor binary. It also covers the operations that are not per-fragment
state but are executed by the same unit and programmed through the same
registers — clears, the hardware tag ("fast") clear, the accumulation-buffer
operations and the four-sample multisample path.

It depends on [§2](02-register-map.md) for the whole register map and the
register-BAR layout, on [§8](08-command-stream.md) for command-stream framing
and DMA submission, and on [§9](09-geometry-engine.md) for the geometry engine,
which owns the enable bits that gate several of the units described here.
Texture sampling and the texture environment are [§11](11-textures.md); render
targets, double buffering and presentation are
[§12](12-buffers-and-presentation.md).

## 10.1 Scope: what the fragment stage owns

The device has two Cougar chips, each rasterizing and shading half the pixels,
plus one Tomcat geometry engine that runs microcode
([§7](07-tomcat-microcode.md)). The split of responsibility for what OpenGL
calls "per-fragment operations" is not clean, and getting it wrong is the most
common way to program this hardware incorrectly:

| Function | Where the parameters live | Where the ENABLE lives |
|---|---|---|
| Depth test / depth write | `CG_ADTSTCTRL` | geometry mode bit 25 |
| Alpha test | `CG_ADTSTCTRL` | geometry mode bit 23 |
| Stencil test + ops | `CG_STENCTRL`, `CG_STEN` | geometry mode bit 24 |
| Blending | `CG_BLNDCTRL`, `CG_BLNDCNSTCLR` | geometry mode bits 26-27 |
| Colour logic operation | `CG_DLCTRL` | none — the register itself |
| Colour write mask | `CG_IMGWRTMASK` | none — the register itself |
| Scissor | `CG_SCISSORLOW`, `CG_SCISSORHIGH` | geometry mode bit 20 |
| Polygon stipple | `CG_PLYGNCTRL` + bulk mask | `CG_PLYGNCTRL` bit 30 |
| Polygon offset | `CG_PLYGNCTRL` + `CG_DEPTHFACTOR`, `0x208e` | `CG_PLYGNCTRL` bit 23 |
| Polygon smoothing | `CG_PLYGNCTRL` | bits 31 and 28 together |
| Point / line raster | `CG_PTCTRL`, `CG_LNCTRL`, `CG_LNSTPAT`, `CG_LNSMTHFILTER` | none |
| Multisample operations | `CG_MSCTRL` | `CG_MSCTRL` bit 1 |
| Fog colour and ramp | `CG_FOGCTRL` + bulk table | geometry mode bit 19 |
| Fast clear | `CG_FASTCLREN` … `CG_FASTCLRSTEN` | `CG_FASTCLREN` |

Two of those columns are the same word for many units: the *geometry mode*
register `CG_GCR` (§10.4) is a single 32-bit word that several independent
producers OR their own bit into, and a matching Tomcat *vertex mode* word tells
the geometry engine which components a vertex must carry for the fragment stage
to have anything to work with. Any driver that emits one of these words must
recompose the whole value, because whichever producer writes last wins
**[VENDOR]** (`drm-wildcat/wildcat_3d_client.h`,
`wc3c_geometry_mode_stencil()` and `wc3c_vertex_mode_units()`; the vendor
composes the vertex mode in one place, `__TC3ValidateFunctions@00139acc` in the
RHEL3 client GL library).

## 10.2 The register-load transport

### 10.2.1 The four bank windows and the load word

Cougar registers are loaded from the command stream by four bank opcodes, each
a window of exactly 24 consecutive registers **[VENDOR]**
(`drm-wildcat/wildcat_cougar_regs.h`):

| Opcode | Vendor name | Window |
|---|---|---|
| `0x61` | LoadRasterizationRegisters | `0x2080`-`0x2097` |
| `0x62` | LoadTextureRegisters | `0x2098`-`0x20af` |
| `0x63` | LoadFragmentRegisters | `0x20b0`-`0x20c7` |
| `0x64` | LoadFragmentSystemRegisters | `0x20c8`-`0x20df` |

The command word is `opcode << 24 | bitmask`, where bit *n* of the mask selects
the register at `base + n`. The payload is `popcount(mask)` words following the
header **in ascending register order**, so one header can load a scattered set
in one go:

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_LOAD(op, off) \
	(WC_CG_OPCODE(op) | (1u << ((unsigned int)(off) - WC_CG_BANK_##op##_BASE)))

#define WC_CG_LOAD_RANGE(op, first, last) \
	(WC_CG_OPCODE(op) | \
	 ((2u << ((unsigned int)(last) - WC_CG_BANK_##op##_BASE)) - \
	  (1u << ((unsigned int)(first) - WC_CG_BANK_##op##_BASE))))
```

The bank-to-offset map is **derived**, not read from any table: no vendor binary
prints a bank word next to a register name **[INFERRED]**. What makes it safe to
rely on is that every bank word the reference driver emits is asserted at build
time against its decode through the formula, and each of those words has an
independently proved payload meaning — a wrong window base would break a
compile rather than a board (`WC_CG_CONFIRMATIONS`, the `static_assert` block at
the end of `wildcat_cougar_regs.h`).

A register's byte offset in the register BAR is `word index × 4`; the Cougar
block begins at word `0x2010` = byte `0x8040`. So `CG_ADTSTCTRL` (`0x20b7`) is
byte `0x82dc` and `CG_FASTCLREN` (`0x20d6`) is byte `0x8358`. **Reading an
undocumented offset in that BAR is not benign on this hardware** — a stray read
loop produced a fatal deferred bus error, and there is no MMIO fault recovery
**[HW]**; see [§3](03-probe-init-and-safety.md). Restrict live reads to
offsets a vendor dump already reads.

### 10.2.2 The PassThrough envelope

While the geometry microcode is loaded, a bare Cougar register load in the
command stream is parsed by the Tomcat engine as one of *its* commands and
stalls the request FIFO **[HW]** — observed as a submission that never reports
finished, with the engine wedged afterwards. Every Cougar record must therefore
travel inside the vendor's PassThrough envelope:

```
0x5b000002   PassToken 2      (WC_CG_ENVELOPE_OPEN_TOKEN)
0x5a000000   PassThrough 0    (WC_CG_ENVELOPE_OPEN)
   ... Cougar records ...
0x5a000001   PassThrough 1    (WC_CG_ENVELOPE_CLOSE)
0x5b000001   PassToken 1      (WC_CG_ENVELOPE_CLOSE_TOKEN)
```

**[VENDOR]** — `__C3ValidateSystem@00102964` in the RHEL3 client GL library
opens and closes every Cougar register frame this way.

### 10.2.3 The shape of a state frame

Every fragment-state frame in the reference driver has the same skeleton: a
packet header carrying the body word count, the envelope open pair, a `Wait`
(`0x53000000`), a `SetPipelineRouting` word, the register loads, then a 2-word
packet header, envelope close and close token. `wc3c_emit_fragment_state()` in
`drm-wildcat/wildcat_3d_client.h` is the reference emitter and the kernel
validator in `drm-wildcat/wildcat_main.c` accepts exactly that shape.

The routing word is **shared state**: `0x54ff00ff` broadcasts to both Cougars
and `0x540800ff` is the word a two-texture-unit stream uses. A later frame that
re-broadcasts undoes routing an earlier frame established — measured, unit 0
samples correctly and unit 1 contributes nothing **[HW]**
(`wc3c_route_word()`). Every block emitted while the second unit is live must
carry the same routing word.

A draw ends with a flush trailer that writes the unnamed register `0x20c7`:

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_flush_trailer() */
wc3c_put(s, WC_CG_PACKET_HEADER(6));
wc3c_put(s, WC_CG_ENVELOPE_OPEN_TOKEN);
wc3c_put(s, WC_CG_ENVELOPE_OPEN);
wc3c_put(s, WC_CG_LOAD(0x63, 0x20c7));	/* 0x63800000 */
wc3c_put(s, 0x00000000);
wc3c_put(s, WC_CG_ENVELOPE_CLOSE);
wc3c_put(s, WC_CG_ENVELOPE_CLOSE_TOKEN);
```

Both vendor drivers emit `0x63800000` at the end of a state block — it is the
shared Solaris/RHEL3 fragment flush-and-idle trailer, transcribed as
`wc3c_emit_flush_trailer()` **[VENDOR]**; the register has no name in either
dump, so it stays numeric.

## 10.3 The fragment register file and its reset image

### 10.3.1 Bank 0x63 — LoadFragmentRegisters

| Offset | Byte | Name | Role |
|---|---|---|---|
| `0x20b0` | `0x82c0` | `CG_TXTENV` | texture environment ([§11](11-textures.md)) |
| `0x20b1` | `0x82c4` | `CG_TXTENVBLNDCLR` | single-unit environment colour, not driven (§10.20) |
| `0x20b2` | `0x82c8` | `CG_FOGCTRL` | fog colour (§10.19, [§9](09-geometry-engine.md)) |
| `0x20b3` | `0x82cc` | `CG_SCISSORLOW` | scissor minimum corner (§10.11) |
| `0x20b4` | `0x82d0` | `CG_SCISSORHIGH` | scissor maximum corner |
| `0x20b5` | `0x82d4` | `CG_CLRTST1CTRL` | 2D colour key (§10.20) |
| `0x20b6` | `0x82d8` | `CG_CLRTST2CTRL` | unknown, no producer (§10.20) |
| `0x20b7` | `0x82dc` | `CG_ADTSTCTRL` | alpha + depth test control (§10.5, §10.6) |
| `0x20b8` | `0x82e0` | `CG_STENCTRL` | stencil test and operations (§10.7) |
| `0x20b9` | `0x82e4` | `CG_STEN` | stencil write mask + clear value |
| `0x20ba` | `0x82e8` | `CG_BLNDCTRL` | blend equation + four factor selectors (§10.8) |
| `0x20bb` | `0x82ec` | `CG_BLNDCNSTCLR` | blend constant colour |
| `0x20bc` | `0x82f0` | `CG_BLNDREF` | no producer in any binary (§10.20) |
| `0x20bd` | `0x82f4` | `CG_BLNDMASK` | no producer in any binary (§10.20) |
| `0x20be` | `0x82f8` | `CG_DLCTRL` | ternary ROP selectors (§10.10) |
| `0x20bf` | `0x82fc` | `CG_IMGWRTMASK` | per-component byte write mask (§10.9) |
| `0x20c0` | `0x8300` | `CG_MSCTRL` | multisample control (§10.15) |
| `0x20c7` | `0x831c` | (unnamed) | the flush trailer (§10.2.3) |

`0x20c1`-`0x20c6` are holes: no vendor dump names them, the reference driver
writes none of them, and no vendor producer has been identified for any of the
six. (The register audit of §10.20.1 reports `0x20c2`, `0x20c3` and `0x20c5` as
driven; the only word it decodes onto them, `0x63adc42b`, is an entry of the
multisample jitter-offset table in `drm-wildcat/wildcat_dma.c` — a payload word,
not a bank load.)

### 10.3.2 Bank 0x61 registers used by the fragment stage

| Offset | Byte | Name | Role |
|---|---|---|---|
| `0x2080` | `0x8200` | `CG_GCR` | geometry mode — the enable word (§10.4) |
| `0x2083` | `0x820c` | `CG_PTCTRL` | point raster mode (§10.14) |
| `0x2084` | `0x8210` | `CG_LNCTRL` | line raster mode |
| `0x2085` | `0x8214` | `CG_LNSTPAT` | 16-bit line stipple pattern |
| `0x2086` | `0x8218` | `CG_LNSMTHFILTER` | antialiased-line coverage filter |
| `0x2087` | `0x821c` | `CG_PLYGNCTRL` | polygon raster mode: stipple + offset (§10.12) |
| `0x208c` | `0x8230` | `CG_DEPTH` | constant depth used by a clear/fill |
| `0x208d` | `0x8234` | `CG_DEPTHFACTOR` | polygon-offset factor (§10.13) |
| `0x208e` | `0x8238` | (unnamed) | polygon-offset units |
| `0x2093` | `0x824c` | `CG_FOGCLR` / `CG_PCI_FG_COLOR` | the 2D **foreground** colour |

`0x2093` is a **mislabel in the vendor register dump** **[VENDOR]**: the name
table calls it `CG_FOGCLR`, but the working fog path sends the fog colour to
`CG_FOGCTRL` through `0x63000004` and never emits a bank-0x61 bit 19 at all,
while the 2D solid fill loads `0x2093` with a foreground colour and renders
correctly. The DDX long-name table calls it `CG_PCI_FG_COLOR`. The verbatim
name is kept because that is what the dump prints; treat the register as the
foreground colour.

### 10.3.3 Bank 0x64 registers used by the fragment stage

| Offset | Byte | Name | Role |
|---|---|---|---|
| `0x20c8` | `0x8320` | `CG_WNDORG` | window origin / extent |
| `0x20c9` | `0x8324` | `CG_DSKTPCLPCTRL` | desktop-clip enable mask |
| `0x20d0` | `0x8340` | `CG_MSKCTRL` | mask control |
| `0x20d1` | `0x8344` | `CG_PLSCTRL` | framebuffer / plane-set mode (§10.9) |
| `0x20d2` | `0x8348` | `CG_ACCUMBUFBASE` | accumulation surface pitch/base (§10.18) |
| `0x20d4` | `0x8350` | `CG_MSBUFRDBASE` | multisample store read base (§10.15) |
| `0x20d5` | `0x8354` | `CG_MSBUFWRTBASE` | multisample store write base |
| `0x20d6` | `0x8358` | `CG_FASTCLREN` | fast-clear enable (§10.17) |
| `0x20d7` | `0x835c` | `CG_FASTCLRIMGEN` | fast-clear colour write mask |
| `0x20d8` | `0x8360` | `CG_FASTCLRIMG` | fast-clear colour |
| `0x20d9` | `0x8364` | `CG_FASTCLRDEPTH` | fast-clear depth |
| `0x20da` | `0x8368` | `CG_FASTCLRSTEN` | fast-clear stencil |

### 10.3.4 The reset image

The kernel's first-use image (`wc3d_system_state[]` in
`drm-wildcat/wildcat_3d_bootstrap.h`) is a captured vendor state frame replayed
verbatim: three large bank loads — `0x617fffff` (23 of the 24 bank-0x61
registers), `0x6400f3ff` (14 of 24 in bank 0x64) and `0x6301fffc` (15 of 24 in
bank 0x63), none of them a complete 24-register window — then the four bulk
table loads (§10.19) and a tail: the three `0x6d` texture-stage records, a
routing/load-routing pair, two `0x64080c00` groups, a `0x6227ffff` texture group
and a trailing `0x7e000000`. Decoding it
through the bank formula gives the hardware's reset values for the fragment
registers **[INFERRED]** — the decode is confirmed independently in two places,
by the accumulation builder's own index-to-register table
(`WC3D_ACCUM_*_NORMAL`) and by the stencil field map reproducing the OpenGL
default (§10.7.1).

| Register | Reset value | Note |
|---|---|---|
| `CG_GCR` | `0x80201000` | the geometry-mode base, every feature off |
| `CG_PTCTRL` | `0x00000000` | point size 1 (the register holds size − 1) |
| `CG_LNCTRL` | `0x00000f00` | |
| `CG_LNSTPAT` | `0xffffffff` | |
| `CG_LNSMTHFILTER` | `0x00000000` | the unconfigured vendor AA-line quality |
| `CG_PLYGNCTRL` | `0x050ffc00` | index masks 31/31, stipple **disabled** |
| `CG_ZOOMX`, `CG_ZOOMY` | `0x00080000` | 1.0 in signed 12.19 |
| `CG_DEPTH` | `0x7fffffff` | |
| `0x2093` | `0xffffffff` | 2D foreground |
| `CG_BGCLR` | `0xff000000` | |
| `CG_PLSCTRL` | `0x02000004` | |
| `CG_FASTCLREN` | `0x80000000` | base enable only |
| `CG_FASTCLRIMGEN` | `0xffffffff` | |
| `CG_SCISSORHIGH` | `0x10001000` | |
| `CG_CLRTST2CTRL` | `0x07000000` | function unknown |
| `CG_ADTSTCTRL` | `0x00010700` | |
| `CG_STENCTRL` | `0x0e00ff00` | the OpenGL default state (§10.7.1) |
| `CG_STEN` | `0x0000ff00` | write mask `0xff`, value 0 |
| `CG_BLNDCTRL` | `0x00000011` | |
| `CG_BLNDMASK` | `0xffffffff` | |
| `CG_DLCTRL` | `0x00330000` | GXcopy in both selectors |
| `CG_IMGWRTMASK` | `0xffffffff` | |
| `CG_MSCTRL` | `0x00000000` | |

The reset value of `CG_PLYGNCTRL`, `0x050ffc00`, decodes as the two 5-bit index
masks at 31 with the stipple enable clear — but bits 24 and 26 are also set and
are not explained by any producer (§10.23).

`CG_ADTSTCTRL`'s reset value `0x00010700` decodes through the field map of
§10.5.1 as depth function 1 (`GL_LESS`), alpha function 7 (`GL_ALWAYS`),
reference 0 — the OpenGL defaults, and a second confirmation of that map.

Bits 23:20 of the same register are **write-to-reset depth-visibility bits**
and belong to the occlusion path rather than to a draw: the vendor's occlusion
packet ORs `0x00f00000` into the ordinary control word
(`wc3d_build_depthvis_reset()`, transcribed from the Solaris
`ogl_ifb_eval_occlusion_test` producer), and the fragment producer masks them
out of every draw with `& 0xff0fffff` **[VENDOR]**.

## 10.4 The two shared enable words

### 10.4.1 `CG_GCR`, the geometry mode

One 32-bit word at `0x2080`, loaded by `0x61000001`. The base is `0x80201000`
**[VENDOR]** (the Solaris default-state initialiser
`ogl_ifb_init_default_state@0016b0ac`) and the driver-driven bits are:

| Bit | Mask | Meaning |
|---|---|---|
| 0 | `0x00000001` | `GL_FLAT` ([§9.10.7](09-geometry-engine.md)) |
| 17 | `0x00020000` | texturing enabled |
| 18 | `0x00040000` | separate specular colour |
| 19 | `0x00080000` | fog |
| 20 | `0x00100000` | scissor test |
| 23 | `0x00800000` | alpha test |
| 24 | `0x01000000` | stencil test |
| 25 | `0x02000000` | depth test |
| 26-27 | `0x0c000000` | blending |
| 28 | `0x10000000` | dither on sub-32-bit drawables in Solaris; unused for our 32-bit visuals (§10.20.4) |

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_geometry_mode_stencil() */
uint32_t mode = WC_CG_GEOMETRY_MODE_BASE;

if (depth_test)
	mode |= WC_CG_GEOMETRY_MODE_DEPTH_TEST;
if (alpha_test)
	mode |= WC_CG_GEOMETRY_MODE_ALPHA_TEST;
if (blend)
	mode |= WC_CG_GEOMETRY_MODE_BLEND;
if (texture)
	mode |= WC_CG_GEOMETRY_MODE_TEXTURING;
if (scissor)
	mode |= WC_CG_GEOMETRY_MODE_SCISSOR;
if (stencil)
	mode |= WC_CG_GEOMETRY_MODE_STENCIL;
```

The kernel validator permits a client to vary only
`0x0f9c0001` over the base (bits 0, 18-20 and 23-27), requires bit 17 to agree with
the texture binding the stream established, and cross-checks each enable
against the registers actually present in the frame — the bit without its
registers would run the previous frame's comparison, and the registers without
the bit are dead words (`wildcat_main.c`, `DRM_WILDCAT_CMD_STATE_FRAGMENT`).

### 10.4.2 The Tomcat vertex mode

The geometry engine has to be told which components each vertex carries, or the
fragment stage receives nothing to test. Base `0x20004300`, and the terms the
fragment state contributes:

| Mask | Meaning |
|---|---|
| `0x00000800` | vertex carries depth |
| `0x00008000` | vertex carries alpha |
| `0x00400000` | fog |
| `0x00100000` | separate specular |
| `0x00000020` | two texture units |
| `0x00070000` | texture target field (2D `0x60000`, 3D `0x70000`, cube `0x30000`) |

The word is written as a five-word packet (frame registers 22-26) whose other
four entries are masked variants used by polygon mode
(`wc3c_put_vertex_modes()`; see [§9](09-geometry-engine.md)).

Two derived predicates decide the depth and alpha terms, and both are the
vendor's, not inventions:

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline int wc3c_fragment_needs_depth(const struct wc3c_fragment_state *state)
{
	return state && state->depth_test && state->depth_func != 0 &&
	       (state->depth_write || state->depth_func != 7);
}

static inline int wc3c_fragment_needs_alpha(const struct wc3c_fragment_state *state)
{
	return state && (state->sample_alpha_to_coverage ||
		       (state->blend && !state->logicop) ||
		       (state->alpha_test && state->alpha_func != 0 &&
			state->alpha_func != 7) ||
		       (state->destination_alpha && state->alpha_buffer &&
			(state->color_write_mask & 0xff000000u)));
}
```

`GL_NEVER` and a read-only `GL_ALWAYS` need no depth output; `GL_NEVER` and
`GL_ALWAYS` alpha tests need no alpha output; a logic operation cancels
blending's alpha requirement exactly as the vendor's own enable-flag gate does
(`bBlendEnabled && !bColorLogicOpEnabled`) **[VENDOR]**. The
alpha-to-coverage term is a correction, not a transcription: the RHEL3 client
carries the operation in `CG_MSCTRL` bit 26 but omits it from that flag, so its
vertex mode can stay RGB while the hardware operation consumes source alpha
(§10.15.4).

## 10.5 Depth

### 10.5.1 `CG_ADTSTCTRL` (`0x20b7`, word `0x63000080`)

| Bits | Field |
|---|---|
| 31 | depth write mask |
| 23:20 | depth-visibility, write-to-reset — reset image / occlusion only |
| 18:16 | depth compare function |
| 10:8 | alpha compare function (§10.6) |
| 7:0 | alpha reference (§10.6) |

Compare functions are the low three bits shared by `GL_NEVER`…`GL_ALWAYS`
(`0x200`…`0x207`) **[VENDOR]**, i.e. 0 = NEVER, 1 = LESS, 2 = EQUAL, 3 = LEQUAL,
4 = GREATER, 5 = NOTEQUAL, 6 = GEQUAL, 7 = ALWAYS. The same encoding is used
for stencil.

**The depth-write bit is taken from the write mask alone, independent of the
depth test.** That reads as an OpenGL violation — GL writes no depth while the
test is disabled — but it is exactly what the vendor's fragment validator does,
and gating the depth unit is the geometry-mode bit's job:

```c
/* __CGValidateFragmentRegisters@00100c52, depth block, as transcribed in
 * drm-wildcat/wildcat_3d_client.h */
if (bDepthTestEnabled == 0)
        dwTcGeometryMode &= 0xfdffffff;      /* clear the depth bit */
else {
        word |= (dwDepthFunc & 7) << 0x10;
        dwTcGeometryMode |= 0x2000000;
}
if (bDepthWriteMask != 0)
        word |= 0x80000000;                  /* <- mask alone */
```

**[VENDOR]** — the reference driver transcribes this faithfully rather than
"correcting" it.

The client-side depth-only frame (used when the kernel exposes depth but not
the combined fragment state) is twelve words:

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_depth_state() */
wc3c_put(s, WC_CG_PACKET_HEADER(8));
wc3c_put(s, WC_CG_ENVELOPE_OPEN_TOKEN);
wc3c_put(s, WC_CG_ENVELOPE_OPEN);
wc3c_put(s, WC_CG_WAIT);
wc3c_put(s, WC_CG_ROUTING_BROADCAST);
wc3c_put(s, WC_CG_LOAD(0x63, CG_ADTSTCTRL));
wc3c_put(s, alpha_depth);
wc3c_put(s, WC_CG_LOAD(0x61, CG_GCR));
wc3c_put(s, geometry_mode);
wc3c_put(s, WC_CG_PACKET_HEADER(2));
wc3c_put(s, WC_CG_ENVELOPE_CLOSE);
wc3c_put(s, WC_CG_ENVELOPE_CLOSE_TOKEN);
```

### 10.5.2 The depth range

The hardware depth range is 24 significant bits held in the top of a 32-bit
word: the maximum is `0xffffff00` **[VENDOR]** (`WCRendInitializeContext@0004f042`
sets `dwDepthMaxValue` to it, independent of the requested visual depth size).
Three things must agree on that number or depth silently breaks:

1. the viewport's Z scale and centre, which the geometry engine uses to map
   normalized device z onto `[0, 0xffffff00]`. For a `[0,1]` depth range both
   are `0.5 * 0xffffff00 = 2147483520.0`;
2. the clear, which converts a UNORM32 request into the same range;
3. any readback normalisation — the vendor's own scale is 2⁻³².

Using the Solaris device library's half-scale viewport value instead made every
fragment land at half the depth the clear wrote. It is invisible while a frame
clears depth to 1.0, because everything passes either way; it was measured with
a depth readback, where window z 1.0 read back 0.4987 and z 0.5 read back 0.2512
**[HW]** (`wc3c_emit_viewport()`).

The kernel does the UNORM32 conversion without floating point:

```c
/* drm-wildcat/wildcat_main.c */
static u32 wc_depth_unorm_to_native(u32 depth)
{
	return div_u64((u64)depth * 0xffffff00ULL + 0x7fffffffULL, 0xffffffffU);
}
```

Mesa first rounds the scaled native clear depth to float32, matching the
geometry viewport's precision, and inverts this integer conversion before
submitting the typed clear. At 0.75 this yields native `0xbfffff00` rather than
the exact-double `0xbfffff40`, so a fragment at window z=0.75 passes `EQUAL`
after a clear **[HW]** (`findings/final_push/08_depth_equal_clear_2026-11-01.md`).

### 10.5.3 Depth readback

Reading the depth planes is a real engine operation, not a shadow read. The
vendor composes one render command per buffer as `0x4B......02` with `B` the
buffer selector; the four-byte-per-pixel depth form is `0x43001002`
**[VENDOR]** (`__TCReadPixels@0013cf4c`), and it is proven on silicon here
**[HW]**. The reference driver exposes it as `DRM_WILDCAT_READBACK_DEPTH`,
returning one native-endian 32-bit word per sample holding the raw hardware
depth. The command frame is built by
`wc3d_build_readback_rect_setup_render()`; the setup, the device-to-host DMA
descriptor and the close frame are one ordered operation
([§6](06-dma-and-memory.md)).

Depth readback is what allows a software rasterizer to take over after native
depth writes without reading a stale copy. The same argument, more sharply, is
what makes hardware stencil correct (§10.7.5).

### 10.5.4 Depth write

The inverse of §10.5.3, and the only engine path that writes host depth: the
vendor's `glDrawPixels(GL_DEPTH_COMPONENT, GL_UNSIGNED_INT)`. It is what lets a
software rasterizer hand depth *back*. Without it, one software draw leaves the
hardware depth stale for good, and every later draw has to follow it onto the CPU
([§11.16.2](11-textures.md)).

There is no Cougar opcode for it (no `WriteDepthImage`, [§8.4.2](08-command-stream.md)).
The pixels are converted by Tomcat microcode, and the request word selects which:

| word | value | source **[VENDOR]** |
|---|---|---|
| pixel request | `0xbf800000` | `__TC2ConversionFunctionTable[0]`; UINT at depth scale 1 and bias 0 ORs nothing in (`__TCDrawPixels@001606e4`) |
| overlay | group-B segment **9** | `(request & 0xf800) >> 11` = 0 indexes `__TCImageConversionSegmentIDTable` (`__TCRequestOverlaySegment`) |
| render command | `0x38001300` | top byte `0x38` = depth (`0x31` colour, `0x32` index, `0x3a` stencil) |
| scale, bias | `0x3f800000`, `0` | float bits, loaded by `0x1c9f8003 <scale> <bias> <render>` |

Segment 9 shares the group-B slot at Tomcat address `0xf00` with segment 12, the
one the Solaris cold load makes resident. The kernel swaps it in the way
`TCProcessRequestBuffer@00033f2f` does, and leaves it there: nothing this stack
sends executes segment 12 ([§7.7.1](07-tomcat-microcode.md)), so the next depth write finds
segment 9 resident and swaps nothing. That halves a 16×16 write, 122 µs to 60 µs **[HW]**;
`zs_write_restore=1` puts segment 12 back after every write. The swap drains every DMA, polls the ladder
`GRFSTAT & 0x3ff == 0x100`, then `GRFSTAT & 0x8000`, then `TC_STAT & 4`, and
only then sends `0x13c00001 0 (addr << 12 | units | 0xa0000000)` and the code.
**No init commands and no JFB tail follow**, unlike the cold load **[VENDOR]**.

The frame is `__TCDrawPixelsDepth@0016282e`'s, with depth `ALWAYS` plus writes in
`CG_ADTSTCTRL` and `CG_IMGWRTMASK = 0` in front of it, since a depth fragment
carries the raster colour:
- the raster position goes through the viewport origin, `0x61080007 <GCR>
  <VPXOFF> <VPYOFF> <raster colour>`. With GCR bit 1 clear, which is how this
  whole stack runs, the position is `round((pos − 0.5) × 2048)` and the packet
  anchor is `4096.0`. With the bit set the pair is 1024 and 8192.0.
- `0x1c9f8003` carries the conversion, followed by packet A (`0x109f4007`: the
  anchor twice, one row's extent as floats, `1 << 16 | width`, layer 0, the row
  count as a float) and packet B (`request | dwords per row`, `(rows − 1) << 16`,
  then the payload, **bottom row first**). One packet per row holds up to 124
  units (`__TCCalculateTileSize@00164758`).
- the close puts `GCR` and the viewport origin back.

Proven on silicon **[HW]** by `wc_zswrite_probe_run()`. A 16×16 ramp in which
every word carries its own row and column came back exact, in place and
top-origin, in 21 runs, about 35 µs each. Every other sample of the 1920×1080
plane was unchanged, the colour underneath was untouched, and ordinary rendering
worked after the swap back. The kernel exposes it as `DRM_IOCTL_WILDCAT_ZS_WRITE`,
in exactly the readback's encoding.

ABI 1.101 adds a stencil-only flag to the same ioctl. RHEL3
`__TCDrawPixels@001606e4` selects `0x3a001300` for direct UINT stencil input;
`__TCDrawPixelsStencil@00162c3c` loads index shift and offset (both zero in
the direct path) and this render command through `0x1c9f8003`. The kernel
uses conversion overlay segment 9, `CG_GCR=0x81201000`, an ALWAYS stencil
test with a full write mask, colour mask zero, and depth writes off. One
native-endian word supplies one low-byte stencil value. The direct 8×4
write/readback probe found zero stencil or depth mismatches, including an
outside guard **[HW]** (`findings/final_push/07_stencil_pixels_2026-10-22.md`).

**The colour arm of the same path wedges this board [HW].** `__TCDrawPixelsColor`'s
GL_RGBA/UNSIGNED_BYTE frame (render `0x3100f380`, conversion 2.0 / −1.0, the
same request word, so the same overlay) left the Cougar with a request error, and
its last valid header was `0x3100f380` itself. A 4×4 attempt without the overlay
and the context bootstrap had stalled the same way before, so neither is the
missing piece. Colour goes back to the engine through the texture path instead
([§12.8.2](12-buffers-and-presentation.md)).

## 10.6 Alpha test

Alpha test shares `CG_ADTSTCTRL` with depth: reference in bits 7:0 (an already
rounded UNORM8 value), function in bits 10:8, enable in geometry-mode bit 23.

Two optimisations are the vendor's and are reproduced:

* `GL_ALWAYS` is removed entirely — neither the geometry bit nor the register
  fields are written. The reference emitter computes
  `alpha_effective = alpha_test && alpha_func != 7` and the kernel refuses a
  frame that sets the enable with function 7;
* `GL_NEVER` keeps the geometry enable but needs no alpha vertex output.

The kernel additionally restricts the whole word to `0x800707ff` — bit 31,
bits 18:16 and bits 10:0 — so a client cannot reach the depth-visibility bits
or anything unnamed (`wildcat_main.c`).

The reference Mesa driver also uses the alpha test to implement `glBitmap`: the
state tracker lowers a bitmap to a sampled R8 mask with a kill-if, and the
fixed-function path cannot run that shader, so the upload stores the mask in
alpha and an `alpha_func = GREATER, alpha_ref = 0` test performs the same
discard. Combining that with a user alpha test would need two predicates in one
comparison and is refused instead (`wildcat_vbuf_fragment_state()`).

## 10.7 Stencil

### 10.7.1 `CG_STENCTRL` (`0x20b8`, word `0x63000100`)

| Bits | Field |
|---|---|
| 31 | never written by any producer; write 0 |
| 30 / 29 / 28 | wrap bit for zpass / zfail / fail |
| 27:25 | compare function (same encoding as depth) |
| 24:22 | zpass operation |
| 21:19 | zfail operation |
| 18:16 | fail operation |
| 15:8 | value / compare mask |
| 7:0 | reference |

**[VENDOR]** — `__CGValidateFragmentRegisters`, the arm gated on dirty mask
`0x05800000`, whose three operation bases are `0x00010000`, `0x00080000` and
`0x00400000`.

Operation codes: `KEEP 0`, `ZERO 1`, `REPLACE 2`, `INCR 3`, `DECR 4`,
`INVERT 5`. There is no code 6 or 7: `INCR_WRAP` and `DECR_WRAP` are codes 3
and 4 **plus that stage's wrap bit** (the vendor's `0x10030000`/`0x10040000` for
fail, `0x20180000`/`0x20200000` for zfail and `0x40c00000`/`0x41000000` for
zpass are those codes with bits 28/29/30).

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline uint32_t wc3c_stencil_control(uint32_t func, uint32_t ref,
					    uint32_t value_mask,
					    uint32_t fail, uint32_t zfail,
					    uint32_t zpass)
{
	return (ref & 0xffu) | ((value_mask & 0xffu) << 8) |
	       ((fail & 7u) << 16) | ((zfail & 7u) << 19) |
	       ((zpass & 7u) << 22) | ((func & 7u) << 25) |
	       ((fail & WC3C_STENCIL_WRAP) ? 0x10000000u : 0u) |
	       ((zfail & WC3C_STENCIL_WRAP) ? 0x20000000u : 0u) |
	       ((zpass & WC3C_STENCIL_WRAP) ? 0x40000000u : 0u);
}
```

The cross-check that the field widths are right is that the reset image's
`0x0e00ff00` decodes through this map as *exactly* the OpenGL default state —
reference 0, value mask `0xff`, all three operations KEEP, function 7
(`GL_ALWAYS`) **[VENDOR]**. A wrong field map would not produce the GL default.

### 10.7.2 `CG_STEN` (`0x20b9`, word `0x63000200`) is two fields

| Bits | Field |
|---|---|
| 15:8 | stencil write-enable mask |
| 7:0 | stencil clear / fill value |

**[VENDOR]** — proved by the producer/consumer pair across two binaries: the
RHEL3 kernel's `CGClear@00011d6a` / `CGClearPbuffer@00012291` put
`(byte)dwClearStencil | (dwStencilWriteMask << 8)` in this slot, and
`ICDClear@00010dd4` builds that mask as `(byte)mask << 8` and leaves it **zero**
for a colour-or-depth clear.

Two consequences follow directly:

* a **draw** sends the write mask alone. The reference kernel refuses a draw
  whose `CG_STEN` word has any bit outside `0x0000ff00`, because bits 7:0 belong
  to the clear producer and a draw writing them would latch a value for the next
  clear that omitted one;
* a colour-or-depth-only clear **write-protects** the stencil planes, because
  its mask byte is zero.

```c
static inline uint32_t wc3c_stencil_write_word(uint32_t write_mask)
{
	return (write_mask & 0xffu) << 8;
}

static inline uint32_t wc3c_stencil_clear_word(uint32_t value, uint32_t write_mask)
{
	return (value & 0xffu) | wc3c_stencil_write_word(write_mask);
}
```

### 10.7.3 Enable, and why there is no disable transition

Geometry-mode bit 24 is the stencil-test enable and it is the **only** thing
that gates the unit: the vendor's disabled arm does nothing but clear the bit
(`dwTcGeometryMode &= 0xfeffffff`), leaving `CG_STENCTRL` and `CG_STEN`
untouched **[VENDOR]**. So the two stencil registers are emitted only while the
test is on, and no "turn it off" frame is needed — unlike the logic op and the
polygon stipple, which have no enable bit at all (§10.21).

There is also no vertex-mode term: the geometry function validator reads no
stencil state.

### 10.7.4 One face only

The hardware has one control register and the vendor one state tuple: one
comparison, one reference, one value mask, one operation triple. Two-sided
stencil is not expressible and the reference driver refuses it rather than
silently rendering the front face's state on both **[VENDOR]**
(`wildcat_vbuf_fragment_state()` returns unsupported when
`dsa->stencil[1].enabled`).

### 10.7.5 Stencil readback, and why the feature needs it

The stencil render command is `0x44001002` — the proven depth command
`0x43001002` with one nibble changed, since `__TCReadPixels` composes
`0x4B......02` with `B` selecting the buffer **[VENDOR]**. The reference driver
exposes it as `DRM_WILDCAT_READBACK_STENCIL`, returning one 32-bit word per
sample holding the 8-bit value; the implementation is a one-line wrapper over
the depth path:

```c
/* drm-wildcat/wildcat_dma.c */
int wc_stencil_readback_locked(struct wildcat_device *wc, u32 x, u32 y,
			       u32 width, u32 height, u32 *out)
{
	return wc_zs_readback_locked(wc, x, y, width, height,
				     WC3D_READBACK_RENDER_STENCIL, out);
}
```

Without a readback, hardware stencil can only be half-correct: a software draw
that consumes stencil after native stencil writes reads a stale shadow with no
way to refresh it. Depth and stencil authority are tracked **separately** even
where the API packs them into one surface, so a stencil-only clear does not
require native depth ownership. The formerly refused stencil plus depth
`EQUAL` case is now native for the measured 0.75 clear: Mesa rounds the clear
to the geometry path's float32 precision and `glwcstencil` checks its colour
pixel. The older `soft_stencil_depth_equal` statistic remains in the driver
but is zero on the accepted path **[HW]**
(`findings/final_push/08_depth_equal_clear_2026-11-01.md`).

⚠ **Vendor defect, flagged and not copied**: `__TCReadPixels` sets its row
stride to `width` bytes before the format fixups, and the 1- and 2-byte
`GL_STENCIL_INDEX` arms (`0x4400a002`, `0x44007002`) never correct it, so the
vendor's own narrow stencil reads write rows at one byte per pixel. The
reference driver uses only the four-byte command with a four-byte stride
**[VENDOR]**.

### 10.7.6 What a direct test must pin

`drm-wildcat/tests/wc3dstencil.c` exercises the hardware rule without any GL
layer above it. Two design points there are worth copying: the clear and the
readback are independent code paths — the clear writes `CG_STEN` inside the
`0x6300c280` group, the readback runs `0x44001002` — so "clear to V, read back
V" for several distinct V proves neither is a constant; and the operations are
measured with the depth test enabled and `GL_ALWAYS`, so the zpass arm is the
one that fires by construction rather than by assumption.

## 10.8 Blending

### 10.8.1 `CG_BLNDCTRL` (`0x20ba`, word `0x63000400`)

| Bits | Field |
|---|---|
| 31:16 | equation |
| 15:12 | alpha destination factor selector |
| 11:8 | RGB destination factor selector |
| 7:4 | alpha source factor selector |
| 3:0 | RGB source factor selector |

**[VENDOR]** — the packing order is the RHEL3 destination-alpha producer's,
`__CGValidateFragmentRegisters@00100c52`, whose register order the emitter also
follows (`0x63000400` at `00101569`, `0x63000800` at `001016be` and `0x63008000`
at `00101831`). The reference emitter assembles the word as:

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_fragment_state() */
blend_control |= state->src_rgb |
		 state->src_alpha << 4 |
		 state->dst_rgb << 8 |
		 state->dst_alpha << 12;
```

The equation words are whole 32-bit constants, not a small field:

| Equation | Word |
|---|---|
| `GL_FUNC_ADD` | `0x00000000` |
| `GL_FUNC_SUBTRACT` | `0x10100000` |
| `GL_FUNC_REVERSE_SUBTRACT` | `0x20200000` |
| `GL_MIN` | `0x30301111` |
| `GL_MAX` | `0x40401111` |

**[VENDOR]**. MIN and MAX force every factor field to ONE, so they never read
the blend colour whatever selectors the caller supplied — which is why the
reference emitter skips factor translation entirely for those two.

### 10.8.2 The 15 factor selectors

Read out of the vendor's blend-factor table, indexed by GL enum
(`__CGBlendFactorTable@0022deec` in the RHEL3 client GL library) **[VENDOR]**:

| Code | Factor | Code | Factor |
|---|---|---|---|
| 0 | ZERO | 8 | DST_ALPHA |
| 1 | ONE | 9 | ONE_MINUS_DST_ALPHA |
| 2 | SRC_COLOR | 10 | CONSTANT_COLOR |
| 3 | ONE_MINUS_SRC_COLOR | 11 | ONE_MINUS_CONSTANT_COLOR |
| 4 | DST_COLOR | 12 | CONSTANT_ALPHA |
| 5 | ONE_MINUS_DST_COLOR | 13 | ONE_MINUS_CONSTANT_ALPHA |
| 6 | SRC_ALPHA | 14 | SRC_ALPHA_SATURATE |
| 7 | ONE_MINUS_SRC_ALPHA | | |

Code 15 is not a factor. `SRC_ALPHA_SATURATE` in an *alpha* field is mapped to
ONE, which is the vendor's own special case and also GL's definition.

**A colour factor on its own side is ONE.** `SRC_COLOR` and `ONE_MINUS_SRC_COLOR` (codes 2 and 3) in
the *source* field, and `DST_COLOR` and `ONE_MINUS_DST_COLOR` (4 and 5) in the *destination*
field — the `GL_NV_blend_square` factors — blend the colour channels as ONE **[HW]**. All four were
measured alone on a window (`findings/phase7_dri/blend_square_repro.c`), and two beside a second
factor in an RGBA8 FBO (Piglit `fbo-blending-formats`). On the **alpha** channel all four are exact:
each was measured alone with `glBlendFuncSeparateEXT(GL_ONE, GL_ZERO, f, g)` on an alpha visual
**[HW]**. The vendor is a GL 1.3 driver whose extension string has no `GL_NV_blend_square`, so it
never sends these codes on those sides. Mesa advertises the extension and accepts the enums on
either side, so the driver diverts any draw that puts one in an *RGB* factor to softpipe.
- The divert applies only to `ADD`, `SUBTRACT` and `REVERSE_SUBTRACT`.
- It skips a logic op and an all-masked write.
- Alpha-only uses stay native.
- The divert summary counts it as `blend-square=N` (`wildcat_vbuf_blend_square_rgb()`).

### 10.8.3 The constant colour

Selectors 10-13 read `CG_BLNDCNSTCLR` (`0x20bb`, word `0x63000800`). The
register is emitted **only** when a selector actually reads it, so a stream that
does not use a constant factor is byte-identical to one built before constant
factors existed; the kernel refuses the mismatch in either direction
(`needs_blend_color != blend_color_present` in `wildcat_main.c`). An unused
blend colour would be harmless but is not something the producer emits, and a
missing one would blend against whatever the register held last.

A packed colour word for blending, for fog and for the texture environment is
built by one routine **[VENDOR]** (`__CGValidateFragmentRegisters`,
`001015e0`..`001016be`): each channel clamped to `[0,1]`, rounded as
`round(c * 255 + 0.5)`, **red in the low byte** and alpha in the top byte.

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_pack_blend_color() */
for (i = 0; i < 4; i++) {
	if (!(rgba[i] > 0.0f))		/* also catches NaN */
		byte = 0;
	else if (rgba[i] >= 1.0f)
		byte = 0xff;
	else
		byte = (uint32_t)(rgba[i] * 255.0f + 0.5f);
	out |= byte << (i * 8);
}
```

The fog colour uses the same routine with alpha forced to zero, matching the
producer's closing `& 0xffffff` (`wc3c_pack_fog_color()`).

### 10.8.4 Separate RGB and alpha equations are refused

The hardware has one equation field written twice. Both vendor translators
accept one equation and duplicate its code into both halves of the word; no
producer exists anywhere for `CG_BLNDREF` or `CG_BLNDMASK`, the two registers
that would plausibly carry a second equation; and neither vendor ever produces
the decisive mixed MIN/MAX case, so mixed semantics are undefined **[VENDOR]**.
The reference driver therefore refuses `rgb_func != alpha_func` and diverts the
draw rather than approximating it.

### 10.8.5 Blending and the logic operation are mutually exclusive

The vendor's blend arm is
`if (!bBlendEnabled || bColorLogicOpEnabled) dwTcGeometryMode &= 0xf3ffffff;`
and it emits **no blend word at all** while a logic operation is enabled
**[VENDOR]**. That is also OpenGL's precedence rule. The reference stack
refuses the combination in all three places it could arise — the state
translator, the client emitter and the kernel validator — so the agreement is
checkable rather than assumed.

## 10.9 Colour write mask, framebuffer mode and destination alpha

### 10.9.1 `CG_IMGWRTMASK` (`0x20bf`, word `0x63008000`)

A per-component **byte-lane** mask, red in bits 7:0 through alpha in bits 31:24,
each lane either `0x00` or `0xff` **[VENDOR]**. Partial lanes are not a thing
the vendor produces, and the reference kernel rejects any word with a lane that
is neither:

```c
/* drm-wildcat/wildcat_main.c */
static bool wc_rgba_byte_mask_valid(u32 mask)
{
	for (shift = 0; shift < 32; shift += 8) {
		u32 lane = (mask >> shift) & 0xff;

		if (lane && lane != 0xff)
			return false;
	}
	return true;
}
```

### 10.9.2 `CG_PLSCTRL` (`0x20d1`, word `0x64000200`) and the no-alpha bit

`CG_PLSCTRL` carries the framebuffer/target mode word: which image the fragment
stage writes, and bit 31, the vendor's per-drawable **no alpha buffer**
selector. `WCRendInitializeContext@0004ef2e` sets bit 31 for a configuration
whose `alphaSize` is 0 and clears it for one with an 8-bit alpha buffer, and the
fragment-system validator preserves the bit across every later draw-buffer
change (`& 0xffffe083`) **[VENDOR]**.

An alpha buffer costs no memory on this hardware: the framebuffer is 32 bits per
pixel and the top byte of a depth-24 visual's pixel is otherwise unused. The
vendor DDX really did advertise such visuals (`WCDescribeVisualConfig@00013cfb`
sets `alphaSize` 8 with `alphaMask 0xff000000`).

In the reference driver the client may submit **only** 0 or bit 31 in this word;
after the frame validates, the kernel replaces it with
`target->color_mode | requested_bit31`, so no address or unrestricted mode bit
crosses the interface:

```c
/* drm-wildcat/wildcat_main.c, the CMD_STATE_FRAGMENT arm */
framebuffer_mode = wc_cmd_word(cmd, off + i + 3);
if (framebuffer_mode != 0 && framebuffer_mode != WC3D_FRAMEBUFFER_MODE_NO_ALPHA)
	return -EINVAL;
alpha_buffer = framebuffer_mode == 0;
if (!alpha_buffer && (color_write_mask & 0xff000000) != 0xff000000)
	return -EINVAL;
wc_cmd_set_word(cmd, off + i + 3,
	(target->color_mode & ~WC3D_FRAMEBUFFER_MODE_NO_ALPHA) | framebuffer_mode);
```

With a drawable that has no alpha plane the top mask lane is forced to `0xff`,
matching GL's rule that a missing destination-alpha channel reads as one.

### 10.9.3 The 2D-writes-leave-alpha rule

**The alpha plane belongs to GL.** Every window on a depth-24 TrueColor server
is X's to the extent of its RGB bytes only, while the GL stack reads real
destination alpha out of the same pixels. An X server's shadow holds **zero** in
the fourth byte (its depth-24 operations preserve the shadow's pad, not the
source's), so a full-word engine write of that shadow zeroes alpha a GL client
has just drawn **[HW]**.

The rule in the reference kernel is therefore that every X-facing 2D writer
carries planemask `0x00ffffff` — the KMS damage flush, the 2D upload's image
writes, and the 2D fill and copy — while diagnostic writers keep full-word
semantics and every 3D path is untouched:

```c
/* drm-wildcat/wildcat_dma.c */
#define WC_2D_PLANEMASK	0x00ffffffu
```

The stored word is R,G,B,A ascending, so alpha is bits 31:24 of the planemask.
The rule was verified by uploading twice, with two different alpha-bearing
sources, over a rectangle whose fourth bytes had been snapshotted first:
0 of 320 alpha bytes changed **[HW]**. One case it cannot cover is a CPU
aperture write, which has no hardware mask.

## 10.10 Colour logic operations

### 10.10.1 `CG_DLCTRL` (`0x20be`, word `0x63004000`)

| Bits | Field |
|---|---|
| 23:20 | ternary ROP selector B |
| 19:16 | ternary ROP selector A |
| 0 | the RHEL3 vendor kernel driver's clear request carries a "packed clear colour" flag into this bit; what the hardware does with it is unknown **[VENDOR]**. Every producer in both vendor and reference trees writes 0 here (§10.23) |
| others | zero |

The producer writes the **same** code to both selector fields **[VENDOR]**, and
the disabled value is `0x00330000` — GXcopy twice. That value appears
independently in three places in the reference tree: the reset image, the
transcribed vendor clear packet, and the 2D machine-state restore.

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline uint32_t wc3c_logicop_control(int enabled, uint32_t rop)
{
	uint32_t code = enabled ? (rop & 0xfu) : WC3C_ROP_COPY;

	return code << 16 | code << 20;
}
```

Nothing else lives in the word on a draw: the vendor's cached copy of it has
exactly three references in the whole client library — initialised to 0, the
byte read, and the store — so the emitted word is exactly
`sel << 16 | sel << 20` **[VENDOR]**.

### 10.10.2 The selector is the X11 GX code

The 4-bit selector *is* the X11 GX ROP code, and that is not a coincidence to be
re-derived: OpenGL numbers `GL_CLEAR`…`GL_SET` as `0x1500`…`0x150f` precisely so
that `enum & 0xf` is `GXclear`(0)…`GXset`(0xf), and the vendor computes the
selector as `dwLogicOp & 0xf` **[VENDOR]**. All 16 operations map with no table.

| Code | Operation | Result | Code | Operation | Result |
|---|---|---|---|---|---|
| `0x0` | CLEAR | 0 | `0x8` | NOR | `~(s \| d)` |
| `0x1` | AND | `s & d` | `0x9` | EQUIV | `~(s ^ d)` |
| `0x2` | AND_REVERSE | `s & ~d` | `0xa` | INVERT | `~d` |
| `0x3` | COPY | `s` (also the disabled value) | `0xb` | OR_REVERSE | `s \| ~d` |
| `0x4` | AND_INVERTED | `~s & d` | `0xc` | COPY_INVERTED | `~s` |
| `0x5` | NOOP | `d` | `0xd` | OR_INVERTED | `~s \| d` |
| `0x6` | XOR | `s ^ d` | `0xe` | NAND | `~(s & d)` |
| `0x7` | OR | `s \| d` | `0xf` | SET | 1 |

A Gallium-based driver must translate: `enum pipe_logicop` is *not* in GX order
(it runs CLEAR, NOR, AND_INVERTED, COPY_INVERTED, …), so a cast is wrong even
though the two orders happen to be bit reversals of each other. The reference
driver uses an explicit table (`wildcat_vbuf_logicop()`), and its GL-level test
checks all 16 by value because CLEAR, XOR, EQUIV and SET are the permutation's
only fixed points — the four codes `abcd` with `a == d` and `b == c`, which are
the only ones a bare cast gets right.

### 10.10.3 What the register does not have

`CG_DLCTRL` has **no enable bit**. The operation stays live until something
overwrites the register, which is the persistent-state trap of §10.21: a frame
that simply stops emitting the register inherits the previous frame's ROP. The
reference emitter therefore tracks the previous state and emits the register
while the operation is live **and once more on the transition back off**:

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_fragment_state() */
logicop_word = state->logicop || state->prev_logicop;
...
if (logicop_word) {
	wc3c_put(s, WC_CG_LOAD(0x63, CG_DLCTRL));
	wc3c_put(s, wc3c_logicop_control(state->logicop, state->logicop_rop));
}
```

### 10.10.4 Masked colour writes under a logic operation

A partially masked colour write needs `CG_IMGWRTMASK`. Without that register the
only trick available for a masked draw is `ZERO*src + ONE*dst`, which is a
*blend* — and blending is exactly what the logic operation has just displaced
(§10.8.5). A driver on a device or interface revision without the write-mask
register must divert such a draw to software **[INFERRED]**
(`wildcat_vbuf_fragment_state()`).

## 10.11 Scissor

`CG_SCISSORLOW` and `CG_SCISSORHIGH` (`0x20b3`/`0x20b4`) are loaded together by
`0x63000018` and hold two **inclusive** packed corners in bottom-origin device
coordinates **[VENDOR]**:

```
min = (y0 << 16) | (x0 & 0xffff)
max = (y1 << 16) | (x1 & 0xffff)
```

Geometry-mode bit 20 (`0x00100000`) is the only enable. Device y is
bottom-origin, the same space the hardware viewport maps normalized device
coordinates into and the same space culling uses; a driver whose framebuffer is
top-origin owns that conversion, because only it knows its own orientation.

The kernel checks that the rectangle is non-inverted and fits the bound target:

```c
/* drm-wildcat/wildcat_main.c */
static bool wc_scissor_words_valid(const struct wc3d_target *target, u32 lo, u32 hi)
{
	return target->valid &&
	       (lo & 0xffff) <= (hi & 0xffff) &&
	       (lo >> 16) <= (hi >> 16) &&
	       (hi & 0xffff) < target->width &&
	       (hi >> 16) < target->height;
}
```

**The scissor triple has two positions in the fragment frame.** The historical
position is after the logic-op register and before the geometry mode; the
destination-alpha form of the frame puts it *first*, which is the vendor's own
producer order. The kernel tells them apart by which register word appears
first, and the leading form is legal **only** in a frame that also carries the
destination-alpha pair (`CG_IMGWRTMASK` + `CG_PLSCTRL`): a leading scissor
triple without that pair is rejected outright (`scissor_leading &&
!destination_alpha` → `-EINVAL`, `wildcat_main.c`). A new implementation must
therefore emit the leading form only in the destination-alpha frame and the
historical position otherwise, exactly as the reference emitter does
(`wc3c_emit_fragment_state()`, the `state->destination_alpha && state->scissor`
and `!state->destination_alpha && state->scissor` arms).

Two subtleties that are easy to get wrong:

* a framebuffer that occupies only part of the render target **must** be
  scissored even with `GL_SCISSOR_TEST` disabled. The hardware clips to its own
  device volume — the whole target — so a primitive reaching past the
  framebuffer edge would otherwise rasterize over the rest of the screen
  **[INFERRED]** (`wildcat_vbuf_scissor()`, the `partial` term);
* an empty scissor rectangle discards everything; the draw must be dropped
  rather than an inverted region armed.

A probe for this should use an **asymmetric** rectangle — different insets on
all four sides and off-centre in y — because a double y flip or a missing
framebuffer-to-target scale both survive a symmetric one
(`drm-wildcat/tests/probe/glnativescissor.c`).

## 10.12 Polygon stipple

### 10.12.1 `CG_PLYGNCTRL` (`0x2087`, word `0x61000080`)

One word with several independent fields:

| Bits | Field |
|---|---|
| 31, 28 | polygon smoothing (`0x90000000`), both bits together |
| 30 | stipple enable |
| 29 | the DDX's opaque/background enable for its 2D pattern fill |
| 23 | polygon offset armed (§10.13) |
| 19:15 | Y index mask, `size − 1` |
| 14:10 | X index mask, `size − 1` |
| 9:5 | Y pattern phase |
| 4:0 | X pattern phase |

**[VENDOR]**. The field split is proved by two independently observed words for
the same register: the client GL library writes `0x400ffc00` for GL's 32×32
stipple (`__C3ValidateRasterizationRegisters@001032c4`) and the DDX writes
`0x40039c00` for X's 8×8 monochrome pattern fill
(`wcSetPolygonStippling@00017fc3`) — masks of 31/31 against 7/7, with everything
else identical. Both are build-time assertions in the reference register header.

**[VENDOR]** RHEL3 `__C3ValidateRasterizationRegisters@001032c4` ORs
`0x90000000` into this word when `bPolygonSmoothEnabled` is set, and Solaris
`ogl_ifb_eval_polygon_smooth@00135124` selects the same field. **[HW]** ABI
1.103 now composes the smoothing, stipple and offset fields in one framed load.
On the Blade, `glwcpolysmooth` measured zero partial edge pixels with ordinary
triangles and three with smoothing; both draws were native. The off transition
clears the paired smoothing bits because this register persists across draws.

The phase fields are the DDX's: `WCSubsequentMono8x8PatternFillRect@0001612a`
ORs `paty << 5 | patx` from XAA's negated pattern origin. GL leaves both zero
and so does the reference driver.

### 10.12.2 The 32-word mask

The mask travels in the fixed-length bulk opcode `0x67` LoadPolygonStipple
(header plus 32 words) into `CG_PLGNSTPINDX`/`CG_PLGNSTPDATA`, copied
**verbatim** by both vendor drivers — no reordering, no repacking **[VENDOR]**
(RHEL3 `__CGValidateRasterizationRegisters@000fe83c` and
`__C3ValidateRasterizationRegisters@001035d3`; Solaris
`ogl_ifb_eval_polygon_stipple@001352f0`).

The wire word is a *value*, not a byte string:

> bit *b* of word *r* is the mask pixel at x = *b* of pattern row *r*, bit 0
> being the leftmost pixel. **A set bit draws.**

Two opposite-endian vendor drivers reach that same word by different routes,
which is what proves it: the RHEL3 client bit-reverses each byte on unpack
(`__glUnpackImage@0009055c` through `__glMsbToLsbTable@00227ce0`, unless
`UNPACK_LSB_FIRST`) and reads the result little-endian, while the Solaris device
library keeps the bitmap MSB-first and reverses the whole 32-bit word
(`ogl_ifb_reverse_bits@0016e868`) **[VENDOR]**.

An all-ones mask is **not a stipple**: both vendor validators compare all 32
words against `0xffffffff` and take the disabled arm when they match, which is
also why the reference driver's reset image ships 32 words of `0xffffffff`
**[VENDOR]** (`wc3c_polygon_stipple_live()`).

### 10.12.3 The row order, which no binary contains

Neither vendor compensates for anything: both leave the phase field zero and
send their rows in order. GL anchors the pattern at the window's lower-left
corner and this hardware scans out from the top, so the row mapping had to be
measured **[HW]**:

> Stipple word *u* is applied at the device rows whose **bottom-origin** index
> *d* **within the render target** satisfies `d mod 32 == u`, and bit *b* of
> that word is the pixel at `x mod 32 == b`.

The frame that index is taken in is the whole of the rule. On a full-screen
1024×768 drawable, where the framebuffer *is* the target, "the index counts from
the bottom of the surface" and "the index is `31 − u`" are indistinguishable,
because 768 is a multiple of 32. An 80×80 offscreen surface inside the same
1024×768 target, where the state tracker does not flip, showed that **both** of
those surface-frame readings are wrong: the answer is in the target's frame, not
the surface's. The observed error was a pure **+16 rotation**, not a reversal,
and 16 is `(768 − 80) mod 32` — the framebuffer's own placement in the target,
predicted rather than fitted **[HW]**.

A framebuffer sits in the target at `y_off = target_height − fb_height`, so a
flipped drawable reaches device row `d = y_off + y` and an unflipped one
`d = y_off + fb_height − 1 − y`. Solving both cases against what a GL state
tracker hands a driver — a flipped drawable arrives as
`dest[i] = src[(winHeight - 1 - i) & 31]`, an unflipped one as a plain copy —
gives one expression with no height term and no flip term:

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_cs.c, wildcat_cs_set_polygon_stipple() */
for (w = 0; w < 32; w++)
   cs->poly_stipple.mask[w] =
      wc3c_polygon_stipple_wire_word(mask[(31u - w) & 31u]);
```

`wc3c_polygon_stipple_wire_word()` is a full 32-bit reversal of an MSB-first
row.

That single expression is valid **because the render target's height is a
multiple of 32** — 768 and 1024 on this hardware — which is what makes
`fb_height` and `y_off` cancel in both arms. A target of any other height
reintroduces a `target_height mod 32` rotation that a driver must apply
explicitly.

### 10.12.4 The frame

```
0x61000080, mode           CG_PLYGNCTRL: the stipple field 0x400ffc00 when
                           live, ORed with polygon offset's armed bit
0x67000000, 32 words       the mask, only when live
0x1c41c002, 0, mode        the geometry engine's own copy of the same word
```

The third record is emitted by `__TC3ValidateRasterization@00138ccf` whenever
the derived "stipple is live" flag changes, and it travels as an ordinary
geometry raster-state entry, not inside the Cougar envelope **[VENDOR]**.

The Cougar entry is 43 words with a mask and 10 without — the two lengths the
kernel accepts for it — and the geometry record is a further 3. The disable form
must be sent on the live-to-dead transition, because `CG_PLYGNCTRL` persists
across submissions (§10.21).

**Ordering matters**: the stipple block and the polygon-offset block write the
same register and each composes only its own field, so the stipple block must
come *after* the offset block and must OR the offset's armed bit into its own
word **[INFERRED]** (`wc3c_emit_polygon_stipple_state_units()`, which takes the
polygon-offset state for exactly that reason).

## 10.13 Polygon offset

The state is **armed** only when fill-offset is enabled *and* the factor and
units are not both zero **[VENDOR]**
(`__C3ValidateRasterizationRegisters@001032c4`):

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline int wc3c_polygon_offset_armed(const struct wc3c_polygon_offset_state *po)
{
	return po->fill_enabled && (po->factor != 0.0f || po->units != 0.0f);
}
```

The armed form loads three Cougar registers in one 13-word frame and then three
geometry-engine records:

| Record | Payload |
|---|---|
| `0x61000080` | `CG_PLYGNCTRL` with bit 23 (`0x00800000`) |
| `0x61006000` | `CG_DEPTHFACTOR` = the raw float factor, then `0x208e` = the units word |
| `0x1c01d801` | the factor again, for the geometry engine |
| `0x1c40e002` | raster-output functions: `0xb9` when the offset routines are selected, `0xb4` otherwise |
| `0x1c40f002` | clip-output functions: `0x9b` when selected, otherwise the state's ordinary clip-output code |

The **units word is `trunc(units × 256)`**, the multiplier of the 24-bit depth
plane, and the `0xb9`/`0x9b` output routines are selected by *armed AND
factor ≠ 1.0* — the vendor's own derived flag **[VENDOR]**.

A worked transition from the vendor's own stream: `glPolygonOffset(0.0,
-0.09375)` with fill offset enabled emits `0x61000080`/`0x00800000`,
`0x61006000`/`0.0f`/`0xffffffe8`, `0x1c01d801`/`0.0f`, `0x1c40e002`/`0xb9`/`0xb4`
and `0x1c40f002`/`0x9b`/`B`, in that order — and `-0.09375 × 256 = -24 =
0xffffffe8` exactly **[VENDOR]**.

On the armed-to-disarmed transition only the zeroed `CG_PLYGNCTRL` form is
needed: the geometry records are re-established by every submission's default
state block, and the vendor's own disable leaves them stale too. Missing that
disarm leaves the hardware offsetting forever, which is what makes a
three-frame probe (baseline / offset / disarm) the right shape
(`drm-wildcat/tests/probe/glnativepolyoffset.c`).

### 10.13.1 LINE and POINT faces

`GL_POLYGON_OFFSET_LINE` and `_POINT` arm their own words in the same producer **[VENDOR]**: the line
raster word `{0x61000030, mode, pattern}` and the point word `{0x61000008, mode}` take bit `0x800000`,
under the same non-zero rule. Any armed word sends the values `{0x61006000, factor, units}` and sets
`dwEnableFlags 0x40` (and `0x80` unless the factor is 1.0). Beside a non-FILL face that flag selects
the cull-octet routines (`0x1a`/`0x1b`, vertex-state mask bit `0x40`), and `0x80` selects the
`0xb9`/`0x9b` outputs ([§9.8](09-geometry-engine.md#98-polygon-mode-as-engine-state)).

A face's edges and vertices rasterize with exactly those words, and the line and point offset bits
apply the **units only** (1 LSB each, the filled face's rule) **[HW]**. They never apply a slope term.
A factor of 4 on a quad sloped in x adds nothing to its edges, read across the slope or along it, nor
to its vertices. That holds on the ordinary routine and on the vendor's `0x1a` with `0xb9`/`0x9b`
(`drm-wildcat/tests/probe/glwcoffset.c`, arms `linefactor`, `linefactorx`, `pointfactor`). GL offsets
those edges and vertices by the *polygon's* slope, so the reference stack leaves every LINE/POINT-face
offset to the host. The draw module offsets the triangle before its unfilled stage splits it, and
gives r = 2 LSB per unit and the exact slope term.

## 10.14 Line and point rasterisation

These registers are per-fragment in the sense that matters here: they persist,
they are Cougar state, and a *triangle* draw whose polygon mode draws edges or
vertices rasterizes them with the very same registers, so such a draw must carry
the block a lines or points draw would **[VENDOR]**.

### 10.14.1 Points

`CG_PTCTRL` (`0x2083`, word `0x61000008`) holds an integer diameter **minus
one** in the low byte; a smooth point sends 0 instead and selects a different
geometry routine. The kernel restricts the word to `0xff`.

```c
mode = raster->point_smooth ? 0u
			    : wc3c_point_integer(wc3c_point_size(raster)) - 1u;
```

### 10.14.2 Lines

`CG_LNCTRL` and `CG_LNSTPAT` (`0x2084`/`0x2085`) are loaded together by
`0x61000030`, and `CG_LNSMTHFILTER` (`0x2086`) separately by `0x61000040`.

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_primitive_raster_state_cull() */
mode = raster->line_smooth ? 0x80000000u
			   : wc3c_line_integer(raster->line_width) - 1u;
if (raster->line_stipple &&
    (raster->line_stipple_pattern & 0xffffu) != 0xffffu) {
	uint32_t factor = raster->line_stipple_factor;

	if (factor < 1u)
		factor = 1u;
	else if (factor > 255u)
		factor = 255u;
	mode |= (factor - 1u) * 0x2000u | 0x40000f00u;
}
```

| `CG_LNCTRL` field | Meaning |
|---|---|
| bit 31 | smooth (antialiased) line |
| bit 30, bits 11:8 | line stipple live, emitted as the single term `0x40000f00`; its individual fields are not decoded |
| bits 20:13 | stipple repeat factor − 1 |
| bits 7:0 | integer width − 1, on the **non-smooth** arm only |

`CG_LNSTPAT` carries the 16-bit stipple pattern in its low half.

The Cougar **restarts the stipple counter at every segment** of a `GL_LINES` packet, as GL requires for
independent lines, and the repeat factor is exact: a 12-pixel first segment leaves the second starting
on an "on" run under pattern `0x00ff`, factor 1 and 2 alike **[HW]**
(`drm-wildcat/tests/probe/glwclstipple.c`). Under a native `GL_LINE_STRIP` packet it does not
restart: the phase crosses the joint as GL requires for a strip **[HW]** (`wc3dline`'s stipple arm,
[§9.9.8](09-geometry-engine.md#998-points-and-lines)); whether a new packet restarts it is unmeasured.
The reference driver draws stippled `GL_LINES` with this stipple and keeps the draw module's stipple
stage for three cases: strips and loops (the stage cuts each dash at a fractional position, which
the native strip has not been compared with, and a strip split across packets would need the phase
carried), smooth lines (the stage cuts a dash at a fractional position and the smooth line's
end coverage feathers it, where the Cougar switches whole pixels — Piglit `line-smooth-stipple` probes
the feathered ends), and multisampling (unmeasured).

### 10.14.3 An antialiased line has no width

`__C3ValidateRasterizationRegisters@00102f30` ORs the width into the line raster
mode **only** on the `bLineSmoothEnabled == 0` arm — the vendor takes no width
for a smooth line **[VENDOR]**. Measured, widths 1, 2 and 3 give an identical
one-pixel coverage profile while the aliased control honours width 3 **[HW]**.

`CG_LNSMTHFILTER` selects how that single pixel of coverage is distributed:

| Value | Distribution across three rows |
|---|---|
| `0x00000000` | 1.00 on the centre row |
| `0x00008991` | 0.19 / 0.62 / 0.19 |

Both total 1.0 **[HW]**. Zero is the unconfigured vendor default
(`WCPreInit@00018f23` initialises the DDX's AA-line quality to zero; `0x8991` is
selected only by an explicit configuration option), and it is what the reference
driver sends, because concentrating the coverage on the centre row is what
coverage- and stipple-based conformance tests ask for. The kernel accepts either
value on a smooth line and only zero on an ordinary one; module parameter
`line_aa_quality=1` forces `0x8991` for a comparison.

## 10.15 Multisampling

### 10.15.1 `CG_MSCTRL` (`0x20c0`, word `0x63010000`)

| Bit(s) | Field |
|---|---|
| 31 | no stencil buffer |
| 30 | alpha to one |
| 26 | alpha to coverage |
| 25 | sample-coverage invert |
| 24 | sample-coverage enable |
| 23:16 | sample-coverage value (UNORM8) |
| 1 | multisample enable |

**[VENDOR]**. Bit 31 is set by the RHEL3 clear producer `ICDClear` when the
request has no stencil bit, and by the context initialiser
`WCRendInitializeContext` for a four-sample visual whose
`bHaveStencilBuffer` is 0 — hence its reading as "no stencil buffer".

The disabled 4× base word is `0x800021ed` and its live word
`0x800021ef`. The corresponding 8× words are `0x000011dd`/`0x000011df`,
and the 16× words are `0x000001cd`/`0x000001cf`; each live word adds bit 1.
The rest of these words is transcribed from the RHEL3 context initialiser
`WCRendInitializeContext@0004ef2e`, not decoded (§10.23). The kernel checks
the base for the selected count and permits only the bounded state bits:

```c
/* drm-wildcat/wildcat_main.c, the CMD_STATE_MULTISAMPLE arm */
u32 variable = BIT(1) | GENMASK(26, 16) | BIT(30);
...
if ((msctrl & ~variable) !=
    wc3d_msaa_mode_disabled(validation->msaa_samples))
	return -EINVAL;
```

Words observed live on hardware **[HW]**: `0x800021ef` enabled, `0x818021ef`
with sample coverage at 0.5, `0x840021ef` with alpha-to-coverage.

### 10.15.2 The 43-word state frame

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_multisample_control() */
wc3c_put(s, WC_CG_PACKET_HEADER(39));
wc3c_put(s, WC_CG_ENVELOPE_OPEN_TOKEN);
wc3c_put(s, WC_CG_ENVELOPE_OPEN);
wc3c_put(s, WC_CG_WAIT);
wc3c_put(s, wc3c_route_word(units));
wc3c_put(s, WC_CG_LOAD(0x63, CG_MSCTRL));
wc3c_put(s, msctrl);
wc3c_put(s, 0x6c000000);
for (i = 0; i < 32u; i++)
	wc3c_put(s, 0x00000000);
wc3c_put(s, WC_CG_PACKET_HEADER(2));
wc3c_put(s, WC_CG_ENVELOPE_CLOSE);
wc3c_put(s, WC_CG_ENVELOPE_CLOSE_TOKEN);
```

The 32 words after `0x6c000000` are the transparency-dither image, fixed at zero
for an RGBA8 path — the producer's default table. Opcode `0x6c` is *not* in the
Solaris command validator's opcode table, so its destination register is
unknown; the block is emitted because the vendor emits it (§10.23).

### 10.15.3 The geometry-side selectors

Live multisampling replaces the Tomcat raster- and clip-output selectors
**[VENDOR]**:

| Selector | Ordinary | Multisample |
|---|---|---|
| raster output | `0xb4` | `0xb7`, `0xb8` flat-shaded, `0xb9` with polygon offset |
| clip output | `0x8f`/`0x91`/… | `0x9e`, `0x9f` with polygon offset |

and the execution function is pinned to one of `0x1a`, `0x1b` or `0x21`
depending on the texture state (`wc3c_emit_multisample_functions()`, and the
kernel's `wc_cmd_msaa_execute_function()`). Both faces get the same value.

### 10.15.4 Alpha to coverage consumes source alpha

`CG_MSCTRL` bit 26 makes the fragment stage read source alpha even when neither
blending nor the alpha test does. RHEL3 carries the operation in the register
but omits it from its own alpha-output flag, so its vertex mode can incorrectly
remain RGB **[VENDOR]**. The reference driver sets the derived predicate
(`struct wc3c_fragment_state::sample_alpha_to_coverage`) and the kernel couples
the resulting RGBA vertex mode back to the trusted state bits — checking again
at the primitive, which also closes a stream that tried to change `CG_MSCTRL`
after its fragment frame.

### 10.15.5 What is exposed, and what is not

The reference driver exposes multisampling for bounded native-window drawables:
four samples at 1024×768, and eight or sixteen at 640×480, all
double-buffered XRGB without stencil. Four-sample RGBA8 with destination
alpha is also measured at 640×480 (ABI 1.106). The 8× and 16× stores need 129 and
258 MiB respectively at 1024×768, beyond the Blade's 128-MiB BAR0; the
enable ioctl checks the live mode and reserved ranges.
The multisample store, its pitch, block count, jitter tables and routing are all
kernel-derived; userspace supplies only `samples = 4`, `8`, `16`, or `0` through
`DRM_IOCTL_WILDCAT_MSAA`, and ownership is exclusive to one file. Destination
alpha is exposed only for the measured four-sample RGBA8 window. Its
`CG_PLSCTRL` mode, RGBA write mask and `CGClearMS` clear have a hardware
pixel witness (`findings/final_push/08_msaa_destination_alpha_2026-11-01.md`).
Stencil remains refused. A 4× stencil experiment acquired the native store but
wedged the engine on the first native draw in two focused runs, including a
revision limited to the vendor's full colour+depth+stencil clear. The experiment
was reverted to ABI 1.106; see
`findings/final_push/08_msaa_stencil_wedge_2026-11-01.md`.
An FBO bind releases the window store. Reacquiring it in the same frame
initializes new samples: the next native draw changed an untouched window
pixel even though an immediate resolved readback had passed **[HW]**. A Mesa
fallback that preserved that pixel lost fractional sample coverage, because
softpipe refuses multisample resources. It was reverted. The failing focused
probe and both runs are in
`findings/final_push/08_msaa_fbo_transition_2026-11-02.md`. Native MSAA
beside an FBO needs a proved store suspend/resume lifetime that retains
per-sample colour and depth.

The store planner is `wc3d_plan_msaa_store()`; the frames are
`wc3d_build_msaa_clear()` (30 words), `wc3d_build_msaa_state()` (43) and
`wc3d_build_msaa_cleanup()` (34). Teardown restores execution function `0x10`,
the routing and every saved register before releasing ownership; file close and
modeset force that ordered teardown, and an unknown restoration state wedges the
engine rather than publishing ordinary state over live resolver routing. ⚠ A
wedged engine cannot be recovered from software on this board — see
[§3](03-probe-init-and-safety.md); the cost of finding out is a power cycle.

### 10.15.6 Cold initialization and X resolve association

Handoff 10 exposed a first-use ordering defect: the first native SYSTEM image
(`0x6400f3ff`) writes zero at array operands `0x023` and `0x024`, the grouped
`CG_MSBUFRDBASE` and `CG_MSBUFWRTBASE` registers. Enabling MSAA before this
bootstrap allowed the first draw to overwrite the live store bases. A warm
acquisition passed, but the cold quad comparison differed at 7417 row pixels,
with strip maximum difference 213 **[HW]**.

`wc_msaa_enable_locked()` now completes first-use geometry initialization
before snapshotting/initializing the store and its routing. The cold probe
then has zero quad-row differences and strip maximum 1, and retains ownership
through eight swaps. The gate runs it immediately after X's modeset as well
as in its original later position. Evidence:
`findings/final_push/10_cold_msaa_fix_2026-11-03.log`.

For ABI 1.107 X presentation, Mesa associates the shared single-sample resolve
buffer with its producer. `wildcat_native_msaa_resolve()` checks the live
native sample count, including 8 and 16; its former hard-coded four-sample
check let X present stale shmem for the other counts. The focused 8x/16x swap
probe now checks three displayed colors, retained ownership and exact MSCTRL
on every frame (`10_msaa_swaps_fixed_2026-11-03.log`). Accepted with the
full handoff-10 gate/Piglit pair, `h10x11final-20261103`; see
`findings/final_push/10_acceptance_2026-11-03.md`.

## 10.16 Clears

### 10.16.1 The ordinary fragment clear

A full-target clear is a 24-word packet: three register groups and one
rectangle fill, transcribed word for word from the vendor's clear producer
**[VENDOR]** (`wc3d_build_fragment_clear_masked()` in
`drm-wildcat/wildcat_3d_bootstrap.h`, from RHEL3 `ICDClear@00010dd4` →
`CGClear@00011d6a` / `CGClearPbuffer@00012291`):

| Word | Meaning |
|---|---|
| `0x00400017` | packet header, 23-word body |
| `0x5b000002`, `0x5a000000` | envelope open |
| `0x54ff00ff`, `0x5c0000ff` | broadcast routing, all-Cougar load routing |
| `0x61081001` | `CG_GCR`, `CG_DEPTH`, `0x2093` |
| … | geometry mode 0, clear depth (or 0), clear colour (or 0) |
| `0x6300c280` | `CG_ADTSTCTRL`, `CG_STEN`, `CG_DLCTRL`, `CG_IMGWRTMASK` |
| … | `0x80000000` iff depth is cleared, the `CG_STEN` word, `0x00330000`, the colour mask (or 0) |
| `0x64000303` | `CG_WNDORG`, `CG_DSKTPCLPCTRL`, `CG_MSKCTRL`, `CG_PLSCTRL` |
| … | 0, 0, the target's mask control, the target's **clear** mode |
| `0x11000000` | Rectangle2D fill |
| `0x00000000` | origin |
| `(height << 16) \| width` | extent |
| `0x5a000001`, `0x5b000001` | envelope close |

Which buffers are cleared is expressed by which payloads are non-zero, and by
the write masks: a buffer that is not being cleared gets a zero `CG_IMGWRTMASK`
lane set, a zero depth-write bit, or a zero `CG_STEN` mask byte.

The clear changes routing and fragment state, so a caller must re-emit the
target's dynamic preamble before ordinary geometry.

### 10.16.2 The clear interface

`DRM_IOCTL_WILDCAT_CLEAR` carries colour, depth and stencil in one request:

```c
/* drm-wildcat/wildcat_drm.h */
struct drm_wildcat_clear {
	__u32 size;
	__u32 flags;		/* COLOR_MASK_VALID, ALPHA_BUFFER */
	__u32 buffers;		/* COLOR | DEPTH | STENCIL */
	__u32 color;		/* canonical XRGB/ARGB8888 */
	__u32 depth;		/* UNORM32, converted to the native range */
	__u32 color_mask;	/* canonical AARRGGBB byte mask */
	__u64 out_sequence;
	__u32 stencil;		/* clear value, 0..255 */
	__u32 stencil_mask;	/* write-enable mask, 0..255 */
};
```

Rules the kernel enforces, all of which fall out of the register semantics:
a value whose buffer bit is absent must be zero; the colour mask must be
lane-valid; without an alpha buffer the colour's top byte and the mask's top
lane are forced opaque and writable; and **a stencil clear whose mask is zero
writes nothing and is refused** rather than issuing a DMA that cannot have an
effect (the stencil planes are 8 bits — the modeset allocates one byte per pixel
at `CG_STENBUFBASE`).

The operation covers the whole drawable. A scissored clear stays a userspace
fallback, and in a GL state tracker that usually means it arrives as a quad
draw with every colour channel masked off — which is a *depth-only draw*, not a
partial mask, and must be expressible or the depth buffer never gets cleared at
all (`wildcat_vbuf_fragment_state()`).

### 10.16.3 The multisample clear

The multisample consumer inserts `CG_MSCTRL` into the fragment group
(`0x6301c280` instead of `0x6300c280`) and emits a **pair** of primitives: a
relative `0x13800000` multisample-store clear on the alpha routing, then an
absolute `0x11000001` colour fill on the colour routing — 30 words in total
**[VENDOR]** (`wc3d_build_msaa_clear()`, from the vendor's `CGClearMS`).

## 10.17 The hardware fast clear

### 10.17.1 What it is

The fast clear does not write pixels. It arms five dedicated bank-0x64 registers
and **tags** the control planes with a `0x13` ControlPlanesFill, deferring the
actual fill; the tagged pixels then read as the clear values without the memory
traffic. Measured cost at 1920×1080: 0.233 ms against 2.176 ms for the ordinary
full-surface fill **[HW]**.

The five registers are a contiguous run `0x20d6`-`0x20da`, so the group word is
`0x6407c000` — byte-identical to what the RHEL3 clear producer
`ICDClear@000113db` emits, with payload order
`enable / colour write mask / colour / depth / stencil` **[VENDOR]**. The
Solaris producer `ogl_ifb_fast_clear@0011c684` and the jfb power-management
replay `ifb_restore_fastclear@0011b3e4` prepend `CG_PLSCTRL` (bank-0x64 bit 9)
to the same run, giving `0x6407c200`; because 9 < 14 the colour mode is then the
*first* payload word, which a reader transcribing the Solaris stream must expect
**[VENDOR]**. Their names are attested independently in the Solaris kernel
driver, whose power-management save routine `ifb_save_fastclear@0011b25c` passes
the strings `"cougar->FastClearEnable"` … `"cougar->FastClearStencil"` against
display-register offsets `0x358`..`0x368` — exactly this run **[VENDOR]**.

`CG_FASTCLREN` carries bit 31 as a base/global enable the vendor seeds once, bit
8 as the depth enable, and bits 7:0 as a stencil plane mask **[VENDOR]**.
**On this board the register rests at `0x80000000`** — read twice back to back on
an idle board, with `CG_FASTCLRIMGEN` at `0xffffffff` **[HW]** — so a disarm
should restore that value rather than the literal zero the RHEL3 cleanup sites
write, which would persistently change a register the driver never otherwise
sets.

### 10.17.2 The operation word is computed

The `0x13` ControlPlanesFill word is derived from the colour mode, not
hard-coded:

```c
/* drm-wildcat/wildcat_3d_bootstrap.h */
static inline wc3d_u32 wc3d_fastclear_op_word(wc3d_u32 color_mode)
{
	wc3d_u32 image_bit = (color_mode >> 24) & 1u;
	wc3d_u32 sel = 0u;

	if (color_mode & 4u)
		sel = image_bit + 1u;
	if (color_mode & 8u)
		sel += ((image_bit + 1u) & 1u) + 1u;
	return 0x13000000u | (sel << 10) | (sel << 18);
}
```

Bits 23:16 of a ControlPlanesFill are a per-plane write-enable mask and bits
15:8 the per-plane data byte; this is the data-equals-enable special case. The
arithmetic is the Solaris fast-clear producer's
(`ogl_ifb_fast_clear@0011c684`), and it reproduces exactly the two literals the
RHEL3 producer selects between (`0x13040400` and `0x13080800`) — which is what
licenses computing it instead of copying a constant **[VENDOR]**. The selector
must follow whatever colour mode the *fill* uses, or the tag lands in an image
the fill does not write.

### 10.17.3 The three frames

| Frame | Words | What it does |
|---|---|---|
| ARM | 38 | the ordinary clear's state groups, plus the `0x6407c000` register group, plus a `0x6e00007f` gradient block, with a `0x13` ControlPlanesFill in place of the `0x11000000` RectangleFill |
| FILL | 45 | the deferred fill, run twice (current image with the tag's armed enable, other image with nothing pending), then the disarm, then a restore of the fragment state it changed |
| QUIESCE | 12 | untag the control planes with the same enable byte and a data byte of zero, then disarm `CG_FASTCLREN` |

Words 3-18 of the ARM frame are byte-identical to the ordinary clear.

Three details are load-bearing:

* **the gradient block is required on this silicon.** The ARM frame emits
  opcode `0x6e` ("LoadFastClearGradiengRegs", the vendor's own spelling) with
  mask `0x7f` and seven flat words derived from the clear colour. The RHEL3
  producer gates the whole block on a hardware-configuration field being greater
  than 2, and this board reports 3 **[VENDOR]**. The seven register indices
  behind that mask are unknown in every binary read, so the exact mask and the
  exact words are emitted or nothing at all;
* **the FILL frame runs with `CG_IMGWRTMASK = 0`.** With no colour write mask
  the RectangleFill writes nothing directly; the only pixels it can reach are
  the ones the tag expands. That is the entire mechanism. Using a full
  `0xffffffff` mask instead repaints the whole frame and took most of a GL
  conformance run red **[HW]**;
* **the untag comes before the disarm.** Disarming the enable does not by itself
  untag the planes, and the vendor orders its cleanup the same way **[VENDOR]**.

The FILL and QUIESCE builders deliberately take only the saved tag and never a
render target, because they must remain emittable at teardown, modeset and
file-close time, when the target that armed the tag may already be gone.

### 10.17.4 Rule 1: materialize before every draw

**On this silicon a single primitive submitted while a tag is armed destroys the
whole tag plane, not just the pixels it covers** **[HW]**. It was measured as
every offscreen probe that left an undrawn background reading that background
back black while the geometry itself passed.

The rule is therefore blunt: materialize before *every* draw. In the reference
kernel the draw and copy ioctls call `wc_3d_fastclear_retire()` first.

Two attractive-sounding claims were tried on hardware and **refuted**: that
draws coexist with a live colour tag, and that a fill executed with the enable
still armed expands only tagged pixels. Neither holds; what makes the
materialize safe is the zero write mask of §10.17.3, not the armed enable.

### 10.17.5 Rule 2: a clear under an armed tag must merge or materialize

A `CLEAR` arriving while a tag is armed must either re-arm with the **union** of
the buffers, carrying the armed values for the buffers it does not itself clear,
or materialize the old tag first. Both failure modes were measured **[HW]**:

* an ordinary depth-only or stencil-only fill run under an armed **colour** tag
  leaves the tag's later expansion restoring RGB but **not** the alpha plane —
  the readback carries the alpha the previous draw wrote;
* a colour-only tag "superseding" a colour+depth tag drops the deferred depth
  clear: depth reads 1.0 where 0.25 was cleared.

The vendor never runs either shape: its clear producer materializes *before* any
clear that its fast-clear setup refused, and that setup refuses every clear
without the colour bit.

```c
/* drm-wildcat/wildcat_3d_bootstrap.h, wc3d_fastclear_merge():
 * 0 = the request may be armed as (possibly) merged, -1 = retire first. */
if (stencil_word ||
    (*buffers & ~(WC3D_CLEAR_COLOR | WC3D_CLEAR_DEPTH)) ||
    ((*buffers & WC3D_CLEAR_COLOR) && *color_write_mask != 0xffffffffu))
	return -1;
if (!(*buffers & WC3D_CLEAR_COLOR)) {
	*clear_color = armed->clear_color;
	*color_write_mask = armed->color_write_mask;
	*alpha_buffer = !(armed->color_mode & WC3D_FRAMEBUFFER_MODE_NO_ALPHA);
}
if (!(*buffers & WC3D_CLEAR_DEPTH) && (armed->buffers & WC3D_CLEAR_DEPTH))
	*clear_depth = armed->clear_depth;
*buffers |= armed->buffers;
```

The merge is byte-safe by construction: the ARM frame built from a merged
depth-under-colour request is word for word the ARM of the equivalent combined
colour+depth clear, which a host-side oracle asserts
(`drm-wildcat/tests/check_wc3d_fastclear.c`).

### 10.17.6 Who must materialize a tag

Measured, not assumed **[HW]**:

| Consumer | Must materialize? | Evidence |
|---|---|---|
| engine readback | **no** | an arm-only clear with no fill reads back as the clear colour, every pixel |
| scanout / present | **no** | with the colour existing only as a tag, the display produced signature values bit-identical to an ordinary fill's, against a passing positive control |
| a later full-target clear | only when it cannot re-arm | §10.17.5 |
| any CPU-visible consumer | **yes** | a raw aperture read does not resolve a tag (2048 of 2048 pixels differ) — so 2D operations, uploads, CPU mappings and the fbdev flush must see real planes |
| target/MSAA/double-buffer change, modeset, suspend, file close, teardown | **yes** | a tag must never outlive the target that armed it or the file that owns it |

Retiring at every present would cost an arm plus a fill on every frame and make
the whole feature a net regression, which is why the scanout row matters.

If the engine is gone, the tag is **dropped** rather than retried: the planes
are already unreachable, and keeping it armed would make every later consumer
retry a submission that cannot work.

### 10.17.7 What is refused, and the shipped policy

`wc3d_fastclear_tag_init()` refuses every shape neither vendor arms: colour is
mandatory; stencil is refused (the Solaris producer refuses it outright); an
explicit-base (pbuffer) target is refused; and a masked colour write is refused.
If the computed operation word would enable no control plane there would be
nothing to untag, so that is refused too.

The fast clear is **not free on a drawing workload**. Because a frame's first
draw must materialize — draining the ring behind a held swap and then running a
full synchronous fill on the client's critical path — arming unconditionally
cost a fill-bound benchmark 60.9 → 50.5 fps **[HW]**. The shipped policy is
therefore *auto*:

```
fastclear=2  arm the tag only while it pays: once a DRAW has had to materialize
             this context's tag, later clears go the ordinary route until a
             clear again survives to a present untouched   (default)
fastclear=1  always arm
fastclear=0  never arm — the reference arm for an A/B
```

`debugfs` reports the state as
`fastclear <auto|on|off> armed=N retired=N outstanding=N owner=P auto-skipped=N
draw-retired=N`.

### 10.17.8 What was deliberately not copied

Two vendor mechanisms are left alone **[INFERRED]**: the Solaris tag-expansion
self-blits (`0x33f01002` / `0x39001002` / `0x3b001002`), because they rest on an
inferred "a tag expands on read" semantic that no instruction in any binary
states; and the Solaris `0x130E0000` control-plane reset, because nothing
explains why it resets plane 1. Materialization is done by re-emitting the
deferred fill, which is correct by construction.

## 10.18 The accumulation buffer

### 10.18.1 The interface

Six typed operations — CLEAR, LOAD, ACCUM, RETURN, MULT, ADD — over a
kernel-derived accumulation base and pitch (`CG_ACCUMBUFBASE`). Userspace names
an operation, a rectangle and typed scalar data; it never supplies an address or
a command word (`struct drm_wildcat_accum`).

The operand is one already-translated IEEE-754 binary32 value, and the scale
family is the RHEL3 32767-full-scale one **[VENDOR]**:

| Operation | `factor_bits` |
|---|---|
| LOAD, ACCUM | `value × 0.50194544` |
| RETURN | `value × 1.9922483` |
| MULT | `value` |
| ADD | `value × 127.99609` |

The factors are exact ratios between the accumulation word, where 1.0 is 32767, and the 8.8
fixed-point colour path, where 1.0 is 255 × 256 = 65280: LOAD and ACCUM scale by 32767/65280,
RETURN by 65280/32767, and ADD by 32767/256. Each printed value is the binary32 rounding of its
ratio. The Solaris values 0.5 / 2 / 127.5 are the same family at 255×128 = 32640 full
scale; the 32767 family is the one under which the native store tracks
SNORM16 accumulation arithmetic.

CLEAR instead carries four signed values from `round(clamp(c,-1,1) × 32767)`;
RETURN alone carries a colour write mask. `x`/`y` are bottom-origin target
coordinates. A `context_cookie` distinguishes live GL contexts sharing one file:
CLEAR and LOAD may replace another cookie's complete store, incremental
operations may consume only their own, and a RELEASE flag drops ownership
without touching hardware.

### 10.18.2 One envelope for every operation

Every Solaris accumulation producer emits the **same** envelope — a 41-word
operation frame plus a 35-word inline normal-state restore inside one
PassThrough bracket — differing only in the blend word, the colour-mode rewrite
and the matrix/constant values **[VENDOR]**. The reference builder
(`wc3d_build_accum()`) reproduces it, with a kernel-owned binding record and a
scissor frame in front:

| Piece | Words | Content |
|---|---|---|
| stage bracket (open) | 11 | zero register 0 of the three `0x6d` texture-stage banks |
| bindings | 9 | `0x64000400` `CG_ACCUMBUFBASE`, `0x63008000` `CG_IMGWRTMASK` |
| scissor | 10 | `0x61000001` geometry mode with bit 20, `0x63000018` inclusive corners |
| operation | 41 | `0x61081001`, `0x63004680`, `0x64000200`, `0x66000001` + 16 matrix + 4 constants, then `0x33f01008` whole-drawable copy |
| restore | 35 | the same groups with the reset-image values and an identity matrix |
| stage bracket (close) | 11 | restore the three stage words |
| mask restore | 7 | `CG_IMGWRTMASK` back to `0xffffffff` |

`0x63004680` selects `CG_ADTSTCTRL`, `CG_STEN`, `CG_BLNDCTRL`, `CG_DLCTRL`.
`0x66000001` is the colour-matrix bulk load: the matrix diagonal carries the
operand and the four constants carry an additive bias. The whole-drawable copy
is bounded by the hardware scissor rather than by its own rectangle, exactly as
every Solaris producer does.

The stage bracket is raster-copy hygiene against a live texture combiner, not
part of the arithmetic — LOAD and RETURN worked without it **[VENDOR]**.

### 10.18.3 Why the Solaris form and not the RHEL3 one

The three RHEL3 forms that rest with `CG_GCR = 0x10` and `CG_BLNDCTRL = 0` —
RETURN, MULT and ADD — **wedge this engine**: the DMA retires and the fragment
finish answers, but the engine never reports done again and the next 2D
transition hangs. ⚠ There is no software recovery from that state on this board
— see [§3](03-probe-init-and-safety.md) — so a wedge costs a power cycle and the
RHEL3 resting values must not be tried "just to see". The Solaris forms, which
carry `CG_GCR = 0x0c000010` and a live blend word, do not; eight arms for eight
on hardware **[HW]**.

| Operation | RHEL3 `CG_GCR` / `CG_BLNDCTRL` | Solaris `CG_GCR` / `CG_BLNDCTRL` | colour-mode term |
|---|---|---|---|
| LOAD | `0x0c000010` / `0x11` | `0x0c000010` / `0x11` | `\| 0x18` |
| ACCUM | `0x0c000010` / `0x1111` | `0x0c000010` / `0x1111` | `\| 0x18` |
| RETURN | `0x10` / `0` | `0x0c000010` / `0x11` | `\| 0x600` |
| MULT | `0x10` / `0` | `0x0c000010` / `0x11` | `\| 0x618` |
| ADD | `0x10` / `0` | `0x0c000010` / `0x11` | `\| 0x618` |

The Solaris `CG_GCR` term is unconditional: the builder ORs `0x0c000010` into
the scissor-bearing geometry mode for **every** operation before the per-op
switch (`wc3d_build_accum()`), and only the blend word varies.

Colour-mode `0x618` selects the accumulation buffer as both read source
(`0x600`) and write destination (`0x18`). Every vendor operation that *writes*
the accumulation buffer carries `CG_GCR` bit 26/27 and a live blend word —
RHEL3's own LOAD and ACCUM included — except RHEL3's MULT and ADD. That is a
correlation the hardware confirms, not a proved mechanism (§10.23).

### 10.18.4 The vertical mapping has two halves

Both halves are invisible on a full-target rectangle with uniform content, and
both were measured **[HW]**:

1. the engine's copy is **mirrored inside the drawable** (the `0x33f01008` word
   carries the backwards-Y direction), so the caller must convert the GL
   rectangle into bottom-origin device rows and add the framebuffer's placement
   before handing it to the kernel — which must then use that rectangle
   verbatim. The conversion is the readback path's own expression,
   `hw_y = y_off + (flipped ? y : fb_height − y − height)`, where `flipped` is
   true for a drawable the state tracker inverts (a window) and false for one it
   does not (an offscreen target); mirroring a flipped drawable a second time
   puts the rectangle at the wrong end. With the kernel flipping the
   already-placed rectangle again, a 400×200 window's RETURN wrote rows 0-199
   while the window's pixels lived at rows 568-767;
2. the copies reach the accumulation surface with the row order **inverted
   relative to the colour surface**. That is what lets an accumulate update in
   place while a RETURN reads the accumulation row for the colour row it writes.
   The CLEAR is a Rectangle2D primitive addressing the surface directly, not a
   copy, so it must carry the inversion itself:

```c
/* drm-wildcat/wildcat_3d_bootstrap.h, wc3d_build_accum(), the CLEAR arm */
fill_xy = ((target->height - y - height) << 16) | x;
```

### 10.18.5 CLEAR keeps the RHEL3 form

CLEAR packs the four signed-15 values into two words and fills them with a
Rectangle2D primitive (26 words), rather than using the Solaris float-bias path
— because on hardware that path returned the **absolute value** of a negative
component: a −0.25 clear read back as +0.25 **[HW]**. The raw fill keeps the
sign. Negative ADD and MULT operands use software replay for the same reason.

RETURN alone carries a colour write mask, which reaches the engine through
`CG_IMGWRTMASK` (the Solaris producer `ogl_ifb_return_accum` writes exactly that
register); a drawable without an alpha buffer returns opaque alpha through a
bias of 255.0f and a zero matrix diagonal instead of the accumulation alpha
**[VENDOR]**.

One alternative was measured and rejected: the explicit-rectangle RHEL3 copy
(`0x33f01000` with destination = source = the rectangle) placed correctly but
changed the arithmetic of the accumulate operations, so the vendor's own copy
shape is what the builder emits **[HW]**.

### 10.18.6 Native authority and deferred software replay

Mesa now calls the typed native operation before touching its signed-16
renderbuffer. A successful call makes the hardware accumulation store the
source for subsequent native operations and RETURN. Core Mesa records those
operations on the accumulation renderbuffer and replays them into signed-16
storage only when a later operation cannot use the engine. CLEAR, ADD and MULT
record their scalar inputs; LOAD and ACCUM also snapshot the colour samples at
call time, so a later colour draw or clear cannot change the replay input. A
full CLEAR or LOAD replaces earlier entries. The journal materializes after
64 operations or 32 MiB of source samples, bounding memory without changing
the native path. It is discarded when the renderbuffer is reallocated or
deleted.

Negative ADD/MULT, MSAA, a different colour read buffer and mappings the
driver cannot address still use software. Native LOAD/ACCUM currently copy the
source colour into the journal on the CPU, so this change removes the signed-16
arithmetic and RETURN write from the common native path but does not remove
all CPU traffic. The replay reproduces Mesa's signed-16 arithmetic; it cannot
read the engine's private accumulation store or promise bitwise equality with
the hardware's intermediate rounding. The callback refuses a partial initial
CLEAR or LOAD because untouched pixels would have no defined owner.

On a software RETURN, the driver resolves a deferred colour clear, flushes
softpipe's tile cache and reads a native-owned destination colour buffer before
core Mesa writes it. This preserves colour channels masked by RETURN and
pixels outside its rectangle. The software colour pack/unpack uses the linear
format when `GL_FRAMEBUFFER_SRGB` is disabled, matching the native colour
bytes. The [dated acceptance](../findings/final_push/07_accum_authoritative_2026-10-31.md)
covers positive native operations, negative fallback, source capture after a
colour clear, scissored replay, masked RETURN and unchanged outside pixels.

## 10.19 The indexed LUT transports

Six indexed port pairs sit **above** the last bank window at `0x20e4`-`0x20ef`,
so they cannot be reached by a bank bit. They are loaded by fixed-length bulk
opcodes whose lengths come from the Solaris command validator's own table,
except for the one row noted below **[VENDOR]**:

| Opcode | Table | Ports | Length (header + payload) |
|---|---|---|---|
| `0x65` | pipeline colour table | `CG_PIPECLRTBLINDX`/`DATA` | `0x101` = 1 + 256 |
| `0x66` | colour matrix | `CG_CLRMTRXINDX`/`DATA` | `0x15` = 1 + 20 (16 matrix + 4 constants) |
| `0x67` | polygon stipple | `CG_PLGNSTPINDX`/`DATA` | `0x21` = 1 + 32 |
| `0x68` | fog table | `CG_FOGTBLINDX`/`DATA` | `0x21` = 1 + 32 |
| `0x6a` | jitter offsets | `CG_JTROFFTBLINDX`/`DATA` | `0x81` = 1 + 128 |
| `0x6b` | jitter shuffle | `CG_JTRSHFLTBLINDX`/`DATA` | `0x41` = 1 + 64 (not from that table) |

`0x69` and `0x6c` are absent from that validator table, so their lengths are not
independently attested. The jitter-shuffle port is nevertheless reachable from
the command stream: the reference kernel uploads its 64-word table as
`0x6b020000` inside the multisample store's PassThrough frame
(`wc_msaa_init_store_locked()` in `drm-wildcat/wildcat_dma.c`, replaying the
vendor's `CGJitterShuffleTable@00048a60`) **[VENDOR]**, and that frame is what a
working four-sample visual runs **[HW]**. The two jitter uploads are the same
shape one opcode apart — `0x6a020000` + 128 words and `0x6b020000` + 64 words —
and the low half of both operands, `0x020000`, is undecoded. (The multisample
state frame also emits a `0x6c` block of 32 words, §10.15.2, which the same
table does not describe.)

Four of these transports appear in the reset image with neutral payloads: the
polygon stipple as 32 words of `0xffffffff`, the fog table as 32 zero words, the
colour matrix as the identity (`0x3f800000` at stride 5) plus four zero
constants, and **two** 256-entry pipeline colour tables (headers `0x65020000`
and `0x65010000`) zero-filled. The two colour-table headers differ in bit 17
versus bit 16; what those bits select is not decoded.

Only two of the six are driven from GL state by the reference driver: the
polygon stipple (§10.12) and the fog ramp. A fog ramp entry is
`level | (level_n − level_{n+1}) << 16` — a 10-bit fog factor (`0x3ff` = 1.0)
with the delta to the next entry in the high half, so the hardware interpolates
32 linear segments; the invariant `slope[i] == level[i] − level[i+1]` holds for
every i < 31 in all three vendor tables, which is what proves the packing rather
than assuming it **[VENDOR]**. The kernel checks that invariant on every
submitted ramp, because garbage there would be interpolated straight into every
fragment. The fog colour goes to `CG_FOGCTRL` and the coordinate is computed in
the geometry engine ([§9](09-geometry-engine.md)).

The colour matrix is written only by the accumulation builder (§10.18.2).

## 10.20 Registers not driven, and features deliberately refused

### 10.20.1 The audit

A machine-checkable audit of which Cougar registers the reference driver drives
lives at `drm-wildcat/tests/regaudit.py`; it parses the register header so it
cannot disagree with it. Two caveats apply to every classification it prints.
**Read its `role_for()` before quoting one**: the role is assigned per *file*,
so a register driven only from the kernel's frame builders — the fast-clear
five, the pixel-zoom pair — is reported as bootstrap-only even though live code
computes its value. And the audit decodes raw 32-bit literals, so a constant
that merely *looks* like a bank load is credited as one: `0x63adc42b` and
`0x62fc4c5b` are entries of the multisample jitter tables in
`drm-wildcat/wildcat_dma.c`, not command words, and every register whose only
"producer" is one of those two — `0x20c2`, `0x20c3`, `0x20c5`, `CG_TXTSETUPPTR`
(`0x20ae`) and `CG_TXTSETUPCTRL` (`0x20af`) — is in fact never written.

Registers in the four bank windows that no GL call and no 2D path can reach:
`CG_USRCLRIMGCLMPLOW`/`HIGH`, `CG_TXTS`/`T`/`R`/`Q`, `CG_BGCLR`, `CG_SPECCLR`,
`CG_FOGFACTOR`, `CG_CLRTST2CTRL`, `CG_BLNDREF`, `CG_BLNDMASK`, the three
desktop-clip LOW/HIGH pairs, `CG_PIXELBUFWRTBASE` and `CG_PIXELBUFRDBASE`, and
the unnamed holes `0x2097`, `0x20c1`, `0x20c4`, `0x20c6` and `0x20dc`-`0x20df`
**[INFERRED]**.

### 10.20.2 What a search of nine binaries found

| Register | Verdict |
|---|---|
| `CG_CLRTST1CTRL` `0x20b5` | **it is the 2D colour key.** Its only producer in nine binaries is the DDX's `wcSetTransparencyColor@0x17eae`, which emits `{0x63000020, colour & 0xffffff \| 0x02000000}` for XAA transparent stipple and tile blits. Bits 23:0 are the key colour; bit 25 reads as the compare enable — **inferred from the default-off/enable-on pattern, not proved.** There is **no disable path anywhere**, so the key stays programmed after the first transparent blit **[VENDOR]** |
| `CG_CLRTST2CTRL` `0x20b6` | **no producer** in any of nine binaries; only the bulk default-state word writes it, with `0x07000000`. Function unknown |
| `CG_USRCLRIMGCLMPLOW`/`HIGH` `0x2088`/`0x2089` | the `GL_INGR_color_clamp` MIN and MAX clamps of the *pixel-transfer* path, loaded as a pair by `0x61000300`, one byte per channel with red in bits 7:0, armed only when a clamp is non-default. Three emitters, all in the pixel path **[VENDOR]** |
| `CG_BLNDREF` `0x20bc`, `CG_BLNDMASK` `0x20bd` | written only by the bulk default-state words; exhaustive sweeps find no producer. Their existence is what makes a split RGB/alpha blend equation look feasible, and their silence is why it is refused (§10.8.4) |
| `CG_TXTSETUPPTR` `0x20ae` | **nothing** writes it, in any vendor binary or in the reference driver — nor `CG_TXTSETUPCTRL` (`0x20af`), which is in exactly the same position. The register audit reports both as driven, from `0x62fc4c5b`; that word is a payload entry of the multisample jitter-shuffle table, not a bank load (§10.20.1). They are the only two *named* registers in the four bank windows with no producer at all; the unnamed holes of §10.20.1 have none either |
| `0x20c7` | an unnamed hole that **is** driven: it is the `0x63800000` flush trailer both vendors emit (§10.2.3) |

### 10.20.3 `CG_TXTENVBLNDCLR` is not the environment colour this stack drives

`0x20b1` belongs to the single-unit texture-environment pipeline. The texture
environment colour the reference driver programs travels in the per-stage `0x6d`
records instead; see [§11](11-textures.md). Listing `0x20b1` as "the
environment colour" is a trap the register names invite.

### 10.20.4 `GL_DITHER`: a citable negative

Dither is **geometry-mode bit 28**, not a `CG_DLCTRL` field. RHEL3's gate has
one unconditional zero writer, leaving its enable arm dead. Solaris
`ogl_ifb_eval_dither@0012b63c` independently proves the bit: it sets or clears
`0x10000000` in the word loaded through `0x61000001`, but returns before the
write for a 32-bit draw or read drawable **[VENDOR]**. The reference driver
supports only 32-bit visuals, so it does not enable this bit. The kernel's
permitted geometry-mode mask (`0x0f9c0001`) keeps it excluded. On an RGBA8
target, not dithering is conformant OpenGL.

### 10.20.5 Summary of refusals

| Refused | Because |
|---|---|
| two-sided stencil | one control register, one vendor state tuple (§10.7.4) |
| separate RGB/alpha blend equations | one equation field written twice; no producer for the registers that would carry a second (§10.8.4) |
| blending together with a logic operation | the vendor emits no blend word at all under a logic op, and GL agrees (§10.8.5) |
| a partial RGB colour mask without the write-mask register | no expressible form (§10.10.4) |
| `GL_DITHER` | Solaris's proven bit is unused on 32-bit visuals (§10.20.4) |
| stencil with multisampling | no independently validated multisample form (§10.15.5) |
| fast clear of stencil, of a pbuffer target, or with a masked colour | neither vendor arms those shapes (§10.17.7) |

## 10.21 State persistence, and the 3D-to-2D boundary

### 10.21.1 A register with no enable bit outlives the process

`CG_DLCTRL` and `CG_PLYGNCTRL` have no enable bit of their own: whatever was
written last stays live until something overwrites it — **across processes**.

Measured **[HW]**: a probe that exited with a polygon stipple armed left every
GL client started afterwards on that machine stippled; the next probe then
reported 16 of 16 logic-operation failures, with `GL_NOOP` "passing" because its
expected answer *is* the destination colour. Only an explicit cross-process
check could have caught that.

The rule is therefore: **arm every previous-state tracker at context
initialisation**, so the first frame of every context writes each persistent
register group to a known default whether or not this client wants the feature.

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_cs.c, wildcat_cs_init() */
cs->texture.prev_enabled = 1;
cs->texture.prev_wrap = ~0u;
cs->poly_stipple.prev_enabled = 1;
cs->logicop_prev = true;
```

That one-time cost makes the state something the driver owns rather than
something it hopes about. The same discipline is why the fast-clear disarm
restores the *measured resting value* of `CG_FASTCLREN` rather than a literal
zero (§10.17.1).

### 10.21.2 The boundary with the 2D engine

A 3D context that leaves logic op, stencil or a write mask armed cannot corrupt
the following 2D operation, and this was verified rather than assumed
**[VENDOR]**:

* the 2D machine-state restore writes `CG_GCR = 0` — clearing both the
  stencil-test bit and the dither bit — plus `CG_STEN = 0`,
  `CG_DLCTRL = 0x00330000` and `CG_IMGWRTMASK = 0xffffffff`, in its
  `0x6301c280` group (`wc_2d_machine_state_jfb()` in
  `drm-wildcat/wildcat_regs.h`);
* independently, **every** 2D producer writes `CG_DLCTRL` itself — the ROP fill
  and blit through the shared fragment group, and the fill and copy helpers
  through `WC_CG_LOAD(0x63, CG_DLCTRL)`.

See [§5](05-2d-engine.md) for the 2D engine itself. The one thing 2D must **not**
reclaim is the alpha plane (§10.9.3).

## 10.22 Instruments and run-time switches

Each feature in this chapter is separately switchable at run time so that two
behaviours can be compared on **one** build, which is the only way to attribute
a change honestly.

Client-side (environment variables read once, in the reference Mesa driver):

| Variable | Default | Effect |
|---|---|---|
| `WILDCAT_PSTIPPLE` | true | hardware polygon stipple |
| `WILDCAT_LOGICOP` | true | hardware colour logic operations |
| `WILDCAT_STENCIL` | true | hardware stencil test |
| `WILDCAT_SHADOW_DEPTH` | false | keep filling the software shadow depth/stencil surface on every clear (measured at 14.1% of a frame in one game) |
| `WILDCAT_SHADOW_COLOR` | false | keep the unconditional software colour clear |
| `WILDCAT_DEPTH_FUNC` | unset | replace every depth compare, to tell "the depths differ" from "this compare is encoded wrong" |
| `WILDCAT_FORCE` | unset | bisect a draw's state: `nodepth`, `nodepthwrite`, `specdepth` (drops depth writes only while the depth test is off), `noblend`, `nowrap` |

Kernel-side module parameters: `fastclear` (§10.17.7), `fastclear_probe` (an
arm/fill/quiesce ladder, default 0: 1 = quiesce only, 2 = arm + fill + quiesce,
3 = arm + quiesce, and **4 = arm only, deliberately NOT retired** — the
diagnostic that leaves a tag outstanding across the ioctl and must be followed
by a mode-1 clear, never enabled as a production path and never left set across
a modeset or a module unload), `alpha_buffer`,
`line_aa_quality` (§10.14.3), `readback_engine`, `occlusion_probe` and
`msaa_probe`.

Two layers of testing are worth reproducing, because a single verdict from a GL
test cannot say which of several transforms moved:

* **direct-ioctl tests** that pin the hardware rule with no GL, no state tracker
  and no window system — `wc3ddepth`, `wc3dstencil`, `wc3dlogicop`,
  `wc3dstipple` in `drm-wildcat/tests/`;
* **host oracles** that transcribe the vendor evidence *independently of the
  builders*, so one changed word fails a build rather than a board —
  `check_wc3d_fastclear`, `check_wc3d_accum`, `check_wc3d_msaa`,
  `check_wc3d_client`.

One trap is worth stating explicitly: **a native-path result is only quotable if
the run's own statistics show the draws actually went out** **[HW]**. A renderer
string is fixed at install time, and a probe once reported 17 passes while every
draw had diverted to software because the display had blanked. Count the native
batches, not the passes. See [§15](15-testing-and-instruments.md).

## 10.23 Open questions and unverified items

**Settled from the code and the binaries:**

* **The reset image's word `0x025`.** Decoded through the bank formula, word `0x022` of the
  captured system state is `CG_PLSCTRL` — the framebuffer-mode register whose bit 31 is the no-alpha
  selector, and the word the Solaris default-state routine initialises as the colour mode
  (`aStateWords08[0x22] = 0x02000004`) — and word `0x025` is `CG_FASTCLREN`. Clearing bit 31 of
  word `0x025` for an alpha-bearing target has no effect on stored alpha **[HW]**: destination
  alpha comes from the typed `CG_PLSCTRL` loads
  ([§10.9.2](#1092-cg_plsctrl-0x20d1-word-0x64000200-and-the-no-alpha-bit)), and that write clears
  the fast-clear enable instead. Program the framebuffer mode through the typed load and replay the
  reset image unmodified.
* **The polygon-offset armed bit cannot leak between contexts** while the stipple feature is
  advertised: the stipple tracker starts armed, so the first frame of every context writes
  `CG_PLYGNCTRL` with both fields composed from the current state
  ([§10.21.1](#10211-a-register-with-no-enable-bit-outlives-the-process)).

**Refused because no validated working form exists on this board:** multisampling beside
stencil (the vendor has a four-sample form, but the local experiment wedged twice;
[§10.15.5](#10155-what-is-exposed-and-what-is-not)), stencil wider than 8 bits, and the separate
RGB/alpha blend that `CG_BLNDREF`/`CG_BLNDMASK` would seem to allow ([§10.8.4](#1084-separate-rgb-and-alpha-equations-are-refused)).

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| why an ordinary fill under an armed fast-clear tag damages only the alpha half of the later expansion | materialize the tag before any draw (§10.17.4) |
| the seven registers behind the fast-clear gradient mask `0x7f`, and the vendor drawable flag its setup requires | emit the exact seven words, or nothing (§10.17.3) |
| whether scanout resolves a tag on a partially drawn surface | never leave a tag armed under a draw (§10.17.4) |
| whether the resting `CG_GCR`/`CG_BLNDCTRL` values cause the accumulation wedge or merely correlate with it | use the Solaris envelope (§10.18.3) |
| whether the Solaris accumulation CLEAR has the absolute-value defect on its float-bias path | CLEAR keeps the RHEL3 form (§10.18.5) |
| `CG_CLRTST2CTRL`'s default `0x07000000`; whether `CG_CLRTST1CTRL` bit 25 is the sole colour-key enable | leave both at the reset image's values |
| `CG_SPECCLR` and `CG_FOGFACTOR` as fragment inputs | separate specular and fog work through the geometry engine and `CG_FOGCTRL` |
| `CG_DLCTRL` bit 0; `CG_STENCTRL` bit 31 and `CG_STEN` above bit 15 | write zero, as every producer does |
| the rest of `CG_MSCTRL` beyond bits 1, 16–26, 30 and 31 | use the transcribed words (§10.15.1) |
| the low half of the jitter operands `0x6a020000`/`0x6b020000`, and what the `0x6c` block loads | replay the multisample frame exactly (§10.19) |
| bits 24 and 26 of `CG_PLYGNCTRL`'s reset value `0x050ffc00` | compose the register from its known fields (§10.3.4) |
