# 4. Display: scanout, mode-set, PLL, CLUT and cursor

This chapter covers everything between video memory and the monitor: how the scanout planes are
organised and addressed, what a pixel looks like in memory, the complete hardware mode-set sequence
and the arithmetic that produces every register value in it, the on-chip video PLL and its encoding,
blanking and DPMS, the vertical-retrace interrupt and the beam-position counter, the colour lookup
table, the 32x32 hardware cursor, monitor detection over DDC, and the instruments that let a
developer see what the hardware is actually scanning out. It assumes the BAR layout, the subsystem
routing register and the endianness model of [chapter 1](01-hardware-overview.md), uses the register
dictionary of [chapter 2](02-register-map.md), and runs after the bring-up of
[chapter 3](03-probe-init-and-safety.md). The engine packet that the mode-set finishes with belongs
to the 2D engine ([chapter 5](05-2d-engine.md)) and the command stream
([chapter 8](08-command-stream.md)); buffer swapping and presentation policy are
[chapter 12](12-buffers-and-presentation.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly (the vendor function or table is named), **[INFERRED]** consistent with the evidence but
not proven. An offset with no vendor name stays numeric. Register byte offsets are BAR1 byte
offsets; the Cougar word index is `byte / 4`.

The vendor sources named below are two complete stacks. The **RHEL3 Linux stack** has a kernel
driver (`wildcat_driver.o`) and an X DDX (`wildcat_drv.o`), whose functions are named `WC*` and
`CG*`; where the same function name occurs in both, the text says which binary is meant. The
**Solaris stack** has a kernel driver (functions `jfb_*` and `ifb_*`) and its own X DDX (functions
`ifb*`, tables such as `cmtable`). Third-party drivers (OpenBSD `ifb`) are named where they are
used and carry no evidence tag. Terms used throughout — WID, CMC, VRT, MISR — are defined in
[§1.12](01-hardware-overview.md).

---

## 4.1 The display block

One display pipe drives one monitor connector. Its parts, and the register that controls each:

| Block | What it does | Principal registers |
|---|---|---|
| Video timing generator (VTG) | generates H/V blanking and sync from counters clocked by the dot clock | `CG_VTG_CONTROL` `0x80ec`, the H and V region registers `0x80f8`–`0x8130` |
| Video PLL | synthesises the dot clock from a 67.5 MHz on-chip reference | PLL data `0x40b0`, PLL strobe `0x40c0` |
| Buffer descriptors | tell the scanout hardware where each plane lives in DDR | `0x8078`–`0x8090`, plus `0x8070`/`0x8074` |
| Resolver / pixel FIFO | fetches and resolves pixels ahead of the beam, split across the Cougars | `CG_RESOLVER_CONTROL` `0x805c`, `0x80d0`, `0x80d4` |
| Colour-mode descriptors | four simultaneously-available colour models; a hidden per-pixel tag selects one | `CG_COLOR_MODE_CTRL0..3` `0x809c`–`0x80a8` |
| RAMDAC | composites the 8bpp overlay over the 32bpp image, applies the CLUT, drives the DAC | `CG_RAMDAC_CONTROL` `0x80c4`, `CG_PALETTE_INDEX/DATA` `0x80bc`/`0x80c0` |
| Cursor | a 32x32 four-bit sprite overlaid by the RAMDAC | `0x80ac`–`0x80b8` |
| Status and instruments | beam position, frame signature, DPMS | `0x8050`, `0x80c8`, `0x80e4`, and the VRT bits of `0x8044` |

Two facts shape everything below.

1. **The framebuffer is two stacked planes.** An 8-bit OVERLAY plane composites over a 32-bit IMAGE
   plane; overlay pixel value `0xFF` is a transparency key that lets the IMAGE plane through,
   measured exactly — only `0xFF`, not `0xFE` **[HW]**. That the selection is made per pixel rather
   than per tile follows from the key's behaviour but has not itself been measured **[INFERRED]**.
   Each plane has two physical buffers. Truecolor operation fills the overlay with the key
   everywhere and scans the IMAGE plane; the 8bpp fallback does the opposite.
2. **A pixel's colour model is not a global register.** It comes from one of four descriptors chosen
   by a hidden per-pixel tag that the CPU cannot address. A driver that writes the IMAGE plane
   without first reinitialising those tags gets tile-alternating garbage, not a picture **[HW]**;
   [§4.5](#45-colour-mode-descriptors-hidden-tags-and-the-engine-fast-clear) is the fix.

---

## 4.2 Register window, routing and access rules

### 4.2.1 One window, selected by routing

The whole display register file — for every pipe — is a single `0x400`-byte window at BAR1
`0x8000`, mapped by the Solaris driver as `pDisplayRegs` (`ifb_attach`, `ddi_regs_map_setup` with
offset `0x8000`, length `0x400`) **[VENDOR]**. There is **no per-pipe address stride**: the pipe, and
the Cougar inside it, are selected by writing `CG_GSR` (word `0x2010`, byte `0x8040`) before the
access. The only genuine per-pipe MMIO stride anywhere in the display path is the video-PLL
data/strobe pair, word stride `0x100` / byte stride `0x400`, and on this board the shared-PLL-bank
strap (board-header byte `0x32b9` bit 4) collapses even that onto the pipe-0 bank
([§4.6.5](#465-loading-the-word-data-and-strobe)) **[VENDOR]**.

The three routing words this board uses (`gsr_main` `0x010f0103`, `gsr_load` `0x010f0101`,
`gsr_slave` `0x010f0202`), the broadcast word `0x010f01ff`, the ten-times re-strobe of
`CG_DOG_TRACK_TIMING` that a change in the `0xff00` field requires, and the interrupt-acknowledge
superset invariant are all in [§1.8](01-hardware-overview.md). The mode-set sequence moves between
all four words, so read that section before implementing this one.

### 4.2.2 Access rules specific to the display path

- **Do not CPU-store to the command FIFO port at BAR1 `0x6000` offset 0 while broadcast routing
  `0x010f01ff` is installed.** That is a fatal deferred bus error, not an error return **[HW]**.
  Ordinary displaced register writes in that window under the same routing are production-proven, and
  the mode-set tail does exactly that. The mode-set's own engine packet is sent after routing has
  been restored to `gsr_main`.
- **Drain the engine and the DMA ring before a mode-set.** The vendor equivalent calls its graphics
  flush and waits for a PIO-safe state first **[VENDOR]**; the Linux pipe-enable calls
  `wc_ring_drain()` then `wc_rop_wait()` and additionally forces native multisample off
  (`drm-wildcat/wildcat_display.c`, `wildcat_pipe_enable()`).
- **The four colour-mode descriptor writes go inside a vertical-blanking window**
  ([§4.11.4](#4114-the-write-window-used-by-the-mode-set)).
- Cursor registers are written under the running `gsr_main` and serialised against the scanout
  register path by the interrupt lock; the vendor's broadcast routing is deliberately not used there
  (`drm-wildcat/wildcat_cursor.c`).
- **Reads are not free.** On this platform an MMIO access the device does not decode is a deferred
  bus error and an unrecoverable panic, not an error return, so read only offsets already proven to
  decode ([§3.2.1](03-probe-init-and-safety.md)). Every register value quoted in this chapter was
  read from an offset already on that list.

### 4.2.3 The display registers this chapter uses

The **Driver constant** column is the name the reference driver's `drm-wildcat/wildcat_regs.h`
gives the offset, so that the code quoted from [§4.5](#45-colour-mode-descriptors-hidden-tags-and-the-engine-fast-clear)
onward can be read against this table without grepping the header.

| Byte | Word | Vendor name | Driver constant | Role |
|---|---|---|---|---|
| `0x8040` | `0x2010` | `CG_GSR` | `WC_CG_GSR` | subsystem routing |
| `0x8044` | `0x2011` | `CG_CSR` | `WC_STATUS` | Cougar control/status; carries the VRT enable and pending bits |
| `0x8050` | `0x2014` | `CG_FRMLN` | `WC_CG_FRAME_LINE` | beam position, read-only |
| `0x8054` | `0x2015` | `CG_FRMLNINT` | — | scanline-compare; **no producer in any vendor binary**, never written |
| `0x805c` | `0x2017` | `CG_RESOLVER_CONTROL` | `WC_CG_RESOLVER` | tiles per Cougar, last-column leftover, active height |
| `0x8060`/`0x8064` | `0x2018`/`0x2019` | `CG_MULTISAMPLE_EVEN/ODD_LINK` | `WC_CG_MSLINK0`/`1` | multisample link banks 0/1 |
| `0x8068`/`0x806c` | `0x201a`/`0x201b` | `CG_DISPLAY_CLIP_LOW`/`_HIGH` | `WC_CG_CLIP_LOW`/`_HIGH` | display clip window |
| `0x8070` | `0x201c` | `CG_DIRECT_ACCESS_DESKTOP_SIZE` | `WC_RESOLUTION` | `(h-1) << 16 \| (w-1)` |
| `0x8074` | `0x201d` | `CG_DIRECT_ACCESS_CONFIGURATION` | `WC_CONFIG` | `log2(stride) << 16 \| 0x1a000088` |
| `0x8078`/`0x807c` | `0x201e`/`0x201f` | `CG_IMAGE_BUFFER_0/1_BASE` | `WC_FB32_ADDR0`/`1` | 32bpp plane bases (bus addresses) |
| `0x8080`/`0x8084` | `0x2020`/`0x2021` | `CG_OVERLAY_BUFFER_0/1_BASE` | `WC_FB8_ADDR0`/`1` | 8bpp plane bases |
| `0x8088`/`0x808c`/`0x8090` | `0x2022`/`0x2023`/`0x2024` | `CG_DEPTH/STENCIL/FRAME_BUFFER_INVALID_BASE` | `WC_CG_DEPTH_ADDR`/`_STENCIL_ADDR`/`_INVALID_ADDR` | the rest of the layout ladder |
| `0x809c`–`0x80a8` | `0x2027`–`0x202a` | `CG_COLOR_MODE_CTRL0..3` | `WC_COLOR_MODE0` + 4i | colour-model descriptors |
| `0x80ac`–`0x80b8` | `0x202b`–`0x202e` | `CG_CURSOR_CONTROL/POSITION/SHAPE_DATA/PALETTE_DATA` | `WC_CG_CURSOR_CTRL`/`_POS`/`_SHAPE`/`_PALETTE` | hardware cursor |
| `0x80bc`/`0x80c0` | `0x202f`/`0x2030` | `CG_PALETTE_INDEX`/`CG_PALETTE_DATA` | `WC_CMAP_INDEX`/`WC_CMAP_DATA` | CLUT port |
| `0x80c4` | `0x2031` | `CG_RAMDAC_CONTROL` | `WC_CG_RAMDAC_CTRL` | per-Cougar RAMDAC configuration |
| `0x80c8` | `0x2032` | `CG_MISR_STATUS` | `WC_MISR` | frame signature |
| `0x80cc` | `0x2033` | `CG_DOG_TRACK_TIMING` | `WC_CG_DOG_TRACK` | strobed after a routing change |
| `0x80d0`/`0x80d4` | `0x2034`/`0x2035` | `CG_PIXEL_FIFO_DIRECT_ACCESS_CONTROL`/`CG_PIXEL_FIFO_CONTROL` | `WC_CG_FIFO_DA_CTRL`/`WC_CG_FIFO_CTRL` | pixel-FIFO timing |
| `0x80dc` | `0x2037` | **unnamed** | `WC_CG_TIMING_LATCH` | written `1` after all timing registers; role inferred as a commit strobe |
| `0x80e4` | `0x2039` | `CG_DPMS_CONTROL` | `WC_DPMS_STATE` | 0 = Off, 1 = Suspend, 2 = Standby, 3 = On |
| `0x80ec` | `0x203b` | `CG_VTG_CONTROL` | `WC_CG_VTG_CTRL` | timing-generator enable, blank bit, sync polarity |
| `0x80f0` | `0x203c` | `CG_VIDEO_PLL_CONTROL` | — | **never written by either vendor driver** |
| `0x80f4` | `0x203d` | `CG_VIDEO_CLOCK_CONTROL` | `WC_CG_VIDEO_CLK_CTRL` | dots-per-clock and the clock-enable ladder |
| `0x80f8`/`0x80fc`/`0x8100` | `0x203e`/`0x203f`/`0x2040` | `CG_HORIZONTAL_BLANK`/`_SYNC`/`_SHIFT_ENABLE` | `WC_CG_HBLANK`/`WC_CG_HSYNC`/`WC_CG_HSHIFT_EN` | horizontal timing, half-pixels |
| `0x8104`+4i / `0x811c`+4i | `0x2041`+i / `0x2047`+i | `CG_VERTICAL_BLANK_P0..P5` / `CG_VERTICAL_SYNC_P0..P5` | `WC_CG_VBLANK_P(i)` / `WC_CG_VSYNC_P(i)` | vertical timing, half-lines |
| `0x8134`/`0x8138` | `0x204d`/`0x204e` | `CG_MULTIVIEW_DONE_CONTROL`/`CG_MULTIVIEW_PIXEL_ALIGN_CONTROL` | `WC_CG_MVIEW_DONE`/`WC_CG_MVIEW_ALIGN` | multiview handshake and align |
| `0x8158`/`0x815c` | `0x2056`/`0x2057` | **unnamed** (Solaris structure fields `MultisampleBank2Link`/`3Link`) | `WC_CG_MSLINK2`/`3` | multisample link banks 2/3 |
| `0x8164` | `0x2059` | `CG_MVDRAWSTAT` | `WC_CG_DRAW_STAT` | draw statistics, read-only |
| `0x81a8`/`0x81ac` | `0x206a`/`0x206b` | **unnamed** | `WC_CG_UNBLANK0`/`1` | output unblank, written `0xffffffff` / `0x03ffffff` |
| `0x3188`/`0x31a0`/`0x31bc`/`0x31c0` | `0xc62`/`0xc68`/`0xc6f`/`0xc70` | **unnamed** (Python block) | `WC_PY_MVIEW_MODE`/`WC_PY_MODE_ACK`/`WC_PY_INTERLACE`/`WC_PY_CLKSRC` | multiview handshake, mode-change acknowledge, interlace/stereo, clock source and display-present |
| `0x40b0`/`0x40c0` | `0x102c`/`0x1030` | **unnamed** | `WC_PLL_DATA`/`WC_PLL_STROBE` | video-PLL data and strobe |

The `CG_*` names come from the vendor drivers' own register-dump paths and typed structures. **Eleven**
registers, in five rows, carry no register name in any vendor binary and stay numeric: `0x80dc`,
`0x8158`/`0x815c`, `0x81a8`/`0x81ac`, the four Python words
`0x3188`/`0x31a0`/`0x31bc`/`0x31c0`, and the video-PLL data/strobe pair `0x40b0`/`0x40c0`. Two of
them carry a Solaris *structure-field* name (`MultisampleBank2Link`/`3Link`), which is not a register
name and is not spelled `CG_*` here.

Being unnamed is not the same as being unproven: the PLL pair's role follows from the load protocol
([§4.6.5](#465-loading-the-word-data-and-strobe)) and bits 3 and 5 of `0x31c0` from the vendor's own
DDC gate ([§4.15.1](#4151-the-bus)), both **[VENDOR]**, and [§2.3.6](02-register-map.md) tabulates
what each Python word is proven to do. Only the roles of `0x80dc`, `0x81a8` and `0x81ac` are inferred
from position and effect alone.

A few macros in the snippets below name the command FIFO rather than a display register:
`WC_JFB_ENGINE` is the 2D command FIFO port at BAR1 `0x6000`, and `WC_CG_PACKET_HEADER`, the
PassThrough envelope, `WC_CG_LOAD`/`WC_CG_LOAD_RANGE` and `WC_CG_SET_PIPELINE_ROUTING` are the
packet vocabulary of [§5.4](05-2d-engine.md), [§5.6](05-2d-engine.md) and
[§8](08-command-stream.md).

---

## 4.3 Scanout memory: planes, stride and the buffer ladder

### 4.3.1 Stride is a power of two

Scanout stride is `next_pow2(width)` **pixels**, not the visible width: `logw = ceil(log2(width))`,
`stride = 1 << logw`. Both 1280 and 1920 give 2048 **[VENDOR]** (`jfb_video_layout`, whose
`ceil_of_log2` result is masked and placed in the `CG_DIRECT_ACCESS_CONFIGURATION` exponent field).
The two sides disagree about how wide that field is and it does not matter: the vendor masks the
exponent to four bits (`ceil_of_log2(w) & 0xf`, genuine source, not a decompiler artefact)
**[VENDOR]**, while the reference driver's decoder reads eight (`(cfg >> 16) & 0xff`,
[§4.3.4](#434-reading-an-inherited-layout)). Eight bits is a superset of four and returns the same
answer for every stride this hardware can reach. The two geometry registers are:

| Register | Value | At 1280x1024 | At 1920x1080 |
|---|---|---|---|
| `CG_DIRECT_ACCESS_CONFIGURATION` `0x8074` | `logw << 16 \| 0x1a000088` | `0x1a0b0088` | `0x1a0b0088` |
| `CG_DIRECT_ACCESS_DESKTOP_SIZE` `0x8070` | `(h-1) << 16 \| (w-1)` | `0x03ff04ff` | `0x0437077f` |

Both values were read back byte-exact from the hardware after the driver programmed them **[HW]**.

### 4.3.2 The buffer ladder

Seven buffer bases are laid out sequentially from the low 32 bits of the BAR0 bus address, each step
rounded up to 4 KiB (`drm-wildcat/wildcat_modeset.c`, `wc_modeset()`):

```c
	logw = order_base_2(w);
	stride = 1u << logw;
	bytes = stride * h;
	imgspan = bytes * 4;
	img0 = wc->fb_base32;
	img1 = ALIGN(img0 + imgspan, SZ_4K);
	ovl0 = ALIGN(img1 + imgspan, SZ_4K);
	ovl1 = ALIGN(ovl0 + bytes, SZ_4K);
	depth = ALIGN(ovl1 + bytes, SZ_4K);
	stencil = ALIGN(depth + imgspan, SZ_4K);
	invalid = ALIGN(stencil + bytes, SZ_4K);
```

In units of `bytes = stride * height` the ladder is 4, 4, 1, 1, 4, 1 — fifteen units in all, which is
exactly the bound the vendor's own capacity check tests **[VENDOR]**. At 1280x1024 with BAR0 based at
`0x08000000` it reproduces the firmware-programmed registers byte for byte **[HW]**:

| Register | Byte | 1280x1024 | 1920x1080 (offset from BAR0) |
|---|---|---|---|
| `CG_IMAGE_BUFFER_0_BASE` | `0x8078` | `0x08000000` | `+0x0000000` |
| `CG_IMAGE_BUFFER_1_BASE` | `0x807c` | `0x08800000` | `+0x0870000` |
| `CG_OVERLAY_BUFFER_0_BASE` | `0x8080` | `0x09000000` | `+0x10e0000` |
| `CG_OVERLAY_BUFFER_1_BASE` | `0x8084` | `0x09200000` | `+0x12fc000` |
| `CG_DEPTH_BUFFER_BASE` | `0x8088` | `0x09400000` | — |
| `CG_STENCIL_BUFFER_BASE` | `0x808c` | `0x09C00000` | — |
| `CG_FRAME_BUFFER_INVALID_BASE` | `0x8090` | `0x09E00000` | — |

The vendor writes the ladder from **that pipe's** mode; only the BAR0 origin is pipe-independent
**[VENDOR]**.

The vendor's capacity check is two-tiered and a failure of the first tier is not a rejection
(`jfb_da_res_check`) **[VENDOR]**:

```c
stride = 1 << (ceil_of_log2(w) & 0xf);   /* doubled for a stereo mode */
area   = stride * h;
if (15 * area          <= fbSize) return 0;   /* full layout   */
if (7 * area + 0x2000  <= fbSize) return 0;   /* reduced layout */
return -1;
```

In the reduced case `jfb_video_layout` repeats the ladder with a pitch step of `0x1000` instead of
`imgspan`, so the two IMAGE buffers overlap. The Linux driver implements only the full layout and
rejects a mode that does not fit it ([§4.7.4](#474-mode-admission-in-the-linux-driver)).

### 4.3.3 What the CPU can reach through BAR0

CPU access through the BAR0 aperture decodes only inside a plane that a buffer descriptor covers,
only for pixels inside the desktop rectangle of `CG_DIRECT_ACCESS_DESKTOP_SIZE` (the stride
padding to the right and every row below the last decode nothing), and only below the
`CG_FRAME_BUFFER_INVALID_BASE` address — the INVALID region and everything above it never decode.
Moving a descriptor moves its decoded range immediately, with no strobe. Undecoded reads return
`0xffffffff` and undecoded writes are dropped, without a bus error **[HW]**. The measurements,
including the experiment that shows there is no fixed size cap — only the INVALID base the layout
places — are in [§1.5.2](01-hardware-overview.md).

Two consequences for the ladder above:

- Every plane the CPU writes must sit **below** the INVALID base. The ladder puts INVALID last, so
  in the full layout every plane qualifies, at any size that fits the framebuffer.
- Regions the CPU never touches — DEPTH, STENCIL and the INVALID region itself — can sit anywhere in
  the 128 MiB the engine addresses. The vendor's 1920x1080 layout reports 33,423,360 bytes of video
  memory used and runs correctly **[HW]**.

Mode admission now derives its CPU window from the programmed INVALID base and checks the complete
descriptor ladder plus the private 3D reservation ([§4.7.4](#474-mode-admission-in-the-linux-driver)).

### 4.3.4 Reading an inherited layout

A driver that wants to adopt the boot firmware's mode instead of programming one can read the
geometry straight back out. `drm-wildcat/wildcat_regs.h` provides the decode, including the
subtraction that converts a descriptor's bus address into an offset into the mapped aperture:

```c
static inline void wc_read_layout_8bpp(void __iomem *regs, u32 barlow,
				       struct wc_layout *l)
{
	u32 res = readl(regs + WC_RESOLUTION);
	u32 cfg = readl(regs + WC_CONFIG);

	l->width     = (res & 0xffff) + 1;
	l->height    = (res >> 16) + 1;
	l->stride_px = 1u << ((cfg >> 16) & 0xff);
	l->buf0      = readl(regs + WC_FB8_ADDR0) - barlow;
	l->buf1      = readl(regs + WC_FB8_ADDR1) - barlow;
}
```

---

## 4.4 Pixel formats and byte order

### 4.4.1 The 32bpp IMAGE plane is red-low

Scanout memory is little-endian and the 32-bit pixel is **red-low**: the bytes in ascending address
order are `[R, G, B, X]`. Writing sixteen red pixels through the framebuffer node put `ff 00 00 00`
in the aperture **[HW]**. On a big-endian host the conversion from a CPU-native `0x00RRGGBB` word is
exactly an eight-bit rotate (`drm-wildcat/wildcat_kms.h`):

```c
static inline u32 wc_xrgb_to_rlow(u32 v)
{
	return (v & 0xff00ff00) | ((v >> 16) & 0xff) | ((v & 0xff) << 16);
}

static inline u32 wc_xrgb_to_dma(u32 v)
{
#ifdef __BIG_ENDIAN
	return rol32(v, 8);
#else
	return cpu_to_le32(wc_xrgb_to_rlow(v));
#endif
}
```

**There is no alternate big-endian scanout mode.** The Solaris stack reaches the identical
`[R, G, B, X]` bytes by exposing a red-low TrueColor visual (masks `R=0x0000ff`, `G=0x00ff00`,
`B=0xff0000`) and mapping its DMA buffers little-endian (`DDI_STRUCTURE_LE_ACC`), while the plain
framebuffer aperture uses a no-swap attribute **[VENDOR]**. None of the colour-mode descriptors
either vendor programs produces `[X, R, G, B]` scanout, and no other descriptor value is known
([§4.18](#418-open-questions-and-unverified-items)), so no big-endian scanout mode has been found
**[INFERRED]**. Adopting the vendor's red-low *visual* on a modern X stack was measured and rejected:
instructions rose 27.7%, median workload time 25.5% and reported damage 41.0% against the canonical
host-order layout **[HW]**. Keep the host-order shadow and convert on the way out.

The scanout write itself stages one row and issues a single `memcpy_toio` per row rather than a store
per pixel (`drm-wildcat/wildcat_display.c`, `wc_flush_rect32()`); the same path has a DMA
image-write alternative described in [§6](06-dma-and-memory.md) and
[§12](12-buffers-and-presentation.md).

### 4.4.2 Advertised formats

The primary plane advertises the host-order fourcc, plus canonical `XRGB8888` on a big-endian host,
and the mode configuration opts into the host-byte-order framebuffer quirk
(`drm-wildcat/wildcat_main.c`):

```c
static const u32 wildcat_formats[] = {
	DRM_FORMAT_HOST_XRGB8888,
#ifdef __BIG_ENDIAN
	DRM_FORMAT_XRGB8888,
#endif
};
```

Both aliases are needed in practice on a big-endian host: the framebuffer console and the legacy
add-framebuffer path select the host-order code once the quirk is set, while a Wayland compositor
using a software renderer asks for the canonical code and rejects a plane that offers only the other
**[HW]**. The cursor plane advertises `DRM_FORMAT_ARGB8888` because the legacy cursor path builds its
framebuffer with that literal fourcc.

One trap for test tools: the kernel's framebuffer-device emulation uses a **tight** pitch
(`width * 4`), not the hardware stride, so an offset computed for the framebuffer node must use the
reported line length while an offset computed for the BAR0 aperture must use the hardware stride
**[HW]**.

### 4.4.3 The 8bpp overlay and its transparency key

Overlay pixel value `0xFF` is a transparency key: the RAMDAC shows the IMAGE plane beneath instead of
the palette entry. This was measured exactly — only `0xFF`, not `0xFE` — by painting an index ramp
and quadrant tests **[HW]**. Two consequences, in opposite directions:

- The 8bpp fallback path must never emit `0xFF`. The converter clamps it
  (`drm-wildcat/wildcat_display.c`, `wc_convert_rect()`; `WC_RGB332_OPAQUE_MAX` is `0xfe`):

  ```c
			u32 pix = s[x];		/* CPU-native, as fbcon stored it */
			u8 v = ((pix >> 16) & 0xe0) |	/* R 23:21 -> 7:5 */
			       ((pix >> 11) & 0x1c) |	/* G 15:13 -> 4:2 */
			       ((pix >>  6) & 0x03);	/* B  7:6  -> 1:0 */

			d[x] = (v == 0xff) ? WC_RGB332_OPAQUE_MAX : v;
  ```

  Note that the source word is read **CPU-native**. The generic kernel helpers assume a
  little-endian framebuffer while the console fills its palette with host-native words, so on a
  big-endian host the helper produces scrambled colours — console cyan renders as pure red **[HW]**.
- The truecolor path fills **both** overlay buffers with the key so the IMAGE plane shows everywhere
  (`wildcat_pipe_enable()`), which also means the boot console's pixels are gone until a firmware
  reset ([§4.10.3](#4103-what-a-mode-set-destroys)).

In the 8bpp path both physical overlay buffers must hold identical pixels or the screen
checkerboards: the RAMDAC picks buffer 0 or 1 per tile. Aliasing the second descriptor onto the first
was tested and failed **[HW]**. The driver either mirrors with the CPU or writes buffer 0 and then
broadcasts it into buffer 1 with a single engine screen-to-screen copy — the engine writes the
logical framebuffer, i.e. both buffers, from one source read (module parameter `heal`). The engine
branch is an *identity* copy: same coordinates, full width, only the damaged rows
(`drm-wildcat/wildcat_display.c`, `wildcat_flush_rect()`):

```c
	if (wc->heal) {
		readl(wc->fb + wc->buf0 + row_off);
		wc_rop_wait(wc->regs);
		wc_rop_jfb(wc->regs, 0, rect->y1, 0, rect->y1,
			   wc->width, drm_rect_height(rect),
			   WC_ROP_COPY, 0xff);
		wc_rop_wait(wc->regs);
	} else {
		memcpy_toio(wc->fb + wc->buf1 + row_off,
			    wc->scratch + row_off, row_len);
	}
```

The read-back of one dword before the copy fences buffer 0's posted PCI writes, so the engine reads
the new bytes and not stale ones still in flight.

---

## 4.5 Colour-mode descriptors, hidden tags and the engine fast clear

### 4.5.1 The four descriptors

`CG_COLOR_MODE_CTRL0..3` (`0x809c`, `0x80a0`, `0x80a4`, `0x80a8`) are a static palette of four
simultaneously-available colour models. A hidden per-pixel tag selects the slot. The Solaris DDX
programs them once from a four-word table and never reprograms them **[VENDOR]**; the mapping from a
window's visual to a tag value is a DDX-side allocator (`ifbWidAllocFunc`), not a hardware LUT — the
DDX's own tag-LUT callback is an empty stub **[VENDOR]**.

Five descriptor words have been observed. They were classified on hardware by painting distinct
content into the IMAGE and OVERLAY planes and watching whether the frame signature followed the
IMAGE content **[HW]**:

| Word | Class | Note |
|---|---|---|
| `0x00160400` | IMAGE plane, 24-bit TrueColor | the value the boot firmware leaves in slot 0 |
| `0x00160792` | IMAGE plane, a different colour model | firmware slot 2; its output differs from the direct path and does not depend on CLUT entries 0..255 |
| `0x00010000` | IMAGE plane | the value the RHEL3 **DDX** writes into slot 0 (`CGInitializeColorModes`, which is the whole of that function); post-fast-clear its output is bit-identical to `0x00160400` |
| `0x00160551` | 8bpp CLUT-indexed overlay | firmware slot 1 — the console's pixels are tagged to this slot |
| `0x00160550` | 8bpp grayscale overlay | firmware slot 3 |

**Bit 0 routes the pixel through the CLUT.** That is measured, not just read: with all four slots
set to `0x00010001` (or `0x00160401`) a ramp's frame signature follows the contents of CLUT entries
0..255 — an inverted table changes it — while under `0x00010000` or `0x00160400` the same two tables
give the same signature. An identity table expanded from 8 to 10 bits by bit replication reproduces
the direct path's signature exactly, so the LUT path loses nothing **[HW]**
([§4.13.3](#4133-gamma-at-truecolor)). The vendors agree: the RHEL3 **kernel driver** has its own
`CGInitializeColorModes` — a different function in a different binary from the DDX one above — and
it writes descriptor 0 as `0x10400` when gamma is excluded from the desktop and `0x10401` otherwise,
descriptors 1 and 3 as `0x10401`, and descriptor 2 as `0x80401` **[VENDOR]**; the two 8bpp values
fit the same reading (`0x160551` indexed versus `0x160550` grayscale). The firmware's slot-2 word
`0x00160792` is something else again: its output differs from the direct path and does not depend
on entries 0..255 at all **[HW]**, so whatever table it reads is not the gamma ramp. Beyond bit 0
**the field layout is not decoded** — `0x00080401`, the vendor's descriptor 2, has never been
classified, and the samples are not a bitfield. A driver needs only the two IMAGE words: `0x00010000`
for direct scanout and `0x00010001` for scanout through the gamma table.

The console/firmware set is `{0x160400, 0x160551, 0x160792, 0x160550}` in slots 0..3, and it is the
only set the Solaris DDX ever programs (`cmtable`) **[VENDOR]**. The Linux driver restores exactly
that set on pipe disable (`wc_cmc_console[]` in `drm-wildcat/wildcat_modeset.c`).

Writing the same IMAGE descriptor to **all four** slots makes the per-pixel tag irrelevant, which is
what the truecolor path does. The writes go inside a vertical-blanking window
(`drm-wildcat/wildcat_modeset.c`, `wc_write_cmc()`):

```c
void wc_write_cmc(struct wildcat_device *wc, const u32 cmc[4])
{
	int i;

	wc_vblank_window_open(wc, false);
	for (i = 0; i < 4; i++)
		writel(cmc[i], wc->regs + WC_COLOR_MODE0 + 4 * i);
	wc_vblank_window_close(wc);
}
```

### 4.5.2 The hidden per-pixel tags, and why a fast clear is mandatory

An IMAGE-descriptor pixel is produced by a multi-sample **resolve** whose sample sources come from
hidden per-pixel sample/WID/buffer tag planes. Those planes are engine-writable only — no CPU address
reaches them. After a cold boot they describe the boot console's layout, so a naive CPU fill of the
IMAGE plane scans out as tile-alternating garbage mixed with unbacked memory (which reads as white)
**[HW]**. The multisample link banks are *not* the cause: with identical content in both IMAGE
buffers, zeroed banks and firmware banks produce identical output **[HW]**.

The initialiser is the vendor's engine **fast clear**, and it is **required after every mode-set**
before 32bpp IMAGE scanout. `drm-wildcat/wildcat_regs.h` emits the RHEL3 payload
(`WCClearFrameBuffer`) inside the tree's standard routing framing:

```c
static inline void wc_fast_clear(void __iomem *regs, int hdisplay, int vdisplay,
				 int ncougars)
{
	void __iomem *reg = regs + WC_JFB_ENGINE;
	u32 fifow = hdisplay <= 1024 ? 0x400 : hdisplay <= 2048 ? 0x800 : 0x1000;
	u32 w = ((fifow + ncougars - 1) / ncougars + 0x1f) >> 5;

	writel(WC_CG_PACKET_HEADER(17), reg); writel(WC_CG_ENVELOPE_OPEN_TOKEN, reg); writel(WC_CG_ENVELOPE_OPEN, reg);
	writel(WC_CG_SET_PIPELINE_ROUTING(0xff0303u), reg); writel(WC_CG_LOAD_ROUTING_ALL, reg);
	writel(WC_CG_LOAD(0x61, CG_DEPTH) | WC_CG_LOAD(0x61, CG_PCI_FG_COLOR), reg);
	writel(0, reg); writel(0, reg);
	writel(WC_CG_LOAD_RANGE(0x64, CG_PLSCTRL, CG_ACCUMBUFBASE), reg);
	writel(0x00000098, reg);	/* CG_PLSCTRL: fast-clear mode */
	writel(w << 16, reg);		/* CG_ACCUMBUFBASE: tile pitch, offset 0 */
	writel(0x11000000, reg); writel(0, reg);
	writel(((u32)vdisplay << 16) | (w * ncougars * 64), reg);
	writel(WC_CG_LOAD(0x64, CG_PLSCTRL), reg); writel(0x02000104, reg);
	writel(WC_CG_ENVELOPE_CLOSE, reg); writel(WC_CG_ENVELOPE_CLOSE_TOKEN, reg);
}
```

`w` is a **tile pitch** in 32-pixel tiles, not a clear width; at 1280 wide on two Cougars it is
`0x20`, and the extent word is `(vdisplay << 16) | (w * ncougars * 64)` = `0x04001000` at 1280x1024
**[VENDOR]**. The caller polls the engine-idle bit before and after, and must have a known-good
routing installed ([§4.2.2](#422-access-rules-specific-to-the-display-path)).

After the fast clear, scanout reads **IMAGE0 only**, single-sample and CPU-linear: an isolated
phase-wiggle of IMAGE1 changed nothing, while the same wiggle of IMAGE0 changed the frame signature
**[HW]**. There is no dual-buffer mirroring at 32bpp — unlike the 8bpp overlay pair.

That is the state a mode-set leaves, and it is the scope of the rule: with no swap issued the
display sources IMAGE0, so the CPU and DMA scanout paths write IMAGE0 alone. A 3D client's buffer
swap changes the sourced plane with an in-stream display select ([§12.3](12-buffers-and-presentation.md)),
and from then on the displayed plane must be read, not assumed
([§4.17.1](#4171-why-a-memory-grab-cannot-answer-a-display-question)).

### 4.5.3 The truecolor tail of a mode-set

Assembled, the truecolor path after the register sequence is
(`drm-wildcat/wildcat_display.c`, `wildcat_pipe_enable()`):

```c
		wc_write_gsr(wc, wc->gsr_main);
		...
		wc_rop_wait(wc->regs);
		wc_fast_clear(wc->regs, wc->width, wc->height,
			      wc->num_cougars);
		if (!wc_rop_wait(wc->regs))
			drm_warn(&wc->drm, "fast-clear did not retire\n");

		wildcat_load_gamma(wc, crtc_state);
		memset_io(wc->fb + wc->buf0, WC_OVERLAY_TRANSPARENT, obytes);
		memset_io(wc->fb + wc->buf1, WC_OVERLAY_TRANSPARENT, obytes);
```

The 8bpp fallback instead loads the RGB 3-3-2 palette ramp
([§4.13.2](#4132-the-rgb-3-3-2-ramp-used-by-the-8bpp-fallback)).

---

## 4.6 The video PLL

### 4.6.1 Reference and formula

The pixel clock comes from an on-chip PLL. The reference is **67,500 kHz**, hard-coded as a literal
in the vendor's video solver — it does *not* read the board header's reference field — and the strap
on this board agrees (header byte `0x32ba` bit 4 set selects the 67.5 MHz variant) **[VENDOR]**. On a
board strapped for 70 MHz this solver would be numerically wrong while the vendor's separate
board-clock solver, which does read the field, would be right; that divergence is recorded, not
silently repaired.

```
out_kHz = 67500 * M / (N * P1 * P2)
VCO     = 67500 * M / N,   M in 3..72,  N in 1..27,  P1, P2 in 1..8
```

### 4.6.2 The word

`GetPllVideoRegisterValue` packs the word as follows **[VENDOR]**:

| Bits | Field |
|---|---|
| 31 | 1, unconditional |
| 30:24 | control byte, selected by a band of `M` |
| 23:20 | `Pval[P2]` |
| 19:16 | `Pval[P1]` |
| 15:14 | 0 (the N code is masked to six bits) |
| 13:8 | 6-bit N code |
| 7:0 | 8-bit M code |

`drm-wildcat/wildcat_pll.h` is a standalone, host-checkable implementation of the whole encoding:

```c
static inline u32 wc_pll_encode(u32 m, u32 n, u32 p1, u32 p2)
{
	return 0x80000000u | (wc_pll_ctrl(m) << 24) |
	       ((u32)wc_pll_pval[p2] << 20) | ((u32)wc_pll_pval[p1] << 16) |
	       (wc_pll_n_code(n) << 8) | wc_pll_m_code(m);
}
```

The M and N codes are **bit-stream windows**, not arithmetic:

```c
/* M: an 8-bit window at BIT offset m of a 22-byte stream, 8 bits per byte. */
static inline u32 wc_pll_m_code(u32 m)
{
	u32 q = m >> 3, r = m & 7;

	if (q + 1 >= sizeof(wc_pll_mval))
		return 0;	/* m >= 168; == the vendor's value up to m = 175 */
	return ((wc_pll_mval[q] >> r) | (wc_pll_mval[q + 1] << (8 - r))) & 0xff;
}

/* N: a 6-bit window at BIT offset n of a stream carrying 6 valid bits/byte. */
static inline u32 wc_pll_n_code(u32 n)
{
	u32 q, r;

	if (n == 1)
		return 0x3f;	/* special-cased at 0x00115fbc */
	q = n / 6;
	r = n % 6;
	if (q + 1 >= sizeof(wc_pll_nval))
		return 0;
	return ((wc_pll_nval[q] >> r) | (wc_pll_nval[q + 1] << (6 - r))) & 0x3f;
}
```

The tables are the vendor's own `.data` objects, transcribed byte for byte, with their vendor symbol
names in the header's comments **[VENDOR]**:

| Vendor symbol | Size | Contents |
|---|---|---|
| `PLL6s2Mval` | 22 | `00 bc 70 fa 3b 6e f1 b3 4d ec 2b 29 cb 83 84 a2 7b 72 18 73 69 00` |
| `PLL6s2Nval` | 12 | `00 14 19 22 34 06 17 18 1d 1e 1f 00` |
| `PLL6s2Pval` | 9 | `00 07 06 05 04 03 02 01 00` — i.e. `Pval[P] = 8 - P` for P in 1..8 |
| `PLL7sgControl` | 6 | `21 29 2a 32 73 7b`; the video encoder reads only the first five |
| `p1p2Combinations` | 30 | `88 87 77 86 76 85 66 75 84 65 74 55 83 73 54 63 82 53 72 62 52 33 81 71 61 51 41 31 21 11` |

Control byte by band of `M`: `M < 5` → `0x21`, `< 17` → `0x29`, `< 35` → `0x2a`, `< 71` → `0x32`,
else `0x73`. The sixth table byte `0x7b` is unreachable from the video encoder. In the `(P1,P2)`
table `p1 = byte & 0x0f` and `p2 = (byte & 0xf0) >> 4`, and the entries descend by the product
`P1*P2` — **the search order is load-bearing**, because the default search returns the *first*
in-band candidate.

The M-code guard fires at `m >= 168`, and returning zero there is the vendor's own answer up to
`m = 175`: the vendor loads the byte after the table unconditionally, and that byte is `0x00`. From
`m = 176` the window lies wholly inside the N table and the vendor produces non-zero values — a real
divergence, deliberately not reproduced, and unreachable from the video solver whose `m` runs 72
down to 3 **[VENDOR]**.

### 4.6.3 The solver

`jfb_calc_video_pll` sweeps a symmetric tolerance band from 4 to 18 per mille and, in `closest` mode,
tracks the minimum error across passes; in default mode it returns the first candidate inside the
band **[VENDOR]**. `wildcat_pll.h` reproduces it branch for branch; the shipping driver simplifies to
a single best-fit pass at 18 per mille (`drm-wildcat/wildcat_modeset.c`, `wc_pll_calc()`):

```c
	for (n = 1; n <= 27; n++) {
		u32 vco_unit = 67500 / n;	/* integer div first, as jfb */

		if (vco_unit < 2500)
			break;
		for (i = 0; i < 30; i++) {
			u32 p1 = wc_pll_p1p2[i] & 0xf, p2 = wc_pll_p1p2[i] >> 4;

			for (m = 72; m >= 3; m--) {
				u32 vco = vco_unit * m, cand, err;
				u32 vco_min = m >= 51 ? 700000 :
					      m >= 35 ? 604000 : 400000;

				if (vco > 800000)
					continue;
				if (vco < vco_min)
					break;
				cand = 67500 * m / (n * p1 * p2);
```

Two roundings must be reproduced exactly, and they are not the same: `vco` uses the **truncated**
unit `67500/n`, while the candidate uses an **exact** numerator `67500*m` divided by `n*p1*p2`
**[VENDOR]**.

Bounds, each a literal read out of the vendor's assembly **[VENDOR]**:

| Quantity | Value |
|---|---|
| request cap | 350,000 kHz — tested on the **request** only |
| unit lower bound | 2,500 kHz, so `N` runs 1..27 |
| unit upper bound | 266,000 kHz (dead for a 67,500 kHz reference) |
| VCO ceiling | 800,000 kHz, inclusive |
| VCO floor | 400,000 / 604,000 / 700,000 kHz for `M` 3–34 / 35–50 / 51–72 |
| tolerance sweep | 4 to 18 per mille, symmetric |
| failure return | the vendor's `EINVAL` |

Because the cap is tested on the request, a best-fit search **can exceed it**: a request of 350,000
returns 351,000 kHz.

The simplification is guarded by an exhaustive host comparison, not by argument: over every request
from 1,000 to 350,000 kHz the driver's single pass and a branch-faithful transcription of the vendor
sweep return the same achieved clock and the same word, with no request solved by only one of them
(`drm-wildcat/tests/check_wc_pll.c`) **[INFERRED]**.

### 4.6.4 The two-step bring-up above 120 MHz

When the achieved clock exceeds 120,000 kHz **and** the word's `P1` field equals `Pval[1]` (that is,
`P1 == 1`), both vendor drivers load a temporary word with a divided-down `P1` first and restore the
real word near the end of the sequence (`drm-wildcat/wildcat_modeset.c`):

```c
	if ((pll & 0x70000) == (u32)wc_pll_pval[1] << 16 && achieved > 120000) {
		u32 div = 2;

		while (achieved / div >= 120000 && div < 8)
			div++;
		wc_pll_load(wc, (pll & 0xfff8ffff) |
				(u32)wc_pll_pval[div] << 16);
		boost = true;
	} else {
		wc_pll_load(wc, pll);
	}
```

That both vendor drivers do this is **[VENDOR]**; that the silicon *requires* it is **[INFERRED]** —
two drivers from one code base are one observation, and no binary can prove what the part needs. The
detour is exercised on hardware at 1920x1080 (148,500 kHz: real word `0xa9373f17`, temporary word
`0xa9363f17`) and works **[HW]**. Note the faithfully-transcribed oddity that the divisor search can
end at 8, indexing the table's terminating zero.

### 4.6.5 Loading the word: data and strobe

The protocol is a data write, a strobe pulse and a settle
(`drm-wildcat/wildcat_modeset.c`, `wc_pll_load()`):

```c
static void wc_pll_load(struct wildcat_device *wc, u32 word)
{
	writel(word, wc->regs + WC_PLL_DATA);
	writel(0x1000, wc->regs + WC_PLL_STROBE);
	udelay(10);
	writel(0, wc->regs + WC_PLL_STROBE);
}
```

The caller then waits 1000 µs before the next dependent write. **There is no poll and no retry
anywhere on the PLL bank** — the only guards are the fixed 10 µs strobe width and that settle
**[VENDOR]**.

Four rules:

- **Never turn the strobe into a read-modify-write.** Across four vendor binaries the register has 38
  stores and zero reads, every one a literal `0x1000` or a literal `0` **[VENDOR]**. The register is
  **write-only**, and its read value is not hardware state: back-to-back reads under identical device
  conditions return different words — `0x00000001`, `0x00010005`, `0x01010005`, `0x00320874` and
  `0x0036078a` have all been observed, the value depending on the read path and on which register was
  read immediately before **[HW]** ([§2.14](02-register-map.md)). A read-modify-write would therefore
  OR bus noise into a load-enable mask.
- **`CG_VIDEO_PLL_CONTROL` (`0x80f0`) is never written** by either vendor driver; the DDX contains a
  single instruction touching it and that is a read inside its register dump **[VENDOR]**. Writing it
  is not a substitute for the data/strobe pair. Its live value on this board is `0x801080f0` **[HW]**.
- An index trap worth knowing when reading vendor code: the same register *index* `0x1030` is byte
  `0x40c0` through the DDX's register base and byte `0x60c0` through the Solaris driver's base.
- The bank is per pipe only when a board strap says so. When the shared-PLL-bank strap (board-header
  byte `0x32b9` bit 4) is clear, the vendor addresses the bank as `(pipe << 8) | 0x102c` and
  `(pipe << 8) | 0x1030`; on this board the strap is set and both pipes drive the pipe-0 bank
  **[VENDOR]**.

### 4.6.6 The encoding is validated on silicon

Three auxiliary PLL banks that the Linux driver never writes read `0xaa57004e` (`0x40a0`),
`0xaa67281d` (`0x44a0`) and `0xb26728f8` (`0x44b0`); the host encoder reproduces all three bit for
bit **[HW]**. That is independent evidence, because those words came from firmware.

The loop also closes in both directions **[HW]**:

| Direction | Evidence |
|---|---|
| read | video word `0xa9273f78` decodes uniquely to M = 7, N = 1, P1 = 1, P2 = 6 → 78,750 kHz; against the active mode's 1312 x 800 totals that is 75.0286 Hz, and the retrace instrument measured a 13,328,253 ns period — the same 75.0286 Hz, 0.0000% error |
| write | 800x600@60 was programmed with the predicted word `0xaa25203b` (40,000 kHz); the measured retrace period was 16,579,200 ns against a computed 1056 x 628 / 40,000 kHz = 16,579,200 ns, zero error; 1920x1080@60 (`0xa9373f17`, 148,500 kHz) was then restored through the same path |

A methodological point that follows: **state a PLL word as a function of a mode, never as "the
firmware value"**. A word read out of the video bank while any driver is loaded is that driver's own
output, not firmware's.

---

## 4.7 Pixel-clock limits, the reachable grid and mode admission

### 4.7.1 The grid is sparse

Enumerating the solver over every request gives 606 distinct reachable values in the vendor's default
(first-in-band) mode, spanning 6,328 to 348,750 kHz; allowing the best-fit search raises that to 837
values up to 351,000 kHz **[INFERRED]**. The grid has real gaps: 270,000 → 281,250 kHz is 4.17% wide
and 292,500 → 303,750 kHz is 3.85% wide. A mode list must round to the grid rather than assume
density.

The solver rejects four request windows in its default (first-in-band) mode; the same windows are
unreachable in best-fit mode too, because for a request inside one of them neither edge of the
surrounding gap lies within the ±18 per mille band **[INFERRED]**:

```
      1 ..   6216 kHz    below the lowest achievable clock
   6444 ..   6560 kHz    the grid is too sparse at the bottom
 274950 .. 276277 kHz    inside the 270000 -> 281250 gap
 297862 .. 298379 kHz    inside the 292500 -> 303750 gap
 350001 ..    inf        the explicit request cap
```

The four windows, each in the default mode, and the lower gap's two edges (270,000 and 281,250 kHz)
are asserted in the host oracle (`drm-wildcat/tests/check_wc_pll.c`); the 292,500 / 303,750 edges are
not yet pinned there.

### 4.7.2 The vendor imposes no clock bound of its own

There is **no pixel-clock bound check anywhere in the Solaris mode path**: a caller-supplied custom
timing is gated only by a framebuffer-capacity test, and the only clock guard is the solver's own
request cap **[VENDOR]**. The board header does carry a pixel-clock window — 10 MHz to 320 MHz on
this board — but its only consumer is a detailed-timing parser with no caller, so that gate never
executes in the shipped build **[VENDOR]**.

The RHEL3 DDX is the driver that does keep clock limits: its information record holds minimum,
single-display maximum and dual-display maximum pixel clocks from the straps, clamps the active
maximum with a per-head value derived from the monitor, and range-checks the achieved clock in its
mode-set routine **[VENDOR]**.

### 4.7.3 Exact hits worth knowing

| Mode | Clock | Solution | Word | Two-step |
|---|---|---|---|---|
| 1280x1024@60 | 108,000 kHz | M = 8, N = 1, P1 = 1, P2 = 5 | `0xa9373fbc` | no |
| 1024x768@75 | 78,750 kHz | M = 7, N = 1, P1 = 1, P2 = 6 | `0xa9273f78` | no |
| 800x600@60 | 40,000 kHz | M = 32, N = 3, P1 = 3, P2 = 6 | `0xaa25203b` | no |
| 1920x1080@60 | 148,500 kHz | M = 11, N = 1, P1 = 1, P2 = 5 | `0xa9373f17` | yes |
| 1024x768@60 | 65,000 kHz | M = 26, N = 3, P1 = 3, P2 = 3 | `0xaa5520fe` | no |

All five have been programmed on hardware through this path **[HW]**.

### 4.7.4 Mode admission in the Linux driver

`drm-wildcat/wildcat_modeset.c`, `wc_mode_check()`, backs both the connector and pipe callbacks.
It validates timing order and the 4096x4096 coordinate caps, rejects interlace, stereo, composite
sync, doublescan and multiscan, and requires a reachable PLL clock. The full 4/4/1/1/4/1 descriptor
ladder, with each 4 KiB alignment, and a complete invalid span must fit BAR0. On this two-Cougar
board both calls to `wc3d_plan_target()` must also succeed, including the private color/accumulation
reservation after that ladder. Thus raising the coordinate caps does not admit a mode that loses
its hidden/private storage. The RGB332 path separately retains `WC_SCRATCH_SIZE = 2048 * 1200`.

`wc_modeset()` caches `cpu_vram_bytes = invalid - img0`; the DMA/readback diagnostics use this bound
instead of the old fixed 30 MiB. BAR0 was already mapped in full; the converted CPU upload row is
now sized for 4096 pixels (`wildcat_main.c`). Two focused raster witnesses pass **[HW]**:

| Raster | Stride, pixels | CPU window end | Private base + bytes | Reservation end |
|---|---:|---:|---:|---:|
| 1920x1600 | 2048 | 49,152,000 | 52,428,800 + 73,728,000 | 126,156,800 |
| 2304x1024 | 4096 | 62,914,560 | 67,108,864 + 56,623,104 | 123,731,968 |

Both ends are below BAR0's 134,217,728 bytes. The wider witness uses `dma_scanout=0` and exercises
the enlarged CPU row. Both pass actual scanout identity/inverse signatures and DPMS recovery.
The Dell P2314T advertises neither timing, so these prove raster generation and memory bounds,
not monitor compatibility or arbitrary large-mode 3D rendering. Evidence:
`findings/phase6_kms/h11_large_focused_2026-11-03.log`.

The connector remains DVI-I with preferred depth 24 and minimum framebuffer dimensions 32x32 for
the hardware cursor. The no-EDID fallback still offers conservative modes up to 1920x1200.

---

## 4.8 From a display mode to register values

Every formula below is extracted from `jfb_load_sync_regs`, and every value it produces was verified
byte-exact against the registers the boot firmware had already programmed for 1280x1024@60 **[HW]**.
Every code block in this section is quoted from the same function of the reference driver,
`drm-wildcat/wildcat_modeset.c`, `wc_modeset()`, which is reproduced in order in
[§4.9.1](#491-the-write-sequence).

### 4.8.1 Horizontal: half-pixels, active-first

Horizontal registers count **half-pixels** (two dots per clock) and are written **active-first**.
Each term truncates independently:

```c
	u32 hss = (w >> 1) + ((mode->hsync_start - w) >> 1);
	u32 hse = hss + ((mode->hsync_end - mode->hsync_start) >> 1);
	u32 htot = hse + ((mode->htotal - mode->hsync_end) >> 1);
```

| Register | Value |
|---|---|
| `CG_HORIZONTAL_SYNC` `0x80fc` | `hse << 16 \| hss` |
| `CG_HORIZONTAL_BLANK` `0x80f8` | `htot << 16 \| (w >> 1)` |
| `CG_HORIZONTAL_SHIFT_ENABLE` `0x8100` | `(ceil(w / (4n)) * n) << 17 \| htot` |

### 4.8.2 Vertical: half-lines

The vertical timing generator counts **half-lines**. The vendor's mode table stores porches at twice
the line values, and the hardware readback confirms it: `CG_VERTICAL_BLANK_P5` at 1280x1024 reads
`0x08540800` = `2132 << 16 | 2048` = twice 1066 and twice 1024 **[HW]**.

```c
	u32 va = h * 2;
	u32 vss = va + (mode->vsync_start - mode->vdisplay) * 2;
	u32 vse = vss + (mode->vsync_end - mode->vsync_start) * 2;
	u32 vtot = vse + (mode->vtotal - mode->vsync_end) * 2;
```

For a progressive, non-stereo mode the vertical **region** registers P0..P4 are written zero and only
P5 carries data: `CG_VERTICAL_SYNC_P5` = `vse << 16 | vss`, `CG_VERTICAL_BLANK_P5` =
`vtot << 16 | va`. Interlaced and stereo modes use a second field chain in P4/P5 — that arithmetic is
transcribed in the vendor driver but has never been exercised
([§4.18](#418-open-questions-and-unverified-items)).

### 4.8.3 Resolver

```c
	t = ((w + n - 1) / n + 31) >> 5;
	resolver = ((w - (t - 1) * n * 32 + n * 4 - 1) / (n * 4)) << 28 |
		   (h - 1) << 16 | t << 8;
```

`t` is the number of 32-pixel tile columns per Cougar and the top nibble is the last column's
leftover in units of `4n` pixels. At 1280x1024 with two Cougars this is `0x83ff1400`; at 1024x768 it
is `0x82ff1000` **[HW]**.

### 4.8.4 Video clock control

`CG_VIDEO_CLOCK_CONTROL` base is `dpc << 20 | dpc << 16 | dpc << 12`, where `dpc` is the vendor's
dots-per-clock table indexed by Cougar count and equals `log2(n)`. Two Cougars give `0x00111000`.
Bit 2 is suppressed on this board family (the vendor's configuration routine hard-codes the
suppression flag) and bit 1 only matters on one-Cougar boards **[VENDOR]**:

```c
	vcc = n == 2 ? 0x111000 : 0;
	if (n == 1 && !wc->suppress_1c_vcc_bit1)
		vcc |= 2;
```

The register is then written five times during the sequence with a rising ladder of enable bits —
`vcc`, `vcc | 0x01000000`, `vcc | 0x01000001` (twice, once per Cougar routing), `vcc | 0x03000001` —
each with a 1000 µs settle where the vendor has one.

### 4.8.5 Video timing generator control

```c
	vtg = WC_VTG_CTRL_BASE | (wc->vtg_bit18 ? WC_VTG_CTRL_BIT18 : 0);
	if (mode->flags & DRM_MODE_FLAG_PHSYNC)
		vtg |= WC_VTG_CTRL_HSYNC_POS;
	if (mode->flags & DRM_MODE_FLAG_PVSYNC)
		vtg |= WC_VTG_CTRL_VSYNC_POS;
	shift = n == 1 ? 5 : n * 4 + 0xd;
	vtg_full = vtg | shift << 8;
```

| Term | Value | Source |
|---|---|---|
| base | `0x2`, or `0x40002` where board strap `0x32b9` bit 2 is set | [VENDOR] |
| positive HSync | `\| 0x01000000` | [VENDOR] |
| positive VSync | `\| 0x02000000` | [VENDOR] |
| dots-per-clock shift | `5` for one Cougar, `4n + 13` otherwise (`0x15` for two) | [VENDOR] |
| final enable | set bit 0, set `0x000f0000`, clear bit 1 | [VENDOR] |

**Bit 1 is the video-timing blank bit** (1 = blanked): the value programmed during timing carries it
set, the final enable clears it, and the vendor's DPMS routine toggles exactly this bit and nothing
else. The bit has no name in any binary and the meaning is **[INFERRED]** from those two behaviours.

**Bit 5 reads back set although nothing writes it**: the driver writes `0x030f1501` and the register
reads `0x030f1521` **[HW]** (per Cougar, `0x030f1521` on Cougar 0 and `0x03001523` on Cougar 1).
Whether it is a read-only status bit or a bit the timing generator re-asserts is undecided
**[INFERRED]**; the distinction has never been tested with a deliberate write. The register's full
bit inventory is [§2.10.5](02-register-map.md).

In the vendor code an **analog**-composite-sync mode sets bit 3 of the value programmed during
timing and clears bits 17 and 16 of the final word, and a **digital**-composite-sync mode sets bit 3
and clears bit 17 only; the analog case additionally sets `CG_RAMDAC_CONTROL` bit 26 **[VENDOR]**.
Neither reference driver drives those paths, and what the digital-composite flag does physically is
unknown ([§4.15.3](#4153-the-vendor-mode-table)).

### 4.8.6 RAMDAC control

```c
	clksrc = readl(regs + WC_PY_CLKSRC);
	ramdac = (clksrc & WC_PY_CLKSRC_DISP0) ? 0x300000 : 0;	/* head-0 display present */
	ramdac |= n == 1 ? 0x70000 : n == 2 ? 0x30000 : 0x10000;
	ramdac |= 0x8000000;	/* internal RAMDAC PLL (WC4 never suppresses) */
```

The word is written once per Cougar with `i << 12` added, each write under that Cougar's own routing.
Bit 3 of the Python-block register at `0x31c0` is head-0 **display present** and bit 5 is head-1: the
vendor's DDC routine selects mask `8` for monitor 0 and `0x20` for monitor 1 and returns without even
attempting EDID when the bit is clear (`WCdoDDC`) **[VENDOR]**. The reference driver's word preserves
both across its read-modify-write of the same register; the vendor's own write of that register is a
*fresh* word, not a merge ([§4.9.1](#491-the-write-sequence)). Because this term depends on a live read, the RAMDAC word
cannot be predicted offline.

### 4.8.7 Pixel FIFO

```c
	ratio = ((achieved / 1000) << 14) / n / wc->clkgen_c2;
	fa  = (ratio * 24 + 0xffff) >> 16;
	fb1 = ((ratio * 79 + 0xffff) >> 16) + 6;
	fb2 = fb1 + fa;
	fc1 = ((ratio * 83 + 0xffff) >> 16) + 6;
	fc2 = fc1 + fa;
```

with

```
CG_PIXEL_FIFO_DIRECT_ACCESS_CONTROL = 0x80000000 | fb2 << 24 | fb1 << 16 | fc2 << 8 | fc1
CG_PIXEL_FIFO_CONTROL               = 0x39000000 | fb2 << 16 | 0x3900 | fc2
```

`clkgen_c2` is the board strap byte at `0x32b2` multiplied by two — 182 on this board, i.e. 91 MHz
**[HW]**. `ratio` is a 16.16 fixed-point value. The megahertz figure is the **achieved** clock
divided by 1000 with truncation, so every FIFO byte moves if the solver lands off the nominal clock;
an oracle must use the solver's actual output, not the requested clock.

### 4.8.8 Multiview pixel align

```c
	delta = (vtot * 6 + 999) / 1000;
	thresh = ((vtot * 6 + 999) / 500) & ~1u;
	if ((vss - va) * 2 > thresh)
		pos = va + delta;
	else if ((vse - vss) * 2 > thresh)
		pos = vss + delta;
	else
		pos = vse + delta;
	align = (pos >> 1) << 7;
```

This picks a vertical position just inside the longest blanking sub-region. **It is then thrown
away**: on a single-head progressive board the multiview tail writes
`CG_MULTIVIEW_PIXEL_ALIGN_CONTROL = 0`, so the register's final value after a complete mode-set is
zero **[VENDOR]**. The computation is reproduced anyway because the sequence writes it once in the
middle, and a port that skips it diverges from the vendor's register history even though it lands on
the same final value.

### 4.8.9 Display clip

`CG_DISPLAY_CLIP_LOW = 0` and `CG_DISPLAY_CLIP_HIGH = (h-1) << 16 | (w-1)` for a full-screen single
head. This window is what separates two heads in a spanning configuration — both heads scan out of
the same BAR0 origin and are distinguished only by their clip windows **[VENDOR]**.

### 4.8.10 Known deltas from what the boot firmware leaves

The Linux driver follows the Solaris driver, not the boot firmware, and inherits three differences
**[HW]**. All three run correctly on the monitor:

| Value | Vendor driver | Boot firmware |
|---|---|---|
| pixel-FIFO `a` addend | `ceil(ratio * 24)` (2 at 108 MHz) | one higher |
| `CG_PIXEL_FIFO_CONTROL` low byte | `c2` | `c1` |
| multiview align, final | `0` | left set (`0x20540` at 1280x1024) |

---

## 4.9 The complete mode-set sequence

### 4.9.1 The write sequence

This is the whole ordered sequence, from `drm-wildcat/wildcat_modeset.c`, `wc_modeset()`. The
computed values it consumes are those of [§4.8](#48-from-a-display-mode-to-register-values); the
write **order** is preserved from the vendor's `jfb_load_sync_regs`, and the 1000 µs delays are the
vendor's own.

```c
	/* ---- jfb_video_init steps 4+5: route, clear multisample links ---- */
	wc_write_gsr(wc, wc->gsr_main);
	writel(0, regs + WC_CG_MSLINK0);
	writel(0, regs + WC_CG_MSLINK1);
	writel(0, regs + WC_CG_MSLINK2);
	writel(0, regs + WC_CG_MSLINK3);

	/* ---- jfb_load_sync_regs ---- */
	writel(0, regs + WC_PY_MODE_ACK);
	v = clksrc | 4;
	if (clksrc & 8)
		v = clksrc | 5;
	if (v & 0x20)
		v |= 0x10;
	writel(v, regs + WC_PY_CLKSRC);
	wc_write_gsr(wc, wc->gsr_main);
	writel(vtg_full, regs + WC_CG_VTG_CTRL);
	writel(vcc, regs + WC_CG_VIDEO_CLK_CTRL);

	/* PLL: >120MHz clocks whose word has P1=1 start on a boosted (i.e.
	 * divided-down) post-divider; the real word is restored at the end */
	if ((pll & 0x70000) == (u32)wc_pll_pval[1] << 16 && achieved > 120000) {
		u32 div = 2;

		while (achieved / div >= 120000 && div < 8)
			div++;
		wc_pll_load(wc, (pll & 0xfff8ffff) |
				(u32)wc_pll_pval[div] << 16);
		boost = true;
	} else {
		wc_pll_load(wc, pll);
	}
	udelay(1000);
	writel(vcc | 0x1000000, regs + WC_CG_VIDEO_CLK_CTRL);
	udelay(1000);
	if (wc->gsr_slave) {
		wc_write_gsr(wc, wc->gsr_slave);
		writel(vcc | 0x1000001, regs + WC_CG_VIDEO_CLK_CTRL);
		udelay(1000);
		wc_write_gsr(wc, wc->gsr_load);
	}
	writel(vcc | 0x1000001, regs + WC_CG_VIDEO_CLK_CTRL);
	udelay(1000);
	if (wc->gsr_slave)
		wc_write_gsr(wc, wc->gsr_main);
	writel(vtg_full, regs + WC_CG_VTG_CTRL);
	writel(WC_DPMS_ON, regs + WC_DPMS_STATE);
	writel(vcc | 0x3000001, regs + WC_CG_VIDEO_CLK_CTRL);

	writel(resolver, regs + WC_CG_RESOLVER);
	writel(fb2 << 24 | 0x80000000 | fb1 << 16 | fc2 << 8 | fc1,
	       regs + WC_CG_FIFO_DA_CTRL);
	writel(0x39000000 | fb2 << 16 | 0x3900 | fc2, regs + WC_CG_FIFO_CTRL);
	writel(readl(regs + WC_CG_CURSOR_CTRL) & ~0x80000,
	       regs + WC_CG_CURSOR_CTRL);	/* clear doublewide bit */
	writel(hse << 16 | hss, regs + WC_CG_HSYNC);
	writel(htot << 16 | (w >> 1), regs + WC_CG_HBLANK);
	writel((DIV_ROUND_UP(w, n * 4) * n) << 17 | htot,
	       regs + WC_CG_HSHIFT_EN);
	for (i = 0; i < 5; i++) {	/* P0..P3 zero + P4 (no dup chain) */
		writel(0, regs + WC_CG_VSYNC_P(i));
		writel(0, regs + WC_CG_VBLANK_P(i));
	}
	writel(vse << 16 | vss, regs + WC_CG_VSYNC_P(5));
	writel(vtot << 16 | va, regs + WC_CG_VBLANK_P(5));
	writel(1, regs + WC_CG_TIMING_LATCH);
	writel(align, regs + WC_CG_MVIEW_ALIGN);
	writel(0, regs + WC_CG_CLIP_LOW);
	writel((h - 1) << 16 | (w - 1), regs + WC_CG_CLIP_HIGH);

	/* per-cougar RAMDAC reload, each under its own routing */
	for (i = 0; i < n; i++) {
		wc_write_gsr(wc, WC_GSR_ROUTE_COUGAR(i) | WC_GSR_ROUTE_BASE);
		writel(ramdac | (u32)i << 12, regs + WC_CG_RAMDAC_CTRL);
	}

	/* final VTG enable — issued under the LOAD routing, as jfb does */
	if (wc->vtg_bit18)
		vtg_final = ((vtg & ~2u) | shift << 8) | 1;
	else
		vtg_final = vtg_full | 1;
	if (wc->gsr_slave) {
		wc_write_gsr(wc, wc->gsr_slave);
		writel(vtg_final, regs + WC_CG_VTG_CTRL);
		writel(0, regs + WC_CG_MVIEW_DONE);
		udelay(1000);
	}
	if (!wc->vtg_bit18)
		vtg_final = (vtg_full & ~2u) | 1;
	vtg_final |= 0xf0000;
	/* (sync-on-green / composite-sync would clear bits 17/16 here) */
	wc_write_gsr(wc, wc->gsr_load);
	writel(vtg_final, regs + WC_CG_VTG_CTRL);

	udelay(1000);
	writel(0x80000000, regs + WC_CG_MVIEW_DONE);
	if (wc->gsr_slave)
		wc_write_gsr(wc, wc->gsr_main);
	if (boost) {
		wc_pll_load(wc, pll);
		udelay(1000);
	}
	writel(0xffffffff, regs + WC_CG_UNBLANK0);	/* unblank regs are */
	writel(0x03ffffff, regs + WC_CG_UNBLANK1);	/* enabled on WC4    */
	wc_write_gsr(wc, WC_GSR_ROUTE_BASE | WC_GSR_ROUTE_ALL);
	writel(0, regs + WC_PY_INTERLACE);

	/* ---- jfb_video_layout: buffer bases + direct-access config ----
	 * (reproduces the live OBP layout byte-for-byte at 1280x1024) */
	logw = order_base_2(w);
	stride = 1u << logw;
	bytes = stride * h;
	imgspan = bytes * 4;
	img0 = wc->fb_base32;
	img1 = ALIGN(img0 + imgspan, SZ_4K);
	ovl0 = ALIGN(img1 + imgspan, SZ_4K);
	ovl1 = ALIGN(ovl0 + bytes, SZ_4K);
	depth = ALIGN(ovl1 + bytes, SZ_4K);
	stencil = ALIGN(depth + imgspan, SZ_4K);
	invalid = ALIGN(stencil + bytes, SZ_4K);
	wc_write_gsr(wc, wc->gsr_main);
	writel(img0, regs + WC_FB32_ADDR0);
	writel(img1, regs + WC_FB32_ADDR1);
	writel(ovl0, regs + WC_FB8_ADDR0);
	writel(ovl1, regs + WC_FB8_ADDR1);
	writel(depth, regs + WC_CG_DEPTH_ADDR);
	writel(stencil, regs + WC_CG_STENCIL_ADDR);
	writel(invalid, regs + WC_CG_INVALID_ADDR);
	writel(logw << 16 | 0x1a000088, regs + WC_CONFIG);
	writel((h - 1) << 16 | (w - 1), regs + WC_RESOLUTION);

	/* ---- jfb_multiview_init, single-head tail ---- */
	wc_write_gsr(wc, WC_GSR_ROUTE_BASE | WC_GSR_ROUTE_ALL);
	writel(0x20, regs + WC_PY_MVIEW_MODE);
	writel(0, regs + WC_CG_MVIEW_ALIGN);
```

Points a port must not lose:

- The Python-block clock-source register is read before it is written, and the two display-present
  bits decide the value — but note a divergence. The vendor writes a **fresh** word: `4`, or `5` when
  bit 3 is set, then `| 0x10` when bit 5 is set, discarding every other bit **[VENDOR]**. The
  reference driver ORs those same terms into the whole word it read, which writes back the read
  word's upper 24 bits — and on this register only bits 7:0 are state, the upper bits being a
  read-path echo ([§2.4.5](02-register-map.md)). The vendor's form is the safer one to port. The
  mode-change acknowledge register is written zero first.
- The **slave** passes are not a second head — they bring up the second Cougar of the same head
  ([§4.16](#416-heads-pipes-and-cougars)). They run whenever the slave routing word is non-zero,
  which on this board it is.
- The final VTG enable is issued under the **load** routing, not the main routing.
- The unnamed register at `0x80dc` is written `1` immediately after all H and V timing registers and
  before the routing/RAMDAC block. Its role as a timing commit strobe is **[INFERRED]** purely from
  that position.
- The multisample link banks are zeroed at the start. The Solaris driver's video init clears them
  through a second `0x400`-byte window at BAR1 `0xa000` — at `0xa060`, `0xa064`, `0xa158` and
  `0xa15c` **[VENDOR]** — which reads as an alias of the `0x8000` window **[HW]**, while its
  save/restore path and its link-bank ioctl use `0x8000`; the banks are in any case irrelevant to
  single-sample scanout after the fast clear **[HW]**, and clearing the `0x8000` copies has no
  observed effect either way.
- The tail leaves broadcast routing installed. The truecolor step that follows restores `gsr_main`
  *before* touching the command FIFO.

### 4.9.2 Worked example: 1280x1024 at 60 Hz, two Cougars

Timing: 1280/1328/1440/1688 horizontal, 1024/1025/1028/1066 vertical, 108,000 kHz, positive H and V
sync.

| Quantity | Value |
|---|---|
| `hss` / `hse` / `htot` / `w >> 1` | 664 / 720 / 844 / 640 |
| `va` / `vss` / `vse` / `vtot` (half-lines) | 2048 / 2050 / 2056 / 2132 |
| PLL word (M = 8, N = 1, P1 = 1, P2 = 5) | `0xa9373fbc`, exact, no two-step |
| `CG_HORIZONTAL_SYNC` | `0x02d00298` |
| `CG_HORIZONTAL_BLANK` | `0x034c0280` |
| `CG_HORIZONTAL_SHIFT_ENABLE` | `0x0280034c` |
| `CG_VERTICAL_SYNC_P5` | `0x08080802` |
| `CG_VERTICAL_BLANK_P5` | `0x08540800` |
| `CG_RESOLVER_CONTROL` (`t` = 20, leftover 8) | `0x83ff1400` |
| `CG_VIDEO_CLOCK_CONTROL` base | `0x00111000` |
| `CG_VTG_CONTROL` during timing / final | `0x03001502` / `0x030f1501` |
| pixel-FIFO `ratio`, `a`, `b1`, `b2`, `c1`, `c2` | 4861, 2, 12, 14, 13, 15 |
| `CG_PIXEL_FIFO_DIRECT_ACCESS_CONTROL` | `0x8e0c0f0d` |
| `CG_PIXEL_FIFO_CONTROL` | `0x390e390f` |
| multiview align (transient) | `0x00020500`, then 0 |
| `CG_DISPLAY_CLIP_LOW` / `_HIGH` | `0x00000000` / `0x03ff04ff` |
| `CG_DIRECT_ACCESS_CONFIGURATION` / `_DESKTOP_SIZE` | `0x1a0b0088` / `0x03ff04ff` |
| per-Cougar RAMDAC routing / value | `0x010f0101` with `ramdac`, `0x010f0202` with `ramdac \| 0x1000` |

For 1920x1080 at 60 Hz (2200 x 1125 totals, 148,500 kHz) the same arithmetic gives
`CG_HORIZONTAL_SYNC` `0x040203ec`, `CG_HORIZONTAL_BLANK` `0x044c03c0`, `CG_VERTICAL_SYNC_P5`
`0x08820878`, `CG_VERTICAL_BLANK_P5` `0x08ca0870`, `CG_DIRECT_ACCESS_DESKTOP_SIZE` `0x0437077f`, and
a resolver of `8 << 28 | 1079 << 16 | 30 << 8`. All were read back byte-exact **[HW]**.

### 4.9.3 What surrounds the sequence

`wildcat_pipe_enable()` wraps it:

1. refuse if the engine is wedged; tear down native multisample if it is active;
2. `wc_ring_drain()` and `wc_rop_wait()` — finish DMA to the old surface and drain the 2D engine;
3. `wc_vrt_forget_period()` — clear the stored retrace period, so that a period left over from a
   faster mode cannot make every edge of a slower mode look late;
4. `wc_modeset()`;
5. arm the retrace interrupt with the period **computed from the mode just programmed**
   (`htotal * vtotal / clock`) rather than measured, so the first swap after a mode change is as safe
   as the thousandth;
6. the truecolor tail of [§4.5.3](#453-the-truecolor-tail-of-a-mode-set), or the 8bpp palette load;
7. a full-frame scanout flush, then enable DRM vblank on the CRTC.

---

## 4.10 Blanking, unblank and DPMS

### 4.10.1 The registers

| Register | Values |
|---|---|
| `CG_DPMS_CONTROL` `0x80e4` | 0 = Off, 1 = Suspend, 2 = Standby, 3 = On |
| `CG_VTG_CONTROL` `0x80ec` bit 1 | 1 = video timing blanked |
| unnamed `0x81a8` / `0x81ac` | output unblank; written `0xffffffff` / `0x03ffffff`, enabled on this generation |

The DPMS state names are the vendor driver's own power-management property strings **[VENDOR]**.

### 4.10.2 What each driver does

The vendor's DPMS routine writes the DPMS register **first**, then read-modify-writes only bit 1 of
`CG_VTG_CONTROL` — set for Off, Suspend and Standby, cleared for On — so the enable bit, the
`0x000f0000` field and the sync polarities all survive a DPMS cycle. It routes with a per-pipe
"load2" word (which a spanning X server widens to cover both heads) and, asymmetrically, leaves the
main routing installed on exit rather than restoring the entry routing **[VENDOR]**.

`wildcat_set_dpms()` now reproduces the two-register transaction under the engine exclusion and
a drained ring. It parks on `gsr_load` (the vendor's Load2 for this topology), preserves the
master VTG's other bits, and restores the resting routing through the IRQ-safe park helpers.
It does not broadcast the master's readback over the slave Cougar's different VTG word.

The atomic connector enum `WILDCAT_DPMS` uses DRM values 0 On, 1 Standby, 2 Suspend, 3 Off. The
hardware word is `3 - value`. This property keeps the CRTC timing and framebuffer in place;
DRM's standard legacy DPMS property instead maps every non-On value to ACTIVE=false. The DDX's
`wildcat_crtc_dpms()` uses the explicit property, with its previous behavior as the old-kernel
fallback. Ordinary pipe disable also sets the blank bit and both sync enables off.

All four states pass register and scanout recovery checks **[HW]**. Both raw KMS and `xset dpms
force standby/suspend/off` produce words 2/1/0 and VTG `0x030f1523` at the pinned mode; On restores
3 and `0x030f1521`. The raw test's scanout signature returns exactly without a modeset.
Evidence: `findings/phase6_kms/h11_{gamma_dpms_focused,xgamma_dpms}_2026-11-03.log`.
Harnesses still disable automatic DPMS and screen saving before any graphics measurement.

### 4.10.3 What a mode-set destroys

Once the truecolor path has filled the overlay buffers with the transparency key, the firmware
console's text is gone; only a firmware reset brings it back. Pipe disable restores the console
colour-model descriptors but not the console pixels **[HW]**:

```c
	if (wc->truecolor)
		wc_write_cmc(wc, wc_cmc_console);
```

Pipe disable also disarms the retrace interrupt and drains the ring first, so nothing is left waiting
for a blanking edge that is about to stop happening.

---

## 4.11 The vertical-retrace interrupt

### 4.11.1 The leaf and the top-level source

The vertical-retrace (VRT) leaf lives in the Cougar control/status register, BAR1 `0x8044`
(word `0x2011`) — the same register whose bit 2 reports engine idle:

| Bit | Name | Meaning |
|---|---|---|
| `0x00010000` | `WC_STATUS_VRT_EN` | enable the retrace flag |
| `0x01000000` | `WC_STATUS_VRT_PEND` | retrace pending, write 1 to clear |
| `0x10000000` | `WC_STATUS_PAUSE_PEND` | unrelated paused-DMA indication, write 1 to clear |
| `0x007f000b` | `WC_STATUS_KEEP` | bits that must be preserved on every write |

The leaf reaches the CPU through the routed subsystem source (`0x00080000` in the top-level status
register `0x3000`), which is **level-driven by the OR of the Cougar leaves**. The leaf must therefore
be cleared *before* the top-level source is acknowledged, or the source immediately reasserts
**[VENDOR]** — and the acknowledgement must be made under a routing that write-enables at least the
Cougars the arm was made under, or the line re-fires forever ([§1.8.1](01-hardware-overview.md)).
`drm-wildcat/wildcat_dma.c`, `wc_irq()` bounds that failure mode explicitly: consecutive
acknowledgements with no reachable leaf are counted, and after 1024 of them the source is masked and
an error names the routing.

The acknowledgement word is built, not copied (`drm-wildcat/wildcat_dma.c`, `wc_irq()`):

```c
		u32 csr = readl(wc->regs + WC_STATUS);
		u32 ack = csr & WC_STATUS_KEEP;

		if (wc->vblank_irq_enabled || wc->swap_vrt_armed)
			ack |= WC_STATUS_VRT_EN;
		if (csr & WC_STATUS_VRT_PEND) {
			ack |= WC_STATUS_VRT_PEND;
			...
		}
		if (csr & WC_STATUS_PAUSE_PEND) {
			ack |= WC_STATUS_PAUSE_PEND;
			...
		}
```

Two properties matter. The pending bits are write-one-to-clear, and only those observed set — and
therefore serviced in this entry — are written back, so the handler never acknowledges an edge it did
not handle. And the enable bit is rebuilt from current demand rather than copied out of the read, so
an arm owned by one path is neither silently inherited nor silently dropped by the other.

### 4.11.2 Arming

Both the DRM vblank callbacks and the internal swap arming use the same read-modify-write, taking
care not to steal the edge from a poll that already owns it (`drm-wildcat/wildcat_dma.c`,
`wc_enable_vblank()` and `wc_vrt_arm()`):

```c
	if (!wc->vblank_polling) {
		csr = readl(wc->regs + WC_STATUS);
		writel((csr & WC_STATUS_KEEP) | WC_STATUS_VRT_EN |
		       WC_STATUS_VRT_PEND, wc->regs + WC_STATUS);
	}
```

The retrace interrupt stays armed for as long as the display is up, not only while a swap waits: 60
to 75 interrupts a second is negligible, and a *previous* serviced edge is what lets the driver tell
a punctual edge from a late one.

### 4.11.3 The refresh period is computed, not measured

`vrt_period_ns` is not measured. It is set only by `wc_vrt_arm()`, from the mode that was just
programmed, and cleared by `wc_vrt_forget_period()` and by pipe disable. The retrace handler
timestamps each serviced edge and compares the interval against that stored period: an interval
longer than `period + 150 µs` marks the edge as serviced late, which is what makes an asynchronous
swap hold for the next edge instead of releasing into a frame that has already started. Any path that
changes the timing must therefore call `wc_vrt_forget_period()`, and pipe-enable re-seeds the period
from the mode (`drm-wildcat/wildcat_display.c`, `wildcat_pipe_enable()`):

```c
		u32 period_ns = m->clock ?
			(u32)div_u64(1000000000ull * m->htotal * m->vtotal,
				     (u64)m->clock * 1000ull) : 0u;
```

### 4.11.4 The write window used by the mode-set

The blanking interval is only about **650 µs** at 1280x1024. A sleeping 50–100 µs poll occasionally
resumed after the whole window and produced one mixed frame, so the driver's mode-set and swap paths
use a deliberately busy 1 µs poll with a roughly 40 ms (two-frame) budget
(`drm-wildcat/wildcat_modeset.c`, `wc_vblank_window_open()`) **[HW]**:

```c
	csr = readl(regs + WC_STATUS);
	writel((csr & WC_STATUS_KEEP) | WC_STATUS_VRT_EN | WC_STATUS_VRT_PEND,
	       regs + WC_STATUS);
	readl(regs + WC_STATUS);
	spin_unlock_irqrestore(&wc->irq_lock, flags);
	for (i = 40000; i; i--) {  /* ~40ms: more than two frames */
		if (readl(regs + WC_STATUS) & WC_STATUS_VRT_PEND) {
			if (READ_ONCE(wc->vblank_irq_enabled) &&
			    drm_dev_has_vblank(&wc->drm))
				drm_crtc_handle_vblank(&wc->pipe.crtc);
			return true;
		}
		udelay(1);
	}
	return false;
```

While the poll owns the leaf it masks the top-level subsystem source so the interrupt handler cannot
consume the edge first; DMA completion interrupts stay live. The close path restores the enable mask,
acknowledges the latched top summary, and puts back any arming that an asynchronous swap owns. On
timeout the caller simply proceeds — the worst case is one visibly torn frame.

### 4.11.5 DRM vblank and page flips

With the interrupt installed, `drm_vblank_init(dev, 1)` is called and the pipe's enable/disable
vblank callbacks demand-arm the leaf. Only DRM's own demand produces a DRM vblank event: an
asynchronous swap arms the same leaf for itself, and feeding those edges to the vblank handler would
advance a media stream counter nobody enabled.

Legacy page flip is event-driven and tear-free, but **not zero-copy**: the client framebuffer is
uploaded into the fixed IMAGE storage, which gives 15–20 flips per second at 1920x1080 while the
reported counter remains the physical retrace count **[HW]**. Atomic update copies first and then
arms the pending event for the following real retrace edge, falling back to immediate delivery for
mode-sets and disabled CRTCs (`wildcat_pipe_update()`).

Hardware gating for this path is 120 consecutive vblank waits measured at 60.0–60.5 Hz followed by 60
event-driven flips and restoration of the original framebuffer
(`drm-wildcat/tests/wcvblank.c`) **[HW]**.

**A "vblank wait timed out" warning at module load on a machine with a slow serial console is not a
driver defect.** The generic helper waits 100 ms — six refresh periods at 60 Hz — and a 9600-baud
console transmitting one long message with interrupts disabled on the CPU that receives the interrupt
costs about 104 ms. With the console quiet, twelve loads produced zero warnings, while a 45x heavier
damage load produced none either **[HW]**. Quiet the console before drawing conclusions, and before
any hand-run timing comparison.

### 4.11.6 The vendor waits in the command stream instead

The vendor's own buffer swap waits for the retrace **inside the command stream** — barrier words
`0x530d0000`, `0x535e0000 | interval` and `0x531c0000`, with a no-op skip count when vsync is off —
and issues the display select in the same request **[VENDOR]**. The words have been measured on this
board **[HW]**:

- `0x531c0000` is the engine-side vertical-retrace wait: a fill queued behind it landed in blanking
  on every swap.
- `0x530d0000` and `0x535e0000` with interval 0 are satisfied at once on an engine that has already
  drained.
- **While the Cougar sits in a wait it answers no MMIO read** — a concurrent frame-signature read
  took the bus error and panicked the host. An in-stream wait therefore makes the display registers
  unreadable for most of every frame, which is incompatible with any instrument or scanout-position
  query that does not use the guarded accessors.
- None of the words replaces the CPU-side render finish before the display select.

The Linux driver therefore keeps holding on the CPU and releasing in the retrace interrupt. The full
measurement is [§12.4.5](12-buffers-and-presentation.md).

### 4.11.7 The X side

The X driver implements Present's `get_crtc`, `get_ust_msc` and `queue_vblank` against the real DRM
vblank, with a 64-bit media-stream-counter extension
(`xorg-video-wildcat/src/wildcat_present.c`). This matters: a driver that registers Present **without**
a CRTC lookup gets the X server's own invented 60 Hz counter instead, and any client that uses the
default swap interval is then capped near 60 fps regardless of the real refresh — measured as 59.7
fps on a 75.03 Hz screen, with 16.75 ms per frame collapsing to the true 13.31 ms when the client
disables the wait **[HW]**.

---

## 4.12 Scanout position and frame counters

### 4.12.1 `CG_FRMLN`

BAR1 `0x8050` (word `0x2014`) is read-only and is the beam position; the register-level entry is
[§2.11.3](02-register-map.md). Measured over 4000 samples and
checked against the driver's own programmed blanking register **[HW]**:

| Bits | Meaning |
|---|---|
| 15:0 | **half-lines**, counting from zero through exactly `2 * vtotal` |
| 20:16 | a five-bit frame counter |
| 21 | set in every sample; **meaning unknown**, reported rather than interpreted |
| 31:22 | always zero, therefore unproven |

The half-line unit is proven against the programmed registers: `CG_VERTICAL_BLANK_P5` `0x08ca0870`
gives 2250 half-lines = 1125 lines and `CG_VERTICAL_SYNC_P5` `0x08820878` gives sync lines 1084..1089
— textbook 1920x1080 at 60 Hz.

The decoder is pure and shared with a host oracle (`drm-wildcat/wildcat_scanout.h`,
`drm-wildcat/tests/check_wc_scanout.c`):

```c
	frame_half_lines = vtotal * 2u;
	half_line = (raw & WC_FRMLN_HALF_LINE_MASK) % frame_half_lines;
	line = half_line >> 1;

	position->half_line = half_line;
	position->frame = (raw & WC_FRMLN_FRAME_MASK) >>
			  WC_FRMLN_FRAME_SHIFT;
	position->unknown21 = !!(raw & WC_FRMLN_UNKNOWN21);
	position->vpos = line < vdisplay ? (int)line :
			 (int)line - (int)vtotal;
	position->hpos = (half_line & 1u) ? (int)(htotal / 2u) : 0;
```

The hardware counter is **active-first**; DRM wants active lines positive from zero and blanking
lines negative counting toward zero, which is the `vpos` conversion above. The odd half-line phase is
represented as `htotal / 2` so the timestamp calculation keeps the precision the register supplies.

The simple display pipe installs private static vtables with no scanout-position slot, so the driver
copies the CRTC funcs and helper funcs per device and adds only the standard precise-timestamp helper
plus its own position hook, before vblank init and device registration
(`wc_install_scanout_position()`).

### 4.12.2 `CG_MVDRAWSTAT`

BAR1 `0x8164` (word `0x2059`) is read-only — nothing in any vendor binary writes it — and on this
board it reads an unarmed zero **[HW]**. Its scanline / frame / missed layout is **[INFERRED]** from
the vendor's frame-tracking arithmetic, calibrated by a routine that fills its own line counters from
the cached blanking values, so the units are scanlines; bits 31:21 are unproven.

One note on how to read it. The vendor's frame-tracking routine (`CGFrameTracking`) installs
broadcast routing `0x010f01ff`, reads the register and restores the routing it found; its sibling
(`CGGetFrameUsage`) installs the per-head form `(0x101 << (head * SubsystemBitsPerHead)) |
0x010f0000` and then restores broadcast **[VENDOR]**. Note the multiplier — the shift is by
`head * SubsystemBitsPerHead` (a vendor configuration field), not by `head`, so on any board with
more than one Cougar per head the single-shift form names the wrong Cougars for head 1. On this
single-head board the term is zero either way. Neither routing is a safety
problem — the routing rule is about CPU stores to the FIFO port, not about reads
([§4.2.2](#422-access-rules-specific-to-the-display-path)) — but a read taken under a multi-Cougar
routing is not attributable to one Cougar, and a routing write from an asynchronous reader can land
in the middle of a swap ([§4.17.2](#4172-the-frame-signature)). Read it under the resting routing, or
under the per-head form with the swap path quiesced.

### 4.12.3 The scanline-compare register

Word `0x2015` (`CG_FRMLNINT`, byte `0x8054`) sits next to the frame-line counter and is named in the
vendor's register dump, but **no vendor binary contains a producer for it**. Its compare layout and
its relationship to the interrupt leaf are unknown, which is what blocks writing it.

---

## 4.13 CLUT, gamma and the overlay palette

### 4.13.1 The port

Two registers: an index at `0x80bc` (word `0x202f`, `CG_PALETTE_INDEX`) and a data port at `0x80c0`
(word `0x2030`, `CG_PALETTE_DATA`). An entry packs three **10-bit** channels
(`drm-wildcat/wildcat_regs.h`):

```c
static inline u32 wc_clut_pack(u32 r10, u32 g10, u32 b10)
{
	return ((b10 & 0x3ff) << 20) | ((g10 & 0x3ff) << 10) | (r10 & 0x3ff);
}

static inline void wc_clut_write(void __iomem *regs, int index, u32 val)
{
	writel(index, regs + WC_CMAP_INDEX);
	writel(val, regs + WC_CMAP_DATA);
}
```

The vendor gamma ramp occupies LUT entries `0x000`–`0x0ff` and the 8bpp overlay palette occupies
`0x100`–`0x1ff`, the latter expanded from 8 to 10 bits per component by bit replication
(`CGLoadGammaHardware`, `CGLoadOverlayHardware`) **[VENDOR]**.

The port is routed like every other word in this window. The vendor writes the whole ramp once per
screen under that screen's own routing word and restores broadcast `0x010f01ff` afterwards (both of
the load routines above) **[VENDOR]**; the Linux driver writes it under the resting `gsr_main`, which
already selects both Cougars of the single head ([§4.2.1](#421-one-window-selected-by-routing)).

The vendor's user-facing gamma interface stores 16-bit values shifted down by 6 and reads them back
shifted up by 6, clamping the caller's entry count to 256 — a shorter ramp writes only that prefix
and leaves the remaining stored entries as they were (`CGSetGammaTableEXT`, `CGGetGammaTableEXT`)
**[VENDOR]**. Both are dead exports in the shipped Linux build: nothing in the kernel driver, the DDX
or the client GL library calls them.

The lane order is measured **[HW]**: with every entry's bits 9:0 zeroed a solid red frame signs as
black while green and blue are untouched, and likewise bits 19:10 carry green and bits 29:20 blue.
Each component indexes the table with its own 8-bit value — an inverted table turns a solid red
frame into exactly the signature of a solid cyan one. So `wc_clut_pack()` above is right as
written: red low, blue high.

### 4.13.2 The RGB 3-3-2 ramp used by the 8bpp fallback

The fallback's palette is generated, not stored (`drm-wildcat/wildcat_regs.h`,
`wc_load_332_clut()`):

```c
static inline void wc_load_332_clut(void __iomem *regs)
{
	int i;

	for (i = 0; i < 256; i++) {
		u32 r3 = (i >> 5) & 7, g3 = (i >> 2) & 7, b2 = i & 3;

		wc_clut_write(regs, i, wc_clut_pack(r3 * 1023 / 7,
						    g3 * 1023 / 7,
						    b2 * 1023 / 3));
	}
}
```

Index bits are 7:5 red, 4:2 green, 1:0 blue. With two bits of blue, neutral greys skew warm — an
inherent limit of the fallback, not a bug.

### 4.13.3 Gamma at truecolor

The hardware applies a gamma table to the 32bpp IMAGE plane. Set bit 0 in the IMAGE colour-mode
descriptor (`0x00010001` in all four slots) and load CLUT entries 0..255; each 8-bit component then
indexes its own 10-bit lane of the entry ([§4.13.1](#4131-the-port)). Measured on the frame
signature: an identity table built by bit replication, `e(v) = v << 2 | v >> 6`, is bit-exact with
direct scanout, and an inverted table changes the picture as expected **[HW]**. That is enough for a
DRM `GAMMA_LUT` of 256 entries: write the table through the index/data port (it auto-increments, so
one index write and 256 data writes), then switch the descriptors, both inside a vertical-blanking
window as the mode-set does ([§4.11.4](#4114-the-write-window-used-by-the-mode-set)). Entries
`0x100`–`0x1ff` belong to the 8bpp overlay palette and are untouched.

The Linux truecolor CRTC exposes `GAMMA_LUT`, `GAMMA_LUT_SIZE=256` and a legacy gamma size of 256.
DRM core translates legacy `drmModeCrtcSetGamma()` into the same atomic LUT state. The driver
requires exactly 256 complete `drm_color_lut` entries, even on an inactive CRTC, converts each
channel with `>>6`, drains engine work under `dma_mutex`/`engine_mutex`, and writes the LUT and
four descriptors inside one blanking window. A NULL LUT selects direct scanout. Modeset and
in-place recovery reload the committed LUT. The RGB332 fallback keeps its palette and advertises
no gamma support (`wildcat_display.c`, `wildcat_atomic_check()` / `wildcat_load_gamma()`).

The raw `wcdisplay` regression proves identity equals bypass bit for bit, legacy inverse gamma
equals a separately inverted framebuffer, malformed active/inactive blobs fail, and gamma
survives disable/re-enable **[HW]**. `xgamma -gamma 1`, `0.6`, `1` signs respectively
`0x34279c3c`, `0x11d5fc2b`, `0x34279c3c` on a fixed X root color **[HW]**. Evidence:
`findings/phase6_kms/h11_{gamma_dpms_focused,xgamma_dpms,final_focused}_2026-11-03.log`.

---

## 4.14 The 32x32 hardware cursor

A hardware cursor is a RAMDAC sprite: moving it writes a position register and touches **zero
framebuffer pixels**, so it cannot leave the trails a cursor composited into the scanout buffer
leaves.

### 4.14.1 Format and registers

The sprite is 32x32 at **4 bits per pixel** — 128 dwords, four dwords per row, column `c` of row `r`
at dword `r*4 + c/8`, nibble `(c & 7) * 4`, column 0 in the low nibble **[VENDOR]** (the RHEL3 DDX's
`WCRealizeCursor`, which emits the nibbles, and the kernel driver's `WCDrmCursor`, which drives the
register protocol). A full 32x32 sprite built this way renders correctly on the monitor **[HW]**.

| Register | Byte | Word | Contents |
|---|---|---|---|
| `CG_CURSOR_CONTROL` | `0x80ac` | `0x202b` | `0x60000` enable/mode; low 16 bits = `clipY << 8 \| clipX` |
| `CG_CURSOR_POSITION` | `0x80b0` | `0x202c` | `(y & 0xfff) << 16 \| (x & 0xfff)`; **bit 31 = cursor off** |
| `CG_CURSOR_SHAPE_DATA` | `0x80b4` | `0x202d` | auto-incrementing shape-RAM write port, 128 dwords |
| `CG_CURSOR_PALETTE_DATA` | `0x80b8` | `0x202e` | palette port; write `0x80000000` to reset the index, then two colours |

Nibble values: **0 = transparent, 1 = palette entry 1 (foreground), 2 = palette entry 2
(background)** **[VENDOR]** (`WCRealizeCursor` emits `(mask ? 3 : 0) & (source ? 1 : 2)`).

The low 16 bits of the control word are an **edge-clip amount** — the rows and columns to skip when
the sprite hangs off the top or left edge — not a hotspot offset. The client-side hotspot is already
folded into the position the display server asks for.

### 4.14.2 The three operations

Shape-plus-palette upload and move are separate (`drm-wildcat/wildcat_cursor.c`,
`wc_cursor_load()` and `wc_cursor_move()`):

```c
static void wc_cursor_load(struct wildcat_device *wc, const u32 *shape,
			   u32 fg, u32 bg)
{
	int i;

	writel(WC_CURSOR_ENABLE, wc->regs + WC_CG_CURSOR_CTRL);
	for (i = 0; i < WC_CURSOR_SHAPE_DWORDS; i++)
		writel(shape[i], wc->regs + WC_CG_CURSOR_SHAPE);
	writel(WC_CURSOR_PAL_RESET, wc->regs + WC_CG_CURSOR_PALETTE);
	writel(fg, wc->regs + WC_CG_CURSOR_PALETTE);
	writel(bg, wc->regs + WC_CG_CURSOR_PALETTE);
}

static void wc_cursor_move(struct wildcat_device *wc, int cx, int cy)
{
	u32 clipx = 0, clipy = 0;

	if (cx < 0) { clipx = min_t(int, -cx, WC_CURSOR_SIZE - 1); cx = 0; }
	if (cy < 0) { clipy = min_t(int, -cy, WC_CURSOR_SIZE - 1); cy = 0; }
	writel(WC_CURSOR_ENABLE | (clipy << 8) | clipx,
	       wc->regs + WC_CG_CURSOR_CTRL);
	writel((((u32)cy & 0xfff) << 16) | ((u32)cx & 0xfff),
	       wc->regs + WC_CG_CURSOR_POS);
}
```

Hiding is a single write of `0x80000000` to the position register. A shape upload is done only when
the source framebuffer identity changes; a pure move rewrites the control and position words.

The ARGB source is reduced to nibbles by alpha and luminance
(`drm-wildcat/wildcat_cursor.c`, `wc_cursor_build()`): alpha below `0x80` is transparent, otherwise
the sum of the three channels at or above 384 is foreground and below it is background. A two-colour
sprite is a hardware limit; coloured cursor themes degrade to black and white.

The mode-set read-modify-writes bit `0x80000` of the control word. The vendor sets it for an
interlaced, non-stereo mode (`(dwTimingFlags & 9) == 8`) and clears it otherwise **[VENDOR]**; the
bit has no name in any vendor binary and what it does physically is unknown. The Linux driver always
clears it, because it admits no interlaced mode
([§4.7.4](#474-mode-admission-in-the-linux-driver)).

### 4.14.3 Wiring it up, and the two traps

The cursor plane needs the CRTC's cursor pointer set explicitly, because the simple display pipe
creates the CRTC with no cursor, and the same function sets `cursor_width`/`cursor_height` to 32
(`drm-wildcat/wildcat_cursor.c`, `wildcat_cursor_init()`). The mode configuration's minimum
framebuffer dimensions must separately be low enough to accept a 32x32 framebuffer, which is set
with the rest of the mode configuration ([§4.7.4](#474-mode-admission-in-the-linux-driver)).

Two behaviours have to be got right together, and they pull in opposite directions:

- **A cursor-plane commit pulls the unchanged primary plane into the same atomic state.** With no
  damage clips the merge helper reports a full-frame update, so without a guard every pointer move
  repainted the entire screen — measured at about 48 ms per move with DMA scanout and about 790 ms
  with CPU scanout, which makes the machine unusable **[HW]**. The guard skips the flush when the
  framebuffer is unchanged *and* the commit carried no damage clips (`wildcat_pipe_update()`).
- **Because that guard exists, a zero-clip dirty-framebuffer request must be promoted.** The API
  defines zero clips as a full-frame update, which the guard would otherwise mistake for a
  cursor-only commit and silently drop — the cause of stale glyphs in terminal windows (277 stable
  mismatched pixels, zero after the fix) **[HW]**. `wildcat_fb_dirty()` turns a zero-clip request
  into one explicit full-screen clip before calling the helper.

A position-only move additionally takes an asynchronous plane-update path so the pointer does not
wait for a full blocking commit; that hook must copy the cached source and destination rectangles as
well as the scalar coordinates and swap framebuffer ownership, because the helper does not swap plane
states for the driver.

### 4.14.4 The Solaris cursor encoding differs

The Solaris driver's cursor routines (`jfb_hw_setcurshape`, `jfb_hw_setcurcolor`,
`jfb_hw_setcurpos`) use a different convention — a width/height pair in the low two bytes of the
control word, `0xF` as the transparent nibble, and a 16-entry palette **[VENDOR]**. That
reading is not what this silicon does: a full 32x32 sprite renders correctly with the low 16 bits of
the control word written as a zero clip, which the other reading would render as a zero-size cursor
**[HW]**. Implement the encoding above; treat the other as a note about a different generation.

### 4.14.5 The userland side

The X driver allocates a 32x32 ARGB buffer object, uploads with `drmModeSetCursor2` (passing the
hotspot through) and moves with `drmModeMoveCursor` (`xorg-video-wildcat/src/wildcat_cursor.c`).
Nothing X-side knows about nibbles.

---

## 4.15 Monitor detection: DDC, EDID and mode enumeration

### 4.15.1 The bus

The monitor DDC bus is a bit-banged two-wire bus at BAR1 `0x31b0` (Python word `0xc6c`), shared
between the heads by nibble: **head 0 uses bits [3:0], head 1 bits [7:4]**. Within a nibble
**[VENDOR]**:

| Bit in nibble | Direction | Line |
|---|---|---|
| 0 | drive | SDA (1 = released) |
| 1 | drive | SCL (1 = released) |
| 2 | sense | SDA |
| 3 | sense | SCL |

The vendor bit-bangs with one fixed half-cycle delay of 40 µs and real clock-stretch sensing, and
reads 128 bytes from slave `0x50`, verifying the checksum and the header magic (`read_edid`)
**[VENDOR]**. Writing a bit costs three of those delays plus a clock-stretch poll, so the bus runs
below 10 kHz; port the 40 µs primitive, not a derived bit rate. Note that the vendor's write is a
full 32-bit store, so every bit outside the driven nibble — including the other head's drive bits —
is written zero on every edge.

The whole EDID attempt is gated on the display-present bit for that head in the clock-source register
at `0x31c0` (bit 3 for head 0, bit 5 for head 1) **[VENDOR]**.

An addressing trap when reading vendor code: the Solaris driver reaches these through a base mapped
at BAR1 `+0x2000`, so its `+0x11b0` is BAR1 `0x31b0` **[VENDOR]**.

### 4.15.2 What the Linux driver does

It registers the bus as a standard bit-banged i2c adapter at 100 kHz with clock sensing, reads EDID
through the DRM core, and publishes the blob in sysfs. When the bus is dead it falls back to a
generated list up to 1920x1200 with 1920x1080 preferred (`drm-wildcat/wildcat_display.c`,
`wildcat_conn_get_modes()`):

```c
	if (wc->have_ddc) {
		const struct drm_edid *edid =
			drm_edid_read_ddc(connector, &wc->i2c_ddc.adap);

		drm_edid_connector_update(connector, edid);
		if (edid) {
			count = drm_edid_connector_add_modes(connector);
			drm_edid_free(edid);
			if (count)
				return count;
		}
	}

	count = drm_add_modes_noedid(connector, 1920, 1200);
	drm_set_preferred_mode(connector, 1920, 1080);
```

Every mode from either source passes through `wc_mode_check()`
([§4.7.4](#474-mode-admission-in-the-linux-driver)).

**Head 1's bus** is a second adapter, `wildcat ddc head1` (`wc_ddc1_register()`), reached through
i2c-dev and the debugfs file `wildcat_head1_edid` (raw blocks 0 and 1, refused with `ENXIO` while
`0x31c0` bit 5 is clear, as the vendor gates it). No connector uses it. Because every edge stores
the whole word:

- it writes head 0's nibble as released (3), not zero, so it never pulls the main monitor's lines
  low. The head-0 adapter, like the vendor, still writes head 1's nibble as zero;
- it shares head 0's bus lock, so the two never interleave;
- it releases its own lines with a STOP before each transfer, because a head-0 transfer left them
  at zero.

It admits only an EDID read: a one-byte offset write to `0x50`, the E-DDC segment pointer at `0x30`
and reads from `0x50`. Anything else is refused before an edge. It uses the vendor's 40 µs
half-cycle. An LG TV on head 1 returned a valid 256-byte EDID (1920×1080@60 preferred), and head 0's
EDID read back byte-identical before and after **[HW]**. In standby the TV's EEPROM does not
acknowledge `0x50` at all.

### 4.15.3 The vendor mode table

The Solaris driver carries a fixed table of 49 usable modes (50 slots of 24 bytes, `0x4b0` bytes in
all) pointing at 28-byte timing records **[VENDOR]**. EDID selects an entry from that table; it never
synthesises a timing. The per-mode flag word decodes as **[VENDOR]**:

| Bit | Meaning |
|---|---|
| `0x001` | stereo (field-sequential) |
| `0x008` | interlace |
| `0x010` | HSync positive |
| `0x020` | VSync positive |
| `0x040` | analog composite sync |
| `0x080` | digital composite sync — assigned from the EDID sync type; **what it does physically is unknown** |
| `0x100` | use the best-fit PLL search instead of first-in-band |

There is no "doublewide" bit. Neither reference driver consumes these flags: the Linux driver maps
the DRM mode flags to the sync-polarity bits directly.

Two of the vendor's own tests inside this arithmetic are provably dead code — a comparison of a
masked value against `0xffffffff` — which reduces two apparently two-condition branches to a single
`flags & 1` test **[VENDOR]**. Transcribe them faithfully; do not "fix" them.

### 4.15.4 Vendor ground truth on this board

The vendor stack on the same board and monitor reports **[HW]**: current resolution 1920x1080 at
60 Hz; monitor possible resolutions 1024x768 at 60 and 75, 1280x1024 at 60 and 75, 640x480 at 60,
1920x1200 at 60, 800x600 at 75, 1920x1080 at 60; total video memory 134,217,728 bytes with 33,423,360
used; texture memory 268,435,456; display-list memory 33,554,432; doublewide disabled; default visual
depth 8 with a gamma correction value of 2.

---

## 4.16 Heads, pipes and Cougars

This board has two Cougar rasterizers. At rest they form **one display pipe** driving head 0: the
strap at BAR1 `0x32a4` reads 2 and the vendor sets the pipe count to 1 at attach **[VENDOR]**.
Consequences:

- The **slave** routing word is non-zero (`0x010f0202`), so the slave branches of the mode-set run
  and bring up the second Cougar. They key off the Cougar count, not a head count.
- Each Cougar gets its own RAMDAC write under its own routing, and the per-Cougar term is `i << 12`.
- The resolver and video-clock-control words both carry `n`-dependent fields
  ([§4.8.3](#483-resolver), [§4.8.4](#484-video-clock-control)).

Head 1 is not PCI function 1: the vendor exposes both heads through function 0 and refuses to bind
function 1 ([§1.2.2](01-hardware-overview.md)). It exists only in the vendor's other topology, **two
pipes of one Cougar each**, which `jfb_change_pipe_config` (ioctl `0x4a4b`) reaches with a full machine
start and then a mode set per pipe **[VENDOR]**. The start itself differs, because `ProgramClocks3` and
`Init3` branch on the pipe count:

| | One pipe | Two pipes |
|---|---|---|
| shared video-PLL bank pre-load and re-load (`0x44b0`/`0x44c0`) | yes | no |
| `0x6080` / `0x4090` / `0x4490` (board-header Single / Dual words) | `0x00138446` / `0x101` / `0x110` | `0x001bc425` / `0x1` / `0x10` |
| core clock (ICS9161 channel C) | 91 MHz, word `0x610013` | 83 MHz, word `0x607409` |
| `CG_GCFG`, Cougar 0 / 1 | `0x00001011` / `0x00010111` | `0x00001001` / `0x00010001` |
| `0x31c8` | `1` | `0` |
| `CG_VIDEO_CLOCK_CONTROL` after start | `0x01000000` | `0x01000002` |
| pixel-FIFO `ClkGenCFreqTimes2` | 182 | 166 |

Each pipe is then mode-set with its own routing — Main = Load = `0x010f0101` for pipe 0 and
`0x010f0202` for pipe 1, no slave pass — and `n = 1`. Pipe 1 also takes: its own PLL bank
(`0x44b0`/`0x44c0`); head 1's present bit (`0x31c0` bit 5, not bit 3) for the RAMDAC `0x300000` term;
RAMDAC table index 0, because the table is indexed within the pipe while the route takes the global
Cougar index; the multiview handshake ([§4.8.8](#488-multiview-pixel-align)); no `0x31bc` write; and
`CG_DACFG |= 0x8000` **[VENDOR]**. Both pipes get the same buffer bases ([§4.3.2](#432-the-buffer-ladder));
the display clip is per pipe ([§4.8.9](#489-display-clip)).

Measured on this board **[HW]**:

- The two-pipe start completes, and both pipes scan out: both timing generators advance, both
  frame signatures go valid, and a monitor on head 1 shows a picture driven by Cougar 1.
- Pipe 0 alone on Cougar 0 displays a CPU-written picture correctly.
- **CPU stores through BAR0 do not reach Cougar 1's displayed image**, under the resting
  `0x010f0103` nor under pipe 1's own `0x010f0202`.
- **The engine does:** with the pass-through microcode resident and pipeline routing to both
  Cougars, DMA image writes put the same picture in both, and both heads show it. This is how the
  vendor's X server draws with two pipes — routing to both pipes' Cougars, each pipe showing its own
  window through its display clip.
- Head 1 must read present when its pipe is set, or its output terms stay off; a television in
  standby drops its hot-plug line, and with it bit 5.
- One pipe is restored in place by the one-pipe start and a normal mode set, and a warm reboot also
  returns a one-pipe board.

Two further vendor terms make the two-pipe display work **[HW]**:

- **The control planes need the X server's fill, not the fast clear.** The pitch-based fast clear of
  [§4.5.2](#452-the-hidden-per-pixel-tags-and-why-a-fast-clear-is-mandatory) initialises only about
  1.1 M pixels per one-Cougar pipe; the rest of the head resolves stale samples (blocks in its lower
  half at 1080p). The Solaris X server's screen clear fills control planes `0x0f` and `0x10` with
  ControlPlanesFill (opcode `0x13`, data 0) over the screen rectangle in pixels, which covers any
  mode **[VENDOR]**.
- **Each head's pixels need its own pipeline routing:** `mask << 8 | 0x54ff0000 | mask` and
  `0x5c000000 | mask`, the vendor's per-pipe routing words, in front of the image writes.

The Linux driver offers the topology as module parameter `dual_head=1`: chosen at probe, head 1 is a
second CRTC and DVI-I connector (present bit `0x31c0` bit 5, EDID over head 1's DDC), and unload
restores one pipe. It is 2D only — no geometry program, so no native GL — with no hardware vblank
and software-paced per-head events. Since accepted `p5dual3-20261114` (ABI 1.113),
each head has its own hardware cursor, gamma and four-state DPMS. Both clocks,
shared framebuffer viewports and atomic source moves are hardware-checked.
The default is one pipe. Private single-head engine ioctls are refused in dual mode;
Xorg uses modesetting with AccelMethod=none, while the Wildcat DDX gives a clean
configuration error. Full evidence: `findings/final_push/p5_dual_head_2026-11-13/README.md`.
 The laboratory instrument `wildcat_two_pipe`
([§4.17](#417-display-instruments-and-measurement-discipline)) remains for experiments with one CRTC.

---

## 4.17 Display instruments and measurement discipline

### 4.17.1 Why a memory grab cannot answer a display question

Which IMAGE plane is being displayed is a control-plane operation, not a readable register. A grab of
the BAR0 aperture reads a plane's *memory* and says nothing about what the display is sourcing
**[HW]**. Two rules follow:

1. **Only the front buffer is meaningful.** The back buffer is legitimately half-drawn at any
   instant, so grabbing the wrong plane looks exactly like missing content. Read which plane is
   displayed first.
2. **Sampling must not be in lockstep with swapping.** Arming the frame signature waits for the next
   retrace, so a sample taken immediately after a swap measures the *following* frame.

### 4.17.2 The frame signature

`CG_MISR_STATUS` (word `0x2032`, byte `0x80c8`, [§2.11.5](02-register-map.md)) is a signature of what
is actually scanned out.
Writing 0 arms it; bit 31 means valid; the vendor hands userland bits 29:0 (mask `0x3fffffff`) and
discards bit 30 without comment — its meaning is unknown **[VENDOR]**.

The vendor additionally re-routes to its per-pipe load word around the access and brackets it between
two retrace waits. Both were replayed and measured on this board, and both were rejected **[HW]**:
the routed read never went valid *and* broke frame atomicity (two distinct signatures became three,
because the display select that completes a swap runs in the retrace interrupt and a routing write
from a reader can land mid-swap), while the two-edge bracket was ineffective *and* perturbing (the
precise poll returns earlier in the blanking interval than the vendor's wakeup, before the signature
has latched). Only the mask and the vendor's flush read of the DMA control register were adopted.

The signature is unusable as a static-picture check on a live text console: a blinking cursor changes
it every frame **[HW]**.

### 4.17.3 The debugfs instruments

| Entry | Answers |
|---|---|
| `wildcat_state` | which image is displayed versus drawn, swap counters, scanout writes and suppressions, buffering mode, ownership |
| `wildcat_misr` | four consecutive frame signatures, raw word and masked signature, with a validity flag |
| `wildcat_display` | serialized snapshot of measured timing, DPMS, CMC and descriptor registers, CPU window and private reservation; refuses a wedged engine |
| `wildcat_engine` | the Cougar control/status decode, the last valid command header decoded to an opcode, the draw-statistics word, and the beam position with its frame counter and the unknown bit 21 reported as such |

Two knobs on the engine dump default off because neither can be read-only: peeking the request FIFO
pops it, and walking the Cougars writes the routing register, which changes scanout composition.

### 4.17.4 The probe tools

| Tool | Purpose |
|---|---|
| `drm-wildcat/tests/wcmode.c` | minimal raw mode-set; note it must take DRM master explicitly |
| `drm-wildcat/tests/wcvblank.c` | 120 consecutive vblank waits with a measured rate, then 60 event-driven flips |
| `drm-wildcat/tests/wcswapmisr.c` | fills two buffers with two solid colours, swaps from a thread, and fails if more than two distinct signatures appear — the display-switch atomicity test |
| `drm-wildcat/tests/probe/wcfbgrab.c` | reads an IMAGE plane straight out of BAR0 as a PPM; IMAGE1 is at `next_pow2(W) * H * 4` and which plane is displayed alternates |
| `drm-wildcat/tests/check_wc_pll.c` | host oracle: golden PLL words read off live silicon, the exhaustive driver-versus-vendor solver comparison, and the bounds and failure windows as assertions |
| `drm-wildcat/tests/check_wc_scanout.c` | host oracle for the beam-position decoder |
| `drm-wildcat/tests/probe/screenmode.sh` | pins the X screen resolution **and refresh rate** before a measurement |

The refresh rate is part of every timing measurement: a client killed in a fullscreen mode leaves
that mode behind, and the newer RandR form is required because the older one cannot select a rate
**[HW]**. See [chapter 15](15-testing-and-instruments.md) for the wider measurement discipline.

### 4.17.5 Module parameters that change display behaviour

| Parameter | Default | Effect |
|---|---|---|
| `truecolor` | 1 | 32bpp IMAGE-plane scanout; 0 selects the 8bpp RGB332 overlay fallback |
| `heal` | 1 | 8bpp only: 1 = broadcast buffer 0 into buffer 1 with one engine screen-to-screen copy (halves PIO); 0 = CPU mirror to both buffers |
| `dma_scanout` | 1 | truecolor flush via the DMA ring image-write instead of CPU stores |
| `swap_vblank` | 1 | issue the swap display-select inside the blanking interval. **Leave it on:** with it off the swap measured about 3.6x slower and, on one run, wedged the graphics core **[HW]**, which costs a reboot unless the opt-in in-place recovery applies ([§3.7.6](03-probe-init-and-safety.md)) |
| `nofbdev` | 0 | omit framebuffer-device emulation entirely (no console client on the scanout) |

---

## 4.18 Open questions and unverified items

**Remaining display limits:**

1. **The second display head.** `dual_head=1` drives it as a second CRTC
   ([§4.16](#416-heads-pipes-and-cougars)) **[HW]**. Accepted opt-in 2D operation now includes
   per-head cursors, gamma/DPMS, hotplug, independent clocks, shared/atomic viewports
   and software event pacing (`p5dual3-20261114`). The Wildcat DDX refuses this
   topology; modesetting with AccelMethod=none is validated. Open: hardware VRT
   synchronization; native GL with two pipes (one Cougar per head, while the 3D
   paths assume two); B.QS migration to FEATURE2_DUAL_HEAD; why Cougar 1 ignores
   BAR0 (`CG_DACFG` bit 15 is written for pipe 1 alone). The vendor configuration tool offers two modes for both heads
   together, `-doublewide` and `-doublehigh`, with `-outputs swapped|direct` and an `-offset` for the
   second stream; both are one framebuffer across the two heads (`SUNWjfb_config` strings)
   **[VENDOR]**.
2. **Interlace, stereo, genlock and composite-sync output.** A 1080i60 vendor-field-chain trial on
   2026-11-03 produced stable internal signatures and about 30 full-frame retrace interrupts/s,
   but Bogdan saw a black screen with only a brief white flash. The timing implementation was
   reverted; the kernel still rejects interlace. The failed trial does not establish valid
   connector timing, field phase or the cursor bit's physical effect. Stereo and external
   synchronization lack equipment; composite sync remains untested and rejected. The next
   interlace investigation needs an output-level timing/field oracle, not only MISR.
   Evidence: `findings/phase6_kms/h11_interlace_{focused,visual}_2026-11-03.log`.
3. **DPMS Suspend and Standby are now driven.** The raw KMS and X paths exercise all four states
   and restore exact timing control and scanout signatures; see [§4.10](#410-blanking-unblank-and-dpms).
4. **The scanline-compare register `CG_FRMLNINT`** (word `0x2015`) has no producer in any vendor
   binary, so its compare layout and its interrupt relationship are unknown. Vertical retrace is a
   separate, working source.
5. **Large-mode monitor compatibility.** The driver admits storage-bounded modes inside a
   4096x4096 coordinate cap. Generated scanout is measured at 1920x1600 and 2304x1024, including
   the 4096-pixel CPU upload stride; a compatible larger panel and large-mode native 3D output
   remain untested ([§4.7.4](#474-mode-admission-in-the-linux-driver)).

**Unknown, and not needed** — each with what to do instead:

| Question | Instead |
|---|---|
| why `CG_VTG_CONTROL` bit 5 reads set although it is written clear | write the vendor word; treat bit 5 as status |
| `CG_FRMLN` bit 21 and bits 31:22 | use the decoded half-line and frame fields ([§4.12.1](#4121-cg_frmln)) |
| the colour-mode descriptor layout beyond bit 0, including `0x00080401` and `0x00160792` | use `0x00010000` (direct) or `0x00010001` (through the gamma table) in all four slots, and restore the firmware set on teardown |
| the hidden sample/WID/buffer tag planes beyond "the fast clear reinitialises them" | run the fast clear after every mode-set ([§4.5.2](#452-the-hidden-per-pixel-tags-and-why-a-fast-clear-is-mandatory)) |
| whether the overlay transparency key `0xFF` can be changed | never emit `0xFF` in an opaque overlay pixel ([§4.4.3](#443-the-8bpp-overlay-and-its-transparency-key)) |
| frame-signature bit 30; why the vendor's routed signature read never goes valid here | mask with `0x3fffffff` and read under the resting routing ([§4.17.2](#4172-the-frame-signature)) |
| bits 6 and 7 of `0x31c0`, and its upper 24 bits | preserve the low byte as read; the rest is not state ([§2.4.5](02-register-map.md)) |
| what `CG_GRAPHICS_CONFIGURATION` (`0x8058`) controls field by field | inherit it, or program the vendor's per-Cougar formula — `0x00001011`/`0x00010111` here ([§3.7.3](03-probe-init-and-safety.md)) |
| why the vendor's 1920x1080 "video memory used" differs from the computed layout end | lay out the ladder of [§4.3.2](#432-the-buffer-ladder) |
| whether word `0x2037` really is a timing commit strobe | write `1` there after the timing registers, as the vendor does |
