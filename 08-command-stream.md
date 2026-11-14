# 8. The 3D command stream

This chapter specifies the geometry/raster command stream a GL client builds and the kernel
submits: the request-buffer layout, the two command-word grammars the engine dispatches on, every
state and primitive entry class with its exact word layout, the vertex formats, the privileged
prefix the kernel prepends, the validator rules a client must satisfy, and what "finished" means.
It assumes the block architecture and endianness model of [chapter 1](01-hardware-overview.md), the
register dictionary of [chapter 2](02-register-map.md), the DMA ring of
[chapter 6](06-dma-and-memory.md) and a resident geometry microcode
([chapter 7](07-tomcat-microcode.md)). What the words *mean* — how the geometry engine transforms,
clips, lights and fogs, and what the fragment pipeline does with the result — is
[chapter 9](09-geometry-engine.md) and [chapter 10](10-fragment-pipeline.md); textures are
[chapter 11](11-textures.md) and render targets [chapter 12](12-buffers-and-presentation.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly (the vendor function or table is named), **[INFERRED]** consistent with evidence but not
proven. An offset or field with no vendor name stays numeric, and "unknown" is written where it is
unknown.

The canonical emitter for everything in this chapter is `drm-wildcat/wildcat_3d_client.h`: a
dependency-free header that builds the whole client half of a submission. It is vendored
byte-identically into `mesa/src/gallium/drivers/wildcat/wildcat_3d_client.h`, and the build compares
the two copies. The command-word and register vocabulary lives beside it in
`drm-wildcat/wildcat_cougar_regs.h`. Where this chapter quotes a constant, it is quoted from those
two headers.

---

## 8.1 What a submission is, and the two command spaces it mixes

A 3D submission is a flat array of 32-bit command words plus a parallel array of typed descriptors
that says how the word array is divided into packets. The kernel copies both, checks every word
against the descriptor's class, prepends its own privileged context prefix, and hands the result to
the DMA ring. No physical address, no firmware location and no unclassified FIFO word ever crosses
the boundary.

The engine dispatches on the first word of each packet, and there are two separate opcode spaces
**[VENDOR]** (the Solaris debug build's own stream validators, `jfbdaemon::process_tomcat` at
`0x16928` and `jfbdaemon::process_cougar` at `0x16ed8`; the Solaris DDX `ddxSUNWjfb.so.1` carries
register-identical copies at `0x53ddc` / `0x5438c`):

| Space | Selector | Range | What it drives |
|---|---|---|---|
| Tomcat | top **nibble**, `(w >> 28) & 0xf` | `0x1`..`0xb` | the geometry engine: matrices, mode/selector registers, vertices, primitives |
| Cougar | top **byte**, `(w >> 24) & 0xff` | `0x11`..`0x6e` | the rasterizer/fragment pipeline: register banks, bulk tables, routing, 2D operations |

**The two spaces are not distinguishable by the word alone.** A Tomcat opcode occupies only the top
*nibble*, so a Tomcat word's top *byte* carries that nibble and the next one: `0x1c00d801` reads as
`0x1c`, `0x13c00001` as `0x13` — the Cougar `Bitmap` opcode — and the primitive begin words as
`0x61`/`0x62`, which are two of the four bank opcodes. Which decoder sees a word is decided by the
PassThrough envelope and the routing state, not by the word's value: under geometry microcode a
naked Cougar register load is parsed by Tomcat as its own command and stalls the FIFO
([§8.5.1](#851-the-envelope)). The geometry words whose top byte reads as a bank opcode are listed
in [§8.4.4](#844-words-whose-top-byte-lies). A third form, the `PacketHeader` chunk prefix, has a
top byte of zero and belongs to neither ([§8.4.3](#843-the-packetheader-chunk-prefix)).

A single submission mixes both freely: a state block is mostly Tomcat register loads with
PassThrough-bracketed Cougar frames interleaved, and a primitive packet is pure Tomcat.

### 8.1.1 Preconditions

`DRM_IOCTL_WILDCAT_SUBMIT` with `op = DRM_WILDCAT_SUBMIT_DRAW` requires, in the reference kernel
driver:

- the full geometry microcode resident (module parameter `ucode=2`, the default; `wildcat_main.c`,
  `param_ucode`). With pass-through microcode or none, `wc_3d_submit()` returns `-EOPNOTSUPP`;
- `DRM_AUTH` on the file — the classic direct-rendering permission
  (`DRM_IOCTL_DEF_DRV(WILDCAT_SUBMIT, wildcat_submit_ioctl, DRM_AUTH)`). An authenticated primary
  client may submit; a render-node client may not, because SUBMIT is not marked
  `DRM_RENDER_ALLOW` (only `GET_INFO` is) and DRM core refuses any other ioctl to a render client. `DRM_MASTER` would be wrong here: under X the server holds master, so every
  draw from a direct-rendering client would be `-EACCES`. The 2D ioctl does stay `DRM_MASTER`,
  because only the display owner has business issuing it;
- an established truecolor scanout;
- a valid 3D target — the kernel's own render-target description, bound beforehand with
  `DRM_IOCTL_WILDCAT_TARGET` ([§12.2](12-buffers-and-presentation.md)) and never named in the
  stream, whose extent the viewport entry is checked against
  ([§8.8.3](#883-cmd_state_viewport--the-viewport-and-its-companion-block)). Without one the build
  step returns `-EOPNOTSUPP`;
- the execution-address table additionally requires `indirect_exec=1`
  ([§8.13.3](#8133-the-execution-address-table)).

The permission does **not** open a raw DMA path — every word still goes through the entry-by-entry
validator — but it does open concurrency the reference driver cannot yet arbitrate: the 3D context
and the texture pool are device-global, so exactly one GL client at a time is safe.

`DRM_IOCTL_WILDCAT_GET_INFO` publishes the negotiated interface: `abi_minor`, a feature bitmask, and
`max_command_bytes`. A client must gate every optional class on its feature bit and on `abi_minor`,
because the kernel refuses an unknown class rather than ignoring it.

---

## 8.2 The request buffer: entries, payload, sizes, alignment and byte order

### 8.2.1 The two arrays

`drm-wildcat/wildcat_drm.h`:

```c
struct drm_wildcat_cmd_entry {
	__u32 type;		/* DRM_WILDCAT_CMD_* */
	__u32 offset_words;	/* word offset within the command stream */
	__u32 words;		/* word count of this entry */
	__u32 flags;		/* must be 0 */
};

struct drm_wildcat_submit {
	__u32 size;		/* = sizeof(struct drm_wildcat_submit) */
	__u32 flags;		/* DOUBLE_BUFFER: DRM_WILDCAT_DOUBLE_BUFFER_*; else 0 */
	__u32 op;		/* DRM_WILDCAT_SUBMIT_{DRAW,CLEAR,SWAP,FINISH,DOUBLE_BUFFER} */
	__u32 command_words;	/* DRAW: 32-bit word count, <= max_command_bytes/4; else 0 */
	__u32 num_entries;	/* DRAW: <= DRM_WILDCAT_SUBMIT_MAX_ENTRIES; else 0 */
	__u32 clear_color;	/* CLEAR: canonical XRGB8888; else 0 */
	__u64 commands;		/* DRAW: user ptr to command_words LE words, 4-aligned; else 0 */
	__u64 entries;		/* DRAW: user ptr to drm_wildcat_cmd_entry[num_entries]; else 0 */
	__u64 out_sequence;	/* out: monotonic source-consumed sequence */
};
```

The stream crosses as a **plain user pointer**, not as a GEM handle. The kernel `copy_from_user()`s
`command_words` words, validates that copy, and the engine executes that copy, so a thread rewriting
the client buffer after validation cannot change what the hardware runs. On the big-endian sparc64
reference host this also avoids a real hazard: reading the same pages through a second kernel
mapping is a different D-cache colour, and it was observed returning a word the client never wrote
there — a rejected `CMD_STATE_TRANSFORM` whose header read as a stale vertex float **[HW]**.
`commands` must be 4-byte aligned; the ioctl refuses `a->commands & 3`.

The client's emitter keeps the same pair of arrays in host order (`struct wc3c_stream` in
`wildcat_3d_client.h`): a caller-owned word buffer with a write cursor, and a caller-owned entry
table. Every emitter opens an entry with `wc3c_begin()`, appends words, and closes it with
`wc3c_end()`, so `struct wc3c_entry` is field-for-field `struct drm_wildcat_cmd_entry`.

### 8.2.2 Tiling, flags and the trailer

Three structural rules, all enforced in `wildcat_main.c`:

1. **Entries must tile the stream exactly.** `wc_check_cmd_entry()` refuses any entry whose
   `offset_words` is not the running cursor, and `wildcat_submit_draw()` refuses the submission if
   `validation.cursor != words` at the end. No undescribed word can exist, so no word can smuggle an
   opcode past its class check.
2. **`flags` must be zero** in every entry.
3. **The last entry must be `DRM_WILDCAT_CMD_FLUSH_TRAILER`**, the exact seven words of
   [§8.8.19](#8819-cmd_flush_trailer--the-mandatory-seven-word-tail).

The reference client checks the tiling itself before the copy (`wildcat_cs_entries_tile()` in
`mesa/src/gallium/drivers/wildcat/wildcat_cs.c`) — not because the kernel would miss it, but because
the byte-order pass below needs to trust an entry's bounds.

### 8.2.3 Size limits

| Limit | Value | Source |
|---|---|---|
| Words in one DRAW | `WC_SUBMIT_MAX_WORDS` = `(WC_RING_SLOT_BYTES / 4) - WC3D_MAX_DRAW_PREFIX_WORDS` = 65536 − 2040 = **63496** words (253 984 bytes) | `wildcat_main.c`; published as `max_command_bytes` |
| Typed entries in one DRAW | `DRM_WILDCAT_SUBMIT_MAX_ENTRIES` = **1024** | `wildcat_drm.h` |
| Typed entries before `abi_minor` 23 | **64** (`WC3C_MAX_ENTRIES_ABI_1_22`) | `wildcat_3d_client.h` |
| Vertices in one primitive packet | **511** (a 9-bit count field) | [§8.9](#89-primitive-packets) |

One submission must fit one DMA ring slot (`WC_RING_SLOT_BYTES` = 256 KiB, `wildcat_kms.h`) minus
the kernel's own prefix, which is where the word cap comes from. The entry ceiling is a validation
budget, not a hardware limit: the entries only describe how the stream is tiled. A client that has
not read `abi_minor` must clamp its entry capacity to 64 — `struct wc3c_stream::entry_capacity` is a
runtime field precisely so that clamp is free.

### 8.2.4 Byte order

**Every word on the wire is little-endian.** The device is little-endian; the reference host is
big-endian sparc64, so the client swaps on the way into the command buffer.

The primitive payload is the exception that matters. The vertex packer writes float payloads
directly as little-endian words, so the submit pass must *not* swap them again. `wildcat_cs_submit()`
therefore walks the entry table and, for the entry classes whose shape is
`<header><begin><payload…><terminator>`, swaps only the three framing words and `memcpy()`s the
middle:

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_cs.c, wildcat_cs_submit() */
if (wildcat_cs_entry_carries_payload(ent->type) && n > 3) {
   wildcat_store_le32(&dst[off], cs->words[off]);
   wildcat_store_le32(&dst[off + 1], cs->words[off + 1]);
   memcpy(&dst[off + 2], &cs->words[off + 2],
          (size_t)(n - 3) * sizeof(uint32_t));
   wildcat_store_le32(&dst[off + n - 1], cs->words[off + n - 1]);
} else {
   for (uint32_t i = 0; i < n; i++)
      wildcat_store_le32(&dst[off + i], cs->words[off + i]);
}
```

The payload classes are exactly `WC3C_CMD_PRIM_TRIANGLES`, `_POINTS`, `_LINES`, `_QUADS`,
`_QUAD_STRIP` and `_POLYGON`. The per-attribute class
([§8.11](#811-the-per-attribute-vertex-stream)) interleaves command words with floats and is
therefore *not* in that list; it is swapped word by word.

> **Trap.** Omitting a primitive class from `wildcat_cs_entry_carries_payload()` swaps its
> already-little-endian payload a second time. The kernel accepts the submission — the headers swap
> correctly and every validator check passes — and the draw paints **nothing**. This has been
> observed twice on hardware, once when the per-attribute class was added and once when the n-gon
> classes were added **[HW]**. Any new primitive class must join that list in the same change.

On sparc64 the swap is done by the store itself (`stwa … 0x88`, `ASI_PRIMARY_LITTLE`), which is
bit-exact and 1.73x faster than a value-based byte swap for this working set **[HW]**.

`WILDCAT_DUMP_STREAM=1` prints the stream in *host* word order and names the host's endianness, so a
dump taken on either host can be decoded; a payload word therefore prints byte-reversed on a
big-endian host and the framing words around it do not. `drm-wildcat/tests/check_mesa_draw_stream.py`
decodes exactly that, which makes "the packer still writes little-endian floats" a property a test
can check without hardware.

---

## 8.3 Command word grammar I — the Tomcat space

### 8.3.1 Classes

Dispatch is on the top nibble; class `0x1` sub-decodes on bits [27:22] **[VENDOR]**
(`jfbdaemon::process_tomcat`, transcribed into `wildcat_cougar_regs.h` as `WC_TC_OP_*`):

| Class | Vendor name | Packet length |
|---|---|---|
| `0x1` | Control / state register loads (sub-opcode in [27:22]) | variable, see below |
| `0x2` | `LoadTomcatRegisters` | `popcount(w & 0x3fffff) + 1` |
| `0x3` | `LoadTomcatMatrix` | `0x11` (header + 16 floats) — but see below |
| `0x4` | `LoadTomcatLightingRegisters` | `popcount(w & 0x3fffff) + 1` — but see below |
| `0x5` | `LoadClipPlanes` | format-dependent |
| `0x6` | Begin/End, draw-mode | 1 |
| `0x7` | **Vertex** | `count * per_vertex + 1` |
| `0x8` | Index / element array | format-dependent |
| `0x9` | Sync / fence | 1 |
| `0xa` | `LoadWCS` (window clip stack) | format-dependent |
| `0xb` | Misc / debug | 1 |

`0x13c00001` is `LoadWCSSync`, distinct from class `0xa`. Its class field [31:22] is `0x04f`; the
vendor's own table names it by the word's top twelve bits, `0x13c`, which is *not* the [27:22]
sub-opcode (that reads `0x0f`). The driver emits it once, as the opening word of the
execution-address table ([§8.13.3](#8133-the-execution-address-table)).

**Two of these length rules do not hold for words the reference stack emits**, and the table is the
vendor validator's, not a survey of emitters:

- class `0x3` also carries the **current-attribute commands** below (`0x30005603`, `0x30002002`,
  `0x3000f002`, `0x30004003` …), whose length is the header's low byte plus one — 4, 3, 3 and 4
  words, not 17;
- class `0x4` carries the bootstrap's block-data-unit load `0x48000000`
  ([§8.13.2](#8132-the-first-use-context-image)), whose mask is zero — `popcount + 1` = 1 — yet 203
  payload words follow it.

Whether the vendor validator would accept those forms, or sub-decodes further inside the class, is
**unknown**. Use the per-word forms given in this chapter, not the class length rule.

### 8.3.2 The register-load words, and their length rule

Almost all geometry state travels as class-`0x1` register loads, and their header word is laid out

```
 31           22 21           11 10          0
+---------------+---------------+------------+
|  class        | register index|  payload   |
|  [31:22]      |    [21:11]    | count[10:0]|
+---------------+---------------+------------+
```

**[VENDOR]** — the driver builds these from two separate immediates, e.g. `MOV 0x53000` then
`OR 0x1c400002` in `__TC3ValidateTexturing@00139561`. The layout decodes every such word the
reference stack emits back to the register number its own producer names: `0x1c00d801` to register
27, `0x1c453002` to 166, `0x10854018` to 168, `0x1d02f010` to 94, and every other word in the table
below whose producer names one — more than twenty independent agreements, which is the evidence for
it. The producer names come from the vendor's own state-frame struct `WCTC3StateFrame`, whose field
at byte offset `4 + 4k` is register *k* **[VENDOR]**; that is the second, independent numbering the
decode is checked against, and it is what names registers 37 (`dwCullControl`), 40
(`dwPackedTriangleFunctions`) and 167 (`dwTextureWrapConstant`, always `8`) in the table below.

The **payload count is bits [10:0]**, not the low byte. For the `0x1c0`/`0x1c4`/`0x1c8` families the
count is 1, 2 or 3 and the two readings coincide, which is why the kernel's cheap check for the
`CMD_STATE_CLIPCULL` and `CMD_STATE_RASTER` classes is

```
entry_words == 1 + (header & 0xff)
```

but the wider field is real: the bootstrap's vertex-state load `0x10800382` carries **898** words.
Note that this is a low-*byte* rule, not a low-16 rule — `0x1c012801` has low 16 bits `0x2801` and
carries exactly one payload word **[HW]**. The Cougar bank words use `popcount(mask) + 1` instead
([§8.4](#84-command-word-grammar-ii--the-cougar-space)) and the `PacketHeader`'s count is its low 24
bits in the vendor's validator — though its tag occupies bits [23:16], so every emitted form uses the
low 16 ([§8.4.3](#843-the-packetheader-chunk-prefix)). All three length rules differ, and each is
keyed to its own opcode space.

> **The class field [31:22] is not decoded.** Its values are `0x070`/`0x071`/`0x072`/`0x074` for the
> one-, two-, three- and sixteen-word `0x1cX`/`0x1d0` forms, `0x042` for the `0x108` family and
> `0x04f` for `LoadWCSSync`, which is neither a plain count nor an obvious sub-opcode; the value for
> a payload length the reference stack does not emit is therefore **unknown**. That is why
> `wildcat_cougar_regs.h` keeps every one of these words as a proved literal with the vendor
> variable it loads named beside it, rather than
> offering a `WC_TC_LOAD(register, count)` macro. Decode the words below; do not synthesise new ones.

The complete set the reference stack emits, from `drm-wildcat/wildcat_cougar_regs.h`, with the
register index each decodes to:

| Word | Registers | Payload | Loads |
|---|---|---|---|
| `0x1c00d801` | 27 | 1 | geometry lighting control (light count, wrap nibble, normalize, local viewer, two-sided) |
| `0x1c010001` | 32 | 1 | clip mode (`0xda` off, `0xe4` user planes) |
| `0x1c010801` | 33 | 1 | enabled clip-plane count |
| `0x1c012801` | 37 | 1 | cull control |
| `0x1c014001` | 40 | 1 | packed triangle functions |
| `0x1c014801` | 41 | 1 | the per-class routine ids a clip routine displaced |
| `0x1c016801` | 45 | 1 | vertex output function |
| `0x1c019001` | 50 | 1 | light function |
| `0x1c019801` | 51 | 1 | texcoord function |
| `0x1c01d001` | 58 | 1 | the packed-vertex execution selector |
| `0x1c01d801` | 59 | 1 | polygon-offset factor (raw float) |
| `0x1c40e002` | 28, 29 | 2 | raster output functions, front and back |
| `0x1c40f002` | 30, 31 | 2 | clip output functions, front and back |
| `0x1c413002` | 38, 39 | 2 | per-face cull functions |
| `0x1c41a002` | 52, 53 | 2 | fog scale, fog derived bias |
| `0x1c41b002` | 54, 55 | 2 | fog offset, fog bias |
| `0x1c41c002` | 56, 57 | 2 | `0`, polygon raster mode (the geometry side's copy of Cougar register 7) |
| `0x1c421002` | 66, 67 | 2 | point diameter (float), point mode |
| `0x1c453002` | 166, 167 | 2 | texture wrap control, then the constant `8` |
| `0x1c811003` | 34..36 | 3 | the three per-vertex triangle assembly functions |
| `0x1c815003` | 42..44 | 3 | model ambient |
| `0x1c817003` | 46..48 | 3 | scene ambient |
| `0x10808006` | 16..21 | 6 | the viewport: xscale, xoffset, yscale, yoffset, zscale, zcenter |
| `0x1080b005` | 22..26 | 5 | the five vertex-mode words |
| `0x1082a009` | 84..92 | 9 | the normal matrix |
| `0x10837004` | 110..113 | 4 | unit 0 texgen function codes (S, T, R, Q) |
| `0x10849004` | 146..149 | 4 | unit 1 texgen function codes |
| `0x10854018` | 168..191 | 24 | six user clip planes |
| `0x10860000 \| n` | 192.. | `n` | the light table, 22 words per light |
| `0x1d000010` | 0..15 | 16 | the combined model/view/projection matrix |
| `0x1d022010` | 68..83 | 16 | the modelview matrix alone (eye space, for fog and texgen) |
| `0x1d02f010` | 94..109 | 16 | unit 0 texture matrix |
| `0x1d041010` | 130..145 | 16 | unit 1 texture matrix |
| `0x13c00001` | — | 1 | `LoadWCSSync`, opening the execution-address table |

Two more Tomcat forms appear in a stream and are *not* register loads:

- **Current-attribute commands**, class `0x3`:
  `0x30000000 | attr << 12 | variant << 8 | count`, i.e. the nibbles read
  `0x3 0 0 0 <attr> <variant> <count:8>`. The attribute field is bits [15:12] **[VENDOR]**
  (`__TCTexCoordCmds@00233c40` and `__TCVertexCmds@00233c2c`, confirmed against the two literal
  stores in `__TCMultiTexCoord2f@0021b174`/`0021b17c`): `0x2` is
  texture coordinate set 0, `0xf` is set 1, `0x4` is the colour, `0x1` the normal, `0x3` the edge
  flag, `0x5`..`0x9` the five material attributes. The low byte is the float count. The [11:8]
  nibble selects the face for the material ids — `6` writes both faces, `4` the back face only.
- **The vertex execution / begin words**, [§8.9](#89-primitive-packets).

---

## 8.4 Command word grammar II — the Cougar space

### 8.4.1 The four bank windows and the load-word formula

Cougar registers are loaded through four opcodes, each a window of **24 consecutive** register
indices **[INFERRED]**:

| Opcode | Vendor name | Window (word indices) |
|---|---|---|
| `0x61` | `LoadRasterizationRegisters` | `0x2080`–`0x2097` |
| `0x62` | `LoadTextureRegisters` | `0x2098`–`0x20af` |
| `0x63` | `LoadFragmentRegisters` | `0x20b0`–`0x20c7` |
| `0x64` | `LoadFragmentSystemRegisters` | `0x20c8`–`0x20df` |

```
word   = opcode << 24 | 1 << (index - window_base)      /* one register    */
length = popcount(mask) + 1                             /* header + payload */
```

and the payload words follow **in ascending register order**, whatever order the bits were composed
in. `drm-wildcat/wildcat_cougar_regs.h` spells this as `WC_CG_LOAD(op, off)` and
`WC_CG_LOAD_RANGE(op, first, last)`, with the opcode written as the literal `0x61`..`0x64` so that
naming a bank and naming a base cannot disagree.

The window map is **derived, not read from a name table**: no vendor binary prints a bank word beside
a register name. The evidence is a block of 51 build-time assertions at the bottom of that header,
one per bank word the reference stack emits, each asserting the word equals its decode through the
formula — so a wrong base or a wrong width is a build failure rather than a wedged board. Examples:

```c
static_assert(WC_CG_LOAD(0x61, CG_GCR) == 0x61000001u,
	      "0x61000001 = geometry mode (CG_GCR)");
static_assert(WC_CG_LOAD_RANGE(0x61, CG_VPXOFF, CG_VPYOFF) == 0x61000006u,
	      "0x61000006 = viewport X/Y offset");
static_assert(WC_CG_TEX_SAMPLER_GROUP == 0x62380007u,
	      "0x62380007 = the six-register sampler group");
static_assert(WC_CG_LOAD(0x63, CG_ADTSTCTRL) == 0x63000080u,
	      "0x63000080 = alpha + depth test control");
static_assert(WC_CG_LOAD(0x64, CG_WNDORG) == 0x64000001u,
	      "0x64000001 = window origin / extent");
```

### 8.4.2 The full Cougar opcode space

Transcribed verbatim from `jfbdaemon::process_cougar` **[VENDOR]**. The names are re-confirmed on a
third binary: the Solaris DDX carries a tracer string table (`LoadRasterizationRegisters`,
`LoadFragmentSystemRegisters(0x%X)`, `LoadPolygonStipple`, `LoadFogTable`, `LoadJitterOffsetTable`,
`LoadFastClearGradiengRegs` — vendor typo included) whose order does *not* encode the opcode numbers;
those come from the validator table.

| Opcode | Name | Length | Used by the 3D stream |
|---|---|---|---|
| `0x11`–`0x16` | `Rectangle2D`, `Rectangle2DFastFill`, `Bitmap`, `Line`, `Point`, `Triangle` | 1 (bitmap computed) | no — [chapter 5](05-2d-engine.md) |
| `0x21`–`0x26` | `Image`, `ImageFromTexture`, `ImageFromHostCpu`, `ImageToHostCpu`, `ImageScale`, `Copy` | computed | no |
| `0x31`–`0x33` | `RasterizeTriangle`, `RasterizeLine`, `RasterizePoint` | 1 | no |
| `0x41` | `ReadColorImage` | 3 | **yes** — the render-finished flush |
| `0x42` | `WriteColorImage` | computed | no |
| `0x43`, `0x44` | `ReadDepthImage`, `ReadStencilImage` | 3 | no |
| `0x51` | `Noop` | `(w & 0xff) + 1` | filler; also the colour-material control word |
| `0x52` | `Interlock` | 1 | no |
| `0x53` | `Wait` | 1 | **yes** — `0x53000000` inside every register frame |
| `0x54` | `SetPipelineRouting` | 1 | **yes** |
| `0x55` | `WriteTextureMemory` | `(w[1] & 0xffff) + 3` | no — [chapter 11](11-textures.md) |
| `0x56` | `ReadTextureMemory` | 3 | no |
| `0x57` | `GenerateTextureMipmap` | 4 | no |
| `0x58` | `WriteGraphicsMemory` | terminated by `0xfffffffe` | no |
| `0x59` | `ReadGraphicsMemory` | 3 | no |
| `0x5a` | `PassThrough` | 1 | **yes** |
| `0x5b` | `PassToken` | 1 | **yes** |
| `0x5c` | `SetPipeLineLoadRouting` | 1 | **yes** |
| `0x61`–`0x64` | the four register banks | `popcount + 1` | **yes** |
| `0x65` | `LoadPipelineColorTable` | `0x101` | no |
| `0x66` | `LoadColorMatrix` | `0x15` | no |
| `0x67` | `LoadPolygonStipple` | `0x21` | **yes** |
| `0x68` | `LoadFogTable` | `0x21` | **yes** |
| `0x6a` | `LoadJitterOffsetTable` | `0x81` | no |
| `0x6c` | — | — | emitted as `0x6c000000` + 32 zero words inside the multisample frame; not in the validator table, so its name is **unknown** |
| `0x6d` | `LoadTexStageRegisters` | `popcount(w & 0xffff) + 1` | **yes** — stage index in bits [23:16] |
| `0x6e` | `LoadFastClearGradientRegs` | `popcount + 1` | no |

The five bulk table opcodes have **fixed** payload lengths and no per-register bit; the six indexed
LUT ports at `0x20e4`–`0x20ef` sit above the last bank window, which is why they need them. One port
pair, `CG_JTRSHFLTBLINDX`/`CG_JTRSHFLTBLDATA` (`0x20ee`/`0x20ef`), has **no known opcode**: `0x69`,
`0x6b` and `0x6c` are all absent from the validator table.

### 8.4.3 The `PacketHeader` chunk prefix

A multi-word Cougar chunk is preceded by a length prefix whose tag is `0x40` in bits [23:16] and
whose low half is the **body word count** — the words between the prefix and the end of the chunk,
not counting the prefix:

```c
#define WC_CG_PACKET_HEADER(body_words) \
	((unsigned int)WC_CG_PACKET_HEADER_TAG << 16 | (unsigned int)(body_words))
/* 0x00400002 = an envelope pair; 0x00400008 = an eight-word body */
```

Its top byte is zero, so it is in neither opcode space: the request processor consumes it before
dispatch **[VENDOR]**.

### 8.4.4 Words whose top byte lies

Several words in a geometry stream have a top byte that decodes as a bank opcode but are consumed by
the geometry microcode and never reach the Cougar bank decoder **[INFERRED]**. `drm-wildcat/tests/regaudit.py`
keeps the authoritative list (`NOT_A_BANK_LOAD`), and any tool that scans the tree for bank words
must honour it:

| Word | What it really is |
|---|---|
| `0x61c00000` | the primitive terminator |
| `0x6201433a` | begin header, triangles |
| `0x62810300` | begin header, points |
| `0x62811315` | begin header, lines |
| `0x6201736f` | begin header, quads |
| `0x61818377` | begin header, quad strips |
| `0x62019252` | begin header, polygons |

---

## 8.5 The PassThrough envelope and pipeline routing

### 8.5.1 The envelope

**Every Cougar register frame in a geometry stream is bracketed.** Open with `PassToken 2` then
`PassThrough 0`; close with `PassThrough 1` then `PassToken 1` **[VENDOR]**
(`__C3ValidateSystem@00102964`):

```c
#define WC_CG_ENVELOPE_OPEN_TOKEN	WC_CG_PASS_TOKEN(2)	/* 0x5b000002 */
#define WC_CG_ENVELOPE_OPEN		WC_CG_PASS_THROUGH(0)	/* 0x5a000000 */
#define WC_CG_ENVELOPE_CLOSE		WC_CG_PASS_THROUGH(1)	/* 0x5a000001 */
#define WC_CG_ENVELOPE_CLOSE_TOKEN	WC_CG_PASS_TOKEN(1)	/* 0x5b000001 */
```

A naked Cougar register load under geometry microcode is parsed by Tomcat as its own command and
**stalls the FIFO** — observed as a FINISH timeout and a wedged engine on the first, unframed version
of the polygon-offset emitter **[HW]**. Recovery from a wedged engine is a power cycle
([chapter 3](03-probe-init-and-safety.md)), so this is not a rule to test empirically.

The canonical frame the state emitters build is therefore:

```
PacketHeader(body)      0x0040_00NN
PassToken 2             0x5b000002
PassThrough 0           0x5a000000
Wait                    0x53000000        (present in most, absent in the viewport companion
                                           and the flush trailer)
SetPipelineRouting      0x54ff00ff | 0x540800ff
… the bank loads …
PacketHeader(2)         0x00400002
PassThrough 1           0x5a000001
PassToken 1             0x5b000001
```

A `PacketHeader`'s body count is the number of words that follow it **up to the next
`PacketHeader`, or to the end of the chunk**. So in the frame above the leading count covers
`PassToken 2` through the last bank payload, and the `PacketHeader(2)` before the close starts a
fresh two-word chunk holding `PassThrough 1` and `PassToken 1`. A frame that omits the second prefix
— the viewport companion and the flush trailer both do — counts the close pair in its leading body
instead. Every class's exact constant is pinned by the kernel validator and is stated per class in
[§8.8](#88-state-entry-classes).

### 8.5.2 `SetPipelineRouting` — and why it is shared state

| Word | Meaning |
|---|---|
| `0x54ff00ff` | broadcast to both Cougars — the one-unit word |
| `0x540800ff` | the two-texture-unit word |

`__C3ValidateTexturing` rewrites the context's copy as `(old & 0xff00ffff) | 0x00080000` exactly when
unit 1's texture is consumed, and the vendor kernel's `C3FillTextureFrame@00026220` independently
picks `0x54080000` on its `loadType & 0x1000` arm — two witnesses, one substitution **[VENDOR]**.

**This word is shared state.** A later envelope that re-broadcasts undoes the routing an earlier one
established. Measured: appending a fragment block carrying `0x54ff00ff` to an otherwise-proven
two-unit draw leaves unit 0 sampling correctly and unit 1 contributing **nothing**, while the draw
still paints **[HW]**. Every block emitted while unit 1 is live must therefore carry the same word,
and the kernel enforces it — `wc_cmd_route_word()` recomputes the expected word from the running unit
count and every framed class — except `CMD_STATE_PRIM_RASTER`, which is pinned to the broadcast word
unconditionally ([§8.8.11](#8811-cmd_state_prim_raster--point-and-line-raster-state)) — is checked
against it.

### 8.5.3 `SetPipeLineLoadRouting`

`0x5c0000NN`: bit *n* makes Cougar *n* the destination of the register loads that follow.
**The texture unit index is the Cougar index** — `C3TexSetMasks` takes `allocMask = 1 << unit` and
`__CGLoadTextureFrames` routes unit 0 with `0x5c000001` and unit 1 with `0x5c000002` **[VENDOR]**.
`0x5c0000ff` restores all, and every stream that narrows the routing restores it before the frame
closes. A single-unit texture bind uses `0x5c000003` (both Cougars), which is what makes one texture
usable by either.

---

## 8.6 Shared state: three registers every block must recompose

Three registers are written by more than one block of a state emission, each producer OR-ing its own
term into the same word. Whichever block goes out **last** wins, so all of them must compose the
same value. The client emitter composes each in exactly one place
(`wc3c_geometry_mode_stencil()`, `wc3c_vertex_mode_units()`, `wc3c_route_word()`) and the kernel
cross-checks the results against each other.

### 8.6.1 The Cougar geometry mode (`CG_GCR`, `0x2080`, loaded by `0x61000001`)

Base `0x80201000` **[VENDOR]** (`ogl_ifb_init_default_state@0x0016b0ac`), with these OR terms:

| Bit(s) | Value | Term |
|---|---|---|
| 0 | `0x00000001` | `GL_FLAT`: the Cougar colours each triangle from its last corner (`__C3ValidateSystem@00102b5f`, shade model `0x1d00`; [§9.10.7](09-geometry-engine.md)) |
| 17 | `0x00020000` | texturing enabled (`__C3ValidateTexturing@001037d6` sets it and clears it with `& 0xfffdffff`) |
| 18 | `0x00040000` | separate specular colour |
| 19 | `0x00080000` | fog |
| 20 | `0x00100000` | scissor test |
| 23 | `0x00800000` | alpha test |
| 24 | `0x01000000` | stencil test — the **only** thing that gates the stencil unit, which is why `CG_STENCTRL`/`CG_STEN` need no disable transition |
| 25 | `0x02000000` | depth test |
| 26,27 | `0x0c000000` | blending |

Bit 28 is `GL_DITHER` and is **deliberately never written**: its vendor producer is dead code, so the
bit is unproven. The kernel refuses a client that sets it (`geometry_mode & ~0x0f9c0001u` must equal
the base plus the texturing bit).

### 8.6.2 The vertex mode: a five-word packet

`0x1080b005` loads frame registers 22..26, and the five words are not five different registers'
worth of state but five derived copies of one mode **[VENDOR]**
(`__TC3ValidateFunctions@00139acc`, its five `dwFront/BackVertexMode*` stores):

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_put_vertex_modes() */
uint32_t front = base | wc3c_polygon_term(polygon_front);
uint32_t back  = base | wc3c_polygon_term(polygon_back);

wc3c_put(s, WC_TC_LOAD_VERTEX_MODES);	/* 0x1080b005 */
wc3c_put(s, front);
wc3c_put(s, back);
wc3c_put(s, front & 0xff7fffffu);
wc3c_put(s, back  & 0xff7fffffu);
wc3c_put(s, front & 0xff7ffffcu);	/* = base */
```

`base` is composed from:

| Bit(s) | Value | Term |
|---|---|---|
| — | `0x20004300` | base (`0x20000300` plus the ordinary fresh-context term `0x4000`) |
| 1 | `0x00000002` | polygon mode `FILL` (per face) |
| 0,23 | `0x00800001` | polygon mode `LINE` (per face) |
| 23 | `0x00800000` | polygon mode `POINT` (per face) |
| 5 | `0x00000020` | two texture units enabled |
| 11 | `0x00000800` | depth output |
| 15 | `0x00008000` | alpha output |
| [18:16] | `0x00050000` / `0x00060000` / `0x00070000` / `0x00030000` | texture target 1D / 2D / 3D / cube |
| 20 | `0x00100000` | separate specular colour |
| 22 | `0x00400000` | fog |

The per-face polygon term is what words 1 and 2 differ in; words 3 and 4 are those with bit 23
stripped, and word 5 is word 1 with bits 0, 1 and 23 stripped — the bare base. With `FILL` on both
faces this is the historical `base | 2` four times, then `base`.

**The vertex mode determines the packed vertex stride**, so it is not merely descriptive
(`wc_vertex_mode_stride()` in `wildcat_main.c`):

| Target field | Two units? | Floats per vertex |
|---|---|---|
| none | no | 6 (+1 alpha) |
| none | yes | **refused** |
| 2D | no | 6 (+1 alpha) + 2 |
| 2D | yes | 6 (+1 alpha) + 4 |
| 3D or cube | no | 6 (+1 alpha) + 3 |
| 3D or cube | yes | **refused** |
| 1D, or any other value | — | **refused** |

Two units are 2D-only because the target term is idempotent only for equal targets and the packed
four-coordinate layout assumes 2+2.

### 8.6.3 The routing word

`wc3c_route_word(units)` yields `0x540800ff` for two units and `0x54ff00ff` otherwise. See
[§8.5.2](#852-setpipelinerouting--and-why-it-is-shared-state) for why every block must agree.

---

## 8.7 The function-selector registers

The geometry engine is a microcoded processor: which routine runs, and which output stage each
pipeline phase uses, are *register values*, not opcodes. Nine registers select them. Chapter 9
explains what the routines do; this section is the encoding.

### 8.7.1 The execution routine

The routine id lives in **bits [27:22]** of the vertex execution word, over a constant template:

```c
#define WC_TC_VERTEX_EXEC_TEMPLATE	0x70000401u
#define WC_TC_VERTEX_EXEC_WORD(id)	(((unsigned int)(id) << 22) | WC_TC_VERTEX_EXEC_TEMPLATE)
#define WC_TC_VERTEX_EXEC_KEEP_MASK	0x8ffffbfeu
```

so routine `0x24` is `0x79000401` **[VENDOR]** (`__TC3FillVertexExecAddressTable@001399ba`; a
build-time assertion pins that value).

The vendor selects the routine from `__TC3VertexFunctionTable@0022fb60`, a `uchar[256]` indexed by a
**vertex-state mask** that `__TC3ValidateFunctions@00139acc` assembles **[VENDOR]**:

| Mask bit | Set when |
|---|---|
| `0x04` | `(enableFlags & 0x300) \|\| fogEnabled` — i.e. **texture OR fog** |
| `0x08` | `GL_CULL_FACE` |
| `0x20` | the two faces have different polygon modes |
| `0x40` | selects the **packed-vertex** row: the selector register uses `table[mask \| 0x40]` |
| `0x80` | `(ef & 0x300) && (ef & 0x80600)` — a 3D/cube target, a second unit, or texgen on one 2D unit |

The proved rows, and the routines the reference stack installs:

| Routine | Constant | Selected by |
|---|---|---|
| `0x10` | `WC_TC_EXEC_TRI` | no culling, either vertex layout (`table[0] = table[4]`) |
| `0x12` / `0x13` | `WC_TC_EXEC_LIT` / `_LIT_TEX` | lit, untextured / textured |
| `0x18` / `0x1d` | `WC_TC_EXEC_LIT_CULL` / `_LIT_CULL_TEX` | the same with culling; `0x1d` is also the lit+textured packed selector |
| `0x1a` | `WC_TC_EXEC_CULL` | culling, untextured (`table[8]`); also the untextured packed selector |
| `0x1b` | `WC_TC_EXEC_CULL_TEX` | culling, 2D textured (`table[0xc]`); also the 2D packed selector |
| `0x1c` | `WC_TC_EXEC_LIT_PACKED` | the lit untextured packed selector |
| `0x20` | `WC_TC_EXEC_STR` | the complex routine: three texture coordinates, two units, or texgen (`table[0x84]`) |
| `0x21` | `WC_TC_EXEC_STR_PACKED` | the packed selector for all of those (`table[mask \| 0x40]`) |
| `0x22` | `WC_TC_EXEC_STR_CULL` | the complex routine with culling (`table[0x8c]`) |
| `0x24` | `WC_TC_EXEC_CLIP` | any primitive class while a user clip plane is enabled |
| `0x25` | `WC_TC_EXEC_POLYGON` | a non-`FILL` `GL_POLYGON` |

Because mask bit `0x04` is "texture **or** fog", an untextured but fogged draw legitimately selects
the textured rows — `0x1b` under culling, packed selector `0x1b`. A client that forgets this selects
the unfogged routine and the fog output simply never happens.

Two routines do **not** cull on their own even when they are the "cull" twin: `0x22` (two units, or
the complex lit/texgen form) consults the per-face cull register instead
([§8.7.5](#875-per-face-cull-functions-registers-3839-0x1c413002)). With one unit, the cull routines carry the
test in microcode and that register is inert **[HW]**.

### 8.7.2 Vertex output function (register 45, `0x1c016801`)

```
value = 0xbc + 2 * textured + (lit || fog)
```

— `0xbc` plain, `0xbd` lit or fogged, `0xbe` textured, `0xbf` both **[VENDOR]**. The rule is proved
in two Solaris device-library builds with the RHEL3 driver as a third witness. The kernel pins the
last value written against the stream's texture and fog state at every primitive, so this is not
optional bookkeeping.

### 8.7.3 Raster output functions (`0x1c40e002`, front and back)

| Value | Meaning |
|---|---|
| `0xb4` | ordinary: no multisampling, no point smoothing |
| `0xb5` | a `POINT` polygon face with smoothing — **not implemented, refused** |
| `0xb6` | `GL_POINTS` with point smoothing |
| `0xb7` | multisampling |
| `0xb8` | multisampling, flat shaded |
| `0xb9` | the polygon-offset routines (armed, and factor ≠ 1.0) |

### 8.7.4 Clip output functions (`0x1c40f002`, front and back)

`__TC3ClipOutputFunctionsTable@0x22fc60` is a `uchar[64]`; `__TC3ValidateFunctions` assembles the
index as base 1, `| 4` when any unit is enabled, `| 0x20` when unit 1 is enabled, `| 8` for
`GL_FLAT` **[VENDOR]**:

| Index | Value | State |
|---|---|---|
| 1 | `0x8f` | untextured, smooth |
| 5 | `0x91` | one unit, smooth |
| 9 | `0x92` | untextured, flat |
| 13 | `0x93` | one unit, flat |
| `0x25` | `0x96` | two units, smooth |
| `0x2d` | `0x97` | two units, flat |
| 7 | `0x94` | lit, one unit, smooth, **separate specular** |
| — | `0x9e` / `0x9f` | multisampling / multisampling with the offset routines |

`0x9b` replaces the front slot when the polygon-offset routines are armed.

### 8.7.5 Per-face cull functions (registers 38/39, `0x1c413002`)

`__TC3ValidateSystem@0013738c` composes a front and a back code **[VENDOR]**:

```
base  = (vertexOutputFunction == 0xbe) ? 0xc5 : 0xc4     /* textured : not */
front = (culling && this face is the culled one) ? 0xc6 : base
back  = likewise
```

`0xc6` **discards that face**.

Two things about that rule are not literal:

- **The base.** The vendor keys it off the vertex output function, so a lit or *fogged* textured
  draw — output function `0xbf`, [§8.7.2](#872-vertex-output-function-register-45-0x1c016801) —
  takes `0xc4`. The reference client follows the vendor (`wc3c_cull_functions_out()` in
  `drm-wildcat/wildcat_3d_client.h`). The kernel validates neither payload — the `CMD_STATE_RASTER`
  arm does not read this packet's operands at all. Measured: `0xc4` and `0xc5` draw the same pixels
  on every culled routine-`0x22` state tried, fogged and lit included
  ([§9.6.4](09-geometry-engine.md#964-the-per-face-cull-functions-registers-38-39)) **[HW]**.
- **The slot polarity had to be measured.** The vendor's rule is written in terms of its own
  `glimFrontFace`, which is the *inverse* of the client's device-space "front face is
  counter-clockwise" flag. Expressed in device-space terms: the **front** slot takes `0xc6` when
  `front_ccw` and `cull_front` agree and the **back** slot when they differ **[HW]** — the other
  assignment culls the opposite winding.

Which routines consult the register at all was measured on hardware, with the same geometry and the
same state block **[HW]**:

| State | Result |
|---|---|
| one unit, routine `0x1b` | culls; the `0xc6` packet makes **no** difference |
| two units, routine `0x22` | does **not** cull on its own; `0xc6` is what culls |
| two units, routine `0x20` | does not cull even with `0xc6` |

So the one-unit cull routines carry the test inside the microcode, the complex ones consult the
register, and both the routine and the register are required. The client emits the discard pair only
on the paths that need it (`wc3c_emit_cull_functions()`), last among the state entries, because both
the texture block and the fragment block write the same register.

### 8.7.6 Triangle assembly functions

Three per-vertex functions (`0x1c811003`, values `0xd0`..`0xd3`) and their packed form
(`0x1c014001`) **[VENDOR]**:

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline uint32_t wc3c_cull_packed_functions(const uint32_t fn[3])
{
	return (fn[0] & 3u) | ((fn[2] & 3u) << 3) | ((fn[1] & 3u) << 6);
}
```

Vertex 0 at bit 0, vertex **2** at bit 3, vertex **1** at bit 6 — the vendor's own packing, and the
reason the counter-clockwise no-cull default `0xd0, 0xd1, 0xd1` packs to **`0x48`**. The cull
control word itself (`0x1c012801`) is `0` only with culling off, no two-sided lighting and equal
polygon modes; otherwise it is `0x408000f8` (front counter-clockwise in device space) or
`0xc00000f8`, `| 0x200` for two-sided lighting, then `| 0x100` when nothing is culled, `| 0x4000`
for `GL_FRONT` or `| 0x15000` for `GL_BACK`.

`GL_FRONT_AND_BACK` culling is **not expressible**: the vendor's triangle functions special-case only
`GL_FRONT` (`0x404`) and `GL_BACK` (`0x405`), and what it does for both was never traced. A client
that means "cull everything" must drop the draw itself.

### 8.7.7 Clip mode, light function, texcoord function

| Register | Word | Values |
|---|---|---|
| 32 | `0x1c010001` | `0xda` clipping disabled, `0xe4` user planes |
| 33 | `0x1c010801` | the number of enabled planes, 0..6 |
| 41 | `0x1c014801` | the five per-class routine ids the `0x24` override displaced, packed `points \| lines<<6 \| triangles<<12 \| quads<<18 \| polygon<<24` |
| 50 | `0x1c019001` | light function: `0` unlit/unfogged, `0x88` fog only, `0x81` infinite lights, `0x83` positional, `0x85` attenuated / spot / local viewer |
| 51 | `0x1c019801` | texcoord function: `0` on the disable transition, `0xa0` one unit no texgen, `0xa4` the S,T sphere pair with an identity matrix, `0xa5` the general texgen form, `0xa6` two units |
| 58 | `0x1c01d001` | the packed-vertex execution selector, `table[mask \| 0x40]` |

Register 50 is easy to omit and expensive to get wrong. The simple routine `0x10` computes fog
without it, which is why an untextured fogged draw works with the register at zero; the **complex**
routines (`0x20`/`0x22`) take their fog coordinate through it and, without `0x88`, fog at a constant
— measured as every distance reading 0.76x the base value **[HW]**. That is why a fogged two-unit or
3D/cube draw is refused by the kernel unless register 50 was sent and reads `0x88`.

---

## 8.8 State entry classes

Every typed class, from `drm-wildcat/wildcat_drm.h`. Classes **7, 9 and 10 are permanently reserved
and always rejected** so that a pre-interface bring-up client fails closed rather than reaching the
system, RC-select or block-data-unit (BDU, [§8.13.2](#8132-the-first-use-context-image)) paths.

| # | Name | Words | Leading word |
|---|---|---|---|
| 1 | `STATE_TRANSFORM` | 17 | `0x1d000010` |
| 2 | `STATE_VIEWPORT` | 19 | `0x10808006` |
| 3 | `STATE_CLIPCULL` | `1 + (hdr & 0xff)` | `0x1c01xxxx`, or `0x1c00d801` |
| 4 | `STATE_RASTER` | `1 + (hdr & 0xff)` | `0x1c40/0x1c41/0x1c42/0x1c81xxxx`, or `0x1c453002` |
| 5 | `PRIM_TRIANGLES` | `3 + count * stride` | `0x6201433a` |
| 6 | `FLUSH_TRAILER` | 7 | `0x00400006` |
| 7 | *reserved* | — | always rejected |
| 8 | `STATE_VMODES` | 6 | `0x1080b005` |
| 9, 10 | *reserved* | — | always rejected |
| 11 | `STATE_DEPTH` | 12 | `0x00400008` |
| 12 | `STATE_FRAGMENT` | ≥ 12, composed | `0x00400008 + …` |
| 13 | `STATE_TEXTURE` | 10, 20, or 31..43 | `WC_CG_PACKET_HEADER(n - 4)` |
| 14 | `STATE_POLYOFFSET` | 13 armed / 10 disarm | `0x00400009` / `0x00400006` |
| 15 | `STATE_PRIM_RASTER` | 10 point / 13 line | `0x00400006` / `0x00400009` |
| 16 | `PRIM_POINTS` | `3 + count * stride` | `0x62810300` |
| 17 | `PRIM_LINES` | `3 + count * stride` | `0x62811315` |
| 18 | `STATE_TEXCOORD` | 22..39 one unit / 44 + planes two units | `0x1d02f010` |
| 19 | `PRIM_TRIANGLES_ATTR` | `2 + n * (14 or 15)` | `0x6201433a` |
| 20 | `STATE_MODELVIEW` | 17 | `0x1d022010` |
| 21 | `STATE_POLYSTIPPLE` | 43 live / 10 disable | `0x00400027` / `0x00400006` |
| 22 | `STATE_MULTISAMPLE` | 43 | `0x00400027` |
| 23 | `STATE_CLIPPLANES` | 25 | `0x10854018` |
| 24 | `STATE_LIGHTS` | `1 + 22 * even(lights)` | `0x10860000 \| n` |
| 25 | `STATE_MATERIAL` | 21, or 40 two-sided | `0x51000000 \| mask` |
| 26 | `STATE_NORMALMATRIX` | 10 | `0x1082a009` |
| 27 | `STATE_LIGHTSTAGE` | 13 | `0x00400009` |
| 28 | `PRIM_QUADS` | `3 + count * stride` | `0x6201736f` |
| 29 | `PRIM_QUAD_STRIP` | `3 + count * stride` | `0x61818377` |
| 30 | `PRIM_POLYGON` | `3 + count * stride` | `0x62019252` |
| 31 | `PRIM_QUADS_ATTR` | `2 + n * (14 or 15)` | `0x6201736f` |
| 32 | `PRIM_QUAD_STRIP_ATTR` | `2 + n * (14 or 15)` | `0x61818377` |
| 33 | `PRIM_TRIANGLE_STRIP` | `3 + count * stride` | `0x61815342` |
| 34 | `PRIM_TRIANGLE_FAN` | `3 + count * stride` | `0x61816252` |
| 35 | `PRIM_LINE_STRIP` | `3 + count * stride` | `0x62813321` |
| 36 | `PRIM_LINE_LOOP` | `3 + count * stride` | `0x62812321` |
| 37 | `PRIM_POLYGON_EDGE` | `4 + n * (10 or 11)` | `0x62019252` |

### 8.8.1 `CMD_STATE_TRANSFORM` — the combined MVP

`{0x1d000010, 16 floats}`. The 16 floats are in stream order, which is **row-major for a column
vector** — the transpose of `glLoadMatrixf` order:

```
clip.x = m[0]*x + m[1]*y + m[2]*z  + m[3]*w
clip.w = m[12]*x + m[13]*y + m[14]*z + m[15]*w
```

`__TC3ValidateGeometry@001375b6` copies the context's model/view/projection product transposed into
the state frame and emits the frame in row order **[VENDOR]**; the layout was then confirmed on
hardware — `m[3]` moved the triangle in x by exactly 0.25 × 1920 px and `m[12]` produced a real
perspective divide **[HW]**.

Routine `0x10` and its cull variants apply this matrix, so a client may submit object-space
positions with a real matrix, or clip-space positions with the identity.

### 8.8.2 `CMD_STATE_MODELVIEW` — the eye-space matrix

`{0x1d022010, 16 floats}`, same stream order. `__TC3ValidateModelView@0013a628` emits the combined
MVP and then, **if and only if** fog is enabled, a second matrix taken from the context's modelview
pointer rather than from the product **[VENDOR]**. The engine derives the fog coordinate in **eye**
space, so this is not redundant with the MVP: the product cannot be taken apart, and a fogged stream
without this matrix fogs against a transformed z. Texgen needs it too — the engine's per-vertex eye
position feeds the reflection/sphere vector.

The kernel enforces the pairing at **primitive** time, not here, because the matrix comes first in
the frame and the entry that arms fog has not been seen yet. The rule is one-directional: a fogged
primitive must have a matrix, but a matrix with no fog is only stale state, so a submission mixing
fogged and unfogged draws is legal. The guard covers the triangle, point, line and per-attribute
classes; the three n-gon classes are outside it, so a fogged n-gon needs the matrix by the client's
own discipline.

### 8.8.3 `CMD_STATE_VIEWPORT` — the viewport and its companion block

Seven words of viewport followed by a fixed twelve-word companion, one entry:

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_viewport() */
float xscale = (float)width * 0.5f;
float yscale = (float)height * 0.5f;
float zscale = (float)(0.5 * 4294967040.0);

wc3c_put(s, WC_TC_LOAD_VIEWPORT);			/* 0x10808006 */
wc3c_put_f(s, xscale);
wc3c_put_f(s, (float)((double)xscale + 4096.005));
wc3c_put_f(s, yscale);
wc3c_put_f(s, (float)((double)yscale + 4096.005));
wc3c_put_f(s, zscale);
wc3c_put_f(s, zscale);
wc3c_put(s, WC_CG_PACKET_HEADER(11));
wc3c_put(s, WC_CG_ENVELOPE_OPEN_TOKEN);
wc3c_put(s, WC_CG_ENVELOPE_OPEN);
wc3c_put(s, WC_CG_LOAD_RANGE(0x61, CG_VPXOFF, CG_VPYOFF));	/* 0x61000006 */
wc3c_put(s, 0xfffffc00);
wc3c_put(s, 0xfffffc00);
wc3c_put(s, WC_CG_LOAD(0x64, CG_WNDORG));			/* 0x64000001 */
wc3c_put(s, (height - 1) << 16);
wc3c_put(s, WC_CG_LOAD(0x61, CG_GCR));				/* 0x61000001 */
wc3c_put(s, WC_CG_GEOMETRY_MODE_BASE);
wc3c_put(s, WC_CG_ENVELOPE_CLOSE);
wc3c_put(s, WC_CG_ENVELOPE_CLOSE_TOKEN);
```

Notes that cost time if missed:

- **The centre addition is done in double precision** against the constant `4096.005`, reproducing
  `ogl_ifb_eval_vp_xform@0x00144120` **[VENDOR]**.
- **The six floats alone produce zero samples.** The companion block is what made the first triangle
  appear on hardware **[HW]**; its geometry-mode operand is the value
  `ogl_ifb_init_default_state@0x0016b0ac` initialises.
- **`ZScale = ZCenter = 0.5 × 0xffffff00 = 2147483520.0` (`0x4effffff`).** This is the RHEL3 value:
  `__CGValidateGeometry@000fc134` computes `half = dwDepthMaxValue * 0.5` and
  `WCRendInitializeContext@0004f042` sets `dwDepthMaxValue = 0xffffff00` **[VENDOR]**. The Solaris
  device library arrives at exactly **half** that (`0x4e800000`), because it halves the range itself
  and then scales by `2147483647.0`. Using the Solaris value puts every fragment at half its depth —
  invisible while a frame clears depth to 1.0, and wrong the moment depth is read back: measured, a
  fragment at window z 1.0 read back 0.4987 and one at 0.5 read back 0.2512 **[HW]**.
- The window-extent operand is `(height - 1) << 16` and the kernel compares it against its own
  target's extent, so `height` must be the live surface height. A client holding a stale scanout size
  has *every* draw rejected here, which is why the kernel's rejection message prints the target.

### 8.8.4 `CMD_STATE_CLIPCULL` and `CMD_STATE_RASTER` — the plain register loads

These two classes carry the class-`0x1` register loads of
[§8.3.2](#832-the-register-load-words-and-their-length-rule), one packet per entry, split by header
family:

- **`CLIPCULL`** takes `0x1c01xxxx` and the one out-of-range exception `0x1c00d801` (register 27,
  which sits below the `0x1c01` range only because bit 16 of the register field is clear).
- **`RASTER`** takes `0x1c40xxxx`, `0x1c41xxxx`, `0x1c42xxxx`, `0x1c81xxxx` and the exception
  `0x1c453002`.

Both are length-checked as `1 + (hdr & 0xff)`, and several payloads are value-checked: the execution
selector must be one of `0x1a`, `0x1b`, `0x21`, `0x1c`, `0x1d`; the vertex output function must be
`0xbc`..`0xbf`; the light function one of `0`, `0x81`, `0x83`, `0x85`, `0x88`; the clip mode `0xda`
or `0xe4`; the plane count ≤ 6; register 27 must fit the mask `0x0000f9f5` with a light count ≤ 8.

### 8.8.5 `CMD_STATE_VMODES` — the five vertex-mode words

Exactly six words, the packet of [§8.6.2](#862-the-vertex-mode-a-five-word-packet). The validator
recomputes words 3, 4 and 5 from words 1 and 2, checks the per-face terms against the three legal
values, checks the target field against the binding the stream has established, checks bit `0x20`
against the running unit count, and then derives the vertex stride. A mode whose stride is zero is
refused outright.

### 8.8.6 `CMD_STATE_DEPTH` — the depth-only transition

Twelve words: the envelope, `Wait`, the routing word, `{0x63000080, alpha/depth control}`,
`{0x61000001, geometry mode}`, close. The payload may set only bit 31 (depth write) and bits [18:16]
(the compare function) — mask `0x80070000`, narrower than the fragment class's, which also opens the
alpha function and reference.

It is the depth-only path a client takes when the kernel does not advertise the blend feature, and
the full `CMD_STATE_FRAGMENT` frame replaces it otherwise. Like every other framed class its routing
word is checked against the **live** one
([§8.5.2](#852-setpipelinerouting--and-why-it-is-shared-state)), so a client that composes
`0x540800ff` here is accepted. The reference client's emitter has no unit count to compose it from
and hardcodes the broadcast form, so *its* depth block is refused while two units are bound —
deliberately, so it fails loudly instead of drawing with unit 1 silently switched off.

### 8.8.7 `CMD_STATE_FRAGMENT` — one composed bank-`0x63` frame

The largest state class, and the only one whose length is not a small whitelist. It is a single
PassThrough-bracketed frame whose leading `PacketHeader` count **is its own payload length** —
`8 + the terms present`:

```
8   base (envelope, Wait, routing, alpha/depth pair, geometry-mode pair)
+2  fog colour                       {0x63000004, packed RGB, alpha byte zero}
+33 fog ramp                         {0x68000000, 32 words}
+3  scissor                          {0x63000018, min, max}
+4  stencil                          {0x63000100, control} {0x63000200, write mask}
+2  blend                            {0x63000400, control}
+2  blend colour                     {0x63000800, packed RGBA}
+2  logic op                         {0x63004000, control}
+4  destination alpha                {0x63008000, byte mask} {0x64000200, framebuffer mode}
```

That is a word budget, not the layout. The **physical order** is

```
PacketHeader · PassToken 2 · PassThrough 0 · Wait · routing
  · [fog colour] · [fog ramp] · [leading scissor] · alpha/depth pair
  · [stencil] · [blend] · [blend colour] · [logic op] · [scissor]
  · [destination alpha] · geometry-mode pair
  · PacketHeader(2) · PassThrough 1 · PassToken 1
```

— the fog pieces lead, the geometry-mode pair is always last before the close, and the scissor
triple has the two legal positions described below. The payload encodings themselves are
[chapter 10](10-fragment-pipeline.md): alpha and depth control [§10.5.1](10-fragment-pipeline.md)
and [§10.6](10-fragment-pipeline.md), stencil [§10.7](10-fragment-pipeline.md), blend
[§10.8](10-fragment-pipeline.md), colour mask and framebuffer mode
[§10.9](10-fragment-pipeline.md), logic op [§10.10](10-fragment-pipeline.md), scissor
[§10.11](10-fragment-pipeline.md), the fog colour and ramp
[§9.15](09-geometry-engine.md).

Sub-blocks appear in the vendor's own producer order, which after the fog lead is also ascending
register order **[VENDOR]** (`__CGValidateFragmentRegisters@00100c52`; the scissor triple has two
legal positions — leading, in the destination-alpha form, and the historical slot before the write
mask otherwise, and a leading scissor without destination alpha is refused). The kernel parses the
frame by its **register words**, not by its length, then cross-checks the header count, the geometry
mode's feature bits and the exact frame length against what it found.

Cross-checks worth knowing before building one:

- every optional register must agree **in both directions** with its geometry-mode enable bit —
  the bit without the registers runs the previous frame's comparison, the registers without the bit
  are dead words;
- the depth-write bit comes from the write mask **alone**, independent of the depth test. That looks
  like a GL violation and is exactly what the vendor does; it is a faithful transcription, not a bug
  to correct. Gating the depth unit is the geometry-mode bit's job;
- the fog ramp is checked against its own invariant rather than waved through: each entry is
  `level | (level_n − level_{n+1}) << 16` with a 10-bit level, so `slope[i] == level[i] − level[i+1]`
  must hold for every `i < 31`;
- the alpha/depth payload may carry only bit 31 (depth write), bits [18:16] (the depth compare
  function), bits [10:8] (the alpha function) and bits [7:0] (the alpha reference) — mask
  `0x800707ff` — and a function without its enable bit, or an alpha reference with the alpha test
  off, is refused;
- the destination-alpha framebuffer-mode word may carry only bit 31 from the client; the kernel
  replaces it with its own target's colour mode plus that bit;
- the destination-alpha sub-block is refused outright unless the module parameter `alpha_buffer` is
  non-zero (it is by default), and the whole frame is `-EOPNOTSUPP` if it carries stencil or
  destination alpha while a multisample visual is live.

The frame is followed, in the same emission, by its dependent `CMD_STATE_VMODES` packet and — when
fog is on — the geometry-side fog pair `{0x1c41a002, scale, derived bias}` and
`{0x1c41b002, offset, bias}`, then the fog vertex output function and packed selector, then register
50. The fragment block **must be emitted last** among the blocks that move the vertex mode, because
the kernel arms a "the next entry must be `VMODES`" requirement when a fragment transition implies a
new mode ([§8.14.2](#8142-the-vertex-mode-expectation)).

### 8.8.8 `CMD_STATE_TEXTURE` — the sampler bind

One PassThrough-bracketed frame whose header low bits are **its own word count minus four**. Three
shapes:

| Words | Form |
|---|---|
| 10 | never textured — the geometry mode alone (the vendor's gate never opens, so no stage record is sent) |
| 20 | the enabled → disabled transition — both five-word `0x6d` records re-sent **zeroed**, then the geometry mode |
| 31..43 | enabled |

The enabled form carries, in order: envelope, `Wait`, routing, two five-word texture-environment
records (`0x6d00000f` for stage 0 and `0x6d01000f` for stage 1, each `combine`, `rgb operand`,
`alpha operand`, packed environment colour), the load-routing word, the six-register sampler group
`0x62380007` with its six payloads, the address header and one address per bound map slot,
optionally unit 1's own routing plus group plus address, `0x5c0000ff`, and
`{0x61000001, geometry mode}`. The word-level meaning of the sampler group is
[chapter 11](11-textures.md); what matters here is the framing:

- **the address header names one slot per bound map, bit 3 being slot 0** — `8 << lod` per required
  level, then one address word per set bit, ascending. A single level is `0x62000008`; a six-face
  cube is `0x620001f8` (slots 0..5) **[VENDOR]**;
- the header's low bits must equal the entry's own length minus four, so a mip chain lengthens the
  entry by one word per extra level and the count has to be **computed**, not chosen from a table;
- re-sending both `0x6d` records zeroed is what actually tears a unit down. Without it the unit keeps
  sampling on a draw that carries no coordinate at all — an untextured triangle came out in texture
  colours, varying per pixel **[HW]**. But that arm is reached only on a genuine
  enabled → disabled transition: emitting it in a never-textured context stopped the triangle
  painting at all **[HW]**.

Three further packets are **transition-gated** exactly as the vendor gates them, and this is not
cosmetic — sending them unconditionally is what broke the first hardware attempt:

| Packet | Gate |
|---|---|
| `0x1c453002` register 166, wrap control (a `CMD_STATE_RASTER` entry) | only while a unit is effectively enabled — **never** with texturing off, not even to restore the zero |
| `0x1c019801` register 51, texcoord function | only on a real on/off transition |
| `0x1c00d801` register 27, geometry lighting control | only when its value actually changes |

Register 166 is a per-axis "this axis is `GL_REPEAT`" mask (`0x10` S, `0x20` T, `0x40` R, shifted by
four per unit, bit 31 set once unit 1 is enabled) and is **not** the sampler's wrap code — clamping
an axis clears its bit here while setting a non-zero code in the sampler's configuration word. Only
unit 0's nibble reaches register 27 (`glc = (glc & 0xffffff0f) | (local & 0xf0)`).

### 8.8.9 `CMD_STATE_TEXCOORD` — texture matrices and texgen codes

Each unit's blocks go out in `__TC3ValidateTexturing@00138dc4`'s order — the texture matrix, the
GL_OBJECT_LINEAR plane block when a coordinate is object-linear, then the four function codes
**[VENDOR]**. The codes are `0xa8` (take it from the vertex), `0xa9` object-linear (any coordinate),
`0xab` sphere map (S and T only), `0xac` normal map and `0xad` reflection map (S, T, R); Q is `0xa8`
or `0xa9`. The plane block is `{0x10839000 | n, n floats}` (unit 1: `0x1084b000 | n`) with
`n = 4 × (highest object-linear coordinate + 1)`, rows S, T, R, Q. Two accepted forms:

- **One unit, texgen or a live texture matrix: 22 words plus the planes.** `{0x1d02f010, 16}`,
  `[planes]`, `{0x10837004, S, T, R, Q}`. The matrix may carry any values (`FEATURE_LINEAR_TEXGEN`),
  and a non-identity one is live state on its own. All four codes `0xa8` with the identity matrix is
  legal and is the **off-transition restore**: send it once when texgen stops while the unit stays
  bound, because these code registers have no enable bit and register 51 returning to `0xa0` does
  not clear them. Anything else arms texgen for the primitive checks
  ([§8.14.4](#8144-cross-draw-state-and-the-primitive-checks)).
- **Two units: 44 words plus the planes.** Unit 0's blocks (`0x1d02f010`, `[0x10839000 | n]`,
  `0x10837004`), then unit 1's (`0x1d041010`, `[0x1084b000 | n]`, `0x10849004`), identity matrices.
  Once unit 1 is enabled the vendor makes both units' blocks unconditional (`__TC3ValidateTexturing`
  sets an internal flag that opens both gates) **[VENDOR]**, and register 51 becomes `0xa6`. Either
  unit's codes may generate (`FEATURE2_TWO_UNIT_TEXGEN`); all `0xa8` and no planes is the plain
  two-unit block.

A **one-unit, no-texgen** stream must not send this class at all: a hardware bisect showed the
textured quad samples every texel correctly without those blocks once the sampler's configuration
word carries the real extents, so under texcoord function `0xa0` the engine consults neither register
block **[HW]**.

### 8.8.10 `CMD_STATE_POLYOFFSET` and `CMD_STATE_POLYSTIPPLE`

Both write **Cougar register 7** (`CG_PLYGNCTRL`, `0x2087`), which is one word with several fields
and which **persists across submissions**. Two consequences:

1. **Order matters**: polygon offset first, polygon stipple/smooth second, because the latter
   composes all active fields into the word it writes.
2. Each field needs an explicit **disable form** on the live → dead transition, or the hardware
   keeps offsetting, stippling or smoothing.

```
polygon offset, armed (13 words)
  0x00400009 envelope Wait routing
  {0x61000080, 0x00800000}                     armed bit
  {0x61006000, factor (raw float), trunc(units * 256)}
  close
polygon offset, disarmed (10 words)
  … {0x61000080, 0} …

polygon stipple, live (43 words)
  0x00400027 envelope Wait routing
  {0x61000080, 0x400ffc00 | offset armed bit}
  {0x67000000, 32 mask words}
  close
polygon stipple, disable (10 words)
  … {0x61000080, offset armed bit} …
polygon smooth, without a stipple mask (10 words)
  … {0x61000080, 0x90000000 | offset armed bit} …
```

The stipple field is `0x400ffc00` — bit 30 enables the unit and the two five-bit index masks are
`size − 1` for a 32×32 pattern; the register's full field split is
[§10.12.1](10-fragment-pipeline.md). The 32 mask words are unconstrained (any pattern is a legal
pattern) and travel in wire form: bit *b* of a wire word is the pixel at x = *b*, and a set bit
draws.

**The wire word's index is not its row.** Wire word *u* is applied at the device rows whose
scanline index *d* satisfies `(d mod 32) == (31 − u) mod 32` **[HW]** — so from a GL stipple held as
32 rows MSB-first, `wire[u] = reverse_bits(stipple[(31 − u) & 31])`. Neither vendor driver states
this; both copy their rows out in order and leave the register's phase field zero, so it had to be
measured, and a surface whose height is a multiple of 32 cannot distinguish it from a plain
bottom-up count. [§10.12.2](10-fragment-pipeline.md) and
[§10.12.3](10-fragment-pipeline.md) carry the derivation.

The offset block also writes three Tomcat records as ordinary `RASTER`/`CLIPCULL` entries — the raw
float factor into register 59, and the raster/clip output pairs with `0xb9`/`0x9b` in the front slot
when the offset is armed **and** the factor is not 1.0 (the vendor's own derived flag). It must be
emitted **after** the texture block, because it overrides the clip-output pair that block wrote. The
stipple/smooth block also writes `{0x1c41c002, 0, mode}`, the geometry side's copy of the same register.

### 8.8.11 `CMD_STATE_PRIM_RASTER` — point and line raster state

Ten words for points, thirteen for lines, always with the **broadcast** routing word (two units are
triangle-list only, and this block precedes the texture block that establishes the units):

```
points (10)   … {0x61000008, diameter - 1, or 0 when smooth} …
lines  (13)   … {0x61000030, line mode, stipple pattern}
                 {0x61000040, AA-line quality} …
```

The line mode carries the integer width minus one, or bit 31 for a smooth line, plus
`(factor - 1) * 0x2000 | 0x40000f00` when line stipple is live. The AA-line quality word is **zero**,
the vendor default: an unconfigured RHEL3 machine ran zero, and `0x8991` is selected only when an
`xorg.conf` option asks for it. What the two values do to coverage is
[§10.14.3](10-fragment-pipeline.md); what matters for the stream is that **neither takes a width** —
a smooth line is one pixel of coverage at any `glLineWidth` on this hardware, and the vendor's own
producer ORs the width into the line mode only on the *not*-smooth arm **[HW]**.

A triangle draw whose polygon mode draws edges or vertices rasterizes them with these very same
registers, so it must carry the corresponding block; the kernel checks that
([§8.14.4](#8144-cross-draw-state-and-the-primitive-checks)).

### 8.8.12 `CMD_STATE_MULTISAMPLE`

Exactly 43 words: `PacketHeader(39)`, envelope, `Wait`, routing, `{0x63010000, MSCTRL}`,
`0x6c000000` and 32 dither words, close. The kernel accepts only control words that reduce to
`0x800021ed` outside three variable fields — bit 1 (the rasterization enable), bits [26:16] (the
8-bit sample-coverage value at [23:16] plus coverage enable at 24, coverage invert at 25 and
alpha-to-coverage at 26) and bit 30 (alpha-to-one) — and requires all 32 dither words to be
**zero**. With multisampling live it also pins the raster and clip output rows and the packed
selector ([§8.7.3](#873-raster-output-functions-0x1c40e002-front-and-back)).

### 8.8.13 `CMD_STATE_CLIPPLANES`

`{0x10854018, 24 floats}` — six planes into state-frame registers 168..191, free-valued. This is the
Solaris flat form (enabled planes first, the rest zero, with the count in register 33); the RHEL3
driver nests the same registers inside its `0x1c010801` payload instead. A zero plane keeps every
vertex, so the padding is a no-op either way.

**The planes are object-space.** Routine `0x24` dots them with the **raw vertex** and ignores the
modelview register: measured, an identity modelview with object-space planes cut at the exact
predicted column, while the real modelview with eye-space planes cut where those numbers read as an
object plane **[HW]**. So a client sends `MVPᵀ · plane`, whatever else the frame carries. (The vendor
stores its planes in eye space, which is only correct while its modelview is the identity at draw
time.)

The registers that make the planes live — mode `0xe4`, the count, and the displaced per-class ids in
register 41 — travel as `CLIPCULL` entries and are pinned at primitive time.

### 8.8.14 `CMD_STATE_LIGHTS`

`{0x10860000 | n, n words}` into state-frame registers 192.., **22 words per light**, the light count
rounded up to an even number with the padding light **all zero**; 1..32 lights. Per light the layout
is, with the words the validator pins marked:

| Words | Content |
|---|---|
| 0..2 | direction, or the object-space position for a positional light |
| 3 | **`0.0` directional, `-1.0` (`0xbf800000`) positional** |
| 4..6 | half vector, or the negated spot direction |
| 7 | **spot exponent, `0` when there is no spot** |
| 8..10 | ambient colour |
| 11 | **cos of the spot cutoff, `-2.0` (`0xc0000000`) when there is no spot** |
| 12..14 | diffuse colour |
| 15 | **pad, must be `0`** |
| 16..18 | specular colour |
| 19..21 | **attenuation (constant, linear, quadratic); `1.0, 0, 0` when unattenuated** |

The direction, half vector and colours are the client's. The kernel **derives** the light function
register 50 demands from this table — `0x85` if any light attenuates or spots, else `0x83` if any is
positional, else `0x81` — and refuses a mismatch, so a wrong function word cannot mis-light.

### 8.8.15 `CMD_STATE_MATERIAL`

21 words, or 40 for the two-sided form. `{0x51000000 | mask, 0}` is the colour-material control
(`__TCColorMaterial@002211f4` emits exactly that pair **[VENDOR]**; the top byte collides with the
Cougar `Noop` opcode and the encoding is not otherwise derived), followed by the five
`GL_FRONT_AND_BACK` current-attribute commands:

| Command | Floats | Attribute |
|---|---|---|
| `0x30005603` | 3 | ambient |
| `0x30006604` | 4 | diffuse |
| `0x30007603` | 3 | specular |
| `0x30008603` | 3 | emission |
| `0x30009601` | 1 | shininess |

The two-sided form appends the same five with the face nibble `4` (`0x30005403`, `0x30006404`,
`0x30007403`, `0x30008403`, `0x30009401`) to override the back face. The colour-material mask is
ambient `0x01`, diffuse `0x04`, ambient-and-diffuse `0x05`, specular `0x10`, emission `0x40`, shifted
left by one for the back face and OR-ed with itself for both faces, plus **`0` for colour material
off**, which is what an ordinary material block carries; the kernel accepts only those producible
values.

> The attribute ids 7 and 8 are the ones `GL_SPECULAR` (`0x1202`) and `GL_EMISSION` (`0x1600`) select,
> **in that order**. Quoting these two enum values from memory rather than from `gl.h` swaps them,
> and the symptom is a material specular sent as emission — uniformly white lit pixels with no
> highlight.

### 8.8.16 `CMD_STATE_NORMALMATRIX`

`{0x1082a009, 9 floats}` into registers 84..92 — the modelview inverse-transpose 3×3. The word order
is the vendors' scrambled one: row 0 straight, row 1 **rotated**, row 2 straight,

```
[IT00 IT01 IT02   IT12 IT10 IT11   IT20 IT21 IT22]
```

proved twice **[VENDOR]** (the RHEL3 driver's inverse-transpose copy and the Solaris
`ogl_ifb_eval_modelview_inv_transpose`'s `[N0 N4 N8 N9 N1 N5 N2 N6 N10]` over a column-major matrix)
and confirmed on hardware by rotated texgen arms **[HW]**. The lit paths send the identity here,
which the object-space routines demonstrably never read; texgen is the first consumer with a live
matrix, which is why the order matters.

### 8.8.17 `CMD_STATE_LIGHTSTAGE`

Exactly 13 words: envelope, `Wait`, the live routing word, then the Cougar lighting stage
`{0x6d02000f, D0, D4, D8, DC}` and the close, where `D0`..`DC` are the four stage words the vendor
calls `dwTcStateWordD0`, `D4`, `D8` and `DC`. `D0` is `0x600`, or `0x80000600` when the specular is
kept separate under texturing; `D4` is `0x8281`, `D8` is `0x81`, `DC` is `0`. `__C3ValidateSystem`
emits this block on its lighting-enabled arm and never otherwise **[VENDOR]** — a driver that never
lit therefore left the stage unconfigured, and every lit routine then read as white.

### 8.8.18 Separate specular is four words or none

`GL_SEPARATE_SPECULAR_COLOR` is driven by four words in four different blocks, and the hardware needs
all four **[HW]**:

| Where | Word |
|---|---|
| vertex mode | bit `0x100000` |
| geometry mode | bit `0x40000` |
| clip output | row `0x94` |
| lighting stage | `D0 = 0x80000600` |

Measured: the stage word alone changes nothing (64/64/64 in the probe's readback); the Tomcat pair
alone makes the engine emit the specular separately and nobody adds it back (32/32/32, the specular
lost); all four give the highlight on top of the texture (255/255/255). The kernel therefore takes
the four together or none of them, and only inside the measured envelope — one 2D unit, lit, `FILL`
faces, smooth, no fog, multisampling, user clipping or two-sided lighting.

### 8.8.19 `CMD_FLUSH_TRAILER` — the mandatory seven-word tail

Every DRAW must end with exactly these seven words:

```c
/* drm-wildcat/wildcat_main.c, wc_flush_trailer[] */
WC_CG_PACKET_HEADER(6),		/* 0x00400006 */
WC_CG_ENVELOPE_OPEN_TOKEN,	/* 0x5b000002 */
WC_CG_ENVELOPE_OPEN,		/* 0x5a000000 */
WC_CG_LOAD(0x63, 0x20c7),	/* 0x63800000 */
0x00000000,
WC_CG_ENVELOPE_CLOSE,		/* 0x5a000001 */
WC_CG_ENVELOPE_CLOSE_TOKEN,	/* 0x5b000001 */
```

These are the same words the RHEL3 driver's `__TCFlushContext`, the Solaris `ogl_ifb_flush_cache*`
routines and the Solaris DDX idle path all emit **[VENDOR]**.

`0x63800000` is a bank-`0x63` load of register `0x20c7` with one zero operand. **`0x20c7` has no name
in either vendor register dump**, so it stays numeric; only its producer semantics — a fragment
flush/idle marker — are proved.

---

## 8.9 Primitive packets

### 8.9.1 The four-part shape

Every packed primitive packet is exactly:

```
begin header word        per class, from the table below
begin word               (exec_word & 0x8ffffbfe) | format_word | vertex_count
vertex payload           count * stride floats, little-endian
0x61c00000               the primitive terminator
```

with the count in **bits [8:0]** of the begin word. The vendor back-patches that field when the
primitive ends (`__TCEnd`), which is why the count is in the *begin* word **[VENDOR]**.

```c
/* drm-wildcat/wildcat_3d_client.h, wc3c_emit_primitive_iva() */
uint32_t exec_word = WC_TC_VERTEX_EXEC_WORD(exec_function);
…
begin = (exec_word & WC_TC_VERTEX_EXEC_KEEP_MASK) | iva | n_vertices;
```

`WC_TC_VERTEX_EXEC_KEEP_MASK` is `0x8ffffbfe`: it clears bits [30:28], bit 10 and bit 0 — which is
every bit the template sets — so of the execution word only the **routine field [27:22]** survives,
and the format word and the count supply everything else.

### 8.9.2 The begin headers

Read out of `__TCBeginHeaders@00233a1c` **[VENDOR]**:

| Class | Header | Entry type | Vertex quantum | Maximum |
|---|---|---|---|---|
| `GL_POINTS` | `0x62810300` | 16 | 1 | 511 |
| `GL_LINES` | `0x62811315` | 17 | 2 | 510 |
| `GL_LINE_LOOP` | `0x62812321` | 36 | 1, minimum 2 | 511 |
| `GL_LINE_STRIP` | `0x62813321` | 35 | 1, minimum 2 | 511 |
| `GL_TRIANGLES` | `0x6201433a` | 5, 19 | 3 | 510 |
| `GL_TRIANGLE_STRIP` | `0x61815342` | 33 | 1, minimum 3 | 511 |
| `GL_TRIANGLE_FAN` | `0x61816252` | 34 | 1, minimum 3 | 511 |
| `GL_QUADS` | `0x6201736f` | 28 | 4 | 508 |
| `GL_QUAD_STRIP` | `0x61818377` | 29 | 2, minimum 4 | 510 |
| `GL_POLYGON` | `0x62019252` | 30 | 1, minimum 3 | 511 |

The line strip and line loop headers are proven: the engine draws a native strip or loop pixel for
pixel like GL's list of its segments — the loop closing itself, wide and smooth lines included — and
takes 511 vertices in one packet **[HW]** ([§9.9.8](09-geometry-engine.md#998-points-and-lines)). A loop
longer than one packet is the client's to send as strips, the last carrying the first vertex again:
`__glim_DrawArrays@000a1422` draws every batch of a split loop as `GL_LINE_STRIP` and appends the first
vertex to the last **[VENDOR]**. The triangle strip and fan headers are proven: the engine draws
a native strip or fan pixel for pixel like GL's triangle list of the same vertices, culls it with
GL's alternating winding, and takes 511 vertices in one packet **[HW]**
([§9.9.7](09-geometry-engine.md#997-triangle-strips-and-fans)).

Triangles, quads, quad strips and polygons all execute with **identical framing**; only the header
word and the vertex quantum differ. The engine reads the primitive type from the header, which is
what makes the difference observable: measured on silicon, a `LINE`-mode quad leaves the diagonal
midpoint dark, which a triangle decomposition could not do **[HW]**.

The execution word assignment follows: `__TC3FillVertexExecAddressTable@001399ba` gives triangle
strips, triangle fans, quads and quad strips **the same** execution word as triangles in every state, and the polygon slot too while
both faces are `FILL`. The one exception is a non-`FILL` polygon, which runs routine `0x25`
(`0x79400401`). Lines, line strips and line loops share one word, the lines' **[VENDOR]**.

### 8.9.3 The count field, and what the validator enforces

One begin packet carries at most 511 vertices. Per class:

| Entry | Rule |
|---|---|
| `PRIM_TRIANGLES`, `PRIM_TRIANGLES_ATTR` | multiple of 3, 3..510 |
| `PRIM_QUADS`, `PRIM_QUADS_ATTR` | multiple of 4, 4..508 |
| `PRIM_QUAD_STRIP`, `PRIM_QUAD_STRIP_ATTR` | even, 4..510 |
| `PRIM_POLYGON`, `PRIM_POLYGON_EDGE` | 3..511 |
| `PRIM_TRIANGLE_STRIP`, `PRIM_TRIANGLE_FAN` | 3..511 |
| `PRIM_LINE_STRIP`, `PRIM_LINE_LOOP` | 2..511 |
| `PRIM_POINTS` | 1..511 |
| `PRIM_LINES` | even, 2..510 |

For the ten packed classes the entry's word count must be exactly `3 + count * stride`, with
`stride` derived from the format word and cross-checked against the stride the established vertex
mode implies. The three per-attribute classes carry no count field at all: the length is `2 + count * 14`
(or `× 15` with vertex alpha) and the count is derived from the word span
([§8.11](#811-the-per-attribute-vertex-stream)).

The edge-flagged polygon has no count field either: its length is `4 + count * 10` (or `× 11` with
vertex alpha) and the count is derived from the word span
([§8.11.1](#8111-the-edge-flagged-polygon)). That class is also how a polygon longer than one packet
is drawn: the client splits it and hides the edges the split creates.

---

## 8.10 Packed vertex layouts

### 8.10.1 The format word

The format word (the emitter's `iva`) is an accumulation of literal terms over the base
`0x70000000` **[VENDOR]** (`__TCBeginTests@00218748` and `__TCCheckForIVAModeTransition@001b71ac`
build the identical layout; `__TCDetermineIVAStateFromTomcatHeader@001b70b2` reads the same fields
back):

| Term | Value |
|---|---|
| position, 2 / 3 / 4 components | `0x200` / `0x400` / `0x600` |
| normal | `0x800` |
| colour RGB / RGBA / one RGBA8 word | `0x3000` / `0x4000` / `0x7000` |
| texture coordinate, 1 / 2 / 3 / 4 components | `0x8000` / `0x10000` / `0x18000` / `0x20000` |

Those terms are **component-count fields** over the base **[VENDOR]**:
`__TCCheckForIVAModeTransition@001b71ac` derives each field from the vertex's attributes, counts
the stride from them, and `__TCDetermineIVAStateFromTomcatHeader@001b70b2` maps every value back:

| Bits | Field | Values |
|---|---|---|
| [17:15] | texture-coordinate component count | 1 → `0x8000`, 2 → `0x10000`, 3 → `0x18000`, 4 → `0x20000` |
| [14:12] | colour | RGB → `0x3000`, RGBA → `0x4000`, one RGBA8 word → `0x7000` |
| 11 | normal present | `0x800` |
| [10:9] | position component count | 2 → `0x200`, 3 → `0x400`, 4 → `0x600` |

The reference stack still sends only words it has seen proved, as literals: the fourteen below,
and the four packed layouts of [§9.4.6](09-geometry-engine.md#946-packed-vertices).

### 8.10.2 Attribute order and the proved layouts

**Attributes are laid out texture coordinate → colour → normal → position.** So a two-component
coordinate occupies the two *leading* floats and the position is always last.

| Format word | Floats | Layout |
|---|---|---|
| `0x70003400` | 6 | `r g b x y z` |
| `0x70004400` | 7 | `r g b a x y z` |
| `0x70013400` | 8 | `s t r g b x y z` |
| `0x70014400` | 9 | `s t r g b a x y z` |
| `0x7001b400` | 9 | `s t p r g b x y z` (3D / cube) |
| `0x7001c400` | 10 | `s t p r g b a x y z` |
| `0x70023400` | 10 | four coordinate floats + `r g b x y z` |
| `0x70024400` | 11 | four coordinate floats + `r g b a x y z` |
| `0x70003c00` | 9 | `r g b nx ny nz x y z` |
| `0x70004c00` | 10 | `r g b a nx ny nz x y z` |
| `0x70013c00` | 11 | `s t r g b nx ny nz x y z` |
| `0x70014c00` | 12 | `s t r g b a nx ny nz x y z` |
| `0x7001bc00` | 12 | `s t p r g b nx ny nz x y z` |
| `0x7001cc00` | 13 | `s t p r g b a nx ny nz x y z` |
| `0x70007200` | 3 | `c x y` — `c` one RGBA8 word |
| `0x70007400` | 4 | `c x y z` |
| `0x70017200` | 5 | `s t c x y` |
| `0x70017400` | 6 | `s t c x y z` |

All floats are IEEE-754 single precision, written to the command buffer little-endian
([§8.2.4](#824-byte-order)).

### 8.10.3 The dummy texture coordinates the complex routines need

**The complex vertex routines (`0x20` and `0x22`) produce nothing for a packed vertex that lacks
three coordinate words** — lit or not, textured or not. The words may be dummies **[HW]**. That is
what the `0x7001bc00` / `0x7001cc00` layouts carry them for: three dummy coordinates on an untextured
lit draw, and a real `(s, t)` plus a dummy `r` for the one permitted 2D unit.

This is the single most expensive thing to not know about these routines: a stream that is correct
register by register draws nothing until the vertex grows the coordinate words.

### 8.10.4 The four-component coordinate is projective, not two pairs

The packed vertex carries **exactly one** texture coordinate set. Its four-component code is one
**projective `(s, t, r, q)`** — measured with one half-texture transition across a quad at `q = 1`
and three at `q = 0.5`, with unit 1 receiving no per-vertex coordinate at all **[HW]**.

The vendor never packs two coordinate sets either: there are two format-word producers program-wide,
no writer of the context's second-set field anywhere, and its two-unit producer emits one command per
attribute per vertex instead **[VENDOR]**; the reference client routes real two-unit draws through
the per-attribute class below.

With **one** 2D unit the four-component layout (IVA `0x70023400`, `0x70024400` with alpha) is the
vendor's `glTexCoord4` vertex: `__TCCheckForIVAModeTransition@001b71ac` sets the four-component
texcoord field and leaves the routine to the state **[VENDOR]**. The rasterizer divides by q **per
fragment**, as GL's projective rule requires: with q varying from 1 to 3 across a quad and s = u q,
the half-texture boundary lands a quarter of the way across, not in the middle a per-vertex s/q would
give, on routines `0x10` and `0x20` alike and in the two-unit packed form too **[HW]**
(`drm-wildcat/tests/probe/wc3dmultitex.c`, arms `qvary1` and `qvary`). The kernel accepts the
one-unit form on routine `0x10` / `0x1b` with selector `0x1b`, for unlit, unfogged triangle lists
without user clipping or multisampling (`DRM_WILDCAT_FEATURE_PROJECTIVE_TEXCOORD`); the two-unit
four-coordinate packed form stays triangle-list only, with both units bound.

---

## 8.11 The per-attribute vertex stream

`DRM_WILDCAT_CMD_PRIM_TRIANGLES_ATTR` is a triangle list built from **one command per attribute per
vertex**, and it is the only stream that can carry two texture coordinate sets. Transcribed from the
vendor's own two-unit producer `__TCDrawArraysGeneric@0016e992`, in its order **[VENDOR]**:

```
0x6201433a                        begin GL_TRIANGLES, one word
  per vertex:
    0x30002002  s0 t0             unit 0 coordinate
    0x3000f002  s1 t1             unit 1 coordinate
    0x30004003  r g b             colour, or 0x30004004 + r g b a
    (exec & 0x8ffffbfe) | 0x70000401 | 1   x y z    position
0x61c00000                        end
```

14 words per vertex, or 15 with vertex alpha, against the 9 a packed single-texture vertex costs —
but half as many vertices, draws and state blocks, which is the point.

- The attribute field is bits [15:12]: `0x2` coordinate set 0, `0xf` set 1, `0x4` colour. The low
  byte is the component count.
- **There is no total vertex count anywhere.** The primitive ends at `0x61c00000`, and the vendor's
  producer supplies no count either; the kernel derives it from the word span and requires the
  class's quantum (a multiple of three for triangles).
- The position word is the execution address itself with the per-command count of one in bit 0 and
  the XYZ3 bit 10 already set — so for two units' routine `0x20` it is literally `0x78000401`. Bits
  [27:22] are the **only** part of the word a client may choose, and only `0x20` or `0x22` (or `0x24`
  under user clipping) are accepted. All vertices of one primitive must carry the same routine.

The same producer frames every GL mode: the begin word is `__TCBeginHeaders[mode]` and the position
word `aSegmentIds[mode + 0xc]`, which for a quad is the triangles' word **[VENDOR]**. So
`PRIM_QUADS_ATTR` and `PRIM_QUAD_STRIP_ATTR` are this stream under `0x6201736f` and `0x61818377`, in
those classes' quanta, held to filled faces without user clipping or multisampling; two-unit quads,
strips, fog, culling and packet splits draw exactly what the triangle lists draw **[HW]**
(`glwcquads`, second scene; `DRM_WILDCAT_FEATURE2_TWO_UNIT_NGON`).

Under texgen on either unit the vertex opens with the normal, `{0x30001003, nx, ny, nz}`, which the
same producer writes before the coordinates when the normal array is live **[VENDOR]**: 18 words a
vertex, or 19 with vertex alpha. A texgen stream carries it and no other stream may; the generated
unit's coordinate words are still sent and the engine replaces them
(`DRM_WILDCAT_FEATURE2_TWO_UNIT_TEXGEN`).

The state this stream requires: both units bound, the two-unit `CMD_STATE_TEXCOORD` block present, the
packed-vertex selector `0x21`, the vertex output function `0xbe` (`0xbf` fogged, with register 50 at
`0x88`), and a vertex mode whose stride works out to four coordinate floats plus the colour plus the
position.

### 8.11.1 The edge-flagged polygon

A GL edge flag travels as the current-attribute command `{0x30003001, flag}` **[VENDOR]**: inside
`Begin` in `__TCEdgeFlag@0021a3b2`, between primitives in `__TCSetCurrentInVertex@001b8fbc` (which
`__TCBeginTests@00218748` runs before the begin header whenever the current flag changed), and per vertex
in `__TCDrawArraysGeneric@0016e992` when the edge-flag array is enabled, after the texture coordinates
and before the colour. The packed vertex has no edge-flag field — the vendor's "format mask bit `0x100`"
is its client-array mask, not a bit of the format word, whose bits [8:0] are the count — so only this
stream carries edge flags.

`DRM_WILDCAT_CMD_PRIM_POLYGON_EDGE` is a non-`FILL` `GL_POLYGON` in that form:

```
0x62019252                        begin GL_POLYGON
  per vertex:
    0x30003001  flag              edge flag, 0 or 1
    0x30004003  r g b             colour, or 0x30004004 + r g b a
    0x79400401  x y z             position on routine 0x25
0x61c00000                        end
0x30003001  1                     the engine's current edge flag back to 1
```

- The flag is engine state that outlives the primitive, so the entry must end by handing back GL's
  default; the validator refuses an entry without that pair, with a flag other than 0 or 1, with any
  other command word, or with a position word on another routine.
- Once framed, the entry is validated as `PRIM_POLYGON`: a non-`FILL` face on routine `0x25`
  ([§9.9.5](09-geometry-engine.md#995-edge-flags-and-long-polygons)), untextured, unlit, unfogged,
  without texgen, user clipping or multisampling, and the colour width the vertex mode outputs.
- The engine applies GL's rule: a cleared flag on vertex *i* hides the edge from *i* to *i* + 1 under a
  `LINE` face and the point at *i* under a `POINT` face; with every flag set the class draws exactly what
  the packed `PRIM_POLYGON` draws **[HW]**.

A polygon longer than 511 vertices is the client's to split, the way `__glim_DrawArrays@000a1422` splits
one **[VENDOR]**: packet 0 is vertices `[0, m)`; every later packet repeats vertex 0 and continues from
the previous packet's last vertex. The repeated vertex and every packet's closing vertex carry flag 0,
because their edges (to the packet's start, and back to vertex 0) are interior; the polygon's own last
vertex keeps its flag for the real closing edge. Each edge is then drawn once, and under a `POINT` face
each vertex once. Splits at 511, 200, 97, 12 and 5 vertices draw the same pixels as each other and, where
the polygon fits, as one packet **[HW]**. `wc3c_polygon_edge_split` in `wildcat_3d_client.h` is that rule.

---

## 8.12 Assembling a draw

### 8.12.1 Producer order inside a state block

The reference emitter follows the vendor's own validator call order exactly
(`wc3c_emit_default_state_cull_live()`, mirroring `__TC3ValidateSystem@001370a8`). Reordering these
is accepted by the validator but is not the producer order, so it is not done:

1. **geometry** — clip mode, cull control, the three triangle functions, the packed triangle
   functions;
2. **rasterization** — polygon-offset factor, polygon raster mode, point diameter and mode;
3. **function dispatch** — the five vertex-mode words, vertex output function, raster output pair,
   clip output pair, packed-vertex selector;
4. the front/back cull functions.

Around that core, the block order of a complete draw is:

```
transform (MVP)                     ← always
modelview                           ← only a fogged or texgen frame
viewport (+ companion)
primitive raster state              ← points, lines, or a non-FILL polygon mode
core state block  (the four steps above)
multisample control                 ← MSAA visuals
texture bind                        ← must precede the fragment block
polygon offset                      ← must follow the texture block
polygon stipple                     ← must follow the polygon offset block
fragment state (+ its vertex modes, fog pairs, selectors)
lighting  (stage, ambients, table, register 27, register 50, selectors, material)
normal matrix                       ← texgen
per-face cull functions             ← two-unit or complex-routine draws that cull; last of the
                                      blocks that write registers 38/39
clip planes / clip mode
multisample output selectors        ← MSAA visuals
primitive packets
flush trailer
```

The ordering constraints that are not stylistic:

| Constraint | Reason |
|---|---|
| texture **before** fragment | the fragment block must be the last thing that moves the vertex mode ([§8.14.2](#8142-the-vertex-mode-expectation)) |
| polygon offset **after** texture | it overrides the clip-output pair the texture block wrote |
| stipple **after** polygon offset | they share Cougar register 7 and the stipple composes the offset's bit |
| lighting **after** fragment | the fragment block re-arms register 50 every frame and would undo it |
| per-face cull functions after the texture, fragment, lighting and normal-matrix blocks | all four write registers 38/39; the clip block and the multisample selectors do not, and follow |

### 8.12.2 Several draws in one submission

A client may concatenate several draws into one submission, and should: a per-draw submission costs
one ioctl pair each, which was measured at 154 draws and **308 ioctls per Quake III frame**, with
submission accounting for about 30% of the frame's CPU time; batched, the same frame became 7.4
submissions **[HW]**. Two rules govern the batch:

1. **A later state block must declare the binding the stream has already established.** The kernel
   checks every vertex-mode packet's target field and its bit `0x20` against the running binding, not
   only the first — so a second block that says "no texture" after a texture was bound is `-EINVAL`,
   and the *whole* submission is refused, every draw in it, because DRAW reports one error for the
   batch. That is what `wc3c_append_state_block_hw_primitive_live()`'s `live_texture_bits` parameter
   exists for.
2. **One submission installs one execution-table image.** A batch whose primitives demand different
   routines must be cut; the client cuts it on the transition
   (`wildcat_cs_begin()` compares `cs->stream_execute_function` and submits first).

The client also cuts a batch when another worst-case state block no longer fits. The emitter exports
both budgets so the check is one comparison before anything is written, rather than an overflow
discovered half way through a block that cannot be unwound:

| Constant | Value |
|---|---|
| `WC3C_MAX_STATE_BLOCK_WORDS` | 679 |
| `WC3C_MAX_STATE_BLOCK_ENTRIES` | 58 |
| `WC3C_TRAILER_WORDS` / `WC3C_TRAILER_ENTRIES` | 7 / 1 |

### 8.12.3 State deltas

Consecutive draws usually change only their texture bind or their blend state, so re-emitting the
core block per draw is pure overhead — about 170 words and 30 typed entries a draw in Quake III
**[HW]**. The reference client keeps a small memo (`struct wildcat_cs_core_key`: target extent,
execution function, the stream's texture bits, the two matrices, the cull state and the primitive
raster state) and, when it matches, skips the core block and emits only the texture-to-end sections;
when the texture and fragment state match too, nothing at all goes out ahead of the primitive. Blocks
whose transitions the memo does not model — multisampling, n-gons, polygon offset, stipple, lighting,
clip planes, texgen — force the full emission whenever any of them is live or has just switched off.

`WILDCAT_STATE_DELTA=0` disables the memo and `WILDCAT_BATCH=0` restores one submission per GL draw;
both exist so the two optimisations can be measured against a single build.

### 8.12.4 The client's command arena

The command buffer is a **ring, not a buffer**. A single command buffer forces a rendezvous with the
engine on every submission: the client cannot refill it until the DMA has finished reading it.
Nothing needs the wait — every kernel path that must observe queued draws drains the ring itself,
and the DMA ring applies its own backpressure. So each submission takes exactly the words it needs
from a circular arena, with a fence FIFO recording which source-consumed sequence owns which span; a
stall happens only when the write cursor laps the engine. `WILDCAT_CS_ARENA_KB` sizes the arena (default 1024 KiB; 128 KiB is one maximal stream and
reproduces the old rendezvous as an A/B arm).

A ring of whole buffers does **not** work: sized for a maximal stream, 1 MiB buys only eight slots,
one lap is eight submissions, and 94.8% of submissions still stalled. Sizing the reservation to the
actual stream is the whole point — at 1 MiB and ~2340-word streams the residual stall rate is 5%
**[HW]**.

---

## 8.13 The privileged prefix

The client never sends context, target or firmware words. The kernel builds a prefix in the coherent
DMA ring slot and copies the validated client stream behind it
(`drm-wildcat/wildcat_3d.c`, `wc_3d_build_stream_locked()`). In order:

```
clip frame                                     15 words
[first use only]  the full context image      1810 words
[first use only]  the clip frame again          15 words
colour-mode frame                               9 words
[explicit-base target only] pitch/base frame   22 words
[optional]        a fragment clear probe, a depth-visibility reset
[when needed]     the execution-address table  92 words
client words      the validated stream, verbatim
```

Everything above the optional clear probe is `wc3d_build_preamble()`: 46 words on an ordinary submission
(`WC3D_DYNAMIC_PREAMBLE_WORDS`), 1871 on the first use (`WC3D_FIRST_USE_WORDS`), minus the 22-word
target frame when the target is the display. The prefix's worst case,
`WC3D_MAX_DRAW_PREFIX_WORDS` = 2040 words, is what the submission word cap of
[§8.2.3](#823-size-limits) subtracts from a ring slot.

### 8.13.1 The dynamic preamble

Present on **every** submission (`wc3d_build_preamble()`):

| Block | Words | Content |
|---|---|---|
| clip frame | 15 | `0x0040000e`, envelope, `{0x640001ff, window extent, clip enable, three clip low/high pairs, plane-mask control}`, close |
| colour mode | 9 | `0x00400008`, envelope, `{0x64000200, colour mode}`, `{0x63008000, 0xffffffff}`, close |
| target frame | 22 | `0x00400015`, envelope, then per Cougar `{0x54ff0300 \| 1<<n}`, `{0x64000c00, accum pitch/base, pixel pitch/base}`, the select again, `{0x64080200, colour mode, pixel pitch/base}`; then the route word and close |

`WC3D_DYNAMIC_PREAMBLE_WORDS` is 46. **Only an explicit-base target (a private pbuffer) carries the
target frame**; a display target leaves the draw/read pixel-buffer base registers alone, exactly as
both vendors do for a window — the RHEL3 request processor writes a base only when colour-mode bit 7
is set, and the Solaris buffer evaluator emits the colour-mode frame alone for a non-pbuffer
drawable **[VENDOR]**.

### 8.13.2 The first-use context image

On the first submission after a target change the kernel prepends the whole vendor context image —
1810 words, three back-to-back loads:

```c
/* drm-wildcat/wildcat_3d_bootstrap.h, wc3d_put_first_use() */
wc3d_put(writer, 0x004002c2);			/* PacketHeader, 706-word body */
wc3d_put(writer, 0x5b000002);
wc3d_put(writer, 0x5a000000);
wc3d_put_system_state(writer, alpha_buffer);	/* 702 words */
wc3d_put(writer, 0x5a000001);
wc3d_put(writer, 0x5b000001);
wc3d_put(writer, 0x48000000);
wc3d_put_array(writer, wc3d_bdu_state, WC3D_BDU_WORDS);		/* 203 words */
wc3d_put(writer, 0x10800382);
wc3d_put_array(writer, wc3d_vertex_state, WC3D_VERTEX_WORDS);	/* 898 words */
```

| Piece | Words | What it establishes |
|---|---|---|
| system state | 702 + 5 framing | the whole Cougar register file: raster, texture, fragment and fragment-system banks, the default 32×32 all-ones stipple, the default clip highs, the framebuffer mode |
| BDU image | 203 + 1 | the geometry engine's block-data-unit state |
| vertex state | 898 + 1 | the geometry state frame — every Tomcat register the state-frame loads address |

`0x48000000` + 203 words is the BDU load in **both** vendor stacks: the Solaris
`ifb_restore_vertex_state` emits exactly that command word to the FIFO, byte-identical to the RHEL3
default-BDU-state load **[VENDOR]**. The two stacks differ in ownership and lifetime, not in
encoding.

The system image is replayed unmodified. Its bank-`0x64` load (word `0x018`, mask `0xf3ff`) puts
`CG_PLSCTRL` — whose bit 31 means "no alpha buffer" — at index `0x022` and `CG_FASTCLREN` at `0x025`.
The per-target no-alpha bit travels in the typed colour-mode load of every draw
([§10.9.2](10-fragment-pipeline.md#1092-cg_plsctrl-0x20d1-word-0x64000200-and-the-no-alpha-bit)),
so nothing in the image has to follow the target. Do not patch index `0x025` for alpha: it is the
fast-clear enable.

**The clip frame is re-sent after the image**, because the virgin system image contains the default
1024×1024 clip highs; without the second copy a first draw is limited to inclusive x = 1024.

### 8.13.3 The execution-address table

The Tomcat routine a primitive runs is not addressed by the begin word alone: five *live instruction
slots* hold the entry points, and they are patched by a 92-word transaction
(`wc3d_build_execute_address_table()`), which is the vendor's request-list type 3 expansion
**[VENDOR]**:

```
0x13c00001  0x00000000
per primitive slot i in 0..4:
    0xa0000001 | ((0x28 + i) << 12)      then 8 firmware words from segment 0
    0xa0000001 | ((0x68 + i) << 12)      then 8 more, taken 0x800 bytes further on
```

The firmware words are copied out of the resident microcode's segment 0 at
`routine_id * 8 * 4` and at that plus `0x800` — the two halves of one instruction pair
([chapter 7](07-tomcat-microcode.md)). The five slots are the five primitive classes; the reference
kernel writes the **same** routine into all five, which is why one submission installs one routine.

Two timing rules:

- **It must be emitted per DRAW, after the context bootstrap, not at firmware-load time** — the
  898-word vertex context load overwrites a patch made before it **[HW]**.
- It is emitted only when the routine actually changes (`execute_table_function`), and only when
  `indirect_exec=1`.

The kernel refuses a submission whose required routine is outside its whitelist
(`wc_3d_build_stream_locked()`):

```
0x10  0x12  0x13  0x18  0x1a  0x1b  0x1d  0x20  0x21  0x22  0x24  0x25
```

Anything else fails the build with `-EINVAL` **after validation has already passed**, which looks
like a silent failure from the client's side: the entry-level rejection counters do not move and the
ioctl simply returns an error. A new routine has to be added here as well as to the validator.

### 8.13.4 The render-finished flush

Not part of a DRAW, but built by the same header and required to understand
[§8.15](#815-completion-semantics): `wc3d_build_fragment_flush_read()` emits nine words —

```
0x00400008  0x5b000002  0x5a000000
0x54ff0000 | (cougar_mask << 8) | cougar_mask
0x4170108c  0x00000000  0x00010001
0x5a000001  0x5b000001
```

— a one-pixel `ReadColorImage` request broadcast to every Cougar, wrapped in the ordinary
PassThrough frame. It is the vendor's generic fragment flush/idle command; the *dependent* half is
the device-to-host read the DMA layer places after it, which the engine can only answer once the
preceding fragment work has drained.

---

## 8.14 The kernel validator

`wc_check_cmd_entry()` in `drm-wildcat/wildcat_main.c` is the whole contract. It is worth reading
before building a stream, because a refusal costs the **entire submission**, every batched draw in
it, and reports one error for all of them.

### 8.14.1 What it checks per entry

- structural: `flags == 0`, `offset_words == cursor`, the range inside the stream;
- the leading word against the class;
- the entry length against the class's rule (a fixed count, `1 + (hdr & 0xff)`, a composed count, or
  `3 + count * stride`);
- every fixed word of a framed class — envelope tokens, `Wait`, the routing word, the closing pair;
- payload values against the closed sets the vendor can produce.

### 8.14.2 The vertex-mode expectation

A `CMD_STATE_DEPTH` or `CMD_STATE_FRAGMENT` entry computes the vertex mode its own state implies and
arms "**the next entry must be `CMD_STATE_VMODES`, carrying exactly this mode**". Fragment registers
and their dependent vertex modes are one producer transition, and accepting an intervening packet
could leave stale modes.

But the expectation is armed **only when the implied mode differs from the one already established**:

```c
static void wc_cmd_require_vertex_mode(struct wc_cmd_validation *validation, u32 required)
{
	validation->expected_vertex_mode =
		(required == validation->vertex_mode) ? 0 : required;
}
```

Arming it unconditionally rejected a legal vendor-shaped stream that changed only the depth compare
function — no real producer re-sends an identical mode packet **[HW]**.

The fog bit in a vertex mode is legal **only** as part of a mode a fragment frame armed. A stray fog
bit would ask the geometry engine to emit a fog component with nothing programmed to consume it, and
whether the bit changes the packed vertex stride has never been established — the rule exists so the
stride function never sees it unaccompanied.

### 8.14.3 The unit-count coupling

Bit `0x20` of the vertex mode is set exactly while unit 1 is bound, and the `VMODES` arm refuses a
packet whose `0x20` disagrees with the running unit count. That has a consequence for anything that
*computes* an expected mode: the expectation must carry the bit too, or it is a mode no packet can
satisfy. With two units bound, an expectation composed without `0x20` made every following `VMODES`
packet `-EINVAL` and took the whole submission with it **[HW]**.

### 8.14.4 Cross-draw state, and the primitive checks

The validator carries a running `struct wc_cmd_validation` across the whole batch — the established
vertex mode and stride, the texture binding and unit count, the selector/output/light-function
registers, clip mode and count, the polygon-mode terms, the light table and what it implies, fog and
modelview witnesses, the multisample frame, the point/line raster witnesses — and a primitive is
checked against **all** of it. The checks that shape a client:

| Rule | Effect |
|---|---|
| the format word must be one of the fourteen proved layouts | unknown layouts refused |
| `n == 3 + count * stride`, and `stride` must equal what the vertex mode implies (plus 3 for a normal, plus the complex layout's extra coordinate words) | a mismatched mode and payload cannot pass |
| the routine in the begin word must be the one the state selects | the whole selector chain of [§8.7](#87-the-function-selector-registers) is enforced, not advisory |
| register 45 must be `0xbc + 2*textured + (lit\|\|fog)` | pins the output selector at every primitive |
| register 58 must be the packed selector the same mask chooses | ditto |
| register 50 must be `0x88` under fog and `0` without, when the client sends it at all | a client that never sends it is held to the states the simple routine was proved in |
| a fogged **triangle, point, line or per-attribute** primitive must be preceded by a `CMD_STATE_MODELVIEW` in the same submission | one-directional; a matrix with no fog is only stale state. The three n-gon classes are **not** covered by this guard, so a fogged quad, quad strip or polygon must carry the matrix by the client's own discipline |
| a lit primitive must carry a normal, the light table, both ambients and a material, and the light function the table implies | a wrong function word cannot mis-light |
| a texgen primitive must carry the real modelview **and** the real normal matrix, be a triangle list or a filled quad list or quad strip; on one unit fog, user clipping and multisampling only unlit; on two units the per-attribute classes with the normal command, unlit, unfogged, unclipped, single-sampled | the measured texgen family ([§9.16.7](09-geometry-engine.md#9167-fog-multisampling-and-clipping-beside-texgen)) |
| a non-`FILL` face must have the line or point raster block in the stream | the generated edges rasterize with those very registers |
| an unfilled n-gon must be unlit, untextured or one 2D unit, no texgen, clipping or multisampling; a filled quad list or quad strip may also be lit, carry texgen, a 3D/cube target, multisampling or user clipping; two units only on the per-attribute quad classes (filled, no clipping or multisampling) | the measured n-gon family ([§9.9](09-geometry-engine.md#99-native-n-gons)); the two faces may differ |
| separate specular: all four words or none | [§8.8.18](#8818-separate-specular-is-four-words-or-none) |
| one submission, one routine | `required_execute_function` is latched by the first primitive and every later one must agree |

### 8.14.5 Rejections

On a refusal the kernel records the entry index, its type and flags, the offending header word, the
errno, and the current target extent, and logs them once:

```
DRAW rejected: entry 1/17 type 2 flags 0 offset 17 words 19 hdr 0x10808006 (-22);
  target valid 1 1280x1024 extent 0x3ff0000
```

The target is printed because the most common non-malformed cause is a client holding a **stale
scanout size**: its viewport's window extent then cannot match, and every draw is rejected. Counters
`draw_reject_entry`, `draw_reject_tail` and `draw_reject_build` separate a per-entry refusal from a
structural one (entries did not tile, the last entry was not the trailer, or a fragment or depth
entry's `CMD_STATE_VMODES` expectation was still armed at the end of the stream) from a
post-validation build failure such as the routine whitelist. The recorded type byte tells the
structural causes apart: `0xee` for the outstanding vertex-mode expectation, `0xcc` for the other
two.

The reference client prints its own entry table once on the first `EINVAL`, which is usually enough
to name the packet without reloading the module.

### 8.14.6 Failures that are not validation failures

Validation runs on a snapshot of the target and of the device-global multisample state, taken
without holding the DMA mutex across the `copy_from_user()`. The submission step re-checks both, so
a DRAW has several refusals that say nothing about the stream and move none of the per-entry
counters:

| errno | Cause | What a client should do |
|---|---|---|
| `-EAGAIN` | the bound target changed generation, or the device-global multisample lifetime changed, between validation and submission | re-bind the target (or re-establish the multisample visual) and re-submit the same stream |
| `-EBUSY` | another file owns the multisample lifetime | the 3D context is device-global; one GL client at a time |
| `-EOPNOTSUPP` | the resident microcode is not the geometry image (a failed upload counts), or no valid target is bound | fix the configuration; retrying does not help |
| `-EIO` | the engine is wedged | unrecoverable in software; recovery is a power cycle ([chapter 3](03-probe-init-and-safety.md)) |
| `-ENODEV` | the DMA layer is stopping | the device is going away |
| `-E2BIG` | the stream plus the kernel's prefix does not fit the ring slot | cut the batch ([§8.12.2](#8122-several-draws-in-one-submission)) |

A DRAW may also *pause*: when the thermal monitor has the board throttled, the submit path sleeps
before taking a ring slot rather than failing the client.

### 8.14.7 One thing the kernel does before every DRAW

If a fast-clear tag is armed, the kernel **materializes it first**. On this silicon a single
primitive submitted while the tag is armed destroys the *whole* tag plane, not just the pixels it
covers: measured, every offscreen probe that leaves an undrawn background read that background back
black, because the draw wiped the tag and the deferred fill then found nothing left to expand
**[HW]**. See [§10.16](10-fragment-pipeline.md) for the fast-clear mechanism.

---

## 8.15 Completion semantics

There are **two distinct completion points**, and conflating them is the classic bug in a client for
this hardware.

| Point | Advanced by | Meaning |
|---|---|---|
| `submit_seq_dma_done` — *source consumed* | the ring reaper, interrupt-first with a register-poll fallback | the terminal DMA control block has been consumed and the coherent source slot is reusable |
| `submit_seq_render_done` — *render finished* | only `SUBMIT_FINISH`, and a display-target `SWAP` | the ordered fragment flush plus its dependent device-to-host read has returned |

`out_sequence` from a DRAW is the **source-consumed** point. `DRM_IOCTL_WILDCAT_WAIT` with `flags = 0`
waits on that; with `DRM_WILDCAT_WAIT_RENDER` it waits on the render-finished point instead and
**never submits work itself** — so a client that wants the stronger boundary issues
`SUBMIT_FINISH` and waits on the sequence FINISH returned.

> **A drained ring is not a finished frame.** The command was consumed; that says nothing about
> whether the rasterizer's writes are visible to a host read. Reading colour with a CPU aperture load
> after a ring drain returned the *previous* quad's colour **[HW]**. Colour readback must therefore go
> through an ordered engine command, behind the draws in the same FIFO
> ([chapter 12](12-buffers-and-presentation.md)).

`FINISH` is a fragment-pipeline drain, not a promise that display scanout has shown the result;
`SWAP` on a double-buffered display target drains fragments before changing the control planes, and
is likewise not a scanout promise. On the asynchronous swap path `out_sequence` publishes when the
display-select fill is *issued* — the present — so a client that waits on it blocks until the flip
lands and one that does not gets the frame's tail time back.

The wait is bounded (`timeout_ns`, clamped to 10 s; `0` polls once) and returns `-ETIMEDOUT`,
`-EIO` on a wedged engine, or `-ENODEV` while the DMA layer is stopping.

### 8.15.1 Which GL calls wait

`glFlush` only submits. The RHEL3 client's `__glim_Flush@000e97b6` calls `pTCFlushContext(pGC, 0x12)`.
`__TCFlushContext@0013ae7a` closes the stream and hands it to `__TCFlushBuffer@0013a978`. That function
waits only for the event of the request buffer it is about to reuse
(`WCWaitForEvent(pBufferEvents[next])`). It does not wait for the render-finished point **[RE]**. The
command arena does the same here: a span is waited on only when it comes round for reuse.

The Mesa driver reaches the render-finished point (`SUBMIT_FINISH` + `WAIT_RENDER`) in four places:

| Caller | Why |
|---|---|
| `glFinish` (the flush st/mesa marks `PIPE_FLUSH_HINT_FINISH`) | GL requires it |
| waiting on a fence from a submit-only flush (`glClientWaitSync`, the DRI throttle) | the fence is the client's only proof that the work completed |
| every readback: colour, depth, stencil, and the front-buffer freshen before a window-system copy | a host read must be ordered behind the fragments (above) |
| end of frame on an FBO or pbuffer, a target or MSAA change | an ownership boundary ([chapter 12](12-buffers-and-presentation.md)) |

A fence from a submit-only flush carries the last sequence its context submitted. Waiting on it first
polls `WAIT_RENDER`, because any other `FINISH` may already have covered it. Only if that poll fails
does it issue `FINISH` itself. `FINISH` drains in the ioctl and publishes the render-finished point
for the whole device, so one `FINISH` signals every older fence. A fence from any other flush is
already signalled when it is returned.

---

## 8.16 A complete worked stream: the 101-word triangle

This is the literal stream that first painted a correctly interpolated triangle on hardware at
1280×1024 — 101 words in 17 entries, held as a regression vector in
`drm-wildcat/tests/check_wc3d_client.c` **[HW]**. Entry boundaries are marked in the margin.

```
                                 entry  type
0x1d000010                         0     1   TRANSFORM: identity MVP
  3f800000 00000000 00000000 00000000
  00000000 3f800000 00000000 00000000
  00000000 00000000 3f800000 00000000
  00000000 00000000 00000000 3f800000
0x10808006                         1     2   VIEWPORT: 640.0, 4736.005, 512.0,
  44200000 4594000a 44000000 4590000a         4608.005, and 0x4effffff twice
  4effffff 4effffff
0x0040000b 5b000002 5a000000                  … the companion block
  61000006 fffffc00 fffffc00
  64000001 03ff0000                           window extent (1024-1) << 16
  61000001 80201000                           geometry mode base
  5a000001 5b000001
0x1c010001 000000da                2     3   clip mode: disabled
0x1c012801 00000000                3     3   cull control: no culling
0x1c811003 000000d0 000000d1 000000d1
                                   4     4   triangle functions
0x1c014001 00000048                5     3   packed triangle functions
0x1c01d801 00000000                6     3   polygon-offset factor
0x1c41c002 00000000 00000000       7     4   polygon raster mode
0x1c421002 3f000000 0000000c       8     4   point diameter 0.5, mode 0x0c
0x1080b005 20004302 20004302       9     8   the five vertex-mode words
  20004302 20004302 20004300
0x1c016801 000000bc               10     3   vertex output function
0x1c40e002 000000b4 000000b4      11     4   raster output functions
0x1c40f002 0000008f 0000008f      12     4   clip output functions
0x1c01d001 0000001a               13     3   packed-vertex selector
0x1c413002 000000c4 000000c4      14     4   per-face cull functions
0x6201433a 74003403               15     5   PRIMITIVE: begin header, begin word
  3f800000 00000000 00000000 00000000 3f4ccccd 00000000     red   apex
  00000000 3f800000 00000000 bf4ccccd bf4ccccd 00000000     green bottom-left
  00000000 00000000 3f800000 3f4ccccd bf4ccccd 00000000     blue  bottom-right
0x61c00000                                    terminator
0x00400006 5b000002 5a000000      16     6   FLUSH TRAILER
  63800000 00000000 5a000001 5b000001
```

The begin word is the one piece of arithmetic worth doing once by hand:

```
exec_word = (0x10 << 22) | 0x70000401          = 0x74000401     routine 0x10
          & 0x8ffffbfe                          = 0x04000000     the routine field alone
          | 0x70003400   (format: RGB3 + XYZ3)  = 0x74003400
          | 3            (vertex count)         = 0x74003403
```

Three vertices of six floats each, colour first then a clip-space position — the identity MVP means
the client is submitting clip space and the hardware viewport does the whole clip-to-device mapping.

The state block here is the minimum a fresh context needs: 15 entries plus the primitive plus the
trailer. Everything in [§8.8](#88-state-entry-classes) beyond it — texture, fragment, lighting, clip
planes, multisampling — is added to this skeleton, in the order of
[§8.12.1](#8121-producer-order-inside-a-state-block).

---

## 8.17 Open questions and unverified items

**Features the vendor has and this stack does not drive** — none is measured:

- **Edge flags beyond the non-`FILL` polygon**: on unfilled triangle lists and quads (the per-attribute
  stream under those headers and routines), and on a polygon outside the n-gon envelope (textured,
  fogged, lit, clipped or multisampled).
- **Whether packed vertices read the engine's current edge flag.** Unmeasured; the edge-flagged entry
  always hands the flag back as 1, so no packed primitive can meet another value.
- **The combinations the validator refuses**: two-sided polygon modes beside a 3D/cube target or two
  texture units (routine `0x22` there draws nondeterministically); user clipping beside multisampling
  (the first draw wedges the engine); unfilled n-gons beside lighting, texgen, a texture other than
  one 2D unit, multisampling or user clipping; two-unit quads beside user clipping or
  multisampling, and two-unit polygons.
- **A second independent coordinate on unit 1**, by routing the packed vertex's `r` through unit 1's
  texture matrix — one extra scalar, untried.
- **Projective coordinates beyond the two measured `q` values** (1.0 and 0.5).

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| the class field [31:22] of a register-load word | emit the proved literals of [§8.3.2](#832-the-register-load-words-and-their-length-rule); never synthesise a header |
| bits [9:0] of the packed vertex format word, and position encodings other than three components | use one of the proved format words ([§8.10.1](#8101-the-format-word)) |
| the name of Cougar register `0x20c7` | it is the flush-trailer register; send the seven-word trailer verbatim ([§8.8.19](#8819-cmd_flush_trailer--the-mandatory-seven-word-tail)) |
| why the current-attribute commands and the 203-word block-data-unit load break the class-`0x3`/`0x4` length rules | the kernel builds both; a client never emits them |
| opcode `0x6c` (32 zero words in the multisample frame) and the colour-material word `0x51000000 \| mask` | send them exactly as the vendor does |
| whether routine `0x25` also serves quads or quad strips | quads use the triangle slot's word, as every vendor branch read does |
| whether register 41 must be re-sent when only the routine ids change | send it with every clipped frame |
| `GL_FRONT_AND_BACK` culling | the client discards the draw, which is GL's result for polygons ([§8.7.5](#875-per-face-cull-functions-registers-3839-0x1c413002)) |
| the vertex-state mask rows `0x20`..`0x3f` (non-`FILL` polygon modes under multisampling) | refused by construction |
| whether the vertex mode's fog bit changes the packed vertex stride | the validator accepts a fog bit only together with the fragment frame that armed it |
| what the vendor's target rewrite to `0x70000 \| 0x20` is for | send `0x60000 \| 0x20`; it draws identically **[HW]** |
| which words of the 702 + 898-word first-use image are actually required | replay the image whole ([§8.13.2](#8132-the-first-use-context-image)) |
| whether the 25-word point table is needed in single-sample mode | send it, as both vendors do ([§7.6.6](07-tomcat-microcode.md)) |
