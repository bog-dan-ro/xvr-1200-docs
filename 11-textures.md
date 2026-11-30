# 11. Textures: formats, upload, sampling, environments, multitexture

This chapter covers everything a driver must do to put a texture on the screen with the Cougar
fragment pipeline: the separate texture address space and its allocator, the texel formats the
silicon stores, the upload and readback command blocks, the sampler register group and every field
in it, targets and mip chains, wrap and border handling, the fixed-function texture environment, the
two texture units, and the pixel-transfer operations that ride the same machinery. It assumes the
command-stream framing of [chapter 8](08-command-stream.md), the DMA transport of
[chapter 6](06-dma-and-memory.md), and the geometry-engine state of [chapter 9](09-geometry-engine.md);
the fragment-side state a textured draw shares with depth, blend and stipple is
[chapter 10](10-fragment-pipeline.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from a vendor driver's
disassembly (the vendor function or table is named), **[INFERRED]** consistent with the evidence but
not proven. An offset with no vendor name stays numeric. Command words are quoted as the 32-bit
values that go on the wire; the wire is little-endian and the reference host is big-endian sparc64,
so every command word takes exactly one byte swap on the way out ([chapter 8](08-command-stream.md)) while
texel payload bytes are never swapped at all ([§11.5.6](#1156-texel-byte-order)).

---

## 11.1 The texture model

### 11.1.1 What the hardware provides

Texture storage is a **separate address space with no base**. Every texture address is an offset
inside that space; no VRAM base, aperture base or PCI address is ever added anywhere in the path.
The RHEL3 Linux kernel driver seeds each Cougar's free list with a single extent `{address 0,
size >> 11}` and never adds an offset to it **[VENDOR]** (`C3InitTextureMachine`). A
consequence worth stating up front: a bad texture address cannot reach the framebuffer, which is why
the reference kernel driver is willing to accept client-named texture addresses at all
(`drm-wildcat/wildcat_main.c`, the comment above `wildcat_texture_ioctl()`).

Sampling is a Cougar function. All sampler state lives in Cougar register bank `0x62`
(`LoadTextureRegisters`) plus a per-stage environment record loaded by opcode `0x6d`
(`LoadTexStageRegisters`); the geometry engine contributes only the coordinate routing, the texture
matrix, texgen and a per-axis repeat mask ([§11.9.2](#1192-the-second-wrap-encoding-the-repeat-mask),
[§11.12](#1112-texture-coordinates-in-the-vertex)).

### 11.1.2 What a driver must supply

Four independent things, and no fixed-function "texture object" exists on the wire:

| Requirement | Where it is expressed |
|---|---|
| Storage: blocks in texture memory, and texels written into them | `DRM_IOCTL_WILDCAT_TEXTURE` ALLOC + UPLOAD ([§11.3](#113-the-allocator-alloc-free-residency-and-ownership), [§11.5](#115-upload-and-readback)) |
| A sampler bind: extents, format, filters, wrap, border, map addresses | `CMD_STATE_TEXTURE`, the `0x62380007` group ([§11.6](#116-the-sampler-the-0x62-register-group)) |
| A coordinate per vertex, and the geometry state that routes it | the vertex layout and register 51 ([§11.12](#1112-texture-coordinates-in-the-vertex)) |
| A combine equation: the environment | the `0x6d` stage records ([§11.10](#1110-texture-environments)) |

Omitting the last one is the classic silent failure: without a combine equation the unit contributes
nothing and a textured draw comes out as pure vertex colour **[VENDOR]**
(`__C3ValidateTexturing`, which emits both stage records unconditionally ahead of the sampler
frames).

### 11.1.3 What the reference driver stores

The reference kernel ABI accepts all eight native texel formats
([§11.4.1](#1141-the-eight-native-texture-memory-formats)), and the Mesa driver stores each texture
in the narrowest one that samples exactly as canonical RGBA8 would
([§11.4.5](#1145-what-the-reference-driver-stores)). Stored texels expand back to RGBA by the
GL base-format rules, so the legacy GL base format (ALPHA / LUMINANCE / LUMINANCE_ALPHA /
INTENSITY / RGB / RGBA) survives only as a *classification* used to index the combine equation —
see [§11.10.2](#11102-the-combine-matrix).

### 11.1.4 The feature bits

Every capability below is advertised in `drm_wildcat_get_info.features`, and a client must gate on
the bit rather than on the ABI minor number (`drm-wildcat/wildcat_drm.h`):

| Bit | Name | Gates |
|---:|---|---|
| 6 | `DRM_WILDCAT_FEATURE_TEXTURE` | `DRM_IOCTL_WILDCAT_TEXTURE` at all |
| 7 | `DRM_WILDCAT_FEATURE_TEXTURE_SAMPLE` | `CMD_STATE_TEXTURE` and the ST vertex layouts |
| 15 | `DRM_WILDCAT_FEATURE_TEXTURE_TARGETS` | depth-aware transfer, 3D and cube sampler frames, STR vertices |
| 16 | `DRM_WILDCAT_FEATURE_MULTITEXTURE` | the two-unit `CMD_STATE_TEXTURE` and `CMD_STATE_TEXCOORD` |
| 17 | `DRM_WILDCAT_FEATURE_MULTITEX_COORDS` | the per-attribute stream, i.e. a real second coordinate set |
| 22 | `DRM_WILDCAT_FEATURE_TEXENV_COLOR` | a non-zero environment colour and the `GL_BLEND` triples |
| 24 | `DRM_WILDCAT_FEATURE_TEXTURED_FOG` | fog plus exactly one ordinary 2D texture |
| 28 | `DRM_WILDCAT_FEATURE_FOG_TEXTURE_TARGETS` | fog plus one 3D or cube texture |
| 32 | `DRM_WILDCAT_FEATURE_COPYPIXELS` | `DRM_IOCTL_WILDCAT_COPY` |
| 35 | `DRM_WILDCAT_FEATURE_COPY_ZOOM` | `CG_ZOOMX`/`CG_ZOOMY` on that copy |
| 36 | `DRM_WILDCAT_FEATURE_TEXGEN` | the one-unit `CMD_STATE_TEXCOORD` form |
| 39 | `DRM_WILDCAT_FEATURE_TWO_UNIT_FOG` | fog with two texture units |
| 40 | `DRM_WILDCAT_FEATURE_TEX_LEVEL_BANK` | `TEX_ALLOC` honouring `level` as a bank preference |

The second feature word, `drm_wildcat_get_info.features2`, carries bit 11,
`DRM_WILDCAT_FEATURE2_TEXEL_FORMATS`: the formats other than RGBA8 in `DRM_IOCTL_WILDCAT_TEXTURE`
and their `textureMemoryFormat` in a `CMD_STATE_TEXTURE` configuration word.

Two size reports accompany them: `max_texture_bytes` (the upload ceiling,
[§11.5.7](#1157-the-size-ceiling)) and `tex_pool_bytes` (the addressable pool,
[§11.2.2](#1122-mirrored-allocation-and-why-the-addressable-space-is-half-the-fitted-memory)).

---

## 11.2 Texture memory: capacity, banks, blocks and addresses

### 11.2.1 Capacity from the board strap

The amount of texture memory is a board strap at BAR1 `0x32e0`, decoded as `(byte >> 2) & 0xf`
**[VENDOR]** (`WCDetermineWildcat4Configuration` in the RHEL3 DDX; transcribed in
`drm-wildcat/wildcat_main.c`, `wc_texmem_from_strap()`):

| Nibble | Size | Nibble | Size |
|---|---|---|---|
| `0x4` | 16 MB | `0xa`, `0xd` | 128 MB |
| `0x8` | 32 MB | `0xe` | 256 MB |
| `0x9`, `0xc` | 64 MB | anything else | unrecognised |

The gaps and the two-codes-one-size pairs are the vendor's, verbatim. An unrecognised nibble makes
the vendor DDX fail its probe; the reference driver treats it as "no pool" for the same reason —
guessing would hand out addresses past the end of real memory.

**The value is per Cougar, not per board** **[VENDOR]**: `C3InitTextureMachine` seeds *every*
Cougar's free list with the whole `texture_memory_size >> 11` and nothing divides by the Cougar
count. On a two-Cougar XVR-1200 the strap reads 128 MB, and the board is specified with 256 MB of
texture memory — 2 x 128 MB, which is what confirms the reading **[HW]**.

### 11.2.2 Mirrored allocation, and why the addressable space is half the fitted memory

In the vendor's allocation mode 0 the layout is **mirrored**: one allocation is tracked once, and
one transfer broadcasts the same texels into every Cougar at the *same* address. `C3TexSetMasks`
yields `loadMask = 3` for two Cougars in single-display mode, and the per-Cougar route word is
the head's subsystem mask `| 0x5c000000`, which for head 0 with two subsystem bits per head is
also 3 **[VENDOR]**. Both Cougars then rasterise, each able to sample the image.

So on a 2 x 128 MB board the *addressable* texture space is 128 MB, and the reference kernel driver
reports exactly that in `drm_wildcat_get_info.tex_pool_bytes`. Using the two halves as one 256 MB
space is the vendor's split/local allocation mode (`C3SwitchTextureAllocMode`), which the
reference driver deliberately does not implement.

### 11.2.3 Blocks and the address unit

One allocator block is **2048 bytes**, and the hardware address register counts **4-byte units**, so
one block advances an address by `0x200` **[VENDOR]** (`CGTexGetFromFreeListCommon` and
`CGTexReturnToFreeList` compute `blocks * 0x200 + address` throughout). In
`drm-wildcat/wildcat_kms.h`:

```c
#define WC_TEX_BLOCK_BYTES_LOG2	11
#define WC_TEX_BLOCK_ADDRS	0x200u	/* 2048 bytes / 4-byte address unit */
#define WC_TEX_POOL_BYTES_MIN	0x1000000u	/* smallest DDX-reported size */
```

The block footprint of an RGBA8 map is the tile count, and a tile is exactly one block
**[VENDOR]** (`__CGCreateTextureMap`; `drm-wildcat/wildcat_3d_bootstrap.h`):

| Target | Blocks | Tile |
|---|---|---|
| 2D (and lowered 1D, and each cube face) | `ceil(w/16) * ceil(h/32)` | 16 x 32 texels |
| 3D volume | `ceil(w/8) * ceil(h/8) * ceil(d/8)` | 8 x 8 x 8 texels |

That is the footprint of a **four-byte** texture-memory texel (RGBA8 and RGB8). Every other native
format stores **two bytes** a texel, and the same producer doubles the tile's first axis for it
**[VENDOR]** (`__CGCreateTextureMap` takes the 16 x 32 tile only when `textureMemoryFormat` is 0):

| Target | Blocks, two-byte formats | Tile |
|---|---|---|
| 2D | `ceil(w/32) * ceil(h/32)` | 32 x 32 texels |
| 3D volume | `ceil(w/16) * ceil(h/8) * ceil(d/8)` | 16 x 8 x 8 texels |

`wc3d_tex_format_blocks()` in `drm-wildcat/wildcat_3d_bootstrap.h` computes both.

```c
/* drm-wildcat/wildcat_3d_bootstrap.h */
#define WC3D_TEX_RGBA8_TILE_W		16u
#define WC3D_TEX_RGBA8_TILE_H		32u
#define WC3D_TEX_RGBA8_VOLUME_TILE_W	8u
```

The vendor also has a 1D geometry (`ceil(width / 512)`) and a 4D one; the reference driver lowers 1D
to a height-one 2D map and never uses either.

### 11.2.4 Banks: address bit 31

Each Cougar's texture memory is **two banks**. Address bit 31 selects bank 1 and bits [30:0] are a
**bank-local** offset in 4-byte units, so bank 1 starts at hardware address `0x80000000` and *not*
at a linear half-span **[VENDOR]**. The producer/consumer pair is in the Solaris `jfb` kernel driver:
`ifb_ioctl_tex_alloc` allocates from two independent resource maps and stores
`bank-local dword offset | (bank << 31)`, and `ifb_ioctl_tex_free` extracts bit 31, masks
it off and returns the local offset to the selected map.

The reference driver keeps a linear allocator internally and converts at the boundary
(`drm-wildcat/wildcat_main.c`):

```c
/* Convert the allocator's linear dword address into jfb's hardware encoding. */
static u32 wc_tex_encode_address(const struct wildcat_device *wc, u32 logical)
{
	if (wc->tex_wrap_bit && logical >= wc->tex_wrap_bit)
		return 0x80000000u | (logical - wc->tex_wrap_bit);
	return logical;
}
```

`tex_wrap_bit` is one bank's span in 4-byte units, computed at probe as
`(fitted_bytes >> WC_TEX_BLOCK_BYTES_LOG2) << 8` — that is `fitted_bytes / 8`, i.e. half the fitted
memory expressed in dwords (64 MiB = `0x1000000` dwords for a 128 MB Cougar). `wc_tex_decode_address()`
is the inverse and **rejects a non-canonical bank offset**: a low-31-bit value at or above the bank
span cannot be a valid encoding and is refused rather than truncated.

Both banks are usable for sampling once addresses are encoded this way: 512 distinct 256x256 textures
spread from address 0 to `0x80ff0000` read back byte-exact, and a bank-1 bind address renders
correctly **[HW]**. An address that keeps a linear half-span in the low 31 bits is malformed, and
sampling through one fails, which looks like bank 1 not working; that is why the decoder rejects
non-canonical offsets.

It follows that **no map may cross the bank boundary**. A map is bound by its base address alone, and
the sampler walks forward from that base inside the base's bank. The linear allocator's addresses
past `tex_wrap_bit` encode as bit 31 plus an offset restarting at 0, so no base in bank 0 can reach
them: a map that starts near the end of bank 0 and runs past it has no valid address for its tail.
The allocator therefore places every map wholly inside one bank ([§11.3.3](#1133-the-mip-level-bank-preference)).

---

## 11.3 The allocator: ALLOC, FREE, residency and ownership

### 11.3.1 The ioctl

`DRM_IOCTL_WILDCAT_TEXTURE` (`DRM_WILDCAT_TEXTURE` = `0x05`) carries all four texture-memory
operations (`drm-wildcat/wildcat_drm.h`):

```c
#define DRM_WILDCAT_TEX_ALLOC		1
#define DRM_WILDCAT_TEX_UPLOAD		2
#define DRM_WILDCAT_TEX_READBACK	3
#define DRM_WILDCAT_TEX_FREE		4

#define DRM_WILDCAT_TEX_FORMAT_RGBA8	0
#define DRM_WILDCAT_TEX_FORMAT_RGB5_A1	1	/* FEATURE2_TEXEL_FORMATS */
#define DRM_WILDCAT_TEX_FORMAT_RGBA4	2
#define DRM_WILDCAT_TEX_FORMAT_LA8	3
#define DRM_WILDCAT_TEX_FORMAT_RGB8	4
#define DRM_WILDCAT_TEX_FORMAT_A8	5
#define DRM_WILDCAT_TEX_FORMAT_L8	6
#define DRM_WILDCAT_TEX_FORMAT_I8	7
#define DRM_WILDCAT_TEX_TARGET_2D	2
#define DRM_WILDCAT_TEX_TARGET_3D	3

struct drm_wildcat_texture {
	__u32 size;		/* = sizeof(struct drm_wildcat_texture) */
	__u32 op;		/* DRM_WILDCAT_TEX_* */
	__u32 format;		/* DRM_WILDCAT_TEX_FORMAT_* */
	__u32 width;		/* power of two, <= 2048 */
	__u32 height;		/* power of two, <= 2048 */
	__u32 level;		/* ALLOC: mip level (bank = level & 1); else must be 0 */
	__u32 address;		/* bank bit 31 + local dword offset */
	__u32 blocks;		/* ALLOC: out, 2048-byte allocator blocks */
	__u64 data;		/* UPLOAD: in.  READBACK: out.  else 0 */
	__u64 data_size;	/* bytes at `data`: width*height*depth*bytes per texel */
	__u32 target;		/* DRM_WILDCAT_TEX_TARGET_* */
	__u32 depth;		/* power of two; 2D requires 1 */
};
```

Field contracts, all enforced in `wildcat_texture_ioctl()`:

| Field | Rule |
|---|---|
| `format` | a `DRM_WILDCAT_TEX_FORMAT_*` (anything but RGBA8 needs `FEATURE2_TEXEL_FORMATS`). ALLOC: the map's storage. UPLOAD, FREE: a format of the same storage — RGBA8 or RGB8; LA8, A8 or L8; or the format itself. READBACK: any format, which the engine converts to ([§11.5.5](#1155-the-readback-block)) |
| `width`, `height` | powers of two, at most 2048 |
| `depth` | power of two, at most 2048; must be 1 for a 2D target |
| `level` | ALLOC only, at most 12; a bank preference, nothing else. Every other op addresses a level by *its own* returned `address` and must pass 0 |
| `address` | ALLOC: out. UPLOAD/READBACK/FREE: must name a live allocation **owned by the calling file**, whose target and extents match the request exactly |
| `data`, `data_size` | UPLOAD/READBACK only; `data_size` must be exactly `width*height*depth` times the request format's bytes per texel, rows packed |

The target enumeration in the ioctl (`2` for 2D, `3` for 3D) is **not** the same enumeration the
command stream uses (`0` for 2D, `1` for 3D, `2` for cube; see
[§11.7.1](#1171-the-target-table)). Cube faces are allocated as six ordinary 2D maps and become a
cube only in the sampler frame.

FREE deliberately re-checks the extents against the live allocation: returning the wrong block count
would corrupt the pool, and a caller that cannot name its own texture is confused about which one it
holds.

### 11.3.2 The pool

The reference allocator is the vendor allocator's degenerate case (`drm-wildcat/wildcat_main.c`):

- the pool starts as one free extent `{address 0, usable_bytes >> 11}`;
- **best fit**, ties broken by the lowest address, so the pool stays packed low;
- splitting at plain block granularity from the low end;
- freeing **coalesces against both neighbours**, the free list being kept in address order
  (`CGTexReturnToFreeList` walks its list the same way) **[VENDOR]**;
- allocations are owned by the file that made them and released on `postclose`
  (`wc_tex_release_file()`), or a crashed client would leak texture memory until module unload.

Best fit rather than first fit for the vendor's own reason: a texture working set is a mix of sizes,
and first fit chops the large extents that the large textures need.

There is no cap on the number of allocations. Every allocation takes at least one block, so the pool
refuses first; and because addresses are block-aligned by construction, `address / WC_TEX_BLOCK_ADDRS`
indexes an array (`wc_tex_pool::pby_block`) that resolves a bind address in O(1). That matters
because the `CMD_STATE_TEXTURE` validator resolves a bind address on *every* textured draw.

ALLOC returns `-ENOSPC` when the pool is full. Eviction is the caller's job: only the caller knows
its next working set. What is deliberately not ported from the vendor is its 64-region kernel-side
LRU eviction search — eviction lives in the GL client, which knows the access order.

### 11.3.3 The mip-level bank preference

`DRM_WILDCAT_FEATURE_TEX_LEVEL_BANK` (bit 40) makes ALLOC honour `level`: the allocation is carved
from texture bank `level & 1` when that bank has room, so consecutive mip levels land in alternate
banks. That is the vendor's own placement rule **[VENDOR]**: `C3TexAllocateBlock` hands the
previous level's address, masked by its texture address mask, to the free-list search, and
`CGTexGetFromFreeListCommon` **prefers a block whose masked address differs** from it (an
exact-size non-matching block wins immediately; a matching one is only the fallback).

`wc_tex_pool_take()` best-fits inside the preferred bank's part of each free extent, carving at the
bank boundary when an extent straddles it. When that bank has no room it best-fits inside the other
bank the same way, and with no room in either it returns `-ENOSPC`. A request with no level preference
tries bank 0 first. The measured effect of the alternation is large — see
[§11.8.6](#1186-the-bank-alternation-rule).

A plain packed-low best fit is not a safe fallback: once bank 0 has filled with level-0 maps it can
hand a large map (an 8 MiB 2048x1024 snapshot,
[§11.14.6](#11146-the-engine-copy-into-a-texture-and-its-width-limit)) an extent running from the
end of bank 0 into bank 1, which is invalid by §11.2.4. When such a fit *would* have straddled, the
driver counts it as avoided and logs nothing, because a full pool makes this ordinary **[HW]**.
`tex_allow_straddle=1` restores the old fit for an A/B test, and logs and counts each straddle it lets
through.

### 11.3.4 Address 0 is a real address

The first allocation the pool hands out is address 0, and level 0 routinely gets it. **Presence must
never be inferred from a non-zero address.** Both the client emitter and the Mesa residency code say
so explicitly, and both had to be corrected for it:

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c, wildcat_vbuf_tex_upload() */
/* `allocated_level` rather than `level_addr != 0`: address 0 is a real
 * address the pool hands out, so it cannot double as "nothing here". */
```

The client's level-array check is therefore one-sided: no level *past* the declared count may carry
an address (a stale entry would be bound silently), but a named level is not required to be non-zero.

### 11.3.5 Ordering against pending draws

An allocation can hand back storage a queued draw is still sampling, and an upload must be ordered
after every draw issued before it. The GL client flushes the command stream before ALLOC, UPLOAD and
FREE alike (`mesa/src/gallium/drivers/wildcat/wildcat_cs.c`,
`wildcat_cs_tex_alloc()` / `_tex_upload()` / `_tex_free()`). On the kernel side every texture
operation takes `dma_mutex`, the same lock the transfer path holds, so an allocation cannot be freed
underneath a transfer.

### 11.3.6 Module parameters and accounting

| Parameter | Default | Effect |
|---|---|---|
| `tex_upper_half` | 1 | 0 restricts the pool to bank 0 (a recovery mode) |
| `tex_alloc_high` | 0 | 1 carves allocations from the *top* of the pool, forcing bank-1 addresses — a diagnostic |
| `tex_level_bank` | 1 | 0 disables the mip-level bank alternation (the A/B arm) |
| `tex_allow_straddle` | 0 | 1 restores the bank-blind fit that can place a map across the bank boundary — A/B only |

The pool is visible at runtime in the driver's debugfs state file:

```c
	seq_printf(m, "tex_blocks        %u total, %u free, %u allocs, peak %u; %u uploads via the ring; %u bank-placed levels\n",
		   wc->tex.total_blocks, wc->tex.free_blocks,
		   wc->tex.num_allocs, wc->tex.peak_used_blocks,
		   wc->tex_ring_uploads, wc->tex.bank_placed);
	...
	seq_printf(m, "tex_straddles     %u avoided, %u allowed (tex_allow_straddle)\n",
		   wc->tex.straddles_avoided, wc->tex.straddles_allowed);
```

---

## 11.4 Texel formats

### 11.4.1 The eight native texture-memory formats

A texel-format entry is 12 bytes — bytes per texel, restore format bits, save format bits —
and `__CGTexelFormatTable` holds eight of them **[VENDOR]** (RHEL3 kernel `.data`; the `+4`/`+8`
split is pinned by the displacements `C3RestoreMap` reads `table+4` and
`C3SaveMap` reads `table+8`):

| `systemMemoryFormat` | bytes/texel | restore bits | save bits | meaning |
|---:|---:|---|---|---|
| 0 | 4 | `0x00f08000` | `0x00f08000` | RGBA 8/8/8/8 |
| 1 | 2 | `0x00f06000` | `0x00f06000` | RGB5 / RGB5_A1 |
| 2 | 2 | `0x00f03000` | `0x00f03000` | RGB4 / RGBA4 |
| 3 | 2 | `0x00809000` | `0x00908000` | LUMINANCE_ALPHA 8/8 |
| 4 | 3 | `0x00708000` | `0x00708000` | RGB 8/8/8 |
| 5 | 1 | `0x00808000` | `0x00808000` | ALPHA 8 |
| 6 | 1 | `0x00009000` | `0x00108000` | LUMINANCE 8 |
| 7 | 1 | `0x0000b000` | `0x00108000` | INTENSITY 8 |

The bits are consumed as `restore | 0x36000000` for an upload and `save | 0x42000000` for a
readback, so the RGBA8 pair is:

```c
/* drm-wildcat/wildcat_3d_bootstrap.h */
#define WC3D_TEX_RGBA8_UPLOAD_CMD	0x36f08000u
#define WC3D_TEX_RGBA8_READBACK_CMD	0x42f08000u
```

The DRI's own raster-upload format table and the kernel's DMA-restore table agree entry for entry, so
both vendor upload paths emit the same format word **[VENDOR]**.

**The `0x36`/`0x42` word describes the HOST data; the configuration word the texture memory.** The
DRI builds the upload word as a pixel-format table entry `[format][type] | level << 8 | 0x36000000`,
indexed by the GL format and type of the *source pixels* (`__TCDrawTexels`), and its
readback word the same way from the caller's format and type (`__TCReadTexels`); the
configuration word carries the map's own `textureMemoryFormat`
([§11.6.4](#1164-the-configuration-word)) **[VENDOR]**. In the format bits:

| Bits | Field |
|---|---|
| [23:20] | the components present: R = 1, G = 2, B = 4, A = 8 (`0x80000` above them: BGR order) |
| [15:12] | the packing: 8 one byte each, 9 a luminance byte, `0xb` a colour-index byte (the intensity class's restore), 3 `GL_UNSIGNED_SHORT_4_4_4_4_REV`, 6 `GL_UNSIGNED_SHORT_1_5_5_5_REV` |
| [11:8] | the mip level, in the raster path only |
| `0x4` / `0xc` | byte swap of 16-bit / 32-bit pixels (`GL_UNPACK_SWAP_BYTES`, and `GL_UNSIGNED_INT_8_8_8_8` on the vendor's little-endian host) |

The engine converts between the two **[HW]**: a map read back in another format returns GL's
expansion of its stored components. An L8 upload stores alpha 255 and an A8 upload luminance 0,
so read back as RGBA8 the classes give

| Stored as | Reads back as RGBA |
|---|---|
| L8 | (L, L, L, 255) |
| A8 | (0, 0, 0, A) |
| LA8 | (L, L, L, A) |
| I8 | (I, I, I, I) |
| RGB8 | (R, G, B, 255) |
| RGBA4 | each nibble widened as `x * 17` |
| RGB5_A1 | each 5-bit field widened as `(x << 3) \| (x >> 2)`, alpha 0 or 255 |

and an RGBA8 map read as LA8 takes L from R. `tests/wc3dtex` mode `formats` is the measurement.

### 11.4.2 The GL internal-format mapping

`__CGMapTextureInternalFormat` maps 42 GL internal-format enums onto those native classes
through a 20-byte-per-entry table, **clamping the requested bit width to the nearest class the
hardware has** — down for anything above 8 bits per channel, up to the smallest native class for
anything below it **[VENDOR]**:

| GL internal-format class | native storage | bytes/texel | hardware format bits |
|---|---|---:|---|
| `ALPHA`, `ALPHA4/8/12/16` | ALPHA 8 | 1 | `0x30000000` |
| `LUMINANCE`, `LUMINANCE4/8/12/16` | LUMINANCE 8 | 1 | `0x30000000` |
| the seven `LUMINANCE*_ALPHA*` enums | LUMINANCE_ALPHA 8/8 | 2 | `0x30000000` |
| `INTENSITY`, `INTENSITY4/8/12/16` | INTENSITY 8 | 1 | `0x40000000` |
| `RGB4`, `RGBA2`, `RGBA4` | packed 4-bit class | 2 | `0x20000000` |
| `RGB5`, `RGB5_A1` | packed 5/5/5(/1) class | 2 | `0x10000000` |
| `R3_G3_B2` | packed 4-bit class | 2 | `0x20000000` |
| `RGB`, `RGB8/10/12/16` | RGB 8/8/8 | 3 | `0x00000000` |
| `RGBA`, `RGBA8`, `RGB10_A2`, `RGBA12/16` | RGBA 8/8/8/8 | 4 | `0x00000000` |

Those `textureMemoryFormat` bits are the field that ORs into the sampler's configuration word
([§11.6.4](#1164-the-configuration-word)); for RGBA8 it is zero, which is why the reference driver's
configuration word carries no format term at all.

### 11.4.3 No compressed class

There is **no native compressed texture format** **[VENDOR]**. All the vendor's generic compressed
entry points were examined: `glCompressedTexImage1D/2D/3D/4D`, all four compressed subimage
variants, and `glGetCompressedTexImage`. They reject the specific compressed enums `0x84e9..0x84ee`,
and for an otherwise accepted call they fall through to ordinary `TexImage`/`TexSubImage` using the
bound level's source format. Generic `GL_COMPRESSED_*` is therefore a software-decompression class,
not a hardware one.

Two consequences for the reference stack:

- **FXT1** is a pure software codec. The in-tree codec assumed a little-endian, alignment-tolerant
  host: it stored 64-bit halves through a `(Fx64 *)` cast, indexed a three-bit field by *byte*
  (`kk[0] |= texel << (t & 7)`), and wrote its output as native-order words. All three are repaired
  locally in `mesa/src/util/format/u_format_fxt1.c` — an `FX64_STORE` macro that writes the two
  halves as words, a `fxt1_get_bits()` that reads a little-endian bit field byte by byte without
  assuming alignment, a per-block `util_cpu_to_le32` store, and a corrected destination row stride
  (`encoded += destRowStride - width * 2` per block row, with `encoded` a `uint8_t *` advanced by
  `FXT1_BLOCK_SIZE`) **[INFERRED]**.
- **LATC** (compressed luminance / luminance-alpha) has an unpack-semantics mismatch. Mesa's raw
  8-bit unpack is the RGTC delegation — `(L, A, 0, 255)` for LATC2 and `(L, 0, 0, 255)` for LATC1 —
  while the float unpack expands to the described `(L, L, L, A)`. The sampler view's swizzle is built
  for the described form, so decoding through the 8-bit path alone **loses the alpha plane**
  **[HW]**. The repair is applied before the swizzle in `wildcat_vbuf_unpack_plane()`:

```c
   const bool latc_repair = view->format == PIPE_FORMAT_LATC1_UNORM ||
                            view->format == PIPE_FORMAT_LATC2_UNORM;
   ...
            if (latc_repair) {
               p[3] = view->format == PIPE_FORMAT_LATC2_UNORM ? p[1] : 255u;
               p[1] = p[2] = p[0];
            }
```

  RGTC1/RGTC2 proper are honest R/RG formats and stay raw. The luminance-only variant survived
  unrepaired only because luminance forces alpha to one.

### 11.4.4 No depth or shadow texture

There is **no native depth or depth/stencil texture format, and no shadow-compare state anywhere**
**[VENDOR]**. `__CGMapTextureInternalFormat`'s accepted-token set excludes `GL_DEPTH_COMPONENT` and
every sized depth or depth-stencil enum, and a program-wide scan of the DRI (570,502 instructions)
finds no use of the ARB depth/shadow tokens `0x884b..0x884e`. Accordingly
`mesa/src/gallium/drivers/wildcat/wildcat_screen.c` sets `caps->texture_shadow_map = false`, and a
draw whose fragment program samples a depth-or-stencil-format view diverts to software
(`wildcat_vbuf_draw_samples_depth()`).

### 11.4.5 What the reference driver stores

A texture is stored in the **narrowest native format that samples exactly as canonical RGBA8
does** (`wildcat_vbuf_texel_format()`). Each of the sampler view's four components is followed
through the resource format's own swizzle to a channel of the resource or a constant — the
state tracker's views carry the base format's swizzle (L8 as `XXX1`, A8 as `000W`, LA8 as `XXXW`,
RGBX as `XYZ1`), so the identity of the swizzle decides nothing — and the class is chosen whose
expansion ([§11.4.1](#1141-the-eight-native-texture-memory-formats)) gives back the very RGBA8 the
upload would otherwise carry:

| Components (8-bit unorm channels c, d; constants) | Stored as |
|---|---|
| (0, 0, 0, c) | A8 |
| (c, c, c, 1) | L8 |
| (c, c, c, c) | I8 |
| (c, c, c, d) | LA8 |
| every channel 4 bits wide | RGBA4 |
| R, G, B 5 bits wide, A 1 bit or 1 | RGB5_A1 |
| (r, g, b, 1) | RGB8 |
| anything else | RGBA8 |

The 4- and 5-bit classes are exact because Mesa's own 8-bit unpack widens a 4- or 5-bit channel by
the same replication the engine uses (`EXTEND_NORMALIZED_INT`). Sixteen-bit channels, B5G6R5 (its
green is six bits), sRGB and compressed views, the bitmap mask, and engine-filled or snapshot
textures stay RGBA8. A8, L8, LA8, I8 and the 16-bit classes halve the texture memory; RGB8 stores
four bytes like RGBA8 and only uploads narrower.

The texels are decoded straight into the class (`wildcat_vbuf_unpack_plane_format()`). An 8-bit
array resource is gathered byte by byte — an array format keeps channel *i* at byte *i* on either
endian — which for an A8, L8, I8 or L8A8 resource is a plain row copy, and a partial update of one
is sent straight out of the resource ([§11.5.9](#1159-partial-uploads-bands-and-rectangles)).
Measured, a full 1024 x 1024 update costs 9 ms in L8, A8 or I8 and 11.7 ms in LA8, against 80-105 ms
through the RGBA8 decode **[HW]** (`glwctexfmt bench`). Other sources take the RGBA8 decode and
are packed after; for RGBA8 itself the per-texel walk is skipped whenever it cannot change
anything — an identity swizzle, no LATC repair and no bitmap mask
(`wildcat_vbuf_swizzle_is_identity()`) — and `PIPE_FORMAT_R8G8B8A8_UNORM` is copied row by row.
Three 32-bit layouts are converted a word per texel instead of through Mesa's generic per-texel
unpack: `B8G8R8X8_UNORM`, the XRGB8888 window buffer of a Wayland client, and
`A8R8G8B8_UNORM`/`X8R8G8B8_UNORM`, which is X's own 32-bit pixel on this big-endian host and
therefore what a texture-from-pixmap binds — an X compositor's whole-screen buffer, every frame. An
RGB (`XYZ1`) view of them has its alpha forced to one in the same pass, so the per-texel walk is
skipped for it too. A misaligned row keeps a byte loop, because sparc64 traps a misaligned word.

The legacy base format is invisible in the stored image, so it has to be recovered from the
compiled fragment program instead — [§11.10.4](#11104-recovering-the-environment-from-a-fragment-program).
`WILDCAT_TEXEL_FORMATS=0` stores everything as RGBA8, the reference arm.

---

## 11.5 Upload and readback

### 11.5.1 The two vendor paths

The vendor has two ways to get texels into texture memory **[VENDOR]**:

1. a **raster** path used by the first `glTexImage2D`, which rasterises texels through an inline
   pixel-request packet with the data embedded in the command stream (and chunks a row into column
   groups for wide images); and
2. a **DMA restore** path (`C3RestoreMap`), used for eviction recovery, which is a plain
   command block followed by a texel payload.

The reference driver transcribes **the second**. The raster path's per-row column chunking is a
property of that path only and is not a hardware limit on texture width.

### 11.5.2 The PassThrough bracket

The vendor's texture DMAs are issued while the *client* already has a PassThrough segment open —
`__C3ValidateSystem` wraps `__CGLoadTextureFrames` in `{0x00400002, 0x5b000002, 0x5a000000}` …
`{0x00400002, 0x5a000001, 0x5b000001}`. A kernel-standalone transfer has no enclosing transaction and
**must open one itself**; omitting it stalls the engine **[HW]**:

```c
/* drm-wildcat/wildcat_3d_bootstrap.h, wc3d_build_tex_segment_open() */
	    wc3d_put(writer, 0x00400006) ||
	    wc3d_put(writer, 0x5b000002) ||
	    wc3d_put(writer, 0x5a000000) ||
	    wc3d_put(writer, 0x53000000) ||
	    wc3d_put(writer, 0x54ff00ff) ||
	    wc3d_put(writer, 0x61080000) ||	/* bit 19 only -> one operand */
	    wc3d_put(writer, 0xff000000) ||
```

The close is three words: `{0x00400002, 0x5a000001, 0x5b000001}`.

### 11.5.3 The upload block

Eighteen words, then the texel payload immediately after the last word — the envelope describes one
contiguous block of header-plus-texels, so a gap would be parsed as commands
(`drm-wildcat/wildcat_3d_bootstrap.h`, `wc3d_build_texture_upload()`):

| Word | Value | Meaning |
|---:|---|---|
| 0 | `0x00400000 \| (payload_words + 17)` | PassThrough segment envelope, count minus one |
| 1 | `0x54ff00ff` | pipeline routing, broadcast |
| 2 | `0x5c000000 \| load_mask` | register-load routing (3 for a mirrored two-Cougar board) |
| 3 | `0x61080001` | rasterisation bank load, two registers |
| 4 | `0x00000000` | |
| 5 | `0xff000000` | |
| 6 | `0x62100003` | texture bank group: bits 0, 1, 20 |
| 7 | setup control | `0x01001000` (2D) or `0x01002000` (3D) |
| 8 | configuration | `log2(w) \| log2(h)<<4 \| log2(d)<<8 \| textureMemoryFormat` of the map |
| 9 | `0x00000000` | misc control (the SGIS colour mask) |
| 10 | `0x5c000000 \| route_mask` | per-Cougar route for the address |
| 11 | `0x62000008` | one map base, slot 0 |
| 12 | address | the texture-memory address |
| 13 | `0x5c000000 \| load_mask` | back to the load routing |
| 14 | `0x36000000 \| restore` | write-texture-memory with the HOST format's restore bits (`0x36f08000` for RGBA8) |
| 15 | `width << 16` | or `cols << 16 \| x` for a rectangle ([§11.5.9](#1159-partial-uploads-bands-and-rectangles)) |
| 16 | `height << 16` | or `rows << 16 \| y` for a band or a rectangle |
| 17 | `depth << 16` | |

The payload is the host format's bytes per texel times the texels loaded, rows packed with no
padding and the last word zero-padded — `C3RestoreMap`'s byte count is the map's size,
`(bytes * w * h * d + 3) & ~3` **[VENDOR]**. Rows that are not whole words (a one-byte texel at
width 1 or 2, a three-byte texel at width 2) load correctly that way **[HW]** (`tests/wc3dtex`
`formats`, 104 of 104 round trips exact).

`load_mask` is the Cougar set the texels are broadcast to and `route_mask` is the head's subsystem
mask; in the bounded mirrored single-head case both are `(1 << num_cougars) - 1`
(`drm-wildcat/wildcat_dma.c`, `wc_tex_cougar_mask()`), which is the mechanism by which one transfer
writes both Cougars at the same address.

### 11.5.4 Multi-segment uploads

A PassThrough segment's word count lives in a 22-bit field, so one segment reaches `0x400000` words.
A larger map — or, for the reference driver, one larger than a transfer buffer — is streamed as
further **bare** segments: the header and address are established once, and each continuation is a
single envelope word `0x00400000 | payload_words` followed by more texels. That is the vendor's own
split, quoted in the builder's comment from `C3RestoreMap` **[VENDOR]**:

```c
 *   words = (byte_count >> 2) + imm_word_count - 1;
 *   if (words < 0x400000) { envelope = words | 0x400000; CGStartDma(); }
 *   else {
 *           byte_count   = (0x400000 - imm_word_count) * 4;
 *           ...
 *           imm_word_count = 1;                -- from here, just an envelope
 *           for (left = size - byte_count; left; left -= byte_count) { ... }
 *   }
```

### 11.5.5 The readback block

Seventeen words, and **no data words belong to the block** — the caller follows it with a
device-to-host read descriptor of the requested format's `width*height*depth*bytes`, rounded up to a
word (`wc3d_build_texture_readback()`, from `C3SaveMap`):

| Word | Value |
|---:|---|
| 0 | `0x00400010` (the 17-word envelope, count minus one) |
| 1 | `0x54ff00ff \| (0x100 << cougar)` — the Cougar read from |
| 2 | `0x5c0000ff` |
| 3 | `0x61000001` |
| 4 | `0x00000000` (geometry control) |
| 5 | `0x6200000b` — texture bank group: bits 0, 1, 3 |
| 6 | setup control |
| 7 | configuration — the map's own, `textureMemoryFormat` included |
| 8 | address |
| 9 | `0x42000000 \| save` — read-texture-memory with the REQUESTED format's save bits (`0x42f08000` for RGBA8) |
| 10..12 | `width << 16`, `height << 16`, `depth << 16` |
| 13..16 | `0x51000000` x 4 (one-word no-ops) |

The reference driver reads back from Cougar 0 only: in mirrored mode every Cougar holds the same
texels. Because the configuration describes the map and word 9 the host, a map can be read back in
any format and the engine converts ([§11.4.1](#1141-the-eight-native-texture-memory-formats)).

### 11.5.6 Texel byte order

**The command stream carries the client's byte sequence verbatim.** Every copy arm of the vendor's
tile writer is a plain `memcpy` with no swizzle and no swap **[VENDOR]** (`__TCDrawPixelsTiles`),
so the staging buffer is R, G, B, A bytes in ascending address order, rows top first. The reference
kernel driver therefore `memcpy`s the payload and does **not** byte-swap it, while command *words*
keep their single `cpu_to_le32`:

```c
/* drm-wildcat/wildcat_dma.c */
 * Texel byte order: the command stream carries the client's R,G,B,A byte
 * sequence verbatim -- every copy arm of the vendor's __TCDrawPixelsTiles is a
 * plain memcpy with no swizzle or swap.  We therefore memcpy the staging bytes
 * and do NOT byte-swap them, while command WORDS keep their single
 * cpu_to_le32.  Identical wire bytes on both endians
```

The two 16-bit formats are **little-endian 16-bit words** with R in the low bits — the
`GL_UNSIGNED_SHORT_4_4_4_4_REV` and `_1_5_5_5_REV` layouts of the vendor's little-endian host, R in
[3:0] or [4:0] **[HW]**. A big-endian client writes them byte-swapped (the reference Mesa driver
packs them from RGBA8 bytes directly, `wildcat_vbuf_pack_texels()`); the `0x36` word's swap bits
([§11.4.1](#1141-the-eight-native-texture-memory-formats)) would do it on the engine, and the
reference driver does not use them.

Texels are delivered **host-linear, row-major**. The 16x32, 32x32 (or 8x8x8, 16x8x8) tiling of
[§11.2.3](#1123-blocks-and-the-address-unit) is an allocation granularity only and is not
host-visible; the hardware performs any internal tiling itself **[VENDOR]**
(`__TCCalculateTileSize`). There is no row-pitch field anywhere in the path: the row stride
is `width` times the format's bytes per texel by construction, which is why the ioctl insists on
`data_size == width*height*depth*bytes`.

### 11.5.7 The size ceiling

Both directions are bounded by the same thing (`drm-wildcat/wildcat_dma.c`, `wc_tex_transfer()`):

```c
	if (upload) {
		if (texel_bytes > WC_TEX_MAX_TEXEL_BYTES)
			return -E2BIG;
	} else if (texel_bytes > WC_TEX_MAX_READBACK_BYTES) {
		return -E2BIG;
```

| Direction | Ceiling | Why |
|---|---|---|
| UPLOAD | `WC_TEX_MAX_TEXEL_BYTES` = 2048 x 2048 x 4 = 16 MiB | what the sampler's configuration word can describe; the map is streamed as several segments |
| READBACK | `WC_TEX_MAX_READBACK_BYTES` = `WC_TEX_MAX_TEXEL_BYTES` | one whole-map `0x42` save; a map larger than the DMA bounce (2 MiB − `0x100` − `0x200`) is received through up to 64 chained 256 KiB DMA descriptors |

`drm_wildcat_get_info.max_texture_bytes` reports the upload ceiling, and clients must read it rather
than hardcode it. A pre-feature kernel reports 0, and the client then assumes the older
`(1 << 20) - 0x300`.

### 11.5.8 Ordered ring uploads

An upload is appended to the command ring as ordered jobs rather than draining the ring and waiting
for its own DMA (`wc_tex_upload_ring_locked()`). The whole segment — open, chunks sized to one ring
slot, close — is appended under `dma_mutex`, so no other producer's words can land inside it, and the
ioctl returns without waiting. If a reserve or a build fails part-way through, the driver
**deliberately wedges the engine** rather than leave a segment open:

```c
	if (!first)
		wc_engine_wedge(wc, "texture upload segment left open");
```

Readback keeps the drained synchronous form, because it must read the result back. The synchronous
upload path remains available with `dma_ring=0`.

The measurement that motivated this: one game issued 1421 texture uploads in 818 frames (1.7 per
frame, dynamic lightmaps), and the drain-then-wait form cost about 3 ms of every frame. Ring uploads
took it from 33.6 to 38.7 fps, with hold waiters falling from 200 to 3 per 12 s **[HW]**.

### 11.5.9 Partial uploads: bands and rectangles

Words 15 and 16 of the upload block are an `(extent << 16) | origin` pair per axis, the same packing
the sibling copy command `0x37` uses for its destination (`(width << 16) | dst_x`,
`(height << 16) | dst_y`, [§11.14.6](#11146-the-engine-copy-into-a-texture-and-its-width-limit)). The configuration word still
describes the whole map; only the loaded part shrinks. Both halves are proven on the XVR-1200 by
`tests/wc3dtexsub.c`, which gives every texel a unique value, so each case is checked texel by
texel **[HW]**:
- **a band of rows**: `rows << 16 | y`, with bands at rows 0, 5, 24 and 63;
- **a rectangle**: `cols << 16 | x` as well, with odd offsets, the last column, a
  full-height strip, and a source inside a wider image.

`DRM_WILDCAT_TEX_UPLOAD` exposes them as `y`/`rows` and `x`/`cols`, plus a source `stride`: the kernel
copies the rectangle row by row straight from the client's memory into the ring, so the client needs
no staging copy of its own. The reference Mesa driver records the rectangle each write map touches
since the last upload (`wildcat_vbuf_tex_note_write()`). When the resource's bytes already are the
upload's (RGBA8 with a texel-preserving swizzle, and not being rendered into), it hands the kernel
that rectangle directly out of the resource (`wildcat_vbuf_tex_update_rect()`).

Measured with B.QS and ten popup cycles: a full-width band re-sent every whole row a damage
rectangle touched, 67.6 MiB over 135 updates, because its shell layers are 2048 texels wide. The
rectangle sends 40 MiB, and the userspace staging copy that was 16% of the compositor's samples is
gone **[HW]**.

---

## 11.6 The sampler: the `0x62` register group

### 11.6.1 The register-bitmask rule

A `0x6X` command word writes a **group** of registers, and its low 24 bits are a bitmask selecting
which; the payload words follow in ascending bit order, so `popcount(low 24 bits)` is the payload
word count **[VENDOR]** (six independent uses, no counterexample). Bit *n* of bank `0x62` is register
`0x2098 + n`:

| Bit | Register | Name | Function |
|---:|---|---|---|
| 0 | `0x2098` | `CG_TXTCFG` | target mode: base, level nibbles, filters |
| 1 | `0x2099` | `CG_TXTBDRCLR` **(mislabelled)** | the packed size/format/wrap word |
| 2 | `0x209a` | `CG_TXTLODCLMP` | LOD clamp |
| 3..18 | `0x209b`..`0x20aa` | `CG_TXTMAP0BASEADD`..`CG_TXTMAP15BASEADD` | the sixteen map base addresses |
| 19 | `0x20ab` | *(unnamed)* | texture colour key |
| 20 | `0x20ac` | *(unnamed)* | misc control (the SGIS texture colour mask) |
| 21 | `0x20ad` | *(unnamed)* | the GL border colour, packed RGBA8 |
| 22 | `0x20ae` | `CG_TXTSETUPPTR` | never driven by the reference driver |
| 23 | `0x20af` | `CG_TXTSETUPCTRL` | never driven by the reference driver |

Names come from the vendor's own register-dump functions. `0x20ab`..`0x20ad` are not named by either
dump, so they stay numeric — a proved *function* is not a vendor name.

> **`CG_TXTBDRCLR` at `0x2099` is a vendor mislabel.** It takes the packed size/format/wrap word (the
> vendors' address-mode word); the GL border colour is at `0x20ad`. Three
> producers in two independent vendor code bases agree **[VENDOR]**: the RHEL3 kernel's
> `C3FillTextureFrame` fills `ICDTextureLoad` fields in wire order
> `setupControl(+60), configuration(+48), lodClamp(+56), colorKey(+64), miscControl(+68), borderColor(+52)`
> — deliberately *not* struct order, so the offsets pin the mapping; and Solaris
> `ogl_ifb_bind_texture_obj` emits `0x6227ffff` with the address-mode word as the second payload
> and the border colour as the twentieth (bit 21), and its cube arm emits `0x622001ff` with
> the border colour again last. The vendor name is kept in the register table because it is what the
> dumps print, and both dumps are one source, not two.

### 11.6.2 The six-register sampler group

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_TEX_SAMPLER_GROUP \
	(WC_CG_LOAD_RANGE(0x62, CG_TXTCFG, CG_TXTLODCLMP) | \
	 WC_CG_LOAD_RANGE(0x62, 0x20ab, 0x20ad))
static_assert(WC_CG_TEX_SAMPLER_GROUP == 0x62380007u, ...);
```

Bits 0-2 and 19-21, so six payload words in this order: **target mode, configuration, LOD clamp,
colour key, misc control, border colour**. The reference driver sends zero for the colour key and the
misc control; the vendor emits the colour-key register under its group bit *without ever writing its
source field*, so real hardware receives a stale dword there **[VENDOR]**.

### 11.6.3 The target-mode word

```
target mode word = target base | base level | last level << 4
                 | min-filter bits [10:8] | mag-filter bit [11]
```

**[VENDOR]** (`__CGValidateTexture`). Bases in
[§11.7.1](#1171-the-target-table); filters in [§11.8.3](#1183-filter-codes). The base-level field
is always 0 in the reference driver. A GL texture whose `GL_TEXTURE_BASE_LEVEL` is not zero is
instead re-based on the host: the client uploads the view's first level as hardware level 0 and the
chain below it from there, so the sampler never needs the field — using it would also require
adding the base to each `log2` extent of the configuration word.

### 11.6.4 The configuration word

**The sampler learns the texture's dimensions ONLY from this word.**

```
border<<31 | log2(depth)<<8 | log2(height)<<4 | log2(width)
           | textureMemoryFormat | wrapS<<16 | wrapT<<19 | wrapR<<22 | wrapQ<<25
```

Three independent producers compose it identically **[VENDOR]**: the RHEL3 kernel's
`C3RestoreMap` and `C3FillTextureFrame`, and the DRI's
`__TCImageCreateTextureMemory` (three `log2` calls, then `<<8` / `<<4` / OR). The reference
composition is:

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline uint32_t wc3c_tex_configuration(uint32_t width, uint32_t height,
					      uint32_t depth, uint32_t wrap_s,
					      uint32_t wrap_t, uint32_t wrap_r)
{
	return wc3c_log2(width) | (wc3c_log2(height) << 4) |
	       (wc3c_log2(depth) << 8) | (wrap_s << 16) |
	       (wrap_t << 19) | (wrap_r << 22);
}
```

and the emitter ORs the map's `textureMemoryFormat` in from `wc3c_texture_state::memory_format`
(`WC3C_TEX_MEMORY_*`, zero for RGBA8 and RGB8):

| `textureMemoryFormat` | Formats | Texture-memory texel |
|---|---|---:|
| `0x00000000` | RGBA8, RGB8 | 4 bytes |
| `0x10000000` | RGB5_A1 | 2 bytes |
| `0x20000000` | RGBA4 | 2 bytes |
| `0x30000000` | LA8, A8, L8 | 2 bytes |
| `0x40000000` | I8 | 2 bytes |

The values are the DRI's `__CGTextureInternalFormatTable` hardware-format values
([§11.4.2](#1142-the-gl-internal-format-mapping)) **[VENDOR]**. A, L and LA share one class: the
upload's restore bits decide which half each byte fills. The border bit is absent because the
reference driver never uses GL texture borders.

> **The 1x1 trap.** Leaving the configuration word zero declares a **1x1 texture**, and every fragment
> then samples texel (0,0) whatever coordinate it is handed **[HW]**. That is the long-standing
> "the texture coordinate never reaches the unit" symptom, and it is why the bind path must republish
> the allocation geometry on a residency *hit* as well as on an upload — a disable transition zeroes
> the state, and a configuration word built from zeros is exactly this bug.

A related trap on the reading side: the vendor's sampler validator read-modify-writes only the wrap
fields of that word (`AND 0xf924ffff`, preserving bits [15:0] and [31:28])
**[VENDOR]** (`__C3ValidateTexturing`). So a bind frame whose *wrap contribution* is zero —
which `GL_REPEAT` on every axis is — is not a zero word; the extents and format are still there.

### 11.6.5 The LOD clamp

`max << 16 | (min & 0xffff)`. Each half is a signed 16-bit fixed-point LOD with **10 fractional
bits**, saturating at ±31.0 **[VENDOR]** (the constants `__CGValidateTexture` uses are 0.5, 31.0,
−31.0 and 1024.0), so `0x7c00` is +31.0 and `0x8400` is −31.0. An inverted pair is written as the
fully open word:

```c
#define WC_CG_TEX_LOD_OPEN		0x7c008400u
```

That is also the word a single-level texture always carries, and the only value the reference driver
sent before mip chains existed. The kernel validator accepts the open word or any pair whose maximum
is not below its minimum (`wc_tex_lod_clamp_valid()`).

### 11.6.6 The map-address header

The address header names **one map slot per bound map**, slot *n* being bit `8 << n` — bank `0x62`
bit 3 is `CG_TXTMAP0BASEADD`, so `8 << lod` is exactly "load map base `lod`". One address word
follows per set bit, in ascending order **[VENDOR]** (`C3FillTextureFrame`: `*hdr |= 8 << lod` for
every required level, then the addresses).

| Case | Header |
|---|---|
| a single level | `0x62000008` |
| an N-level chain | `0x62000000 \| Σ (8 << lod)`, i.e. `0x62000000 \| (((1<<N)-1) << 3)` |
| six cube faces | `0x620001f8` (slots 0..5) |

Sixteen map-base registers exist (bank `0x62` bits 3..18, `CG_TXTMAP0BASEADD`..`CG_TXTMAP15BASEADD`),
and the kernel accepts a contiguous run of slots from slot 0; both the client and the kernel cap a
chain at 13 (`WC3C_TEX_MAX_LEVELS` / `WC_TEX_MAX_LEVELS`), which covers a 4096-wide base level — more
than the sampler can hold.

---

## 11.7 Targets

### 11.7.1 The target table

`__CGCreateTexture` produces the target-mode base **[VENDOR]**:

| GL target | target-mode base | maps | command-stream target | vertex-mode target field | coord components |
|---|---|---:|---:|---|---:|
| `GL_TEXTURE_1D` | `0x20000000` | 1 | *(lowered)* | `0x00050000` *(never emitted)* | 1 |
| `GL_TEXTURE_2D` | `0x20001000` | 1 | `WC3C_TEX_TARGET_2D` = 0 | `0x00060000` | 2 |
| `GL_TEXTURE_3D` | `0x20002000` | 1 | `WC3C_TEX_TARGET_3D` = 1 | `0x00070000` | 3 |
| `GL_TEXTURE_CUBE_MAP` | `0x10001000` *(emitter sends `0x10001050`, last map 5 in [7:4])* | 6 | `WC3C_TEX_TARGET_CUBE` = 2 | `0x00030000` | 3 |
| vendor 4D texture | `0x40003000` | — | not exposed | `0x00070000` | 4 |

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline uint32_t wc3c_tex_target_mode(uint32_t target)
{
	switch (target) {
	case WC3C_TEX_TARGET_2D:
		return 0x20001000u;
	case WC3C_TEX_TARGET_3D:
		return 0x20002000u;
	case WC3C_TEX_TARGET_CUBE:
		/* ... base map 0 in bits [3:0], last map 5 in bits [7:4] ... */
		return 0x10001050u;
	default:
		return 0;
	}
}
```

The cube base carries **last map 5** in bits [7:4], exactly the level count `__CGValidateTexture`
assigns a cube map — its six faces occupy six map slots. Leaving that nibble zero exposes only the
+X face.

### 11.7.2 1D

1D is lowered by userspace to a **height-one 2D map**. The vertex-mode field for a true 1D target is
`0x00050000` and the reference driver never emits it. See
[§11.9.4](#1194-an-axis-gl-does-not-have) for the wrap rule this lowering forces.

### 11.7.3 3D

A 3D texture is **one native volume map**: setup control `0x01002000`, 8x8x8 block geometry, three
coordinate components, and an R wrap field in the configuration word. The GL-visible ceiling is
**128 in each axis** and it is arithmetic, not policy: one map must fit the per-map upload ceiling,
and 128³ x 4 = 8 MiB fits 16 MiB while 256³ x 4 = 64 MiB does not
(`mesa/.../wildcat_screen.c`, `caps->max_texture_3d_levels = 8`).

### 11.7.4 Cube maps

A cube map is **six ordinary square 2D maps** of equal extent, format and border state, at
consecutive map slots 0..5 in +X, −X, +Y, −Y, +Z, −Z order — not a volume and not a hidden layout.
Both vendors produce that layout **[VENDOR]**: the RHEL3 `__CGValidateTexture` cube arm walks the six
faces at level stride `0x40`, requires an identical shape, and forms
`texture_frame_mask = -1<<base ^ -2<<5` — bits 0..5, consecutive — which `C3FillTextureFrame` turns
into `0x620001f8`; the Solaris `ogl_ifb_bind_texture_obj` cube arm emits `0x622001ff`, the same six
slots plus the three sampler registers and the border colour.

Correcting a header of `0x62888888` (bits 3, 7, 11, 15, 19, 23) to `0x620001f8` made all six faces
read back correctly from the glass in one native batch of twelve triangles **[HW]**. The bad value's
bits 19 and 23 sent faces +Z and −Z to the texture **colour key** and `CG_TXTSETUPCTRL` instead of map
bases — a reminder that a plausible-looking address header can be silently wrong on two of six faces.

**A mipmapped cube map is not representable on this silicon**, with three vendor citations
**[VENDOR]**: RHEL3's face walk reuses the level array (so a cube has no levels left); Solaris
*forces* the cube's max-level field to 0 in the target-mode word; and Solaris's cube allocation is
`texel * W * H * 6`, one level, six per-face allocations with a single LOD. The map slots are
faces-XOR-levels, and a cube spends them on faces. The client emitter refuses `levels > 1` on a cube
outright, and the GL driver diverts a draw that binds a cube view under a mipmap min-filter
(counted as `cube-mipmap=`), rather than silently sampling level 0 under a mipmap filter.

### 11.7.5 Non-power-of-two images and RECT

The configuration word carries only `log2` of each extent, so only powers of two up to 2048 are
describable:

```c
static inline int wc3c_tex_extent_valid(uint32_t v)
{
	return v && v <= 2048u && !(v & (v - 1u));
}
```

The GL driver reports `npot_textures = false` and pads anyway for the cases Gallium still produces:
an NPOT image is uploaded into the next power of two with the ordinary image in the top-left corner,
the remaining padding **edge-replicated** (so a LINEAR tap exactly on the last texel does not blend in
gaps), and the coordinates scaled. `PIPE_TEXTURE_RECT` coordinates arrive in texels, so they are
scaled by `1/pot` instead. **Cube direction coordinates are never rescaled** — rescaling them would
change face selection — so only the exactly-square, exactly-POT cube is native:

```c
/* mesa/.../wildcat_vbuf.c, wildcat_vbuf_sync_texture_unit() */
   s_scale = view->target == PIPE_TEXTURE_RECT ? 1.0f / (float)pot_w :
             target == WC3C_TEX_TARGET_CUBE ? 1.0f :
             (float)width / (float)pot_w;
```

The scale and bias are stored **per resident texture**, not per upload, so a residency hit recovers
the scale that belongs to the texture rather than the one the last upload happened to leave behind.
The vertex packer applies them after the projective divide
([§11.12.4](#11124-what-the-packer-does)).

### 11.7.6 Mirror wrap lowering

The sampler has no mirrored wrap mode. `MIRRORED_REPEAT` and the three mirror-clamp modes are lowered
by **prepending a reflected copy on the mirrored axis** and applying an affine coordinate scale and
bias, which turns `MIRRORED_REPEAT` into `REPEAT` and each mirror-clamp into its ordinary clamp. The
mirrored axes are part of the residency cache key, so two views of the same resource with different
mirror state get different storage. A cube map cannot take the scale — its coordinate is a
direction — so a cube under a mirrored wrap diverts (`cube-mirror=`; `glwccube`'s mirror arm).

---

## 11.8 Mip-mapping and LOD

### 11.8.1 One allocation and one upload per level

Each level is its own allocation and its own upload — that is the vendor's shape too **[VENDOR]**:
`C3RestoreMap` addresses `pTexture->map[lod].cougarMap[c].address` per level and issues one DMA each,
and `CGCreateTextureMap` takes a request whose `lod` field names the level being allocated. There is
no single strided image to place them in.

A level that cannot be allocated or uploaded **truncates** the chain rather than failing the texture:
the chain is contiguous from level 0 by construction, so a shorter one is a valid chain with a higher
minimum LOD.

### 11.8.2 What is refused

`wildcat_vbuf_mip_levels()` returns 1 (no chain) unless every one of these holds:

| Condition | Reason |
|---|---|
| the sampler asks for mipmapping (`min_mip_filter != NONE`) | a chain under a non-mipmap filter allocates levels nothing reads |
| the target is 2D, or 3D with `DRM_WILDCAT_FEATURE2_MIPMAP_3D` (ABI 1.95) | a cube spends its map slots on faces |
| the view is not `PIPE_TEXTURE_RECT` | |
| the image is **unpadded** (`pot_w == width && pot_h == height`, and `pot_d == depth` in 3D) | padding 12→16 at level 0 and 6→8 at level 1 are different fractions, and the driver carries one scale per unit |
| the view has more than one level | |
| the upload mode is the ordinary RGBA one, not the bitmap mask | a coverage mask has no meaning at a minified size |

One further refusal lives in the emitter and the kernel: **a chain on a cube target**. A chain
beside a second texture unit is taken (ABI 1.94, `DRM_WILDCAT_FEATURE2_TWO_UNIT_MIPMAP`): each unit
carries its own, as the vendor's per-unit texture frames do
([§11.11.5](#11115-what-the-reference-driver-accepts)). Without that feature a two-sampler draw
whose sampler asks for mipmapping over a multi-level view diverts (`two-unit-mipmap=`), because each
unit would bind level 0 alone.

**A 3D level halves its depth too** **[VENDOR]**: `__CGValidateTexture`'s completeness
walk halves width, height and depth for every target but the cube, and `__CGTexture3DBlocks`
sizes each level in 8×8×8 tiles from its own extents. Each level is a 3D allocation of
`wc_mip_extent(depth, i)` planes, read plane by plane and uploaded as one map; the kernel checks
the depth with the other two extents. `glwcmip` draws a 32×32×32 chain with r held at 0.5 and reads
levels 0..3 exactly **[HW]**. Without `FEATURE2_MIPMAP_3D` a mipmapped multi-level 3D view diverts
(`3d-mipmap=`).

### 11.8.3 Filter codes

The target-mode word's bits [10:8] are the min-filter code and bit [11] the mag-filter code
**[VENDOR]** (`__CGValidateTexture`: `minFilter < 0x2700 → table[minFilter & 1]`, else
`table[2 + (minFilter & 3)]`; the table is `{0, 0x100, 0x400, 0x500, 0x600, 0x700}` and the mag table
is `{0, 0x800}`):

| Code | Bits | GL min filter |
|---:|---|---|
| 0 | `0x000` | `NEAREST` |
| 1 | `0x100` | `LINEAR` |
| 2 | `0x400` | `NEAREST_MIPMAP_NEAREST` |
| 3 | `0x500` | `LINEAR_MIPMAP_NEAREST` |
| 4 | `0x600` | `NEAREST_MIPMAP_LINEAR` |
| 5 | `0x700` | `LINEAR_MIPMAP_LINEAR` |

The mag filter is the single bit `0x800`. The indices are the vendor table's own, so
`wc3c_tex_min_filter_bits()` is a transcription rather than a mapping of the driver's invention.

Gallium splits GL's single enum into an image filter and a mip filter, so the GL driver recombines
them the same way round — the mip filter is the outer choice.

### 11.8.4 The top-level nibble, and the per-draw/per-entry split

The target-mode word's bits [7:4] carry the **last** level, and the kernel requires it to agree with
the number of addresses actually supplied (5 for a cube's six faces, `addr_words - 1` otherwise), or
the sampler would be told about levels the header never bound.

The chain is **per-entry** state while the mip filter and the LOD range are **per-draw** sampler
state, so a residency *hit* must republish both. Getting that wrong is not subtle: one probe did one
upload and seven hits, only the upload carried the chain, and the other seven draws sampled the base
level with a non-mipmap filter **[HW]**. `wildcat_vbuf_mip_filter()` is therefore shared between the
hit path and the upload path, and it promotes the filter against `entry->levels` — never the
*requested* count, because the upload truncates the chain when the pool is full.

### 11.8.5 LOD range and bias

`GL_TEXTURE_MIN_LOD`/`MAX_LOD` become the LOD clamp of
[§11.6.5](#1165-the-lod-clamp). Gallium's sampler LODs are relative to the view's first level, which
*is* the entry's level 0, so no base-level term is added — unlike the vendor, whose configuration word
carries the true level-0 extents and therefore must add the base level. The upper clamp is additionally
capped against the resident chain: asking for a LOD past the last allocated level would sample an
allocation that does not exist.

**LOD bias is bits [23:15] of the target-mode word** **[VENDOR]**. `__CG3ComputeLODBias`
clamps `GL_TEXTURE_LOD_BIAS_EXT` to ±15.9375, takes `bias * 16` truncated toward zero as a signed
nine-bit S4.4 and keeps it in the unit's LOD-bias control bits; `__CGAddUsingTextureFrame`
ORs that into the setup-control word beside the target-mode word, which `C3FillTextureFrame` loads as
register 0 of the `0x62380007` sampler group, and `__CGLoadTextureFrames` reloads register
0 the same way per Cougar. Zero bias contributes no bits.

The reference driver sends the sampler's `lod_bias` — the unit's and the object's, as the state
tracker sums them — the same way on either unit (`wc3c_tex_lod_bias_bits()`;
`DRM_WILDCAT_FEATURE2_LOD_BIAS`, ABI 1.96). `glwcmip` biases quads whose own LOD is 1, 2 and 3 by
±1, +2, ±0.75 and −2.25, and two units at one LOD by +1 and −1: every level GL picks is the one the
engine samples **[HW]**. Without the feature, a draw the bias would change — a mipmapped sampler, or
one whose min and mag filters differ — diverts (`lod-bias=`).

### 11.8.6 The bank alternation rule

Consecutive mip levels belong in **alternate texture banks** ([§11.3.3](#1133-the-mip-level-bank-preference)),
so a trilinear fetch reads its two levels from two banks. The effect is a hardware one, and large.

Measured with the fill probe (`drm-wildcat/tests/glwcpace.c`, `-f 8 -x`: eight full-screen quads, a
256x256 mipmapped RGBA texture, `GL_MODULATE`, 1024x768) **[HW]**:

| texture state | repeats | Mpixel/s |
|---|---|---|
| untextured (also with depth test/write) | — | ≥ 236 |
| trilinear, magnified (level 0 only) | 1 | ≥ 236 |
| bilinear, no mipmaps | 1, 4 | ≥ 236 |
| bilinear + nearest mip | 4 | ≥ 236 |
| trilinear **minified**, levels packed into one bank | 4, 16 | 67 |
| trilinear **minified**, levels in alternate banks | 4 | **157** |

Trilinear minification — the only case that samples two levels — is the only one that costs anything,
and honouring the placement rule is 2.35x on it, flipped at runtime twice. On one game it was
+18–24% (30.6 → 36–38 fps) with the swap drain falling from 8.6 ms to 2.7 ms **[HW]**.

Two measurement traps, both real:

- **A game needs a fresh pool per arm.** After one run frees a few thousand allocations the free list
  is fragmented across both banks and the packed-low arm alternates by accident; two arms then read
  the same number back to back.
- **Pin the texture filter mode.** A game that archives `r_textureMode`-style cvars will silently keep
  a bilinear setting from a previous run, and a bilinear run measures nothing about trilinear.

### 11.8.7 What trilinear costs

Uploading the chain is nearly free; sampling it is not. Three arms of one binary, same session, same
boot, driven by the `WILDCAT_MIPMAP` A/B knob **[HW]**:

| `WILDCAT_MIPMAP` | fps | texels uploaded | SWAP |
|---|---:|---:|---:|
| 0 — no chain | 33.1 | 28789 KiB | 1.7 s |
| 2 — chain uploaded, **not** sampled | 32.6 | 37177 KiB | 1.6 s |
| 1 — chain uploaded and sampled | 30.1 | 37177 KiB | 5.3 s |

0.5 fps is the driver allocating and uploading every level; 2.5 fps is the engine spending longer per
frame fetching texels. Trilinear samples eight texels per pixel against bilinear's four, and at
1024x768 that is enough to make a textured game texture-fetch bound rather than CPU bound.

---

## 11.9 Wrap, clamp and border

### 11.9.1 The sampler's wrap codes

`__CGTextureWrapTable` verbatim **[VENDOR]**, placed in the configuration word at shifts 16 (S),
19 (T), 22 (R) and 25 (Q):

| Code | GL mode |
|---:|---|
| 0 | `GL_REPEAT` |
| 1 | `GL_CLAMP` |
| 2 | `GL_CLAMP_TO_EDGE` |
| 3 | `GL_CLAMP_TO_BORDER` |

All four are accepted by the kernel validator. The Q field exists but the reference driver never sets
it. The mirror modes have no code — see
[§11.7.6](#1176-mirror-wrap-lowering).

### 11.9.2 The second wrap encoding: the repeat mask

There is a **second, independent** wrap encoding on the geometry side, and its polarity is the
opposite of the sampler's. Register 166 (`WC_TC_LOAD_TEXTURE_WRAP_CONTROL` = `0x1c453002`) carries a
per-axis "**this axis is `GL_REPEAT`**" mask **[VENDOR]** (`__TC3ValidateTexturing` compares
`wrapS`/`wrapT` against `GL_REPEAT` = `0x2901`):

| Bit | Axis |
|---|---|
| `0x10` | S |
| `0x20` | T |
| `0x40` | R (3D only) |
| `0x80` | the vendor's fourth axis |

The nibble is shifted four bits per unit, and bit 31 is set once unit 1 is enabled. So `GL_CLAMP` on
an axis **clears** its bit here while **setting** a non-zero code in the configuration word; the two
encodings must not be conflated:

```c
/* drm-wildcat/wildcat_3d_client.h */
static inline uint32_t wc3c_tex_repeat_mask(uint32_t target, uint32_t wrap_s,
					    uint32_t wrap_t, uint32_t wrap_r)
{
	if (target == WC3C_TEX_TARGET_CUBE)
		return 0;
	return (wrap_s == WC3C_TEXWRAP_REPEAT ? 0x10u : 0u) |
	       (wrap_t == WC3C_TEXWRAP_REPEAT ? 0x20u : 0u) |
	       (target == WC3C_TEX_TARGET_3D &&
		wrap_r == WC3C_TEXWRAP_REPEAT ? 0x40u : 0u);
}
```

The packet is `{0x1c453002, mask, 0x00000008}`. Only **unit 0's nibble** reaches the geometry
lighting control (register 27, bits [7:4]): its producer is
`glc = (glc & 0xffffff0f) | (mask & 0xf0)`, so unit 1's bits and the `0x80000000` flag are masked
off there even though they do go out in register 166.

### 11.9.3 The border colour

A packed RGBA8 word with **R in the low byte**, produced by the same clamp-and-round routine the
vendor uses for the blend colour, the fog colour and the texture-environment colour
**[VENDOR]** (`__glColorToULONG`: each component clamped to [0,1] and rounded as
`x*255 + 0.5`, then R in bits [7:0], G [15:8], B [23:16], A [31:24]). It lands in register `0x20ad`
and is consumed when wrap code 3 is selected.

The GL driver applies the sampler view's swizzle to the border colour before packing it
(`wildcat_vbuf_border_color()`), so a swizzled view's border matches its texels.

### 11.9.4 An axis GL does not have

**An axis GL does not have must not be able to select the border.** A 1D texture is emulated as a
height-one 2D map, so the hardware samples it with whatever `t` the fragment carries — but GL ignores
`t` for a 1D target completely, and an application may leave anything in it. Taking `wrap_t` from the
sampler then returns the border colour for a texel that can only have come from the one real row
**[HW]**. `CLAMP_TO_EDGE` selects that row for every `t`, which is precisely what "ignored" must mean:

```c
   if (view->target == PIPE_TEXTURE_1D)
      wrap_t = WC3C_TEXWRAP_CLAMP_TO_EDGE;
```

The R axis has the identical problem in principle and is deliberately **not** touched: the client
emitter requires unit 1's `wrap_r` to be `REPEAT`, so forcing it would have the kernel reject every
two-unit submission, and there is no measured fault to weigh against that.

Where the hardware's border region *begins* is measured rather than assumed by
`drm-wildcat/tests/probe/glnativetexborder.c`: each axis is swept twice over the same geometry, once
with a `CLAMP_TO_EDGE` control whose visible texel-index transitions give the affine map from window
pixel to texture coordinate as the hardware computes it, and once with `CLAMP_TO_BORDER` whose
outermost non-border pixel is then converted through that same measured map.

---

## 11.10 Texture environments

### 11.10.1 The stage-load opcode

The environment is loaded by opcode **`0x6d`, `LoadTexStageRegisters`** — a distinct opcode with a
distinct framing. Its header is

```
0x6d << 24 | stage << 16 | register_mask       words = popcount(mask & 0xffff) + 1
```

and the mask is **sixteen** bits, where every bank load (`0x61`–`0x64`, `0x6e`) uses twenty-four
**[VENDOR]**: the Solaris DDX tracer's command-stream validator `process_cougar` counts
`hdr & 0xffff` for `0x6d` and `hdr & 0xffffff` for the banks (`andn o0, g2, o0` with
`g2 = 0xffff0000`). Stage `0xff` is broadcast — the RHEL3 kernel's own teardown word is `0x6dff0001`.

Four stage registers are defined:

| Index | Content |
|---:|---|
| 0 | the combine equation |
| 1 | RGB source/operand control |
| 2 | alpha source/operand control |
| 3 | the packed environment colour (`GL_TEXTURE_ENV_COLOR`) |

The reference driver emits **two five-word records unconditionally**, `0x6d00000f` for unit 0 and
`0x6d01000f` for unit 1, exactly as `__C3ValidateTexturing` does — its tail copies both packets and
advances the cursor by ten words *outside* the enabled arm.

> `GL_TEXTURE_ENV_COLOR` is the stage record's **fourth word** and is **not** the register pair named
> `CG_TXTENV` / `CG_TXTENVBLNDCLR` (`0x20b0`/`0x20b1`) **[VENDOR]**. That pair belongs to the
> single-unit fragment pipeline the reference driver does not transcribe; an exhaustive operand scan
> of both vendor programs finds no `0x63` word with its bit set in the RHEL3 kernel object at all.

### 11.10.2 The combine matrix

The three words are indexed by **(environment mode, legacy base format)** and are **not independently
interchangeable** **[VENDOR]** (`__C3ValidateTexturing`'s `GL_MODULATE`/`GL_REPLACE`/`GL_BLEND`
switch). Unit 0's values:

| Mode | Base format | combine | RGB operand | alpha operand |
|---|---|---|---|---|
| `MODULATE` | ALPHA | `0x80020000` | `0x00000081` | `0x00000021` |
| `MODULATE` | RGB, LUMINANCE | `0x80001000` | `0x00000021` | `0x00000081` |
| `MODULATE` | RGBA, LUMINANCE_ALPHA, INTENSITY | `0x80021000` | `0x00000021` | `0x00000021` |
| `REPLACE` | ALPHA | `0x80020000` | `0x00000081` | `0x00000082` |
| `REPLACE` | RGB, LUMINANCE | `0x80001000` | `0x00000082` | `0x00000081` |
| `REPLACE` | RGBA, LUMINANCE_ALPHA, INTENSITY | `0x80000108` | `0x00000081` | `0x00000081` |
| `BLEND` | RGB, LUMINANCE | `0x80081000` | `0x00183221` | `0x00000081` |
| `BLEND` | RGBA, LUMINANCE_ALPHA | `0x800a1000` | `0x00183221` | `0x00000021` |
| `BLEND` | INTENSITY | `0x810a1000` | `0x00183221` | `0x00183221` |
| `BLEND` | ALPHA | *(identical to `MODULATE` over ALPHA)* | | |
| `ADD` | RGB, LUMINANCE | `0x80001000` | `0x00008281` | `0x00000081` |
| `ADD` | RGBA, LUMINANCE_ALPHA | `0x80021000` | `0x00008281` | `0x00000021` |
| `ADD` | INTENSITY | `0x80021000` | `0x00008281` | `0x00008281` |
| `ADD` | ALPHA | *(identical to `MODULATE` over ALPHA)* | | |

`GL_BLEND` over `GL_ALPHA` is byte-for-byte the `GL_MODULATE` ALPHA row, and GL says the same — with
no colour in the base format, RGB stays at the fragment colour and the alphas multiply. `0x80000` is
the extra term the vendor ORs in for the colour-bearing `GL_BLEND` cases and `0x1080000` for
INTENSITY, on top of exactly the `GL_MODULATE` equation for the same format.

**`GL_ADD` keeps the `GL_MODULATE` combine equation** for every base format and changes only the
operand words: `0x8281` where `GL_MODULATE` has `0x21` for RGB, and for alpha only over INTENSITY
(the one base format whose alpha GL adds). Over ALPHA it is the `GL_MODULATE` triple unchanged, as
GL defines it **[VENDOR]** (`__C3ValidateTexturing`, the `envMode == 0x104` arm). `0x8281`
is the ADD operation itself. The same function's `GL_COMBINE` arm builds exactly `0x8281` for a
`GL_ADD` combine function at scale 1 with default operands, in its RGB function and in its alpha
function alike. So the word is witnessed three times. Because the combine words are MODULATE's, the
texture-control cascade that runs on the finished equation gives ADD the same answer it gives
MODULATE, and no other register moves.

**`GL_DECAL`** (the `envMode == 0x2101` arm) has words for the two base formats GL defines
it over, and no others **[VENDOR]**:

| Mode | Base format | combine | RGB operand | alpha operand |
|---|---|---|---|---|
| `DECAL` | RGB | `0x80001000` | `0x00000082` | `0x00000081` |
| `DECAL` | RGBA | `0x80601000` | `0x00183231` | `0x00000081` |

Over RGB it is the `GL_REPLACE` RGB triple. Over RGBA it is combine
`(unit | 8) << 9 | 0x80000000 | (unit | 8) << 18 | 0x400000` — the texture as both selectors, plus the
interpolate-by-texel-alpha term — which is `0x80641200` on unit 1. The texture-control cascade that
runs on the finished equation gives both units the same answer it gives `GL_MODULATE` (0 for unit 0,
`0x40000` for unit 1), so no other register moves. On the XVR-1200 both rows are exact, flat and
per-vertex colour alike, to within the one-level rounding of the alpha every mode shows **[HW]**
(`glwctexenv`). The `GL_COMBINE` family is still untranscribed and diverts
([§11.10.5](#11105-an-unrecognised-environment-must-divert)).

### 11.10.3 Unit 1's values

Each 4-bit source selector holds the unit index in its low two bits, with bit 3 marking "the source
is a texture", so **unit 1 reads its own texture** and the operand-control words carry no unit term
at all **[VENDOR]**. `__C3ValidateTexturing` builds the equation from two truncating `<< 9` shifts
whose pre-shift operands carry the unit index:

```
   (unit | 0xffc00008) << 9              contributes unit << 9   and 0x1000
   (unit * 0x20 | 0xff800100) << 9       contributes unit << 14  and 0x20000
```

The one exception is the `GL_REPLACE` RGBA/LA/I arm, which the vendor writes **unshifted**
(`unit | 0x80000008 | unit*0x20 | 0x100`), putting the same two fields at bits [1:0] and [5]. So
unit 1's combine word differs from unit 0's only by whichever of those two terms the arm carries --
`0x200` and `0x4000` in the shifted arms, `0x1` and `0x20` in the unshifted one:

| Mode / base format | unit 0 | unit 1 |
|---|---|---|
| `MODULATE`/`BLEND-ALPHA`, ALPHA | `0x80020000` | `0x80024000` |
| RGB, LUMINANCE | `0x80001000` | `0x80001200` |
| `MODULATE`, RGBA/LA/I | `0x80021000` | `0x80025200` |
| `REPLACE`, RGBA/LA/I | `0x80000108` | `0x80000129` |
| `BLEND`, RGB/LUMINANCE | `0x80081000` | `0x80081200` |
| `BLEND`, RGBA/LA | `0x800a1000` | `0x800a5200` |
| `BLEND`, INTENSITY | `0x810a1000` | `0x810a5200` |
| `ADD`, every base format | the `MODULATE` word for that format | the `MODULATE` word for that format |

Both the client emitter (`wc3c_tex_env_words_unit()`) and the kernel validator
(`wc_tex_env_words_valid_unit()`) hold the whole matrix, and the kernel accepts only these exact
triples.

### 11.10.4 Recovering the environment from a fragment program

Gallium has **no fixed-function texture environment**: the GL state tracker compiles `glTexEnv` into
the fragment program, against the texture's base format, and hands the driver a shader. The hardware
wants the vendor's `(mode, base format)` pair, and the base format is not recoverable from the
resource — the storage class follows the resource's channels, not the GL base format
([§11.4.5](#1145-what-the-reference-driver-stores)), and an ALPHA, LUMINANCE or INTENSITY image may
be stored as RGBA8 by the time it is bound. **The program is the only witness to either half.**

The reference driver therefore recognises the exact compiled programs. Twelve one-sampler shapes cover
`MODULATE`, `REPLACE`, `BLEND` and `ADD` over the six legacy base formats. Every one begins

```
    MOV TEMP[t], IN[coord].xyxw        (optional -- absent in the 2-instruction REPLACE form)
    TXP TEMP[t], TEMP[t], SAMP[u], 2D
```

and then:

| Environment | Tail |
|---|---|
| `MODULATE` RGBA/LA/I | `MUL OUT[0], T, P` |
| `MODULATE` RGB/L | `MUL OUT[0].xyz, T.xyz, P.xyz` ; `MOV OUT[0].w, P.w` |
| `MODULATE` ALPHA | `MUL OUT[0].w, T.w, P.w` ; `MOV OUT[0].xyz, P.xyz` |
| `REPLACE` RGBA/LA/I | *(the TXP writes `OUT[0]` directly)* |
| `REPLACE` RGB/L | `MOV OUT[0].xyz, T.xyz` ; `MOV OUT[0].w, P.w` |
| `REPLACE` ALPHA | `MOV OUT[0].xyz, P.xyz` ; `MOV OUT[0].w, T.w` |
| `BLEND` RGBA/LA | `LRP OUT[0].xyz, T.xyz, C.xyz, P.xyz` ; `MUL OUT[0].w, T.w, P.w` |
| `BLEND` RGB/L | `LRP OUT[0].xyz, T.xyz, C.xyz, P.xyz` ; `MOV OUT[0].w, P.w` |
| `BLEND` INTENSITY | `LRP OUT[0], T, C, P` |
| `ADD` RGB/L | `ADD T.xyz, T, P` ; `MOV_SAT OUT[0].xyz, T.xyz` ; `MOV OUT[0].w, P.w` |
| `ADD` RGBA/LA | `ADD T1.xyz, T, P` ; `MOV_SAT OUT[0].xyz, T1.xyz` ; `MUL OUT[0].w, T.w, P.w` |
| `ADD` INTENSITY | `ADD_SAT OUT[0], T, P` |

The three `ADD` rows were captured from `probe/glwctexenv` and are the only shapes that
saturate. `GL_ADD` over ALPHA compiles to the `MODULATE` ALPHA program, exactly as the vendor's
triple for it is `MODULATE`'s. With them native, `glwctexenv` passes every `GL_ADD` row and its
texture-program diverts fall from 16 to 6, the `GL_DECAL` and `GL_COMBINE` cases **[HW]**.

`GL_DECAL` compiles to two programs. Over RGB it is the `GL_REPLACE` RGB program
(`Cv = Ct`, `Av = Af`), already recognised, and that is also exactly the vendor's `GL_DECAL` RGB
triple. Over RGBA it is

```
LRP OUT[0].xyz, T.wwww, T.xyz, P.xyz     Cv = Cf(1 - At) + Ct At
MOV OUT[0].w, P.w                        Av = Af
```

which names no base format, so it is taken only when the sampler view is RGBA; over anything else,
where GL leaves `GL_DECAL` undefined, it diverts. `glwctexenv`'s texture-program diverts fall from
6 to 4 with it, the `GL_COMBINE` cases **[HW]**; `WILDCAT_TEXENV_DECAL=0` is the reference arm.

`T` is the sampled texel, `C` the environment colour and `P` the primary colour — which appears in
both spellings, a `COLOR` varying and the FS constant the state tracker folds `glColor4f` into when
it is set outside `glBegin`. The recogniser reports which, so the packer can supply the constant as a
flat colour. RGB and LUMINANCE compile to the *same* program, exactly as they share a hardware arm.

A tenth shape is `GL_MODULATE` with `GL_SEPARATE_SPECULAR_COLOR`:

```
   [MOV Tc, IN[tex]]
   TEX/TXP T0, Tc|IN, SAMP[u], 2D
   MOV T1.xyz, IN[COLOR1]
   MOV T1.w, IMM[0]                 (0,0,0,0)
   MAD OUT[0], T0, IN[COLOR0], T1
```

i.e. texel × primary + (secondary, 0). It is taken as MODULATE/RGBA with a flag, and the flag arms
**four** extra words, which the kernel takes together or not at all: geometry-mode bit `0x00040000`,
vertex-mode bit `0x00100000`, clip-output selector `0x94`, and the Cougar lighting stage's D0 word
`0x80000600` (`0x00000600` when the flag is clear) **[HW]**. Emitting any subset is refused. It is
accepted only for a lit, one-unit, 2D, FILL, unfogged, unclipped, non-multisampled, smooth-shaded
draw with two-sided lighting off. Anything else reading `COLOR[1]` keeps diverting.

Recognition results are memoised per shader variant (not per instruction count — several shapes are
the same length, and a length key hid four of them).

### 11.10.5 An unrecognised environment must divert

> **The `GL_MODULATE` fall-through trap.** If a one-sampler program counts as "expressible" whenever
> it samples, anything the recogniser does not match silently becomes `GL_MODULATE` with the base
> format guessed from the sampler view. Every `GL_ADD`, `GL_DECAL` and `GL_COMBINE` case then renders
> wrong, with no counter and no log line **[HW]**.

The divert gate therefore requires a one-unit program to be one of the read shapes; anything else diverts
to software, correct-and-slow, and is counted (`texture-program=`). Two carve-outs are owned
elsewhere and are checked *after* the recogniser fails; a third, `WILDCAT_TEXENV=0`, short-circuits
the gate before any recognition is attempted:

| Carve-out | Owner |
|---|---|
| a fog-tailed program | the fog gate — deciding it here would divert the fogged `GL_MODULATE` draws the fog matcher serves natively ([§11.15.3](#11153-fog-and-texture)) |
| the `glBitmap` mask shape | its own recogniser and upload mode ([§11.14.1](#11141-glbitmap-as-a-texture)) |
| `WILDCAT_TEXENV=0` | the A/B reference arm, which keeps the pre-recogniser fall-through on the *same build* |

The gate's own preconditions are asked the same way the draw path asks them, with the same primitive,
so the two cannot disagree.

**The same trap has an untextured twin [HW].** The native untextured path draws exactly one thing: the
vertex `COLOR` varying, or the single constant st/mesa folds `glColor` into. Taking every untextured
program for that pass-through draws a program that *computes* as the pass-through, or white when no
colour can be named: a `GL_COMBINE` whose sources are only the primary colour and `GL_CONSTANT`, for
instance. The ownership latch hides it, by keeping every draw after an earlier divert on the CPU
([§11.16.2](#11162-the-ownership-latch)). The gate therefore accepts an untextured program only as one `MOV` of the whole primary colour to the colour output,
and a constant only as the lone vec4 the flat-colour rule recovers
(`wildcat_vbuf_untextured_passthrough()`). Fog tails and the separate-specular sum keep their own
gates.

### 11.10.6 The teardown

`__C3ValidateTexturing` explicitly zeroes the combine equation for a unit with no bound texture, and
re-sending **both** stage records zeroed is what actually tears a unit down. Without it the unit keeps
sampling on a draw that carries no coordinate at all: an untextured triangle came out in texture
colours, varying per pixel — invisible under `GL_MODULATE` against a white texel, immediate under
`GL_REPLACE` **[HW]**.

That arm is reached **only** on a genuine enabled→disabled transition. Emitting it in a never-textured
context is a different thing entirely: the vendor's gate never opens there, and doing it anyway
stopped the triangle painting at all **[HW]**. Hence the three entry lengths of
[§11.13.1](#11131-cmd_state_texture).

### 11.10.7 GL_COMBINE and DOT3

`GL_COMBINE` (`ARB_texture_env_combine`, `ARB_texture_env_dot3`) is the same three stage words,
built field by field from the unit's combiner state instead of from a table **[VENDOR]**
(`__C3ValidateTexturing`, the `GL_COMBINE` (`0x8570`) arm).

**The combine word** carries one 9-bit control per argument, `0x80000000 | arg0 | arg1 << 9 |
arg2 << 18`:

| Bits of a control | Field | Values |
|---|---|---|
| [3:0] | the RGB source | 0 `GL_PREVIOUS`, 1 `GL_PRIMARY_COLOR`, 2 `GL_CONSTANT`, `8 \| unit` `GL_TEXTURE` / `GL_TEXTUREn` |
| 4 | the RGB operand reads the source's **alpha** (`GL_SRC_ALPHA`, `GL_ONE_MINUS_SRC_ALPHA`) | |
| [8:5] | the alpha source | the same selectors |

On stage 0 `GL_PREVIOUS` is the fragment colour. The fixed environments of
[§11.10.2](#11102-the-combine-matrix) are words of this layout too: `GL_MODULATE` over RGBA is
`arg0` previous and `arg1` the texture, and `GL_DECAL` over RGBA is
`INTERPOLATE(previous, texture, 1 − texture alpha)`. The host oracle
(`drm-wildcat/tests/check_wc3d_client.c`) checks that the COMBINE transcription writes exactly the
fixed `MODULATE`, `REPLACE`, `ADD` and `DECAL` triples for those states, so the two independent
transcriptions agree.

**The RGB and alpha words** hold the function, the scale and which arguments are inverted
(`GL_ONE_MINUS_*`). They are not independent fields: the arm picks each from a small decision tree
per function, comparing the scale against 1.0, 2.0 and 4.0. With `invN` meaning argument *N* is
inverted:

| Function | Scale 1 | Scale 2 | Scale 4 |
|---|---|---|---|
| `REPLACE` | `0x81` (inv0 `0x30081`) | `0x80081` (inv0 `0xb0081`) | `0x90081` (inv0 `0xc0081`) |
| `MODULATE` | `0x21` (inv0 `0x30021`) \| inv1 `0x180000` | `0x21` (inv0 `0x30021`) \| (inv1 ? `0x200000` : `0x80000`) | `0x10021` (inv0 `0x40021`) \| (inv1 ? `0x200000` : `0x80000`) |
| `ADD` | `0x8281` (inv0 `0x38281`) \| inv1 `0xc00000` | as scale 1, \| `0x2080000` | `0x18281` (inv0 `0x48281`) \| (inv1 ? `0x1000000` : `0x400000`) \| `0x2080000` |
| `SUBTRACT` | `ADD`'s words \| `0x1000` | | |
| `ADD_SIGNED` | base \| `0x10000000` | base | base \| `0x2080000` |
| `INTERPOLATE` | `0x3231` (inv0 `0x33231`) \| inv1 `0xc00000` \| (inv2 ? `0x180000` : `0x6000000`) | `0x13231` (inv0 `0x43231`) \| (inv1 ? `0x1000000` : `0x400000`) \| (inv2 ? `0x180000` : `0x6000000`) | as scale 2 but \| (inv2 ? `0x2200000` : `0x8080000`) |
| `DOT3_RGB`, `DOT3_RGBA` | `0x302d0021` whatever the scale and operands | | |

`ADD_SIGNED`'s base is `0x8281` without inv1, `0x9281` with inv1 alone, `0x8291` with both, ORed
with `0x1410000` without inv0, `0x1440000` with inv0 alone and `0x1050000` with both. Under
`GL_DOT3_RGBA` the alpha word is the RGB word and `GL_COMBINE_ALPHA` is not read.
`wc3c_tex_combine_operand_word()` (client) and `wc_tex_combine_operand_word()` (kernel) are the
transcription; the kernel accepts a COMBINE triple only when both words are in the tree's image and
every source names a bound unit (`DRM_WILDCAT_FEATURE2_TEXENV_COMBINE`, ABI 1.93;
`texenv_combine=0` refuses them).

**`GL_DOT3_RGB` under `RGB_SCALE` 2 or 4 has no word.** GL 1.3 scales the dot product like any
other function, and the arm writes the unscaled word for it, so the reference driver does not take
that state to the engine. **Nor does a DOT3 with one inverted operand:** the DOT3 word carries no
inversion, and the engine takes the dot product of the uninverted arguments **[HW]**
(`glwccombine`). Two inverted operands cancel and are drawn as the plain DOT3.

**Recovering the state from the program.** The state tracker compiles `GL_COMBINE` through NIR and
the shape of what reaches the driver moves with every function, source, operand and scale. The
reference driver therefore reads such a program by what it **computes**
(`wildcat_vbuf_texenv_combine_program()`): it evaluates the program on sixteen fixed input vectors
— texel, primary colour, constants — and searches every configuration the arm can write, evaluated
as GL defines it, for one that agrees on all of them, RGB and alpha separately. The constant slots
the program reads are the environment colour and, when the state tracker folded a constant
`glColor` into one, the primary colour; with two slots both assignments are tried. A program the
evaluator does not know (fog, the secondary colour, a discard, any opcode outside the ALU subset
fixed function uses) or no configuration matches is diverted, as before. The reader runs only after
every shape of [§11.10.4](#11104-recovering-the-environment-from-a-fragment-program) has failed, so
none of those programs changes. `WILDCAT_TEXENV_COMBINE=0` is the reference arm.

**The evaluator never looks at a coordinate** — the texel is an input of its own — so what it reads
is only sound if the engine samples where the program does. The decode therefore requires every
component a sample uses (s and t, q for a projective sample, r in 3D and on a cube) to be that same
component of one input, read directly or through the latest `MOV` into the temporary. That is every
form the state tracker writes (`IN.xyxw` moved for a 2D `TXP`, `IN` itself in 3D, `IN.xyzz` on a
cube) and a swizzled or computed coordinate fails closed (`wc_fs_eval_coord()`). The unit's
coordinate must also be its own texture coordinate, which is what the vertex path sends it.

A `glTexCoord` set outside `glBegin` reaches the program as a **folded constant** (`MOV TEMP[0],
CONST[0][1].xyxw`) and the program has no texture-coordinate varying, so both vertex paths send that
unit `s = t = 0` **[HW]**. Such a program is taken for one unit and only while the constant samples
at (0, 0), read per draw (`wildcat_vbuf_texenv_coord_ok()`); any other folded coordinate diverts.
`ext_texture_env_combine` draws with the default coordinate, so its programs stay on the engine;
`glwccombine`'s last section draws four folded coordinates over a four-quadrant texture, and only
(0, 0) is drawn natively.

---

## 11.11 The two texture units

### 11.11.1 The unit index is the Cougar index

In multitexture mode the texture unit index **is** the Cougar index **[VENDOR]**:
`C3TexSetMasks` takes `allocMask = loadType & 0xff = 1 << unit` on its multitexture arm, and
`__CGLoadTextureFrames` routes unit 0's sampler registers with `0x5c000001` and unit 1's with
`0x5c000002`.

The consequence is the one worth designing around: **a single-texture pass already uses both Cougars**
over a column-split framebuffer, so two units do not halve fill. Measured, two units cost about 2x per
pixel and draw half the fragments, so total fill time is unchanged — multitexture is **fill-neutral**
**[HW]**. On one workload single-pass multitexture is a clear win; on another it is break-even. What
it buys is CPU: half the vertices, draws and state changes.

Because the reference driver keeps its mirrored texture residency (one address space, both Cougars
holding the same texels), each Cougar can serve whichever image its unit names — no per-Cougar
allocation is needed.

### 11.11.2 The routing words

| Word | Value | Where |
|---|---|---|
| pipeline routing, one unit | `0x54ff00ff` | word 4 of every state envelope |
| pipeline routing, two units | `0x540800ff` | ditto |
| register-load routing, broadcast | `0x5c000003` (both Cougars) | before the sampler group, one unit |
| register-load routing, per unit | `0x5c000001` / `0x5c000002` | before each unit's sampler group |
| register-load routing, restore | `0x5c0000ff` | after the last group |

The two-unit pipeline word is doubly witnessed **[VENDOR]**: `__C3ValidateTexturing` rewrites the
context's copy as `(old & 0xff00ffff) | 0x00080000` exactly when unit 1's texture is consumed, and the
kernel's `C3FillTextureFrame` independently picks `0x54080000` on its `loadType & 0x1000` arm.

> **The routing word is SHARED state.** Appending a later block that carries the broadcast word while
> unit 1 is live leaves unit 0 sampling correctly and unit 1 contributing nothing — the quad still
> draws, so nothing looks broken **[HW]**. Every block that carries this word must compose the same
> value; `wc3c_route_word(units)` exists so there is one place that decides.

### 11.11.3 The rest of the two-unit state

| Register / packet | One unit | Two units |
|---|---|---|
| vertex mode bit `0x20` | clear | **set** |
| texcoord function (register 51, `0x1c019801`) | `0xa0` | **`0xa6`** |
| unit 0 texture matrix (registers 94..109, `0x1d02f010`) | not sent | **sent, identity** |
| unit 0 texgen selectors (registers 110..113, `0x10837004`) | not sent | **sent, all `0xa8`** |
| unit 1 texture matrix (registers 130..145, `0x1d041010`) | — | **sent, identity** |
| unit 1 texgen selectors (registers 146..149, `0x10849004`) | — | **sent, all `0xa8`** |
| register 166 wrap control | unit 0 nibble | + unit 1 nibble << 4, + bit 31 |
| packed-vertex selector (register 58, `0x1c01d001`) | `0x1b` | **`0x21`** |
| clip output functions (`0x1c40f002`, a front/back pair) | `0x91` (`0x93` flat) | **`0x96`** (`0x97` flat) |

Two units add exactly **one bit** to the vertex mode, because the target term is idempotent for two 2D
units. The matrix and texgen blocks become unconditional because the wrap mask gains `0x80000000` the moment
unit 1 is enabled, which makes both units' changed-mask gates fall through **[VENDOR]**; with one unit and no
texgen, `0xa0` means "no texgen, identity matrix" and the hardware consults neither register block
under it, proved by a hardware bisect **[HW]**. `0xa6` is a different microcode selector that no
bisect covers, so the two-unit stream follows the vendor and sends all four blocks.

### 11.11.4 Culling with two units

Routine `0x22` is necessary and **does not cull by itself**. The other half is the per-face cull
register `{0x1c413002, front, back}`, where `0xc6` discards the face **[VENDOR]**
(`__TC3ValidateSystem`). Measured every way: routine alone → both windings draw; register
alone → both draw; **together → culls**; `0xc6` in both slots → nothing drawn **[HW]**. With **one**
unit the register is inert, because routine `0x1b` carries the test in microcode — which is why the
texture block emits the pass-through pair unconditionally and a two-unit culling stream *replaces* it
afterwards, keeping every single-unit stream byte-identical.

The slot polarity had to be measured as well: the literal reading of the vendor's field names culls
the wrong face, because the client's front-face flag is the device-space inverse of the vendor's
front-face state.

### 11.11.5 What the reference driver accepts

The two-unit path is deliberately narrow, and each restriction has a reason:

| Restriction | Reason |
|---|---|
| both units 2D | the vertex mode's target term must be idempotent |
| unit 1's `wrap_r` must be `REPEAT` | the emitter's own validation; nothing sends anything else |
| `MESA_PRIM_TRIANGLES` only | the four-coordinate layout and the per-attribute stream exist on no other primitive |
| the recognised two-sampler programs, or one read by what it computes | an environment the program does not pin cannot be sent |
| unit 1 alone is lowered onto unit 0 | a lone unit 1 is not a state the emitter builds; lowering keeps the byte-identical single-unit stream |

Three two-sampler families are recognised: a **both-units MODULATE** form (7 instructions for the
RGBA/RGBA arm, 8 for RGB/RGB and mixed RGBA/RGB arms — the alpha handling is what pins each unit's
base format, not the resources), a
**REPLACE base × MODULATE lightmap** form with the colour folded into a constant, and the **fogged
two-unit MODULATE prefix** (`wildcat_vbuf_two_unit_fog_program()`), whose environment half is the RGB
modulate arm and whose fog half the fog matcher reads again ([§11.15.3](#11153-fog-and-texture)) —
that third shape is why fog with two units is native at all. The second is
byte-exact only when unit 0's bound view has no alpha channel, because its instruction 5 discards
unit 0's sampled alpha while the engine's product would carry it — so the call site checks the view
(`wildcat_vbuf_two_unit_alpha_ok()`).

The mixed arm was captured from ioquake3's q3dm0 gameplay **[HW]**:

```text
MUL TEMP[0],     TEMP[0],      IN[COLOR]  # unit 0 multiplies RGBA
MUL OUT[0].xyz,  TEMP[1].xyz,  TEMP[0].xyz
MOV OUT[0].w,    TEMP[0].w                # unit 1 passes that alpha
```

It maps directly to MODULATE/RGBA on unit 0 (`alpha_operand = 0x21`) followed by MODULATE/RGB on
unit 1 (`alpha_operand = 0x81`). The old recogniser required one base-format answer for both units,
diverted this one material after tens of thousands of native draws, and the resulting software
depth write made every later depth-tested draw follow softpipe. With per-unit base formats and the
user-clip `0x24` per-attribute fix, the final 1024x768 q3dm0 run completed 5,945 frames in 182.3
seconds. It kept 695,811 draws (25,814,959 triangles) on hardware T&L with zero draw-module
fallbacks, zero dropped native batches, no software diversion, no new kernel rejection, and a
responsive display **[HW]**.

A fourth family is **MODULATE × ADD** (`DRM_WILDCAT_FEATURE_TEXENV_ADD`). ioquake3 builds it when
it folds an additive shader stage into a multitexture pass, which needs multitexture on and `GL_ADD`
available. Quake III: Team Arena uses it everywhere; unrecognised, that program diverts, and the
ownership latch drags the whole game onto the CPU ([§11.16.2](#11162-the-ownership-latch)). It was captured from the live game:

```text
MUL TEMP[0],          TEMP[0],  IN[COLOR]   # unit 0 multiplies RGBA
ADD TEMP[1].xyz,      TEMP[1],  TEMP[0]     # unit 1 adds its texel's RGB
MOV_SAT OUT[0].xyz,   TEMP[1].xyz           # the combiner's clamp
MOV OUT[0].w,         TEMP[0].w             # unit 1 passes unit 0's alpha
```

It maps to MODULATE/RGBA on unit 0 followed by ADD/RGB on unit 1 (`0x80001200`, `0x8281`, `0x81`;
[§11.10.2](#11102-the-combine-matrix)). When unit 0's texture is RGB too, the state tracker fuses
the product and the sum and the vertex alpha passes straight through:

```text
MAD TEMP[0].xyz,      TEMP[0].xyz, IN[COLOR].xyz, TEMP[1].xyz
MOV_SAT OUT[0].xyz,   TEMP[0].xyz
MOV OUT[0].w,         IN[COLOR].w
```

That is MODULATE/RGB on unit 0 and the same ADD/RGB on unit 1. Team Arena emits both forms, and
recognising only the first left the second diverting often enough to trip the latch. Only these two
exact programs are taken (`wildcat_vbuf_two_unit_add_shader()`).

`glnativemultitex`'s sixth and seventh frames check them. Two channels each carry one unit's ramp,
and the third reads `0xc0 + 0xc0`. The hardware returns `0xff`, the clamped sum; MODULATE would give
`0x91` **[HW]**. On Team Arena's `mpteam1` the unpatched stack diverted 100 programs, latched and
drew 129 frames in two minutes. With both forms it diverted none and drew 592 frames (map load
included), with 67,846 draws on the geometry engine **[HW]**.

**Each unit carries its own mip chain** (ABI 1.94) **[VENDOR]**: on the multitexture arm
`C3FillTextureFrame` builds one frame per unit (`loadMask = 1 << unit`), each with that
texture's address header (`0x62000000 | 8 << lod` per required level) and one address per level,
and `__CGLoadTextureFrames` then reloads each Cougar's register 0 with its own texture's
the target-mode word — which carries that texture's top level and filters. The reference driver's
entry does the same: unit 1's sampler group follows unit 0's last address and carries its own
target-mode word (top level, min and mag filter), LOD clamp, header and addresses, so the entry
is `39 + levels0 + levels1` words (41 when both are single-level).
`glwcmip` gives each level of each texture its own colour and the two units textures of different
sizes, so one quad must make the units pick different levels: every level on one unit and every
pair on two is exact, and trilinear halfway between levels reads GL's value **[HW]**.

**Every other two-sampler program is read by what it computes** (ABI 1.93,
`wildcat_vbuf_two_unit_env_program()`), the way [§11.10.7](#11107-gl_combine-and-dot3) reads one
sampler, with a texel per sampler. Unit 0 is searched over the vendor's fixed environments — each
mode and base-format class its matrix has a distinct triple for, thirteen — and, for each, unit 1
over every `GL_COMBINE` configuration, with `GL_PREVIOUS` on unit 1 being unit 0's result on the
same input vector. Unit 1's fixed environments are among those configurations (the host oracle
checks the fixed triples are COMBINE words), so a two-unit `GL_BLEND`, `ADD`, `DECAL` or `REPLACE`,
a `GL_COMBINE` on unit 1 beside a fixed unit 0 — Quake II's overbright lightmap (`REPLACE`, then
`MODULATE` × 2 or × 4), a detail texture's `ADD_SIGNED` — are all one search. The constants the
program reads are tried as either unit's environment colour and, with no colour input, as the
folded `glColor`, which the flat-colour rule then supplies. A sampler the program never samples (a
unit 1 that replaces whatever unit 0 made) takes the other unit's coordinate; a folded coordinate
on either unit diverts. Unit 0 as a `GL_COMBINE` of its own is not searched.

`glwccombine`'s two-unit section draws each fixed environment over every base format on unit 0 and
each fixed environment or a `GL_COMBINE` state on unit 1, flat and per vertex: all 45 states are
exact natively and 53 two-sampler programs are read. The probe's 27 remaining texture-program
diverts are the scaled or inverted DOT3 the engine has no word for and the folded coordinates off
(0, 0) **[HW]**.

---

## 11.12 Texture coordinates in the vertex

### 11.12.1 The packed layouts

The Vertex packet's format word (the "IVA" word) names the layout
(`drm-wildcat/wildcat_cougar_regs.h`):

| Word | Layout | Floats |
|---|---|---:|
| `0x70003400` | `[r,g,b, x,y,z]` | 6 |
| `0x70004400` | `[r,g,b,a, x,y,z]` | 7 |
| `0x70013400` | `[s,t, r,g,b, x,y,z]` | 8 |
| `0x70014400` | `[s,t, r,g,b,a, x,y,z]` | 9 |
| `0x7001b400` | `[s,t,p, r,g,b, x,y,z]` — 3D and cube | 9 |
| `0x7001c400` | `[s,t,p, r,g,b,a, x,y,z]` | 10 |
| `0x70023400` | two units: `[s0,t0,s1,t1, r,g,b, x,y,z]` | 10 |
| `0x70024400` | two units: `[s0,t0,s1,t1, r,g,b,a, x,y,z]` | 11 |
| `0x70013c00` | lit: `[s,t, r,g,b, nx,ny,nz, x,y,z]` | 11 |
| `0x70014c00` | lit: `[s,t, r,g,b,a, nx,ny,nz, x,y,z]` | 12 |
| `0x7001bc00` | lit: `[s,t,p, r,g,b, nx,ny,nz, x,y,z]` | 12 |
| `0x7001cc00` | lit: `[s,t,p, r,g,b,a, nx,ny,nz, x,y,z]` | 13 |

There is no position-only layout: the kernel's stride derivation
(`wc_vertex_mode_stride()`, `drm-wildcat/wildcat_main.c`) starts at **six** floats — colour and
position — and adds one for alpha, two or four for texture coordinates, and three for a 3D or cube
coordinate, so every packed vertex carries a colour.

Attribute order inside a packed vertex is **texcoord, colour, normal, position**. Bit `0x800` is the
normal bit: every lit layout sets it (`0x70013400` → `0x70013c00`), which is what makes room for the
three normal floats. The word's remaining fields are not fully decoded: bit 16 tracks a 2f texcoord
and bit 17 a second unit, but the nibble at [15:12] moves 3 → 4 when the colour carries alpha (the
stride's `WC_TC_VERTEX_MODE_ALPHA_OUTPUT` term), which is a field rather than a flag — so these stay
proved words.

### 11.12.2 A packed vertex carries exactly ONE coordinate set

The four-component packed code is **one projective `(s,t,r,q)`**, not two `(s,t)` pairs. Measured
**[HW]**: with the fourth float at 1.0 the half-texture boundary crosses a quad once; at 0.5 it
crosses three times, because `s/q` then covers 0..2 and wraps. **Unit 1 receives no per-vertex
coordinate at all.** It cannot be rescued through unit 1's texture matrix either: with `q` pinned at 1
only three independent values remain.

### 11.12.3 The per-attribute stream

A second coordinate set requires the vendor's per-attribute vertex stream
(`CMD_PRIM_TRIANGLES_ATTR`): **one command per attribute per vertex**, in the vendor's own order —
unit 0's coordinate, unit 1's coordinate, colour, position **[VENDOR]**
(`__TCDrawArraysGeneric`). The command words come from tables read out of the vendor image:

| Command | Meaning |
|---|---|
| `0x30002002` | texture coordinate, set 0, two components |
| `0x3000f002` | texture coordinate, set 1, two components |
| `0x30004003` / `0x30004004` | colour, three or four components |
| `(exec_word & 0x8ffffbfe) \| 0x70000401 \| 1` | position, one vertex |

The coordinate set is bits [15:12] of the command word: `0x2` for set 0 and `0xf` for set 1,
confirmed against the two literal stores in `__TCMultiTexCoord2f`. There is no total vertex count
anywhere; the primitive ends at `0x61c00000`.

The stream carries the same float layout as the packed two-unit form
(`[s0,t0,s1,t1,r,g,b(,a),x,y,z]`), so a caller can switch emitters without repacking. Note that the
per-attribute payload is **interleaved with command words**, so it cannot use the zero-copy
pre-swapped payload path the packed emitters use — its floats are host-order values the emitter
converts, and packing them pre-swapped is an accepted-but-blank draw.

### 11.12.4 What the packer does

The draw module's vertex has position, colour, then one coordinate per live unit; the hardware wants
the coordinates **first**, in hardware-unit order. The packer reorders them and applies the projective
divide and then the POT scale and bias, per unit:

```c
/* mesa/.../wildcat_vbuf.c */
         /* s/q before the POT scale; see wildcat_vbuf_rcp_q(). */
         const float rq = have ? wildcat_vbuf_rcp_q(c[3]) : 1.0f;
         ...
         wildcat_pack_float(&o[0], have ?
                            c[0] * rq * wvr->tex_s_scale[u] +
                            wvr->tex_s_bias[u] : wvr->tex_s_bias[u]);
```

Only a lone 3D or cube unit has a third component, so it cannot collide with unit 1's pair.

### 11.12.5 The texture matrix and texgen

The texture matrix is **identity only**. `glMatrixMode(GL_TEXTURE)` is not implemented above this
level, so the only matrix ever emitted is the identity — sent unconditionally with two units, and with
one unit only when texgen is live.

Texture-coordinate generation is a geometry-engine feature and belongs to
[chapter 9](09-geometry-engine.md). What matters here: the four per-coordinate function codes go to
registers 110..113 as `{0x10837004, S, T, R, Q}` with `0xa8` meaning "no generation, take this
coordinate from the vertex", and the texcoord-function register 51 selects the routine
(`0xa0` plain, `0xa4`/`0xa5` for texgen forms, `0xa6` for two units). Any texgen also promotes the
packed-vertex selector to `0x21` and the coordinate count to three.

---

## 11.13 The command entries and the validation contract

### 11.13.1 `CMD_STATE_TEXTURE`

`DRM_WILDCAT_CMD_STATE_TEXTURE` = 13. **The entry header carries its own length**: the low bits are
the word count minus four (`WC_CG_PACKET_HEADER(n - 4)`). Four forms:

| Words | Form |
|---:|---|
| 10 | **never textured** — the vendor's gate never opens, so no `0x6d` record is sent at all; envelope, routing, geometry mode |
| 20 | **the enabled→disabled teardown** — both `0x6d` records re-sent zeroed, then the geometry mode |
| 30 + addresses | **one unit**: 31 for a single level, 36 for a cube (six faces) or a six-level chain, up to 43 for a thirteen-level chain |
| 39 + addresses of both | **two units**: 41 with a single level each, up to 65 with two thirteen-level chains |

Word layout of the enabled one-unit form (offsets from the entry start):

| Offset | Word |
|---:|---|
| 0 | `0x00400000 \| (n - 4)` |
| 1..3 | `0x5b000002`, `0x5a000000`, `0x53000000` |
| 4 | `0x54ff00ff` (or `0x540800ff` with two units) |
| 5..9 | `0x6d00000f`, combine, RGB operand, alpha operand, environment colour — unit 0 |
| 10..14 | `0x6d01000f` and unit 1's four words (all zero without a second unit) |
| 15 | `0x5c000003` (or `0x5c000001` with two units) |
| 16 | `0x62380007` |
| 17..22 | target mode, configuration, LOD clamp, 0, 0, border colour |
| 23 | the address header |
| 24… | one address per set header bit, ascending |
| *(two units)* g = 24 + unit 0's addresses | `0x5c000002`, `0x62380007`, unit 1's six sampler words (its own target mode, configuration, LOD clamp, 0, 0, border), unit 1's address header, one address per set bit |
| tail | `0x5c0000ff`, `0x61000001`, geometry mode |
| n−3..n−1 | `0x00400002`, `0x5a000001`, `0x5b000001` |

Lengths are ambiguous once mip chains exist, so the form is read from words rather than from a
table:

- **two units or one** — word 4, the route: `0x540800ff` names two units at any length.
- **36 on one unit** is either a cube or a six-level chain — separated by the target-mode word,
  which is parsed first.

### 11.13.2 The kernel's validation contract

`wc_check_cmd_entry()` is the real definition of what a client may send. For an enabled texture entry
it requires, in order:

1. the exact envelope, wait and routing words, and the routing word to agree with the unit count;
2. a target-mode word whose fixed part is one of `0x20001000`, `0x20002000`, `0x10001000` (filters and
   the top-level nibble come out of the comparison and are checked separately);
3. an address header that is a `0x62` opcode with bits [2:0] clear, whose set slots form a
   **contiguous run from slot 0**, at most 13 of them — or exactly `0x620001f8` for a cube;
4. `n == 30 + addr_words` for a one-unit entry;
5. the top-level nibble equal to `addr_words - 1` (or 5 for a cube);
6. **every address resolved against a live allocation owned by the submitting file**, with the right
   target — the ownership check is what stops one client sampling another's storage;
7. cube faces equal and **square**; mip levels exactly half their predecessor, floored at one
   (`wc_mip_extent()`) — which is what stops a chain naming unrelated allocations;
8. both `0x6d` headers exact, unit 0's triple in the accepted matrix, unit 1's either in the matrix
   (two units) or all zero (one unit); the environment colour is unconstrained, being four clamped
   bytes that reach only the combiner;
9. the configuration word's **non-wrap** fields equal to the live allocation's real extents and
   `textureMemoryFormat` (`~0x001b0000` for 2D/cube, `~0x00db0000` for native 3D, which also
   exposes R), every level and cube face being of the same storage;
10. a valid LOD clamp, zero colour key and misc control, and the exact tail words;
11. two units: unit 1's target mode `0x20001000` with only the two filter bits free, its LOD clamp
    fully open, and its own live 2D allocation with matching extents and format;
12. no chain beside a second unit (`unit1 && addr_words != 1` is refused).

A mip chain is refused alongside a second unit and on a cube target in the client emitter as well —
in both cases two different meanings would compete for the same map slots, and no vendor stream
combines them, so there is nothing to validate against.

### 11.13.3 `CMD_STATE_TEXCOORD`

`DRM_WILDCAT_CMD_STATE_TEXCOORD` = 18, in two forms:

| Words | Form | Contents |
|---:|---|---|
| 22 | one unit, texgen | `{0x1d02f010, identity 16}` then `{0x10837004, S, T, R, Q}` |
| 44 | two units | both units' identity matrices and both units' `0xa8` selector quads |

The 22-word form requires exactly one bound unit; codes are `S`,`T` from
`{0xa8, 0xab sphere, 0xac normal, 0xad reflection}`, `R` from `{0xa8, 0xac, 0xad}` (GL refuses sphere
on R), and `Q` must be `0xa8`. All-`0xa8` is the off-transition restore. The 44-word form requires two
bound units and accepts only the identity matrix and `0xa8`. The plane registers 114..129 are never
sent: with no linear coordinate the vendor's own plane count is zero.

---

## 11.14 Pixel operations that ride the texture machinery

### 11.14.1 glBitmap as a texture

The state tracker implements `glBitmap` as a sampled R8 mask with a `KILL_IF` for a zero sample and a
constant saved raster colour. The fixed-function pipeline cannot execute that shader, so the upload
path rewrites the mask into a texture instead:

```c
/* mesa/.../wildcat_vbuf.c, wildcat_vbuf_unpack_plane() */
               /* st stores the transparent background as 0xff.  The matched
                * shader computes sample.x != 0 and KILL_IFs its negation, so a
                * zero sample is the set bitmap bit that survives. */
               const uint8_t mask = p[0] ? 0 : 255;

               p[0] = p[1] = p[2] = 255;
               p[3] = mask;
```

The environment is deliberately **RGBA `GL_MODULATE`** whatever the program says, so the saved raster
colour passes through the combiner; the discard becomes an alpha compare
(`alpha_func = GREATER`, `alpha_ref = 0`). A bitmap beside a user alpha test
(two predicates would need one register) or blending (the mask occupies alpha)
diverts to softpipe before either native draw path. On an RGB-only target alpha is not stored,
so a plain bitmap uses alpha purely as an internal coverage carrier and forces
vertex alpha to 1. The full `glwcbitmap` pixel probe covers both diverts and a
plain native bitmap.

On an alpha-bearing target the modulated alpha is coverage × raster alpha, and the Cougar
truncates the vertex alpha to 8 bits **[HW]**:
- 0.003921 becomes 0;
- the float nearest 1/255 and 0.0078 store `01`, and 0.008 stores `02`;
- 0.5 stores `7f`, where softpipe rounds to `80`.

So a raster alpha below 1/255 would fail `GREATER 0` for every set bit, and the bitmap would draw
nothing. Piglit `fbo-scissor-bitmap` draws in `{r, g, b, 0}`. Both native paths read the raster
alpha from the batch's first vertex just before the fragment state (`st_draw_quad` gives all four
the same colour). Below 1/255 the vertex alpha carries the coverage alone, as on an RGB target, and
the blender stores the rest: RGB `ONE`/`ZERO`, alpha `ZERO`/`ZERO`. So the bitmap is drawn in the
raster RGB with alpha 0. GL rounds, so for alpha in [0.5/255, 1/255) it stores 1, the same one-step
truncation as the plain path at 0.5. This holds for an RGBA8 FBO and an alpha-visual window alike.

### 11.14.2 glDrawPixels while texturing

`glDrawPixels` with a texture bound compiles to **two samplers** — the application's texture sampled
at a *constant* coordinate, modulating the pixel rectangle:

```
   0: MOV TEMP[0], CONST[0][0].xyxw
   1: TXP TEMP[0], TEMP[0], SAMP[0], 2D
   2: TEX TEMP[1], IN[0].xyyy, SAMP[1], 2D
   3: MUL OUT[0], TEMP[0], TEMP[1]
```

The two-unit evaluator now recognises this computed shape. It reads the fixed coordinate from
the mapped fragment constant, requires finite s/t and q=1, and folds s/t into the application's
sampler scale and bias. The pixel rectangle keeps its independent varying coordinate. Both the
draw-module packer and the hardware T&L packer emit the fixed coordinate; unsupported constant
shapes still divert. The unused R wrap of the second 2D sampler is set to REPEAT, as required by
the validated two-unit frame. `glwcdrawtex` checks the resulting pixels with a bound texture at
1× and 2× zoom, and counts two native batches **[HW]**.

### 11.14.3 CopyTexImage and CopyTexSubImage

In the vendor these are a framebuffer-to-texture **engine** operation, using render commands in the
`0x37xxxxxx` family plus an immediate copy-to-texture packet; at no point is a CPU colour shadow
consulted **[VENDOR]** (`__TCCopyTexels`, `ICDCopyTexels`).

`glCopyTexSubImage` copies directly into an already resident RGBA8 allocation when the source is
the current native colour target, the framebuffer stores alpha, and the copy is unscaled and
unmasked (`wildcat_engine_copy_blit()`, ABI 1.97). A full-level `glCopyTexImage` into a new,
power-of-two RGBA8 texture can first reserve that allocation and use the same target-to-texture
ioctl; its later identity sampler view finds the resident image without a CPU upload. Other image
shapes and formats keep Gallium's software route. The native draw hook must not consume that
temporary textured quad, or it would draw on the scanout and leave the texture empty. Mesa marks
an engine-written rectangle and reads it back before any CPU use. From an RGB visual the engine
copies the unused byte as zero, while GL requires alpha 1.0, so that visual stays on the CPU path.

An **unscaled colour** copy between ordinary resources that does not meet the engine-copy conditions
is done by format translation on the CPU
(`wildcat_translate_color_blit()`: `util_format_translate` row by row between a read map of the
source and a write map of the destination), not by softpipe's blitter, whose texturing shader runs
through the TGSI interpreter for every pixel. `glwccopytex` measures 12.8 ms for a 256×256 copy
against 102.6 ms through the blitter **[HW]**. The destination's write map records the rows it
touched, so a resident texture uploads only those at its next bind. Any other blit — scaled,
scissored, blended, multisampled, sRGB, compressed — still goes through the blitter, after which any
resident view of the destination is dropped explicitly:

```c
   /* Render-to-texture writes do not increment softpipe_resource::timestamp.
    * Drop any resident hardware view explicitly so its next use maps the
    * freshly flushed software destination instead of false-hitting old texels. */
   wildcat_vbuf_tex_invalidate_resource(wvr, info->dst.resource);
```

### 11.14.4 The engine copy and pixel zoom

A blit **within** the bound native colour target, colour only, no flip, is the vendor's in-framebuffer
rectangle copy through `DRM_IOCTL_WILDCAT_COPY` (`DRM_WILDCAT_FEATURE_COPYPIXELS`, bit 32) — the shape
Mesa hands over for an unzoomed, untransferred `glCopyPixels`. Details of the copy frame belong to
[chapter 5](05-2d-engine.md) and [chapter 12](12-buffers-and-presentation.md); what belongs here is the zoom.

`glPixelZoom` drives two named registers, `CG_ZOOMX` (`0x208a`) and `CG_ZOOMY` (`0x208b`), in signed
**12.19** fixed point with 1.0 = `0x00080000` **[VENDOR]** (`__CGSetupZoomRegisters`; the
clamp to |z| ≤ 4095 is in `__C3ValidateRasterizationRegisters`). They are emitted as a three-word
load, and the same producer also ORs bit `0x800` into the frame's geometry-control word:

```c
/* drm-wildcat/wildcat_3d_bootstrap.h, wc3d_build_copy() */
	    (zoomed &&
	     (wc3d_put(writer, 0x00400003) ||
	      wc3d_put(writer, 0x61000c00) ||
	      wc3d_put(writer, zoom_x) ||
	      wc3d_put(writer, zoom_y))) ||
	    ...
	    wc3d_put(writer, zoomed ? 0x00201800 : 0x00201000) ||
```

(`0x61000c00` is bank `0x61` bits 10 and 11, i.e. registers `0x208a` and `0x208b`.) The frame restores
1.0 in its tail so the operation stays self-contained; the unzoomed frame stays byte-identical to what
it was.

`struct drm_wildcat_copy` carries `zoom_x`/`zoom_y` with 0 meaning 1.0, so an older client's
zero-filled tail keeps the old behaviour. Positive zoom requires disjoint source and
destination rectangles and an in-bounds scaled destination, except for the measured 2× rightward
overlap. ABI 1.102 additionally accepts disjoint X=−2/Y=1 and X=−2/Y=−2 copies. The GL negative
route currently admits the two-axis case only. The COPY consumer needs positive zoom-register
magnitudes plus reverse render-direction bits; sending the signed negative word stretched the
copy across the offscreen target. The GL side accepts only ratios that
are **exact** in signed 12.19, so GL's coverage is reproduced rather than approximated.

Measured **[HW]**: a 2x zoomed copy reproduces every source pixel as an exact 2x2 block; a 0.5x copy
takes destination pixel *j* from source pixel *2j+1* — both through the hardware copy path on the
first run. Zoomed colour `glDrawPixels` follows the staged textured-quad path rather than these COPY
registers. A bound-texture 2× case now runs as two native-sampler triangles on the engine; its
pixel extent and colour were checked by `glwcdrawtex` **[HW]**.

### 11.14.5 Texture readback

`DRM_WILDCAT_TEX_READBACK` serves `glGetTexImage` and other CPU mappings after an engine copy into a
resident texture. The softpipe resource is brought current once, then `glGetTexImage` reads that
resource. Textures created or updated on the CPU already have current software bytes and need no
engine read-back. ABI 1.98 receives maps up to 16 MiB through chained DMA descriptors
([§11.5.7](#1157-the-size-ceiling)); the `0x42` command still saves the entire map and has no
row-origin field. Mesa copies only the engine-written rectangle into the software resource.

The command-stream opcode table also names dedicated `WriteTextureMemory` (`0x55`),
`ReadTextureMemory` (`0x56`) and `GenerateTextureMipmap` (`0x57`) operations. Neither vendor GL
driver emits `0x55` or `0x56`: uploads and readbacks use the `0x36`/`0x42` blocks above. RHEL3
**does** emit `0x57` (`__CGGenerateMipmapImages`), one four-word command per destination
level after a `C3FillTextureFrame` request binds the whole mip chain on both Cougars.
XVR-1200 takes the producer's `0x6d` stage-state branch (its FSC PLL type is 3).

`DRM_IOCTL_WILDCAT_MIPMAP` (ABI 1.99) sends that sequence for owned, power-of-two 2D RGBA8
maps. On the reference host the generated 2×2 texels are exact box averages of the 4×4 source, and GL's
8², 256² and 1024² chains read back exactly through 1×1 **[HW]**. Mesa's
`GL_SGIS_generate_mipmap` path writes every generated level back into softpipe's resource before
returning, so `glGetTexImage`, CPU diverts and later subimage updates stay coherent. A later native
draw still reuploads the levels from that resource; this is a correctness route, not a speed
optimization. Other formats and texture shapes use Mesa's software fallback.

**Small CPU-owned maps (2026-11-14).** For eligible power-of-two RGBA8 2D maps,
Mesa now filters chains with at most **65536 base texels** (256×256) directly in
the software resource, after settling ownership and invalidating the native
cache. Each level uses the same integer byte-average rule as Mesa's unorm8
fallback, including one-dimensional tails; the complete chain is current on
return. Normal texture mapping preserves dirty/ownership handling. Larger maps
and the active native colour target retain the GPU generation/readback route.
`WILDCAT_MIPMAP_CPU_MAX_PIXELS=0` forces that GPU control; the default is 65536,
with the option clamped to 0…2048². Exit telemetry reports CPU/GPU generation
counts separately.

AVP's animated textures repeatedly generated small chains. Avoiding the GPU
upload, drain and readbacks improved the matched Marine opening benchmark from
27.816 to 39.127 fps and Predator from 28.766 to 41.698 fps, with byte-identical
final frames **[HW]**. The graphics gate explicitly tests both generation paths
and their counters. See [AVP implementation and evidence](../findings/avp-20261114/xyzw/IMPLEMENTATION.md).

### 11.14.6 The engine copy into a texture, and its width limit

A colour target is split across the two Cougars, while a sampled texture must be mirrored in both,
so no target can be sampled in place. A compositor that samples a client's frame needs a copy.
`DRM_IOCTL_WILDCAT_TEXCOPY` and `DRM_IOCTL_WILDCAT_SNAPSHOT` (`COPY`) both run the vendor's own
framebuffer-to-texture sequence on the engine (`drm-wildcat/wildcat_texcopy_probe.h`,
`wc3d_build_texcopy_probe()`), transcribed from `__TCCopyTexels`,
`__CGSetupPipeLine`, `__CGAddLoadingTextureFrame`, `C3FillTextureFrame`
and `ICDCopyTexels` **[VENDOR]**. It is a texture-load frame that programs both replicas,
then one `0x37` copy command for the whole rectangle.

**The vendor copy has no width limit.** `ICDCopyTexels` issues one `0x37` copy per head, clipped only
to the drawable and the head, and never splits it by width **[VENDOR]**. The 124-texel chunking in
`__TCCalculateTileSize` belongs to the inline texel-raster upload, not to this copy. The reference
driver's frame differs from the vendor's in three words, none of them width-dependent:

| Word | Vendor | Reference driver |
|---|---|---|
| `miscControl`, in the `0x62380007` load frame | the context's current unit-0 texture control word | 0 |
| `colorKey`, in the same frame | whatever the load structure held: the producer never writes it | 0 |
| the value after `0x61000001` | computed by `__CGSetupPipeLine` | fixed `0x10` |

For default RGBA8/UNSIGNED_BYTE copies specifically, the DRI producers set
format index 8 and type index 1, initialize GCR to zero, and
`__CGSetupPipeLine` leaves it at zero while emitting no colour-matrix packet.
The reference builder also emits an identity/bias `0x66` packet ahead of the
load frame. This packet is an additional stream difference outside the three
load-frame words above **[VENDOR]**. Under default GL state the vendor's
`miscControl` is zero, and its unwritten `colorKey` has no defined value.

**Never read the routed Cougar while a copy executes.** This is the one hazard the copy carries,
and it looked like a width limit for a long time **[HW]**:

- Copying a 1280×720 client frame into its 2048-wide texture once per frame wedged the engine, or
  panicked the host, within a few hundred copies; single copies of the same shape, and the same
  copies with a 1024-wide destination, ran clean. Neither the allocator (the failure reproduced with
  straddling impossible), the producer's own texture sampling, the GCR word (set to the vendor's
  zero) nor the extra colour-matrix packet (removed) was the cause: each change still wedged.
- With guarded accessors the failure was caught in the act: the routed Cougar status read that the
  interrupt handler performs for a vertical-retrace leaf returned `-EIO` **while the copy's DMA was
  completing**. The Cougar does not answer a status read at that moment, and on a stock kernel that
  read is a bus error and a panic.
- With the routed interrupt deferred for the duration of the copy, and the Cougar left unread until
  an ordered render finish proves the copy drained, the same client passed 707 consecutive copies at
  1280×720, Quake III 319 copies through a full timedemo, and a 1920×1080 client 333 copies into
  2048×2048 textures, with no wedge.

The reference driver therefore defers the routed Cougar interrupt during every engine copy (the
rules are below) and accepts copies up to `engine_copy_max_width`, default 2048 — the widest texture
the sampler addresses. Why the Cougar cannot answer at that moment is not known; the rule is to never
ask. A width over the limit returns `-E2BIG`, and only once the source is known to be a render
target, so a compositor can treat it like `-EBUSY`: the client's staged buffer is then the frame,
in a render target's row order. Mesa's producer snapshot uses the same 2048 limit
(`WILDCAT_SNAPSHOT_WIDE=0` restores a 1024-wide control). The copy matters for windowed clients: in
a 1280×720 window under a 1920×1080 compositor, Quake III measured 26.1 fps with 2048-wide copies
against 10.1 fps when the window fell back to the staged path **[HW]**. A fullscreen client that
takes the scanout lease makes no copy and is unaffected.

**The render finish has the same hazard.** The finish chain (flush packet, then a one-word
device-to-host read of the database, `wc_3d_render_finish_locked()`) is a DMA that reads from
the Cougar once the fragment pipeline has drained. The vertical-retrace ISR's routed status
read, landing while that read executes, failed occasionally under a compositor that keeps
the vblank interrupt armed (xfwm4 GLX compositing with one native Quake III: wedges came 23,
76 and 130 seconds in), and the ISR latched the failure as a wedge **[HW]**:

- Both wedges taken with the instrumented module end the same way: the ISR's guarded `0x8044`
  read fails with only the vertical-retrace summary pending (`PY_CSR` status `0x8e080080`), the
  ring is empty (`head == tail`), and a finish kick is the last DMA event. The guarded snapshot
  taken 38 and 48 microseconds later reads `0x8044` successfully (`0x01010005`), the input FIFO
  empty (`PY_GRFSTAT 0x8100`) and both Tomcats at `TC_CSR 0x0c05`: the engine was neither stuck
  nor misframed, the read had simply not been answered. Earlier wedges on this recipe (23
  recorded) all end on the same kick and the same message.
- With the routed interrupt deferred for the chain (`finish_quiet_irq`, default on), six runs
  of 150 seconds each completed without a wedge, with about 9 900 VRT ISR reads per run and none
  failing. The same module with `finish_quiet_irq=0` wedged on its first run (76 s). Before the
  change the recipe wedged in 4 to 5 of every 6 runs.
- The deferral is the copy's: `texcopy_irq_masked` is set before the chain starts and lifted
  once the read has completed. It is skipped when a copy already holds it (the witness that is
  running this finish lifts it) and while a swap is held, because the held fill needs the VRT
  interrupt to be released. The VRT leaf is level-driven, so an edge that arrived during the
  chain asserts again when the source is re-armed, a few milliseconds late at most.

Why the Cougar cannot answer at that moment is still not known. Other synchronous readbacks
(texture and colour) were not changed: none was ever the last event before a wedge, and the
rule above is not proven for them.

**The producer's copy is a ring job.** A copy that drains the ring, render-finishes, copies and
render-finishes again inside the ioctl stalls behind a compositor that presents with the held fill
([§12.4.3](12-buffers-and-presentation.md)): the producer's frame is usually linked behind that
fill, so the drain sleeps until the next vertical retrace — 9.3 ms of an 18.6 ms snapshot ioctl for
Dear ImGui under the reference compositor, and every windowed GL client capped at 30-48 fps **[HW]**.
So the copy is appended to the ring like a `CLEAR` or a `DRAW`
(`wc_tex_copy_ring_locked()`), and so it queues behind a held fill without waiting for it. The vendor
orders the copy the same way: `ICDCopyTexels` submits the client's request buffer with
`TCProcessRequestBuffer` and then the copy, with no render finish between them, and the only
ordering in the packet itself is the open's `0x53000000` wait barrier from
`__TCCopyTexels` **[VENDOR]**.

The deferral of the routed Cougar IRQ goes with the copy. While a queued copy may be executing,
nothing may read the Cougar:

- `texcopy_irq_masked` is set before the append can start the engine on the copy. If the copy is
  parked behind a held fill, it is set when the fill is released instead, because the release needs
  the routed IRQ.
- A render finish lifts the deferral. That is the ordered flush/read, run against the drained ring
  (`wc_texcopy_witness_locked()`). Every `wc_ring_drain()` runs it before stage two polls the
  Cougar ([§6.7.5](06-dma-and-memory.md)).
- A worker bounds the deferral when nobody drains. A compositor that waits for a vblank event would
  otherwise wait for its own watchdog. The worker witnesses an idle ring at once. It leaves a busy
  ring to its producers for up to `texcopy_witness_us` (20 ms), because their next drain normally
  witnesses first; taking `dma_mutex` early only convoyed it behind the compositor's swap, and
  produced rare ~90 ms client frames **[HW]**.
- The render finish also publishes the render-finished sequence. A `FRAME` right behind the
  producer's own queued copy therefore returns the copy's sequence without draining.
- While the deferral is set, `wc_write_gsr()` does not re-assert the routing that is already
  installed, so it does not read `0x8040`. The `wildcat_recover` and `wildcat_engine` debugfs reads
  decline.

`texcopy_ring=0` restores the synchronous copy, and so do `texcopy_quiet_irq=0` and the queued swap
arms, whose hold may be unflushed. In an interleaved A/B on one boot at 1920×1080, with
`swap_vblank=1`:

| Client | `texcopy_ring=0` | `texcopy_ring=1` |
|---|---|---|
| qtspin, paced | 38.0 fps, both runs | 52.8 and 51.5 fps |
| Dear ImGui, heavy scene | median 33.3 ms per frame | median 16.5 and 16.3 ms per frame |

Sleeps on a held swap fell from about one per frame to 2-5 per run **[HW]**. The client's time now
goes to its draw submissions instead. They wait on `dma_mutex` behind the compositor's own swap and
target-switch drains, which run about 4.5 ms each.

**A drain-free FRAME is paced to one frame in flight.** The synchronous copy also throttled the
producer, and the ring copy does not. A client that does not wait for frame callbacks then queued
frame after frame, and the compositor's next target switch had to drain all of them. Under Dear
ImGui with vsync off, that was 25 ms of B.QS's own frame, and the client saw single frames of
90-110 ms **[HW]**. `wc_frame_throttle()` makes such a FRAME wait, outside every lock, until the
producer's previous copy has been DMA-consumed. This is the FRAME counterpart of a second swap
waiting out the previous hold ([§12.4.3](12-buffers-and-presentation.md)). With it, the same client
runs at 59-60 fps with a p99 of 24.5 ms, and B.QS's worst frame falls from 38-62 ms to 30 ms
**[HW]**.

---

## 11.15 Texturing beside other state

### 11.15.1 The geometry mode, and the teardown discipline

Texturing contributes exactly one bit to the Cougar geometry-mode register:

```c
#define WC_CG_GEOMETRY_MODE_TEXTURING	0x00020000u
```

and the vendor explicitly **clears** it (`& 0xfffdffff`) when no unit is active **[VENDOR]**
(`__C3ValidateTexturing`), so texturing needs the same explicit teardown as depth and blend.

The geometry mode is **one hardware register** that both the texture block and the fragment block
write, so both must compose the same value or the second write undoes the first. `wc3c_geometry_mode()`
exists so there is a single composition.

### 11.15.2 Emission order and the transition gates

**The texture block must be emitted before the fragment block.** The kernel arms a "the next entry
must be vertex modes" requirement when a fragment transition implies a new vertex mode, so the
fragment block has to be the last thing that moves the mode. It also matches the vendor, whose sampler
validator runs before the fragment registers are published.

Three geometry-side packets are **transition-gated**, transcribing the vendor's own conditions:

| Packet | Gate |
|---|---|
| `0x1c453002` wrap control | only while a unit is effectively enabled — never emitted with texturing off, not even to restore the zero |
| `0x1c019801` texcoord function | only on a real on/off transition (the vendor's changed mask `& 0x9f300`) |
| `0x1c00d801` geometry lighting control | only when its value actually changes: an on/off transition, or an enabled sampler switching between `REPEAT` and a clamp |

Everything else the block emits carries values the untextured path already emits every draw, so those
packets stay unconditional. The gates rest on the vendor producer evidence alone, not on any measured
hardware failure.

### 11.15.3 Fog and texture

Fog interacts with texturing in three places, and each has a rule.

**The vertex output selector** (register 45) is `0xbc + 2*textured + (lit || fog)` **[VENDOR]**, so the
texture block emits `0xbe` when textured and `0xbc` when not, and the fog block overrides with `0xbf`
or `0xbd`.

**The packed-vertex selector** (register 58) has a subtlety: the vertex-state mask bit that selects the
textured execution routine is *also* the fog bit, so an untextured fogged draw selects the same routine
as one ordinary 2D texture. The kernel's expectation for an ordinary (non-multisampled) primitive is exactly:

```c
/* drm-wildcat/wildcat_main.c, wc_check_cmd_entry() -- the primitive check */
	if (!(validation->msaa_visual && validation->multisample_enabled) &&
	    validation->vertex_selector !=
	    (lit ? (validation->texture_bound ? 0x1du : 0x1cu) :
	     texcoords >= 3 ? 0x21 :
	     (texcoords || validation->fog) ? WC_TC_EXEC_CULL_TEX : WC_TC_EXEC_CULL))
		return -EINVAL;
```

A **lit** draw keys on whether a texture is bound, not on the texcoord count — the complex layout
carries texcoord words even untextured — which is why the lit rows are `0x1c` and `0x1d`. The
multisampled path has its own selector, `wc_cmd_msaa_execute_function()`, consulted only while
multisampling is enabled.

**The light function** (register 50, `WC_TC_LOAD_LIGHT_FUNCTION` = `0x1c019001`) is what makes a
*complex* routine fog correctly. A fogged draw with one 3D or cube texture, or with two units, needs
`0x88` there **[HW]**; the simple routine (`0x10`) computes the fog coordinate itself and
ignores it, which is why a 2D fogged path works without it and a complex one fogs at a **constant**
without it (measured: every distance read 0.76 x base). On a culling routine, a fogged stream without
it hangs the engine, textured or not ([§9.13.2](09-geometry-engine.md#9132-the-rule)). The reference
driver writes register 50 on every frame — fog or not — so a previous process's `0x88` cannot leak
into an unfogged complex-routine draw:

```c
/* mesa/.../wildcat_vbuf.c */
   state->light_function_emit = 1;
```

Three feature bits gate the envelope: `DRM_WILDCAT_FEATURE_TEXTURED_FOG` (bit 24, fog plus exactly one
ordinary 2D texture), `DRM_WILDCAT_FEATURE_FOG_TEXTURE_TARGETS` (bit 28, fog plus one 3D or cube
texture) and `DRM_WILDCAT_FEATURE_TWO_UNIT_FOG` (bit 39). For the two-unit case, register 50 = `0x88`
is the *whole* answer — the vendor's vertex-mode target rewrite for that state changes nothing
measurable **[HW]**.

A target that makes a draw "complex" — 3D, cube, a second unit, a non-identity texture matrix or any
texgen — selects the three-coordinate execution routine. A cube map **without** texgen is not complex
in the routine sense but does carry the three-component coordinate.

### 11.15.4 Depth, alpha, blend

Texturing composes with the fragment state only through the shared geometry-mode and vertex-mode
registers ([chapter 10](10-fragment-pipeline.md)). The client emitter cross-checks the two blocks and fails
the stream if they disagree — the fragment state's `texture` field must carry the same
vertex-mode target bits the texture block derives from its target (the legacy value 1 meaning
`0x00060000`, 2D), and its `texture_units` must match the unit count — because the fragment block goes out last
and would otherwise silently undo the texture block's contribution.

---

## 11.16 Fallback discipline

### 11.16.1 Refuse visibly, never draw untextured

A texture the driver cannot express must be refused visibly, diverted, or drawn untextured **only
with a counter and a one-time warning** — never silently. Five counters exist precisely so a silent
wrong picture is impossible:

| Counter | Case |
|---|---|
| `untextured_draws` | an unsupported target or format, or a two-unit program only half of which could be published |
| `untextured_oversize` | the padded map exceeds the per-map upload ceiling — refused *before* the CPU decode work, not after |
| `tex_resident_failures` | allocation, mapping or upload failed |
| `texture-program` | the environment is not one the recogniser has read ([§11.10.5](#11105-an-unrecognised-environment-must-divert)) |
| `cube-mipmap` | a bound cube view under a mipmap min-filter |

A failed unit 1 leaves a perfectly good unit 0 behind, but the pair is no longer the program the shader
asked for, so the **whole draw** drops rather than painting half the equation.

### 11.16.2 The ownership latch

A software divert marks the colour surface software-owned. **That flag is sticky, and the flags latch
each other**: colour ownership returns only through a successful native clear or a successful native
draw — which the software-owned flag itself blocks. An application that clears depth only and never
colour therefore drops to the CPU **permanently** after a single spurious mark, while `GL_RENDERER`
still names the native path **[HW]**.

That is why every divert predicate here is scoped as narrowly as the bug it fixes: the texture-program
divert covers only unrecognised environments, a lone sampler still takes the hardware path, and the
recognised two-unit programs are not diverted at all. Correct pixels on the CPU beat wrong pixels on
the hardware, but a divert that is wider than it needs to be costs an application its whole
performance.

**A divert hands its result back.** After the software draw, every plane softpipe
owns goes back to the hardware and is marked native again (`wildcat_vbuf_push_back()`):
- **depth** through `DRM_IOCTL_WILDCAT_ZS_WRITE`, the exact inverse of the depth readback: the same
  row mapping and the same raw word ([§10.5.4](10-fragment-pipeline.md));
- **colour** as one native `GL_REPLACE` quad over a texture upload of the rectangle, with every
  fragment operation off. The vendor's colour `glDrawPixels` would have been the direct path, but it
  wedges this board (§10.5.4).

Only the draw's own rectangle moves. A bounds pre-pass runs the draw through the draw-module path
with emission off and keeps its window-space extent. The divert then reads back that rectangle and
pushes back that rectangle. Both directions use the divert's own row mapping, taken from its
viewport as a native draw takes it, so a context's first divert, ahead of any native draw, reads
and pushes the right rows ([§12.8.1](12-buffers-and-presentation.md#1281-glreadpixels-filling-the-transfer-map-from-the-render-target)) **[HW]**.
That is sound only for a plane the hardware owned *before* the divert;
a plane softpipe already owned goes back whole. A draw that writes stencil keeps the whole-plane
readback, since stencil has no push. A partial push that fails leaves the plane with softpipe, which
first completes its copy from the hardware outside the rectangle **[HW]**.

Measured with `glwcpushback` at 1920×1080: a native quad, a diverted quad (a `GL_COMBINE`), then native
quads that must depth-test against it. All pixels are exact, including frames that clear depth only,
and the draws after the divert stay native. The push costs 35 ms for a 406×306 rectangle, against
~300 ms for the whole frame. The remaining cost of a divert is softpipe's own tile-cache flush.
`WILDCAT_PUSHBACK=0` restores the latch, for A/B.

### 11.16.3 An ownership flag is per buffer, not per attachment

Depth and stencil share one Gallium resource but are written by different operations and legitimately
disagree — a native depth clear followed by software stencil work is the same resource, the same
instant, one plane hardware-owned and the other software-owned. Conflating them read hardware stencil
planes that nothing had written and cost fourteen conformance tests, with the divert counters at zero
the whole time **[HW]**. Before adding a second consumer of an existing ownership flag, check whether
it is really the same buffer.

### 11.16.4 Residency invalidation

The resident-texture cache key must contain **everything a view can vary**, not just the resource
pointer: view target, format, first/last level, first/last layer, the four component swizzles, the
mirror axes and the upload mode. A resource pointer plus a change counter is insufficient, and a
pointer alone false-hits a freed-and-recycled resource.

Contents changes are caught by the softpipe resource timestamp, which is bumped on any mapped write —
so `glTexImage2D` and `glTexSubImage2D` both invalidate. Writes that do **not** bump it (render to
texture, the engine copy) must drop the resident entry explicitly.

---

## 11.17 Limits, instruments and measurement

### 11.17.1 The GL-visible limits

Each is a consequence of the hardware encoding, not a policy choice
(`mesa/.../wildcat_screen.c`):

| Capability | Value | Why |
|---|---|---|
| `max_texture_2d_size` | 2048 | the configuration word's `log2` extent fields |
| `max_texture_cube_levels` | 12 | each face is its own 2D map |
| `max_texture_3d_levels` | 8 (128 texels) | one volume map must fit the per-map upload ceiling |
| `npot_textures` | false | the configuration word holds only `log2` |
| `texture_shadow_map` | false | no depth format and no compare state exist ([§11.4.4](#1144-no-depth-or-shadow-texture)) |
| fragment `max_texture_samplers` / `max_sampler_views` | 2 | two hardware units |

Claiming a larger maximum texture size is **actively harmful**: a conformance test took softpipe's
inherited 65536 literally and asked the host for a 16 GiB mapping, and the 3D equivalent asked for
17 GiB **[HW]**.

The two-unit limit only reaches the application once the state tracker stops letting **unused shader
stages** inflate the combined sampler count. Pinning the screen capability alone leaves the internal
validator accepting selectors above unit 1; the second half is one line in `st_init_limits()`:

```c
      if (!screen->shader_caps[sh].max_instructions) {
         pc->MaxTextureImageUnits = 0;
         continue;
      }
```

A port that only overrides the screen capabilities will still accept an out-of-range `glActiveTexture`
selector.

### 11.17.2 Environment variables and module parameters

| Knob | Effect |
|---|---|
| `WILDCAT_TEX_SLOTS` | size of the resident set (default 1024); **1** reproduces single-slot behaviour, the A/B baseline |
| `WILDCAT_MIPMAP` | 1 upload and sample the chain (default), 0 no chain, **2 chain uploaded but not sampled** — which separates driver cost from hardware cost |
| `WILDCAT_TEXENV` | 0 restores the pre-recogniser fall-through as a reference arm |
| `WILDCAT_TEXEL_FORMATS` | a mask of the `DRM_WILDCAT_TEX_FORMAT_*` a texture may be stored in besides RGBA8 (bit *n* allows format *n*; default `0xfe`, all); **0** stores everything as RGBA8 |
| `tex_formats` (module) | 0 accepts RGBA8 alone and withdraws `FEATURE2_TEXEL_FORMATS` |
| `WILDCAT_TEX_DUMP` | writes every uploaded texture as a PPM named by upload index, padded extents and texture-memory address |
| `WILDCAT_DUMP_FS` | dumps the fragment program of any shape the driver rejects, once per distinct sampler mask, **at the point of rejection** |
| `tex_upper_half`, `tex_alloc_high`, `tex_level_bank` | see [§11.3.6](#1136-module-parameters-and-accounting) |

`WILDCAT_DUMP_FS` is the only way to add an environment: the tokens cannot be guessed, so a new mode
is read out of a client that sets it. Dumping at the point of rejection matters — dumping later hid
one game's rejected two-unit shape behind 913 counted diverts and zero dumps.

### 11.17.3 The instrument ladder

| Instrument | What it isolates |
|---|---|
| `tests/wc3dtex` | texture memory alone: addressing, the `0x62` group, the `0x36`/`0x42` packets and host byte order. Its pattern (`R = x`, `G = y`, `B = x^y^z`, `A = 0xc3+z`) makes swizzle, transpose, stride and byte-swap failures *distinguishable*; its `fill` and `capacity` modes prove both banks are really usable rather than merely accounted for |
| `tests/probe/wc3dtexdraw` | the minimum state a textured draw needs, listed in its header. Four solid quadrants, so a channel swizzle, a transpose, a wrap error, a dead sampler and a modulation error are all different pictures |
| `tests/probe/wc3dmultitex` | the two-unit stream: `q1`/`split` (which killed the packed-four-float hypothesis), `attr`, `attrfrag` (which proved the routing word is shared state), `cull`, `swap` |
| `tests/probe/glnativetexdraw` | one unit through real GL |
| `tests/probe/glnativemultitex` | two units through real GL, with a colour scheme where each unit varies one channel so the product separates their contributions |
| `tests/probe/glnativetexborder` | where the hardware's border region begins, derived rather than assumed |
| `tests/probe/glwctexenv` | {MODULATE, REPLACE, BLEND, ADD, DECAL, COMBINE} × six legacy base formats, with texel, primary and environment colours chosen so a wrong arm cannot be right by accident. MODULATE and REPLACE are the controls |
| `tests/probe/glwccube` | six solid faces sampled by direction, plus a mipmap arm that requires the **divert counter**, not just correct pixels |
| `tests/wc3dtex` `formats` | every native format round-tripped at 13 sizes, rows that are not whole words included, against the vendor's block counts; then maps read back in the other formats, which is how each class's expansion was measured |
| `tests/probe/glwctexfmt` | every native format through GL — REPLACE and MODULATE checked against GL, LINEAR, border, mips, 3D, cube, 1D, a sub-image rectangle, two units, fog — 45 cells hashed. The gate runs it with `WILDCAT_TEXEL_FORMATS=0` and by default and requires the hashes identical and every class in the census. `bench` streams 1024 x 1024 updates per format |
| `tests/probe/glwcla` | LUMINANCE_ALPHA with plain / LATC2 / LATC1 arms; asserts `GL_TEXTURE_COMPRESSED` so a Mesa that stops choosing LATC2 is noticed rather than the arm passing on uncompressed storage |
| `tests/probe/glwccopy` | the engine copy, including `zoom2` / `zoomhalf` |
| `tests/glwcpace` | fill rate: `-f QUADS` with `-x` adds a 256x256 texture, `-N`/`-L` pick the mip filter, `-r` the repeat count |
| `tests/check_wc3d_client` | a host oracle asserting the exact emitted words: the 31-word single-level entry, the two-unit 41-word entry with each unit routed to its own Cougar and the 44-word one with a chain on each unit, `0x620001f8` for a cube, texcoord function `0xa0`, vertex-mode field `0x60000`, the environment triples, and a bank-1 bind address `0x80000200` |

Note the pattern in the last three probe rows: **a probe that only checks pixels is not enough** when
the question is "did this run natively". The cube mipmap arm requires the divert counter because a
driver that quietly samples level 0 natively would produce nearly the right pixels; the engine-copy
arms require the hardware-copy counter for the same reason.

### 11.17.4 The conformance surface

Two focused lists in `drm-wildcat/tests/piglit/` name what the target and format claims are held to:
`texture_targets_formats.txt` (49 lines: the GL 1.0–1.3 texture bill, every top-level test that
mentioned an unsupported texture in a full profile, plus known-good 2D regressions) and
`fxt1_regression.txt` (the two-test upload/readback bill for strict-alignment hosts).

Measurement discipline that these numbers depend on: count tests, not subtests; a game needs a fresh
texture pool per arm ([§11.8.6](#1186-the-bank-alternation-rule)); interleave A/B arms, because a
board drifts across a boot at constant temperature; and read the framebuffer through the register
aperture only twice-and-diffed, never between a clear and the fence that says rendering finished.

---

## 11.18 Open questions and unverified items

**Open:**

1. **Why the Cougar cannot answer a status read while an engine copy completes**
   ([§11.14.6](#11146-the-engine-copy-into-a-texture-and-its-width-limit)). The rule that avoids it
   — never read the routed Cougar until an ordered render finish proves the copy drained — is
   measured; the mechanism is not.
2. **Whether the second half of the fitted texture memory can be used as capacity** rather than as
   a mirror — the vendor's split allocation mode, which would double the addressable pool to
   256 MiB at the cost of per-Cougar placement. Deliberately not implemented
   ([§11.2](#112-texture-memory-capacity-banks-blocks-and-addresses)). The vendor keeps one free
   list per Cougar and, on the multitexture arm, allocates a texture on its unit's Cougar alone
   (`C3TexSetMasks`); a single-unit draw samples on both Cougars, so only a texture used
   exclusively as one unit of a two-unit draw could live on one. No measured client comes near the
   mirrored pool.

**Features the engine has and this stack does not use** — each falls back to the host today:

- `GL_COMBINE` on unit 0 of a two-unit draw — the reader searches unit 0's fixed environments
  only ([§11.11.5](#11115-what-the-reference-driver-accepts));
- `GL_DOT3_RGB` under `RGB_SCALE` 2 or 4, and DOT3 with one inverted operand — no word
  ([§11.10.7](#11107-gl_combine-and-dot3));
- a `glTexCoord` folded into a constant anywhere but (0, 0), and on either unit of a two-unit
  draw — the vertex is sent no coordinate for it;
- negative pixel zoom, and zoom under an overlapping copy;
- the dedicated `WriteTextureMemory` and `ReadTextureMemory` opcodes (`0x55`, `0x56`),
  named in the vendor's validator but without a vendor producer; mipmap generation's
  `0x57` is implemented for 2D RGBA8 ([§11.14.5](#11145-texture-readback));
- the vendor's inline pixel-request upload used by its raster path, whose command field, layer
  offset and packing bits are not decoded, and whose framing matches neither length rule;
- the `0x36` word's byte-swap bits, which would let a big-endian host send its native 16-bit
  texels instead of packing them little-endian on the CPU, and an upload in a host format of a
  *different* storage class (the engine's conversion is measured on readback only).

**Not possible on this hardware:** uploading compressed formats compressed — the vendor has no
native compressed class, so they are decoded on the CPU.

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| what address bit 31 means beyond selecting a bank | encode addresses as `bank << 31 \| bank-local dword offset` ([§11.2](#112-texture-memory-capacity-banks-blocks-and-addresses)) |
| whether the texture colour key (`0x20ab`) does anything | send 0 |
| whether a texture cache could hold stale texels for a recycled address | the vendor does nothing about one and neither does the reference driver; no stale-texel symptom has been seen |
| the bit fields of the routing words around texture frames (`0x54ff00ff`, `0x540800ff`, `0x5c0000NN`) | emit the transcribed literals |
| what the firmware does with a two-unit stream under the vendor's three-coordinate target rewrite | send the two-unit 2D target; it draws identically ([§8.17](08-command-stream.md)) |
| whether the flat-colour rule could distinguish a program with several constants | the gate accepts a constant only as the lone recovered vec4; anything else falls back ([§11.10.5](#11105-an-unrecognised-environment-must-divert)) |
| whether `CG_TXTPRECTRL`, `CG_TXTMEMCTRL`, `CG_TXTPLLCTRL` and the setup pointer/control pair matter for sampling | leave them at their boot and bootstrap values; `CG_TXTPLLCTRL` must never be written |
