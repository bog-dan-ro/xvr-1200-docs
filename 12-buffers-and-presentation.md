# 12. Render targets, double buffering, windows and presentation

This chapter is about the last step of a frame: where the 3D engine's fragments land, how the
finished image reaches the glass, and how a client gets pixels back out again. It covers
render-target binding, the two physical IMAGE buffers and the control-plane packet that selects
between them, the swap state machine and its vblank hold, the one-glass model that windowed GL
runs under, colour/depth/stencil readback, the `glReadPixels`/`glDrawPixels`/`glCopyPixels`
paths, and the X server's DRI2/DRI3/Present integration. It assumes the register vocabulary of
[chapter 2](02-register-map.md), the scanout and mode-set machinery of
[chapter 4](04-display-and-modeset.md), the DMA ring and interrupt semantics of
[chapter 6](06-dma-and-memory.md), and the command-stream framing of
[chapter 8](08-command-stream.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly (the vendor function or table is named), **[INFERRED]** consistent with the evidence
but not proven. An offset with no vendor name stays numeric. The reference host is big-endian
sparc64 and the device is little-endian; every command word below is given as a **host** value,
byte-swapped on its way into the ring ([§8.2](08-command-stream.md)).

---

## 12.1 The presentation model in one page

Two hardware facts shape everything else.

1. **There is one glass, and the 3D engine draws directly on it.** With the display target
   selected — the shipped default — the colour-mode control word clears both explicit
   pixel-buffer base enables, no per-Cougar base frame is emitted at all, and fragment output
   lands in the physical IMAGE buffer the CRTC is scanning out. There is no resolve step and no
   copy **[HW]**. The alternative, a private tiled buffer with explicit bases, still exists and
   is what an offscreen target uses ([§12.2.5](#1225-the-offscreen-target)).

2. **There is no client-visible VRAM allocator.** `mesa/src/gallium/drivers/wildcat/wildcat_resource.c`
   is pure pass-through: every `resource_create`, `resource_from_handle` and `resource_get_handle`
   forwards to softpipe, so a GL client's colour attachment is always a CPU resource or a dumb
   GEM buffer in system RAM, never the render target. A client cannot even discover the scanout
   buffer object: `drm_mode_getfb()` releases the GEM handle only to the current DRM master or to
   a process holding `CAP_SYS_ADMIN`, and a GL client is neither — measured with
   `drm-wildcat/tests/probe/wcscanoutbo` under X, the call returns handle 1 as root and handle 0
   once privileges are dropped **[HW]**.

Together these rule out the obvious architecture in which the client owns its buffer and the
driver presents it, because that model needs a per-frame copy *out of* the hardware target. The
copy was priced: a raw userspace `mmap` plus `memcpy` of one 1920x1080 frame through the BAR0
aperture takes **675 ms** (11.7 MB/s), and `perf` puts 83% of the equivalent ioctl's time inside
the uncached PCI read rather than in CPU work, so the floor is a property of the aperture and not
of the code **[HW]**.

What follows from that:

| Consequence | Where |
|---|---|
| A fullscreen client's frames alternate between two physical IMAGE buffers; the swap is a zero-copy select | [§12.3](#123-the-double-buffer-control-plane), [§12.4](#124-swap) |
| A windowed client's draws land on a band at the top-left of the target, wherever its window is | [§12.5.1](#1251-the-render-band) |
| An associated X11 window is composed from its GPU snapshot at its actual position; the CPU readback path remains a fallback | [§12.10.7](#12107-x11-permission-and-snapshot-presentation-abi-1107), [§12.5.3](#1253-freshen-before-every-window-system-copy) |
| `glReadPixels` is a real device operation, not a memory read of a client buffer | [§12.6](#126-colour-readback) |
| A page flip is a copy into the fixed IMAGE storage, not a base-address change | [§12.10.4](#12104-present-msc-vblank-queueing-flips-and-unflip) |
| The kernel admits at most one exclusive GL display owner; ABI 1.107 additionally requires the X master's grant for registered clients | [§12.3.4](#1234-the-buffering-mode-is-device-global), [§12.10.5](#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path) |
| A Wayland client draws into its own extent in the private arena. Its frame reaches the screen by readback, by an engine copy into the compositor's texture, or through a lease on the hidden image | [§12.12](#1212-render-node-clients-and-a-compositor) |

---

## 12.2 Render-target binding

### 12.2.1 The kernel plans one target from the display mode

At every mode-set, `wc_3d_target_update_locked()` calls `wc3d_plan_target()` to build two
`struct wc3d_target` records from the mode's width, height and stride. One describes the display
target and the other describes the private tiled arena beyond the display planes.

```c
target->valid = 1;
target->width = width;
target->height = height;
target->stride = stride;
target->num_cougars = num_cougars;
...
target->explicit_base = display_target ? 0 : 1;
target->color_mode = display_target ? WC3D_COLOR_MODE_DISPLAY :
				     WC3D_COLOR_MODE_PBUFFER;
target->clear_mode = display_target ? WC3D_CLEAR_MODE_DISPLAY :
				     WC3D_CLEAR_MODE_PBUFFER;
target->window_extent = (height - 1) << 16;
target->clip_enable = 1;
target->clip_high[0] = (width - 1) | ((height - 1) << 16);
target->plane_mask_control = 0x00030000;
target->route = WC3D_ROUTE_BOTH;
```

The planner refuses anything but `num_cougars == 2`, and refuses width, height or stride above
`0x10000`. The tiled geometry it derives for an explicit-base target is per Cougar: with
`per_width = ceil(width / 2)`, the 32-pixel pitch is `pitch32 = (per_width + 31) >> 5`, the
64-pixel (accumulation) pitch is `pitch64 = (per_width + 63) >> 6`, and the tile row count is
`rows = (height + 31) >> 5`; colour occupies `pitch32 * rows * 0x4000` bytes per Cougar and
accumulation `pitch64 * rows * 0x4000` **[HW]**.

| `struct wc3d_target` field | Meaning |
|---|---|
| `width`, `height`, `stride` | The bound surface in pixels |
| `explicit_base` | 0 = the live display buffer, 1 = a private tiled buffer with base words |
| `color_mode`, `clear_mode` | The `CG_PLSCTRL` control words for draws and for clears ([§12.2.2](#1222-the-colour-mode-control-word)) |
| `pixel_pitch_base` | `(pitch32 << 16) \| (per_cougar_byte_offset >> 14)` — only emitted when `explicit_base` |
| `accum_pitch_base` | `(pitch64 << 16) \| accum_base_tile`, the accumulation allocation ([§10](10-fragment-pipeline.md)) |
| `window_extent`, `clip_enable`, `clip_low[3]`, `clip_high[3]`, `plane_mask_control` | The nine operands of the clip frame ([§12.2.3](#1223-the-window-extent-the-clip-frame-and-the-viewport-validator)) |
| `route` | The two-Cougar routing word `0x54c00303` |
| `alpha_buffer` | Non-zero clears the "no alpha buffer" bit of the system framebuffer-mode word |

### 12.2.2 The colour-mode control word

The colour mode is one word loaded into `CG_PLSCTRL` (bank `0x64`, dword index `0x20d1`) by the
nine-word frame `wc3d_put_color_mode()`:

```c
0x00400008, 0x5b000002, 0x5a000000,
0x64000200, target->color_mode,	/* CG_PLSCTRL */
0x63008000, 0xffffffff,		/* CG_IMGWRTMASK = all planes */
0x5a000001, 0x5b000001
```

Note the 3D path writes an all-ones `CG_IMGWRTMASK`; the RGB-only plane mask of
[§12.5.6](#1256-the-alpha-plane-belongs-to-gl) applies to the 2D writers only.

| Constant | Value | Meaning |
|---|---|---|
| `WC3D_COLOR_MODE_DISPLAY` | `0x02000104` | Draw into the live display buffer, no base words |
| `WC3D_CLEAR_MODE_DISPLAY` | `0x02000004` | The same for the fragment clear |
| `WC3D_COLOR_MODE_PBUFFER` | `0x02002184` | Draw into a private tiled buffer; explicit DRAW and READ bases |
| `WC3D_CLEAR_MODE_PBUFFER` | `0x02000084` | The same for the fragment clear |
| `WC3D_COLOR_MODE_IMAGE1` | `0x01000000` | OR-ed in to select physical IMAGE1 as the drawn image |
| `WC3D_FRAMEBUFFER_MODE_NO_ALPHA` | `0x80000000` | Bit 31 of the *system* framebuffer-mode word: "no alpha buffer" |

Bit meanings, all vendor-derived:

- **Bit 7 (`0x80`) is the explicit DRAW pixel-buffer base enable, bit 13 (`0x2000`) the explicit
  READ base enable.** RHEL3 `TCProcessRequestBuffer` writes
  `stereo_buffer_offset = pDrawable->pixelBufferPitchAndBase` only under
  `if ((char)color_mode_control < 0)` — exactly bit 7 — and, when bit 7 is set with a null pixel
  buffer allocation, deliberately forces an empty clip instead **[VENDOR]**.
- **`0x104`** is the 32-bit-colour draw/read buffer-0 selector pair. Solaris
  `ogl_ifb_init_mpg_info` fills a single-buffered 32-bit window's draw/read selector
  pair with `{4, 0x100}` **[VENDOR]**.
- **`0x02000000`** belongs to the vendor default word: Solaris
  `ogl_ifb_init_default_state` initialises the live colour-mode word to `0x02000004`
  **[VENDOR]**.
- **Bit 24 (`0x01000000`) selects the physical IMAGE the geometry pipeline renders into.**
  See [§12.3.3](#1233-selecting-the-drawn-image-colour-mode-bit-24) for the measurement.

Because a display target clears bits 7 and 13, `wc3d_build_preamble()` emits no per-Cougar
base frame for it at all:

```c
if (wc3d_put_color_mode(writer, target) ||
    (target->explicit_base && wc3d_put_target(writer, target)) ||
    writer->count - start != expected)
	return -1;
```

That matches both vendors for a window: RHEL3 writes a base only when bit 7 is set, and Solaris
`ogl_ifb_eval_buffers` emits the colour-mode frame alone for a non-pbuffer drawable **[VENDOR]**.

The alpha bit is bit 31 of the same colour-mode word: set means "no alpha buffer". The reference
kernel ORs `WC3D_FRAMEBUFFER_MODE_NO_ALPHA` into a target's colour and clear modes when the target
has no alpha buffer. The vendor sets it for a config whose `alphaSize` is 0 and clears it for
one with an 8-bit alpha buffer (`WCRendInitializeContext`, driven off
`fb_config->alphaSize`, with `__CGValidateFragmentSystemRegisters` preserving the bit
across every later draw-buffer change); the RHEL3 DDX really did advertise such visuals —
`WCDescribeVisualConfig` sets `alphaSize` 8 with mask `0xff000000` **[VENDOR]**. That
is the top byte of the 32-bit pixel this driver already allocates, so destination alpha costs no
memory. The kernel's `alpha_buffer` module parameter defaults to 1.

### 12.2.3 The window extent, the clip frame and the viewport validator

The clip frame is one nine-operand load of the bank-`0x64` group `CG_WNDORG` through
`CG_MSKCTRL` (`0x640001ff`), emitted before every draw's colour mode:

```c
0x0040000e, 0x5b000002, 0x5a000000,
0x640001ff,
target->window_extent,		/* CG_WNDORG      */
target->clip_enable,		/* CG_DSKTPCLPCTRL */
target->clip_low[0], target->clip_high[0],
target->clip_low[1], target->clip_high[1],
target->clip_low[2], target->clip_high[2],
target->plane_mask_control,	/* CG_MSKCTRL     */
0x5a000001, 0x5b000001
```

This driver always programs it full-screen: `window_extent = (height - 1) << 16`, clip enable 1,
clip region 0 `= (width - 1) | ((height - 1) << 16)`, regions 1 and 2 zero, mask control
`0x00030000`. The three clip pairs are the machinery the vendor used for per-window clip lists
(RHEL3 `TCProcessRequestBuffer` patches them per drawable); nothing in this stack uses more than
region 0 **[HW]**.

The window extent is also the kernel's handle on a stale client. A `DRM_WILDCAT_CMD_STATE_VIEWPORT`
entry must carry the seven-word viewport followed by the twelve-word Solaris companion, and the
companion's eighth word is checked against the live target:

```c
case DRM_WILDCAT_CMD_STATE_VIEWPORT:
	if (hdr != WC_TC_LOAD_VIEWPORT ||
	    !target->valid ||
	    n != 7 + ARRAY_SIZE(wc_sol9_viewport_companion))
		return -EINVAL;
	for (i = 0; i < ARRAY_SIZE(wc_sol9_viewport_companion); i++)
		if (wc_cmd_word(cmd, off + 7 + i) !=
		    (i == 7 ? target->window_extent :
		     wc_sol9_viewport_companion[i]))
			return -EINVAL;
	break;
```

A client holding a stale scanout size therefore has **every** draw rejected, which is why the
one-shot rejection warning in `wildcat_main.c` prints the target's dimensions and extent beside
the offending header. The client-side counterpart is that Mesa re-queries the CRTC around a
new or resized display framebuffer whose size disagrees with its cache
([§12.2.4](#1224-placing-a-gl-framebuffer-inside-the-target)).

### 12.2.4 Placing a GL framebuffer inside the target

Mesa learns the target's size from the live CRTC, over `drmModeGetResources` plus a
`drmModeGetCrtc` per CRTC, and caches it
(`mesa/src/gallium/drivers/wildcat/wildcat_cs.c`, `wildcat_cs_query_scanout()`;
`wildcat_screen.h`, `wildcat_screen_scanout()` / `wildcat_screen_invalidate_scanout()`). A new or
resized display framebuffer arms a bounded transition check: Mesa invalidates a mismatched cache
at the bind, checks again before the first native clear or draw, and rearms one final check after
the first end-of-frame window-system flush. A normal window therefore pays at most two additional
mode queries when it is created or resized; steady-state frames pay none.

Both observation points are required **[HW]**. Quake II exposes the mode change at its framebuffer
bind. ioquake3 binds a 1024x768 framebuffer while X still reports the old 1920x1080 CRTC, and X
commits 1024x768 only after the first window-system flush. With bind-only invalidation, Mesa's
first game stream carried `window_extent = 0x04370000` (1080 rows) while the kernel target was
already 1024x768, so the kernel rejected its viewport entry and the frame went to softpipe. With
the three bounded checks, two consecutive 15-second fullscreen starts produced zero rejected draws
(237 swaps, 246 draw-image changes in the measured run), and a Quake II timedemo completed 677
frames with none **[HW]**. The way back out — giving the desktop back when the game exits — has
rules of its own ([§12.3.7](#1237-leaving-fullscreen-giving-the-desktop-back)).

A GL framebuffer that is not the scanout has to be placed inside the one target, and there are
two placements (`wildcat_vbuf.c`, `struct wildcat_vbuf_map` and `wildcat_vbuf_map_compute()`):

| Placement | When | `map_width`/`map_height` | `y_off` | Readable back? |
|---|---|---|---|---|
| Sub-rectangle (default) | always, unless forced | the target's | `scanout_height - fb->height` | yes, pixel-exact |
| Stretched | `WILDCAT_NATIVE=2` **and** the framebuffer differs from the scanout | the framebuffer's | 0 | no |

The sub-rectangle is 1:1, left-aligned and top-aligned in scanout row order, which in the
hardware's bottom-origin device space means the framebuffer's row 0 sits at bottom-origin row
`target_h - fb_h`. Every consumer — the vertex packer, the recovered hardware matrix, the
scissor and the readback — derives its arithmetic from that one struct, and for a
scanout-sized framebuffer each reduces to the fullscreen arithmetic (`y_off` is 0, and
`map == target == fb`).

The stretch mode exists only for the bring-up probes, which verify by sampling IMAGE0 out of
BAR0 at fixed screen points. It is never pixel-exact, so readback is refused for it with a
one-time warning and software content is returned instead
([§12.8.1](#1281-glreadpixels-filling-the-transfer-map-from-the-render-target)).

A framebuffer larger than the target has nowhere to go: the draw is dropped and counted rather
than partially rendered (`WC_MAP_TOO_BIG` in `wildcat_vbuf_target()`).

The classification predicates that route a framebuffer to one of the three regimes are:

| Predicate | True when |
|---|---|
| `wildcat_vbuf_fb_is_scanout()` | not offscreen, and `fb->width/height` equal the cached scanout |
| `wildcat_vbuf_fb_is_windowed_display()` | the colour attachment carries `PIPE_BIND_SCANOUT` or `PIPE_BIND_DISPLAY_TARGET`, is not offscreen, and differs in size from the scanout |
| `wildcat_vbuf_fb_is_offscreen()` | one colour attachment with **none** of `DISPLAY_TARGET`, `SCANOUT`, `SHARED`, and not the native multisample window store |

### 12.2.5 The offscreen target

`DRM_IOCTL_WILDCAT_TARGET` (command `0x08`) binds either the display target or a bounded view of
the one kernel-owned offscreen reservation. The request carries **dimensions and an operation,
never an address**:

```c
#define DRM_WILDCAT_TARGET_DISPLAY	0
#define DRM_WILDCAT_TARGET_OFFSCREEN	1

struct drm_wildcat_target {
	__u32 size;		/* = sizeof(struct drm_wildcat_target) */
	__u32 op;		/* DRM_WILDCAT_TARGET_* */
	__u32 flags;		/* must be 0 */
	__u32 width;		/* OFFSCREEN: 1..current display width; DISPLAY: 0 */
	__u32 height;		/* OFFSCREEN: 1..current display height; DISPLAY: 0 */
	__u32 reserved[3];	/* must be 0 */
};
```

`wc_3d_set_target()` plans a target of those dimensions, rebases it inside the private
reservation, drains the ring and establishes the render-finished boundary before publishing the
new plan, then bumps a target generation counter. Ownership and exclusions:

- One file owns an offscreen target at a time; a second gets `-EBUSY`.
- Selecting an offscreen target while double buffering is on returns `-EBUSY`; the client must
  disable it first. A **render-node** file is exempt — see §12.2.6.
- An active multisample owner other than the caller blocks the change, as does an accumulation
  owner other than the caller for a primary-node file.
- Binding `DISPLAY`, or closing the owning file, restores the live display target; the postclose
  path also clears the owner defensively if the ordering boundary cannot run. For a render-node
  file, `DISPLAY` is not a target it may select, so the same request is its *unbind*.
- Selecting a target from a primary node resets `double_buffered`, `display_image`, `draw_image`
  and the drawn record, and drops the hardware accumulation store, because its addresses are
  derived from the target. A render-node bind touches none of that state: it belongs to whoever
  is presenting.

The per-Cougar target word the fragment system takes is
`(tile_pitch << 16) | (per_cougar_byte_offset >> 14)`. The ordinary private reservation sits at
global framebuffer offset `0x02000000`, `0x01000000` per Cougar, giving `0x00140400`; a bounded
lab alias deliberately overlaid on CPU-visible IMAGE1 produced the predicted `0x00140100`
**[HW]**. Inside a tile, the framebuffer dword order for GL `x = 0..7` was measured as
`4 * (x xor 6)` — `0x18, 0x1c, 0x10, 0x14, 0x08, 0x0c, 0x00, 0x04` — and increasing GL `y` by one
moves the corresponding BAR0 byte address by `-0x2000` **[HW]**. Byte slots are R/G/B at
`+0/+1/+2` with alpha the high byte of the ordered engine readback value.

Whether the *private* reservation has that same in-tile layout is inferred from identical target
generation plus a successful engine readback, not directly observed: the CPU aperture decodes
only inside a programmed plane, inside the desktop rectangle and below the `FB_INVALID` base
([§1.5.2](01-hardware-overview.md#152-cpu-decode-through-bar0-follows-the-descriptors)), and the
private reservation lies above every plane the mode-set programs **[INFERRED]**. Moving IMAGE1's
CPU window to that numerical offset did not expose private backing: the 2026-11-03 one-word
control still modified the original IMAGE1, with no matching word in private engine readback
**[HW]**. The CPU descriptor alias is therefore not a way to verify private tiling; see
`findings/final_push/10_presentation_hardware_2026-11-03.md`.

### 12.2.6 Two live destinations: per-file target selection

The per-file selector originally let one render-node client use the private target while the
compositor drew into the display target. A second producer's `RENDER_TARGET/BIND` returned
`-EBUSY`, causing Mesa to draw in software. ABI 1.118 extends the same selection boundary to
several render-node targets.

| field | meaning |
| --- | --- |
| `context3d.shared_target` | what a file that has bound nothing draws into: the display target under a display lease, the private pbuffer otherwise |
| `context3d.explicit_target` | the legacy primary-node target `target_owner` bound |
| `wildcat_file.render_target` | this render node's binding, with its own VRAM layout |
| `context3d.target` | the layout selected for the next command builder |

`wc_3d_select_target_locked()` runs at the head of every operation that builds commands — CLEAR,
DRAW, ACCUM, readback and the copy-pixels path — and puts the *submitting file's own* descriptor
into `context3d.target` before a single command word is built. Changing the programmed
destination takes the same boundary a bind always took: the fast-clear tag describes the outgoing
target's planes and is materialized against it, the ring is drained, and the previous producer is
finished before the next one writes somewhere else.

Two properties make this cheap and safe:

- **The destinations are disjoint memory.** `wc3d_plan_target()` places the private arena after
  every programmed display, depth, stencil and invalid span. The kernel then assigns each bound
  render-node object an aligned extent of its own. Selection leaves those allocations in place.
- **The selector reuses the current destination.** When the selected binding stays the same,
  the call refreshes the descriptor without draining. A swap updates the shared display
  routing through `wc_3d_shared_image1_locked()`, which writes it into `shared_target`.

Extents are cut from all framebuffer memory above the display layout, from the arena's base to
the end of BAR0, not only from the one display-sized target the mode-set planned. A compositor's
full-screen extent therefore leaves room for the windows beside it. The native multisample store
sits at the top of the same memory; it cannot be enabled while any extent is bound, and an extent
cannot bind while it is active. ABI 1.119 lets a primary-node file that the X master registered
(`DRM_WILDCAT_FEATURE_X11_CLIENT`) take part in the same allocator by passing
`DRM_WILDCAT_RENDER_TARGET_SHARED` at BIND. Its depth and stencil are its own. A suspended file
keeps the colour-only rule, which the kernel applies to an extent just as to the legacy binding.
An unflagged BIND from a registered client keeps its legacy single-target meaning, and the legacy
binding and extents exclude each other.

A render-node target coexists with the presenting file's display target.
`wc_3d_display_write_allowed_locked()` requires a live binding for render-node draws, and the
master may route one fullscreen client to the display through a scanout lease.
A primary-node bind that keeps its file's buffering also coexists with display drawing.
Primary-node binds retain exclusive use of the private arena.

`DRM_IOCTL_WILDCAT_READBACK` follows the same rule and becomes `DRM_RENDER_ALLOW`: a render node
may read back the target it bound itself, and only that one. The shared target is the screen, and
handing its contents to an unauthenticated client is screen capture, so that stays refused with
`-EACCES`.

The multisample planner (`wc_msaa_plan_locked()`) refuses with `-EOPNOTSUPP`
while *any* explicit target is bound, so a compositor cannot enable MSAA while
a render client is alive. The store is planned after both the display and
private reservations; their address ranges do not collide. That does not
establish a valid target-switch lifetime. A 2026-11-02 focused GLX/FBO test
found that release and immediate reacquisition initializes the store anew:
old window pixels disappear after the next draw. A resolved-colour software
fallback lost fractional coverage, so it was reverted. Preserve the
per-sample store through the switch, including depth, before lifting this
restriction (`findings/final_push/08_msaa_fbo_transition_2026-11-02.md`).

---

## 12.3 The double-buffer control plane

### 12.3.1 IMAGE0 and IMAGE1: where they live

The mode-set reproduces the boot firmware's buffer layout byte for byte
(`drm-wildcat/wildcat_modeset.c`):

```c
logw = order_base_2(w);
stride = 1u << logw;
bytes = stride * h;
imgspan = bytes * 4;
img0 = wc->fb_base32;
img1 = ALIGN(img0 + imgspan, SZ_4K);
...
writel(img0, regs + WC_FB32_ADDR0);
writel(img1, regs + WC_FB32_ADDR1);
...
wc->img0 = img0 - wc->fb_base32;	/* == 0: IMAGE0 sits at BAR0+0 */
wc->img1 = img1 - wc->fb_base32;	/* 8 MiB at 1280x1024 */
```

The stride is the next power of two of the width (2048 pixels at 1280 wide), and each image's
span is four times a frame's bytes; IMAGE1 follows at the next 4 KiB boundary. The two bases are
programmed into the BAR1 registers `0x8078` (`WC_FB32_ADDR0`) and `0x807c` (`WC_FB32_ADDR1`)
**[HW]**. IMAGE0 is at BAR0 offset 0, which is why every aperture probe reads it directly.

### 12.3.2 Selecting the displayed image: a control-plane fill, not a register write

Which image the RAMDAC sources is chosen by an ordinary RGB **control-plane fill** over the
screen rectangle. The header word is `0x13010000 | (buffer << 8)`, so `0x13010000` selects
IMAGE0 and `0x13010100` selects IMAGE1.

Producer evidence: Solaris `ogl_ifb_fill_control_planes` emits exactly
`0x13010000 | (buffer << 8)` for ordinary non-indexed RGB, and its closing `0x5c0000ff` is
independently initialised by `ogl_ifb_init_default_state`. The RHEL3 path agrees
independently: `WCCreateSwapRequestBuffers` selects
`__CGControlPlanesFillRequestHeaders[...]` and `CGSwapBuffers` XORs the drawable's
buffer flag before picking the prebuilt request **[VENDOR]**.

The packet this driver sends is 17 words (`wc3d_build_swap()`, `WC3D_SWAP_WORDS`):

| # | Word | Meaning |
|---:|---|---|
| 0 | `0x00400006` | PassThrough envelope, 7 words |
| 1–2 | `0x5b000002`, `0x5a000000` | envelope open |
| 3 | `0x64000002` | load `CG_DSKTPCLPCTRL` (desktop clip enable mask) |
| 4 | `0x00000000` | its value |
| 5–6 | `0x5a000001`, `0x5b000001` | envelope close |
| 7 | `0x00400009` | PassThrough envelope, 10 words |
| 8–9 | `0x5b000002`, `0x5a000000` | envelope open |
| 10 | `0x51000000` | noop |
| 11 | `0x13010000 \| (buffer << 8)` | control-plane fill header, buffer 0 or 1 |
| 12 | `0x00000000` | origin, `(y << 16) \| x` |
| 13 | `(height << 16) \| width` | extent |
| 14 | `0x5c0000ff` | mask |
| 15–16 | `0x5a000001`, `0x5b000001` | envelope close |

Hardware proof, at a live 1280x1024 mode: IMAGE0 was painted solid red and IMAGE1 solid blue
without touching the per-pixel control planes, and the display and the hardware frame-signature
register (MISR) went red -> blue -> red as the two headers were submitted. The MISR was stable
for three samples at every state and **returned to the exact original signature**, so the
transition is zero-copy and reversible; no image data moves. Both 17-word FIFO submissions
retired with the DONE status **[HW]**.

```
IMAGE0 / red baseline:      9d6af8d8  9d6af8d8  9d6af8d8
after 0x13010100 / IMAGE1:  bc35b6b2  bc35b6b2  bc35b6b2
after 0x13010000 / IMAGE0:  9d6af8d8  9d6af8d8  9d6af8d8
```

The bank-`0x64` prefix frame is transcribed from Solaris `ogl_ifb_swap_buffers`,
which emits it immediately before the fill. Its operand register is named
(`CG_DSKTPCLPCTRL`, dword index `0x20c9`). An interleaved ten-pair MISR experiment on 2026-11-03
isolated it: all ten prefix-on and all ten prefix-off trials produced exactly the same two
signatures at 1920x1080, with no mixed frame or kernel error **[HW]**. This does not establish
necessity after other preceding state. The prefix-off combined trial later wedged after
accumulation during X teardown; its cause is still being isolated, and the prefix remains on
by default (`findings/final_push/10_presentation_hardware_2026-11-03.md`).

Because the selection is a fill and not a register write, **which image is displayed is not
readable from any register**. The kernel's own bookkeeping is the only account of it, which is
why `wildcat_debugfs_state` publishes it ([§12.13](#1213-instruments-for-this-chapter)).

### 12.3.3 Selecting the drawn image: colour-mode bit 24

The same real GL frame was rendered twice with only colour-mode bit 24 changed, sampling eight
fixed coordinates in both physical IMAGE buffers out of BAR0 before and after **[HW]**:

```
baseline  0x02000104  -> IMAGE0 8/8 changed, IMAGE1 0/8 changed
test      0x03000104  -> IMAGE0 0/8 changed, IMAGE1 5/8 changed
```

The test run disabled the clear, so only the five coordinates covered by the two triangles could
change, and their exact IMAGE1 values were recorded. IMAGE0 was byte-identical at all eight
samples. So `0x02000104` renders to physical IMAGE0 and `0x03000104` to physical IMAGE1.

The kernel keeps this bit in step with its own `draw_image` at every swap, in both the colour
and clear modes:

```c
wc->context3d.target.color_mode &= ~WC3D_COLOR_MODE_IMAGE1;
wc->context3d.target.clear_mode &= ~WC3D_COLOR_MODE_IMAGE1;
if (next_image) {
	wc->context3d.target.color_mode |= WC3D_COLOR_MODE_IMAGE1;
	wc->context3d.target.clear_mode |= WC3D_COLOR_MODE_IMAGE1;
}
```

In the vendor's RHEL3 driver the same bit is force-OR-ed from a per-drawable flag
(`TCProcessRequestBuffer` force-ORs `0x02000000` and `0x03000000`), while the Solaris producer
whose state image this driver mirrors never sets it — which is why the static bootstrap image
keeps it clear and the kernel is the only writer **[VENDOR]**.

### 12.3.4 The buffering mode is device-global

`DRM_WILDCAT_SUBMIT_DOUBLE_BUFFER` (`op` 5) carries two flags:

```c
#define DRM_WILDCAT_SUBMIT_DOUBLE_BUFFER 5
#define DRM_WILDCAT_DOUBLE_BUFFER_ENABLE (1u << 0)
#define DRM_WILDCAT_DOUBLE_BUFFER_HIDDEN (1u << 1)
```

`ENABLE` alone is the **exclusive (fullscreen) form**. It is owned by the calling file: a second
client asking gets `-EBUSY`, and the mode reverts to the module-parameter default when the owner
closes the device, so a crashed game cannot leave the display double-buffered under the 2D path.
The kernel claims ownership *before* dropping the mutex for the ordered hardware change, because
claiming afterwards let two files both observe a null owner and race an idempotent enable.

`wc_3d_set_double_buffer()` obeys the same ordering discipline as a swap — materialize any armed
fast-clear tag, drain the asynchronous geometry ring, establish the render-finished boundary,
then queue the control-plane packet — with one extra obligation when turning double buffering
**off**: if IMAGE1 is currently displayed, select IMAGE0 for display first, using the same
packet a swap uses, so drawing never starts in a buffer the screen is not showing.

Because a file may be an exclusive owner, a hidden-draw holder, or neither,
`wc_3d_settle_buffering()` recomputes the device state after any ownership change rather than
forcing it:

```c
want = owner || hidden ||
       (READ_ONCE(param_double_buffer) &&
	READ_ONCE(param_display_target));
if (!want)
	return wc_3d_set_double_buffer(wc, false);
if (!owner && hidden && display_image != 0) {
	ret = wc_3d_set_double_buffer(wc, false);
	if (ret)
		return ret;
}
return wc_3d_set_double_buffer(wc, true);
```

A private pbuffer or offscreen target has no second physical image to alternate with, so the
whole call returns `-EOPNOTSUPP` for one.

Client side, Mesa asks for the exclusive form **only when the bound framebuffer is exactly the
scanout size, and only after the swap** (`wildcat_vbuf.c`, `wildcat_flush()`), for two reasons
stated in the code: a client that never reaches end-of-frame is not swapping and must not be
double-buffered (it would render into the hidden image forever and show nothing), and enabling
before the swap would make that swap present an image that was never drawn. The call is
idempotent, so it costs one ioctl rather than one per frame. Mesa also restores single buffering
at context teardown (`wildcat_cs_fini()`), because a native window context owns the mode
independently of the X drawable and waiting for the shared DRM file's close would strand it.

### 12.3.5 Hidden-image drawing for windowed clients

`ENABLE | HIDDEN` exists because a windowed client's band otherwise lands on the *displayed*
image. Measured before the feature existed: a windowed `glxgears` painted its gears twice on the
glass — once in its window, and once as a ghost at the top-left corner — on every frame **[HW]**.

The hidden form puts the band on the other image instead: the device goes double-buffered with
**IMAGE0 displayed and IMAGE1 drawn**, the readback already follows the draw image, and X's 2D
writes keep going to IMAGE0. Unlike the exclusive request it takes no ownership:

- any number of files may hold it: membership is recorded per open file, so the number of
  windows is bounded only by the number of open DRM files;
- it never suppresses the 2D scanout path;
- a `SUBMIT_SWAP` from such a file is **only** the render-finished boundary — the displayed
  image is never changed by it, because selecting IMAGE1 for display would put the band on the
  glass and hide X's IMAGE0:

```c
mutex_lock(&wc->dma_mutex);
hidden_file = wc_3d_hidden_draw_has(wc, file);
mutex_unlock(&wc->dma_mutex);
if (READ_ONCE(wc->context3d.double_buffered) && !hidden_file) {
	ret = wc_3d_swap(wc, file, &seq);
	break;
}
```

A file may move between the two forms (a window resized to the screen and back); the settle rule
above selects IMAGE0 for display before any hidden drawing starts. Released by a plain disable
(flags 0) or on close. The table is finite and shared, so acquisition can fail; how a client
asks, shares and releases the entry, and what it must do when refused, is
[§12.5.8](#1258-acquiring-the-hidden-image-a-per-file-lease).

Verified on the glass at 1024x768 and 1920x1080 with aperture grabs of both images: with hidden
draw engaged (`hidden_draw_files >= 1`, `display_image 0`, `draw_image 1`) the gears band renders
cleanly in IMAGE1 and IMAGE0's top-left corner is untouched; two windowed clients and two xterms
ran together with every window correct **[HW]**.

Mesa asks for it at **framebuffer bind**, not at end of frame, because the first frame is the one
a screenshot catches (`wildcat_set_framebuffer_state()`), and deliberately keeps its own
`double_buffered` flag false while hidden draw is active:

```c
cs->hidden_draw = true;
cs->double_buffered = false;
```

Only the image the band lives in moved; every windowed rule in
[§12.5](#125-windowed-gl-the-one-glass-model) is a one-glass rule and still applies.

### 12.3.6 What the vendor drivers do

| Vendor | Function | Contribution |
|---|---|---|
| Solaris `oglSUNWjfb.so.7` | `ogl_ifb_fill_control_planes` | emits `0x13010000 \| (buffer << 8)` |
| Solaris | `ogl_ifb_swap_buffers` | the bank-`0x64` prefix, then the fill |
| Solaris | `ogl_ifb_init_default_state` | colour-mode word `0x02000004`; the `0x5c0000ff` closing word |
| RHEL3 kernel | `WCCreateSwapRequestBuffers` | builds the prebuilt per-drawable swap stream with nine patchable sync slots |
| RHEL3 kernel | `CGSwapBuffers` | XORs the drawable buffer flag, patches the sync slots, submits with `CGStartDma` |
| RHEL3 DRI | `WCSwapBuffers` | client-side finish, then ioctl `0x20040`; **no lock and no wait afterwards** |

The vendor's stream shape is important for [§12.4.5](#1245-the-vendors-alternative-an-in-stream-vblank-wait):
its swap is *one* asynchronous DMA request whose vblank wait is inside the command stream.

### 12.3.7 Leaving fullscreen: giving the desktop back

When a fullscreen client gives up the display — by disabling double buffering, by closing its
file, or by turning into a hidden-image window — three things must happen. Each one was found
missing because a desktop came back stale **[HW]**.

1. **Select IMAGE0 explicitly, every time.** A mode-set resets the kernel's `display_image`
   bookkeeping to 0, but the control planes can still select IMAGE1 over part of the new layout.
   After a Quake III exit the monitor showed text fragments over a moving xterm. At that point both
   colour images were byte-identical and the kernel recorded `display_image = 0`. An
   enable/disable without a swap and a depth-only clear both left the scanout signature at
   `2f4f8f17`. A full-screen IMAGE0 select changed it to `3762b104`, and the monitor came back
   clean. So `wc_3d_set_double_buffer(false)` always sends the select packet of
   [§12.3.2](#1232-selecting-the-displayed-image-a-control-plane-fill-not-a-register-write)
   with buffer 0, even when its bookkeeping already says IMAGE0:

   ```c
   if (!enable) {
   	if (wc->submit_seq_next) {
   		ret = wc_3d_render_finish_locked(wc);
   		if (ret)
   			goto out;
   	}
   	ret = wc_3d_build_swap(wc->dmabuf,
   			       WC_DMABUF_SIZE / sizeof(__le32),
   			       0, wc->width, wc->height, &swap_words);
   	if (ret)
   		goto out;
   	ret = __wc_dma_run_locked(wc, wc->dmabuf_bus,
   				  swap_words * sizeof(__le32),
   				  WC_TBUS_FIFO, 0);
   }
   ```

2. **Upload X's framebuffer again.** While an exclusive owner holds the display, the KMS damage
   flush is suppressed ([§12.5.7](#1257-what-a-windowed-frame-costs-and-what-is-still-wrong)).
   The damage that arrives in that time is consumed, not deferred. After a return to 1920x1080,
   IMAGE0 differed from X's correct root image in **664,524 of 2,073,600 pixels**. The stale game
   pixels showed up as fragments once the stride changed. `wildcat_restore_scanout()`
   (`drm-wildcat/wildcat_display.c`) repaints the current KMS framebuffer after every release of
   exclusive ownership. It pins the framebuffer under the plane lock, drops the lock, and then
   calls `drm_atomic_helper_dirtyfb()` with one explicit full-size clip. The clip is needed
   because a no-clip commit on an unchanged framebuffer is how cursor updates arrive, and the
   update hook skips those
   ([§12.10.4](#12104-present-msc-vblank-queueing-flips-and-unflip)). With both repairs in place,
   IMAGE0 matched X's root image byte for byte.

3. **Keep the owner's buffering policy across a mode-set.** `wc_3d_target_update()` re-plans
   the target at every mode-set. It keeps IMAGE1 routing whenever an exclusive owner or any
   hidden-image file exists, because the client has already enabled double buffering and will not
   ask again. The same re-plan revokes a scanout lease
   ([§12.12.5](#12125-the-scanout-lease-a-producer-draws-straight-into-the-hidden-image)) and
   keeps a render-target binding whose size still fits.

### 12.3.8 An explicit-target bind keeps the display buffering

An FBO excursion inside a frame must not change what the display shows or where the window's
next draw lands. `DRM_IOCTL_WILDCAT_TARGET` therefore never changes the display buffering of the
file that holds it (ABI 1.111, `DRM_WILDCAT_FEATURE2_KEEP_BUFFERING`):

- **Who keeps it.** The exclusive double-buffer owner and a hidden-image holder may bind their own
  offscreen target without giving up their buffering, and a file that unbinds its own offscreen
  target never resets anybody's (`wc_3d_set_target()`, `keep`).
- **What a keep-bind is.** A per-file selection, exactly like a render node's
  ([§12.2.6](#1226-two-live-destinations-per-file-target-selection)): the explicit descriptor is
  recorded for the file and programmed for its own operations; `double_buffered`,
  `display_image`, `draw_image`, the drawn record and the IMAGE1 routing in `shared_target` stay
  as they were. The DISPLAY bind that ends the excursion programs `shared_target` again, so the
  window draws into the image it drew into before.
- **Coexistence.** Such a binding bars nobody else from the shared target
  (`target_owner_coexists`): other windowed GL files, X's engine composition and accumulation on
  the display draw beside it, as they draw beside a render node's target. Only a bind by a file
  that holds no buffering — which can happen only while the display is single-buffered and nobody
  holds a hidden lease — keeps the older exclusive meaning.
- **Snapshots.** A hidden-image window's snapshot is its band in the hidden image even while its
  own FBO target is bound (`wc_3d_snapshot_copy()` selects the shared descriptor for a hidden
  holder).

The record of what was drawn is per image (`context3d.drawn_images`, bit *n* for IMAGE*n*): DRAW,
CLEAR, a present copy and a lease frame mark the image they wrote, a swap presents only when its
drawn image is marked and then clears the mark of the image that becomes the drawn one, and a bind
touches none of it ([§12.4.6](#1246-a-swap-with-nothing-drawn-and-the-fast-clear-tag-at-present-time)).
An excursion draws into neither image, and a single-buffered draw into IMAGE0 is no frame in
IMAGE1.

Mesa keeps its buffering across the excursion when the feature is present:
`wildcat_cs_set_target(offscreen)` no longer releases exclusive double buffering or the hidden
lease, an end of frame with an FBO still bound releases nothing, and the exclusive owner
returning within the same frame resumes its window buffer as `native_color`
(`wildcat_vbuf_resume_exclusive()`), as a hidden or single-buffered window already did — its
drawn image still holds it.

Measured at 1024×768 with `findings/phase7_dri/fbo_return_shadow_repro.c`: an exclusive window
(`swapread`, either swap parity, with and without a software divert and a present) keeps the
previous frame on the display through the excursion, reads its quad back after it, and presents it;
the hidden-image first frame presents at the handover swap after an excursion with nothing drawn
since (`read present`). Every mode matches `WILDCAT_NATIVE=0` **[HW]**. Kernel log of
`swapread swaps=1 present`:

```
SWAP seq 188: display IMAGE1, next DRAW IMAGE0
3D target gen 52: bound offscreen 64x64 keeping double buffering (display IMAGE1, draw IMAGE0, drawn 0x3)
3D target gen 53: bound display 1024x768 keeping double buffering (display IMAGE1, draw IMAGE0, drawn 0x3)
SWAP seq 192: display IMAGE0, next DRAW IMAGE1
```

### 12.3.9 GL_FRONT of the exclusive window is the displayed image

While a fullscreen window is the exclusive double-buffer owner, its two GL buffers are the two
IMAGEs: GL_BACK is the drawn image and GL_FRONT the displayed one. A front draw therefore shows at
once, as GL front-buffer rendering should, and a front read returns what is on the glass.

**Kernel (ABI 1.112, `DRM_WILDCAT_FEATURE2_FRONT_IMAGE`).**

- `DRM_WILDCAT_TARGET_DISPLAY_IMAGE` records per file whether its display draws go to the
  displayed image (`DRM_WILDCAT_TARGET_FRONT`) or the drawn one. It changes no binding and no
  buffering; the file's next operation selects it, and it applies only while the file owns
  exclusive double buffering with two distinct images, outside multisampling and a scanout lease
  (`wc_3d_draws_front_locked()`). Every other file draws into the drawn image whatever it asked:
  a single-buffered display has one image, and a hidden window's front is X's.
- The front descriptor is `shared_target` with colour-mode bit 24
  ([§12.3.3](#1233-selecting-the-drawn-image-colour-mode-bit-24)) naming the displayed image. The
  DRAW validator writes its colour mode into the frame, and CLEAR, copies and plain reads use the
  programmed one, so all of them follow it; a front draw marks the displayed image drawn, not the
  back.
- Switching between the two images retires an armed fast-clear tag and drains nothing. Every frame
  carries its own colour mode and the ring keeps them in order — the same reason a swap can
  re-route the next draw without a drain. A swap selects the shared descriptor as before; the next
  front draw goes to the newly displayed image.
- `DRM_WILDCAT_READBACK_FRONT` reads the displayed image and `DRM_WILDCAT_READBACK_BACK` the
  drawn one, whichever the draws are routed to (owner only, colour only).

**Mesa.**

- `st_update_framebuffer_state()` hands the driver the double-buffered window's GL_FRONT_LEFT and
  GL_BACK_LEFT resources (`wildcat_window_buffers_hint()`, a weak hook like the front read's of
  [§12.6.3](#1263-which-image-is-read-front-versus-back)): nothing in a `pipe_resource` says which
  of a window's buffers it is.
- Binding the window's front asks for the displayed image, binding anything else for the drawn one
  (`wildcat_cs_set_draw_front()`); the ioctl is issued only when the choice changes.
- Each buffer lives in its own IMAGE, so a switch between them saves nothing and loses nothing. Per
  buffer the backend records where its content is (`win_state`): in its IMAGE, in a shadow that
  software wrote since (a GL_FRONT_AND_BACK clear, a divert while it was bound), or undefined (the
  back after a swap). A buffer bound again is resumed as `native_color` from its IMAGE, or its
  shadow is pushed back into the IMAGE first.
- The unbound buffer is read from its own IMAGE (`READBACK_FRONT` / `READBACK_BACK`), also as a
  blit source.
- A swap leaves the front in the displayed image — the frame just presented, which is what GL says
  the front holds — and the back undefined.

Measured at 1024×768, exclusive after one and after two swaps:
`findings/phase7_dri/fullscreen_dbswitch_repro.c` passes all nine checks, as softpipe does; and
`findings/phase7_dri/fullscreen_front_glass_repro.c` (back cleared red with a 64×64 yellow quad,
front cleared green with a centred blue quad), grabbed from BAR0 with `wcfbgrab`, shows on the
displayed image the front alone — 589,824 green and 196,608 blue pixels — and on the other image
the back alone **[HW]**.

---

## 12.4 Swap

### 12.4.1 What `SUBMIT_SWAP` is on each kind of target

| Target | What `SUBMIT_SWAP` does |
|---|---|
| Double-buffered display target, exclusive owner | drain the geometry ring, establish the render-finished boundary, submit the control-plane packet selecting the completed image, then route the next draw into the newly hidden image |
| Single-buffered display target | exactly the render-finished drain — the frame is already in the scanned-out buffer, so there is nothing to copy or flip |
| Hidden-draw file | the render-finished drain only; the displayed image never changes |
| Private pbuffer / offscreen target | presents nothing; it only snapshots the latest assigned sequence so `WAIT` can order prior work. Mesa uses `SUBMIT_FINISH` instead at end of frame |

`wc_3d_swap()` refuses anything that is not a full-size, valid, double-buffered display target
with distinct display and draw images, and refuses a multisample store owned by another file.

### 12.4.2 Why the display select must land inside vertical blanking

The selection is a fill over the screen rectangle, not a register write, so **it is not atomic
with respect to scanout**. Issued mid-frame it switches part way down the screen, leaving the top
sourcing the old plane — which is now the draw target and about to be overwritten.

Measured with `drm-wildcat/tests/wcswapmisr` (two solid colours, 100 ms per swap, so most frames
contain no switch at all): about **10% of scanned-out frames were a mixture of both planes**,
against exactly two MISR signatures for an atomic switch. In a game that split region shows the
frame without whatever is drawn last — the reported menu-text flicker **[HW]**.

The blanking window is about **650 us at 1280x1024** and the fill takes tens of microseconds, so
it fits with room to spare **[HW]**.

### 12.4.3 The held fill and the vertical-retrace release (the default arm)

The default (`swap_vblank=1`, `swap_async=1`, `swap_queue=0`) drains and render-finishes
synchronously inside the ioctl, then appends the fill to the ring as a **held** boundary that the
vertical-retrace interrupt starts. The client spends the blanking interval building its next
frame rather than spinning; anything it submits meanwhile links behind the fill, so the ordering
that used to come from the client blocking now comes from the engine's own chain.

A hold is taken only when a late edge would be *recognisable*:

```c
} else if (param_swap_vblank && param_swap_async && wc->ring_ok &&
	   READ_ONCE(wc->irq_requested) && wc->swap_vrt_armed &&
	   wc->vrt_period_ns && wc->vrt_last) {
```

— i.e. the retrace interrupt armed since the mode-set, its period known from that mode, and at
least one edge already serviced to measure the next interval against. Anything else takes the
synchronous poll of [§12.4.4](#1244-the-synchronous-poll-arm-and-the-queued-arm-that-is-off). (The
queued arm above it in `wc_3d_swap()` tests the same five conditions plus a non-zero `swap_queue`;
that arm is off by default.)

Inside the interrupt handler, on a pending retrace flag, the release runs **before** the
acknowledgements, and only when the boundary is genuinely ready:

```c
wc_ring_reap(wc);
ready = wc->ring_held_flushed &&
	wc->ring_tail == wc->ring_held_pos &&
	!readl(wc->regs + WC_DMA_NEXTCB) &&
	!(readl(wc->regs + WC_DMA_CTRL) & WC_DMA_BUSY) &&
	(readl(wc->regs + WC_STATUS) & WC_STATUS_DONE) &&
	(readl(wc->regs + WC_PY_GRFSTAT) & WC_GRFSTAT_IN_MASK) ==
	WC_GRFSTAT_IN_EMPTY &&
	(readl(wc->regs + WC_TC_STAT) & WC_TC_STAT_IDLE);
if (late || !ready) {
	/* Hold for the next edge. */
```

An edge is judged **late** when the interval since the previous one exceeds the period by more
than 150 us. A dropped frame is invisible; a torn one is the bug the mechanism exists to prevent.

The release itself issues GO first and does every piece of bookkeeping afterwards, because every
register access between the blanking edge and that write is latency the fill spends outside its
window — one mixed frame in about 2400 swaps was observed with the disarm ahead of it **[HW]**:

```c
if (cb_bus && wc->ring_head != wc->ring_tail) {
	writel(0, wc->regs + WC_DMA_CURCB);
	writel(0, wc->regs + WC_DMA_STATUS1);
	writel(cb_bus, wc->regs + WC_DMA_NEXTCB);
	readl(wc->regs + WC_DMA_CTRL);	/* posted-write flush */
	writel(WC_DMA_GO, wc->regs + WC_DMA_CTRL);
	readl(wc->regs + WC_DMA_CTRL);
}
```

The registers are the BAR1 DMA block: `0x3040` control (`WC_DMA_GO` = `0x00000003`, busy bit
`0x00000004`), `0x3044` current control block, `0x3048` next control block, `0x3050` extra
completion status; the retrace flags live in `0x8044` (`WC_STATUS`, enable `0x00010000`, pending
`0x01000000` write-1-to-clear). See [§6](06-dma-and-memory.md) for the ring and control-block
format and [§2](02-register-map.md) for the register dictionary.

**Sequence semantics differ per arm.** On the queued arm the sequence publishes from
`wc_ring_release_held()` when the fill is actually issued — the present — not when the ioctl
returns, which is the `DRM_WILDCAT_FEATURE_ASYNC_SWAP` contract: a client that waits it blocks
until the flip lands, and one that skips the wait gets the frame's tail time back. The
drain-then-hold default and the synchronous arm both publish inside the ioctl. Mesa does not wait
the swap when the feature bit is present:

```c
if (cs->async_swap_supported) {
	cs->swap_count++;
	return 0;
}
```

Only one presented frame is in flight: a second swap first waits the previous hold out
(`wc_swap_wait_release()`), which is the at-most-one-per-refresh throttle. Ring-slot exhaustion
takes the same wait, then a bounded 500 ms deadline wedges loudly rather than livelocking.

### 12.4.4 The synchronous poll arm, and the queued arm that is off

With `swap_async=0` (or whenever the ring or interrupt is unavailable) the swap drains,
render-finishes, opens a precise vblank window, runs the packet synchronously and closes the
window. That path is proved atomic and costs only the first swap after a mode change.

Turning the vblank hold off entirely (`swap_vblank=0`) is both slower and dangerous. Measured
arm by arm at 1024x768@75.03 with a small scene client: with both throttles off the frame time
was **47.8 ms against 13.3 ms** for the normal arm — 3.6x worse, because every swap becomes a
blocking DMA run — and the run that used it **wedged the graphics core**, which a module unload
and reload did not clear (the fresh module failed its own microcode upload with the same error);
a reboot cleared it **[HW]**. There is no graphics-core reset and no usable PCI reset on this
board ([§3.14.8](03-probe-init-and-safety.md)), so an experimental swap arm that wedges the engine
costs a power cycle.

The **fully queued** swap (`swap_queue` non-zero) is an opt-in diagnostic and the default is 0.
Its documented values are:

```
swap_queue: 0=drain+finish in the ioctl then hold the FILL (default, proven);
3=queued swap, the WORKER runs the finish triplet at the quiesced boundary
(client never blocks); 1/2=broken diagnostics kept for the record (1 chains the
triplet and wedges; 2 skips the flush and presents dirty caches)
```

The reason it does not work is a hardware law, established under supervision with a small
reproducer:

- The vendor's finish shape is a **quiesced triplet**. The flush frame's one-pixel read *request*
  pushes a word into the output path that only its paired device-to-host read drains — leave the
  read out and the pipe jams (an engine wedge). The read itself **blocks the DMA engine** until
  fragments drain — chain it mid-stream and the engine wedges. Skip both and the Cougar span
  caches stay dirty, which the display-select fill then disturbs (deterministic partial frames).
  There is no chain-safe decomposition among these forms **[HW]**.
- A polled idle ladder cannot substitute for the ordered read, because **register reads follow
  the subsystem routing**: any quiesce poll this driver can run sees one Cougar. The bottom-half
  Cougar read idle while the top-half one was still rendering, bit-stably (present = `y > 512`,
  absent = `y <= 512`) **[HW]**. The vendor's ordered device-to-host read is not a convenience;
  it is the only completion primitive that drains through the broadcast pipe.
- With a worker running the triplet at a quiesced boundary the machinery runs correctly and frames
  are still half-missing. The chained form is content-correct in a clean environment and panicked
  the machine with concurrent 2D ring traffic in flight **[HW]**.

### 12.4.5 The vendor's alternative: an in-stream vblank wait

The vendor never blocks the CPU for a swap. `CGSwapBuffers` submits one prebuilt per-drawable
stream — header `(n-1) | 0x400000`, **nine patchable sync slots**, `0x54ff00ff`, `0x5c0000ff`,
`0x64000200`, a stereo word, then per screen the alpha-routing word and the control-plane fill
rectangles, terminator `0x5b000003` — patches the sync slots and submits it, while the other
Cougars get a two-word `0x400001, 0x5b000003` stop **[VENDOR]**.

The sync opcodes are `0x53` = wait barrier, `0x52` = interlock, `0x51` = noop-and-skip. The
vsync patch is:

```
0x530d0000, 0x51000000 (or 0x52000001 with frame tracking),
0x535e0000 | interval, 0x531c0000, 0x51000004
```

and the no-vsync patch is a single `0x51000008` that skips all eight slots **[VENDOR]**.

So the engine waits for the vertical blank *inside the command stream*, the display select
follows in the same request, and the client's next frame queues behind it. The vendor's client
does not render-finish on the CPU first, either. `WCSwapBuffers` only flushes, appending the same
`0x63800000` trailer every DRAW here ends with, and then waits for request-buffer reuse
**[VENDOR]**.

The request goes to the **head Cougar's own FIFO**: TBus `0x4000 | cougar << 10`, which
`WCDmaTransfer` selects for request flag `0x8000`. Every other Cougar receives only
`0x400001, 0x5b000003` **[VENDOR]**.

This driver keeps its CPU-and-interrupt hold. Two lab parameters, both 0 by default, run the
vendor's words on this hardware. `swap_stream_wait` (with `swap_async=0`) replaces the CPU vblank
poll with in-stream waits: 1 sends the vendor's four, 2–4 send only Wait `0x0d`, `0x5e` or `0x1c`,
and 5–6 send the vendor's per-Cougar request with its vsync patch or with Wait `0x0d` alone.
`swap_wait_drain` (with `swap_queue` 2 or 3) puts Wait `0x0d` ahead of the held fill (1) or holds
the vendor's per-Cougar request (2). They established:

- **Wait `0x1c` is the engine's vertical-blank wait.** With it ahead of the fill, the fill landed
  in blanking every time (12 of 12 swaps alone, 19 of 19 in the full sequence). Waits `0x0d` and
  `0x5e` with interval 0 were satisfied at once on an idle engine **[HW]**.
- **The vendor's own request runs here as it sends it.** It selected the right image; eglgbmswap
  passed, and every fill landed in blanking **[HW]**.
- **The Cougar answers no MMIO read while it sits in a Wait.** A concurrent MISR read took the
  bus-error trap and panicked the host **[HW]**.
- **Nothing in it replaces the CPU-side render finish.** With the fill held and released by the
  retrace interrupt but no finish before it, eglgbmswap's second frame is half-drawn. Neither a
  broadcast Wait `0x0d` nor the vendor's per-Cougar request with its token stop changes that.
  Finishing before the swap does **[HW]**.

So the in-stream form offers nothing over the interrupt-released hold. That hold already keeps the
CPU out of the vertical-blank wait, and it does not leave the Cougar unreadable for most of every
frame.

### 12.4.6 A swap with nothing drawn, and the fast-clear tag at present time

A swap with nothing drawn into its drawn image since that image became the drawn one presents the
same image again rather than flipping:

```c
if (!(wc->context3d.drawn_images & BIT(wc->context3d.draw_image))) {
	wc->swap_skipped_undrawn++;
	...
	goto publish;
}
```

The record is per image and no target bind touches it
([§12.3.8](#1238-an-explicit-target-bind-keeps-the-display-buffering)), so a frame that ended with
an FBO excursion still presents.

Flipping would present the other image, whose contents are two frames old — or nothing at all,
which a client sees as a black flash. GL leaves the back buffer undefined after a swap so both
answers are legal, but a driver that implements the swap as a copy appears to preserve it. A game
that swaps without redrawing while a map loads alternated its loading plaque with black until
this short-circuit existed **[HW]**. The sequence is published either way, or a swap that
presented nothing would hang the waiter.

The present is also where the fast-clear heuristic learns. A tag still armed at the present was
never materialized by a draw, so this context is a clear-and-present user and the tag path stays
armed for it:

```c
if (wc->context3d.fastclear.armed)
	wc->context3d.fastclear_draw_retired = false;
```

The tag contract itself belongs to [§10.17](10-fragment-pipeline.md); what matters here is that
any *reader or writer of the colour planes through the CPU aperture* must materialize an armed
tag first, which is why the readback, copy, target and buffering ioctls all begin with a retire.

### 12.4.7 Frame pacing: what the client actually waits on

Two measurements settle where a swapping client's time goes.

**The swap ioctl is not where the client waits.** Measured per frame on two benchmarks it was
0.3 ms, and the kernel's "producers slept for a held swap" counter never moved. The real edge
coupling was in the `WAIT` ioctl — one benchmark slept 10.9 ms of every 26.5 ms frame there —
and its source was a clear's own wait on a sequence nothing consumed. Skipping that wait on
async-swap kernels took the benchmark from 36.7 to 52.8 fps and broke the quantization
(18.9 ms is not a multiple of 13.33) **[HW]**. `WILDCAT_CLEAR_WAIT=1` restores the old behaviour
for an A/B.

**A frame shorter than one refresh period still presents once per edge**, because a swap waits
the previous hold out. A client that renders faster than the screen pins at the refresh rate;
`drm-wildcat/tests/glwcpace.c` reports the distribution of frame periods in units of the vblank
period and shows the peaks at 1.0, 2.0, 3.0 directly.

Two consequences for anyone measuring:

- **The refresh rate is a hidden variable of every frame-rate figure.** A killed fullscreen
  client never restores the mode, so the next client can silently run on a different ladder. Pin
  it before quoting anything ([§15](15-testing-and-instruments.md)).
- **A software timer can masquerade as the display.** A DDX that registers Present with a null
  `get_crtc` gets Xorg's fake 60 Hz clock instead of the CRTC. Under it, a client with the
  loader's default swap interval of 1 beat 60 Hz against a 75 Hz screen and landed at 16.75 ms or
  22.4 ms per frame depending on phase, while `vblank_mode=0` gave 13.31 ms — the refresh to four
  digits **[HW]**. The reference DDX exposes real DRM MSC and vblank
  ([§12.10.4](#12104-present-msc-vblank-queueing-flips-and-unflip)). With it, a swap-interval A/B
  on a game measures nothing, because the kernel hold already paces the client to the edge
  **[HW]**. A probe that swaps should still say what interval it wants.

One operational rule from the same work: **per-operation logging in this driver must be
debug-gated.** One info-level line per swap on a 9600-baud console cost about 146 ms and was the
whole of an apparent 122 ms per swap, while the function itself timed at 42 us **[HW]**.

---

## 12.5 Windowed GL: the one-glass model

The readback presentation described in §§12.5.1–12.5.7 is the pre-1.107
X11 path and the compatibility fallback. The accepted 1.107 path uses GPU
snapshots for associated X clients (§12.10.7), retaining these readback rules
for actual GL/X reads and for a consumer that cannot import a snapshot.

### 12.5.1 The render band

A windowed client has no image of its own. The kernel binds the live scanout as the one render
target, and Mesa places the framebuffer 1:1 as a sub-rectangle, left-aligned and top-aligned
([§12.2.4](#1224-placing-a-gl-framebuffer-inside-the-target)). So its draws land on a **band
anchored at the top-left of the target, regardless of where the window is**. The window itself is
painted by X, from the client's own buffer.

### 12.5.2 The loader's window-system copy, and the stomp it caused

A single-buffered client's `glFlush` or `glFinish` makes the state tracker present the front
buffer. The loader then copies the client's **own** buffer into the window — DRI3 `CopyArea`
fake-front to real, DRI2 `CopyRegion`, or the software loader's put-image, all three — and the X
server executes that copy through the DDX's shadow-damage upload, painting it at the window's
position on the very glass this driver renders to.

That client buffer is softpipe's CPU resource: only ever as fresh as the last readback fill, and
zeroed at creation. So the copy paints zeros, and then one-materialization-old pixels, over
just-drawn content whenever the window overlaps the band. Window position is the **only**
ingredient: a window at (0,0) sits exactly on the band, while one at (200,300) stomps a
rectangle nothing ever reads. With per-run unique colours, every failing read returns the state
exactly one materialization earlier **[HW]**.

### 12.5.3 Freshen before every window-system copy

The fix is to fill the drawable's resource from the render target **before** every window-system
copy, using the same read transfer map `glReadPixels` uses:

```c
wvr->freshen_target = resource;
ptr = pipe->texture_map(pipe, resource, level, PIPE_MAP_READ, &box, &t);
if (ptr && t)
	pipe->texture_unmap(pipe, t);
wvr->freshen_target = NULL;
```

Two hooks reach it: `wildcat_flush_resource()` (the context hook the DRI frontend calls on the
front attachment before the loader's copy, and on the back at a swap) and
`wildcat_flush_frontbuffer()` (the screen hook for the software loader path). The copy then
carries the pixels the hardware just drew; at (0,0) it rewrites the band with its own bytes.

The freshen is scoped to **windowed** drawables:

```c
if (wildcat_screen_scanout(wvr->screen, &sw, &sh) &&
    (resource->width0 != sw || resource->height0 != sh))
	wildcat_vbuf_freshen_resource(pipe, wvr, resource, 0, 0);
```

A fullscreen swap must not pay a whole-target readback per frame, and the fullscreen glass needs
no freshening copy in the first place.

### 12.5.4 Two GL buffers on one glass: checkpoint-on-switch and the read rules

One physical glass serves both window-system attachments of a windowed drawable, so GL's two
buffers have to be maintained as explicit driver state.

**Checkpoint-on-switch.** The moment the bound draw buffer changes, the outgoing buffer's logical
content exists only on the glass, and the incoming buffer is about to draw over it. So the
outgoing resource is freshened first, and its shadow then holds exactly what GL says that buffer
contains (`wildcat_set_framebuffer_state()`). Cost: one small readback per draw-buffer switch,
which real workloads do rarely.

**Reload-on-switch.** The checkpoint leaves the glass holding the outgoing buffer, and the
incoming buffer's content exists only in its shadow. A draw that covers part of the incoming
buffer would otherwise land on the other buffer's pixels. So at a mid-frame switch the incoming
shadow is pushed back onto the glass with the divert push-back's whole-buffer textured quad, and
the buffer becomes the native colour resource (`wildcat_vbuf_reload_incoming_window()`;
`glwcdbswitch` is the witness **[HW]**). Four binds skip it:
- the first windowed bind after a swap (`display_frame_boundary`, which FBO binds do not
  consume): the back is undefined after a swap, and the glass shows the front's content;
- the context's first windowed bind: a new window has no defined content;
- the window buffer the glass still holds (`glass_holder`), which survives an FBO excursion
  because the FBO draws into the offscreen target. It is **resumed** as the native colour resource
  instead: the FBO's native clear or draw took that role, and only the native colour resource
  reads the glass. Only when the window draws into the image it drew into before
  (`glass_holder_hidden`, `glass_holder_exclusive`): an FBO bind releases the hidden image and
  exclusive double buffering, and a hidden or single-buffered window gets the same image back,
  while an exclusive owner's does not (§12.14);
- a software-owned buffer, which the divert reloads lazily.

Cost: one window-sized upload per mid-frame switch between a window's buffers. A steady-state swap
loop rebinds the buffer the glass holds, so it pays nothing.

**Scanout-sized windows.** A window the size of the screen draws into the hidden image like any
other until X grants it exclusive presentation (§12.10.7) — its first frame, or for good when
something overlaps it — and then has the same one glass. It is checkpointed only at a mid-frame
switch to its same-size sibling (`wildcat_vbuf_fullscreen_switch_saves()`), not at an FBO bind,
where a whole-screen readback would be paid by every render-to-texture pass, and the resume covers
the return. Before a reload, or a lazy divert push-back, overwrites the glass, a sibling the glass
still holds unsaved is read back first (`wildcat_vbuf_save_glass_holder()`). Cost at 1024×768:
about 23 ms of readback and 55 ms of upload per mid-frame switch
(`findings/phase7_dri/fullscreen_dbswitch_repro.c` **[HW]**). An exclusive window is not a
windowed display and takes neither (§12.14).

**Software writes past `cbufs[0]`.** Ownership is tracked for `cbufs[0]`, the only buffer drawn
natively. A `GL_FRONT_AND_BACK` clear (or several draw buffers) binds more than one colour buffer,
and the typed clear takes only the first, so softpipe writes the others. Before such a write, any
deferred clear the later buffers are owed is run. Afterwards they give up native and glass
ownership (`wildcat_vbuf_extra_cbufs_{before,after}_software()`). If they did not, the next
switch's checkpoint would read a stale glass over the newer shadow **[HW]**
(`gl-1.0-front-back-interleave`).

**Only the bound colour buffer reads the glass.** An unbound sibling attachment reads its own
shadow, which the checkpoint and the swap-time sibling freshen keep equal to that buffer's logical
content. A first version that handed every same-size sibling the glass made
`glDrawBuffer(GL_FRONT)` appear to modify the back buffer, and three front-versus-back semantics
tests failed on it **[HW]**. The one exception is the freshen override — a freshen exists to load
a sibling *from* the glass — and it is admitted only under the sibling safety conditions:

```c
if (resource != wvr->freshen_target ||
    !(resource->bind &
      (PIPE_BIND_SCANOUT | PIPE_BIND_DISPLAY_TARGET)) ||
    wvr->cs.double_buffered ||
    resource == wvr->software_color)
	return false;
```

**Glass fills belong to the tracked native colour resource only.** That resource is set on
*writes*, so it names the buffer the glass actually holds; the pipe framebuffer can point at a
merely re-bound buffer, which is why no bound-versus-holder test can source a sibling **[HW]**.

### 12.5.5 The presented copy at end of frame

At a swap the frontend flushes the presented attachment last, so the driver's two-slot registry
of the drawable's attachments identifies both halves: `disp_flushed[0]` is the buffer the window
now shows, and the other entry is the post-swap front, whose logical content is exactly the
presented shadow. The end-of-frame flush copies one shadow into the other:

```c
ps = pipe->texture_map(pipe, src, 0, PIPE_MAP_READ, &box, &ts);
pd = pipe->texture_map(pipe, dst, 0, PIPE_MAP_WRITE, &box, &td);
if (ps && pd && ts && td) {
	unsigned row_bytes = (unsigned)box.width * 4u;

	for (int y = 0; y < box.height; y++)
		memcpy((char *)pd + (size_t)y * td->stride,
		       (const char *)ps + (size_t)y * ts->stride,
		       MIN2(row_bytes, (unsigned)MIN2(ts->stride, td->stride)));
}
```

It is raw shadow-to-shadow — both maps are refused by the readback plan, so neither touches the
glass — and it is consumed only by an end-of-frame flush; any other flush drops the pair. The
registry holds real references so a swap that flushes only the back attachment still finds both.

### 12.5.6 The alpha plane belongs to GL

Every window on this server is a depth-24 visual, so X, the console and every damage flush own
the RGB bytes only — while the GL stack reads real destination alpha back from the glass (the
windowed fbconfigs carry alpha 8). A full-word 2D write therefore destroys GL state it has no
claim to: the loader's window-system copy landed as a damage write that zeroed the glass alpha
under a client that had just drawn it **[HW]**.

So every X-facing engine write carries a plane mask that leaves bits 31:24 alone:

```c
#define WC_2D_PLANEMASK	0x00ffffffu
```

written into `CG_IMGWRTMASK` (bank `0x63`, dword index `0x20bf`, load word `0x63008000`) by
`wc_image_write_hdr()`. The writers are the KMS damage flush (both the ring and the synchronous
scanout DMA), the 2D upload's image writes, and the 2D fill and copy ioctls. Diagnostic and
internal writers keep full-word semantics, and the 3D paths are untouched.

Proof on silicon: a subtest uploads a rectangle twice with two different alpha-laden sources and
requires RGB exact and the snapshot's fourth bytes byte-identical — **alpha bytes changed: 0 of
320** **[HW]**. The stored word is R,G,B,A ascending (the aperture's red-low permutation), so
alpha is bits 31:24 of the mask word.

The DDX was not changed for this; the semantic lives entirely in the kernel, and no flag or
struct changed with it.

### 12.5.7 What a windowed frame costs, and what is still wrong

A **fullscreen** client whose framebuffer equals the scanout gets real kernel double buffering:
one overlapped engine round trip per frame, and the display select is released asynchronously by
the retrace interrupt.

A **windowed** client serialises three engine round trips per frame:

1. the render-finished drain,
2. a full readback of the window from the glass into the client's own buffer, so the loader can
   composite it at the window position,
3. a 2D damage upload of that buffer into IMAGE0.

The per-frame readback dominates. Measured: `glxgears` runs about **25 fps windowed at 1024x768**
and about **12 fps at 1920x1080**, while fullscreen games sustain 38–44 fps **[HW]**. The same
un-vsynced 2D window upload is why windowed GL visibly tears or flickers, more so at the higher
resolution.

A separate measurement used a **1023x768 window on a 1024x768 test desktop**. `perf`
found two CPU conversions in the readback path: the kernel changed DMA RGBA bytes into canonical
ARGB words, then Mesa changed those words into the window resource's byte layout. The kernel now
uses the equivalent byte rotation on big-endian SPARC; Mesa copies an entire host-order ARGB/XRGB
row and sets opaque alpha only for XRGB. An interleaved old/new/old/new comparison raised the
windowed `glxgears` median from **4.98 to 5.85 fps** (+17%) while a fullscreen lit-scene control
stayed at about 47 fps in both arms **[HW]**. The full hardware gate and GL 1.3 Piglit profile
passed with unchanged per-test results. `perf` still places about 40% of sampled cycles in the
kernel colour-readback routine, concentrated on loads from its coherent DMA bounce buffer. This
CPU improvement does not remove the device-to-host readback or the later X upload.

Two limitations are structural rather than bugs:

- A window that only **partially** overlaps the band still gets the band stomped with shifted —
  now fresh — pixels. Rendering at the window's true position needs a position channel the loader
  does not offer.
- The whole model exists because there is no client-owned VRAM allocator
  ([§12.1](#121-the-presentation-model-in-one-page)). The hidden-image change removed the ghost at
  the origin; it cannot remove the readback.

One more interaction: while a fullscreen GL client owns double buffering, the KMS damage flush is
suppressed entirely.

```c
if (READ_ONCE(wc->context3d.double_buffer_owner) ||
    READ_ONCE(wc->context3d.msaa_active)) {
	wc->scanout_writes_suppressed++;
	return;
}
```

Otherwise that upload copies X's root window — black under a fullscreen client — into IMAGE0
while GL's frames land in IMAGE0 and IMAGE1 alternately, and the display alternates a rendered
frame with a black one. Measured over a 101-frame run: 800 draws into each image and 50 swaps
completing each, perfectly alternating, against 55 of these uploads, with aperture grabs finding
IMAGE0 empty and IMAGE1 full on every sample **[HW]**. Hidden-draw files deliberately do *not*
trigger the suppression — X must keep painting IMAGE0 for them.

### 12.5.8 Acquiring the hidden image: a per-file lease

The hidden image is a **shared, exhaustible resource**, so a windowed client cannot assume it will
get one. Both sides of the interface are refcounted.

**Kernel.** Since handoff 10, each `drm_file` has an allocated
`struct wildcat_file` with a hidden-membership boolean. Membership and the
aggregate count are protected by the DMA mutex. The former fixed eight-file
table is removed; there is no per-window VRAM allocation or eight-client limit. `DRM_WILDCAT_SUBMIT` with
`op = DRM_WILDCAT_SUBMIT_DOUBLE_BUFFER` and
`flags = DRM_WILDCAT_DOUBLE_BUFFER_ENABLE | DRM_WILDCAT_DOUBLE_BUFFER_HIDDEN` adds the calling file
to the membership count; clearing the flags removes it. Membership, not a global mode, is what makes a file's
drawing hidden — `wc_3d_hidden_draw_has()` is consulted on the submission path, and a hidden file is
exempt from the scanout-write suppression above, because X must keep painting IMAGE0 for it.

A successful hidden-image request reports in `flags` whether another file already held the image
when this one joined (`DRM_WILDCAT_DOUBLE_BUFFER_CONTENDED`, ABI 1.119). The first holder keeps the
band. Two files drawing into one band overwrite each other's colour, depth and stencil between
swaps, so a registered client that sees the bit binds an independent extent
([§12.2.6](#1226-two-live-destinations-per-file-target-selection)) and draws there. Membership,
the count, and ownership are unchanged: the file stays a hidden-image holder, and the X master's
suspension and grant rules apply to it as before. Mesa selects the extent for the window's
buffers as it does for any offscreen target, with native depth and stencil, and the frame still
reaches X through the snapshot copy
([§12.10.7](#12107-x11-permission-and-snapshot-presentation-abi-1107)).

The remaining hardware conflict is transient:

| errno | cause | what the client must do |
|---|---|---|
| `-EBUSY` | another file owns the exclusive double buffer, or multisampling/accumulation is active | the same |

The holder may release at any later frame boundary, so a refusal is not a
permanent capability answer and must not be cached as one.

**Userspace.** All contexts created from one `pipe_screen` share a `drm_file`, and the kernel entry
is per-file, so the reference must outlive any single context. The Mesa driver keeps one lease per
screen (`struct wildcat_hidden_lease`, `mesa/src/gallium/drivers/wildcat/wildcat_cs.h`):

```c
struct wildcat_hidden_lease {
   simple_mtx_t mutex;
   unsigned refs;
   bool exclusive;
};
```

Under that mutex, `wildcat_cs_set_hidden_draw()` performs the ioctl only at the edges: the first
taker acquires (`refs = 1`), a later context on the same screen just increments and shares the
existing kernel entry, releasing decrements, and only the last releaser issues the disabling ioctl.
A caller that already holds the *exclusive* (fullscreen) double buffer, or that is multisampling,
is refused `EBUSY` before any ioctl — those forms own the display outright. The stream is flushed
before either transition, because the acquisition moves the draw image and nothing may still be
queued against the old one.

A failed acquisition is reported once per context (`mesa_logw`, guarded by `warned_double_buffer`)
and counted as `soft_hidden_unavailable`; the drawable's resource then maps as
`WC_MAP_HIDDEN_UNBOUND` and renders through software until a later acquisition succeeds. A driver
port that skips this bookkeeping and simply enables hidden drawing per context will release the
kernel entry when its *first* context exits, silently un-hiding every other context on the same
file.

Releasing the last membership restores the trusted display target's clip/color
preamble before its display-selection FILL. A standalone FILL after accumulation
had passed GL checks but wedged the subsequent X paint; ordered target restoration
fixes that teardown (`drm-wildcat` `538ba08`, accepted `h10x11final-20261103`).

---

## 12.6 Colour readback

### 12.6.1 A drained ring is not a finished frame

Reading colour with the CPU through the BAR0 aperture after draining the ring is wrong. A drained
ring means the command was *consumed*, not that the rasterizer's pixel writes are visible to a
PCI read from the host. A test that draws a full-screen quad and reads one pixel returns the
**third** quad's colour for the fourth **[HW]**. The display's own frame signature changes on every
iteration, so the pixels are landing, and a client-side finish before the read changes nothing.

The vendor never reads colour pixels with the CPU.

### 12.6.2 The ordered read: three DMA phases

RHEL3 `ICDReadPixels` processes the client's queued command buffer and then issues a
three-phase ordered DMA — a PassThrough open, a device-to-host read descriptor carrying the read
frame, and a synchronised close — so the **engine** performs the read, in the same FIFO as the
draws and therefore behind them by construction **[VENDOR]**.

`wc_color_readback_locked()` reproduces that with three linked control blocks:

```c
wc_dma_build_cb(cb0, wc->dmabuf_bus + WC_COLOR_READBACK_SETUP_OFFSET,
		setup_words * sizeof(__le32), WC_TBUS_FIFO, 0, cb1_bus);
wc_dma_build_cb(cb1, wc->dmabuf_bus + WC_COLOR_READBACK_PIXEL_OFFSET,
		pixel_bytes, WC_TBUS_DB_READ, WC_CB_READ, cb2_bus);
wc_dma_build_cb(cb2, wc->dmabuf_bus + close_offset,
		close_words * sizeof(__le32), WC_TBUS_FIFO, WC_CB_INT_EN, 0);
```

Only the close block interrupts, so completion cannot be reported by the setup or pixel
descriptor.

The setup is 30 words (`WC3D_READBACK_SETUP_WORDS`) and the close 3
(`WC3D_READBACK_CLOSE_WORDS`):

| Words | Content |
|---|---|
| 0–9 | pixel-transfer defaults `0x53000000`, `0x54ff00ff`, then `0x00400004`, `0x61000001` (`CG_GCR`), `0x00201000`, inside a PassThrough envelope |
| 10–12 | `0x00400002`, `0x5b000002`, `0x5a000000` — PassThrough open for the read frame |
| 13–29 | the vendor's **17-word read frame**: `0x00400010`, route, `0x5c0000ff`, `0x64080200`, colour mode, pixel base, four `0x51000000`, the render command, the packed source position, `(height << 16) \| width`, four `0x51000000` |
| close | `0x00400002`, `0x5a000001`, `0x5b000001` |

`0x64080200` loads `CG_PLSCTRL` then `CG_PIXELBUFRDBASE`. For a display target the route is the
target's `0x54c00303` and the pixel base is zero; only an explicit-base target ORs `0x0000ff00`
into the route and supplies its own pitch/base word. The source word is
`((target->height - 1 - y) << 16) | (x & 0xffff)`.

The render command is **derived, not guessed**:

| Buffer | Word | Derivation |
|---|---|---|
| Colour | `0x41f08002` | `__CGSetupICDPixels` maps `GL_RGBA` to format index 8; `__CGColorFormatUB[8]` (DRI `0x0022d560+0x20`) = `0x00f08000`; `__TCReadPixels` ORs in `0x41000002` |
| Depth | `0x43001002` | `__TCReadPixels` at `0x0013d27c`, four bytes per pixel |
| Stencil | `0x44001002` | the same form with the buffer nibble changed |

The general shape is `0x4B......02`, where `B` selects the buffer and the middle field the host
element width **[VENDOR]**.

### 12.6.3 Which image is read; front versus back

The read frame carries the target's colour-mode word, whose IMAGE1 bit tracks the current draw
image. By default the engine reads the draw image — the usual `GL_BACK`. RHEL3's
`ICDReadPixels` passes the tc framebuffer mode word into the same frame word. A later
consumer trace found the selector inside that mode: `__glim_ReadBuffer` writes
context offset `0x70b8`, and `__CGValidateFragmentSystemRegisters`
adds `0x100` for front or `0x200` for back before emitting `0x64000200`.
The field at `0x70bc`, misleadingly named the pixel read buffer word, has no read
consumer. See `findings/final_push/07_frontread_repro_2026-10-22.md`
**[VENDOR]**.

For a **fullscreen double-buffered** client, `DRM_WILDCAT_READBACK_FRONT` (ABI 1.100) names the
displayed image and `DRM_WILDCAT_READBACK_BACK` (ABI 1.112) the drawn one, whichever image the
file's draws are routed to ([§12.3.9](#1239-gl_front-of-the-exclusive-window-is-the-displayed-image)).
The kernel accepts either flag only for the fullscreen double-buffer owner and flips the read
selector by `0x300` when the named image is not the programmed one, without changing the
draw-image bit; a read without a flag reads the programmed image, so with GL_FRONT bound it reads
the front. Mesa knows the window's two buffers from the framebuffer hint of §12.3.9 (and, on a
kernel without ABI 1.112, from the front-resource identity st gives it for the duration of
`glReadPixels`), so it does not mistake an unrelated unbound resource for either. The 2026-10-22 GLX probe draws red, swaps, draws blue into the new back,
and reads red from `GL_FRONT` and blue from `GL_BACK`. Before the change, the front returned black.
The full gate and Piglit acceptance are in
`findings/final_push/07_frontread_acceptance_2026-10-22.md` **[HW]**.

For a **windowed** drawable the problem does not arise, because a windowed double visual runs the
device single-buffered (or hidden-draw double-buffered with the readback following the draw
image): front and back are the same glass, and the swap plus the freshen plus the sibling rule of
[§12.5.4](#1254-two-gl-buffers-on-one-glass-checkpoint-on-switch-and-the-read-rules) make front
reads coherent **[HW]**.

### 12.6.4 Byte order, row order, bounds and chunking

**Byte order.** The DMA delivers `[R,G,B,A]` ascending. Proved twice: the vendor's post-read
conversion is deliberately *not* consulted for `GL_UNSIGNED_BYTE` in
`__TCReadPixelsRGBtoRGB` (its condition excludes type index 1), and the in-tree
present path reassembles exactly those bytes. `le32_to_cpu()` of `[R,G,B,A]` is the red-low
permutation, so the same conversion the aperture path uses yields canonical ARGB8888 **[HW]**.
`drm-wildcat/tests/wcreadback.c` cross-checks the ioctl against BAR0 and against two different
clear colours, so it proves byte order and addressing independently of any GL client.

**Row order.** The packet addresses a GL lower-left rectangle and returns rows bottom-first,
while the ioctl speaks top-first, so each chunk is addressed from its lower edge and reversed on
the way out:

```c
gl_y = wc->context3d.target.height - (y + done + rows);
...
for (row = 0; row < rows; row++) {
	const __le32 *src = pixel + (rows - 1 - row) * width;
	u32 *dst = out + (done + row) * width;

	for (column = 0; column < width; column++) {
#ifdef __BIG_ENDIAN
		/* DMA bytes are RGBA; canonical ARGB on this CPU
		 * is the same word rotated right by one byte. */
		dst[column] = ror32((__force u32)src[column], 8);
#else
		dst[column] = wc_xrgb_to_rlow(le32_to_cpu(src[column]));
#endif
	}
}
```

The two arms produce the same word. On a big-endian host the byte-swap and the red-low
permutation compose into a single rotation, and doing it in one step matters: this loop runs over
every pixel of every windowed frame, and collapsing it (together with the matching change on the
Mesa side) raised windowed `glxgears` by about 17% ([§12.5.7](#1257-what-a-windowed-frame-costs-and-what-is-still-wrong)) **[HW]**.

**Bounds and chunking.** Width is capped at `WC_READBACK_MAX_WIDTH` = 2048 and the DMA is split
into chunks of at most `WC_READBACK_MAX_HEIGHT` = 32 rows, sized so the setup frame, the pixel
buffer and the close frame all fit the coherent DMA page (enforced by `BUILD_BUG_ON`). The
rectangle must lie inside the bound target.

**Cost of the switch.** Moving colour `glReadPixels` from the aperture to the engine fixed four
conformance tests (a read-cache stress test, two draw-synchronisation tests and a 3D-texture
test) at no measurable cost — 30.2 fps against 30.1 on a game **[HW]**.

### 12.6.5 The aperture fallback and its hazards

`readback_engine=0` restores the CPU aperture read. Its one virtue is that it issues no command
stream and therefore cannot wedge the engine, which makes it the first bisect step if a readback
ever times out.

It has two hazards, both handled in `wildcat_readback_ioctl()`:

- **It must read the draw image, not IMAGE0.** Reading IMAGE0 unconditionally returned the frame
  from two swaps ago — or a never-written buffer — which is what made an in-game screenshot come
  back solid black for a frame that was on the glass **[HW]**:

  ```c
  base = (wc->context3d.double_buffered && wc->context3d.draw_image) ?
	  wc->img1 : wc->img0;
  ```

- **A sub-rectangle read must prime its row.** On this SPARC PCI host an isolated read farther
  into a freshly rendered row can return the previous pixel until the row's aperture path has
  been opened at its base, so the code does `readl(wc->fb + row_off)` before reading at `x` **[HW]**.

The top byte is passed through rather than masked, because it is real destination alpha whenever
the framebuffer is configured with an alpha buffer ([§12.2.2](#1222-the-colour-mode-control-word));
a caller whose GL format carries no alpha substitutes 1.0 itself.

An armed fast-clear tag is materialized before either path runs: an engine readback resolves a
tag by itself, but a raw aperture read does not.

---

## 12.7 Depth and stencil readback

Depth and stencil use the identical operation with one word changed. `DRM_WILDCAT_READBACK_DEPTH`
(`1u << 0`) and `DRM_WILDCAT_READBACK_STENCIL` (`1u << 1`) are mutually exclusive, and both are
served only for the **display target's** separately bounded allocations — an explicit offscreen
target is refused with `-EOPNOTSUPP`:

```c
if (wc->context3d.target.explicit_base &&
    (wc->context3d.target_owner != file || depth || stencil)) {
	mutex_unlock(&wc->dma_mutex);
	return -EOPNOTSUPP;
}
```

Both return **one native-endian 32-bit word per sample**, top-first rows, through
`wc_zs_readback_locked()` — the same three control blocks, the same 32-row chunking, the same
bottom-up row reversal as the colour path.

The depth contract comes from the vendor. `WCRendInitializeContext` stores
`depth_max_value = 0xffffff00` at `0x0004f042` and a read-pixels normalization scale of
`0x2f800001` (about `1 / 2^32`) at `0x0004f060` **[VENDOR]**. For `GL_UNSIGNED_INT` with the
default depth scale 1.0 and bias 0.0, the vendor's four-byte fast path returns the hardware words
**unconverted** (only applying a byte swap if `GL_PACK_SWAP_BYTES` asks). So the raw word is the
contract, and its maximum native value is `0xffffff00`. The non-default path exists too: a typed
seven-entry conversion table at DRI `0x00233df4` interprets the word as unsigned, multiplies by
the normalization and the GL scale, adds the GL bias, clamps and converts **[VENDOR]**.

Stencil returns the 8-bit value in the low bits of each word. Its render command is a
transcription of the depth one with a single nibble changed, and the depth command is proven on
silicon, which is what makes the stencil command a transcription rather than a guess.

Why stencil readback matters at all: the hardware planes and softpipe's shadow are two copies of
the same GL buffer, and every software consumer — a diverted draw, `glReadPixels(GL_STENCIL_INDEX)`,
a blit — reads the shadow. Without the read, a software draw consuming stencil after native
stencil writes reads a stale shadow with no way to refresh it. Mesa's plan snapshots depth and
stencil authority *separately* (`wildcat_depth_readback_plan()`), so a stencil-only clear is
readable without inventing depth ownership, and a packed resource's software-owned half is
preserved.

---

## 12.8 glReadPixels, glDrawPixels, glCopyPixels and pixel zoom

### 12.8.1 glReadPixels: filling the transfer map from the render target

There is no Gallium read-pixels entry point on this driver. The state tracker takes its direct
fallback and maps the renderbuffer's **own** CPU resource, which the hardware never writes — so
before the fill existed, `glReadPixels` returned whatever the software rasterizer last put there
(for a hardware-rendered frame, the clear colour).

The hook point is therefore the transfer map. `wildcat_texture_map()` consults
`wildcat_readback_plan()` *before* creating the mapping, because `_mesa_map_renderbuffer()` asks
for `PIPE_MAP_READ` alone and the window system honours that literally; the driver adds
`PIPE_MAP_WRITE` for exactly the mappings it is going to fill.

The plan refuses, and software content is returned, when:

| Condition | Reason |
|---|---|
| the resource is neither `cbufs[0]` nor the tracked native colour resource | an unbound sibling reads its own shadow ([§12.5.4](#1254-two-gl-buffers-on-one-glass-checkpoint-on-switch-and-the-read-rules)) — unless it is the freshen target under the sibling safety conditions |
| the placement is not a sub-rectangle | a stretched framebuffer has no pixel-for-pixel correspondence |
| the box leaves the framebuffer | out of range |
| the format is not one of the six listed | no guessing |

The accepted formats and their byte offsets within a pixel:

| `pipe_format` | R | G | B | A |
|---|---|---|---|---|
| `R8G8B8A8_UNORM`, `R8G8B8X8_UNORM` | 0 | 1 | 2 | 3 |
| `B8G8R8A8_UNORM`, `B8G8R8X8_UNORM` | 2 | 1 | 0 | 3 |
| `A8R8G8B8_UNORM`, `X8R8G8B8_UNORM` | 1 | 2 | 3 | 0 |

The host-order ARGB pair is what a window or an FBO actually gets on this big-endian host —
the DDX advertises host-order BX24 visuals. Without those two rows, `glReadPixels` on a window falls
back to software content: the hardware draws the frame and the readback refuses to look at it
**[HW]**.

Alpha is reported raw for an alpha-bearing format and forced to 1.0 for an `X8` one, as GL
requires. Do not force 1.0 for *windowed* framebuffers: the fbconfigs here carry alpha 8, and
dozens of conformance tests read meaningful destination alpha from a window **[HW]**. X's copy
zeroing the glass alpha is a 2D-writer problem, solved there
([§12.5.6](#1256-the-alpha-plane-belongs-to-gl)).

The fill drains the client's own rendering first, because the userspace readback helper only
flushes the command buffer:

```c
if (wildcat_cs_finish(&wvr->cs)) {
	free(raw);
	return false;
}
src_top = wvr->last_flip_y ? box->y :
	map->fb_height - box->y - box->height;
if (wildcat_cs_readback(&wvr->cs, 0, box->x, src_top,
			box->width, box->height, raw, box->width * 4)) {
```

One userspace round trip serves the whole rectangle; the kernel does the 32-row chunking. Issuing
an ioctl per row made an otherwise small staging operation need hundreds of engine setup/close
chains.

**Row mapping.** `last_flip_y` says which way the bound framebuffer's rows lie in the target, and
everything that addresses target rows undoes it: this fill, the depth and stencil fill
([§12.7](#127-depth-and-stencil-readback)), the divert push-back
([§11.16.2](11-textures.md#11162-the-ownership-latch)), and the accumulation and copy rectangles.
A window-system buffer's rows run top-first (`same-row`: resource row *k* is target row *k*),
because its row 0 is the top of the window. An FBO's rows are mirrored, because a texture's row 0 is
GL's bottom. The framebuffer's kind decides, read at the bind (`wildcat_vbuf_fb_rows_top_first()`):
a display-class bind, softpipe's display target (a render-node window) or the window's private
multisample attachment is top-first, and anything else is mirrored. Every native draw and every
divert lays its rows by that kind (`wildcat_vbuf_draw_rows_top_first()`), and the packer's two y
forms take the viewport whatever its sign (the file comment in `wildcat_vbuf.c`).

The sign of the viewport y scale is not the authority, although st usually says the same through it
(negative for a window, positive for an FBO). Two cases differ **[HW]**
(`findings/phase7_dri/clip_control_origin_repro.c`):

- `glClipControl(GL_UPPER_LEFT)` negates the scale once more (`_mesa_get_viewport_xform`), so a
  window's draws arrive with a positive scale. Laid by the sign, the window sits upside down on the
  glass while reads, mapped the same way, agree with it;
- st's `glDrawPixels` quad is drawn with an inverted viewport into any framebuffer
  (`st_cb_drawpixels.c`). Laid by the sign inside an FBO, its rows run the other way from the FBO's
  other draws, and those then read back at their mirror rows.

Culling follows the same layout: st flips `front_ccw` with the viewport, and the hardware takes it
as is for a top-first layout and inverted for a mirrored one. A framebuffer with no colour buffer
has no kind to judge by and keeps the viewport's sign.

Because the kind is fixed at the bind, a context's first divert ahead of any native draw, and a
mid-frame reload after an FBO draw, lay and read a window top-first **[HW]**
(`findings/phase7_dri/pushback_first_native_draw_repro.c`,
`findings/phase7_dri/fbo_return_orientation_repro.c reload`).

### 12.8.2 glDrawPixels: a staged textured quad

`glDrawPixels` has no Gallium entry point either: the state tracker stages the image in a texture.
The general route draws a textured quad, so it arrives at the backend as ordinary textured triangles
([§11](11-textures.md)). A bound application texture adds a second sampler with a fixed coordinate;
the Wildcat evaluator now folds that coordinate into the sampler scale and bias and submits both
samplers natively. `glwcdrawtex` checks 1× and 2× pixel extents and colours, two native batches,
and no texture-program divert. This route was accepted by the `drawtex2-20261101` gate and full
Piglit (`findings/final_push/07_drawpixels_texture_zoom_2026-11-01.md`) **[HW]**. The separate raw
colour image-write frame remains unsafe on this board, so staged colour continues to use the
native textured quad.

For an unzoomed `GL_DEPTH_COMPONENT` draw into a hardware-owned fullscreen 1:1 depth
target, the Wildcat state-tracker hook now takes the staged depth texture directly and
submits the existing ABI 1.69 `ZS_WRITE` engine frame. It accepts only an unconditional
depth write without pixel-transfer, scissor, MSAA, stencil, colour, or fragment-program
side effects. The input rows are reversed from GL bottom-origin order into the
top-origin device rectangle. `glwczscopy` checks two different depth rows and an
outside guard; `depthpixels2-20261022` accepted the full gate and Piglit. Stencil
uses a separate ABI 1.101 frame: guarded fullscreen UBYTE/UINT rows are unpacked
to low-byte words and submitted with the stencil plane selected. The accepted
`glwczscopy` gate reports `hw-stencil-drawpixels=1`, checks two row values and
an outside guard, and confirms depth is unchanged.

Two properties of that staging texture need handling **[HW]**:

- **Non-power-of-two extents.** The sampler's configuration register carries only log2 of each
  extent, so an NPOT image cannot be described to it at all.
- **`PIPE_TEXTURE_RECT`.** Because the screen reports no NPOT textures, the state tracker sets the
  internal target to a rectangle texture, whose coordinates arrive in **texels** rather than
  normalized.

Both are absorbed the same way: upload into the next power of two per axis, edge-replicate the
padding so a linear tap on the last texel cannot blend a gap, and scale every texture coordinate
at pack time onto the padded image — `width/pot_width` for a normalized 2D texture, `1/pot_width`
for a rectangle one. The scales are initialised to 1.0 and never left zero, since the packer
multiplies by them and a zero would collapse the image to texel (0,0). A power-of-two texture
takes the identical path with scale 1.0.

Measured on a 640x40 blit with pixel-store, pixel-zoom and a raster position under an ortho
projection: the blit spans exactly the requested rectangle, and the quadrant colours prove both
texture-coordinate scales **[HW]**.

One trap for anyone writing a probe: **`glDrawPixels` supplies its own viewport**, whose y sign
need not match an ordinary framebuffer draw (a trace showed viewport y scale `-512` where an FBO
draw gets `+512`). A probe that assumes an orientation reports total failure for a correct blit;
measure the bounding box instead of asserting it **[HW]**.

### 12.8.3 glCopyPixels: the native in-framebuffer copy

The depth-only `glCopyPixels` route now snapshots the source through engine
`READBACK_DEPTH` and writes the destination through engine `ZS_WRITE`. Those ioctls
share the raw 24-bit depth word encoding. The snapshot makes overlapping copies
exact without relying on a hardware direction bit. This route requires a
hardware-owned depth plane and a simple unzoomed, unscissored, unconditional
depth write. `glwczscopy` checks disjoint and overlapping copies plus untouched
guards, and reports `hw-depth-copies=2` in the accepted gate. The matching
simple stencil copy is accelerated too: engine `READBACK_STENCIL` supplies
one low-byte value per word, the host snapshots it for overlap, and ABI 1.101
`ZS_WRITE_STENCIL` writes the destination without changing depth. The gate
reports `hw-stencil-copies=2` and checks disjoint and overlapping copies.

`DRM_IOCTL_WILDCAT_COPY` (command `0x0c`) copies a rectangle of the bound colour target onto
itself:

```c
struct drm_wildcat_copy {
	__u32 size;
	__u32 flags;		/* must be 0 */
	__u32 src_x, src_y;
	__u32 dst_x, dst_y;
	__u32 width, height;
	__u32 zoom_x, zoom_y;	/* signed 12.19; 0 means 1.0 */
};
```

Coordinates are top-origin device rows of each rectangle's top-left corner, exactly like the
readback ioctl's, and both rectangles must lie inside the target. The ioctl retires an armed
fast-clear tag first (the copy both reads and writes the colour planes), checks target ownership
and bounds, and drains the ring, so the copy lands strictly behind every queued draw.

The vendor's frame is a 12-word block per initialised screen inside a PassThrough envelope
(`ICDCopyPixels`) **[VENDOR]**. This driver concatenates the vendor's two halves,
since it owns both, giving 38 words unzoomed (`WC3D_COPY_WORDS`) and 46 zoomed
(`WC3D_COPY_ZOOM_WORDS`):

| Part | Words |
|---|---|
| pixel-transfer defaults | `0x53000000`, `0x54ff00ff` |
| destination as viewport origin | `0x61000006` (`CG_VPXOFF`, `CG_VPYOFF`) with `dst_x * 2048 - 1024` and `dst_gl_y * 2048 - 1024` |
| zoom pair (zoomed only) | `0x61000c00` (`CG_ZOOMX`, `CG_ZOOMY`), the two s12.19 factors |
| geometry control + foreground colour | `0x61080001` (`CG_GCR` and the foreground-colour register at dword `0x2093` — the one the vendor's own register dump mislabels, [§2](02-register-map.md)), `0x00201000` or `0x00201800` when zoomed, then 0: a copy consumes no foreground |
| the 12-word frame | `0x0040000b`, route, `0x5c0000ff`, `0x64080a00`, colour mode, destination base, source base, `0x33f01300 \| dir`, two IEEE floats, `(height << 16) \| width`, `sx \| (sy << 16)` |
| tail | restore `CG_VPXOFF`/`CG_VPYOFF` to `0xfffffc00`, and the zoom pair to `0x00080000`, so the operation is state-clean |

`0x64080a00` sets bits 9, 11 and 19 of the bank-`0x64` window, which starts at `0x20c8`
([§8.4.1](08-command-stream.md#841-the-four-bank-windows-and-the-load-word-formula)). It
therefore loads `CG_PLSCTRL` (`0x20d1`), `CG_PIXELBUFWRTBASE` (`0x20d3`) and `CG_PIXELBUFRDBASE`
(`0x20db`), in that ascending order: the colour mode, then the destination base, then the source
base. The read frame's `0x64080200` is the same word without bit 11. Source and destination are the same
drawable and the same image, so the two base words are equal.

**The render command** for a colour copy in RGB mode is `0x33f01300`; the vendor's dispatcher
also carries `0x39001300` for depth and `0x3b000300` for stencil, neither of which this driver
emits **[VENDOR]**. The kernel ORs overlap-direction bits into the low nibble.

**The direction bits are overlap handling** (`wc3d_copy_direction()`,
`drm-wildcat/wildcat_3d_bootstrap.h`), transcribed from
`ICDCopyPixels` for unit zoom: `0x1` walks X right-to-left, `0x2` anchors Y
at the top edge, `0x4` anchors the X source at the right edge, `0x8` anchors the Y source at the
bottom edge; `0x10`/`0x20` are interlaced read/write and unused here **[VENDOR]**.

```c
if (ax >= (int)width || ay >= (int)height)
	return 0x8u;		/* disjoint */
if (ddy > 0)
	return 0x8u;		/* source above the destination */
if (ddy < 0 || ddx > 0)
	return 0x2u;		/* top-down */
if (ddx < 0)
	return 0x7u;		/* right-to-left, top anchor, right edge */
return 0;			/* the identity copy */
```

The reverse walks also need their destination floats centered on the extent.
With the viewport origin already at the destination, `2048 + extent` landed
one extent too far backward and `2048` landed one extent too far forward. The
measured value is `2048 + extent/2` for X when bit `0x1` is set and for Y when
bit `0x2` is set, including odd extents. The direct ioctl probe compared the
entire 256×256 offscreen target against a CPU snapshot model: disjoint, down,
up, left, right, odd up and odd right had zero mismatches
(`findings/final_push/07_pixel_paths_hardware_2026-10-22.log`) **[HW]**.

The vendor enters the overlap analysis only when the format index selects stencil or depth, or
when the source and destination image selects agree — a front-to-back copy needs no direction
analysis, because the two images do not alias **[VENDOR]**.

**The destination position scale was measured.** The copy writes its destination as the viewport origin, and `CG_GCR` bit 1 selects the scale the raster
engine divides those registers by. This stack runs bit 1 **clear** — its Solaris-derived viewport
companion writes `CG_VPXOFF` = `0xfffffc00` = `-0.5 * 2048` under geometry control `0x80201000` —
and in that convention the divisor is **2048**. That is exactly the vendor's own bit-clear arm:
`__CGSetupPipeLine` (and `__TCDrawPixelsDepth` identically) pick the scale from
GCR bit 1 with an `FCMOVE` ladder over the constants at `0x22c704..0x22c714`, giving **2048 with the
bit clear and 1024 with it set**, and a packet anchor of 4096.0 / 8192.0 **[VENDOR]**. A scale of
4096 fails under both settings. Measured with a full-frame scan and a three-row runtime sweep at
destination (300,200), 64x64 **[HW]**:

| `CG_GCR` in the stream | position words | landing |
|---|---|---|
| `0x00201000` (bit 1 clear) | `(dest - 0.5) * 4096` | exactly `2*dest - 1` |
| `0x00201002` (bit 1 set) | `(dest - 0.5) * 4096` | nothing visible anywhere |
| `0x00201000` (bit 1 clear) | `(dest - 0.5) * 2048` | **pixel-exact**, including single-pixel edge columns |

The kernel runs the copy as **one ordered FIFO run with no device-to-host descriptor**, then waits
the raster operation idle so a wedge is caught in the ioctl rather than by the next victim:

```c
ret = __wc_dma_run_locked(wc, wc->dmabuf_bus, words * sizeof(__le32),
			  WC_TBUS_FIFO, 0);
if (ret)
	return ret;
if (!wc_rop_wait(wc->regs)) {
	wc_engine_wedge(wc, "copy-rect completion timeout");
	return -ETIMEDOUT;
}
```

Mesa reaches it from `wildcat_blit()` via `wildcat_native_copy_rect()`, before the fallback CPU
blit — which would otherwise copy a software shadow the hardware never wrote. The arm requires the
same resource for source and destination, that resource to be the tracked native colour target,
an RGBA mask, level 0, matching formats, no scissor, blend, render condition or window
rectangles, and non-negative top-origin coordinates. Because the state tracker's copy path refuses
overlapping regions in the accepted baseline, **the native frame receives only disjoint copies
through GL**. The direct ioctl probe proves the unit-zoom overlap directions on an offscreen
target. The accepted 2026-10-31 extension offers one measured scaled overlap to a dedicated
Wildcat hook **[HW]**.

### 12.8.4 Pixel zoom

`glPixelZoom` is a real pair of hardware registers, `CG_ZOOMX` and `CG_ZOOMY` (dword indices
`0x208a`, `0x208b`), loaded by `0x61000c00`. The vendor's recipe:
`__glim_PixelZoom` clamps the magnitude to 4095 and converts to **signed 12.19**
(1.0 = `0x00080000`); `__CGSetupZoomRegisters` emits
`{0x00400003, 0x61000c00, x, y}`, ORs **bit `0x800` into the geometry-control word**, and sets
render-command direction bits 1 and 2 for negative factors **[VENDOR]**.

The ABI accepts positive zoom with the scaled destination in bounds and disjoint
from the source. A bounded 2026-10-31 direct ioctl probe measured one overlapping exception:
2× X, unit Y, same-row rightward copy. Direction `0x7` and a reverse float anchor of
`2048 + scaled_destination_width/2` matched a full-frame source-snapshot model with zero
mismatches. The GL hook passed its isolated arm with `hw-copies=1`, the full Blade gate and full
Piglit. The first negative `(−2,−2)` direct COPY timed out because its viewport
edge was placed at the wrong end. After a reboot, a corrected disjoint frame
proved X=−2/Y=1 and X=−2/Y=−2 on the offscreen target with zero full-frame
mismatches. The COPY consumer treated a negative zoom register word as an
unsigned large scale; positive magnitude in `CG_ZOOMX/Y`, reverse direction
bits and the scaled half-extent float anchor produced the expected reflection.
ABI 1.102 admits only those two negative shapes. The GL X/Y arm passed with
`hw-copies=1`, the 62-section `zoomneg1-20261101` gate exited 0, and full
Piglit had 2089 pass/161 skip with all 2279 outcomes identical to the prior
accepted set. See `findings/final_push/07_zoom_overlap_negative_2026-10-31.md`
and `findings/final_push/07_negative_zoom_2026-11-01.md` **[HW]**.

The state tracker gained a strict positive-zoom arm so a zoom can reach the driver as a scaled
blit at all (`mesa/src/mesa/state_tracker/st_cb_drawpixels.c`, `zoomed_blit_shape_ok()`): colour
only, both factors positive and not both 1.0, scissor disabled, integral zoomed extents, and both
rectangles fully inside their buffers — because the general path's clipping helpers are unit-zoom
arithmetic. Mesa's own driver arm additionally requires the ratio to be **exact in s12.19**:

```c
if (!wvr->cs.copy_zoom_supported ||
    rx == 0 || ry == 0 || rx > (0xfffull << 19) ||
    ry > (0xfffull << 19) ||
    (rx * (uint32_t)s->width) >> 19 != (uint32_t)d->width ||
    (rx * (uint32_t)s->width) & 0x7ffffu ||
    (ry * (uint32_t)s->height) >> 19 != (uint32_t)d->height ||
    (ry * (uint32_t)s->height) & 0x7ffffu)
	return false;
```

Measured on the first hardware run: 2x makes every source pixel an exact 2x2 block with clean
edges, and 0.5x maps destination pixel `j` to source pixel `2j+1` — both halves, corners and
out-of-rectangle guards **[HW]**. The `glwccopy` negative X/Y and overlapping 2x arms also
match GL's pixels on the Blade, including both halves of the overlapped source. In those two
arms of the prior baseline `hw-copies=0`: the state tracker used its textured-quad path, which
renders natively. The 2026-10-31 extension sends the narrow overlap exception through native
COPY; the 2026-11-01 extension sends the measured disjoint negative X/Y shape
through native COPY. Other negative zoom still awaits a native COPY route. Zoomed colour
`glDrawPixels` runs as a native textured quad; with an application texture bound the accepted
two-unit route preserves both samplers
(`findings/final_push/07_pixel_zoom_2026-10-22.md`) **[HW]**.

### 12.8.5 What still falls back to software, and why that is a decision

A `glDrawPixels` **while a texture is bound** compiles to a two-sampler fragment program: the
current texture coordinate is a projected constant and the pixel rectangle has its own varying.
The measured q=1 form is now native through the two-unit evaluator. Other unexpressible sampler
programs still divert rather than silently dropping modulation. The accepted case avoids the
software-ownership transition that the former divert caused **[HW]**.

---

## 12.9 Single-buffered contexts

A single-buffered client is the ordinary case for a window on this driver, and it is the one the
whole of [§12.5](#125-windowed-gl-the-one-glass-model) is written for: front and back are the same
glass, `glFlush`/`glFinish` triggers the loader's window-system copy, and the freshen makes that
copy carry the pixels the hardware just drew.

Three rules keep the device's mode and the client's expectations in step:

- **The mode is requested, owned and released**, never inherited by accident: Mesa asks for double
  buffering only at end of frame and only for a scanout-sized framebuffer, asks for hidden draw at
  bind for a smaller window-system drawable, and asks for plain single buffering otherwise
  (`wildcat_flush()`); the kernel reverts to the module default when the owner closes.
- **A client that never reaches end-of-frame is never double-buffered.** It would render into the
  hidden image forever and show nothing.
- **Mesa restores single buffering at context teardown** (`wildcat_cs_fini()`), so a crashed or
  exited client cannot leave the device double-buffered under the 2D path.

Do not force single buffering at context install as a fix for a readback anomaly: the historical
"a never-swapping client inherits the previous client's mode" model was overturned by measurement,
and the real mechanism was the window-system copy of
[§12.5.2](#1252-the-loaders-window-system-copy-and-the-stomp-it-caused).

The clear operation follows the mode: a **single-buffer** target uses the whitelisted 2D solid
fill, while a **double-buffer** target uses the vendor fragment-clear packet, so the hidden
physical image — not the displayed front buffer — is changed. The clear operand at the FIFO is the
vendor's packed `AABBGGRR` value; requesting RGB 12/34/56 produced the operand `ff563412` and BAR0
bytes exactly the requested colour **[HW]**.

---

## 12.10 The X server: DRI2, DRI3, Present

The DDX is `xorg-video-wildcat`. Its shipped option defaults are the production configuration, so
a bare Xorg with no `xorg.conf` comes up with GL usable:

| Option | Default | Note |
|---|---|---|
| `NoAccel` | false | |
| `DriverPixmaps` | **true** | required by DRI3 |
| `DRI3Pixmaps` | **true** | PRIME import/export |
| `DRI3Open` | **true** | hands out an authenticated primary-node fd |
| `Present` | **true** | real MSC and vblank |
| `HWCursor` | **true** | |
| `ScanoutDirect` | **true** | keeps a native fullscreen frame on the glass |
| `AccelUpload`, `AccelSolid`, `AccelCopy` | false | the measured-loss 2D engine hooks |

### 12.10.1 Handing a direct client a device fd

`wildcat_dri3_open_client()` opens a **fresh fd on the PRIMARY node** and has the server's master
fd authenticate its magic — deliberately not a render node:

```c
fd = open(wc->dri3_node, O_RDWR | O_CLOEXEC);
if (fd < 0) { ... }
if (drmGetMagic(fd, &magic) < 0 ||
    drmAuthMagic(wc->dev.fd, magic) < 0) {
	close(fd);
	wc->dri3_open_failures++;
	return BadMatch;
}
```

The reason is the uAPI: submission is `DRM_AUTH`, and DRM core refuses a render client every ioctl
that is not render-allowed — including `MODE_CREATE_DUMB`, `GETCRTC` and `GETRESOURCES`. A client
on a render fd would lose its scanout query, its command buffer object and softpipe's own back
buffer. Measured: `CREATE_DUMB` on the render node is "Permission denied", while it succeeds on an
authenticated non-master primary fd **[HW]**. A fresh fd per call is required because the DRI3
reply takes ownership of whatever the driver returns.

The render node exists for a different client: a Wayland client under a compositor that is itself
the DRM master ([§12.12](#1212-render-node-clients-and-a-compositor)). A render-node file may
allocate shmem GEM objects, bind a private target of its own, draw into it, finish, and read it
back, but it can never select, draw into, clear or read the display. A GLX client needs exactly
those screen-facing operations (the scanout query, dumb buffers, SWAP, DOUBLE_BUFFER), so it gets
an authenticated primary fd.

On the client side, the Mesa loader needed an explicit predicate for this device shape, since "no
render node" must not be read as "display-only" (`mesa/src/loader/loader.c`,
`loader_device_renders_on_primary_node()`), and the EGL DRM platform returns the display fd rather
than searching for a render-only device.

### 12.10.2 PRIME pixmap import and export

`wildcat_dri3_pixmap_from_fds()` accepts exactly one fd, depth 24 / 32 bpp, offset 0, an invalid
modifier and a stride of at least `width * 4`, then creates a shared pixmap and hands the dup'd fd
to `SetSharedPixmapBacking` (which consumes it on success and on failure alike). Export goes the
other way through `SharePixmapBacking` plus the pixmap's buffer object, returning fd, pitch and
size.

Two integration facts:

- **A non-glamor driver must install the shm-fence screen hooks itself.** Every DRI3 client follows
  its pixmap with a fence request on the same drawable, and without `miSyncShmScreenInit()` that
  request returns `BadMatch` (xorg-server `miext/sync/misyncfd.c:52`), which fails the client's
  whole colour-buffer allocation. In Xorg 21.1.24 the only caller is glamor's own sync init.
- **The DRI3 protocol is capped at 1.0**, with `get_formats`, `get_modifiers` and
  `get_drawable_modifiers` left null, because Xorg's 1.2 format mapper hard-codes depth 24 to
  canonical XRGB while a big-endian server's native pixels are BGRX.

That endianness split also required three independent client-side fixes before a DRI3 colour
buffer could be allocated at all **[HW]**:

| Break | Fix |
|---|---|
| `dri3_cpp_for_fourcc()` did not know `BGRX8888`/`BGRA8888`/`RGBX8888`/`RGBA8888`, so allocation aborted with no bytes-per-pixel | four cases added, four bytes per pixel either way (`loader_dri3_helper.c`) |
| the DRI format table had no rows for those fourccs, so the mapping lookup found nothing | four rows added, naming the **array** formats in both columns because a fourcc denotes byte order (`dri_helpers.c`) |
| the server returned `BadMatch` for the client's fence | `miSyncShmScreenInit()` in the DDX |

The format columns disagree about endianness *by design*: the DRI format macros are array formats
while the packed pipe aliases are not. On big-endian the config list also needs the byte-layout
formats (`dri_screen.c`, `dri_fill_in_modes()`), and EGL config matching has to compare
`NativeVisualID` on the DRM platform, or two layouts with identical channel sizes are treated as
duplicates and the wanted FourCC config is discarded (`egl_dri2.c`, `dri2_match_config()`).

### 12.10.3 DRI2 AIGLX

The DDX also provides DRI2 as an AIGLX provider, advertising the primary node, requiring driver
pixmaps, and implementing `CopyRegion` as an ordinary X `CopyArea` through a scratch GC with the
region as its clip. That copy is one of the three loader paths that paint a client buffer into the
window ([§12.5.2](#1252-the-loaders-window-system-copy-and-the-stomp-it-caused)).

### 12.10.4 Present: MSC, vblank queueing, flips and unflip

`wildcat_present_info` registers a real crtc lookup, `get_ust_msc`, `queue_vblank`,
`abort_vblank`, `flush`, `flip`, `unflip` and `check_flip2`, with:

```c
.capabilities = PresentCapabilityNone,
.check_flip = NULL,
```

**MSC** comes from `drmCrtcGetSequence` / `drmCrtcQueueSequence` when available, falling back to
legacy `drmWaitVBlank`. The legacy path returns a 32-bit sequence, so the DDX extends it around
wrap while the 64-bit API refreshes the authoritative high bits:

```c
if ((int64_t)sequence < (int64_t)crtc->msc_prev - 0x40000000LL)
	crtc->msc_high += 0x100000000ULL;
if ((int64_t)sequence > (int64_t)crtc->msc_prev + 0x40000000LL)
	crtc->msc_high -= 0x100000000ULL;
crtc->msc_prev = sequence;
return crtc->msc_high + sequence;
```

**Event identity is an integer, not a pointer.** DRM's legacy event ABIs return only a user-data
word, so the DDX allocates a monotonically increasing 32-bit id, keeps a list, and removes aborted
events from it — a late kernel event then cannot dereference a freed X object.

**Flip eligibility fails closed.** `check_flip2` requires DRM master and the active VT, the screen
not closing, the Present notify fd registered, the CRTC enabled, active, unrotated, at (0,0) and
exactly covering the screen, the window exactly covering the screen, a synchronous flip, and a
pixmap that is a driver buffer object of matching width, height, depth, bits per pixel and
host-order XRGB format, with no flip already pending.

**A flip is a copy.** The scanout comes from fixed IMAGE storage, so the KMS side copies the
client framebuffer into it before arming completion at the next real retrace. Measured throughput
at 1920x1080 is roughly **15–20 flips per second**, while MSC still advances at the physical
refresh **[HW]**. The price is the host-to-IMAGE transfer itself: about **790 ms per 1080p frame by
CPU store and about 48 ms by DMA image write** **[HW]**. That same transfer is what X's damage
flush pays.

`unflip` queues a page flip back to the DDX's own front buffer object and, if that fails, falls
back to re-setting the desired modes and notifying synchronously.

The kernel's atomic update completes the copy into IMAGE storage before arming the DRM event for
the following physical retrace (`wildcat_pipe_update()`), and the pipe's
`enable_vblank`/`disable_vblank` callbacks demand-arm the retrace leaf. A cursor-plane commit
pulls the unchanged primary plane into the same atomic state and, with no damage clips, would
report a full-frame update, so the update hook skips a commit whose framebuffer is unchanged and
that carried no damage — without that, every pointer move repainted the whole screen.

### 12.10.5 ScanoutDirect, and why the damage flush is the real presentation path

X's framebuffer on this driver is a **system-RAM shadow** (a dumb GEM buffer), and the scanout is
fixed VRAM, so every damage rectangle is uploaded. `wildcat_flush_damage()` copies the damage
region, subtracts the region currently claimed as hardware-owned, and submits the remainder as
`drmModeDirtyFB` clips (falling back to one clip at a time if the batched call is rejected).

That upload is the DDX's inherent cost and its main hot spot: a `perf record` of the X server
during a full-screen text scroll put **13.0%** in the kernel's scanout upload and **10.8%** in
pixman's software glyph and fill rendering **[HW]**.

`ScanoutDirect` exists because a native GL client has already drawn its frame straight into the
scanout, while the shadow copy Present just made holds only whatever software wrote. Uploading it
would wipe the engine's frame. So the flush hook claims the whole screen as hardware-owned for a
present of a window that exactly covers it:

```c
if (wc->scanout_direct &&
    wildcat_present_window_is_scanout(screen, window)) {
	wc->present_scanout_claims++;
	wildcat_exa_claim_scanout(wc, screen);
}
if (!wildcat_flush_damage(screen))
	wc->present_flush_failures++;
```

Measured on a fullscreen game **[HW]**:

| | without | with `ScanoutDirect` |
|---|---:|---:|
| presents | 232 | 8477 |
| scanout claims | — | 8446 |
| damage uploads | 244 | 47 |
| pixels uploaded | 305,406,720 | 13,464,832 |

Without it the glass showed a flat clear colour; with it, a rendered image.

Two boundaries worth stating:

- It is meaningful **only for an exactly screen-sized window at (0,0)**, because the hardware
  viewport maps normalized coordinates across the whole target and a smaller window's output does
  not stay inside it.
- It claims the scanout on *any* fullscreen present, including from a client that rendered in
  software and never touched the hardware — so a software-rendered fullscreen run under
  `ScanoutDirect` shows nothing. Turn the option off to compare against the software rasterizer.

**The claim's predicate is visibility, not size.** `wildcat_present_window_is_scanout()` admits
only a window at (0,0) of exactly the screen's size whose clip list equals the root's extent (nothing
stacked above it) and whose pixmap is the screen pixmap (not redirected by a compositing manager):

```c
return root && window->drawable.x == 0 && window->drawable.y == 0 &&
       window->drawable.width == screen->width &&
       window->drawable.height == screen->height &&
       RegionEqual(&window->clipList, &root->winSize) &&
       screen->GetWindowPixmap(window) == screen->GetScreenPixmap(screen);
```

On an occluded fullscreen probe it made 0 claims in 2 Present flushes; on an unobscured fullscreen
scene, 18 claims in 18 flushes **[HW]**.

**Exclusive ownership is enforced in the kernel.** The following pre-1.107
code illustrates mutual exclusion; registered X clients now also require the
X master's permission (§12.10.7). One file at a time owns the exclusive double
buffer, and while it does, no other file writes the display. `wc_3d_display_write_allowed_locked()`
(`drm-wildcat/wildcat_dma.c`) gates CLEAR, DRAW, COPY and ZS_WRITE:

```c
if (file->minor && file->minor->type == DRM_MINOR_RENDER)
	return wc->context3d.target_owner == file;
if (wc->context3d.target_owner) {
	if (wc->context3d.target_owner == file)
		return true;
	if (!wc->context3d.target_owner_render_node)
		return false;
}
if (wc->context3d.double_buffer_owner)
	return wc->context3d.double_buffer_owner == file;
if (wc->context3d.hidden_draw_count)
	return wc_3d_hidden_draw_has(wc, file);
return true;
```

SWAP, PRESENT_COPY and the multisample store additionally require the caller to *be* the owner, a
primary-node target bind is refused while another file owns the display or holds a hidden image,
and a hidden-image lease is refused while an exclusive owner exists. The check is necessary because
a refused claim alone protects nothing. Without it, a second GLX client on its own DRM file had its
`DOUBLE_BUFFER` request refused, yet still submitted two native draws and changed the displayed
IMAGE with two swaps **[HW]**. With it, the second client logs `EBUSY` for CLEAR and SWAP and submits
zero native batches; its COPY and its hidden-image lease are refused; and before-and-after captures
of the displayed IMAGE are byte-identical **[HW]**.

**Failures measured before ABI 1.107: X did not know about the exclusive owner.** The kernel grants exclusive
double buffering when the client asks, and Mesa asks when its framebuffer equals the scanout.
Nothing ties that grant to X's view of the window, and four failures follow from it, all measured
with `drm-wildcat/tests/probe/glwcocclude.c` **[HW]**:

- **A window stacked above a fullscreen GL window is overwritten.** A red 200×200 X window at
  (300,300) stays red in `XGetImage`, but after two native swaps the displayed IMAGE at (350,350)
  holds the GL clear colour (40,160,220). The swap selects an IMAGE that has no copy of the top
  window, and the kernel suppresses every KMS upload while the owner exists
  ([§12.5.7](#1257-what-a-windowed-frame-costs-and-what-is-still-wrong)), so X cannot repaint it.
  A window mapped after the first swap reaches the glass only until the next swap.
- **An X screenshot omits native GL content.** `XGetImage` of the GL window or of the root returns
  black at the unobscured quad pixel (50,50), while the displayed IMAGE holds (30,70,230).
- **A refused competitor is isolated but not shown.** Its software fallback paints its frame into
  X's window and root images, but the KMS upload is suppressed, so none of it reaches the glass.
- **Single buffering is not a workaround.** Without swaps the top X window survives, but the GL quad
  is black on the glass, in `XGetImage` and in `glReadPixels`, despite two reported native
  batches. The stage that loses it has not been isolated.

The control is the windowed path. The same probe with a 1023×768 window on a 1024×768 desktop takes
the hidden-image route of [§12.3.5](#1235-hidden-image-drawing-for-windowed-clients). The overlay
stays red on the glass, the quad is blue there, and `XGetImage` of both the window and the root
returns blue **[HW]**. A correct fullscreen design therefore needs three things from X:

1. Grant exclusivity to a specific DRM file only after checking the window's real clip and pixmap.
2. Revoke the grant before an overlay is drawn, and fall back to the hidden-image path while the
   window is obscured or redirected.
3. Keep the last displayed GL frame available to screenshots and to the root shadow.

ABI 1.107 implements all three (§12.10.7). The failures above
are the retained before-change witnesses, not its current focused results.

### 12.10.6 Present request alignment on strict-alignment hosts

The Present extension has one server-side portability requirement that is independent of the
DDX. X requests are measured in four-byte units and consecutive requests can therefore start at
an address that is 4 modulo 8. `xPresentPixmapReq` and `xPresentNotifyMSCReq` nevertheless contain
native `CARD64` members. Casting the request buffer to either wire struct and dereferencing those
members directly asks the C compiler for an eight-byte-aligned load that the wire buffer does not
promise.

This was observed on the reference SPARC64 machine with stock Xorg 21.1.24 **[HW]**. A fullscreen
game survived one desktop-to-game-to-desktop cycle, then Xorg took `SIGBUS` while decoding the
next `PresentPixmap`. Gdb recorded the request at `0x100008bf68c` (4 modulo 8) and the faulting
instruction at Xorg text offset `0xf86c0`:

```asm
ld  [ %i4 + 0x28 ], %g2       /* options: aligned to four */
ldx [ %i4 + 0x38 ], %g3       /* divisor: requires eight, SIGBUS */
```

The instruction maps to `proc_present_pixmap()`'s first comparison of `stuff->divisor`, before
`present_pixmap()` calls the DDX. The mode transition changed the preceding request stream and
made the alignment repeatable; neither the KMS resize nor a Wildcat Present callback caused the
fault.

The server fix in `xorg-server-21.1.24/present/present_request.c` copies `target_msc`, `divisor`
and `remainder` from `client->requestBuffer + offsetof(...)` into aligned local `CARD64` values
before examining or passing them. Its byte-swapped dispatchers use the same unaligned-safe load,
swap the local value, and copy it back. `wildcat-present-request-alignment` sends alternating
four-byte `NoOperation` requests before both Present request forms, placing each form at both
possible eight-byte alignments in one input batch.

---

### 12.10.7 X11 permission and snapshot presentation, ABI 1.107

**Accepted 2026-11-03**, `h10x11final-20261103`: all 73 gate arms pass;
full Piglit retains all 376 parent/1881 subtest names and outcomes, 2064 pass /
164 skip, with no kernel warning or wedge. Implementation and detailed evidence:
`findings/phase7_dri/x11_permissions_and_snapshots_2026-11-03.md`.

**Authority follows the X master.** Before DRI3 hands a primary-node fd to a
client, the DDX registers that exact fd through `DRM_WILDCAT_X11` (command
`0x17`). Registration resolves only the master's own fd table, checks the same
device, and returns a monotonic cookie. REGISTER, GRANT and REVOKE require the
current master; QUERY exposes the calling client's state or lets its master
identify that client's imported snapshot. A foreign/stale cookie grants no
access. Master loss revokes registrations, and closing either endpoint removes
the live relationship. The old renderer remains subject to the X policy after
master loss. There is no PID lookup, userspace physical address or MMIO access.

The DDX grants exclusive permission only for a viewable window at (0,0) with
exact screen dimensions, a full real root clip, and the unredirected screen
pixmap. ClipNotify, destruction, redirection and obscuring X writes revoke
before painting. Revocation settles buffering and retires native MSAA. Mesa
queries at frame/framebuffer boundaries and returns to hidden rendering when
permission is lost. Existing explicit-target and single-owner restrictions
remain. An unused grant survives the window's initial background paint.

**Window frames stay on the engine.** Mesa associates the shared GEM with a
snapshot; hidden rendering is copied into that texture. Once the DDX imports
it, normal presentation skips the per-frame host readback. DDX CopyArea
intercepts before EXA's pinned-root fallback, retains `miDoCopy` bounds, clip
and exposures, and submits textured triangles at the actual window position.
`DRM_WILDCAT_SUBMIT_X11_FRONT` is a master-only typed DRAW into kernel-selected
IMAGE0. Ordinary state/texture validation still applies; it refuses an active
exclusive owner, MSAA, or a conflicting primary explicit target. An imported
snapshot grants read/sample access; uploads and frees remain owner-only.

For a granted fullscreen client the physical IMAGE already contains the frame.
The association identifies its producer so the DDX claims the corresponding
Present damage instead of uploading stale shmem. Associated native buffers use
Present's clipped copy path: a shmem flip would redirect the window and revoke
its real-clip grant. Native MSAA associates the single-sample resolve
destination for 4, 8 and 16 samples, rather than the private multisample resource.

**X reads and writes remain coherent.** `native_valid` records stale shadow
pixels; transient `hardware_valid` suppresses the upload of a specific native
frame. GetImage/GetSpans and actual X source reads materialize native pixels.
X writers, PaintWindow, CopyWindow and clip changes materialize before using
the shadow. Materialization also clears transient claims so a late overlay
cannot be suppressed. This preserves the last frame across screenshots and
moves without adding a readback to every GL frame.

Register state is shared: DDX composition and Mesa's shared-X batches each
claim sampler, texgen, polygon offset, stipple, logic-operation and lighting
defaults. Otherwise a prior client's persistent state can corrupt a later
client's frame. The twelve-client repaint witness exposed this during development.

The new witnesses cover sixteen permission/lifetime checks, five actual-IMAGE
occlusion modes with matching X captures, two-position native/software pixels,
moves without GL repaint, twelve independent clients and eleven survivor
repaints, plus 8x/16x swaps and native/software/native frames. Twelve real
simultaneous glxgears also produced 1872 engine compositions with clean close.
The complete gate and full Piglit preserve every prior outcome; final logs,
source/runtime hashes and comparisons are in
`findings/final_push/10_acceptance_2026-11-03.md`.

---

## 12.11 Pbuffers and framebuffer objects

An FBO and a GLX 1.3 pbuffer are classified identically, and both render through the geometry
engine into the file-owned kernel offscreen target of
[§12.2.5](#1225-the-offscreen-target). Mesa admits a framebuffer only when **all** of these hold
(`wildcat_vbuf_offscreen_eligible()`):

- the native path is on and the kernel advertises `DRM_WILDCAT_FEATURE_OFFSCREEN_TARGET`;
- exactly one colour attachment, level 0, one layer, single-sample, format equal to the resource's;
- the format is one of `R8G8B8A8`, `R8G8B8X8`, `B8G8R8A8`, `B8G8R8X8`, `A8R8G8B8`, `X8R8G8B8`;
- no `PIPE_BIND_DISPLAY_TARGET`, `PIPE_BIND_SCANOUT` or `PIPE_BIND_SHARED`;
- on a primary node, dimensions no larger than the scanout. A render node has no scanout to
  compare with; the kernel's target planner refuses what does not fit, and the frame then
  falls back to software.

A depth/stencil attachment is admitted. The display uses the depth and stencil planes set by
the mode-set. An explicit target's depth and stencil follow its tiled allocation **[HW]**.
Two render-node files retained distinct values through native draws, clears, readbacks, and
`ZS_WRITE` after a lab build gave them separate backing. ABI 1.118 allocates separate extents for
render-node clients that opt in to shared bindings. The `glwcoffdepth` probe covers
mixed rendering and 200 leave-and-rebind transitions. `zs_readback_explicit=0` and
`WILDCAT_OFFSCREEN_DEPTH=0` disable the corresponding kernel and Mesa paths for diagnosis.
[Two-target hardware probe](../findings/phase7_dri/bqs_wayland_egl_driver_handoff_2026-09-17.md#two-windowed-opengl-clients-on-the-xvr-1200-2026-11-29).

Excluding `SHARED` is material: an EGL/GBM window was observed with bind `0x10000a` and was being
redirected into the private target, which broke its swap; excluding presentation and shared
resources restores its ordinary two-image path **[HW]**.

**Lifetime.** A newly bound offscreen attachment starts *software-authoritative*; a complete
native clear is the only operation that can establish its whole contents in the kernel target
without needing its previous pixels. Before changing away from one, the driver stages it:
flush, finish, read the complete colour target back in one ioctl, and mark the ordinary Gallium
resource authoritative, so a later sample takes the proved texture upload path rather than
assuming the framebuffer tile layout is sampler-compatible
(`wildcat_vbuf_stage_offscreen_color()`). The outgoing resource's resident texture view is
invalidated so a stale allocation cannot false-hit.

**End of frame on an FBO or pbuffer is `SUBMIT_FINISH`, never `SUBMIT_SWAP`**: a pbuffer is never
presented, and an explicit target has no front/back pair:

```c
if (wvr->cs.offscreen_target) {
	(void)wildcat_cs_finish(&wvr->cs);
} else {
	wildcat_cs_swap(&wvr->cs);
```

**Ownership is visible to applications.** A second DRM file receives `EBUSY` while another holds
the target, which `drm-wildcat/tests/probe/glxnativepbuffer.c` asserts directly for a real
256x128 direct GLX 1.3 pbuffer.

Outside the shipped path and still in software: direct tiled render-to-sample, multiple render
targets, mip or layer render targets, DRI3 pixmap targets and texture-from-pixmap.

The native multisample window store is acquired through this same double-buffer machinery — the
resolver must target a hidden image from the first draw, so double buffering and the store are
acquired together before the private four-sample attachment is exposed to the state tracker — but
multisampling itself belongs to [§10](10-fragment-pipeline.md).

---

## 12.12 Render-node clients and a compositor

A Wayland client has no X server between it and the kernel. It opens the **render node**, renders
into window-system buffers it allocated itself, and hands each finished buffer to a compositor,
which is the DRM master and owns the display. On this hardware the client cannot render into its
own buffer, because the engine draws only into VRAM and the buffer is system RAM
([§12.1](#121-the-presentation-model-in-one-page)). It renders into an extent of the private
VRAM arena ([§12.2.6](#1226-two-live-destinations-per-file-target-selection)). Each concurrent
producer gets its own extent. Presentation moves its completed frame to the compositor.
The reference stack has three answers, from the most general to the fastest:

| Path | What moves the pixels | When it is used |
|---|---|---|
| Stage | the producer reads its target back into the window-system buffer at end of frame; the compositor uploads that buffer as a texture | always available; the fallback for everything else |
| Copy | the engine copies the producer's target into a texture the compositor samples (`SNAPSHOT`, or `TEXCOPY`) | windowed clients |
| Lease | the producer draws straight into the hidden display image and the compositor selects it at vertical blank (`PRESENT_COPY` once, then `SCANOUT_LEASE`) | a fullscreen client whose buffer exactly matches the mode |

Measured with a 1024x768 Quake III timedemo under the reference compositor (B.QS) at 75 Hz
**[HW]**. Composing the client's frame as a texture ran at 23.8 fps. One engine copy per frame into
the hidden image ran at 23.3 fps, because each copy waits for the rasterizer to go idle, so the copy
alone saved nothing. Both reached 27.1 fps once target switches queued behind the held fill
(`target_switch_queued=1`, the default). The lease reached **39.6 fps**, level with the 39.0 fps of
the same game under X. A 1280x720 window measured 26.1 fps through engine copies against 10.1 fps staged
([§11.14.6](11-textures.md#11146-the-engine-copy-into-a-texture-and-its-width-limit)) **[HW]**.

### 12.12.1 What a render node may do

The access flags in `wildcat_ioctls[]` (`drm-wildcat/wildcat_main.c`) sort the ioctls into four
groups. DRM core does not apply `DRM_AUTH` to a render-node file, so `DRM_AUTH | DRM_RENDER_ALLOW`
means "an authenticated primary file, or any render-node file":

| Who | ioctls |
|---|---|
| any file, including an unauthenticated render node (`DRM_RENDER_ALLOW`) | `GET_INFO`, `GEM_CREATE`, `GEM_MMAP_OFFSET` |
| authenticated primary or render node (`DRM_AUTH \| DRM_RENDER_ALLOW`) | `SUBMIT`, `WAIT`, `CLEAR`, `TEXTURE`, `READBACK`, `ZS_WRITE`, `RENDER_TARGET`, `TEXCOPY`, `SNAPSHOT` |
| authenticated primary only (`DRM_AUTH`) | `TARGET`, `COPY`, `MSAA`, `ACCUM` |
| DRM master only (`DRM_MASTER`) | `2D`, `2D_UPLOAD`, `FB_TRANSFER`, `PRESENT_COPY`, `SCANOUT_LEASE` |

Inside the shared group the kernel narrows what a render node gets:

- **`SUBMIT` accepts only `DRAW`, `FINISH` and `FRAME`.** `SWAP` can present, `DOUBLE_BUFFER`
  changes device-global scanout buffering, and `SUBMIT_CLEAR` falls through to the 2D engine,
  which has no ownership gate and would clear the whole screen. All three return `-EACCES`. A render
  client clears through the `CLEAR` ioctl, which is gated. `FRAME` is the reverse: it is refused to
  anything that is *not* a render node.
- **Its only destination is a target it bound itself.** The first arm of
  `wc_3d_display_write_allowed_locked()`
  ([§12.10.5](#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path)) gives a
  render node nothing else to write, and a DRAW's sampler addresses resolve only through the
  caller's own texture allocations.
- **`READBACK` reads only that target.** The shared target is the screen, and handing it to an
  unauthenticated client would be screen capture: `-EACCES`.

### 12.12.2 Buffers and targets

**`GEM_CREATE`** (`0x0d`) allocates an ordinary shmem GEM object owned by the calling file. Its
size is rounded up to a page and capped at `DRM_WILDCAT_RENDER_GEM_MAX_BYTES` (64 MiB).
**`GEM_MMAP_OFFSET`** (`0x0e`) returns the fake offset for a CPU `mmap`, and the DRM PRIME ioctls
export and import the object as a dma-buf. The object is system memory, never VRAM, and the engine
never reads or writes it. A render node needs this ioctl because it cannot call `CREATE_DUMB`, which
is a KMS ioctl. Mesa uses these objects both for its window-system buffers
(`mesa/src/gallium/winsys/wildcat/drm/wildcat_gem_sw_winsys.c`) and for its command buffer: without
one, a render client had no command buffer, so not one DRAW reached the kernel while the CLEAR
ioctl, which needs none, kept working **[HW]**.

**`RENDER_TARGET`** (`0x0f`) manages logical colour targets:

```c
#define DRM_WILDCAT_RENDER_TARGET_CREATE	1	/* width, height -> cookie */
#define DRM_WILDCAT_RENDER_TARGET_BIND		2
#define DRM_WILDCAT_RENDER_TARGET_UNBIND	3
#define DRM_WILDCAT_RENDER_TARGET_DESTROY	4
#define DRM_WILDCAT_RENDER_TARGET_ATTACH_GEM	5	/* name the target by a GEM object */
```

A cookie is scoped to its file. Foreign operations get `-EACCES` and destroyed cookies get `-ENOENT`.
Destroying a bound object returns `-EBUSY`. Unbind and file close retire queued work before
the extent can be reused. ABI 1.118 lets render-node callers pass
`DRM_WILDCAT_RENDER_TARGET_SHARED` at BIND. These clients receive independent extents and must
re-emit persistent GPU state when a batch may follow another client. Unflagged render-node BIND
retains the one-file contract for older Mesa. A failed replacement preserves the current binding.
A mode-set replans live extents and unbinds any that no longer fit, leaving their cookies valid
for Mesa to rebind. New or relocated backing is cleared before the first use.

**`ATTACH_GEM`** names the bound target by a GEM object — in practice the window-system buffer the
client is about to hand the compositor. What is shared is a reference, not pixels: the object's own
pages stay whatever the producer last staged into them. A process that imports the buffer's
dma-buf can then ask for an engine copy out of the target the object names.

### 12.12.3 The end of a frame: `FRAME` and the completed-frame token

A render node ends a frame with `SUBMIT` op `DRM_WILDCAT_SUBMIT_FRAME` (6), not with SWAP and not
with plain FINISH. FRAME is a render-finished drain, like FINISH, which also sets the bound target's
**completed-frame token** (`struct wc_render_target`, `frame_ready`). The next write to the target,
or a change of its attached object, consumes the token. The client's window-system buffers rotate
through its bound target's extent. The token tells the consumer that the extent still holds the
frame of the object it was handed. TEXCOPY and PRESENT_COPY read the live target only while the
token is set and the attached object is the one the consumer names.
Otherwise they refuse, and the consumer samples the staged buffer instead.

FINISH remains the generic synchronisation primitive (resource uploads, and the end of a frame on an
FBO or pbuffer); only FRAME means "this window-system buffer is complete". Mesa sends FRAME from
`wildcat_cs_swap()` for a render-node window-system buffer. A render-node buffer that took the
generic FBO branch and sent FINISH left a lease in its drawing state forever, so every PRESENT
answered "not ready" **[HW]**.

### 12.12.4 Windowed clients: snapshots and copies

A windowed client's frame reaches the compositor through a **snapshot texture**
(`DRM_IOCTL_WILDCAT_SNAPSHOT`, `0x13`). The producer allocates a texture of its own and attaches it
to its window-system buffer (`ATTACH`), and at each end of frame has the engine copy its target into
it (`COPY`) — a ring job, ordered behind the frame's draws. The compositor, holding the buffer's
dma-buf, asks `BIND` for the texture and samples it in place. Possession of the buffer is the grant,
exactly as for a dma-buf. Two rules make it safe:

- **A snapshot is handed out only while it holds the buffer's frame.** A successful COPY (or a
  texture upload after the ATTACH) sets that; re-attaching, `INVALIDATE` and a failed COPY clear it.
  BIND refuses with `-ENODATA` until it holds a frame. It deliberately does not use `-EAGAIN`,
  because libdrm's `drmIoctl()` retries that for ever.
- **The producer keeps staging until a consumer has bound.** COPY reports in `grants` how many other
  files may sample the snapshot. Mesa skips the readback into the buffer's memory only when that
  count is non-zero (`wildcat_vbuf_present_snapshot()`), so a compositor that maps buffers instead
  is never shown missing pixels.

`TEXCOPY` (`0x10`) is the consumer-side alternative: the compositor names the producer's target by
the imported buffer and has the engine copy a rectangle into one of its own textures. It works only
between the producer's FRAME and its next write. A consumer that loses that race gets `-EBUSY` and
samples the staged buffer, so the producer must keep staging while TEXCOPY is its only fast path.
Both copies share the engine-copy rules and the 2048-texel width limit of
[§11.14.6](11-textures.md#11146-the-engine-copy-into-a-texture-and-its-width-limit). A texture over
the limit returns `-E2BIG`, which the consumer treats like `-EBUSY`.

A buffer that is not a render target at all — `-ENOENT`, plain memory, such as an X pixmap bound
with `GLX_EXT_texture_from_pixmap` — is filled on the CPU, and an X compositor re-binds its
whole-screen pixmap every frame. Once such a buffer is re-bound as the same resource, Mesa keeps a
copy of the source rows of its last fill, and each later fill compares every row with it byte for
byte, then converts and uploads only each band of differing rows, as the rectangle its differing
columns span (`wildcat_vbuf_tex_refill_changed()`). The comparison is exact on purpose: a row kept
by mistake would stay wrong on screen until it changed again. A band that reaches the last row or
column also reloads the power-of-two padding that replicates it ([§11.4](11-textures.md)). With
xfwm4's GLX compositor at 1920×1080, this took the texture path from 72 ms to 35 ms a frame and the
swap from 37 ms to 6 ms, since a 16 MiB upload no longer precedes it; a dragged window moves at
13–15 positions per second instead of 9 **[HW]**. `glwctfp` is the pixel oracle for the path.

ABI **1.114** additionally supports bounded partial captures and serial/region
preservation. Existing `COPY`/`BIND` users remain compatible; the full snapshot
still contains the complete drawable. The current producer/consumer protocol,
validity rules and accepted measurements are in [§12.15](#1215-partial-presentation-and-buffer-validity-abi-1114).

### 12.12.5 The scanout lease: a producer draws straight into the hidden image

For a fullscreen client whose buffer exactly matches the mode, any copy is avoidable: the producer
can draw into the hidden physical IMAGE and the compositor can select it. Both ioctls are master-only
and are advertised (feature bits 47 and 48) only while the module parameter `present_copy` is
non-zero; it defaults to **1** since handoff 10, as explicitly chosen by
Bogdan. B.QS likewise enables direct presentation when `BQS_DIRECT_PRESENT`
is unset; setting it to `0` disables it. The protocol has four steps.

1. **Bootstrap with one copy.** `PRESENT_COPY` (`0x11`) copies the producer's completed frame — the
   currently bound target, named by its attached object, with the token set — into the hidden
   image. The source, the target and the display must all be exactly `width` x `height`; the call
   carries no addresses, offsets or scale. It is synchronous and does not swap: the compositor, which
   must own the exclusive double buffer, then swaps in the ordinary way.
2. **Acquire.** `SCANOUT_LEASE` (`0x12`) op `ACQUIRE`, with the same object. The kernel requires the
   target to be the sole bound render-node target with its token set, the caller to own the double
   buffer, no multisample or accumulation owner, and an XRGB8888 extent equal to the live mode. It
   then clears the hidden image to black before the producer may draw into it, so the producer cannot
   read pixels the desktop left behind. From then on the producer's draws land in the hidden IMAGE.
3. **Present.** The producer ends each frame with FRAME, which marks its image ready. The compositor
   calls op `PRESENT` with the object it was handed; the kernel selects that image at vertical blank
   through the ordinary swap ([§12.4.3](#1243-the-held-fill-and-the-vertical-retrace-release-the-default-arm))
   and returns the swap sequence. Between FRAME and PRESENT the producer's next draw blocks, and once
   PRESENT has consumed the frame, the next frame's commands queue behind the held display-select
   packet, so the scanned image is never overwritten.
4. **Revoke.** Op `REVOKE` is idempotent. Given the object of a ready frame, it selects that frame
   before dropping the lease, and it keeps the image associated with the object long enough for a
   TEXCOPY to carry it into the compositor's first composed frame. A mode-set, either file's close,
   loss of DRM master, and the owner's double-buffer disable all revoke automatically.

`PRESENT` and the `PRESENT_COPY` bootstrap return `-ENODATA` while the producer has not reached its
FRAME, and `-ESTALE` when the ready frame belongs to a newer buffer than the one named. Both are
transient: keep the current scanout, withhold the client's frame callback, and retry from the event
loop. They deliberately avoid `-EAGAIN`, as `SNAPSHOT` does: libdrm's `drmIoctl()` retries `EAGAIN`
internally, and a compositor caught in that loop spun at about 9,000 ioctls per second and stopped
dispatching Wayland **[HW]**. On sparc64 `ENODATA` is errno 111, not the generic 61. The reference
compositor issues both with a plain `ioctl()` that retries `EINTR` only
(`B.QS/platform/backend/KmsBackend.cpp`, `wildcatIoctl()`).

---

## 12.13 Instruments for this chapter

| Instrument | What it answers |
|---|---|
| `/sys/kernel/debug/dri/0/wildcat_state` | `double_buffered`, `display_image`, `draw_image`, `drawn_images`, `double_buf_owner`, `hidden_draw_files`, `img0_offset`/`img1_offset`, `swap_count`, per-image draw and swap counts, `swap_skipped`, `target_keep_buf` (binds that kept the buffering), `front_switches` (and whether GL_FRONT is programmed), async hold statistics, hold waiters, interrupt-service timing, vblank hits/misses. **The only account of which image is displayed** — no register reports it |
| `drm-wildcat/tests/probe/wcfbgrab.c` | reads either IMAGE plane straight out of BAR0 as a PPM: the only trustworthy view of what is in each buffer |
| `drm-wildcat/tests/wcswapmisr.c` | is the display switch atomic? Two solid colours, continuous swaps, and the frame-signature register sampled from debugfs: exactly two signatures pass, a third is a mixed frame |
| `drm-wildcat/tests/wcreadback.c` | the readback ioctl with no GL involved: two clear colours plus a BAR0 cross-check, which proves byte order and addressing independently |
| `drm-wildcat/tests/eglgbmswap.c` | a real EGL/GBM double-buffered swap, with BAR0 snapshots proving which physical IMAGE each frame changed |
| `drm-wildcat/tests/wcvblank.c` | DRM vblank waits and legacy page flips |
| `drm-wildcat/tests/glwcpace.c` | the frame-period histogram in vblank units, plus a fill-rate mode |
| `drm-wildcat/tests/probe/glnativewindow.c` | pixel-exact windowed placement, with a deliberately odd non-power-of-two window size |
| `drm-wildcat/tests/probe/glwcwindow.c` | the windowed-read failure shape at (0,0) and (200,300), clear-only and clear-plus-quad phases, **per-run unique colours** so a one-behind read cannot false-pass |
| `drm-wildcat/tests/wcx11policy.c` | sixteen master/client registration, grant, revoke, master-loss, front-write and stale-cookie checks without raw BAR access |
| `drm-wildcat/tests/probe/glwcwindows.c` | twelve independent DRM clients, exact X/GL colors, eleven survivor repaints, engine composition count and membership cleanup |
| `drm-wildcat/tests/probe/glwcpresent.c` | 8x/16x swapped X colors and exact MSCTRL/owner state; six native/software/native frames with four native draws and two software pushbacks |
| `drm-wildcat/tests/probe/glwcocclude.c`, `run_glwcocclude.sh` | fullscreen occlusion, late-mapped overlay, X-capture and competing-owner witnesses, plus a passing 1023×768 hidden-image control and a single-buffered control; compare X pixels with the actually displayed IMAGE |
| `drm-wildcat/tests/probe/glwccopy.c` | `glCopyPixels` arms (`disjoint`, `up`, `right`, `edge`, `zoom2`, `zoomhalf`, opt-in `xor`) plus a full-frame scan; the driver's hardware-copy counter distinguishes the engine frame from a lucky CPU blit |
| `drm-wildcat/tests/glnativefbo.c` | FBO render, stage, sample — and that end-of-frame on an FBO uses finish, not swap |
| `findings/phase7_dri/fbo_return_shadow_repro.c` | a scanout-sized window read, diverted, presented and read through X after an FBO excursion, hidden-image (`read`) and exclusive (`swapread`, either swap parity) |
| `findings/phase7_dri/fullscreen_dbswitch_repro.c` | clears and partial draws switching between GL_FRONT and GL_BACK of a scanout-sized window, hidden-image and exclusive (`swaps=1`, `swaps=2`) |
| `findings/phase7_dri/fullscreen_front_glass_repro.c` | front and back drawn differently on an exclusive window, then held still for a BAR0 grab of the displayed image |
| `drm-wildcat/tests/probe/glxnativepbuffer.c` | a real GLX 1.3 pbuffer through the offscreen target, including the second-file `EBUSY` |
| `drm-wildcat/tests/probe/wcscanoutbo.c` | whether a client can look up the scanout buffer object. **Must be run with privileges dropped**: as root the answer is the opposite one |
| `drm-wildcat/tests/wcrendernode.c`, `wcrendersubmit.c`, `wcrendertarget.c` | the render-node boundary: what an unauthenticated render fd may allocate, bind and submit, and every refusal of [§12.12.1](#12121-what-a-render-node-may-do) |
| `drm-wildcat/tests/wctexcopy.c` | two render nodes, no primary: one file's target copied by the engine into another file's texture |
| `drm-wildcat/tests/wcpresentcopy.c` | `PRESENT_COPY` into both hidden images with the handle and lifetime refusals; `WC_PRESENT_FRAMES=100` repeats the ordering checks. Takes DRM master, so X and the compositor must be down |
| `drm-wildcat/tests/wcwaylandgl.c`, `probe/run_wcwaylandgl.sh` | the smallest accelerated Wayland GL client: one 32-bit colour buffer, no depth, no stencil |
| `drm-wildcat/tests/probe/run_bqs_games.sh`, `run_bqs_windowed.sh` | Quake III and Quake II under the reference compositor, fullscreen through the lease (its counters are part of the pass criterion) and windowed through snapshots and copies |

Two measurement lessons:

- **Grabbing the wrong plane looks exactly like missing content.** The back buffer is legitimately
  half-drawn at any instant, so any double-buffering measurement must read the driver's
  bookkeeping to know which plane is which.
- **A green suite is necessary and never sufficient.** A windowed-alpha rule passed every pixel
  arm and regressed 72 conformance tests, because no arm read windowed destination alpha; only a
  per-test diff against a known-good result set saw it **[HW]**.

---

## 12.14 Open questions and unverified items

**Hardware questions (status):**

1. **The swap packet's bank-`0x64` prefix: uniform-frame A/B passed, broader necessity open.** `0x64000002` writes
   `CG_DSKTPCLPCTRL` = 0 ahead of the display-select fill. It is transcribed from Solaris
   `ogl_ifb_swap_buffers`, and the proving run submitted both frames together
   ([§12.3.2](#1232-selecting-the-displayed-image-a-control-plane-fill-not-a-register-write)).
   Ten interleaved pairs with and without the seven-word prefix all passed, with the same two
   signatures. The subsequent prefix-off trial wedged after accumulation during X teardown;
   a prefix-on control reproduced it. Restoring display-target state before
   the teardown FILL fixed the focused case; prefix necessity after arbitrary
   prior state remains open, so the vendor prefix is retained by default. See §12.3.2 and
   `findings/final_push/10_presentation_hardware_2026-11-03.md`.
2. **Measured 2026-10-22: native copy overlap directions `0x2` and `0x7`.** A direct
   `DRM_IOCTL_WILDCAT_COPY` probe found and corrected the reverse-walk float anchors. All four
   overlap directions, including odd extents, now match a CPU snapshot model over the entire
   offscreen target ([§12.8.3](#1283-glcopypixels-the-native-in-framebuffer-copy)).
3. **Measured 2026-10-22: copy on an offscreen target.** The same direct probe's disjoint
   offscreen copy matched all 256×256 expected pixels; the explicit source and destination
   base words run on silicon (`findings/final_push/07_pixel_paths_hardware_2026-10-22.log`).
4. **The private reservation's in-tile layout.** It is inferred from identical target generation
   plus a working engine readback ([§12.2.5](#1225-the-offscreen-target)). The proposed descriptor
   alias was tested on 2026-11-03 and does **not** reach private backing: moving the CPU window
   retained IMAGE1's storage, proved by a restored one-word control. Direct private tiling remains
   unverified; the method proposed by the earlier handoff cannot settle it.
5. **Measured 2026-10-22: engine readback throughput.** Five ordered ioctl reads after warmup,
   into host memory from an offscreen target: colour 64 KiB in 0.55 ms, 1 MiB in 7.19 ms,
   3 MiB in 23.16 ms; depth 64 KiB in 0.54 ms, 1 MiB in 7.51 ms, 3 MiB in 23.19 ms. The
   large transfers delivered about 129–139 MiB/s, including ioctl overhead. A full 1080p
   colour frame would cost roughly 60 ms at that rate, an inference rather than a measurement.
   This confirms the value of a cheaper windowed path
   ([§12.5.7](#1257-what-a-windowed-frame-costs-and-what-is-still-wrong),
   `findings/final_push/07_pixel_paths_hardware_2026-10-22.log`).
6. **A rejected draw left over from mode transitions.** With the bounded re-query
   ([§12.2.4](#1224-placing-a-gl-framebuffer-inside-the-target)) in place, a Quake II run that
   restored the desktop mode still logged `SUBMIT/DRAW failed: Invalid argument`. Neither the
   moment nor the rejected entry was captured.
   A 2026-11-03 native Quake II run completed six in-process window/fullscreen transitions and
   a clean exit without a rejected draw or kernel message. The leftover EINVAL did not reproduce;
   no original cause or exact entry is assigned. It is distinct from the recorded tenth ring
   wedge, which timed out in target selection and then returned EIO. The rejected-entry
   instrumentation remains for a recurrence (`findings/final_push/10_presentation_hardware_2026-11-03.md`).

**Closed in handoff 10:** X-aware exclusivity, windowed GPU composition,
the eight-client limit and opt-in presentation defaults. The accepted behavior
and witnesses are in §12.10.7 and `10_acceptance_2026-11-03.md`.

**What the stack lacks** — each is a design gap, not a missing hardware fact:

- **Multisampling beside a render client.** The multisample planner refuses while any explicit
  target is bound, although the two allocations do not overlap
  ([§12.2.6](#1226-two-live-destinations-per-file-target-selection)).
- **Negative pixel zoom beyond the measured X=−2/Y=1 and X=−2/Y=−2 disjoint copies, and scaled overlap beyond the measured 2× rightward copy** ([§12.8.4](#1284-pixel-zoom)).
- **A front-buffer draw under `WILDCAT_NATIVE=0` on an exclusive-sized window.** The software
  path reads the front correctly, but an unobscured fullscreen window keeps showing its last
  swapped frame: the front-buffer copy does not reach the glass at `glFinish`
  (`findings/phase7_dri/fullscreen_front_glass_repro.c swaps=1` **[HW]**). The native path draws
  the front into the displayed image ([§12.3.9](#1239-gl_front-of-the-exclusive-window-is-the-displayed-image)).
- **A window swapped while an FBO is still bound.** End of frame with an explicit target bound is
  the render-finished boundary only, so the window's back is not presented by that swap; the next
  window bind keeps the buffering ([§12.3.8](#1238-an-explicit-target-bind-keeps-the-display-buffering)).

**Not possible on this hardware:** zero-copy scanout of a client's buffer. The display scans fixed
IMAGE storage and a client buffer lives in system RAM, so a page flip is always a copy
([§12.10.4](#12104-present-msc-vblank-queueing-flips-and-unflip)); the lease is the zero-copy
equivalent, with the client drawing into the IMAGE itself.

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| how the vendor uses colour-mode bit 24 (RHEL3 sets it from a per-drawable flag; Solaris never does) | drive it from the kernel's own `draw_image`; the bit's effect is measured ([§12.3.3](#1233-selecting-the-drawn-image-colour-mode-bit-24)) |
| whether the render-finished drain means the display has scanned the result | nothing depends on it: the display select is a later command, released inside vertical blanking ([§12.4.3](#1243-the-held-fill-and-the-vertical-retrace-release-the-default-arm)) |
| how the vendor arbitrates a read-blocked engine against 2D traffic in a fully queued swap | use the default drain-then-hold swap; the queued arms stay off ([§12.4.4](#1244-the-synchronous-poll-arm-and-the-queued-arm-that-is-off)) |
| whether the vendor's in-stream vblank wait could replace the interrupt-released hold | measured: Wait `0x1c` lands the fill in blanking but replaces no render finish and leaves the Cougar unreadable; keep the hold ([§12.4.5](#1245-the-vendors-alternative-an-in-stream-vblank-wait)) |
| whether the XVR-1200 sets the flag that makes `ICDDmaReadPixels` split an odd-width read into `(width-1)` + 1 | read odd widths in one piece; no odd-width artefact has been seen |
| whether the copy frame's two IEEE destination words are pixel centres or corners | the copy is pixel-exact with the vendor's values, including single-pixel edge columns ([§12.8.3](#1283-glcopypixels-the-native-in-framebuffer-copy)) |
| which of the two window-system copies at a swap lands first in X | both carry correct bytes once the freshen runs ([§12.5.3](#1253-freshen-before-every-window-system-copy)), so the order is not observable |


## 12.15 Partial presentation and buffer validity, ABI 1.114

**Accepted `p7present-20261114`, 2026-11-14.** DRM `1b95a71`, Mesa
`e4bd2b6fa16`, DDX `324f3ae`. The complete evidence and limits are in
[the P7 findings](../findings/final_push/p7_presentation_2026-11-14/README.md).
This is internal snapshot and destination preservation. It advertises no WIN
hint, buffer-age extension or EGL preserved-buffer behavior.

A capture extent, a changed-pixel bound and an X clip have different meanings.
The original snapshot width/height bound the captured source; they do not say
what changed since the last frame. Mesa now records a conservative bounding
box of native color writes. Validated draws contribute their clipped scissor;
clears, pixel copies, restores and unproved ownership use full damage. Boxes
coalesce into one bounded box, promoted to full at 75% coverage. The X server
continues supplying its own current composite clip through miDoCopy.

The fixed-size snapshot request gains two operations:

| Operation | Producer/consumer contract |
|---|---|
| `COPY_DAMAGE` (5) | Logical extent in width/height, expected previous serial in tex_address, one top-origin x/y/width/height box in reserved[]. Returns the new serial and actual copied box. Unknown/stale state takes a full copy. |
| `BIND_DAMAGE` (6) | Same imported-GEM sampling grant as BIND, plus the current serial, preceding serial and last nonempty delta. The consumer needs its own matching destination proof before using the delta. |

All old operations retain their old zero-field requirements and behavior. A
consumer using ordinary BIND, including the unchanged B.QS binary, still samples
a complete correct snapshot. New producers negotiate ABI minor >=114 and fall
back to the legacy operation on older kernels. No raw framebuffer address or
extra write permission is granted by damage information.

**Snapshot validity.** Each snapshot stores its captured logical extent, source
IMAGE/private reservation, target generation, producer generation and serial.
The kernel tracks producer changes separately for IMAGE0, IMAGE1 and the private
reservation; X's IMAGE0 composition does not invalidate an unchanged hidden
IMAGE1 source. A partial capture requires all identities and generations to
match. New/replaced backing, extent change, invalidation, failed copy, or stale
serial forces full initialization. Device serials do not alias after texture
reuse; saturation disables preservation. A valid empty update copies no pixels
and retains both the serial and last nonempty delta. Device-loss queries refuse
valid contents through a RAM-only guard, without reading failed hardware.

Mesa separately tracks the current native backing. Resize, front/back resource
changes, software ownership, loss and target excursions invalidate its serial.
Contexts sharing a DRM file cannot prove independent source ownership in the
kernel, so multiple live contexts use full snapshots. Context creation/retirement
changes a screen generation under the snapshot mutex. After the generation
changes, a full snapshot must re-establish validity before partial capture can
resume. An undefined rotated back buffer is never promoted to preserved merely
because an older snapshot exists for its GEM object.

**Destination validity.** The DDX tracks a bounded region of pixels it already
composed for an imported handle, texture address, serial and source-to-screen
translation. Only the immediately preceding serial, or the same current serial,
can reuse that region. A new delta removes affected pixels from it; the current
CopyArea request subtracts the remaining valid pixels, always inside the caller's
clip box. X writes, uploads, clipping/tree changes, 2D acceleration, exclusive
transitions and changed mappings invalidate that proof. Persistent fragmentation
is bounded to 64 rectangles; a request with over eight resulting boxes uses the
full caller clip box. Allocation failure also takes the full composition route.
Regions skipped by this proof are still marked hardware-authoritative, preventing
stale CPU-shadow uploads from overwriting correct native pixels.

**Measured.** Four interleaved partial/full-copy controls on the final binary
use a 257x193 front-buffer window, with complete CPU pixel comparisons after
sparse updates, disjoint damage, clipping/exposure, X writes, move/resize,
context lifetime changes, FBO excursions and software fallback. Sparse updates
copy exactly 14,040 pixels across 120 updates rather than 11,904,240, and take
76.837 rather than 150.664 ms (49.0% less time). Sixty full-window updates take
102.7665 rather than 111.5845 ms (7.9% less), because duplicate unchanged
captures disappear. Rotating destroyed back buffers in B.QS's games retain full
fallback; no game speedup is claimed.

**Acceptance.** Native single/double-buffer oracles pass 13/29 checks; explicit
software controls pass 12/28. Queued and synchronous raw probes each pass 27,
including every pixel inside/outside an odd rectangle, stale/empty/error states,
PRIME-owner refusal and released/reacquired backing. The full gate has **82 arms**,
preserving every previous 80 (including the 639-check dual-head arm) and all
59 raw results. Curated Piglit preserves all 382 parents, 1903 actual subtests
and commands: **2092 pass / 164 skip / 0 fail**. Native extensions remain exactly
171. Final state is healthy, all owners/resources released, X down and dual head
off. Actual wedge/OOM injection and 32-bit runtime were not performed; their
conservative guards were source-verified. Owned KTX regions and native dual-head
GL remain separate work; dual head stays opt-in and 2D-only.
