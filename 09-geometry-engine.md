# 9. Geometry engine: transform, clipping, lighting, fog, texgen

This chapter describes the fixed-function vertex stage of the Wildcat 4 / XVR-1200: the Tomcat
geometry microcode routines, the register file that configures them, and the exact command words a
driver sends to transform, cull, clip, light, fog and texture-coordinate-generate on the chip
instead of on the CPU. It assumes the microcode container and the execute-address table of
[chapter 7](07-tomcat-microcode.md) and the packet framing and submission model of
[chapter 8](08-command-stream.md); the fragment side of fog, stipple and the raster state the
generated edges use is [chapter 10](10-fragment-pipeline.md), samplers and texture targets are
[chapter 11](11-textures.md), and the reference stack that produces all of this from OpenGL is
[chapter 13](13-linux-reference-drivers.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** what a vendor driver does (the vendor function or table is named), **[INFERRED]** consistent with the evidence but
not proven. An offset with no vendor name stays numeric, and "unknown" means unknown.

All command words below are written as they appear in the stream. The device consumes
little-endian words; the reference host is big-endian sparc64 and the drivers swab
([§9.4.5](#945-endianness-of-a-primitive-packet)).

---

## 9.1 Scope and model

The geometry engine ("Tomcat") is a VLIW processor running a fixed microcode image. It is not
programmable by a driver in any useful sense — see [§7.1](07-tomcat-microcode.md) — but it exposes a
large fixed-function vertex pipeline that the vendor drivers drive entirely through three things,
and a driver that gets all three right per draw gets hardware transform and lighting:

1. **A register file** — the *state frame* — holding matrices, the viewport, light parameters, clip
   planes, function selectors and mode words. It is written by `0x10…` / `0x1c…` / `0x1d…` command
   words that carry a destination register index ([§9.2](#92-the-state-frame-register-file)).
2. **A vertex routine** — one microcode entry point per state class, chosen from a 256-entry table
   indexed by a *vertex-state mask*. The chosen id appears both in the primitive's begin word and,
   for some classes, as the whole-submission execute-address table image
   ([§9.3](#93-vertex-routine-dispatch)).
3. **A vertex layout** — the packed "IVA" format word that says which floats each vertex carries and
   in what order ([§9.4](#94-vertex-layouts)).

Everything else in this chapter is a particular combination of those three. The routine decides what
arithmetic runs; the registers supply its constants; the layout supplies its per-vertex inputs. Get
one of them wrong and the usual symptom is not a rejection but a wrong or empty picture — for
example, a complex-class routine fed a vertex without three texture-coordinate words draws nothing
at all **[HW]** ([§9.4.3](#943-the-three-texcoord-word-rule-of-the-complex-class)).

### 9.1.1 What runs on the engine and what does not

| GL feature | On the engine | Notes |
|---|---|---|
| Model/view/projection transform, perspective divide, viewport | yes **[HW]** | [§9.5](#95-transform-and-viewport) |
| Near-plane clipping, back/front-face culling | yes **[HW]** | [§9.6](#96-clipping-to-the-near-plane-culling-and-facing) |
| User clip planes (up to six) | yes **[HW]** | routine `0x24`, object-space planes, [§9.7](#97-user-clip-planes) |
| `glPolygonMode` GL_LINE / GL_POINT | yes **[HW]** | vertex-mode state, [§9.8](#98-polygon-mode-as-engine-state) |
| Quads, quad strips, GL_POLYGON as native primitives | yes **[HW]** | [§9.9](#99-native-n-gons) |
| Points, lines, line strips and loops from object space | yes **[HW]** | unlit; [§9.9.8](#998-points-and-lines) |
| Directional, positional, attenuated, spot lights; local viewer; two-sided | yes **[HW]** | [§9.11](#911-lighting-state)–[§9.12](#912-what-the-lighting-routines-compute) |
| `GL_SEPARATE_SPECULAR_COLOR` | yes **[HW]** | four words or none, [§9.14](#914-separate-specular-colour) |
| Eye-space fog (all three ramps exist in the vendor tables) | yes **[HW]** | [§9.15](#915-fog) |
| Sphere / normal / reflection texgen | yes **[HW]** | [§9.16](#916-texture-coordinate-generation) |
| Object-linear / eye-linear texgen | expressible, unexercised | the codes and plane registers exist **[VENDOR]**; the reference driver serves them as an affine map on the host instead |
| Lighting *and* texgen in the same draw | yes **[HW]** | directional lights, the complex routine, the eye-space light function `0x82` ([§9.16.6](#9166-lighting-beside-texgen)) |
| An application-supplied fog coordinate | **no** | no vendor host implements it and the vertex packet has no fog field **[VENDOR]** |
| Programmable vertex or fragment shaders | **no** | [§7.1](07-tomcat-microcode.md) |

---

## 9.2 The state-frame register file

### 9.2.1 Header encoding

A state-frame load is one command word followed by its payload. The word splits three ways
**[VENDOR]**:

| Bits | Meaning |
|---|---|
| `[31:22]` | opcode / class. Quote it after the same shift as the register index, `(word >> 22) & 0x3ff`: the observed values are `0x042` (words printed `0x108…`/`0x10a…`), `0x045` (`0x114…`), `0x070`, `0x071`, `0x072`, `0x073` and `0x074` (`0x1c0…`, `0x1c4…`, `0x1c8…`, `0x1cc…`, `0x1d0…`). A word's leading hex digits are **not** the class — bits `[21:20]` already belong to the register index, which is the only reason `0x1c811003` (register 34) and `0x1c815003` (register 42) share a prefix. The class encoding itself is not decoded |
| `[21:11]` | destination register index |
| `[10:0]` | payload word count |

The split is proved by the vendor's own code generation: `wildcat_dri.so` builds these headers out
of two separate immediates, e.g. `__TC3ValidateTexturing` does `MOV ESI, 0x53000` (166 << 11) then
`OR ESI, 0x1c400002`, giving `0x1c453002` — register 166, two payload words. `WCRendInitializeContext`
builds `0x10860000` the same way out of `0x60000` (192 << 11) **[VENDOR]**. The rule checks out for
every header the reference drivers emit; two worked examples:

```
0x1c019001 >> 11 = 0x38032, & 0x7ff = 50    the light function
0x1082a009 >> 11 = 0x21054, & 0x7ff = 84    the normal matrix, 9 words
```

Payload word *k* of a load starting at register *r* is register *r + k*. A driver may equally send
the whole file as one long load (`0x108000xx`, base register 0) — that is what the vendor's own
"begin state frame" does — or one short load per register, which is what the reference driver does.
The two are the same writes.

### 9.2.2 The register map

Registers 0..895 of the geometry state frame, with the packet that loads each and the vendor
validator that writes it **[VENDOR]**:

| Register | Content | Packet | Vendor writer |
|---:|---|---|---|
| 0..15 | combined model/view/projection matrix, transposed | `0x1d000010` | `__TC3ValidateGeometry`, `__TC3ValidateModelView` |
| 16..21 | viewport XScale, XCentre, YScale, YCentre, ZScale, ZCentre | `0x10808006` | `__TC3ValidateGeometry` |
| 22..26 | the five vertex-mode words | `0x1080b005` | `__TC3ValidateFunctions` |
| 27 | geometry lighting control (light count, normalize, local viewer, two-sided, wrap nibble) | `0x1c00d801` | `__TC3ValidateSystem`, read-modify-written by several |
| 28, 29 | raster output function, base | `0x1c40e002` | `__TC3ValidateFunctions` |
| 30, 31 | clip output function, base | `0x1c40f002` | `__TC3ValidateFunctions` |
| 32 | clip mode function (`0xda` off, `0xe4` planes) | `0x1c010001` | `__TC3ValidateGeometry` |
| 33 | enabled clip-plane count | `0x1c010801` | `__TC3ValidateGeometry` |
| 34..36 | triangle vertex 0/1/2 functions | `0x1c811003` | `__TC3ValidateGeometry` |
| 37 | cull control | `0x1c012801` | `__TC3ValidateGeometry` |
| 38, 39 | front / back cull function | `0x1c413002` | `__TC3ValidateSystem` (always emitted) |
| 40 | packed triangle functions | `0x1c014001` | `__TC3ValidateGeometry` |
| 41 | packed per-class routine ids a clip routine displaced | `0x1c014801` | `__TC3ValidateFunctions` (clip planes only) |
| 42..44 | light-model ambient RGB | `0x1c815003` | `__TC3ValidateLighting` |
| 45 | vertex output function | `0x1c016801` | `__TC3ValidateFunctions` |
| 46..48 | scene ambient RGB | `0x1c817003` | `__TC3ValidateLighting` |
| **49** | — | — | **no writer** |
| 50 | light function | `0x1c019001` | `__TC3ValidateSystem` |
| 51 | texture-coordinate function | `0x1c019801` | `__TC3ValidateTexturing` |
| 52, 53 | fog scale, fog derived bias | `0x1c41a002` | `__TC3ValidateFragment` (fog only) |
| 54, 55 | fog offset, fog bias | `0x1c41b002` | `__TC3ValidateFragment` (fog only) |
| 56, 57 | polygon raster mode (stipple / offset) | `0x1c41c002` | `__TC3ValidateRasterization` |
| 58 | packed-vertex function selector | `0x1c01d001` | `__TC3ValidateFunctions` |
| 59 | polygon offset factor | `0x1c01d801` | `__TC3ValidateRasterization` |
| **60, 61** | — | (`0x1c41e002`) | **Wildcat III only** — see [chapter 16](16-wildcat3-notes.md) |
| **62** | — | — | **no writer** |
| 63 | line width | `0x1c01f801` | `__TC3ValidateRasterization`, multisample only |
| 64, 65 | line stipple pattern, factor | `0x1c420002` | `__TC3ValidateRasterization`, multisample only |
| 66, 67 | point diameter, point mode | `0x1c421002` | `__TC3ValidateRasterization` |
| 68..83 | modelview matrix, transposed | `0x1d022010` | `__TC3ValidateGeometry`, `__TC3ValidateModelView` under fog |
| 84..92 | normal matrix (inverse-transpose 3x3) | `0x1082a009` | `__TC3ValidateGeometry` |
| **93** | — | — | **no writer** |
| 94..109 | unit 0 texture matrix | `0x1d02f010` | `__TC3ValidateTexturing` |
| 110..113 | unit 0 texgen function codes S, T, R, Q | `0x10837004` | `__TC3ValidateTexturing` |
| 114..129 | unit 0 texgen planes (S, T, R, Q rows) | `0x10839000 \| 4n` | `__TC3ValidateTexturing` |
| 130..145 | unit 1 texture matrix | `0x1d041010` | `__TC3ValidateTexturing` |
| 146..149 | unit 1 texgen function codes | `0x10849004` | `__TC3ValidateTexturing` |
| 150..165 | unit 1 texgen planes | `0x1084b000 \| 4n` | `__TC3ValidateTexturing` |
| 166 | texture wrap control | `0x1c453002` | `__TC3ValidateTexturing` |
| 167 | texture wrap constant (always `8`) | (same packet) | `__TC3ValidateTexturing` |
| 168..191 | six user clip planes, 4 floats each | `0x10854000 \| 4n` | `__TC3ValidateGeometry` |
| 192..895 | 32 light-parameter blocks, 22 words each | `0x10860000 \| n` (the context-init image carries `0x108602c0`, n = 704) | `__TC3ValidateLightParameters` |

> **The vendor's frame image and its length ladder.** The vendor keeps this map as one contiguous
> register image whose *length* grows with the state: headers `0x1080003c` (60 payload words,
> registers 0..59), `0x10800044` (68), `0x1080005e` (94), `0x108000a8` (168) and `0x108000c0` (192
> words, registers 0..191), selected by four flags — multisampling or point smoothing, a live
> modelview or normal matrix, any texture unit, any clip plane **[VENDOR]** (`__TC3ValidateSystem`).
> The longest stops exactly where a *second*, embedded header begins: `0x10860000 | 704` at the next
> word, which is the light-parameter block's own load at register 192. Registers a longer frame
> exposes but no validator wrote this pass carry whatever the ring slot held.

Registers **49, 60, 61, 62 and 93** are the only slots in 0..167 with no writer on the Wildcat 4
path; 60/61 are written only by the Wildcat III sibling validator, which places line stipple there
instead of at 64/65 **[VENDOR]**. Zero is the value the vendor's own frame image carries for all
five.

### 9.2.3 What is sticky

Every one of these registers is *context state with no enable bit*. It survives a submission, and it
survives a process: a stale light function, texgen code, cull function or clip mode left by one
client is what the next client's draw runs with. The reference driver therefore re-sends the
disabling value on every off transition rather than relying on a default — the pattern is visible in
`wc3c_emit_clip_state` (which sends clip mode `0xda` when no plane is enabled), in the texgen
off-transition restore (`drm-wildcat/wildcat_3d_client.h`, the `prev_texgen_codes` branch), and in
`wc3c_emit_lighting_state` (register 27 with a zero light count, once, when lighting goes off).

---

## 9.3 Vertex routine dispatch

### 9.3.1 The vertex-state mask

The vendor composes a *vertex-state mask* in `__TC3ValidateFunctions` and indexes a 256-byte table
with it. The bits **[VENDOR]**:

| Bit | Set when |
|---:|---|
| `0x01` | lighting with GL_NORMALIZE (`(ef & 0x220000) == 0x200000`) |
| `0x02` | lighting is on (`(ef & 0x140000) == 0x100000`) **or** `GL_SEPARATE_SPECULAR_COLOR` is set (`ef & 0x4000000`) — unlike the clip-output index's bit 2 ([§9.10.2](#9102-the-clip-output-function-registers-30-31)), this one is not gated on a texture unit |
| `0x04` | a texture unit is enabled **or** fog is enabled — one bit for both |
| `0x08` | face culling is enabled |
| `0x10` | two-sided lighting |
| `0x20` | the front and back polygon modes differ |
| `0x40` | multisampling or point smoothing **and** at least one polygon-mode face is not FILL |
| `0x80` | the *complex* class, from two independent families. **(a) Lighting that is not the single-directional RGB case**: lighting on (or separate specular beside a texture) *and* either a local-viewer / positional / spot-or-attenuated term (`ef & 0x2c00000`), a colour-index framebuffer, or an active light count other than one. **(b) The texture cases**: unit 1 enabled, a 3D/4D/cube unit-0 target or a non-identity texture matrix (`(ef & 0x300) && (ef & 0x80600)`), or one unit with any texgen (`(ef & 0x300) == 0x100 && (ef & 0x1f000)`) |
| `0x100` | the exact EYE_LINEAR S/T texgen pair — **stripped** (`mask & ~0x100`) before the table lookup, so it indexes nothing |

That bit `0x04` is *texture or fog* is load-bearing: an untextured fogged draw selects the same
routine and packed selector as a textured one.

### 9.3.2 The routine table

`__TC3VertexFunctionTable` is `uchar[256]` **[VENDOR]**:

```
0x00..0x07:  10 10 12 14 10 10 13 15
0x08..0x0f:  1a 1a 18 1e 1b 1b 1d 1f
0x10..0x17:  10 10 16 1e 10 10 16 1f
0x18..0x1f:  1a 1a 1c 1e 1b 1b 1d 1f
0x20..0x7f:  the octet 1a 1a 1c 1e 1b 1b 1d 1f, repeated
0x80..0x87:  20
0x88..0xbf:  22
0xc0..0xff:  21
```

Rows `0x20..0x3f` (differing polygon modes) repeat the octet at rows `0x18..0x1f` — the cull octet
with bit `0x10` also set, which differs from the pure-cull octet at `0x08..0x0f` in exactly one
entry, `0x1c` where that one has `0x18`. Either way the routine that classifies a face is the one
that can apply a per-face mode.

The ids that matter, with the names the reference driver gives them
(`drm-wildcat/wildcat_cougar_regs.h`):

| Id | Name | What it is |
|---:|---|---|
| `0x10` | `WC_TC_EXEC_TRI` | the simple routine: transform, no culling, either vertex layout |
| `0x12` / `0x13` | `WC_TC_EXEC_LIT` / `_LIT_TEX` | lit, one light, untextured / 2D-textured |
| `0x14` / `0x15` | `WC_TC_EXEC_LIT_NORMALIZE` / `_LIT_TEX_NORMALIZE` | the eye-space single-directional pair (see [§9.12.6](#9126-the-eye-space-routine-class-0x140x150x1e)) |
| `0x16` | — | the two-sided lit rows; a **fogged** draw never reaches it — the lookup is re-taken at `table[idx \| 0x80]` ([§9.3.3](#933-the-execution-word-and-the-per-class-slots)) |
| `0x18` / `0x1d` | `WC_TC_EXEC_LIT_CULL` / `_LIT_CULL_TEX` | the culling twins of `0x12` / `0x13` |
| `0x1a` / `0x1b` | `WC_TC_EXEC_CULL` / `_CULL_TEX` | culling, untextured / textured-or-fogged; also the packed selectors |
| `0x1c` | `WC_TC_EXEC_LIT_PACKED` | the lit packed-vertex selector |
| `0x1e` / `0x1f` | `WC_TC_EXEC_LIT_CULL_NORMALIZE` / `_LIT_CULL_TEX_NORMALIZE` | |
| `0x20` / `0x22` | `WC_TC_EXEC_STR` / `_STR_CULL` | the **complex** class and its culled twin |
| `0x21` | `WC_TC_EXEC_STR_PACKED` | the complex packed-vertex selector |
| `0x24` | `WC_TC_EXEC_CLIP` | user clip planes ([§9.7](#97-user-clip-planes)) |
| `0x25` | `WC_TC_EXEC_POLYGON` | GL_POLYGON under a non-FILL polygon mode ([§9.9](#99-native-n-gons)) |

### 9.3.3 The execution word and the per-class slots

`__TC3FillVertexExecAddressTable` turns an id into the execution word **[VENDOR]**
(`drm-wildcat/wildcat_cougar_regs.h`, `WC_TC_VERTEX_EXEC_WORD`):

```c
execWord = (id << 22) | 0x70000401;
```

so `0x10` is `0x74000401`, `0x20` is `0x78000401`, `0x24` is `0x79000401` and `0x25` is
`0x79400401`.

Every lookup in that function runs on a **normalised** index, never on the raw mask **[VENDOR]**:

```c
idx = mask & ~0x100;                     /* the eye-linear S/T pair, always stripped */
if ((mask & 0x18) == 0x18 && cullFaceMode == GL_FRONT_AND_BACK)
        idx &= ~0x10;                    /* two-sided lighting beside FRONT_AND_BACK culling */
```

and the function runs **twice** per validation: once to fill a *base* table from `idx`, once to fill
the *active* table — the one the primitives execute — from `idx | 1` when `GL_NORMALIZE` is enabled.
It fills five per-primitive-class slots:

| Class | Index used |
|---|---|
| triangles, triangle strip, triangle fan, quads, quad strip | `table[idx]`, except that with fog enabled a lookup yielding `0x16` (the two-sided lit rows) is re-read at `table[idx \| 0x80]` — a fogged two-sided lit draw runs the complex class, not `0x16` |
| points | `table[idx & 0xc7]` — bits `0x08`, `0x10`, `0x20` dropped; `\| 0x40` under point smoothing **or** multisampling |
| lines, line loop, line strip | `table[idx & 0xc7]`; `\| 0x40` under **multisampling only** |
| GL_POLYGON | the triangle word while both faces are FILL; otherwise the literal `0x79400401` (routine `0x25`) |

and, separately, the **packed-vertex function selector** written to register 58:

```c
selector = table[idx | 0x40];
```

The reference driver pins the selector against the state at validation time, and the cases have a
precedence (`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`): a **lit** draw takes `0x1c`, or
`0x1d` when it is textured **or fogged** (mask bit `0x04` again, `table[0x46] = 0x1d`) — lighting wins
even when the layout carries three coordinate words;
otherwise three or more coordinate words (a 3D/cube target, two units, texgen) take `0x21`;
otherwise a textured or fogged draw takes `0x1b`; otherwise `0x1a`. Sending `0x21` for a lit
complex draw costs the whole submission.

Two further points about the mask, both from the same validator:

* bit `0x40` is set in the mask itself when multisampling or point smoothing is on *and* at least
  one polygon-mode face is not FILL. Because `& 0xc7` keeps bit 6, that bit reaches the point and
  line slots too, on top of the per-slot `| 0x40` in the table above;
* with point smoothing on and either face GL_POINT the raster output becomes `0xb5` and the clip
  output `0x9c`/`0x9d` ([§9.10.1](#9101-the-raster-output-function-registers-28-29)), and the
  triangle slot runs the cull octet through bit `0x40` ([§9.8.6](#986-point-smoothing-under-a-point-face)).

### 9.3.4 The execute-address table image

Some routines are not reached through the per-class begin words at all: they are installed as the
*whole-submission* execute-address table image, patched into the microcode's live instruction slots
before the primitives (the mechanism is [§7.5](07-tomcat-microcode.md)). In the reference kernel
driver that is `wc3d_build_execute_address_table()` (`drm-wildcat/wildcat_3d_bootstrap.h`), which
writes the same id into all five slots. Its caller whitelists the ids
(`drm-wildcat/wildcat_3d.c`, `wc_3d_build_stream_locked`):

```c
if (execute_function != WC_TC_EXEC_TRI && execute_function != WC_TC_EXEC_CULL &&
    execute_function != WC_TC_EXEC_CULL_TEX && execute_function != WC_TC_EXEC_STR_PACKED &&
    execute_function != WC_TC_EXEC_CLIP &&
    execute_function != WC_TC_EXEC_LIT && execute_function != WC_TC_EXEC_LIT_TEX &&
    execute_function != WC_TC_EXEC_LIT_CULL && execute_function != WC_TC_EXEC_LIT_CULL_TEX &&
    execute_function != WC_TC_EXEC_STR && execute_function != WC_TC_EXEC_STR_CULL &&
    execute_function != WC_TC_EXEC_POLYGON)
        return -EINVAL;
```

An id outside that list fails in the **stream builder, before any per-entry validation**, so a new
routine has to be whitelisted there first or the whole submission is refused with no diagnostic
pointing at the primitive **[INFERRED]**.

> **Two limits on adding an id.** The id field is six bits and the dispatch bank is 64 lines, so
> `id ≤ 63` is the hardware contract **[VENDOR]**; the reference builder's own range check is looser
> than that — it validates the id against the whole of microcode segment 0 — and an out-of-range id
> would copy unrelated firmware words into live instruction RAM. And the id table is a property of
> the *image*: `__TC3VertexFunctionTable` was read out of the RHEL3 `wcgga3.img`, while the Linux
> reference stack loads `jfb.ucode`, where ids `0x18` and `0x1e`..`0x22` land on different template
> instructions **[VENDOR]**. `0x10`, `0x12`..`0x16`, `0x1a`..`0x1d` and `0x24` are identical in both;
> `0x18`, `0x20`, `0x21`, `0x22` and `0x25` are driven against `jfb.ucode` by the reference driver
> and measured correct there **[HW]**. A *new* id taken from the RHEL3 table must be re-read against
> the image actually loaded.

Because the image is per submission, **a submission may not mix two routine classes**. The reference
client cuts the batch at the transition (`mesa/.../wildcat_cs.c`, `wildcat_cs_begin`):

```c
if (cs->stream_open) {
   /* The kernel installs one execute-table image for the whole DRAW. ... */
   if (cs->stream_execute_function != execute_function) {
      cs->batch_boundary++;
      if (wildcat_cs_submit(cs))
         return -1;
   }
}
```

---

## 9.4 Vertex layouts

### 9.4.1 The packed format word

A primitive packet's second word is `(execWord & 0x8ffffbfe) | iva | count`: the routine field
survives from the execution word, the *IVA* word supplies the format, and bits `[8:0]` the vertex
count. The IVA word is built from fields **[VENDOR]** (`__TCCheckForIVAModeTransition`):

```
0x70000000 | texcoords (0x08000 x1, 0x10000 x2, 0x18000 x3, 0x20000 x4)
           | colour   (0x3000 rgb, 0x4000 rgba, 0x7000 one word: rgba8)
           | 0x800    normal, three floats
           | position (0x200 xy, 0x400 xyz, 0x600 xyzw)
```

and the vertex is laid out **texcoord, colour, normal, position**, stride the sum. The layouts the
reference stack uses:

| IVA word | Words | Layout | Name |
|---|---:|---|---|
| `0x70003400` | 6 | r g b, x y z | `WC_TC_IVA_XYZ` |
| `0x70004400` | 7 | r g b a, x y z | `WC_TC_IVA_RGBA_XYZ` |
| `0x70013400` | 8 | s t, r g b, x y z | `WC_TC_IVA_ST_XYZ` |
| `0x70014400` | 9 | s t, r g b a, x y z | `WC_TC_IVA_ST_RGBA_XYZ` |
| `0x7001b400` | 9 | s t r, r g b, x y z | `WC_TC_IVA_STR_XYZ` (3D / cube) |
| `0x7001c400` | 10 | s t r, r g b a, x y z | `WC_TC_IVA_STR_RGBA_XYZ` |
| `0x70023400` | 10 | s0 t0 s1 t1, r g b, x y z | `WC_TC_IVA_ST2_XYZ` — the four-coordinate **staging** layout ([§9.4.4](#944-the-per-attribute-alternative)); *not* a packed two-unit layout |
| `0x70024400` | 11 | s0 t0 s1 t1, r g b a, x y z | `WC_TC_IVA_ST2_RGBA_XYZ` — likewise |
| `0x70003c00` | 9 | r g b, nx ny nz, x y z | lit, untextured |
| `0x70004c00` | 10 | r g b a, nx ny nz, x y z | lit, untextured |
| `0x70013c00` | 11 | s t, r g b, nx ny nz, x y z | lit, one 2D unit (simple class) |
| `0x70014c00` | 12 | s t, r g b a, nx ny nz, x y z | lit, one 2D unit (simple class) |
| `0x7001bc00` | 12 | s t r, r g b, nx ny nz, x y z | **complex** class |
| `0x7001cc00` | 13 | s t r, r g b a, nx ny nz, x y z | **complex** class |
| `0x70007200` | 3 | rgba8, x y | `WC_TC_IVA_C_XY` — packed ([§9.4.6](#946-packed-vertices)) |
| `0x70007400` | 4 | rgba8, x y z | `WC_TC_IVA_C_XYZ` — packed |
| `0x70007600` | 5 | rgba8, x y z w | `WC_TC_IVA_C_XYZW` — packed, ABI 1.115 |
| `0x70017200` | 5 | s t, rgba8, x y | `WC_TC_IVA_ST_C_XY` — packed |
| `0x70017400` | 6 | s t, rgba8, x y z | `WC_TC_IVA_ST_C_XYZ` — packed |
| `0x70017600` | 7 | s t, rgba8, x y z w | `WC_TC_IVA_ST_C_XYZW` — packed, ABI 1.115 |

The XYZ3 layouts imply `w = 1`; the XYZW layouts preserve the application's fourth
position component. Both use the combined transform and the hardware perspective
divide **[HW]**. See [§9.4.7](#947-homogeneous-positions) for the measured XYZW envelope.

The four-component texture-coordinate code (`0x20000`) is a decoded part of the header format, but
that the hardware then splits those four floats 2+2 across two units is **untested**. The reference
client never sends them packed: it uses the two ST2 words only to size the staging buffer that its
per-attribute emitter reads (`mesa/.../wildcat_cs.c`, `wildcat_cs_primitive_payload` →
`wc3c_vertex_layout(4u, …)`), and the kernel validator accepts them on a packed triangle list only
with both units bound, as that hypothesis. A packed vertex's coordinate field is one projective
`(s,t,r,q)` and unit 1 gets nothing from it **[HW]** — two units are fed by the per-attribute stream
of [§9.4.4](#944-the-per-attribute-alternative).

### 9.4.2 Stride, and how a validator derives it

The vertex-mode word (registers 22..26, [§9.8](#98-polygon-mode-as-engine-state)) implies the
stride independently of the IVA word, which is what lets a validator cross-check the two
(`drm-wildcat/wildcat_main.c`):

```c
static u32 wc_vertex_mode_stride(u32 vertex_mode)
{
	u32 stride = 6 + ((vertex_mode & WC_TC_VERTEX_MODE_ALPHA_OUTPUT) ? 1 : 0);

	switch (vertex_mode & WC_TC_VERTEX_MODE_TARGET_MASK) {
	case 0:
		return (vertex_mode & 0x20) ? 0 : stride;
	case WC_TC_VERTEX_MODE_TARGET_2D:
		return stride + ((vertex_mode & 0x20) ? 4 : 2);
	case WC_TC_VERTEX_MODE_TARGET_3D:
	case WC_TC_VERTEX_MODE_TARGET_CUBE:
		return (vertex_mode & 0x20) ? 0 : stride + 3;
	default:
		return 0;
	}
}
```

A simple lit layout adds three floats for the normal on top of that. The complex layout instead
adds four **in total** when textured and six when not — the normal's three plus the extra
texture-coordinate words its three-word field needs beyond a 2D unit's two, or beyond none. The
kernel adds exactly one of the two, never both.

### 9.4.3 The three-texcoord-word rule of the complex class

**The complex routines (`0x20`, culled twin `0x22`) draw nothing for a packed vertex that does not
carry three texture-coordinate words, lit or unlit** **[HW]**. Dummy zeros are enough. It is a
vertex-layout requirement and not a register one: with fewer than three coordinate words the
routines execute and simply produce no output.

So a complex-class vertex is always `STR3 + colour + normal + XYZ3`
(`0x7001bc00` / `0x7001cc00`): real `(s,t)` plus a dummy `r` for the one permitted 2D unit, all
three dummies when untextured, and dummies in the generated slots for texgen.

### 9.4.4 The per-attribute alternative

The packed vertex has exactly one texture-coordinate field, and its four-component code is a single
projective `(s,t,r,q)` — unit 1 receives nothing from it **[HW]**. Two textured units therefore need
the vendor's *per-attribute* stream, one command per attribute per vertex
(`__TCDrawArraysGeneric`) **[VENDOR]**:

```
0x6201433a                   begin GL_TRIANGLES
per vertex, in this order:
  0x30002002  s0 t0          unit 0 coordinate
  0x3000f002  s1 t1          unit 1 coordinate
  0x30004003  r g b          colour (0x30004004 + a with alpha)
  0x78000401  x y z          position: (exec & 0x8ffffbfe) | 0x70000401 | 1
0x61c00000                   end
```

The position word's routine field is the only part a client chooses; bit 10 is XYZ3 and bit 0 the
per-command vertex count of one, so the literal pins the rest. That is 14 words per vertex, 15 with
vertex alpha (`drm-wildcat/wildcat_3d_client.h`, `wc3c_triangles_attr_words`), against the 10 and 11
floats of the packed four-coordinate layout — but half the vertices, draws and state blocks that two
single-unit passes over the same scene would cost.

### 9.4.5 Endianness of a primitive packet

The payload of a primitive packet is float data the device reads directly, and it is ~96% of a
stream. The reference client packs it in **device (little-endian)** order at pack time and the
submit pass then swaps only the framing words of such an entry
(`mesa/src/gallium/drivers/wildcat/wildcat_cs.c`, `wildcat_cs_submit`):

```c
if (wildcat_cs_entry_carries_payload(ent->type) && n > 3) {
   wildcat_store_le32(&dst[off], cs->words[off]);
   wildcat_store_le32(&dst[off + 1], cs->words[off + 1]);
   memcpy(&dst[off + 2], &cs->words[off + 2], (size_t)(n - 3) * sizeof(uint32_t));
   wildcat_store_le32(&dst[off + n - 1], cs->words[off + n - 1]);
} else {
   for (uint32_t i = 0; i < n; i++)
      wildcat_store_le32(&dst[off + i], cs->words[off + i]);
}
```

**Every new primitive class must join that list.** Leaving one out double-swaps its
already-little-endian floats into garbage while the framing words still swap correctly, so the
submission is accepted and the draw paints nothing **[HW]**. The per-attribute stream
is deliberately *not* in the list — it interleaves command words with attributes and re-encodes each
float, so it must be handed host-order data.

### 9.4.6 Packed vertices

The colour field's `0x7000` is **one word holding a `GL_UNSIGNED_BYTE` RGBA colour**, and the
position field's `0x200` is **x, y** — both emitted by the vendor for exactly the draws a 2D UI
makes **[VENDOR]**:

* `__TCColor4ub_RGB` writes `a<<24 | b<<16 | g<<8 | r` into a packed vertex as one word
  when the primitive state's colour field is `0x800000` — which is what
  `__TCCheckForIVAModeTransition` sets for a colour field of `0` (one component), while
  `__TCColor4f_RGB` writes four floats under `0xb00000` (`0x300000`, four components).
* `__TCVertex2f` writes just x, y as the vertex's last two words.
* The `GL_UNSIGNED_BYTE` array paths carry the words as literals and copy the colour dword
  unchanged from the array: `__TCDrawArraysV2fC4ub` (`0x70007200`, `[c, x, y]`),
  `__TCDrawArraysV3fC4ub` (`0x70007400`) and `__TCDrawArraysV3fC4ubT2f`
  (`0x70017400`, `[s, t, c, x, y, z]`). No array path combines a 2D position with texture
  coordinates, so `0x70017200` is only the builder's composition of proven fields — the one layout
  here first observed on this hardware, not in a vendor literal.

Because the payload is little-endian ([§9.4.5](#945-endianness-of-a-primitive-packet)), the
colour word is just the four bytes in memory order R G B A: an RGBA8 attribute is copied as it
is, a BGRA8 one swizzled. A float or constant colour keeps the float layouts, since one byte per
channel would round it.

The vertex mode is **not** part of the layout. The vendor derives its alpha bit from the enable
flags (`__TC3ValidateFunctions`) and the IVA colour from the vertex attributes, so a
packed colour stands for the three or four floats the vertex mode says the rasterizer gets. The
validator compares it that way: a packed layout's float equivalent, texcoords + 6 + alpha, must
equal the vertex-mode stride ([§9.4.2](#942-stride-and-how-a-validator-derives-it)).

The kernel accepts the four XY/XYZ layouts only where the vendor sends them, on a plain triangle list:
routines `0x10`, `0x1a` and `0x1b`, at most one unit, no multisampling — in particular not the
user-clip routine, which clips the raw vertex. Mesa packs only inside the fast packer's shape and
`wildcat_cs_packed_ok()`: unlit, no texgen, user clip or n-gon, polygon mode FILL on both faces, a
2D target or none. `WILDCAT_PACKED_VERTEX` caps it (0 floats, 1 the packed colour with xyz, 2
also xy, the default) and the module parameter `packed_vertex=0` withdraws the feature.

**[HW]** `glwcpacked` draws every layout plus BGRA and a blended case, and the pixels read back are
byte-identical at all three `WILDCAT_PACKED_VERTEX` levels, including one blended channel that
rounds to `0x19` where the exact value is `0x18` — the engine expands the byte exactly as the
float path's `i/255`. Dear ImGui's heavy demo scene, 8031 vertices per frame, goes from 9 words
per vertex to 5: GL submit 9.018 → 7.786 ms per frame (interleaved, median of three), and the
kernel's DRAW time for 600 frames 1.6 → 0.9 s. Quake III's world goes from 9 words to 6: 38.4 →
39.2 fps.

### 9.4.7 Homogeneous positions

**[VENDOR]** Fresh decompilation of `__TCDrawElementsV4fC4ubT2fUS@001fec2a`
in `/clean/rhel3_wildcat_dri` shows the exact AVP input layout: unsigned-short
indices select `[s, t, rgba8, x, y, z, w]`, emitted with IVA `0x70017600`.
`__TCVertex4f@00136b74` copies all four position words unchanged, while
`__TCCheckForIVAModeTransition@001b71ac` sets position bits `0x600` and a
16-byte position stride. The vendor kernel transports the resulting command
records through DMA. [Saved decompilation and producer/consumer evidence](../findings/avp-20261114/ghidra-xyzw/README.md).

**[HW]** ABI 1.115 accepts the five- and seven-word packed XYZW layouts on
unlit, unfogged, filled triangle lists, without user clipping or multisampling,
and with zero or one ordinary 2D texture. Mesa additionally requires aligned
FLOAT4 positions, passthrough RGBA8/BGRA8 colour, an aligned identity float2
texture input when textured, and a position transform without an independent
affine bias. Unsupported states retain the draw-module fallback. The existing
shader verification checks all four input components, including non-unit and
signed w. `WILDCAT_XYZW=0` disables this path; ABI below 1.115 also disables it.

Raw DRM tests at uniform, varying and large w matched an equivalent XYZ image
with zero differing pixels. `glwcxyzw` compares nine native cases and three
explicit fallback cases against both software vertices/native rasterization
and full software rendering. It exercises matrix transformation, near/side/eye
clipping, zero w, blending, and a following XYZ draw to catch stale formats;
stable interior RGB and depth comparisons pass. The gate includes this probe.
[Implementation and captures](../findings/avp-20261114/xyzw/IMPLEMENTATION.md).

These comparisons also exposed a pre-existing texture-perspective error in the
software-vertex/native-raster path: the draw module's viewport position stores
`1/clip_w` in channel 3, which the old packer discarded. For the supported
single-2D-unit projective path, Mesa now multiplies `(s,t,r,q)` by that reciprocal
before packing, retaining perspective interpolation after the position has
already been divided on the host.

---

## 9.5 Transform and viewport

### 9.5.1 The combined transform

The engine applies **one** matrix, the combined model/view/projection, loaded by `0x1d000010` with
16 floats. The vendor computes the product on the host once per matrix change and copies it
**transposed** into the state frame **[VENDOR]** (`__TC3ValidateGeometry`,
`__TC3ValidateModelView`). Stream order is therefore row-major for a column vector:

```
clip.x = m[0]*x + m[1]*y + m[2]*z + m[3]*w
...
clip.w = m[12]*x + m[13]*y + m[14]*z + m[15]*w
```

which is the transpose of `glLoadMatrixf` order. Both halves were measured: `m[3]` moves the
triangle in x by exactly the expected fraction of the screen width, and `m[12]` produces a real
perspective divide **[HW]**. A client may therefore submit either object-space vertices with a real
matrix, or clip-space vertices with the identity and let the viewport do the whole mapping.

Routine `0x10` and its cull variants `0x1a` / `0x1b` apply this matrix **[HW]**.

### 9.5.2 The modelview entry

`0x1d022010` loads the modelview alone into registers 68..83, transposed the same way. The vendor
emits it from `__TC3ValidateModelView` **if and only if** fog is enabled — nothing else in that
function is conditional on fog — and from `__TC3ValidateGeometry` for lighting in eye space, colour
index lighting and texgen **[VENDOR]**.

It exists because **the engine derives the fog coordinate in eye space** and the product cannot be
taken apart: a fogged stream with no modelview fogs against a transformed z. It fogs, and it comes
out wrong rather than rejected **[HW]**.

The pairing is *one-directional*, and a validator must implement it that way. Both are sticky state
on different periods — fog is armed per fragment frame, the matrix is loaded per state block — so a
submission that mixes a fogged draw with an unfogged one legitimately carries a matrix the later
primitive does not use:

```c
/* drm-wildcat/wildcat_main.c, wc_check_cmd_entry() */
if ((e->type == DRM_WILDCAT_CMD_PRIM_TRIANGLES ||
     e->type == DRM_WILDCAT_CMD_PRIM_POINTS ||
     e->type == DRM_WILDCAT_CMD_PRIM_LINES ||
     e->type == DRM_WILDCAT_CMD_PRIM_TRIANGLES_ATTR) &&
    validation->fog && !validation->modelview)
        return -EINVAL;
```

The n-gon classes are deliberately absent from that list, so a fogged quad, quad strip or polygon is
not held to the pairing by the kernel; the matrix is still what makes its picture right.

Texgen shares the same register block and needs the *real* modelview for its per-vertex eye vector
([§9.16](#916-texture-coordinate-generation)); the reference driver refuses fog beside texgen, so at
most one owner of the slot exists per draw.

### 9.5.3 The normal matrix and its word order

`0x1082a009` loads nine floats into registers 84..92: the modelview inverse-transpose 3x3. The word
order is **not** row-major. Both vendor drivers scramble the middle row identically **[VENDOR]** —
`__TC3ValidateGeometry`'s copy in the RHEL3 Linux driver, and
`ogl_ifb_eval_modelview_inv_transpose` in the Solaris `oglSUNWjfb` library:

```
[ IT00  IT01  IT02 | IT12  IT10  IT11 | IT20  IT21  IT22 ]
```

so the *identity* in this packet is `1 0 0 0 0 1 0 0 1`, not `1 0 0 0 1 0 0 0 1`. The emitter says
the same thing as a permutation:

```c
static const uint8_t order[9] = { 0, 1, 2, 5, 3, 4, 6, 7, 8 };
...
for (i = 0; i < 9; i++)
	wc3c_put_f(s, it[order[i]]);
```

The permutation is applied in `drm-wildcat/wildcat_3d_client.h`, `wc3c_emit_normal_matrix`. The
order is real on silicon: a rotated-modelview normal-map arm reads the colour the vendor order
predicts and would read a different one with a plain row-major matrix **[HW]**.

> **An asymmetry worth knowing.** The reference driver's *lit* paths send a plain row-major identity
> through this packet, which is a different nine-word vector from the vendor identity above. It is
> harmless only because the object-space lit routines demonstrably never read the matrix; texgen is
> the first consumer with live values and uses the vendor order. Do not read the lit path as
> evidence about the convention.

### 9.5.4 The viewport

`0x10808006` loads six floats into registers 16..21, followed by a Cougar companion block the vendor
validator always appends. The full transaction (`drm-wildcat/wildcat_3d_client.h`,
`wc3c_emit_viewport`):

| Word | Value |
|---|---|
| `0x10808006` | header |
| XScale | `width * 0.5` |
| XCentre | `(float)((double)XScale + 4096.005)` |
| YScale | `height * 0.5` |
| YCentre | `(float)((double)YScale + 4096.005)` |
| ZScale | `0.5 * 4294967040.0` = `2147483520.0` |
| ZCentre | the same value |
| `0x0040000b` | Cougar packet header, 11 body words |
| `0x5b000002` | PassThrough envelope open token ([§10.2.2](10-fragment-pipeline.md)) |
| `0x5a000000` | envelope open |
| `0x61000006` | load the run `CG_VPXOFF`..`CG_VPYOFF` (dwords `0x2081`, `0x2082`) |
| `0xfffffc00` | `CG_VPXOFF` |
| `0xfffffc00` | `CG_VPYOFF` |
| `0x64000001` | load `CG_WNDORG` (dword `0x20c8`) |
| `(height − 1) << 16` | `CG_WNDORG` |
| `0x61000001` | load `CG_GCR` (dword `0x2080`) |
| `0x80201000` | `CG_GCR`, the geometry-mode base |
| `0x5a000001` | envelope close |
| `0x5b000001` | envelope close token |

The x/y centre addition is done in **double** precision against the constant `4096.005`, exactly as
the Solaris `ogl_ifb_eval_vp_xform` transaction does **[VENDOR]**.

The z operands are the RHEL3 Linux driver's, and they differ from Solaris' by a factor of two. The
RHEL3 formula is `half = (double)depth_max_value * 0.5` with `depth_max_value = 0xffffff00`, giving
`ZScale = ZCentre = 2147483520.0` and mapping NDC z `[-1,1]` onto `[0, 0xffffff00]` — the same range
the depth CLEAR path writes **[VENDOR]**. Using Solaris' halved value instead puts every fragment at
half the depth the clear wrote: invisible while a frame clears depth to 1.0, and wrong the moment
anything clears depth to a middle value or reads rendered depth back **[HW]**.

The packet always describes the whole target; a GL viewport smaller than the framebuffer is folded
into the combined transform instead. Beyond the near plane the engine clips only to its guard band,
so the reference client also scissors an engine-transformed draw to the viewport rectangle, rounded
outwards — without it a triangle reaching past a small viewport was painted past it (Piglit
`triangle-guardband-viewport`) **[HW]** (`mesa/.../wildcat_vbuf.c`, `wildcat_vbuf_scissor`).

---

## 9.6 Clipping to the near plane, culling and facing

Every primitive is clipped against the near plane before anything else; beyond that the chip has
**three** culling mechanisms and they do not overlap.

### 9.6.1 Near-plane clipping

The engine clips every primitive against the near plane `z >= -w` in clip space. There is no
register, no enable and no selector — it is what the transform routines do. Measured on the simple
routine `0x10`: an object-space triangle with one vertex behind the eye, drawn through a real
perspective matrix, produces exactly the frame that the same triangle clipped against `z >= -w` on
the host, projected, divided and submitted as ordinary NDC with the identity matrix produces
**[HW]** (`drm-wildcat/tests/probe/wc3dcull.c`, the clip case). Lines are cut at the same plane,
and points in front of it only are drawn ([§9.9.8](#998-points-and-lines)) **[HW]**.

The clip-mode register 32 ([§9.7](#97-user-clip-planes)) governs the six *user* planes only:
`0xda` turns those off and does not turn near clipping off.

### 9.6.2 Cull control (register 37)

`{0x1c012801, cullControl}`, from `__TC3ValidateGeometry` **[VENDOR]**; the reference client's
transcription (`drm-wildcat/wildcat_3d_client.h`, `wc3c_cull_control`):

```c
static inline uint32_t wc3c_cull_control(const struct wc3c_cull_state *cull)
{
	uint32_t base;

	if (!cull || (!cull->enabled && !wc3c_polygon_two_sided(cull) &&
		      !cull->two_sided_light))
		return 0;
	base = cull->front_ccw ? 0x408000f8u : 0xc00000f8u;
	if (cull->two_sided_light)
		base |= 0x200u;		/* two-sided lighting */
	if (!cull->enabled)
		return base | 0x100u;
	return base | (cull->cull_front ? 0x4000u : 0x15000u);
}
```

The register is zero **only** when culling is off, both polygon modes agree and two-sided lighting is
off. Anything that needs the *facing* — differing polygon modes, two-sided lighting — sends the
facing form with `0x100` (or `0x300`) even though nothing is culled.

`front_ccw` here is the winding expressed in the hardware's **device space**, which is bottom-origin
and therefore the same space `glFrontFace` is defined in **[HW]**. It is "the inverse of the vendor's
front-face state" only in the sense that `front_ccw` true picks the word the vendor emits for
`GL_CW`. A host whose own front-face flag is stated in a *top-origin* framebuffer space — as a
Gallium state tracker's is, because it flips the flag for a bottom-origin target — must undo that
flip first: the reference client takes `front_ccw = flip_y ? rast->front_ccw : !rast->front_ccw`,
`flip_y` being the same condition that makes the viewport y scale positive
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wildcat_hwtl_draw`).

### 9.6.3 The three per-vertex triangle functions (registers 34..36, 40)

`{0x1c811003, v0, v1, v2}` and the packed form `{0x1c014001, packed}` **[VENDOR]**
(`drm-wildcat/wildcat_3d_client.h`, `wc3c_cull_triangle_functions` and
`wc3c_cull_packed_functions`):

```c
	if (ccw) {
		fn[0] = cull_front ? 0xd2u : 0xd0u;
		fn[1] = fn[2] = cull_back ? 0xd3u : 0xd1u;
	} else {
		fn[0] = fn[2] = cull_back ? 0xd3u : 0xd1u;
		fn[1] = cull_front ? 0xd2u : 0xd0u;
	}
```

packed as `(fn[0] & 3) | ((fn[2] & 3) << 3) | ((fn[1] & 3) << 6)` — the vendor's own field order, and
the reason the no-cull CCW default reads `0x48`.

### 9.6.4 The per-face cull functions (registers 38, 39)

`{0x1c413002, front, back}`, always emitted by `__TC3ValidateSystem` **[VENDOR]**:

```
base = (vertexOutputFunction == 0xbe) ? 0xc5 : 0xc4;     /* textured : not */
front / back = 0xc6 for the culled winding, base otherwise
```

**`0xc6` means "discard this face"** — measured: with `0xc6` in both slots a two-unit draw paints
nothing at all, and with it in one slot exactly that winding vanishes **[HW]**.

The vendor's condition is literally `vertex_output_function == 0xbe`, which is the *unlit*,
*unfogged* textured value: a lit or fogged textured draw carries `0xbf`
([§9.13.4](#9134-the-vertex-output-function-register-45)) and takes the base `0xc4`. The reference
client follows that literal (`drm-wildcat/wildcat_3d_client.h`, `wc3c_cull_functions_out`) and, as
the vendor does, sends the live pair last for every routine-`0x22` draw.

The base is not observable in any state measured: a culled two-unit fogged draw, a culled single
3D-textured fogged draw and a culled textured complex-lit fogged draw paint the same correct, fogged
front face and drop the back face with `0xc4` and with `0xc5` **[HW]**
(`drm-wildcat/tests/probe/glwcfog.c`, arms `twounitcull`, `tex3dcull`, `littwotexcull`).

### 9.6.5 Which routine culls how

Measured on the same geometry and the same state block **[HW]**:

| Routine | Culls? | Reads `0x1c413002`? |
|---|---|---|
| one-unit cull routines `0x18` / `0x1a` / `0x1b` / `0x1d` | yes, in microcode — measured on `0x18`, `0x1a` and `0x1b`; `0x1d` is the same class and is **[INFERRED]** | no — the `0xc6` pair makes no difference, measured on `0x1b` |
| complex culled twin `0x22` | **only** through the discard pair | yes |
| complex `0x20` | no — not even with the discard pair | — |
| one 3D or cube unit, culled (table row `0x8c`) | yes, with or without the discard pair | not needed |

So a culled complex draw needs *both* the `0x22` routine id *and* a live `0xc6` in the right slot,
and the discard pair has to be emitted **last** among the state entries, after the texture and
fragment blocks that write the same register with the pass-through value.

Both the near-plane clip ([§9.6.1](#961-near-plane-clipping)) and the face culling are measured
through the raw-ioctl probe `drm-wildcat/tests/probe/wc3dcull.c`, not inferred from which state
selects which routine **[HW]**.

---

## 9.7 User clip planes

### 9.7.1 The packets

With at least one plane enabled, `__TC3ValidateGeometry` emits **[VENDOR]**:

| Packet | Registers | Content |
|---|---|---|
| `{0x10854018, 24 floats}` | 168..191 | the **enabled** planes first, in ascending plane order, `x y z w` each, then zero rows to six. Row *k* is the *k*-th enabled plane, **not** `GL_CLIP_PLANE`*k* |
| `{0x1c010001, 0xe4}` | 32 | clip mode; `0xda` when the enable mask is zero |
| `{0x1c010801, count}` | 33 | how many rows are live — in this form, the number of enabled planes |

> **Two conventions, and they are not interchangeable.** The rows above are the reference client's
> (`drm-wildcat/wildcat_3d_client.h`, `wc3c_emit_clip_state`), which compacts the enabled planes to
> the front. The vendor emits a *variable-length* load instead, and in the other order:
> `{0x1c010801, slots}` followed by `{0x10854000 | 4*slots, 4*slots floats}`, one row per plane
> **index** with the disabled rows zeroed, `slots` being the number of rows it scanned (six on a full
> validation) — so a vendor stream with only `GL_CLIP_PLANE3` enabled sends four rows, three of them
> zero, and a count of four **[VENDOR]** (`__TC3ValidateGeometry`). Both streams draw, because the
> engine reads exactly `count` rows and a zero row keeps every vertex — the vendor's own zero rows
> sit *inside* the count it sends **[INFERRED]**. What breaks a driver is mixing the two: writing
> plane 3 into row 3 and sending a count of one leaves the engine clipping against row 0, which is
> zero, and nothing is clipped.

and `__TC3ValidateFunctions` then publishes the per-class routine ids that the clip routine
displaced, packed into register 41 **[VENDOR]**:

```c
packed = points | lines << 6 | triangles << 12 | quads << 18 | polygon << 24;
/* emit {0x1c014801, packed} */
active_vertex_exec_addresses[*] = 0x79000401;   /* routine 0x24 for EVERY class */
```

The reference client builds the same word (`wc3c_clip_packed_ids`) with the triangle id repeated in
the quads and polygon fields, and the kernel checks exactly that shape.

The **packed-vertex selector (register 58) is unchanged** by clipping — the vendor computes it
before the override.

### 9.7.2 The space the planes are dotted with

This is the fact a driver most needs and the one the vendor's own naming gets wrong. The vendor
stores its planes in **eye** space (`glClipPlane` multiplies by the inverse modelview at call time)
and the vendor treats them as eye-space planes — yet it sends **no modelview** for a pure clip
state, because the clip-plane condition is not in the modelview-emission list **[VENDOR]**.

The probe `drm-wildcat/tests/probe/glwcclip.c` settled it by choosing a plane for which the object,
eye and clip readings cut the quad at three different columns **[HW]**:

| Arm | Modelview sent | Planes sent | Measured |
|---|---|---|---|
| `plain` | identity | object-space, `MVPᵀ · plane` | cut at the exact eye-space column |
| `fogged` | the real modelview (fog needs it) | eye-space, `Pᵀ · plane` | cut where those numbers read as an *object* plane |
| `fogged`, corrected | the real modelview | object-space | cut exact, fog exact |
| `twoplane` | identity | object-space, two planes | both cuts exact |

**Routine `0x24` dots the planes with the RAW vertex and ignores the modelview register.** The
vendor's planes are only correct because its modelview happens to be the identity at draw time for a
pure clip state. A driver must therefore send **object-space planes, `MVPᵀ · plane_clip`**, whatever
else the frame carries. The reference client does exactly that, folding the position map's bias into
`w` (`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wildcat_hwtl_draw`):

```c
      for (j = 0; j < 4; j++) {
         float v = 0.0f;

         for (i = 0; i < 4; i++)
            v += pos.a[i][j] * ucp[p][i];
         planes[p][j] = v;
      }
      for (i = 0; i < 4; i++)
         planes[p][3] += pos.bias[i] * ucp[p][i];
```

### 9.7.3 Envelope and traps

The reference stack holds clipping to triangle lists, no multisampling, and no point/line smoothing
in the displaced ids; it refuses everything else *before* submitting, because a kernel rejection
takes the whole batch with it. Two traps:

* routine `0x24` must be in the execute-table whitelist
  ([§9.3.4](#934-the-execute-address-table-image)) or the submission fails with an `-EINVAL` that
  points at nothing;
* the client-side per-attribute emitter must admit `0x24` as well as the ordinary `0x20`, `0x21`
  and `0x22` routines. ioquake3 combines two texture units with a user clip plane during gameplay;
  rejecting `0x24` while constructing that stream made the batch fail locally before the kernel
  saw it **[HW]**;
* on a Gallium/softpipe host the user planes live behind the six frustum planes of the draw module
  (`&draw->plane[6]`); the pipe context's own clip state is never filled in.

---

## 9.8 Polygon mode as engine state

### 9.8.1 Polygon mode is Tomcat-only

No Cougar (fragment-side) validator reads the polygon mode, and the polygon raster-mode register
`{0x1c41c002, 0, mode}` carries stipple and offset only **[VENDOR]**. `glPolygonMode` is expressed
entirely as geometry state: five vertex-mode words, a routine class, and the ordinary line/point
raster registers the generated edges rasterize with.

### 9.8.2 The five vertex-mode words (registers 22..26)

`{0x1080b005, w1..w5}`, from `__TC3ValidateFunctions` after the texture and fog terms **[VENDOR]**:

```c
term(GL_FILL)  = 0x00000002
term(GL_LINE)  = 0x00800001
term(GL_POINT) = 0x00800000

w1 = base | term(front)                 /* front_vertex_mode */
w2 = base | term(back)                  /* back_vertex_mode */
w3 = w1 & 0xff7fffff                    /* ...NoLine */
w4 = w2 & 0xff7fffff
w5 = w1 & 0xff7ffffc                    /* ...Fill: the bare base */
```

So bit 1 is *fill*, bit 0 is *line*, bit 23 is *not filled*. All five words are state, computed for
every draw including points and lines; which one a routine reads is the microcode's business.

The base word carries everything else the vertex stage needs to know:

| Term | Value | Meaning |
|---|---|---|
| `WC_TC_VERTEX_MODE_BASE` | `0x20004300` | the constant part |
| `WC_TC_VERTEX_MODE_TWO_UNITS` | `0x00000020` | unit 1 is bound |
| `WC_TC_VERTEX_MODE_DEPTH_OUTPUT` | `0x00000800` | the vertex carries depth output |
| `WC_TC_VERTEX_MODE_ALPHA_OUTPUT` | `0x00008000` | the vertex carries alpha |
| `WC_TC_VERTEX_MODE_TARGET_MASK` | `0x00070000` | texture target class: `0x30000` cube, `0x50000` 1D, `0x60000` 2D, `0x70000` 3D |
| `WC_TC_VERTEX_MODE_SEPARATE_SPECULAR` | `0x00100000` | [§9.14](#914-separate-specular-colour) |
| `WC_TC_VERTEX_MODE_FOG` | `0x00400000` | [§9.15](#915-fog) |

### 9.8.3 Differing faces select the cull class

`__TC3ValidateFunctions` sets vertex-state mask bit `0x20` **iff the front and back polygon modes
differ**, and the table's rows `0x20..0x3f` repeat the cull octet of rows `0x18..0x1f` — the routine
that classifies a face is the one that can apply a per-face mode **[VENDOR]**. Consequently:

* a two-sided polygon mode runs `0x1a` / `0x1b` (or `0x22` beside a 3D/cube target or two units)
  whether or not `GL_CULL_FACE` is on;
* the facing form of the cull-control register goes out with culling off
  ([§9.6.2](#962-cull-control-register-37));
* points and lines index `mask & 0xc7`, so bit `0x20` never reaches them.

### 9.8.4 What the generated edges rasterize with

Nothing polygon-specific. A LINE face draws the triangle's edges with the ordinary Cougar line
registers (`CG_LNCTRL`, `CG_LNSTPAT`: width, smooth, stipple) and a POINT face its vertices at the
Tomcat point diameter `{0x1c421002, diameter, mode}` **[VENDOR]**. Those registers are sticky
([§9.2.3](#923-what-is-sticky)), so a triangle draw with a non-FILL face **must carry the line or
point state block itself** — both of them for a LINE face beside a POINT face — or the edges pick up
whatever the last line draw latched. The reference kernel enforces exactly that
(`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`):

```c
			if (line && (!validation->line_raster_seen ||
				     !validation->line_quality_seen))
				return -EINVAL;
			if (point && (!validation->point_raster_seen ||
				      !validation->point_tomcat_seen ||
				      validation->point_tomcat_mode != WC_TC_POINT_MODE_NON_SMOOTH ||
				      ...
```

### 9.8.5 Measured behaviour

`drm-wildcat/tests/probe/glwcpoly.c` draws one triangle whose vertices sit on pixel centres and
reads the interior, the three edge midpoints, the three vertices, and the rows beside an edge
**[HW]**:

| Arm | Measured |
|---|---|
| `line` (LINE/LINE, width 1) | edge midpoints lit, interior clear, the rows beside an edge clear |
| `wide` (`glLineWidth(3)`) | rows ±1 lit, rows ±3 clear — the Cougar line registers do apply to generated edges |
| `point` (POINT/POINT) | the three vertex pixels lit, edges and interior clear |
| `twosided` | per-face modes honoured per facing on the cull-class routine; culling and the mode compose |

### 9.8.6 Point smoothing under a POINT face

`__TC3ValidateFunctions` serves `GL_POINT_SMOOTH` under a POINT face with two changes **[VENDOR]**:
the raster output becomes `0xb5` in both words, and clip output word 1 becomes `0x9c` (`0x9d` with
polygon offset armed) while word 2 keeps the table row. The point packet takes the smooth diameter
cap and the Cougar point mode the smooth value 0 (`__TC3ValidateRasterization`).

The routine is the part that matters **[HW]** (`drm-wildcat/tests/probe/glwcpoly.c`, arm
`pointsmooth`, size 2.5). On the ordinary routine `0x10` the face draws **one-pixel** points. On the
cull octet (`0x1a` untextured, `0x1b` with one 2D unit) the 7×7 pixels round every vertex equal what
smooth `GL_POINTS` draw at the same positions, pixel for pixel. So the reference stack runs the cull
octet here. The vendor's own route there is vertex-state mask bit `0x40`, which `__TC3ValidateFunctions`
sets only for multisampling or `enable_flags & 0x40` beside a non-FILL face. That enable bit is written
by `__C3ValidateRasterizationRegisters` when a raster word carries the polygon-offset bit (`0x40`;
`0x80` too when the factor is not 1), and no point-smoothing writer of it is known. A GL_POLYGON keeps the draw module here, because its unfilled routine `0x25` is a
different table image ([§9.9.3](#993-routine-0x25)).

### 9.8.7 Refused corners

The reference stack refuses, unmeasured: a non-FILL mode beside multisampling and beside user
clipping.

*Differing* faces beside two units or a 3D/cube target fall in the complex class, whose routine for
them is `0x22` (`table[0xa0..0xbf]`). Measured there, the result is **nondeterministic**: the same
draw comes out right in one run and with the previous faces' modes in the next, with both face
assignments, beside a 3D target and beside two units **[HW]** (`drm-wildcat/tests/probe/glwcpoly.c`,
arms `twosided3d` and `twosided2u`). The reference stack keeps that pair on the host's unfilled
stage; the one-unit 2D form on the cull rows is exact.

---

## 9.9 Native n-gons

### 9.9.1 The begin headers

`__TCBeginHeaders` is 40 bytes, one word per primitive class **[VENDOR]**:

| Class | Header |
|---|---|
| GL_POINTS | `0x62810300` |
| GL_LINES | `0x62811315` |
| GL_LINE_LOOP | `0x62812321` |
| GL_LINE_STRIP | `0x62813321` |
| GL_TRIANGLES | `0x6201433a` |
| GL_TRIANGLE_STRIP | `0x61815342` |
| GL_TRIANGLE_FAN | `0x61816252` |
| **GL_QUADS** | `0x6201736f` |
| **GL_QUAD_STRIP** | `0x61818377` |
| **GL_POLYGON** | `0x62019252` |

### 9.9.2 Framing

An n-gon packet is framed exactly like a triangle list — only the header word and the vertex quantum
differ:

```
<begin header>
(exec & 0x8ffffbfe) | iva | count
<count * stride floats>
0x61c00000                          the primitive terminator
```

| Class | Quantum | Minimum | Maximum count |
|---|---:|---:|---:|
| triangles | 3 | 3 | 510 |
| quads | 4 | 4 | 508 |
| quad strip | 2 | 4 | 510 |
| polygon | 1 | 3 | 511 |
| triangle strip, triangle fan | 1 | 3 | 511 |
| points | 1 | 1 | 511 |
| lines | 2 | 2 | 510 |

`__TC3FillVertexExecAddressTable` gives quads and quad strips **the same execution word as
triangles in every state**, and the polygon slot too while both faces are FILL **[VENDOR]**.

### 9.9.3 Routine `0x25`

A **non-FILL polygon** takes routine `0x25` (`0x79400401`), which the reference driver installs as
the whole-submission execute-table image exactly like the clip routine `0x24`. That is legitimate
only because such a submission carries polygon primitives and nothing else — the client cuts the
batch at the transition, and the kernel refuses any other class in the same submission through the
single-image pin ([§9.3.4](#934-the-execute-address-table-image)).

The n-gon classes exist because only a polygon's *perimeter* is an edge: a fan decomposition under
GL_LINE would draw internal edges. That is also what the hardware demonstrates.

### 9.9.4 Measured

`drm-wildcat/tests/wc3dngon.c` (raw ioctl) and `glwcpoly`'s `quadline` / `quadpoint` / `polyline`
arms **[HW]**:

* the QUADS header executes and the engine assembles a **real quad**: under LINE/LINE the four edges
  light and **the diagonal midpoint stays clear** — which a triangle decomposition could not produce;
* QUAD_STRIP and POLYGON headers likewise;
* routine `0x25` drew a polygon perimeter correctly on its first execution;
* the two faces may differ: `glwcpoly`'s `quadtwosided` and `polytwosided` arms draw one rectangle
  front- and back-facing as quads, as a quad strip and as a polygon under front LINE/back FILL, front
  FILL/back POINT and front POINT/back LINE. The engine draws each in the mode of the face that faces
  the viewer: edges without a diagonal, corners only, or the interior. The polygon runs `0x25`
  whenever either face is not FILL (`DRM_WILDCAT_FEATURE2_NGON_FACES`).

### 9.9.5 Edge flags and long polygons

Routine `0x25` honours GL edge flags. Each vertex of the per-attribute polygon
([§8.11.1](08-command-stream.md#8111-the-edge-flagged-polygon)) carries `{0x30003001, flag}`, and a
cleared flag on vertex *i* hides exactly the edge from *i* to *i* + 1 under a `LINE` face — the closing
edge from the last vertex to the first included — and exactly the point at *i* under a `POINT` face.
With every flag set the stream draws what the packed polygon draws, pixel for pixel; under front
`LINE` / back `FILL` the front-facing polygon hides its flagged edge and the back-facing one fills as
without flags **[HW]** (`drm-wildcat/tests/probe/wc3dedge.c`).

The same mechanism splits a polygon longer than one packet: every later packet repeats vertex 0 and
continues from the previous packet's last vertex, and the edges the split creates carry flag 0
([§8.11.1](08-command-stream.md#8111-the-edge-flagged-polygon)). A 1200-vertex polygon draws the same
pixels split at 511, 200 or 97 vertices, and a 40-vertex one split at 12 or 5 the same pixels as in one
packet **[HW]**.

The reference Mesa driver sends a non-`FILL` `GL_POLYGON` inside the n-gon envelope of
[§9.9.4](#994-measured) this way when it carries GL edge flags or has more than 511 vertices. The edge
flag is the vertex-shader output the state tracker copies from the edge-flag input; it is recovered
like the program's other outputs and read per vertex from its vertex element. Edge flags on unfilled
triangles and quads, and polygons outside the envelope, stay on the draw module;
`WILDCAT_NATIVE_EDGES=0` puts the edge-flagged polygons back there too.
`drm-wildcat/tests/probe/glwcedge.c` checks every region against an exact reference drawn in the same
run and the lit pixels against the draw module's.

### 9.9.6 Filled quads and quad strips

`__TC3FillVertexExecAddressTable` gives triangles, triangle strips, triangle fans, quads and
quad strips **one** execution word in every state; only the polygon slot changes, to `0x25`, under a
non-FILL mode **[VENDOR]**. So a filled quad list or quad strip runs the very routine a triangle list
of the same state runs. Only the begin header changes, and a quad costs four vertices instead of six.

The reference Mesa driver sends filled quads and quad strips natively when all of these hold:

- under user clip planes the quads take routine `0x24`, displacing the triangles' id through
  register 41 (`DRM_WILDCAT_FEATURE2_CLIP_NGON`); under multisampling they take the msaa routine
  (`DRM_WILDCAT_FEATURE2_MSAA_NGON`), exact for quad lists and within 1 LSB of the triangle lists for
  quad strips, a rounding difference between primitive types **[HW]**;
- there is at most one unit — 2D, or a 3D/cube target on the general packer
  (`DRM_WILDCAT_FEATURE2_TARGET_NGON`) — or two 2D units on the per-attribute stream under the
  class's header, without user clipping or multisampling (`DRM_WILDCAT_FEATURE2_TWO_UNIT_NGON`,
  [§8.11](08-command-stream.md#811-the-per-attribute-vertex-stream));
- the draw takes the fast packer (unlit, no texgen), where a flat-shaded quad *strip* is the
  exception and stays a triangle list (its quads share vertices, so per-quad replication cannot be
  expressed; a flat quad list replicates each quad's provoking vertex, its last, into all four
  corners); **or** it is lit or carries texgen, smooth-shaded, and takes the general packer, which
  then emits the vertices in draw order under the class header with the lit or complex routine and
  the normal-carrying layout (`DRM_WILDCAT_FEATURE2_LIT_NGON`, `DRM_WILDCAT_FEATURE2_TEXGEN_NGON`).

A lit quad mesh is where it pays: a 64×64 lit grid drawn as quad-strip rows renders 64–74% faster
natively than as triangle lists, as quads 39% faster **[HW]**.

Packets are at most 508 vertices for quads and 510 for a strip. A strip's next packet restarts on the
previous one's last two vertices, so every quad is drawn once. `WILDCAT_NATIVE_QUADS=0` decomposes
again.

`drm-wildcat/tests/probe/glwcquads.c` draws one scene both ways and hashes each region **[HW]**. These
are byte-identical between the native run and the triangle lists:

- smooth quads and quad strips;
- textured and fogged quads;
- `GL_FLAT`;
- back-face culling, where the CW quads are culled;
- a 600-vertex list and a 700-vertex strip, both split across packets;
- indexed quads;
- unsigned-byte colours;
- immediate mode.

The engine itself splits a quad along **v0–v2**. A quad bright at v0 and v2 and dark at v1 and v3
reads 254 at its centre natively, as it does in the v0–v2 decomposition. That decomposition is also
the one `wc_hwtl_triangle` uses, so non-planar colours match too.

### 9.9.7 Triangle strips and fans

Strips and fans run the triangles' routine in every state, as quads do ([§9.9.6](#996-filled-quads-and-quad-strips)),
under their own begin headers `0x61815342` and `0x61816252` (`__TCBeginHeaders` entries 5 and 6)
**[VENDOR]**. The engine assembles them as GL does **[HW]**, measured by
`drm-wildcat/tests/probe/wc3dstrip.c` (raw ioctl), which draws each case natively and as the
equivalent triangle list and compares the read-back pixels exactly:

- a strip and a fan: identical to the lists, 0 pixels differ;
- under back-face culling (routine `0x1a`) a CCW strip and fan draw every pixel and their CW twins
  draw none, so the engine alternates a strip's winding as GL does;
- a strip split across two packets at an even offset (the second packet restarts on the first one's
  last two vertices) and a fan restarted with its hub followed by the previous packet's last vertex:
  identical to the lists;
- 511-vertex strips and fans in one packet: identical to the lists.

The kernel admits both classes (`DRM_WILDCAT_CMD_PRIM_TRIANGLE_STRIP` 33,
`DRM_WILDCAT_CMD_PRIM_TRIANGLE_FAN` 34, `DRM_WILDCAT_FEATURE2_TRI_STRIP_FAN`) with the framing and
format checks of every packed class, the triangle routine chain, and only this state: both faces
FILL, unlit, no texgen and no normal, no user clipping, no enabled multisampling, and at most one
texture unit with a 2D target. The packed colour layouts ([§8.10](08-command-stream.md#810-packed-vertex-layouts))
stay with triangle lists; fog follows the triangles' rules.

The reference Mesa driver sends a smooth-shaded strip or fan natively from the fast packer when that
state holds and the draw has at least four vertices, or five where the packed colour layout would
otherwise apply (below five, the 4-word packed list is the smaller payload). Strips go in packets of
at most 510 vertices, an even number, so each restart keeps the winding parity. Fans go in packets of
at most 511 and restart on the hub followed by the previous packet's last vertex, the vendor's own
restart rules (`__glim_DrawArrays`) **[VENDOR]** with larger batches.
`WILDCAT_NATIVE_STRIPS=0` decomposes them again, and the exit census reports the native draws and the
vertices saved.

`drm-wildcat/tests/probe/glwcstrips.c` draws one scene both ways through GL and hashes each region:
smooth strips and fans, a textured and fogged strip, culling, a 1201-vertex strip and a 1101-vertex
fan split across packets, indexed strips and fans (`GL_UNSIGNED_SHORT`, `GL_UNSIGNED_INT`), a
non-zero `first`, unsigned-byte colours, immediate mode, and controls that stay lists (`GL_FLAT`, two
units). Every region is byte-identical between the native run and the lists **[HW]**.

`GL_FLAT` stays on the lists. Under the Cougar flat bit each triangle takes the colour of its last
emitted corner ([§9.10.7](#9107-the-cougar-flat-bit)). Which corner of a strip triangle the engine
emits last is unmeasured.

### 9.9.8 Points and lines

`__TC3FillVertexExecAddressTable` indexes the point and line routines with the triangles'
vertex-state mask less its cull (`0x08`), `0x10` and polygon-mode (`0x20`) bits, adding `0x40` for
multisampling (and, for points, point smoothing) **[VENDOR]** ([§9.3.3](#933-the-execution-word-and-the-per-class-slots)).
The lines, line-strip and line-loop slots hold one word. So an unlit point or line runs `0x10`, or
`0x20` beside a three-coordinate texture: the routines that also serve pre-transformed vertices with
the identity matrix.

Given object-space vertices and a real transform, the engine does for points and lines what it does
for triangles **[HW]** (`drm-wildcat/tests/probe/wc3dline.c`, raw ioctl, against the same primitive
cut and projected on the host and sent with the identity):

- a line from in front of the eye to behind it is cut at the near plane where the host cuts it
  (0 pixels differ);
- a point behind the eye, or between the eye and the near plane, draws nothing;
- a point whose centre lies outside the viewport draws nothing even when its square would reach
  inside — GL 1.x's rule — through a transform and with the identity alike.

Line strips and loops under their own begin headers `0x62813321` and `0x62812321` ([§8.9.2](08-command-stream.md#892-the-begin-headers))
draw exactly GL's list of their segments, the loop's closing segment by the engine itself: 13- and
9-vertex shapes, a strip split with a one-vertex restart, a 20-vertex loop sent as two strips ending
on its first vertex, 511-vertex strips and loops, width 3 and antialiased (blended) ones — 0 pixels
differ in every case **[HW]**. Under line stipple the Cougar carries the pattern's phase across a
native strip's joint, as GL requires for a strip (an L of 12 + 40 pixels under `0x00ff`: the second
segment starts four pixels into the "off" run) **[HW]**; across a GL_LINES packet it restarts the
counter per segment ([§10.14.2](10-fragment-pipeline.md#10142-lines)).

The kernel admits the two classes (`DRM_WILDCAT_CMD_PRIM_LINE_STRIP` 35,
`DRM_WILDCAT_CMD_PRIM_LINE_LOOP` 36, `DRM_WILDCAT_FEATURE2_LINE_STRIP_LOOP`) with the line list's
checks, 2..511 vertices, unlit and single-sampled.

The reference Mesa driver sends unlit `GL_POINTS`, `GL_LINES`, `GL_LINE_STRIP` and `GL_LINE_LOOP`
to the engine in object space, fogged ones included, through the fast or the general packer in draw
order: points up to 511 a packet, lines 510, strips 511 restarting on the previous packet's last
vertex; a loop that fits one packet under the loop header, a longer one as strips that close on the
first vertex. It keeps these on the draw module: lighting, texgen, two units, four-component texture
coordinates, user clip planes, multisampling, smooth points, sprites, per-vertex point sizes, stippled
strips and loops, stippled smooth lines, flat-shaded lines whose colour varies per vertex, and wide
points or lines (or smooth lines) in a viewport smaller than the framebuffer — the engine path
scissors at the viewport ([§9.5.4](#954-the-viewport)), where GL lets a wide point or line draw past
it. `WILDCAT_HWTL_POINTS_LINES=0` puts every point and line back on the draw module and
`WILDCAT_NATIVE_LINE_STRIPS=0` the strips and loops.

`drm-wildcat/tests/probe/glwclines.c` draws one scene both ways. The two paths are not bit-identical
by construction: for the full window the engine path's folded transform is exact, while the draw
module's path takes window y back to NDC through `1/768`, which can move a rasterization decision
that sits within an ulp of a tie. The probe therefore compares the native run with the draw module's
pixels under a budget (`1 + lit/5000` pixels more than 16 levels apart, `1 + lit/100` at all); measured,
13 or more of 15 regions are identical, a 1201-vertex strip of sub-pixel steps differs in at most one
pixel of 17265 and antialiased lines in at most four pixels, 12 levels apart, the count varying
between runs **[HW]**. Its fogged lines, strip and
points match GL's linear fog within one level at every sample. A frame of 4000 lines, five
1000-vertex strips and loops and 4000 points takes 4.6 ms (3.0 ms of CPU) on the engine against
39.3 ms on the draw module (`glwclines -b`).

---

## 9.10 The output functions and flat shading

### 9.10.1 The raster output function (registers 28, 29)

`{0x1c40e002, function, base}`, from `__TC3ValidateFunctions` **[VENDOR]**. Word 1 is the active
function and word 2 the *base* — the value the table alone would give; the two differ only while an
override is in force. The values, with the reference driver's names
(`drm-wildcat/wildcat_cougar_regs.h`):

| Value | Name | Selected by |
|---|---|---|
| `0xb4` | `WC_TC_RASTER_OUTPUT_FN` | the ordinary state: no multisampling, no point smoothing |
| `0xb5` | `_SMOOTH_POINT_FACE` | point smoothing with either polygon face `GL_POINT`, on the cull-class routine ([§9.8.6](#986-point-smoothing-under-a-point-face)) |
| `0xb6` | `_SMOOTH_POINTS` | point smoothing otherwise, i.e. `GL_POINTS` under `GL_POINT_SMOOTH` |
| `0xb7` / `0xb8` | `_MSAA` / `_MSAA_FLAT` | multisampling, smooth / `GL_FLAT` shade model |
| `0xb9` | `_MSAA_OFFSET` | word 1 while polygon offset is armed; word 2 keeps the table value |

The pair is **mandatory state and pinned**, not an optimisation. The reference kernel refuses a
`GL_POINTS` draw, and a triangle with a POINT polygon face, whose submission never carried it; it
then requires `0xb4` in both words for plain points, `0xb6` in both for smooth points, and **not**
`0xb6` under a POINT face (`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`). Under multisampling
both words must be equal and one of `0xb7` / `0xb8` / `0xb9`, paired with the matching clip-output
row ([§10.15.3](10-fragment-pipeline.md)); the polygon-offset override is
[§10.13](10-fragment-pipeline.md).

### 9.10.2 The clip output function (registers 30, 31)

`__TC3ClipOutputFunctionsTable` is `uchar[64]`, indexed as base 1, `| 4` when any unit is enabled,
`| 0x20` when unit 1 is enabled, `| 8` for GL_FLAT **[VENDOR]**:

| Index | Value | State |
|---:|---|---|
| 1 | `0x8f` | untextured, smooth |
| 5 | `0x91` | one unit, smooth |
| `0x25` | `0x96` | two units, smooth |
| 9 | `0x92` | untextured, flat |
| 13 | `0x93` | one unit, flat |
| `0x2d` | `0x97` | two units, flat |
| 7 | `0x94` | lit textured smooth **with the separate specular term** ([§9.14](#914-separate-specular-colour)) |

The word goes out as `{0x1c40f002, function, base}`, the same shape as the raster pair: word 1 is
the active function and word 2 the table row. The reference driver sends them equal except while
polygon offset is armed, where word 1 becomes `0x9b` and word 2 stays the base
([§10.13](10-fragment-pipeline.md)); point smoothing under a POINT polygon face replaces word 1
with `0x9c` / `0x9d` and multisampling with `0x9e` / `0x9f`
([§10.15.3](10-fragment-pipeline.md)) **[VENDOR]**. The reference kernel requires both words equal
for multisampling and for separate specular ([§9.14](#914-separate-specular-colour)).

Index 7 does not fall out of the three index terms above: it is `1 | 4` plus a further bit 2 that the
vendor sets for the separate specular term, and the reference driver takes the row as a literal
rather than as a formula **[VENDOR]**.

### 9.10.3 Why the flat rows are not the answer

**The flat clip-output rows only rewrite attributes when the primitive is actually CLIPPED.** On the
unclipped fast path the hardware interpolates whichever clip function is selected: selecting
`0x92`/`0x93`/`0x97` on an unclipped triangle whose corners carry different colours produces a
smooth triangle **[HW]**. The flat rows alone therefore do not produce GL_FLAT; the other half is the
Cougar's geometry-mode bit 0 ([§9.10.7](#9107-the-cougar-flat-bit)).

### 9.10.4 Provoking-vertex replication

The reference driver serves GL_FLAT by replicating the provoking vertex's colour (and, for a lit
draw whose colour is position-free, its normal) to all three corners in the **packer** — the host code that assembles each packed
vertex payload from the application's arrays. Smooth interpolation across a triangle whose corners
carry the same value yields that value, which is what GL_FLAT would have produced. The provoking
vertex per mode (`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wc_hwtl_provoking`):

```c
static unsigned
wc_hwtl_provoking(enum mesa_prim mode, unsigned tri, bool first)
{
   switch (mode) {
   case MESA_PRIM_TRIANGLE_STRIP:
      return first ? tri : tri + 2u;
   case MESA_PRIM_TRIANGLE_FAN:
      return first ? tri + 1u : tri + 2u;
   case MESA_PRIM_POLYGON:
      /* GL: a polygon's provoking vertex is its FIRST under either
       * convention */
      return 0u;
   case MESA_PRIM_QUADS:
      /* This screen reports GL_QUADS_FOLLOW_PROVOKING_VERTEX_CONVENTION
       * false (the cap is unset), so a quad's provoking vertex is its LAST
       * under either convention */
      return (tri >> 1) * 4u + 3u;
   case MESA_PRIM_QUAD_STRIP:
      return (tri >> 1) * 2u + 3u;
   default:				/* MESA_PRIM_TRIANGLES */
      return tri * 3u + (first ? 0u : 2u);
   }
}
```

Three rules are easy to get wrong: a **polygon**'s provoking vertex is its first under *either*
convention; a **quad**'s and a **quad strip**'s is its last under either convention, because the
screen leaves the quads-follow-provoking-vertex capability unset; and a quad or polygon drawn from
**sub-triangles** under a LINE or POINT mode is not a single primitive at all — its shared edges are
not the outline — so those keep the per-primitive **uniformity scan** instead: the packer compares
the deciding attribute of every corner of every sub-triangle (the colour, and for a lit draw the
normal), packs the draw natively when they are already equal, and hands the whole draw back to the
host when any of them varies.

### 9.10.5 The precondition for a lit draw

Replication is taken only under a three-part guard
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wildcat_hwtl_draw`):

```c
      if (!pos_eye && wildcat_vbuf_lighting_position_free(&wvr->cs) &&
          (fill_only || !split_prim)) {
         flat_replicate = true;
```

— the eye-space position form is not in force
([§9.12.5](#9125-anisotropic-modelviews-gl_normalize-and-the-eye-space-position-form)), the lit
colour is *position-free*, and the primitive is not a quad / quad strip / polygon drawn under a
non-FILL mode. Position-free means every light directional, no attenuation, no spot, the viewer at
infinity; otherwise the colour genuinely varies inside the primitive and replication would Gouraud
the position terms **[INFERRED]**:

```c
static bool
wildcat_vbuf_lighting_position_free(const struct wildcat_cs *cs)
{
   unsigned l;

   if (!cs->lighting.enabled)
      return true;
   if (cs->lighting.local_viewer)
      return false;
   for (l = 0; l < cs->lighting.count; l++)
      if (cs->lighting.lights[l].positional ||
          cs->lighting.lights[l].attenuated ||
          cs->lighting.lights[l].spot)
         return false;
   return true;
}
```

Position-dependent lighting takes the Cougar flat bit instead ([§9.10.7](#9107-the-cougar-flat-bit)).
Where the bit cannot serve — an unfilled face, or `WILDCAT_HW_FLAT=0` — it keeps the uniformity scan
and hands the draw to the host when the scan fails.

### 9.10.6 The engine clamps the vertex colour

GL clamps each vertex colour to [0,1] before interpolation (`GL_CLAMP_VERTEX_COLOR`, on by default).
The vendor never does that on the host. `__TCColor4f_RGB` copies the four float arguments
into the stream verbatim: plain moves into the current vertex, and again
after a `0x30004004` colour command **[VENDOR]**. The engine does the clamping.

`drm-wildcat/tests/probe/glwcclamp.c` measures where. It runs with the host clamp off
(`WILDCAT_COLOR_CLAMP=0`), and a stream dump shows the raw 2.0 and −1.0 words reaching the engine
**[HW]**. Each state draws one quad, left edge colour L to right edge colour R, and reads the
midpoint:

| Pair | Clamped per vertex | Clamped after interpolation | Measured |
|---|---|---|---|
| L = 2.0, R = 0.0 | 0.5 | 1.0 | 126 / 255 |
| L = −1.0, R = 1.0 | 0.5 | 0.0 | 128 / 255 |

So the engine clamps per vertex, as GL requires. That holds, byte-identically to the host-clamped
run, for these routines:

- `0x10`, untextured and with one 2D unit;
- `0x1a` and `0x1b` (culled);
- the textured fog output function;
- two units' per-attribute stream, `0x20` and `0x22`;
- user clip, `0x24`;
- the STR routine `0x20` with a 3D unit.

The reference Mesa driver keeps the host clamp only where nothing was measured:

- under multisampling;
- a non-FILL polygon mode;
- a native n-gon;
- texgen.

`WILDCAT_COLOR_CLAMP=1` restores the host clamp everywhere. Untextured fog was not measured, because
that state never reaches the engine natively today.

### 9.10.7 The Cougar flat bit

Geometry-mode bit 0 ([§8.6.1](08-command-stream.md)) is the vendor's GL_FLAT.
`__C3ValidateSystem` tests the shade-model dirty bit (`0x200`), reads the shade
model, ORs 1 into its geometry-mode word for `GL_FLAT` (`0x1d00`) and clears it otherwise, and
sends the word as the `0x61000001` record **[VENDOR]**. Its two companions are the flat
clip-output rows — `__TC3ValidateFunctions` adds 8 to the index
([§9.10.2](#9102-the-clip-output-function-registers-30-31)) — and, under multisampling, raster output
`0xb8` **[VENDOR]**.

What the bit does, measured with `drm-wildcat/tests/probe/glwcflat.c` **[HW]**:

- The Cougar colours every pixel of a triangle from the triangle's **last emitted corner** — corner 2
  of the three the stream sends — whatever GL primitive the triangle came from. Rotating the
  provoking vertex to corner 0 or 1 on purpose (`WILDCAT_HW_FLAT_CORNER`) reads, uniformly across the
  triangle, the colour of whichever vertex then sits at corner 2.
- Texture coordinates and fog still interpolate.
- A triangle clipped by the far plane keeps its provoking colour, also when the provoking vertex is
  the one clipped away: the flat clip rows carry it onto the vertices the clip makes.

The vendor's own display lists agree: under `GL_FLAT`, `__TCle_ExecuteBlock` sends a
sub-list that was stripified through `__TCHostProcessSubListRedress`, which replays every triangle in
its original corner order — a strip would have moved the last corner **[VENDOR]**.

So the packer rotates each emitted triangle so that its provoking vertex
([§9.10.4](#9104-provoking-vertex-replication)) comes last. A rotation keeps the winding. One split has
to change: the quad's `(0,1,2)` + `(0,2,3)` leaves the provoking vertex 3 out of the first half, so
under the bit a quad splits on its other diagonal
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wc_hwtl_flat_triangle`):

```c
   if (mode == MESA_PRIM_QUADS) {
      const unsigned q = (tri >> 1) * 4u;

      seq[0] = (tri & 1u) ? q + 1u : q;
      seq[1] = (tri & 1u) ? q + 2u : q + 1u;
      seq[2] = q + 3u;
   }
   for (at = 0; at < 3 && seq[at] != p; at++)
      ;
   if (at == 3 || at == corner)
      return;
   for (c = 0; c < 3; c++)
      r[(c + corner + 3u - at) % 3u] = seq[c];
```

The fast packer and native quads ([§9.9.6](#996-filled-quads-and-quad-strips)) keep their own corner
order and are not used under the bit.

**Which draws take it.** The bit serves what replication cannot: a lit colour that depends on the
vertex position — positional, attenuated or spot lights, a local viewer, the eye-space position form.
The engine lights every corner and the Cougar spreads the provoking one, which is GL_FLAT exactly;
under fog the fog factor still interpolates. Every other flat draw keeps replication. The bit is used
on filled faces only: under a LINE or POINT face the edges and points come from the engine, and which
colour the engine gives them under the bit is unmeasured. The kernel accepts bit 0 in the texture and
fragment frames (`DRM_WILDCAT_FEATURE_FLAT_SHADE`); `WILDCAT_HW_FLAT=0` turns the bit off and
`WILDCAT_HW_FLAT=2` takes every filled flat draw to it.

---

## 9.11 Lighting state

### 9.11.1 The light parameter block

`{0x10860000 | n, n words}` loads registers 192.. — 22 words per light, the count **rounded up to an
even number** with the padding light all zero (the Solaris library writes a zeroed *terminator*
light after the last active one, which is the same thing for one light) **[VENDOR]**. The reference
kernel accepts 1..32 lights, the vendor's maximum (`0x10860000 | 704`); `drm-wildcat/tests/wc3dlights.c`
reads every slot of a 32-light table and the sums up to 32 on the engine **[HW]**.

Per light, in register order **[VENDOR]** (`__TC3ValidateLightParameters`):

| Word | Directional light | Positional light |
|---:|---|---|
| 0..2 | the unit vector **towards** the light | the light position |
| 3 | `0.0` | `-1.0` (`0xbf800000`) — the marker |
| 4..6 | the matching **half vector** | the **negated** spot direction (`(0,0,1)` for the GL default) |
| 7 | spot exponent (`0` = none) | spot exponent |
| 8..10 | ambient RGB (raw light colour) | ambient RGB |
| 11 | `cos(spot cutoff)`; **`-2.0` (`0xc0000000`) = no spot** | same |
| 12..14 | diffuse RGB | diffuse RGB |
| 15 | pad, `0` | pad, `0` |
| 16..18 | specular RGB | specular RGB |
| 19..21 | constant / linear / quadratic attenuation; `1, 0, 0` when unattenuated | same |

The colours are the **raw GL light colours**: the engine forms the products with the material
registers itself. A host that only has folded light×material products (as a Gallium state tracker
does) can send the product as the light colour and leave the material at 1 — the engine multiplies
back to the same value **[INFERRED]**.

**The light table is object-space in every routine class.** Even the vendor's eye-space branch writes
its object-space vectors here; the modelview and normal-matrix registers serve the vertex and normal
side instead **[VENDOR]**.

### 9.11.2 Ambients

| Packet | Registers | Content |
|---|---|---|
| `{0x1c815003, r, g, b}` | 42..44 | `GL_LIGHT_MODEL_AMBIENT` |
| `{0x1c817003, r, g, b}` | 46..48 | the model ambient **plus the sum of the active lights' ambient colours**, raw, not multiplied by the material |

### 9.11.3 Register 27, the geometry lighting control

`{0x1c00d801, glc}` **[VENDOR]**:

| Bits | Meaning |
|---|---|
| `0` | the engine's own normalize |
| `1` | a multisample line-stipple term |
| `2` | `GL_LIGHT_MODEL_LOCAL_VIEWER` |
| `3` | set by `__TC3ValidateFunctions` on the `0xbd` vertex-output exception arm ([§9.13.4](#9134-the-vertex-output-function-register-45)) when unit 0's wrap S or wrap T is `GL_REPEAT`; while the bit is set the same validator emits register 51 as `0` instead of the texture-coordinate function |
| `[7:4]` | unit 0's texture wrap nibble, written by `__TC3ValidateTexturing`: bit 4 wrap S, bit 5 wrap T and bit 6 wrap R each `GL_REPEAT`, bit 7 "the unit-0 texture is 4D" |
| `8` | two-sided lighting |
| `9`, `10` | unknown — no vendor writer seen |
| `[16:11]` | the active light count — six bits: `__TC3ValidateLightParameters` writes it as `(glc & 0xfffe07ff) \| count << 11`, so 32 lights set bit 16 |

The register is composed by several validators in the vendor and therefore has to be composed *in
full* by a driver that writes it — the light count shares it with the texture wrap nibble. The
reference kernel accepts `glc & ~0x0001f9f5 == 0` and a light count ≤ 32, i.e. bits 0, 2, 4..8 and
11..16 only: bits 1, 3, 9 and 10 are refused, so the reference driver never composes them.

### 9.11.4 The material is a current attribute, not a register block

The material travels as *current-attribute* commands into the engine's own attribute file, one
command word plus payload each, the low nibble being the float count and the middle nibble selecting
the face — **2 front, 4 back, 6 both** **[VENDOR]** (`__TCMaterialCmds`):

| Attribute | Front | Back | Both | Floats |
|---|---|---|---|---:|
| ambient | `0x30005203` | `0x30005403` | `0x30005603` | 3 |
| diffuse | `0x30006204` | `0x30006404` | `0x30006604` | 4 |
| **specular** | `0x30007203` | `0x30007403` | `0x30007603` | 3 |
| **emission** | `0x30008203` | `0x30008403` | `0x30008603` | 3 |
| shininess | `0x30009201` | `0x30009401` | `0x30009601` | 1 |
| ambient-and-diffuse | `0x3000a204` | `0x3000a404` | `0x3000a604` | 4 |

The same command class carries the other current attributes: `0x30001003` normal (3 floats),
`0x30004004` colour, `0x30002004` / `0x3000f004` texture coordinates for units 0 and 1,
`0x30003001` edge flag, `0x30004801` colour index.

> **Id 7 is SPECULAR and id 8 is EMISSION**, in that order, and the order is worth stating loudly
> because the two are easy to swap: **`GL_SPECULAR` is `0x1202` and `GL_EMISSION` is `0x1600`**, so
> the enum ordering that produces the vendor's id table is the numeric one. It was settled on
> silicon by overriding the engine's material file one pair at a time **[HW]**: the id-7 value is
> scaled by the light's specular words and `(N·H)^shininess` and gated on `N·L`, while the id-8 value
> is added unscaled. Quote the enum values, never the names.

That attribute file is the block a render context saves and restores across a context switch; its
default image carries the GL default material, and the `0x30xxxxxx` commands update it live
**[VENDOR]**.

### 9.11.5 `GL_COLOR_MATERIAL`

One two-word control, `{0x51000000 | mask, 0}` **[VENDOR]** (`__TCColorMaterial`):

| Component | Mask |
|---|---|
| ambient | `0x01` |
| diffuse | `0x04` |
| ambient and diffuse | `0x05` |
| specular | `0x10` |
| emission | `0x40` |

shifted left one bit for the back face, or ORed with itself for `GL_FRONT_AND_BACK`. A tracked
component then comes from the vertex colour and its material register is ignored.

### 9.11.6 The Cougar lighting stage

A lit draw also needs a **fragment-side** record that the vendor emits only on its lighting-enabled
arm **[VENDOR]** (`__C3ValidateSystem`). It is a Cougar register load, so it travels inside the
PassThrough envelope of [§10.2.2](10-fragment-pipeline.md), behind a `Wait` and the routing word
that selects the target Cougar(s) — a bare Cougar load reaching Tomcat stalls the request FIFO
(`drm-wildcat/wildcat_3d_client.h`, `wc3c_emit_light_stage`):

```c
	wc3c_put(s, WC_CG_PACKET_HEADER(9));
	wc3c_put(s, WC_CG_ENVELOPE_OPEN_TOKEN);
	wc3c_put(s, WC_CG_ENVELOPE_OPEN);
	wc3c_put(s, WC_CG_WAIT);
	wc3c_put(s, wc3c_route_word(units));
	wc3c_put(s, 0x6d02000fu);
	wc3c_put(s, separate_specular ? 0x80000600u : 0x00000600u);
	wc3c_put(s, 0x00008281u);
	wc3c_put(s, 0x00000081u);
	wc3c_put(s, 0x00000000u);
	wc3c_put(s, WC_CG_PACKET_HEADER(2));
	wc3c_put(s, WC_CG_ENVELOPE_CLOSE);
	wc3c_put(s, WC_CG_ENVELOPE_CLOSE_TOKEN);
```

A lit draw that omits the stage is not accepted-and-correct: the vendor emits it on every
lighting-enabled arm, so a driver must too **[VENDOR]**. It is necessary but **not sufficient**, and
it is not the cure for a lit draw that comes out white: the measured cause of that failure was
sending the material specular under the *emission* id — see the enum note in
[§9.11.4](#9114-the-material-is-a-current-attribute-not-a-register-block) **[HW]**.

### 9.11.7 The whole lit state block, in producer order

The reference client emits the lighting block after everything that writes registers 27, 45, 50 and
58 (the texture and fragment blocks) and before the clip block
(`drm-wildcat/wildcat_3d_client.h`, `wc3c_emit_lighting_state`):

1. the Cougar lighting stage (above);
2. `{0x1c815003, model ambient}` and `{0x1c817003, scene ambient}`;
3. `{0x10860000 | n, n words}` — the light table;
4. the modelview and normal matrix (identities on the object-space path) — except that a **fogged**
   lit draw does not reload the modelview: the state block already loaded the real one, and it is
   the engine's fog distance ([§9.15.5](#9155-fog-beside-textures-two-units-and-lighting));
5. `{0x1c00d801, wrap | count << 11 | normalize | local viewer | two-sided}`;
6. `{0x1c019001, light function}` — [§9.13](#913-the-light-function-register-50);
7. `{0x1c016801, 0xbd}` untextured or `0xbf` textured — the vertex output function;
8. `{0x1c01d001, 0x1c}` untextured or `0x1d` textured or fogged — the packed-vertex selector;
9. the material control word and the current-attribute commands;
10. for a culled complex draw, the `0xc6` cull-function pair, **last**.

---

## 9.12 What the lighting routines compute

### 9.12.1 The equation, measured

With one directional light on routine `0x12` the engine computes **[HW]**

```
scene_ambient * material_ambient
  + (N·L) * light_diffuse * material_diffuse
  + material_specular * light_specular * (N·H)^shininess      (gated on N·L)
  + material_emission
```

matching GL's arithmetic to within one 8-bit level across facing, tilted, away, material-driven,
specular-only and emission-only geometries (`drm-wildcat/tests/probe/glwclight.c`, arms `facing`,
`tilted`, `away`, `material`, `specular`, `emission`).

### 9.12.2 One light per simple routine

**Routine `0x12` lights exactly one light.** A two-light table handed to it lit light 0 only —
mis-lit, not diverted **[HW]**. That is why the vendor's own table moves any active light count other
than one to the complex class, and why a driver must either follow it or refuse.

### 9.12.3 Object space or eye space is decided on the host

`__C3ValidateSystem` writes the deciding flag last **[VENDOR]**:

```c
if (!lighting_enabled) ef &= ~0x200000;                          /* OBJECT space */
else if ((!normalize_enabled || positional_light_mask == 0) && spot_light_mask == 0 &&
         attenuated_light_mask == 0 && LocalViewer == 0 && RGB && (ef & 0x7000) == 0) {
    flags = model_view_matrix->flags;
    if (normalize_enabled && (flags & 0x20)) ef &= ~0x200000;     /* OBJECT space */
    else if (flags & 4)                      ef &= ~0x200000;     /* OBJECT space */
    else                                     ef |= 0x200000;      /* eye space */
} else ef |= 0x200000;                                           /* eye space */
```

Bit `0x200000` **set** is the eye-space class; cleared is object space. In plain terms: with no
positional/spot/attenuated light, no local viewer, no normal-consuming texgen (`ef & 0x7000`), RGB
mode, and a modelview whose own classification flags say it is an ordinary transform (`flags & 4`,
or `flags & 0x20` under `GL_NORMALIZE` — what those two flag bits classify is not decoded here),
the vendor lights in **object space with host-transformed light vectors and no matrices at all**.
Anything else takes the eye-space class.

The Solaris library expresses the same rule as an **isotropy test** on the modelview
(`ogl_ifb_eval_light`) **[VENDOR]**, and its light-function selection is the cleanest statement of
the whole classification:

| State | Light function |
|---|---|
| unlit and unfogged | `0` |
| fog only | `0x88` |
| lit with no enabled light | `0x82` |
| one directional light, isotropic modelview, no `GL_NORMALIZE`, no local viewer | `0x81` |
| one directional light, anisotropic modelview or `GL_NORMALIZE` | `0x82` |
| positional | `0x83` |
| attenuated, spot, or local viewer | `0x85` |
| colour index | `0x87` |

### 9.12.4 Keeping the engine in object space (the isotropic trick)

Under an **isotropic** modelview (rotation + uniform scale + translation) a driver can keep the
engine's object-space arithmetic by transforming the lights on the host **[HW]**:

* a direction and its half vector: rotate by the modelview's 3x3 and renormalize;
* a position: `obj = MVᵀ·(eye − T) / s²`;
* the **linear and quadratic attenuation factors pre-scaled by `s` and `s²`**, because GL attenuates
  by the *eye* distance while the engine computes an object distance.

The reference reader implements exactly that (`mesa/.../wildcat_vbuf.c`,
`wildcat_vbuf_read_lighting`, the `light_to_object` branch), including the spot direction.

### 9.12.5 Anisotropic modelviews, `GL_NORMALIZE`, and the eye-space position form

The isotropic trick cannot work for an anisotropic modelview: `|IT·N|` varies per vertex, so no
constant rescale of the light restores it. What saves it is that the **packer can compute the
shader's own lighting normal exactly**, in float, and hand the engine a normal that already lives in
the light table's space. The reference driver has four modes
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `enum wc_lit_normal_mode`):

```c
enum wc_lit_normal_mode {
   WC_LIT_N_RAW = 0,
   WC_LIT_N_UNIT,		/* normalize the object normal (GL_NORMALIZE) */
   WC_LIT_N_XFORM,		/* inverse-transpose into eye space */
   WC_LIT_N_XFORM_UNIT,		/* ... and normalize (GL_NORMALIZE there) */
};
```

With `WC_LIT_N_XFORM*` the lights go out exactly as the host computed them (eye space), the engine's
matrix registers stay at identity and its own normalize stays **off**. `GL_RESCALE_NORMAL` is folded
into the matrix the packer applies. Measured against GL to within one 8-bit level on an anisotropic
modelview, with and without `GL_NORMALIZE` and `GL_RESCALE_NORMAL` **[HW]**
(`glwclight` arms `aniso`, `normalize`).

**Position-dependent lights under that form** need the eye *position* too. The packer hands the
engine `MV·P` and the engine's transform register becomes `hw · MV⁻¹`; light position, attenuation
distance, spot direction and normal then all live in one frame and **no matrix register is touched**
**[HW]** (`glwclight` arm `anisopos`). The local viewer joins the same route, because the engine puts
the viewer at the origin of whatever space it is handed — with eye-space positions that origin *is*
the eye **[HW]** (arm `anisolv`).

### 9.12.6 The eye-space routine class `0x14`/`0x15`/`0x1e`

Routines `0x14` / `0x15` (and `0x1e` / `0x1f` culled) are the vendor's single-directional **eye-space**
pair, selected with light function `0x82` and the real modelview and normal matrix. Measured:
routine `0x14` executes and lights one directional light from the table, matching the
facing-directional value once the lights are transformed into object space **[HW]**. That what it
adds over `0x12` is the normal-matrix-transformed normal is the reading of the vendor's state
selection, not a measurement — no arm varied the normal matrix **[INFERRED]**. The reference driver
does not use the class in production — the
host-side normal route of [§9.12.5](#9125-anisotropic-modelviews-gl_normalize-and-the-eye-space-position-form)
is exact and simpler. Beyond that, what distinguishes `0x14` from `0x12` inside the microcode is
unknown.

### 9.12.7 The engine's own normalize is coarse

Register 27 bit 0 is a table `rsqrt`: exact for unit normals and on powers of two, but about **14%
low at `|N| = 5`** **[HW]**. That is why `GL_NORMALIZE` is *not* served by it. The reference driver
arms the bit only as a guard beside the positional / attenuated / local-viewer forms, where a
`GL_NORMALIZE` its shader reader cannot see would otherwise mis-light, and turns it off whenever the
packer produces the final normal itself.

### 9.12.8 Spot, attenuation, two-sided

* **Spot**: the engine implements GL's spot equation exactly, including the exponent and the cone
  gate in both directions **[HW]**. The table carries the *negated* normalized spot direction in
  words 4..6, the exponent in word 7 and `cos(cutoff)` in word 11.
* **Attenuation**: live words 19..21 with light function `0x85`; measured exact against GL **[HW]**.
* **Two-sided**: register 27 bit 8, cull control `| 0x200` (the facing is computed with or without
  culling), the cull-class routine, and a **40-word** material form — the both-faces set followed by
  the back overrides with the nibble-4 ids **[HW]** (`glwclight` arm `twosided`).

**Two-sided lighting from folded products.** The engine forms light × material itself, with one light
table and a material per face ([§9.11.1](#9111-the-light-parameter-block)). A Gallium state tracker
hands over the *products* instead — `LIGHTPROD` front and back for every untracked term — and those
differ per face, so they cannot simply be sent as the light colours. Two factorizations recover a
table and two materials that multiply back to every product
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wildcat_vbuf_read_lighting`):

* **One light, the white-light form.** Light colours 1, the front products in the front material
  registers, the back products in the back ones, the per-face scene colours in the emission
  registers and the model ambient 0.
* **Several lights, the ratio.** Each product is `light × material`, so per term and channel the back
  and front products of every light stand in one ratio, `Mb / Mf`. The lights carry their front
  products, the front material register is 1 and the back one the ratio. In a channel where every
  front product is zero the lights carry the back products, with materials 0 and 1. Products that do
  not stand in one ratio cannot come from GL and are refused rather than approximated.

Either form serves positional, attenuated and spot lights: the attenuation and the spot factor scale
the light's terms, which the products carry already. Measured against GL's equation in `glwclight`'s
`twosided2` (two directional lights; per-channel light colours, per-face diffuse, ambient, specular
and shininess), `twosidedpos` (an attenuated positional spot light) and `twosidedpos2` (a positional
and a directional light): every arm within one level on both faces **[HW]**.
`WILDCAT_TWO_SIDED_LIGHTS=0` is the A/B.

**Two-sided lighting under `GL_COLOR_MATERIAL`.** Mesa loads the *raw* light colour for a term the
vertex colour tracks on a face and that face's product otherwise, so one term can arrive as both: raw
for the tracked face, a product for the other. The term then puts its raw colour in the light table;
each face that tracks it sets its bit in the colour-material mask
([§9.11.5](#9115-gl_color_material)), and a face that does not carries `product / raw light` as its
material register — one ratio for every light. A term no face tracks takes the ratio form above. The
model-ambient register multiplies each face's *ambient material register*, which is the true material
only when the ambient term carries raw light colours; when no face tracks ambient the register stays 0
and each face's emission carries its whole scene colour — Mesa's folded one, or
`emission + model ambient × material ambient` where the program builds it because the face tracks
another term. The model ambient sent beside a ratio-form ambient reads +20 levels on the tracked
face under `GL_DIFFUSE` **[HW]**. `glwclight`'s `twosidedcm` arm runs all twelve
combinations of `GL_FRONT` / `GL_BACK` / `GL_FRONT_AND_BACK` and `GL_AMBIENT_AND_DIFFUSE` /
`GL_DIFFUSE` / `GL_AMBIENT` / `GL_SPECULAR`, with two lights, per-face materials and emission:
every face within one level of GL **[HW]**. A tracked `GL_EMISSION` is refused by name: the
emission register would be the vertex colour, leaving nowhere for a ratio-form ambient's
`model ambient × material` to go.

### 9.12.9 What the reference driver still refuses by name

These are *host-side* refusals, not hardware limits, and each is stated as a message in
`wildcat_vbuf_read_lighting`:

* per-vertex `glMaterial` — a `glMaterial` call between `glVertex` calls becomes a per-vertex
  material attribute, and the engine reads its material from registers, so every vertex would light
  with the last one. Any vertex input outside position, normal, colour and texcoord is refused
  **[INFERRED]**;
* two-sided lighting with `GL_COLOR_MATERIAL` tracking `GL_EMISSION`
  ([§9.12.8](#9128-spot-attenuation-two-sided));
* a projective modelview under positional lighting;
* a position-dependent light in the eye-space position form whose `GL_NORMALIZE` state cannot be
  read exactly (see [§9.17.2](#9172-classifying-an-frsq)).

---

## 9.13 The light function (register 50)

### 9.13.1 The table

`{0x1c019001, function}` carries one byte out of `__TC3LightFunctionsTable` **[VENDOR]**, indexed by
a selector whose low nibble comes from the lighting validator and whose bit `0x10` is set by the
**fragment** validator when fog is on:

```
[0x00..0x09] = 00 80 82 81 82 85 83 85 85 87
[0x10..0x19] = 88 89 82 81 82 85 83 85 85 87      (the fog half)
[0x1c..0x2b] = 80 81 86 86 82 83 86 86 80 84 87 87 82 85 87 87
[0x2c..0x4b] = 90 91 96 96 92 93 96 96 90 94 97 97 92 95 97 97
               90 91 96 96 96 96 96 96 90 94 97 97 97 97 97 97
```

The rows a driver actually uses:

| Value | Meaning |
|---|---|
| `0x00` | unlit and unfogged |
| `0x81` | plain lighting (infinite lights) |
| `0x82` | lit with `GL_NORMALIZE`, or lit with no enabled light |
| `0x83` | a positional light |
| `0x85` | attenuated, spot, or local viewer |
| `0x88` | **fog only** |

The selector byte has exactly **three** writers — context init (`0xf`), the lighting validator (low
nibble 1..9) and the fragment validator (fog's `0x10` bit) **[VENDOR]**. The reachable selectors are
therefore `0x00`..`0x19` plus `0x1f`, which is the init nibble `0xf` with fog armed before any
lighting validation and reads `0x86`; `0x1a`..`0x1e` and everything from `0x20` up are unreachable
dead data.

### 9.13.2 The rule

**The simple routine `0x10` ignores register 50 and computes its fog coordinate itself. Every routine
above `0x10` takes fog through the light function.** A fogged complex draw without register 50 fogs
at a *constant* (measured at 0.76 × base at every distance) with the texel otherwise untouched
**[HW]**. Restated as a rule of thumb: *a constant fog factor is this register*.

**Without it, a fogged, culled draw hangs the engine.** On routines `0x1a`, `0x1b` and `0x22`, with
back-face culling enabled, a fogged stream that never loaded register 50 hangs the geometry engine
before the first triangle is rasterised. That holds untextured and with a 2D texture, and with or
without texcoord words. The same streams with `{0x1c019001, 0x88}` draw fogged and culled, and `0x1b`
with culling disabled draws without the register **[HW]**. Such a stream runs on whatever value an
earlier client left in the register ([§9.2.3](#923-what-is-sticky)); what in that value the cull
path depends on is not known. The reference kernel refuses a fogged primitive that did not send
register 50 on every routine except `0x10` (`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`):

```c
		if (validation->light_function_seen ?
		    (!lit && validation->light_function !=
			    (validation->fog ? 0x88u : 0u)) :
		    (validation->fog && exec_fn != WC_TC_EXEC_TRI))
			return -EINVAL;
```

`tests/probe/wc3dfogcull.c` checks both halves: routine `0x10` still fogs without the register, the
hanging stream is refused, and `0x1b` with the register draws fogged and culled, untextured and
textured. [Evidence](../findings/isa_rediscovery/fogcull_2026-11-20/README.md).

Conversely, register 50 does **not** gate the simple lit routine's lighting: `0x12` lit correctly with
the function set to `0` **[HW]**.

### 9.13.3 Deriving it instead of trusting it

Because a mismatched function word mis-lights silently rather than failing, the reference kernel
derives the expected value from the light **table** it just parsed and rejects anything else
(`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`):

```c
				u32 want_fn = (validation->lights_attenuated ||
					       validation->lights_spot ||
					       validation->lights_local_viewer) ?
					0x85u : validation->lights_positional ?
					0x83u : 0x81u;
				bool complex_form =
					validation->light_count != 1 ||
					want_fn != 0x81u ||
					validation->lights_two_sided;
```

and for an unlit draw it pins the register to follow fog exactly (`0x88` with, `0` without). A lit
draw keeps its lit value with fog on: the fog half of the table repeats the lit bytes — `[0x13]` is
`0x81`, `[0x16]` is `0x83`, `[0x15]`, `[0x17]` and `[0x18]` are `0x85` — so fog moves only the unlit
rows **[VENDOR]**.

### 9.13.4 The vertex output function (register 45)

The companion selector, proved in two Solaris builds with the RHEL3 Linux driver as the third witness
**[VENDOR]** (`drm-wildcat/wildcat_cougar_regs.h`):

```c
#define WC_TC_VERTEX_OUTPUT_FN(textured, lit_or_fog) \
	(0xbcu + 2u * (unsigned int)(textured) + (unsigned int)(lit_or_fog))
```

| State | Value |
|---|---|
| plain | `0xbc` |
| textured | `0xbe` |
| lit or fogged, untextured | `0xbd` |
| lit or fogged, textured | `0xbf` |

The RHEL3 Linux driver adds one exception arm that takes `0xbd` for a *lit textured* draw when all
four of these hold **[VENDOR]** (`__TC3ValidateFunctions`): no second unit (`ef & 0x200` clear),
`ef & 0x400` clear (what that enable-flag bit selects is unknown), texture-coordinate function
`0xa0`, and a light-function nibble above 5 (positional and above). Taking the arm also sets
register 27 bit 3 when unit 0 wraps `GL_REPEAT`, which makes the same validator emit register 51 as
`0` ([§9.11.3](#9113-register-27-the-geometry-lighting-control)). The Solaris libraries never take
the arm, and the reference driver applies the four-value rule unconditionally; the firmware accepts
both **[INFERRED]**.

---

## 9.14 Separate specular colour

`GL_SEPARATE_SPECULAR_COLOR` needs **four** words, two on each side of the chip, and the hardware
needs all four **[HW]**:

| Word | Where | Value |
|---|---|---|
| vertex mode bit | registers 22..26, `0x1080b005` | `\| 0x00100000` |
| clip output row | registers 30/31, `0x1c40f002` | `0x94` |
| Cougar geometry mode bit | `CG_GCR` (dword `0x2080`) | `\| 0x00040000` |
| lighting stage word D0 | `0x6d02000f` block | `0x80000600` instead of `0x00000600` |

Measured on a lit grey-textured quad with a white highlight, against GL's own `255/255/255`
**[HW]**:

| State | Result |
|---|---|
| none of the four | `64/64/64` — the specular folded in before the modulate and darkened |
| the stage word alone | `64/64/64` — unchanged |
| the Tomcat pair alone | `32/32/32` — the engine emits the specular separately and nobody adds it back |
| all four | `255/255/255` — the highlight on top of the texture |

Because two of the three intermediate states paint a *wrong picture* rather than failing, the
reference kernel takes the four together or none of them, and only inside the measured envelope: a
lit draw, one 2D unit, FILL faces, smooth shading, no fog, no multisampling, no user clipping, not
two-sided.

The vendor's own condition for the pair is "separate specular **with a texture**"; the untextured
case emits neither **[VENDOR]**.

**Only the lit engine path carries the second colour.** A draw with the separate-specular program
that the engine path declines — two-sided lighting with several lights, for instance — cannot go to
a host-transformed stream, whose vertex carries one colour: the specular term is simply lost
(measured `64/64/64` for GL's `255/255/255`). The reference client renders such a draw in software
instead and counts it as a second-colour divert **[HW]** (`drm-wildcat/tests/probe/glwclight.c`,
arm `sepspec2s`).

---

## 9.15 Fog

### 9.15.1 Two producers

Fog is emitted by two validators, which is why the registers and the input look unrelated
**[VENDOR]**:

**Fragment side** (`__CGValidateFragmentRegisters`):

| Emission | Words |
|---|---|
| fog colour | `{0x63000004, packed}` — `CG_FOGCTRL`, dword `0x20b2` |
| the ramp | `{0x68000000, 32 words}` |
| the enable | `CG_GCR` (dword `0x2080`) `\|= 0x00080000` |

The colour goes through the shared packed-colour routine of
[§10.8.3](10-fragment-pipeline.md) — red in bits `[7:0]`, green `[15:8]`, blue `[23:16]`, each
`round(c * 255.0 + 0.5)` clamped — with the alpha byte forced to zero by the producer's closing
`& 0xffffff`. In colour-index mode it is instead `round(index) & 0xff | 0x80000000` — bit 31 marks
the index form.

**Geometry side** (`__TC3ValidateFragment`):

```
{0x1c41a002, fog_scale,  fog_derived_bias}     registers 52, 53
{0x1c41b002, fog_offset, fog_bias}            registers 54, 55
light_function_selector |= 0x10                  (0x88 through register 50)
```

**The scale and bias are computed in the first and emitted by the second.** With `GL_FOG_OFFSET_SGIX`
not exposed the offset is zero and the derived bias collapses to the bias.

The vertex mode gains `WC_TC_VERTEX_MODE_FOG` (`0x00400000`) from the same fog-enabled flag **[VENDOR]**.

### 9.15.2 The coordinate and the ramp

**The fog coordinate is 16.16 fixed point over the ramp's domain.** Every mode's scale maps its
domain onto `[0, 65536]` **[VENDOR]**:

| Mode | Table | Scale | Bias |
|---|---|---|---|
| `GL_LINEAR` | `__CGFogTableLinear` | `65536/(end − start)`, clamped to ≤ 65536 (and 65536 outright when `end == start`) | `−(scale * start)` |
| `GL_EXP` | `__CGFogTableExp` | `10922.667 * density` (= `65536/6`) | `0` |
| `GL_EXP2` | `__CGFogTableExp2` | `26214.4 * density` (= `65536/2.5`) | `0` |

The linear case in the reference client (`drm-wildcat/wildcat_3d_client.h`, `wc3c_fog_scale_bias`):

```c
	case WC3C_FOG_LINEAR:
		if (end == start) {
			s = 65536.0f;
		} else {
			s = 65536.0f * (1.0f / (end - start));
			if (!(s <= 65536.0f))
				s = 65536.0f;
		}
		*scale = s;
		*bias = -(s * start);
```

The ramp itself — the entry format `level | (level_n − level_{n+1}) << 16`, the invariant that
proves it, the `0x68` transport and the kernel's check on every submitted ramp — is
[§10.19](10-fragment-pipeline.md). What belongs on the geometry side is the **domain**: the 32
entries sample the fog function uniformly across it, and the two exponential scales say what it is —
EXP spans `density·z ∈ [0, 6]` and EXP2 spans `[0, 2.5]`, which is exactly where the constants in
the table above come from **[VENDOR]**.

The linear table is exactly `1023 − 32i`, i.e. the identity ramp for a coordinate already normalized
by `65536/(end − start)`.

**All three modes run on the engine** **[HW]**. A Gallium client reads the mode from the fragment
program's fog factor, which st/mesa lowers against one parameter vector — `.x`, `.y` the linear
pair, `.z = density/ln 2`, `.w = density/√(ln 2)`:

| Mode | Factor in the lowered program | Engine scale |
|---|---|---|
| `GL_LINEAR` | `MAD_SAT f, \|fogc\|, P.x, P.y` | `65536/(end − start)`, bias `−scale·start` |
| `GL_EXP` | `MUL f, \|fogc\|, P.z` then `EX2_SAT f, −f` | `10922.667 · ln 2 · P.z`, bias 0 |
| `GL_EXP2` | `MUL f, \|fogc\|, P.w`, `MUL f, f, f`, then `EX2 f, −f` | `26214.4 · √(ln 2) · P.w`, bias 0 |

The rest of the program — texture, modulate, two units, the final blend — is the same in all three,
and each mode loads its own vendor ramp. Measured within one 8-bit level of GL's curve at eight eye
distances, untextured, textured, lit and with two units (`drm-wildcat/tests/probe/glwcfog.c`, arms
`exp`, `exp2`, `texexp2`, `litexp`, `twounitexp2`).

### 9.15.3 Eye space, and why the modelview is required

**The engine fogs in EYE space** and needs the modelview separately to get there
([§9.5.2](#952-the-modelview-entry)). With the modelview sent and the vendor's unmodified scale and
bias, the fog curve is correct at every distance to within one 8-bit level **[HW]**
(`drm-wildcat/tests/probe/glwcfog.c`, which uses a *perspective* projection and a fog range
deliberately different from the depth range so that a coordinate normalized to the wrong interval
cannot accidentally agree).

Do not fit the scale constant against an orthographic test. The vendor's constants above are
correct once the modelview is in the stream, and a missing modelview is indistinguishable from a
wrong constant on geometry whose eye z and NDC z agree up to a scale.

### 9.15.4 The silicon evaluates fog per vertex

**The engine computes its eye-space fog distance PER VERTEX** (spec-legal), which is visible on a
primitive that straddles the eye plane: per-vertex `|Ze|` over-fogs it, because `|Ze|` interpolated is
not `|interpolated Ze|` **[HW]**. The reference stack's fixed-function pipeline was changed to match:
the vertex program carries the **signed** eye z and the fragment program takes the absolute value per
fragment (`mesa/src/mesa/main/ffvertex_prog.c`, `build_fog()` — a change outside the Gallium driver
directory):

```c
   case FDM_EYE_PLANE_ABS: /* Z = abs(Ze) */
      fog = get_eye_position_z(p);
      if (!p->state->fog_signed_distance)
         fog = nir_fabs(p->b, fog);
      break;
```

paired with `abs_fog_coord` in the fragment lowering
(`mesa/src/mesa/state_tracker/st_nir_lower_fog.c`). A primitive that must agree with a per-fragment
reference across the eye plane has no engine-side answer other than keeping it on the host.

### 9.15.5 Fog beside textures, two units and lighting

* Fog with **one** texture of any target needs the unfogged textured stream plus the untextured-fog
  words, vertex output `0xbf`, and **register 50 = `0x88`** — one register the 2D path never needed,
  because the 2D path runs the simple routine **[HW]**.
* Fog with **two** units needs nothing else. The vendor rewrites the vertex-mode target field to
  `0x70000` for exactly that state, and the rewrite was measured to **change nothing**: target
  `0x60000 | 0x20` and `0x70000 | 0x20` draw identically with the two-plus-two coordinate layout
  **[HW]**. The one thing a fogged two-unit draw needs is the light function; without it the draw
  fogs at a constant and leaves the texel untouched.

The reference kernel therefore requires, for a two-unit fogged primitive, that the light function was
**sent** and is `0x88` (`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`):

```c
		if (validation->fog && validation->texture_units == 2 &&
		    (!validation->light_function_seen || lit))
			return -EINVAL;
```

**Fog beside lighting** is the lit stream plus the fog words, with three rules **[VENDOR]** + **[HW]**:

* **The light function stays the lit value** (`0x81`, `0x83` or `0x85`); the fog half of the table
  repeats the lit bytes ([§9.13.3](#9133-deriving-it-instead-of-trusting-it)). Fog still arms through
  registers 52..55, the fog vertex-mode bit and the fragment block's ramp and enable.
* **The modelview register holds the real modelview.** `__TC3ValidateGeometry` writes it whenever
  fog is on, in every lighting class, so the lit block must not overwrite it with the identity it
  loads for unfogged object-space lighting
  ([§9.11.7](#9117-the-whole-lit-state-block-in-producer-order)). Overwriting it fogs every pixel as
  if it sat at eye distance zero: an unfogged picture at every distance, measured.
* **The routine rows follow mask bit `0x04`, texture *or* fog.** An untextured fogged lit draw runs
  the textured lit routine `0x13` (`0x1d` culled) and takes packed selector `0x1d`, exactly as an
  untextured unlit fogged draw takes `0x1b`. The complex class (`0x20` / `0x22`) does not move.

Lighting that depends on the vertex position — a positional, attenuated or spot light, or the local
viewer — is sent through the eye-space position form
([§9.12.5](#9125-anisotropic-modelviews-gl_normalize-and-the-eye-space-position-form)) whenever fog is
on, even under an isotropic modelview. The engine is then handed eye-space vertices, its transform
is the projection, and its modelview register is the **identity**, so the fog distance
`(modelview · vertex).z` is the eye z and every lighting term lives in that one frame however the
routine reads its matrix registers. A directional light keeps the object-space form beside the real
modelview, which the vendor also does.

Measured by `drm-wildcat/tests/probe/glwcfog.c`'s lit arms against GL's arithmetic **[HW]**: one
directional light untextured, textured over RGBA and over RGB, culled, under a rotated modelview,
two lights on the complex routine, and a positional light through the eye-space form, all native
and within the probe's tolerance at all eight distances.

### 9.15.6 What fog cannot do

* **`GL_EXT_fog_coord`** — an application-supplied fog coordinate — is not implemented by any vendor
  host (the entry point is a no-op stub) and the Tomcat vertex packet has no fog field **[VENDOR]**.
  Fog is always derived from eye distance.
* **`GL_FOG_FUNC_SGIS`** exists in the vendor's table selection, but its endpoints go through a
  float-to-int conversion so fractional endpoints truncate; whether that is intent or a mistyped
  field is unresolved, and the mode is not implemented here.
* The **raster-position** fog path (`glRasterPos`/`glDrawPixels`) uses a separate multiplier constant
  `18.0` whose fixed-point format is not derived **[VENDOR]**.

---

## 9.16 Texture-coordinate generation

### 9.16.1 Register 51 selects the machinery

`{0x1c019801, code}` **[VENDOR]** (`__TC3ValidateTexturing`):

| State | Register 51 |
|---|---|
| no unit enabled | `0` |
| unit 1 enabled (two units) | `0xa6` — one selector for every two-unit state; it consults each unit's codes and planes (registers 110..129, 146..165), so either unit may generate ([§9.16.8](#9168-texgen-beside-a-second-unit)) |
| one unit, nothing generated, identity texture matrix | `0xa0` |
| one unit, nothing generated, a texture matrix | `0xa1` |
| S and T generated, same mode, identity matrix: object-linear / eye-linear / sphere / normal-or-reflection | `0xa2` / `0xa3` / `0xa4` / `0xa5` |
| anything else | `0xa5` — the general form that consults registers 110..113 |

The `0xa0` / `0xa1` arm additionally requires **register 27 bit 7 clear** — the wrap nibble's "unit 0
is a 4D texture" bit ([§9.11.3](#9113-register-27-the-geometry-lighting-control)); with it set the
vendor falls to the general form `0xa5` **[VENDOR]**.

### 9.16.2 The per-coordinate function codes

`{0x10837004, S, T, R, Q}` into registers 110..113 (and `{0x10849004, …}` into 146..149 for unit 1)
**[VENDOR]**:

| Code | Mode |
|---|---|
| `0xa8` | off — take this coordinate from the vertex |
| `0xa9` | `GL_OBJECT_LINEAR` |
| `0xaa` | `GL_EYE_LINEAR` |
| `0xab` | `GL_SPHERE_MAP` |
| `0xac` | `GL_NORMAL_MAP` |
| `0xad` | `GL_REFLECTION_MAP` |

GL itself refuses sphere generation on R and refuses all three non-linear modes on Q, so those rows
cannot be produced by a conforming client **[VENDOR]**. The reference kernel encodes that rule, takes
`0xa9` on any coordinate (GL allows linear generation on Q), and refuses `0xaa`: the reference client
folds the modelview into an eye plane and sends it as an object plane
([§9.16.3](#9163-planes-and-matrices)) (`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`):

```c
			for (i = 0; i < 4; i++) {
				u32 w = wc_cmd_word(cmd, off + codes + i);

				if (w == WC_TC_TEXGEN_OFF)
					continue;
				live = true;
				if (w == WC_TC_TEXGEN_OBJECT_LINEAR) {
					linear_end = i + 1;
					continue;
				}
				if (i == 3)
					return -EINVAL;
				if (w != WC_TC_TEXGEN_NORMAL_MAP &&
				    w != WC_TC_TEXGEN_REFLECTION_MAP &&
				    !(w == WC_TC_TEXGEN_SPHERE_MAP && i < 2))
					return -EINVAL;
			}
			if (planes != 4u * linear_end)
				return -EINVAL;
```

**These registers have no enable bit.** An off transition must restore the all-`0xa8` codes
explicitly, even though register 51 returning to `0xa0` makes them inert.

### 9.16.3 Planes and matrices

The **linear** modes take their planes from registers 114..129 (unit 1: 150..165) with the header
`0x10839000 | 4 * (highest linear coordinate + 1)` — the object plane for `GL_OBJECT_LINEAR`, and for
`GL_EYE_LINEAR` a plane the host has *already* multiplied by the inverse modelview at
`glTexGen` time. The non-linear modes send no planes at all: the vendor's own plane count is zero
**[VENDOR]**.

The texture matrix lives at registers 94..109 (unit 1: 130..145), loaded by `0x1d02f010` /
`0x1d041010` and transposed into the frame like the MVP.

The vendor's order within one unit is the matrix, the planes (when a coordinate is linear), then the
codes **[VENDOR]** (`__TC3ValidateTexturing`). A non-identity matrix sets vertex-state mask
bit `0x80` exactly as texgen does (`(ef & 0x300) && (ef & 0x80600)`, [§9.3.3](#933-the-execution-word-and-the-per-class-slots)),
so a live matrix is complex-class state on its own.

A one-unit, non-texgen stream needs **neither** block: a hardware bisect showed a textured quad
samples every texel correctly without them under texcoord function `0xa0` **[HW]**. Two units make
both units' matrix and code blocks unconditional in the vendor producer, and selector `0xa6` is
covered by no bisect, so a two-unit stream follows the vendor rather than the bisect.

The reference stack drives both from the affine map it reads out of the vertex program, where the
eye-linear modelview and any texture matrix are already folded in **[HW]**
(`drm-wildcat/tests/probe/glwctexgen.c`, arms `objrot`, `eyemove`, `texmatrot`: a 9×9 pixel grid over an
8×8 texture with a colour per texel, every read pixel equal to GL's arithmetic at three matrix angles):

* **S and T from the position alone** — object- or eye-linear generation, any matrix: codes `0xa9`,
  `0xa9`, `0xa8`, `0xa8`; the map's S and T rows as the planes, the constant term added to the w column
  (every position has w = 1); the identity matrix; register 51 `0xa2`;
* **from the vertex texcoord alone** — a texture matrix on `glTexCoord`: codes all `0xa8`, the map as the
  live matrix with its constant term in the q column (the layout's r is 0 and its q 1); register 51
  `0xa1`.

Both ride the texgen class below with the normal words unread, one 2D unit, unlit, unfogged, FILL, no
user clipping or multisampling; a map that mixes the two inputs stays on the host.
`WILDCAT_TEXGEN_LINEAR=0` and `WILDCAT_TEX_MATRIX=0` keep each on the host's per-vertex multiply, which
draws a 64×64-quad mesh 16–26% (planes) and 5–9% (matrix) slower.

### 9.16.4 What each mode consumes

`__TC3ValidateGeometry` arms the two matrix blocks from the per-coordinate texgen *enable* mask,
not from the mode: the **modelview** whenever a unit is enabled and texgen is on for any of S/T/R/Q
(`ef & 0xf000`), the **normal matrix** whenever it is on for S/T/R (`ef & 0x7000`) **[VENDOR]**.
Which of the two a given mode then reads is the measured statement in
[§9.16.5](#9165-measured-semantics):

| Mode | Consumes |
|---|---|
| `GL_OBJECT_LINEAR` | the object plane rows only |
| `GL_EYE_LINEAR` | the **modelview** (registers 68..83) |
| `GL_SPHERE_MAP`, `GL_NORMAL_MAP`, `GL_REFLECTION_MAP` | the vertex **normal**, the **normal matrix** (registers 84..92) **and** the **modelview** — the engine's per-vertex eye vector is `MV · position` |

Send both matrices for any texgen draw. The reference kernel refuses a texgen primitive that carries
neither (`drm-wildcat/wildcat_main.c`, `wc_check_cmd_entry`: `!validation->modelview ||
!validation->normal_matrix` → `-EINVAL`).

And one unit with *any* texgen sets vertex-state mask bit `0x80`, so a texgen draw runs the **complex
class** — routine `0x20`, `0x22` culled (culling only through the register-38/39 discard pair), packed
selector `0x21` — whatever the texture target **[HW]**. Its vertices therefore ride the
`STR3 + colour + normal + XYZ3` layout with dummies in the generated slots, accepted **unlit**.

### 9.16.5 Measured semantics

Three facts worth not re-deriving **[HW]** (`drm-wildcat/tests/probe/glwctexgen.c`):

1. **The engine does not normalize the normal internally.** With `|N| = 3` and no `GL_NORMALIZE` it
   implements GL's raw non-unit arithmetic exactly, so the arm pins that semantic.
2. **The reflection/sphere code does consume the modelview register block** for its per-vertex eye
   vector: moving the eye distance from the vertices into the modelview reflects the same way.
3. **The scrambled normal-matrix word order is real** ([§9.5.3](#953-the-normal-matrix-and-its-word-order)):
   a rotated-modelview normal-map arm reads the colour the vendor order predicts.

The generation itself is GL's:

```
n'        = IT * n                    (times the rescale factor when present)
u         = normalize(eye position)
r         = u - 2 (n'·u) n'
sphere.st = r.st / (2 |r + (0,0,1)|) + 1/2
```

### 9.16.6 Lighting beside texgen

A lit draw whose texgen consumes the normal runs in the vendor's **eye-space** lighting class
**[VENDOR]**: `__C3ValidateSystem` sets enable-flags bit `0x200000` whenever a texgen
coordinate consumes the normal (`ef & 0x7000`), so `__TC3ValidateLighting` picks light
function nibble 4, `__TC3LightFunctionsTable[4]` = **`0x82`**; `__TC3ValidateGeometry`
loads the real modelview and normal matrix, and `__TC3ValidateLightParameters` fills the
light table with the eye-space light vectors.

The stream a lit texgen draw needs **[HW]** (`drm-wildcat/tests/probe/glwctexgen.c`, arm
`litsphere`: one directional light beside a 2D sphere map, N·L 0.577 and 0.808 through colour
material, both exact):

* the **complex routine** `0x20` (`0x22` culled) even with one light — texgen sets vertex-state mask
  bit `0x80`. The one-light routine `0x13` beside live texgen codes is refused by the reference
  kernel;
* the lit packed selector `0x1d` ([§9.3.3](#933-the-execution-word-and-the-per-class-slots));
* light function `0x82` with the lights in eye space, the **raw** normal and the **real** normal
  matrix (the one the texgen block loads) — or, measured equal, `0x81` with eye-space lights, the
  host's eye-space normal and an identity normal matrix;
* the real modelview in the transform block's second matrix, which is the engine's eye vector for
  texgen; the lit block must not reload the identity after it.

The reference stack takes directional lights with an infinite viewer, one 2D unit, unfogged, FILL
faces; positional, attenuated, spot and local-viewer lights, `GL_NORMALIZE` and a cube target keep the
draw module. `WILDCAT_LIT_TEXGEN` picks the form: 2 (`0x82`, default), 1 (`0x81`), 0 (off).

---

### 9.16.7 Fog, multisampling and clipping beside texgen

Texgen and a live texture matrix set the complex bit `0x80` of the vertex-state mask; what else the
state sets decides the routine through `__TC3VertexFunctionTable` **[VENDOR]**: `0x80..0x87`
→ `0x20`, `0x88..0xbf` (culling or differing faces) → `0x22`, `0xc0..0xff` (the multisample bit `0x40`
beside it) → `0x21`. Fog changes only the "texture or fog" bit, which the complex rows ignore. A user
clip plane overrides every class with routine `0x24` and hands the displaced routines to it through
register 41, whatever they are.

**Fog** beside unlit texgen needs nothing new on the engine **[HW]**
(`drm-wildcat/tests/probe/glwctexgen.c`, arms `fogsphere` and `fogobjrot`, both exact): the complex
routine fogs through register 50, `0x88`, as it does for a 3D/cube target; the fog frame's modelview is
the transform block's second matrix, the same matrix the non-linear codes' eye vector reads; and the
fog block re-emits the packed-vertex selector at `0x21`, not the 2D row `0x1b`. With fog the second
matrix is the real modelview, and object-linear generation is unchanged by it — code `0xa9` does not
read the modelview. The reference stack takes the pair unlit (`DRM_WILDCAT_FEATURE2_TEXGEN_FOG`).

**Multisampling** beside unlit texgen runs routine `0x21`, which is also the packed-vertex selector —
the values a 3D/cube target takes under multisampling, culled or not — with the multisample raster and
clip output functions as for any other multisampled draw **[HW]**
(`drm-wildcat/tests/probe/glwcmsaa.c`, texgen phase: object-linear quadrants, a normal map and a
texgen triangle whose edges resolve, all exact under 4×; `DRM_WILDCAT_FEATURE2_TEXGEN_MSAA`).

**User clip planes** beside unlit texgen run routine `0x24` with texgen's own routines displaced
through register 41 — `0x20` for points and lines, `0x20`/`0x22` for triangles **[HW]**
(`drm-wildcat/tests/probe/glwcclip.c`, arm `texgen`: object-linear planes and a normal map behind one
plane, the eye-space cut and both texels exact; `DRM_WILDCAT_FEATURE2_TEXGEN_CLIP`).

**User clip planes beside multisampling** wedge the engine. Sent exactly as the vendor composes them —
the planes, mode `0xe4`, the multisample selector and output functions, and the multisample routine
`0x1a` as every displaced id — the first clipped draw under 4× never finished: the render-finish drain
timed out with the Cougar not idle **[HW]**. The reference stack keeps that pair on the host's clipper,
in every state.

### 9.16.8 Texgen beside a second unit

Register 51 stays `0xa6` whatever a two-unit draw generates; the vendor has no two-unit texgen
sub-case and simply sends each unit's codes and planes in its own registers **[VENDOR]**
(`__TC3ValidateTexturing`). The vertex routine is the two-unit one (`0x20`, `0x22` culled) — the
two-unit mask bit already selects the complex class. The per-attribute vertex opens with the normal
([§8.11](08-command-stream.md#811-the-per-attribute-vertex-stream)).

Measured **[HW]** (`drm-wildcat/tests/probe/glwctexgen.c`, arms `twoobj1`, `twoobj0`, `twosphere` and
`twocull`). Unit 0 is a red/green/blue/white texture, unit 1 a grey/white one, and both MODULATE:

- object-linear generation on unit 1 beside a per-vertex unit 0, and on unit 0 beside a per-vertex
  unit 1: every quadrant is unit 0's texel times the generated unit 1 texel, exact;
- a sphere map on unit 1 beside a per-vertex unit 0: the generated (1,1) texel halves every quadrant;
- the same under back-face culling: the clockwise quad leaves nothing, the counter-clockwise one is
  exact;
- all of it as triangle lists and as native quads under the quads' header.

The engine replaces the generated unit's coordinate words: the client sends zeros there, and zeros
would have sampled unit 1's white texel. The reference stack takes the pair unlit, unfogged, without
user clipping or multisampling, and with identity texture matrices (a two-unit texture matrix is folded
into the coordinates); the other combinations are unmeasured (`DRM_WILDCAT_FEATURE2_TWO_UNIT_TEXGEN`).

## 9.17 Feeding the engine from OpenGL

The reference stack's client is a Gallium driver under a state tracker that has already compiled
fixed-function state into a vertex program. Nothing hands it a modelview, a light or a texgen mode as
state — so it **reads them back out of the program**, and the mechanism is worth describing because
any driver on a modern GL stack faces the same problem.

### 9.17.1 Reading the state back

| What | Read from | Where |
|---|---|---|
| the combined transform | the four-instruction `MUL`/`MAD` chain that computes the clip position | `wc_hwtl_recognise` |
| the **modelview** for fog | the four-instruction fog chain, whose constants *are* the modelview's columns | `wc_hwtl_fog_step`, `wildcat_vbuf_fog_modelview` |
| the modelview beside **lighting** | a lit program has no separate fog chain to read; its fog distance comes from the eye position, whose four `STATE_MODELVIEW_MATRIX_TRANSPOSE` rows the semantics record holds | `wildcat_vbuf_fog_modelview` |
| lights, materials, ambients, the inverse-transpose rows | the program's state-parameter slots | `wc_vs_semantics_capture`, `wildcat_vbuf_read_lighting` |
| texgen mode per coordinate | the shape of the generated store, matched instruction by instruction | `wc_vs_texgen_capture` |

The fog chain is the clearest example of a reader that *names* a matrix rather than guessing it:

```
MUL TEMP[t].x, IN[m].xxxx, CONST[0][b].z***
MAD TEMP[t].x, IN[m].yxxx, CONST[0][b+1].z***, TEMP[t].x***
MAD TEMP[t].x, IN[m].zxxx, CONST[0][b+2].z***, TEMP[t].x***
MAD OUT[f].x,  IN[m].wxxx, CONST[0][b+3].z***, TEMP[t].x***
```

i.e. `fog = row 2 of CONST[0][b..b+3] · vertex` = the signed eye z. Only the z component is read
because only row 2 produces eye z — but the whole matrix sits in the buffer at `b..b+3`, and the
engine needs the whole matrix. The cross-check that `b..b+3` is a *second, different* matrix is that
the transform chain in the same program sits at `b+4..b+7` and is byte-identical to the MVP an
unfogged program carries.

A recognized non-linear texgen program is additionally **verified numerically** per constant buffer
against GL's own arithmetic on probe vertices before it is trusted (`wc_hwtl_texgen_verify`); the
sphere and reflection shapes divide by `|eye|`, which is zero on an all-zero probe vertex, so the
generated slot is exempt from the probe's finite check **[INFERRED]**.

### 9.17.2 Classifying an `frsq`

An inverse square root in the vertex program is **not by itself `GL_NORMALIZE`**: a positional,
attenuated or local-viewer shape normalizes its light or eye vector too. Each one is therefore
classified — a wrap on the normal, or a light vector rooted at an `fadd`/`fsub` — and an unclassified
one makes the reading "not known", which the position-dependent path refuses on **[INFERRED]**
(`wc_vs_normal_wrap_capture`).

### 9.17.3 Where each GL feature runs

| GL state | Engine | Host | Note |
|---|---|---|---|
| lights, 1..32 | ✔ | | complex class above one light; GL exposes Mesa's `MAX_LIGHTS` — 8 in the tree, 32 in the package build (`debian/patches/xvr-max-lights-32.patch`) |
| positional / attenuated / spot | ✔ | | function `0x83` / `0x85` |
| local viewer | ✔ | | eye-space position form, or a translation-free modelview |
| two-sided lighting | ✔ | | any lights and colour material, factorized per face ([§9.12.8](#9128-spot-attenuation-two-sided)); not a tracked `GL_EMISSION` |
| `GL_NORMALIZE`, `GL_RESCALE_NORMAL` | ✔ | normal computed by the packer | engine normalize stays off |
| anisotropic modelview | ✔ | normal transformed by the packer | |
| `GL_FLAT` with lighting | ✔ | provoking-vertex replication | position-free lights by replication, position-dependent by the Cougar bit ([§9.10.7](#9107-the-cougar-flat-bit)) |
| per-vertex `glMaterial` | | ✔ | the engine's material is a register |
| lighting + texgen | ✔ | | directional lights, light function `0x82`, [§9.16.6](#9166-lighting-beside-texgen) |
| sphere / normal / reflection texgen | ✔ | | |
| object-/eye-linear texgen | | ✔ (an affine map) | expressible on the engine, unexercised |
| `GL_LINEAR` fog | ✔ | | |
| fog beside lighting | ✔ | | lit rows by texture-or-fog; position-dependent lights through the eye-space form |
| `GL_EXP`, `GL_EXP2` fog | ✔ | | the vendor's exponential ramps; mode read from the fog factor's tail |
| user clip planes | ✔ | | triangles only |
| polygon mode LINE/POINT | ✔ | | triangles only |
| quads / quad strips / GL_POLYGON | ✔ | | one packet each |
| points, lines, line strips and loops | ✔ | lit, clipped, multisampled, smooth points, sprites | [§9.9.8](#998-points-and-lines) |

### 9.17.4 Same-build A/B switches

Every geometry feature in this chapter can be turned off without rebuilding, which is what makes a
"did the hardware or the host draw this?" question answerable
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, except `WILDCAT_DUMP_STREAM`, which is read in
`wildcat_cs.c`):

`WILDCAT_HWTL`, `WILDCAT_HWTL_READ`, `WILDCAT_LIGHTING`, `WILDCAT_LIGHTING_COMPLEX`,
`WILDCAT_TEXGEN`, `WILDCAT_NGON`, `WILDCAT_POLYGON_MODE`, `WILDCAT_USER_CLIP`, `WILDCAT_FOG`,
`WILDCAT_HWTL_POINTS_LINES`, `WILDCAT_NATIVE_LINE_STRIPS`,
`WILDCAT_LIT_FOG`, `WILDCAT_HW_FLAT` and `WILDCAT_TWO_SIDED_LIGHTS`,
plus the dumps `WILDCAT_DUMP_VS`, `WILDCAT_DUMP_FS`, `WILDCAT_DUMP_STREAM` and
`WILDCAT_LIGHT_DEBUG`.

`WILDCAT_FFL=0` is a different kind of switch and does not belong in that list: it turns off the
*host* fixed-function T&L executor and puts the shader interpreter back, so it answers a CPU-side
question, not "hardware or host?".

The measurement discipline that goes with them — never trust a probe that does not assert it ran
natively — is [chapter 15](15-testing-and-instruments.md).

### 9.17.5 Refuse early, not in the kernel

One structural point. The kernel validator refuses a **whole submission**, and a submission batches
many draws. Every combination this chapter calls refused is therefore refused by the *client*, before
anything is emitted, so that one bad draw costs one draw and not a frame
(`mesa/.../wildcat_cs.c`, `wildcat_cs_begin`). The kernel's rules are the backstop; the client's are what keeps a frame alive.

---

## 9.18 Open questions and unverified items

**Features the engine has and this stack does not use yet** — each is a performance or coverage
gap, not a defect:

1. **Edge flags on unfilled triangles and quads**, and on polygons outside the n-gon envelope
   ([§9.9.5](#995-edge-flags-and-long-polygons)).
2. **Lighting beside texgen with position-dependent lights** (the eye-space rows `0x83`/`0x85`) or a
   cube target: unmeasured; the directional 2D case is [§9.16.6](#9166-lighting-beside-texgen).

**Not expressible on this hardware** without new microcode: an application-supplied fog coordinate
(`GL_EXT_fog_coord`) — no vendor host implements it and the vertex packet has no fog field — and
per-vertex fog that matches a per-fragment reference for a primitive straddling the eye plane; keep
such draws on the host.

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| whether the `GL_NORMAL_MAP` code reads the modelview | send the identity there, as the reference driver does |
| whether the vertex mode's fog bit changes the stream layout between geometry and rasterizer | set it exactly when fog is on; the pixels are right **[HW]** |
| `GL_FOG_FUNC_SGIS`'s truncated endpoints | a vendor extension; not part of GL 1.3 |
| the raster-position fog multiplier `18.0` and its fixed-point format | affects only fogged `glDrawPixels`, which the reference stack keeps on the host |
| how the Solaris and RHEL3 masks that select routine `0x25` correspond | use the selection of [§9.9](#99-native-n-gons) |
| a non-`FILL` mode under multisampling | refused by construction |
| colour-index lighting (light function `0x87`, the colour-index material commands) | no colour-index visual is offered |
| the vertex output function's RHEL3 exception arm | apply the four-value rule unconditionally, as the Solaris libraries do ([§9.13.4](#9134-the-vertex-output-function-register-45)) |
| the class field of a state-frame header | emit the proved words; never synthesise a header ([§8.3.2](08-command-stream.md)) |
