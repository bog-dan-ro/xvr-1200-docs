# 13. The Linux reference stack: drm-wildcat, Mesa Gallium driver, Xorg DDX

This chapter is a walkthrough of the three reference drivers for the XVR-1200 as
a worked example of how the hardware described in the rest of this document is
actually driven: the out-of-tree Linux DRM/KMS module `wildcat_kms.ko`
(`drm-wildcat/`), the Mesa Gallium driver `wildcat`
(`mesa/src/gallium/drivers/wildcat/`) and the Xorg DDX `wildcat_drv.so`
(`xorg-video-wildcat/`). It covers the kernel's userspace ABI in full — every
ioctl and every feature bit — the module parameters and
instruments, the Mesa driver's interception points and knobs, the DDX's options
and hooks, and how the three fit together at run time.

It depends on the register map ([§2](02-register-map.md)), the probe and reset
rules ([§3](03-probe-init-and-safety.md)), the 2D engine
([§5](05-2d-engine.md)), the DMA ring ([§6](06-dma-and-memory.md)), the command
stream ([§8](08-command-stream.md)), the geometry engine
([§9](09-geometry-engine.md)) and presentation
([§12](12-buffers-and-presentation.md)); it does not restate their contents.
Testing and measurement discipline is [§15](15-testing-and-instruments.md).

## 13.1 Scope and shape of the reference stack

Three components, and one rule that shapes all three:

**The kernel builds every privileged command word; userspace names only typed
operations.** No physical address, no target base, no routing register and no
raw FIFO word crosses the ABI in either direction. A client submits typed
*entries* describing how its command stream is tiled, and the kernel validates
that stream word by word before prepending its own trusted context, target and
clip frames in DMA memory. The 2D ABI goes further: it accepts an opcode plus a
rectangle and nothing else.

| component | artefact | what it owns |
|---|---|---|
| `drm-wildcat/` | `wildcat_kms.ko` | all MMIO, mode-set, the DMA ring, microcode upload, the render target, texture memory, the command-stream validator, display selection |
| `mesa/src/gallium/drivers/wildcat/` | linked into `libgallium_dri` | GL state → command stream, the software fallback (softpipe), texture residency, per-draw state deltas |
| `xorg-video-wildcat/` | `wildcat_drv.so` + `libwildcat.a` | the X screen: shadow framebuffer, EXA, DRI2/DRI3, Present, cursor, mode-set through KMS |

Three headers are shared between the components rather than re-implemented, all three owned
by `drm-wildcat/`:

| header | how the others get it |
|---|---|
| `wildcat_drm.h` (the uAPI) | installed by the `xvr-1200-drm-dev` package together with a pkg-config file, `xvr-1200-drm`, versioned by the ABI; Mesa and the DDX build against it |
| `wildcat_3d_client.h` | vendored into `mesa/src/gallium/drivers/wildcat/` |
| `wildcat_cougar_regs.h` | vendored into `mesa/src/gallium/drivers/wildcat/` |

The two vendored copies must stay byte-identical, and `make oracle` in `drm-wildcat/` `cmp`s
them.

## 13.2 drm-wildcat: the kernel DRM/KMS driver

### 13.2.1 Source layout and per-file responsibilities

`drm-wildcat/Makefile` composes one module from eleven objects:

```make
obj-m := wildcat_kms.o
wildcat_kms-y := wildcat_main.o wildcat_i2c.o wildcat_modeset.o \
		 wildcat_display.o wildcat_dma.o wildcat_ucode.o \
		 wildcat_cursor.o wildcat_3d.o wildcat_gem.o wildcat_recovery.o \
		 wildcat_two_pipe.o
```

| file | contents |
|---|---|
| `wildcat_kms.h` | shared internal header: `struct wildcat_device`, ring and texture-pool constants, module-parameter externs, cross-file prototypes |
| `wildcat_regs.h` | BAR1 register offsets, ROP/2D helpers, CLUT and layout helpers (also used by the on-target tools) |
| `wildcat_cougar_regs.h` | the Cougar register map (`CG_*`), the four command-stream bank windows and the `WC_CG_LOAD()` word formula, the named Cougar and Tomcat opcode spaces, geometry/vertex-mode fields and payload codes, with build-time assertions pinning every bank word the tree emits |
| `wildcat_drm.h` | the userspace ABI (see [§13.3](#133-the-uapi-in-wildcat_drmh)) |
| `wildcat_main.c` | PCI probe/remove/shutdown, `drm_driver`, fops, all ioctls, the command-stream validator, module parameters, debugfs |
| `wildcat_modeset.c` | video PLL, GSR/CMC programming, the hardware mode-set |
| `wildcat_display.c` | primary-plane scanout (XRGB8888 / RGB332 convert and flush), display pipe, connector, framebuffer and `mode_config` |
| `wildcat_dma.c` | DMA engine and IRQ, the chained scanout ring, the image-write primitive, probe self-tests |
| `wildcat_ucode.c` | Tomcat microcode upload, pass-through and full-geometry containers |
| `wildcat_cursor.c` | 32×32 hardware cursor sprite plane |
| `wildcat_i2c.c` | bit-banged I2C (LM75 thermal sensor, monitor DDC) and the hwmon channel |
| `wildcat_gem.c` | the driver's GEM object: a shmem object carrying a second, read-only scanout mapping whose cache attributes defeat virtual-alias staleness ([§6.10.3](06-dma-and-memory.md)) |
| `wildcat_recovery.c` | the opt-in recovery worker (`auto_recover`): replays the vendor's board initialization after a DMA wedge on a still-responsive aperture ([§3](03-probe-init-and-safety.md)) |
| `wildcat_two_pipe.c` | the two-pipe topology behind `dual_head=1`: one Cougar per head, the per-head mode set, and the `wildcat_heads` / `wildcat_two_pipe` debugfs files ([§4](04-display-and-modeset.md)) |
| `wildcat_3d.c` | the kernel-owned first-use context, target planner, and the preamble/clear/swap/readback/copy/accum/texture builders |
| `wildcat_3d_bootstrap.h` | portable builder for everything `wildcat_3d.c` emits, plus the prefix-size constants |
| `wildcat_3d_client.h` | portable client-side emitter (the userspace half of the stream) |
| `wildcat_scanout.h` | portable `CG_FRMLN` decoder |
| `wildcat_pll.h` | portable PLL encoder ([§4](04-display-and-modeset.md)) |
| `wildcat_reinit.h` | the guarded replay of the vendor's `ProgramClocks3` and `Init3` that the recovery worker runs, and the healthy-state snapshot it is checked against |
| `wildcat_texcopy_probe.h` | the engine framebuffer-to-texture copy packet behind `TEXCOPY` and `SNAPSHOT` ([§11.14.6](11-textures.md#11146-the-engine-copy-into-a-texture-and-its-width-limit)) |
| `wildcat_zs_write.h` | the host depth write behind `ZS_WRITE` ([§10](10-fragment-pipeline.md)) |
| `wildcat_mipmap_probe.h` | the on-card mip-chain generation packet behind `MIPMAP` ([§11](11-textures.md)) |
| `wildcat_bar_guard.h` | for the on-target test tools only: refuses to touch a mapped BAR once the driver's RAM-only `wildcat_health` report says the board is not healthy |
| `wildcat_compat.h` | the DRM API differences between the kernels the module builds for (6.6 to 7.2) |

Four of those headers are deliberately free of both Mesa and kernel
dependencies, so a host program can compile the exact producer and check its
output off-target: `wildcat_3d_bootstrap.h`, `wildcat_3d_client.h`,
`wildcat_scanout.h` and `wildcat_pll.h`. `wildcat_3d.c` owns the single endian
boundary — every generated word passes through `wc_3d_emit_le()` exactly once on
its way into coherent DMA memory **[VENDOR]**:

```c
/* drm-wildcat/wildcat_3d.c */
static int wc_3d_emit_le(void *opaque, wc3d_u32 word)
{
	struct wc_3d_emit_state *state = opaque;

	state->dst[state->index++] = cpu_to_le32(word);
	return 0;
}
```

The module has no `MODULE_DEVICE_TABLE`, so udev never autoloads it: the project's earlier fbdev driver
(`wildcat.ko`) matches the same PCI id, and only one of the two may be bound. A packaged install
(`xvr-1200-dkms`, [§13.9](#139-packaging-and-deployment)) builds it under DKMS and loads it at
boot through `/etc/modules-load.d/wildcat.conf`. A development build is copied next to the
target's test binaries by `make deploy` and loaded by hand.

### 13.2.2 struct wildcat_device

`drm-wildcat/wildcat_kms.h` declares one device structure embedding
`struct drm_device`; `to_wildcat(dev)` recovers it. Its fields group by concern:

| group | representative fields |
|---|---|
| DRM objects | `drm`, `pipe`, `connector`, `cursor`, `cursor_shape[]`, per-device `crtc_funcs` / `crtc_helper_funcs` copies extended with the scanout-position callback |
| apertures | `regs` (BAR1), `fb` (BAR0), `img0`, `img1` (byte offsets of the two 32-bpp IMAGE buffers), `buf0`, `buf1` (the 8-bpp overlay pair) |
| mode state | `width`, `height`, `stride_px`, `truecolor`, `heal`, `scratch`, `linebuf` |
| straps and routing | `fb_base32`, `num_cougars`, `clkgen_c2`, `vtg_bit18`, `suppress_1c_vcc_bit1`, `gsr_main`, `gsr_load`, `gsr_slave`, `gsr_park_depth`, `gsr_park_saved` |
| I2C / thermal | `i2c_sensor`, `i2c_ddc`, `thermal_*` (sample counters, trip state, IRQ arming, the saved LM75 registers) |
| firmware | `geometry_fw`, `ucode_segments[13]`, `ucode_order[]`, `ucode_version`, `ucode_resident[3]`, `ucode_mode`, `raw_dma_blocked`, `indirect_exec_enabled` |
| single-CB DMA | `dma_ok`, `dma_stopping`, `irq_lock`, `dma_mutex`, `dma_done`, `cb`/`cb_bus`, `dmabuf`/`dmabuf_bus` |
| the ring | `ring_ok`, `cbring`, `slot_buf[64]`, `ring_job[64]`, `ring_head`, `ring_tail`, `ring_wq`, `ring_full_waits`, `ring_timeouts` |
| async swap | `ring_held`, `ring_held_cb`, `ring_held_pos`, `ring_held_fresh`, `ring_held_flushed`, `ring_held_seq`, `swap_flush_work`, `vrt_last`, `vrt_period_ns` |
| sequences | `submit_seq_next`, `submit_seq_dma_done`, `submit_seq_render_done`, `submit_wq` |
| 3D state | `context3d` (the sole kernel-owned context: target, display/private targets, buffering, MSAA, accumulation, fast-clear tag, hidden-draw file table) |
| texture memory | `tex` (`struct wc_tex_pool`), `tex_mem_bytes`, `tex_wrap_bit` |
| render targets | `render_target_mutex` (always taken before `dma_mutex`), `render_targets` (every file's objects), `bound_render_target`, `render_target_cookie_next` |
| scanout lease | `scanout_lease` (`struct wc_scanout_lease`: master, producer, target, frame state, the ready and presented objects), `scanout_lease_wq` |
| engine copies | `texcopy_irq_masked` (the routed Cougar interrupt deferred while a copy may run), the ring-queued copy counters, `texcopy_witness_work`, `snapshot_lock`, `snapshot_reap_work` |
| engine lock | `engine_mutex` beside `dma_mutex`, `engine_lock_misses` |
| recovery | `reinit` (the healthy-state snapshot), `recovery_work`, `recovery_ready`, `recovery_active`, attempt and success counts, the last result |
| instrumentation | `swap_*` timing and counters, `draw_reject_*`, `scanout_writes`, `accum_ops[6]`, `intrs`/`dma_intrs`/`vblank_intrs`, `engine_wedged` |

Sizing constants that bound the ABI, all from `wildcat_kms.h` **[VENDOR]**:

| constant | value | meaning |
|---|---|---|
| `WC_RING_SLOTS` | 64 | DMA ring depth; must be a power of two |
| `WC_RING_SLOT_BYTES` | 256 KiB | one slot's coherent payload; 64 × 256 KiB = 16 MiB of coherent bounce |
| `WC_DMABUF_SIZE` | 2 MiB | the single-CB bounce (command, scanout strip, texture transfer) |
| `WC_TEX_CHUNK_TEXEL_BYTES` | `WC_DMABUF_SIZE − 0x100 − 0x200` | largest texel payload one DMA kick carries |
| `WC_TEX_MAX_READBACK_BYTES` | `WC_TEX_MAX_TEXEL_BYTES` | `TEX_READBACK` ceiling: a map larger than one bounce is received through chained DMA descriptors |
| `WC_TEX_MAX_TEXEL_BYTES` | 2048 × 2048 × 4 = 16 MiB | `TEX_UPLOAD` ceiling: what the sampler's configuration word can describe |
| `WC_TEX_BLOCK_BYTES_LOG2` | 11 | texture allocator block = 2048 bytes |
| `WC_UCODE_SEGMENT_COUNT` | 13 | microcode container segments |
| `WC_FB_MIN/MAX_TRANSFER_WORDS` | 0x200 / 0x2000 | the framebuffer PM transfer envelope |

Ring depth is the client's run-ahead across a held swap: every slot queued
behind a held display-select is a frame's worth of CPU work that overlaps the
vertical-blanking wait **[HW]**.

### 13.2.3 Module parameters

Sixty-six parameters. `0444` parameters are read at probe and cannot be changed at run time;
`0644` parameters can be changed through `/sys/module/wildcat_kms/parameters/`. A packaged
install loads the module at boot with every parameter at its default
([§13.9](#139-packaging-and-deployment)).

**Device bring-up and scanout:**

| parameter | mode | default | meaning |
|---|---|---|---|
| `truecolor` | 0444 | 1 | 32-bpp IMAGE-plane scanout; 0 = 8-bpp RGB332 overlay fallback |
| `dual_head` | 0444 | false | two KMS heads, one Cougar per head; 2D scanout only, software-paced vblank; refused together with `auto_recover` ([§4](04-display-and-modeset.md)) |
| `heal` | 0444 | 1 | 8-bpp fallback only: engine identity-copy heals buf1 from buf0 |
| `dma` | 0444 | 1 | set up the DMA engine and IRQ; 0 = PIO only |
| `dma_ring` | 0644 | 1 | chained control-block ring, ISR-reaped; 0 = synchronous per strip |
| `dma_scanout` | 0644 | 1 | truecolor flush by DMA image-write; 0 = CPU `memcpy_toio`; 2 = verbose |
| `dma_drain` | 0644 | 1 | engine drain around DMA scanout strips |
| `dma_irq` | 0644 | 1 | IRQ-signalled DMA completion with a poll fallback |
| `ucode` | 0444 | 2 | 0 none, 1 pass-through `wildcat/jfb_pt.ucode`, 2 full geometry `wildcat/jfb.ucode` |
| `overlays` | 0444 | 1 | 1 = Solaris cold readiness (segment 0 + group-B segment 12); 0 = the RHEL3 form (segment 0 only) |
| `indirect_exec` | 0444 | false | install the five-entry Tomcat primitive execute table; **required for `FEATURE_MSAA4`** |
| `thermal_irq` | 0444 | 1 | interrupt-driven overtemp trip; 0 = 1 Hz poll |
| `nofbdev` | 0444 | 0 | skip fbdev/fbcon setup (no `/dev/fb0`, no monitor console) |
| `ignore_wedge` | 0444 | 0 | load even when the PCI breadcrumb says the previous run wedged or died; the first MMIO access on a wedged board can panic the host |
| `auto_recover` | 0444 | false | after a DMA wedge on a still-responsive aperture, run the vendor board reinitialization ([§3](03-probe-init-and-safety.md)); needs the guarded-MMIO kernel |

**3D target, buffering and presentation:**

| parameter | mode | default | meaning |
|---|---|---|---|
| `display_target` | 0444 | 1 | render into the live display buffer; 0 = a private tiled pbuffer |
| `double_buffer` | 0444 | false | module-wide default buffering for the display target |
| `alpha_buffer` | 0444 | 1 | per-format 8-bit destination alpha; drives `FEATURE_DEST_ALPHA` |
| `fastclear` | 0644 | 2 | 2 = tag fast clear only until a draw must materialize it; 1 = always arm the tag; 0 = ordinary full-surface fill |
| `readback_engine` | 0644 | 1 | colour readback through the ordered vendor engine chain; 0 = CPU aperture read |
| `swap_vblank` | 0644 | 1 | issue the swap display-select inside vertical blanking; 0 tears |
| `swap_async` | 0644 | 1 | queue the display-select and let the VRT interrupt issue it; 0 blocks in the ioctl |
| `swap_queue` | 0644 | 0 | 0 = drain and finish in the ioctl, then hold the display-select; 3 = a worker runs the finish triplet at the quiesced boundary; 1 and 2 are broken diagnostics kept for the record ([§12.4.4](12-buffers-and-presentation.md#1244-the-synchronous-poll-arm-and-the-queued-arm-that-is-off)) |
| `target_switch_queued` | 0644 | 1 | queue a switch to a private target behind a sole, already-flushed held swap; 0 drains at every target switch |
| `present_copy` | 0644 | 1 | serve `PRESENT_COPY` and `SCANOUT_LEASE` and advertise their feature bits ([§12.12.5](12-buffers-and-presentation.md#12125-the-scanout-lease-a-producer-draws-straight-into-the-hidden-image)) |
| `zs_readback_explicit` | 0644 | 1 | let the owner of an explicit target read the device-global depth/stencil store; 0 refuses it |
| `swap_prefix` | 0644 | true | lab: send the seven-word desktop-clip frame ahead of the display-select fill; 0 omits it |
| `swap_stream_wait`, `swap_wait_drain` | 0644 | 0 | lab: the vendor's in-stream vblank waits ([§12.4.5](12-buffers-and-presentation.md#1245-the-vendors-alternative-an-in-stream-vblank-wait)) |

**Textures, engine copies and host depth:**

| parameter | mode | default | meaning |
|---|---|---|---|
| `tex_upper_half` | 0444 | 1 | use both texture banks; 0 restricts allocations to bank 0 |
| `tex_level_bank` | 0644 | 1 | consecutive mip levels alternate texture banks |
| `tex_alloc_high` | 0644 | 0 | carve from the top of texture memory (forces bank-1 addresses) |
| `tex_allow_straddle` | 0644 | 0 | 1 = the old boundary-blind fit that may place a map across the bank boundary |
| `tex_rect` | 0644 | true | accept column windows and row strides on `TEX_UPLOAD` and advertise `FEATURE_TEX_RECT` |
| `engine_copy_max_width` | 0644 | 2048 | widest texture an engine copy may target; 1024 is the regression control ([§11.14.6](11-textures.md#11146-the-engine-copy-into-a-texture-and-its-width-limit)) |
| `texcopy_ring` | 0644 | true | queue `SNAPSHOT COPY` on the ring; 0 = drain and copy synchronously |
| `texcopy_quiet_irq` | 0644 | true | defer routed-Cougar interrupt reads while a copy and its finish may run |
| `texcopy_witness_us` | 0644 | 20000 | how long the copy witness worker leaves a busy ring to its producers before draining it itself |
| `tex_formats` | 0644 | true | accept the native texel formats in `TEX_ALLOC`/`TEX_UPLOAD`/`TEX_READBACK` and advertise `FEATURE2_TEXEL_FORMATS`; 0 = RGBA8 only |
| `texenv_combine` | 0644 | true | accept `GL_COMBINE` stage words in a texture entry and advertise `FEATURE2_TEXENV_COMBINE` |
| `zs_write` | 0644 | true | serve `ZS_WRITE` and advertise `FEATURE_ZS_WRITE` |
| `zs_write_restore` | 0644 | false | reload Tomcat segment 12 after each `ZS_WRITE`; the default leaves the depth-write overlay resident |
| `packed_vertex` | 0644 | true | accept the packed-colour vertex layouts and advertise `FEATURE_PACKED_VERTEX` |
| `line_aa_quality` | 0644 | 0 | 0 leaves the client's Tomcat line-quality word (zero, the DDX default); 1 forces `0x8991` |
| `texcopy_gcr`, `texcopy_matrix` | 0644 | `0x10`, 1 | lab: the copy load's geometry-control word, and the identity/bias matrix ahead of it |

**Instruments and lab probes** — all default to 0 and none is needed for normal operation:

| parameter | mode | meaning |
|---|---|---|
| `dmatest` | 0444 | probe-time DMA self-test: 1 no-op fence, 2 2D fill, 3 host→IMAGE0 image write |
| `dmabench` | 0444 | N > 0: probe-time A/B of N full-frame CPU vs DMA flushes |
| `pbuffer_clear` | 0644 | 1 colour, 2 colour+depth clear before each draw |
| `occlusion_probe` | 0644 | reset and DMA-read depth visibility after each draw |
| `readback_probe` | 0644 | read an N×N square or N-row strips (1..32) |
| `present_probe` | 0644 | 1 copy square, 2 copy centred strip, 3 copy full pbuffer to IMAGE0 |
| `fastclear_probe` | 0644 | ladder: 1 quiesce, 2 arm+fill+quiesce, 3 arm+quiesce, 4 arm only |
| `msaa_probe` | 0444 | 1 store/routing, 2 add the table transition, 3 bounded 4× draw, 4 full-frame draw/present |
| `pbuffer_bar0_probe` | 0444 | overlay the private target on CPU-visible IMAGE1 |
| `texcopy_probe`, `zswrite_probe` | 0444 | allow the matching debugfs probe file to run |
| `copy_gcr`, `copy_anchor`, `copy_pos_scale` | 0644 | override the unzoomed copy frame's geometry-control word, float anchor and raster-position scale (0 = built-in: anchor and scale both 2048) |
| `target_trace`, `texcopy_trace` | 0644 | log target ownership transitions / copy DMA boundaries |
| `lifecycle` | 0644 | 1 capture proven-safe lifecycle offsets, 2 also read offsets never read on this board |
| `unwedge` | 0644 | 1 = reading `wildcat_recover` queues the recovery worker; 0 = report only |
| `reqfifo_peek` | 0644 | **not read-only**: a read of word `0x2013` pops the Cougar request FIFO |
| `cougar_probe` | 0644 | **not read-only**: writes `CG_GSR`, changing scanout composition while it runs |

Notes on the ones that matter operationally:

- `ucode` defaults to full geometry because mode 2 is a superset: mode 1 cannot
  run GL, and PassThrough-framed raw 2D still passes under mode 2. A plain
  `insmod` is therefore a working configuration for both 2D and 3D
  **[VENDOR]**.
- `indirect_exec` is the one production knob a default load misses. Four-sample
  multisampling requires `wc->indirect_exec_enabled` (`wildcat_msaa_supported()`),
  so without it the driver advertises no 4-sample FBConfigs at all. `present_copy`
  defaults to 1; with it at 0 a fullscreen Wayland client is composed as a texture
  instead of leased the display
  ([§12.12](12-buffers-and-presentation.md#1212-render-node-clients-and-a-compositor)).
  The packaged options file names both explicitly ([§13.9](#139-packaging-and-deployment));
  the reference hardware gate refuses to run unless both are set.
- `reqfifo_peek` and `cougar_probe` are the only two parameters that are not
  read-only in the instrument sense, and both default to 0 for that reason: the
  FIFO peek consumes the evidence it reports, and the Cougar walk writes the
  routing register **[VENDOR]**.
- `ignore_wedge` relates to a breadcrumb the driver keeps in PCI
  `PCI_INTERRUPT_LINE`, which is free scratch on this platform and which the
  vendor driver also writes: `0x5a` while the driver runs, `0x5b` after a wedge
  ([§3](03-probe-init-and-safety.md)).
- `nofbdev=1` removes the fbcon handover. It is not needed for reloading: the
  driver reloads cleanly with the default fbdev console on a host kernel with
  correct module-memory handling ([§3.13](03-probe-init-and-safety.md)) **[HW]**.

### 13.2.4 Firmware

Two blobs, declared with `MODULE_FIRMWARE` in `wildcat_main.c` and loaded from
`/lib/firmware/`:

| file | selected by | contents |
|---|---|---|
| `wildcat/jfb_pt.ucode` | `ucode=1` | pass-through container; enables 2D over DMA |
| `wildcat/jfb.ucode` | `ucode=2` (default) | full geometry container; required for `DRM_IOCTL_WILDCAT_SUBMIT` |

Both soft-fail if absent: the driver logs and continues with no microcode, and
the 2D console still works. `firmware_mode`, `firmware_version`,
`resident_group_a` and `resident_group_b` in `GET_INFO` report what actually
loaded. Container format and segment dispatch are [§7](07-tomcat-microcode.md).

### 13.2.5 DRM driver registration and ioctl permissions

```c
/* drm-wildcat/wildcat_main.c */
static const struct drm_driver wildcat_drm_driver = {
	.driver_features	= DRIVER_MODESET | DRIVER_GEM | DRIVER_ATOMIC |
				  DRIVER_RENDER,
	.open			= wildcat_open,
	.postclose		= wildcat_postclose,
	.master_drop		= wildcat_master_drop,
	.name			= "wildcat",
	.desc			= "3DLabs Wildcat 4 / Sun XVR-600/1200 (DRM/KMS)",
	.major			= 0,
	.minor			= 6,
	.fops			= &wildcat_fops,
	.ioctls			= wildcat_ioctls,
	.num_ioctls		= ARRAY_SIZE(wildcat_ioctls),
	.gem_create_object	= wc_gem_create_object,
#ifdef DRM_FBDEV_SHMEM_DRIVER_OPS
	DRM_FBDEV_SHMEM_DRIVER_OPS,
#endif
	DRM_GEM_SHMEM_DRIVER_OPS,
};
```

`DRIVER_RENDER` creates the render node. Mesa's EGL device model needs one before it
will initialise a device at all (both `loader_is_device_render_capable()` and EGL's own
enumeration skip a device without one), and a Wayland client renders through it
([§12.12](12-buffers-and-presentation.md#1212-render-node-clients-and-a-compositor)). DRM core
does not apply `DRM_AUTH` to a render-node file, so `DRM_AUTH | DRM_RENDER_ALLOW` admits an
authenticated primary file or any render-node file; the handlers then narrow what a render
node may do ([§12.12.1](12-buffers-and-presentation.md#12121-what-a-render-node-may-do)).

| ioctl | nr | permission | struct |
|---|---|---|---|
| `DRM_IOCTL_WILDCAT_GET_INFO` | 0x00 | `DRM_RENDER_ALLOW` | `drm_wildcat_get_info` |
| `DRM_IOCTL_WILDCAT_2D` | 0x01 | `DRM_MASTER` | `drm_wildcat_2d` |
| `DRM_IOCTL_WILDCAT_SUBMIT` | 0x02 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_submit` |
| `DRM_IOCTL_WILDCAT_WAIT` | 0x03 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_wait` |
| `DRM_IOCTL_WILDCAT_CLEAR` | 0x04 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_clear` |
| `DRM_IOCTL_WILDCAT_TEXTURE` | 0x05 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_texture` |
| `DRM_IOCTL_WILDCAT_READBACK` | 0x06 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_readback` |
| `DRM_IOCTL_WILDCAT_FB_TRANSFER` | 0x07 | `DRM_MASTER` | `drm_wildcat_fb_transfer` |
| `DRM_IOCTL_WILDCAT_TARGET` | 0x08 | `DRM_AUTH` | `drm_wildcat_target` |
| `DRM_IOCTL_WILDCAT_2D_UPLOAD` | 0x09 | `DRM_MASTER` | `drm_wildcat_2d_upload` |
| `DRM_IOCTL_WILDCAT_MSAA` | 0x0a | `DRM_AUTH` | `drm_wildcat_msaa` |
| `DRM_IOCTL_WILDCAT_ACCUM` | 0x0b | `DRM_AUTH` | `drm_wildcat_accum` |
| `DRM_IOCTL_WILDCAT_COPY` | 0x0c | `DRM_AUTH` | `drm_wildcat_copy` |
| `DRM_IOCTL_WILDCAT_GEM_CREATE` | 0x0d | `DRM_RENDER_ALLOW` | `drm_wildcat_gem_create` |
| `DRM_IOCTL_WILDCAT_GEM_MMAP_OFFSET` | 0x0e | `DRM_RENDER_ALLOW` | `drm_wildcat_gem_mmap_offset` |
| `DRM_IOCTL_WILDCAT_RENDER_TARGET` | 0x0f | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_render_target` |
| `DRM_IOCTL_WILDCAT_TEXCOPY` | 0x10 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_texcopy` |
| `DRM_IOCTL_WILDCAT_PRESENT_COPY` | 0x11 | `DRM_MASTER` | `drm_wildcat_present_copy` |
| `DRM_IOCTL_WILDCAT_SCANOUT_LEASE` | 0x12 | `DRM_MASTER` | `drm_wildcat_scanout_lease` |
| `DRM_IOCTL_WILDCAT_SNAPSHOT` | 0x13 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_snapshot` |
| `DRM_IOCTL_WILDCAT_ZS_WRITE` | 0x14 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_zs_write` |
| `DRM_IOCTL_WILDCAT_MIPMAP` | 0x15 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_mipmap` |
| `DRM_IOCTL_WILDCAT_X11` | 0x17 | `DRM_AUTH \| DRM_RENDER_ALLOW` | `drm_wildcat_x11` |

The split is deliberate. Anything that draws into the *displayed* 2D surface or chooses what
the display shows is master-only: the caller must own the CRTC. 3D work is open to an
authenticated primary client (a direct GL client under X) and to a render-node client (a
Wayland client), and every destination check then runs per file
([§12.10.5](12-buffers-and-presentation.md#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path)).
`TARGET`, `COPY`, `MSAA` and `ACCUM` act on the shared display target or device-global stores,
so they stay primary-only.

`wildcat_postclose()` releases every per-file resource: a scanout lease the file was part of,
the snapshot grants it held, its texture allocations, the double-buffer request, hidden-draw
membership, the target selection, its render-target objects, the MSAA lifetime, the
accumulation cookie, and an armed fast-clear tag. The fast-clear retire is unconditional and
deliberately not gated on task identity — the vendor Solaris kernel releases its own
fast-clear ownership only when the closing thread's id equals the acquiring thread's, and
leaks otherwise **[VENDOR]**. `wildcat_master_drop()` revokes the scanout lease when the DRM
master goes away, because the master owns every grant.

## 13.3 The UAPI in wildcat_drm.h

### 13.3.1 Versioning model

```c
#define DRM_WILDCAT_ABI_MAJOR	1
#define DRM_WILDCAT_ABI_MINOR	72
```

The rules the header follows:

- **Minors are additive.** A new minor adds a feature bit, a command class, a
  struct tail or a relaxed limit; it never changes an existing field's meaning.
- **Every request struct starts with `size`.** A struct that grows keeps both
  sizes valid: a pre-growth caller passes the smaller `size`, DRM zero-fills the
  tail, and the new fields read as zero. `struct drm_wildcat_clear` is the
  worked example, with `DRM_WILDCAT_CLEAR_SIZE_ABI_1_33` naming the old size.
- **Every field not used by the requested `op` must be zero**, and `flags` and
  reserved fields must be zero. Refusing non-zero padding is what keeps a padding word
  available to become a field later.
- **All records are fixed-width, explicitly padded and `__u64` 8-aligned**, so
  they are byte-identical on 32- and 64-bit hosts and need no compat
  translation.
- **A client gates on feature bits.** A bit is set only when its operation works on this
  kernel in the device's present state ([§13.3.3](#1333-the-runtime-conditions-that-gate-each-bit)).

### 13.3.2 GET_INFO and the feature mask

```c
struct drm_wildcat_get_info {
	__u32 size, flags, abi_major, abi_minor;
	__u32 pci_device_id, pci_subsystem_vendor, pci_subsystem_device, num_cougars;
	__u32 firmware_mode, firmware_version, resident_group_a, resident_group_b;
	__u32 max_command_bytes;
	__u32 max_texture_bytes;
	__u64 features;
	__u64 vram_bytes;
	__u64 tex_pool_bytes;
	__u64 features2;
};
```

`size` is the caller's `sizeof`, and the kernel accepts two values: the full struct, and the size that
ends before `features2`, which it answers without that word. A client built before `features2`
therefore keeps working against a newer kernel, and a newer client asks again at the shorter size when
an older kernel refuses its own (the reference winsys does exactly that). The DRM core copies the
reply back at the size the ioctl *number* encodes, so the kernel fills `features2` only for a
full-size caller.

- `max_command_bytes` = `WC_SUBMIT_MAX_WORDS * 4`, where `WC_SUBMIT_MAX_WORDS`
  is one ring slot minus the kernel's own prefix:
  `(262144/4) − WC3D_MAX_DRAW_PREFIX_WORDS`. With
  `WC3D_FIRST_USE_WORDS` 1871, `WC3D_PBUFFER_CLEAR_WORDS` 24,
  `WC3D_DYNAMIC_PREAMBLE_WORDS` 46, `WC3D_DEPTHVIS_RESET_WORDS` 7 and
  `WC3D_EXEC_ADDRESS_WORDS` 92, the prefix is 2040 words, so the ceiling is
  63496 words = 253 984 bytes **[VENDOR]**. It is zero unless
  `FEATURE_SUBMIT` is set.
- `max_texture_bytes` is a `TEX_UPLOAD` limit only (16 MiB); `TEX_READBACK` is
  bounded by the DMA bounce instead.
- `vram_bytes` is `pci_resource_len(pdev, 0)`.
- `tex_pool_bytes` is `total_blocks << 11`. It is **not** the size of texture
  memory: the two Cougars hold the same texels at the same address in the
  mirrored mode this driver uses, so a board specified at 256 MB is 2 × 128 MB
  and the addressable pool is 128 MB. Address bit 31 selects bank 1
  **[VENDOR]**.

The feature bits of the first word:

| bit | name | what it covers |
|---:|---|---|
| 0 | `DMA` | the DMA engine is up |
| 1 | `GEOMETRY_UCODE` | the full geometry container is resident |
| 2 | `SUBMIT` | `DRM_IOCTL_WILDCAT_SUBMIT` |
| 3 | `ACCEL_2D` | `DRM_IOCTL_WILDCAT_2D` |
| 4 | `DEPTH` | depth state and depth clear |
| 5 | `BLEND` | blend/alpha state and RGBA vertices |
| 6 | `TEXTURE` | `DRM_IOCTL_WILDCAT_TEXTURE` |
| 7 | `TEXTURE_SAMPLE` | `CMD_STATE_TEXTURE` and ST vertices |
| 8 | `POLYGON_OFFSET` | `CMD_STATE_POLYOFFSET` |
| 9 | `READBACK` | `DRM_IOCTL_WILDCAT_READBACK` |
| 10 | `SCISSOR` | the `CMD_STATE_FRAGMENT` scissor triple |
| 11 | `HW_TNL` | the geometry engine's own transform and backface cull (the two cull-enabled execution functions) |
| 12 | `FB_TRANSFER` | the master-only framebuffer PM transfer path |
| 13 | `POINTS_LINES` | native point/line packets and their raster state |
| 14 | `DEST_ALPHA` | per-format alpha mode plus RGBA draw/clear write masks |
| 15 | `TEXTURE_TARGETS` | 3D/cube sampler frames and STR vertices |
| 16 | `MULTITEXTURE` | both fixed-function texture units in one pass |
| 17 | `MULTITEX_COORDS` | `CMD_PRIM_TRIANGLES_ATTR`, the per-attribute vertex stream |
| 18 | `FOG` | hardware fog for triangles, untextured |
| 19 | `POLY_STIPPLE` | the 32×32 polygon stipple |
| 20 | `LOGICOP` | colour logic operations |
| 21 | `STENCIL` | the stencil test, its write mask, clear and readback |
| 22 | `TEXENV_COLOR` | `GL_TEXTURE_ENV_COLOR` and the `GL_BLEND` environment |
| 23 | `OFFSCREEN_TARGET` | runtime bind of the kernel-owned offscreen reservation |
| 24 | `TEXTURED_FOG` | fog plus exactly one ordinary 2D texture |
| 25 | `2D_UPLOAD` | `DRM_IOCTL_WILDCAT_2D_UPLOAD` |
| 26 | `MSAA4` | four-sample multisampling for the native display drawable |
| 27 | `ACCUM` | `DRM_IOCTL_WILDCAT_ACCUM` |
| 28 | `FOG_TEXTURE_TARGETS` | fog beside one 3D or cube texture |
| 29 | `USER_CLIP` | user clip planes on the geometry engine |
| 30 | `POLYGON_MODE` | `glPolygonMode` LINE/POINT on the geometry engine |
| 31 | `LIGHTING` | fixed-function lighting, the vendor's object-space directional form |
| 32 | `COPYPIXELS` | `DRM_IOCTL_WILDCAT_COPY` |
| 33 | `ASYNC_SWAP` | `SUBMIT_SWAP` queues the flip and returns |
| 34 | `LIGHTING_COMPLEX` | the complex lit routine class: multi-light, positional, attenuated |
| 35 | `COPY_ZOOM` | signed 12.19 zoom factors on the engine copy |
| 36 | `TEXGEN` | sphere/normal/reflection texture-coordinate generation |
| 37 | `NGON` | native quads, quad strips and `GL_POLYGON` |
| 38 | `SEPARATE_SPECULAR` | `GL_SEPARATE_SPECULAR_COLOR`, all four words or none |
| 39 | `TWO_UNIT_FOG` | fog with two texture units |
| 40 | `TEX_LEVEL_BANK` | `TEX_ALLOC` honours `level`, alternating banks |
| 41 | `HIDDEN_DRAW` | `DOUBLE_BUFFER ENABLE\|HIDDEN` |
| 42 | `RENDER_GEM` | `GEM_CREATE` and `GEM_MMAP_OFFSET` for any file, with PRIME export and import |
| 43 | `RENDER_TARGET` | file-owned render-target objects (`RENDER_TARGET`) |
| 44 | `RENDER_SUBMIT` | a render node may `DRAW`, `FINISH`, `WAIT` and use `TEXTURE` |
| 45 | `RENDER_COEXIST` | a render node's own target coexists with a display owner; `READBACK` of that target |
| 46 | `TEXCOPY` | `DRM_IOCTL_WILDCAT_TEXCOPY` and `RENDER_TARGET_ATTACH_GEM` |
| 47 | `PRESENT_COPY` | `DRM_IOCTL_WILDCAT_PRESENT_COPY` |
| 48 | `SCANOUT_LEASE` | `DRM_IOCTL_WILDCAT_SCANOUT_LEASE` |
| 49 | `SNAPSHOT` | `DRM_IOCTL_WILDCAT_SNAPSHOT` |
| 50 | `TEX_ROWS` | `TEX_UPLOAD` of a band of rows of a 2D map (`y`, `rows`) |
| 51 | `TEXENV_ADD` | the `GL_ADD` environment on either unit |
| 52 | `ZS_WRITE` | `DRM_IOCTL_WILDCAT_ZS_WRITE` |
| 53 | `TEX_RECT` | `TEX_UPLOAD` of a column window with a row stride (`x`, `cols`, `stride`) |
| 54 | `TEXENV_DECAL` | the `GL_DECAL` environment on either unit |
| 55 | `PACKED_VERTEX` | one-word RGBA8 colour, and xy position, in triangle lists |
| 56 | `LIT_FOG` | fog beside lighting on the geometry engine |
| 57 | `FLAT_SHADE` | geometry-mode bit 0, `GL_FLAT` on the Cougar |
| 58 | `LIGHTS_32` | up to 32 lights: the 704-word light block and register 27's count field [16:11] |
| 59 | `LIT_TEXGEN` | lighting beside texgen: light function `0x82`, directional lights, the complex routine ([§9.16.6](09-geometry-engine.md#9166-lighting-beside-texgen)) |
| 60 | `SMOOTH_POINT_FACE` | point smoothing under a `GL_POINT` face: raster output `0xb5`, clip `0x9c`, the cull-class routine ([§9.8.6](09-geometry-engine.md#986-point-smoothing-under-a-point-face)) |
| 61 | `PROJECTIVE_TEXCOORD` | one 2D unit's projective `(s, t, r, q)`, divided per fragment ([§8.10.4](08-command-stream.md#8104-the-four-component-coordinate-is-projective-not-two-pairs)) |
| 62 | `LINEAR_TEXGEN` | object-linear planes and a live unit-0 texture matrix ([§9.16.3](09-geometry-engine.md#9163-planes-and-matrices)) |
| 63 | `X11_CLIENT` | per file: this primary-node file was registered by the current X server ([§12.10.7](12-buffers-and-presentation.md#12107-x11-permission-and-snapshot-presentation-abi-1107)) |

And of `features2`:

| bit | name | what it covers |
|---:|---|---|
| 0 | `TEXGEN_FOG` | fog beside unlit texgen ([§9.16.7](09-geometry-engine.md#9167-fog-multisampling-and-clipping-beside-texgen)) |
| 1 | `TEXGEN_MSAA` | 4× multisampling beside unlit texgen: routine and selector `0x21` |
| 2 | `TEXGEN_CLIP` | user clip planes beside unlit texgen: routine `0x24` displacing `0x20`/`0x22` |
| 3 | `LIT_NGON` | lit filled quads and quad strips under their own begin headers ([§9.9.6](09-geometry-engine.md#996-filled-quads-and-quad-strips)) |
| 4 | `TEXGEN_NGON` | texgen beside filled quads and quad strips |
| 5 | `TARGET_NGON` | a 3D/cube target beside filled quads and quad strips |
| 6 | `MSAA_NGON` | 4× multisampling beside filled quads and quad strips |
| 7 | `CLIP_NGON` | user clip planes beside filled quads and quad strips: routine `0x24` displacing the triangles' id |
| 8 | `NGON_FACES` | differing polygon modes on the two faces of quads, quad strips and polygons ([§9.9.4](09-geometry-engine.md#994-measured)) |
| 9 | `TWO_UNIT_NGON` | two texture units on filled quads and quad strips: `CMD_PRIM_QUADS_ATTR` / `CMD_PRIM_QUAD_STRIP_ATTR` ([§8.11](08-command-stream.md#811-the-per-attribute-vertex-stream)) |
| 10 | `TWO_UNIT_TEXGEN` | texgen on either unit of a two-unit draw, unlit and unfogged ([§9.16.8](09-geometry-engine.md#9168-texgen-beside-a-second-unit)) |
| 11 | `TEXEL_FORMATS` | the vendor's seven further native texel formats in texture allocation, upload, readback and the texture state |
| 12 | `TEXENV_COMBINE` | the stage words of the vendor's `GL_COMBINE` arm in a texture unit |
| 13 | `TWO_UNIT_MIPMAP` | a mip chain on either unit of a two-unit texture entry |
| 14 | `MIPMAP_3D` | a mip chain on a 3D texture |
| 15 | `LOD_BIAS` | the S4.4 LOD bias in a texture unit's target-mode word |
| 16 | `TEXCOPY_TARGET` | a texture copy from the caller's own current target |
| 17 | `MSAA8` | eight-sample native-window multisampling, bounded by the live BAR0 plan |
| 18 | `MSAA16` | sixteen-sample native-window multisampling, bounded by the live BAR0 plan |
| 17, 18 | `MSAA8`, `MSAA16` | 8× and 16× native-window multisampling |
| 19 | `MSAA_ALPHA` | 4× native-window multisampling with an RGBA8 destination |
| 20 | `TRI_STRIP_FAN` | triangle strips and fans under their own begin headers ([§9.9.7](09-geometry-engine.md#997-triangle-strips-and-fans)) |
| 21 | `LINE_STRIP_LOOP` | line strips and loops under their own begin headers ([§9.9.8](09-geometry-engine.md#998-points-and-lines)) |
| 22 | `POLYGON_EDGE` | the edge-flagged non-`FILL` polygon: GL edge flags and polygons longer than one packet ([§8.11.1](08-command-stream.md#8111-the-edge-flagged-polygon)) |
| 23 | `KEEP_BUFFERING` | `TARGET` never changes the display buffering of the file that holds it ([§12.3.8](12-buffers-and-presentation.md)) |
| 24 | `FRONT_IMAGE` | `DRM_WILDCAT_TARGET_DISPLAY_IMAGE` and `DRM_WILDCAT_READBACK_BACK`: the exclusive owner's `GL_FRONT` is the displayed image ([§12.3.9](12-buffers-and-presentation.md)) |
| 25 | `DUAL_HEAD` | two KMS heads, one Cougar each, 2D scanout only: every private ioctl except `GET_INFO`, `GEM_CREATE` and `GEM_MMAP_OFFSET` returns `EOPNOTSUPP` |

### 13.3.3 The runtime conditions that gate each bit

`wildcat_get_info_ioctl()` composes the mask from live state, not from a
compile-time constant **[VENDOR]**:

| bit(s) | condition |
|---|---|
| `RENDER_GEM` | always |
| `DMA` | `wc->dma_ok` |
| `GEOMETRY_UCODE` | `wc->geometry_fw` |
| `ACCEL_2D` | `wc->truecolor` |
| `2D_UPLOAD` | `truecolor && dma_ok && !raw_dma_blocked && !dma_stopping && !wedged` |
| `SUBMIT` and 33 companions | `ring_ok && truecolor && !raw_dma_blocked && !dma_stopping && !engine_wedged && num_cougars == 2 && context3d.target.valid && ucode_mode == DRM_WILDCAT_UCODE_GEOMETRY` |
| `MSAA4` | the `SUBMIT` set, plus `truecolor && num_cougars == 2 && indirect_exec_enabled` and a plannable feature store in BAR0 |
| `OFFSCREEN_TARGET`, `ACCUM`, `RENDER_TARGET`, `RENDER_SUBMIT`, `RENDER_COEXIST`, `TEXCOPY`, `SNAPSHOT`, `TEX_ROWS` | the `SUBMIT` set, plus both `display_target.valid` and `private_target.valid` |
| `TEX_RECT` | that set, plus the `tex_rect` parameter |
| `PRESENT_COPY`, `SCANOUT_LEASE` | that set, plus the `present_copy` parameter |
| `DEST_ALPHA` | the `SUBMIT` set, plus the `alpha_buffer` parameter |
| `READBACK`, `COPYPIXELS` | the `SUBMIT` set, plus `truecolor && wc->fb && target.valid` |
| `ZS_WRITE` | the `SUBMIT` set, plus the `zs_write` parameter and `wc_zs_write_available()` (the image-conversion overlay can be made resident) |
| `PACKED_VERTEX` | the `SUBMIT` set, plus the `packed_vertex` parameter |

`MSAA4` is advertised against a *feature* store plan rather than the live mode,
because FBConfigs are built while the X server still inherits the firmware
console mode; `DRM_IOCTL_WILDCAT_MSAA` rechecks the live mode before enabling
and fails closed **[VENDOR]**.

`max_command_bytes`, `max_texture_bytes` and `tex_pool_bytes` are filled only
inside the `SUBMIT` block, so a client that sees `FEATURE_SUBMIT` clear also
sees them zero.

### 13.3.4 The 2D ioctls

`DRM_IOCTL_WILDCAT_2D` exposes exactly two kernel-constructed primitives on the
live scanout: a solid `FILL` and an overlap-safe screen-to-screen `COPY`.

```c
struct drm_wildcat_2d {
	__u32 op;	/* DRM_WILDCAT_2D_FILL | DRM_WILDCAT_2D_COPY */
	__u32 handle;	/* GEM handle of the active scanout framebuffer */
	__u32 flags;	/* must be 0 */
	__u32 color;	/* FILL: XRGB8888; COPY: must be 0 */
	__u32 dst_x, dst_y, w, h;
	__u32 src_x, src_y;	/* COPY source; FILL: must be 0 */
	__u32 pad;
};
```

`handle` must be both file-owned (`drm_gem_object_lookup`) **and** the
framebuffer currently bound to the CRTC's primary plane, checked under
`plane->mutex`. Rectangles are validated against the live mode with
overflow-safe arithmetic and *rejected* rather than clipped. `color` is
canonical XRGB8888; the kernel converts to the hardware's red-low wire order.

`DRM_IOCTL_WILDCAT_2D_UPLOAD` is a separate ioctl rather than a
`drm_wildcat_2d` field, because adding a pointer to that fixed 44-byte request
would have changed its ioctl number:

```c
struct drm_wildcat_2d_upload {
	__u32 handle, flags, dst_x, dst_y, w, h;
	__u32 src_pitch;	/* bytes between source rows; >= w * 4 */
	__u32 pad;
	__u64 pixels;		/* userspace pointer to native XRGB8888 */
};
```

The handler copies every requested row into page-aligned `vmalloc` storage
*before* touching the engine, so an `EFAULT` cannot leave a partially uploaded
rectangle and the caller's pointer has no lifetime beyond the ioctl. Return 0
means the final 2D primitive has retired. The kernel owns conversion, whole-row
splitting, FIFO serialization and the completion boundary
([§5](05-2d-engine.md)).

### 13.3.5 SUBMIT and WAIT

```c
struct drm_wildcat_submit {
	__u32 size, flags, op;
	__u32 command_words;	/* DRAW: <= max_command_bytes/4 */
	__u32 num_entries;	/* DRAW: <= DRM_WILDCAT_SUBMIT_MAX_ENTRIES */
	__u32 clear_color;	/* CLEAR: canonical XRGB8888 */
	__u64 commands;		/* DRAW: user ptr to command_words LE words */
	__u64 entries;		/* DRAW: user ptr to drm_wildcat_cmd_entry[] */
	__u64 out_sequence;	/* out: monotonic source-consumed sequence */
};
```

| `op` | value | behaviour |
|---|---:|---|
| `DRAW` | 1 | validate and queue a typed command stream |
| `CLEAR` | 2 | fill the whole current draw image with `clear_color` (legacy; `DRM_IOCTL_WILDCAT_CLEAR` supersedes it) |
| `SWAP` | 3 | present the frame |
| `FINISH` | 4 | drain the fragment pipeline and publish a render-finished sequence |
| `DOUBLE_BUFFER` | 5 | request or release per-client double buffering |
| `FRAME` | 6 | a render node's end of a window-system frame: a render-finished drain that also sets the target's completed-frame token ([§12.12.3](12-buffers-and-presentation.md#12123-the-end-of-a-frame-frame-and-the-completed-frame-token)) |

A render-node file may use only `DRAW`, `FINISH` and `FRAME`, and `FRAME` is refused to
anything else.

A DRAW's command words cross as a **plain user pointer**, not a GEM handle. On this host a
second kernel mapping of the client's pages (`drm_gem_vmap`) has a different D-cache colour, and
reading through it intermittently returned a word the client never wrote there — a stale vertex
float where a `0x1d000010` transform header belonged **[HW]**. Reading the client's own address is
coherent by construction, because it is the alias whose stores are being observed. This is
not a weaker trust boundary: `copy_from_user()` bounds-checks the address, the
validator checks the copy, and the engine executes that same copy, so a thread
rewriting the buffer after validation cannot change what the hardware runs.

`DRM_WILDCAT_SUBMIT_MAX_ENTRIES` is 1024. A ceiling of 64 allows exactly one
state block plus its primitives per submission, which forces one SUBMIT plus one WAIT per GL draw
— measured at 308 ioctls per Quake III frame, roughly 21% of the frame **[HW]**. With the larger ceiling the binding
constraint is `max_command_bytes`, which is what it should be. It is a validation
budget, not a hardware limit; the handler sizes its entry array from
`num_entries`, so a client that does not use the larger budget pays nothing.

Two fence points exist:

| point | advanced by | meaning |
|---|---|---|
| `submit_seq_dma_done` | the IRQ-first ring reaper | the terminal DMA control block has been consumed and the source slot is reusable |
| `submit_seq_render_done` | `FINISH` and display-target `SWAP` only | the fragment pipeline has drained past that sequence |

```c
#define DRM_WILDCAT_WAIT_RENDER		(1u << 0)

struct drm_wildcat_wait {
	__u32 size, flags;
	__u64 sequence;		/* from out_sequence */
	__u64 timeout_ns;	/* bounded wait; 0 = poll once */
};
```

`WAIT` never submits work itself, so a client that wants the stronger boundary
issues `FINISH` and waits on the sequence `FINISH` returned.

With async swap (`swap_async=1`, the default), `SUBMIT_SWAP` queues the
fragment flush, an ordered drain-read and the display-select fill as ring jobs —
the fill as a *held* boundary that the VRT interrupt starts inside vertical
blanking once everything before it has retired — and returns without draining.
`out_sequence` therefore publishes at the present, not at ioctl return: a client
that waits it blocks until the flip lands, and a client that skips the wait gets
the frame's tail time back (about 3.2 ms/frame on Quake III) **[HW]**.

`DOUBLE_BUFFER` takes two flags:

```c
#define DRM_WILDCAT_DOUBLE_BUFFER_ENABLE (1u << 0)
#define DRM_WILDCAT_DOUBLE_BUFFER_HIDDEN (1u << 1)
```

`ENABLE` alone is exclusive and file-owned: a second requester gets `-EBUSY`, and
the mode reverts to the module-parameter default when the owner closes the
device, so a crashed client cannot leave the display double-buffered under the 2D
path. `ENABLE|HIDDEN` is not exclusive: any number
of files may hold it, it never suppresses the 2D scanout path, and a `SWAP` from
such a file is only the render-finished boundary — the display image is never
changed by it. See [§13.8](#138-how-the-three-fit-together) for why hidden draw
exists.

### 13.3.6 The typed command-entry classes

```c
struct drm_wildcat_cmd_entry {
	__u32 type;		/* DRM_WILDCAT_CMD_* */
	__u32 offset_words;	/* word offset within the command stream */
	__u32 words;		/* word count of this entry */
	__u32 flags;		/* must be 0 */
};
```

Each entry declares the class of one contiguous word range. The kernel checks the
range's leading opcode against the class and rejects anything else. Word formats
are [§8](08-command-stream.md); the classes are:

| # | class | contents |
|---:|---|---|
| 1 | `STATE_TRANSFORM` | `0x1d000010` + 16 words (the combined MVP) |
| 2 | `STATE_VIEWPORT` | 7-word viewport + 12-word companion |
| 3 | `STATE_CLIPCULL` | the `0x1c01xxxx` family |
| 4 | `STATE_RASTER` | the `0x1c40`/`0x1c41`/`0x1c81xxxx` family |
| 5 | `PRIM_TRIANGLES` | begin framing + vertices + `0x61c00000` end |
| 6 | `FLUSH_TRAILER` | the 7-word `0x400006` PassThrough trailer |
| 7 | `SYSTEM_BLOCK` | reserved: always rejected |
| 8 | `STATE_VMODES` | the `0x1080xxxx` family (vertex modes / state frame) |
| 9 | `RC_SELECT` | reserved: always rejected |
| 10 | `BDU_LOAD` | reserved: always rejected |
| 11 | `STATE_DEPTH` | framed depth control + the geometry-mode enable |
| 12 | `STATE_FRAGMENT` | scissor, alpha/depth, blend, RGBA mask, framebuffer mode, geometry mode |
| 13 | `STATE_TEXTURE` | sampler bind/unbind, both units |
| 14 | `STATE_POLYOFFSET` | the Cougar polygon-offset registers |
| 15 | `STATE_PRIM_RASTER` | the complete framed point/line state |
| 16 | `PRIM_POINTS` | native point list |
| 17 | `PRIM_LINES` | native independent line list |
| 18 | `STATE_TEXCOORD` | per-unit texture matrix and texgen selectors: 44 words for two units, 22 for the one-unit texgen form |
| 19 | `PRIM_TRIANGLES_ATTR` | the per-attribute triangle list (the only way to carry two coordinate sets) |
| 20 | `STATE_MODELVIEW` | `0x1d022010` + 16 words; required beside fog |
| 21 | `STATE_POLYSTIPPLE` | polygon raster mode + the 32-word mask (43 words with a mask, 10 for the disable form) |
| 22 | `STATE_MULTISAMPLE` | the exact 43-word multisample frame |
| 23 | `STATE_CLIPPLANES` | `0x10854018` + 24 floats (six user clip planes) |
| 24 | `STATE_LIGHTS` | `0x10860000 \| n`, n = 22 × lights rounded to an even multiple of 22, 1..32 lights |
| 25 | `STATE_MATERIAL` | 21 words (both faces) or 40 (two-sided) |
| 26 | `STATE_NORMALMATRIX` | `0x1082a009` + 9 floats |
| 27 | `STATE_LIGHTSTAGE` | 13 words: the Cougar lighting stage inside its PassThrough envelope |
| 28 | `PRIM_QUADS` | native quad list |
| 29 | `PRIM_QUAD_STRIP` | native quad strip |
| 30 | `PRIM_POLYGON` | native `GL_POLYGON` |
| 31 | `PRIM_QUADS_ATTR` | the per-attribute stream under the quads' header (two units on a filled quad list) |
| 32 | `PRIM_QUAD_STRIP_ATTR` | the per-attribute stream under the quad strip's header |
| 33 | `PRIM_TRIANGLE_STRIP` | native triangle strip, framed like a triangle list: 3 to 511 vertices ([§9.9.7](09-geometry-engine.md#997-triangle-strips-and-fans)) |
| 34 | `PRIM_TRIANGLE_FAN` | native triangle fan, the same framing |
| 35 | `PRIM_LINE_STRIP` | native line strip ([§9.9.8](09-geometry-engine.md#998-points-and-lines)) |
| 36 | `PRIM_LINE_LOOP` | native line loop; one longer than a packet is the client's to send as strips |
| 37 | `PRIM_POLYGON_EDGE` | the edge-flagged non-`FILL` polygon ([§8.11.1](08-command-stream.md#8111-the-edge-flagged-polygon)) |

Classes 7, 9 and 10 are permanently reserved so a bring-up client that tries to
submit its own system block, render-context select or BDU load fails closed.

### 13.3.7 The remaining ioctls

**TARGET** binds either the display target or a bounded view of the
one kernel-owned offscreen reservation. No address, handle or command word
crosses: `OFFSCREEN` chooses width and height and the kernel derives pitch and
base. Selection is file-owned and globally exclusive; closing the owner or
binding `DISPLAY` returns it to the display target. A bind never changes the
display buffering of the file that holds it: the exclusive double-buffer owner
and a hidden-image holder keep their buffering across an `OFFSCREEN` excursion
([§12.3.8](12-buffers-and-presentation.md)). `DISPLAY_IMAGE` (width and height
zero) changes no binding: it names which display image the exclusive owner's
draws, clears, copies and plain readbacks go to — the displayed one with
`DRM_WILDCAT_TARGET_FRONT`, otherwise the drawn one
([§12.3.9](12-buffers-and-presentation.md)).

**MSAA** owns or releases the native-window multisample store and
resolver: `samples` is 4, 8 or 16 to enable and 0 to disable, every other field fixed
zero. Eight and sixteen samples are accepted only while the store fits BAR0 in the live
mode ([§10.15.5](10-fragment-pipeline.md)). The kernel derives every address from the high tail of BAR0 and restores
all saved routing on release or file close.

**CLEAR** is a kernel-built full-drawable
fragment clear that follows the current 3D draw target, including the hidden
image of a double-buffered window:

```c
struct drm_wildcat_clear {
	__u32 size, flags, buffers, color, depth, color_mask;
	__u64 out_sequence;
	/* STENCIL only; both zero without the bit */
	__u32 stencil, stencil_mask;
};
```

`buffers` is `COLOR|DEPTH|STENCIL`; `depth` is UNORM32, where `UINT32_MAX` maps
exactly onto the vendor's `0xffffff00` maximum. `flags` carries
`COLOR_MASK_VALID` (distinguishing a real all-zero mask from a legacy full-mask
request) and `ALPHA_BUFFER`. It covers the complete drawable; scissored clears
stay a userspace fallback.

**TEXTURE** carries `ALLOC` / `UPLOAD` / `READBACK` / `FREE` over the card's
separate texture address space. `ALLOC` is a real block allocator over
`tex_pool_bytes` — best fit, split from the low end, coalescing on free — and
returns `-ENOSPC` when the pool is full. Extents must be powers of two up to
2048 (the sampler's configuration register carries only log2 of each). `level`
selects the bank. Allocations are owned by the file that made them
and released on close. `data` is a canonical R,G,B,A byte sequence in ascending
address order, rows top-first — endian-neutral by construction. An `UPLOAD` of a 2D map
may load only a band of rows (`y`, `rows`) or a rectangle with a source row stride
(`x`, `cols`, `stride`); the engine takes the band as the load command's
height word `rows << 16 | y` and the columns as its width word `cols << 16 | x`. A client
built before those fields declares the shorter `size` and gets zero for all of them.
Details are [§11](11-textures.md).

**MIPMAP** generates a complete 2D RGBA8 mip chain from level 0 on the card. The
caller passes the level-0 extent, the level count (at most 12) and the texture address
of every level; each address must name one of the caller's own maps with the expected
extent, and an unsupported shape returns `EINVAL` before any engine submission
([§11](11-textures.md)).

**X11** is how an X server authorises its direct-rendering clients. `REGISTER`,
`GRANT` and `REVOKE` are current-master-only: `REGISTER` names an open primary-node fd
in the server's own fd table and returns a cookie that is never reused; `GRANT` lets
that file request exclusive double buffering (it does not enable it); `REVOKE` stops an
existing exclusive owner synchronously. `QUERY` reports only the calling file's
`REGISTERED`/`GRANTED`/`EXCLUSIVE` flags. Master loss, master close and client close
revoke the permission
([§12.10.7](12-buffers-and-presentation.md#12107-x11-permission-and-snapshot-presentation-abi-1107)).

**READBACK** returns a rectangle of the 3D render target to host memory: flag
zero serves the colour target (canonical XRGB8888, or ARGB8888 when destination
alpha was stored), `READBACK_DEPTH` returns one native-endian raw depth word per
sample, `READBACK_STENCIL` one 8-bit stencil value per sample. The two depth
flags are mutually exclusive. The caller must have drained its own rendering
first (`SUBMIT_FINISH` + `WAIT_RENDER`); the ioctl drains the ring and waits for
the engine to go idle, but it cannot know which draws the caller cared about. A render-node
file may read back only the target it bound itself.

**ZS_WRITE** is the inverse of a depth readback: host depth words, in exactly the
encoding `READBACK_DEPTH` returns, written into the selected target's depth plane over a
rectangle, so a readback handed straight back writes the plane unchanged. `flags` must be
`ZS_WRITE_DEPTH`; stencil is not written. It is the only engine path that writes depth from
the host, which is what a client needs to hand depth back to the engine after drawing in
software. The conversion is done by a Tomcat overlay that the kernel makes resident for the
write ([§10.5.4](10-fragment-pipeline.md#1054-depth-write)), and the feature bit is advertised
only while that is possible.

**COPY** copies a rectangle of the bound colour target onto itself
through the vendor's native engine copy. Source and destination are the same
drawable and image; the kernel picks the walk direction so an overlapping copy
never reads a pixel it has already written. `zoom_x`/`zoom_y` are signed 12.19 factors,
`WC_COPY_ZOOM_ONE` = `0x00080000`, and zero means 1.0. A zoomed copy must be
disjoint from its source. The ioctl drains the ring first and materializes an
armed fast-clear tag before it reads or writes the colour planes.

**ACCUM** names a typed accumulation operation, a rectangle in
bottom-origin target coordinates, and one already-translated IEEE-754 binary32
operand:

| `op` | value | `factor_bits` carries |
|---|---:|---|
| `CLEAR` | 0 | zero (four signed-16 clear words are used instead) |
| `LOAD` | 1 | value × 0.50194544 |
| `ACCUM` | 2 | value × 0.50194544 |
| `RETURN` | 3 | value × 1.9922483 |
| `MULT` | 4 | value |
| `ADD` | 5 | value × 127.99609 |

`CLEAR` carries four signed-16 words produced by
`round(clamp(c,-1,1) * 32767)`. `RETURN` alone carries the canonical AARRGGBB
byte write mask. `context_cookie` distinguishes live GL contexts that share one
DRI file: `CLEAR`/`LOAD` may replace another cookie's complete store, incremental
operations may consume only their own, and `ACCUM_RELEASE` drops ownership with a
zeroed request and issues no hardware command. Return 0 is a render-finished
boundary. The scale factors are the ratios 32767/65280, 65280/32767 and 32767/256 between the
accumulation word and the 8.8 colour path ([§10.18](10-fragment-pipeline.md#1018-the-accumulation-buffer)).

**FB_TRANSFER** is a master-only diagnostic transfer through the
vendor's framebuffer PM engine path, selecting one Cougar/region segment.
`QUERY` returns one complete, rotated, alias-free physical address period per
region. Transfers keep the vendor's 8 KiB allocation-derived alignment, 512-word
minimum and 8192-word maximum, and a single packet must not cross a 65536-word
address window — the same transfer succeeds on both sides of such a boundary but
not across it **[HW]**.

**The render-node and compositor ioctls** — `GEM_CREATE`, `GEM_MMAP_OFFSET`,
`RENDER_TARGET`, `TEXCOPY`, `SNAPSHOT`, `PRESENT_COPY` and `SCANOUT_LEASE` — exist for a
Wayland client and its compositor. Their structures, rules and return codes are
[§12.12](12-buffers-and-presentation.md#1212-render-node-clients-and-a-compositor), and the
engine copy behind `TEXCOPY` and `SNAPSHOT` is
[§11.14.6](11-textures.md#11146-the-engine-copy-into-a-texture-and-its-width-limit).

## 13.4 The submission and validation flow, end to end

`wildcat_submit_draw()` in `drm-wildcat/wildcat_main.c`:

1. **Snapshot the caller's own target** under `dma_mutex` —
   `wc_3d_target_for_locked(wc, file)`, not whatever is programmed at this instant,
   because another file may hold the engine before the draw is queued — together with
   `target_generation` and whether this file owns an active MSAA lifetime.
2. **Bounds-check the request**: `clear_color` must be zero; `command_words` in
   `1..WC_SUBMIT_MAX_WORDS`; `commands` non-null and 4-aligned; `num_entries` in
   `1..DRM_WILDCAT_SUBMIT_MAX_ENTRIES`.
3. **Copy in.** The entry table uses `kvmalloc_array` — the count is
   client-controlled and 1024 entries is 16 KiB, so a `vmalloc` fallback is the
   right robustness trade. The command copy stays `kmalloc`: it was briefly
   `kvmalloc`'d, and a 4000-triangle single-draw frame went from 3.65 to 19.7 ms
   because a ~96 KiB `vmalloc` per submission costs page-table setup and a TLB
   flush every time **[HW]**.
4. **Validate per entry** with `wc_check_cmd_entry()` (about ninety checks),
   carrying a `struct wc_cmd_validation` across the stream: the running word
   cursor, the expected vertex mode, the required execute-function image, the
   live texture vertex-mode bits, the multisample control word.
5. **Validate the whole stream**: the entries must exactly tile it
   (`validation.cursor == words`), no vertex-mode expectation may remain
   outstanding, and the last entry must be `DRM_WILDCAT_CMD_FLUSH_TRAILER`.

   ```c
   if (validation.cursor != words ||
       validation.expected_vertex_mode ||
       entries[a->num_entries - 1].type != DRM_WILDCAT_CMD_FLUSH_TRAILER) {
   ```
6. **Authorize, then queue**, in `wc_3d_submit()` under one lock:
   - a scanout-lease producer whose last frame is still waiting for the compositor
     blocks until it is presented
     ([§12.12.5](12-buffers-and-presentation.md#12125-the-scanout-lease-a-producer-draws-straight-into-the-hidden-image));
   - a changed `target_generation` refuses the draw, because the plan it was validated
     against is gone;
   - `wc_3d_display_write_allowed_locked()` refuses a file that may not write the
     destination ([§12.10.5](12-buffers-and-presentation.md#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path));
   - `wc_3d_select_target_locked()` programs the file's own destination;
   - **an armed fast-clear tag is materialized.** On this silicon a single primitive
     submitted while `CG_FASTCLREN` is armed destroys the *whole* tag plane, not just
     the pixels it covers: with `fastclear=1`, every offscreen probe leaving an undrawn
     background read that background back black **[HW]**. The vendor never hits this
     because its per-primitive path drains the tag before geometry reaches the engine;
     this submission path has no per-primitive hook, so it retires the tag before the
     draw. The materialize fill runs with `CG_IMGWRTMASK` = 0, so it expands only
     still-tagged pixels;
   - the kernel prepends its first-use context (on the first draw), the dynamic
     preamble, the depth-visibility reset and the execute-address table into a ring
     slot, appends the validated client copy, and links the control block into the DMA
     chain.
7. **Completion** is reaped by the IRQ (with a process-context poll fallback),
   advancing `submit_seq_dma_done`.

Every refusal is counted by site so a client that fails every draw does not need
the log:

```c
seq_printf(m, "draw_rejects      entry %u, tail %u, build %u; last: index %u type %#x hdr %#08x ret %d\n", ...);
```

The human-readable line is `drm_warn_once`, and it names the entry index, its
type and flags, the offending header word, the return code and the live target's
extent — because a client holding a stale scanout size builds a viewport whose
window-extent word cannot match `target->window_extent`, and then every draw is
rejected for a reason that is not a malformed stream.

## 13.5 Instruments: the debugfs files

Twelve files under `/sys/kernel/debug/dri/N/` are registered from
`wildcat_debugfs_list[]`, and `wildcat_two_pipe.c` adds one more of its own:

| file | reports |
|---|---|
| `wildcat_state` | the driver's own bookkeeping: fast-clear arm/retire counts and owner, `double_buffered`, `display_image`/`draw_image`, the double-buffer owner, `hidden_draw_files`, MSAA active/owner/`msctrl`/store layout, accumulation owner and cookie, `img0`/`img1` offsets, swap counters (total, per image, skipped-undrawn, async VRT/forced/hold, worker runs, hold waiters, ISR time, vblank hits/misses), IRQ counts, thermal state, wait counts and time, the swap time breakdown, `scanout_writes`, and texture-pool residency |
| `wildcat_misr` | arms and reads `WC_MISR` (`0x80c8`) four consecutive times, keeping the vendor's `0x3fffffff` mask and its flush read; prints `display_image`/`draw_image` first |
| `wildcat_engine` | `CG_GSR` routing, then per Cougar: `CG_CSR` (idle / request-error / request-data), VRT and paused-DMA state, `LAST_VALID_HEADER` decoded to an opcode name, `CG_MVDRAWSTAT`, `CG_FRMLN` decoded to half-line and frame, scanout-timestamp query counters, and the request-FIFO state |
| `wildcat_recover` | the recovery worker's attempts, successes and last result; `wedged`, `CG_CSR`, `PY_CSR`, DMA ctrl/cur/next with a "the chain is not advancing" hint, ring-full waits and timeouts, the draw-rejection counters, and PCI command-register state; optionally the lifecycle capture. With `unwedge=1`, reading it queues the recovery worker. While the engine is wedged or recovering it suppresses its register reads |
| `wildcat_msaa_probe` | the staged multisample bring-up ladder (`msaa_probe`) |
| `wildcat_texcopy_probe` | one engine framebuffer-to-texture copy into a private 128×128 allocation (needs `texcopy_probe=1`) |
| `wildcat_zswrite_probe` | the host depth write against the display target's depth plane, swapping the Tomcat overlay at run time (needs `zswrite_probe=1`) |
| `wildcat_thermal_probe` | the LM75 channel and its interrupt arming |
| `wildcat_display` | a stable snapshot of the display registers, taken under the same producer exclusion as a gamma load; reads only registers already known to be safe and changes no routing |
| `wildcat_health` | RAM-only status for tools that hold a user BAR mapping: it reads no register and queues no recovery, so it is safe after a wedge |
| `wildcat_dmatrace` | the DMA event trace kept in memory, and the copy frozen at a wedge; RAM only |
| `wildcat_head1_edid` | head 1's raw EDID (block 0 and its first extension) over the read-only head-1 DDC adapter; `ENXIO` when no display is present there |
| `wildcat_heads` (with `dual_head=1`) | the two heads' state; without `dual_head` the same slot is `wildcat_two_pipe`, a lab file that switches the board between the one-pipe and two-pipe topologies |

Design notes worth carrying to another OS:

- `wildcat_state` exists because **which image is being displayed is readable
  from no register**: display selection is a control-plane fill, so the driver's
  bookkeeping is the only account of it. Without it, a userspace grab of "the
  front buffer" cannot know which plane that is, and the back buffer is
  legitimately half-drawn at any instant **[VENDOR]**.
- `wildcat_misr` deliberately does **not** re-route or vertical-blank-bracket its
  reads. Both were tried: the routed read never went valid, and bracketing broke
  frame atomicity, taking a cold signature capture from two distinct signatures
  to three **[HW]**.
- `wildcat_engine` is the instrument that makes a wedged FIFO name the command
  word that wedged it. `CG_CSR` and `LAST_VALID_HEADER` are plain reads under
  whatever routing is already programmed, so the default read touches no
  register. Opcode names come from the Solaris `jfbdaemon` validator's
  `process_cougar`; an opcode with no name in any read binary stays numeric
  **[VENDOR]**:

  ```c
  static const char *wc_cougar_opcode_name(u8 op)
  {
  	switch (op) {
  	case 0x11: return "Rectangle2D";
  	...
  	case 0x5a: return "PassThrough";
  	case 0x61: return "LoadRasterizationRegisters";
  	...
  	}
  	return NULL;
  }
  ```
- The `0x61`–`0x64` bank loads are decoded further: bit *n* of the low 24 bits
  selects the *n*-th register of that bank's 24-register window, so the word
  count is `popcount(mask) + 1` and the payload is in ascending register order.
  Register indices print numerically because most of the window has no name in
  any read binary.
- `wildcat_recover`'s lifecycle capture reads its register set **twice and
  diffs** it. A field that differs between two back-to-back reads is either
  genuinely live or is not state at all, and either way cannot be restored by
  writing the saved value. Tier 2 (`lifecycle=2`) reads offsets the vendor's save
  list cites but which have never been read on this board; each is announced
  before it is touched, because a bus error on BAR1 is a kernel panic, not an
  error return **[HW]**.

## 13.6 The Mesa Gallium driver

### 13.6.1 Where it sits

The driver renders with **softpipe** and allocates its window-system buffers through one of
two software winsys: the generic KMS dumb-buffer winsys on a primary node, and its own GEM
winsys on a render node. It does not use LLVM. The whole native path is a
**draw-module `vbuf_render` backend**: Gallium hands a driver pre-transform
vertex buffers plus a vertex shader, the hardware needs finished positions, and
the draw module's `vbuf_render` interface is exactly that hand-off point — which
softpipe already feeds. So the change is *where* the draw module sends its
output.

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_draw.c */
void
wildcat_draw_init(struct pipe_context *context)
{
   wildcat_vbuf_install(context);
}
```

`draw_vbo` is nevertheless hooked, for a different reason: hardware transform and
lighting has to sit *above* the draw module, because the backend only ever sees
vertices the draw module has already transformed. A draw the geometry engine
cannot take is handed straight back to the saved hook.

`wildcat_vbuf_need_pipeline()` returns true unconditionally, so every primitive
goes through the draw pipeline and fans, strips and quads arrive at the backend
already decomposed into triangle lists at no driver cost. Immediate mode, vertex
arrays and `glDrawElements` therefore arrive in the same shape; indices are
expanded while packing the primitive packet, which is what the hardware's packed
vertex mode wants anyway. Native points, lines, line strips and loops, n-gons, triangle strips and triangle fans are the exception, selected through
`wildcat_cs_set_primitive_raster()`, `wildcat_cs_set_ngon()` and `wildcat_cs_set_prim_class()`.

`wildcat_vbuf_install()` installs only when the DRM fd is valid and `GET_INFO`
advertises `FEATURE_SUBMIT`; otherwise it logs and keeps the softpipe path. It
hooks, in order: `create_vs_state`, `delete_vs_state`, `delete_fs_state`,
`texture_map`, `blit`, `flush_resource`, `flush`, `clear`, `accum`, `draw_vbo`,
`set_framebuffer_state`, `set_polygon_stipple`, `set_sample_coverage`, and the
screen-level `flush_frontbuffer`. It also calls
`draw_enable_line_smooth(draw, false)` and
`draw_wide_line_threshold(draw, 1e7)`, because the hardware has native line width
and non-multisample AA line state, and — when the kernel and the knob both allow
hardware stipple — `draw_enable_poly_stipple(draw, false)`.

Two more stages are switched per draw in `wildcat_draw_vbo`, each only on a change (the setters
flush) and each put back around every softpipe divert: the offset stage
(`draw_enable_poly_offset_fill`) is out while the Cougar offsets FILL faces, so a CPU-transformed
triangle is offset once, not twice; and the line stipple stage (`draw_enable_line_stipple`) is out
for a stippled, non-smooth `GL_LINES` draw without multisampling, which the Cougar stipples itself
([§10.14.2](10-fragment-pipeline.md#10142-lines)). `WILDCAT_LINE_STIPPLE_HW=0` keeps the stipple
stage for every stippled line.

### 13.6.2 File roles

| file | role |
|---|---|
| `wildcat_screen.c` / `.h` | `pipe_screen` interception: renderer strings, capability overrides, the saved softpipe fallbacks, the scanout-size cache |
| `wildcat_context.c` / `.h` | creates the softpipe context and calls the four per-subsystem init hooks |
| `wildcat_draw.c` | one call: `wildcat_vbuf_install()` |
| `wildcat_vbuf.c` | the whole native path (about 17 900 lines): the `vbuf_render` backend, the intercepted `pipe_context` hooks, the fixed-function readers, the texture residency cache, the fast packer, the divert gate and the counter census |
| `wildcat_cs.c` / `.h` | the command-stream layer: the circular arena, batching, per-block state deltas, feature and ABI-minor gating, and every ioctl wrapper |
| `wildcat_3d_client.h` | the vendored portable emitter (word formats, entry table) |
| `wildcat_cougar_regs.h` | the vendored Cougar register map and named opcode/mode vocabulary |
| `wildcat_resource.c`, `wildcat_transfer.c`, `wildcat_state.c`, `wildcat_fence.c` | deliberate interception seams, kept separate so each subsystem could move to native emission independently; only draw is actually implemented |

The winsys (`mesa/src/gallium/winsys/wildcat/drm/`) picks the allocator by node, and it has
to: the generic `kms-dri` winsys allocates every display target with `MODE_CREATE_DUMB`, a KMS
ioctl that DRM refuses to a render node, and a Wayland client cannot be authenticated to
reach the primary node. So a render fd gets `wildcat_gem_sw_winsys.c`, which allocates
through `GEM_CREATE` and `GEM_MMAP_OFFSET` and shares through PRIME, while a primary fd keeps
`kms-dri`. Then one discovery ioctl:

```c
/* mesa/src/gallium/winsys/wildcat/drm/wildcat_drm_winsys.c */
struct pipe_screen *
wildcat_drm_screen_create(int fd, const struct pipe_screen_config *config)
{
   struct drm_wildcat_get_info info = {0};
   bool render_node = wildcat_fd_is_render_node(fd);
   struct sw_winsys *winsys = render_node ? wildcat_gem_create_winsys(fd)
                                          : kms_dri_create_winsys(fd);
   struct pipe_screen *screen;
   bool have_info;

   if (!winsys)
      return NULL;

   info.size = sizeof(info);
   have_info = drmIoctl(fd, DRM_IOCTL_WILDCAT_GET_INFO, &info) == 0;
   if (!have_info) {
      /* A kernel older than features2 takes only its own size. */
      memset(&info, 0, sizeof(info));
      info.size = offsetof(struct drm_wildcat_get_info, features2);
      have_info = drmIoctl(fd, DRM_IOCTL_WILDCAT_GET_INFO, &info) == 0;
   }
   have_info = have_info && info.abi_major == DRM_WILDCAT_ABI_MAJOR;

   screen = wildcat_screen_create(winsys, config, fd,
                                  have_info ? &info : NULL);
   if (!screen)
      winsys->destroy(winsys);

   return screen;
}
```

The uAPI header comes from the installed `xvr-1200-drm-dev` package (the `xvr-1200-drm`
pkg-config dependency in `mesa/src/gallium/meson.build`); Mesa carries no copy.

A mismatched *major* silently falls back to the softpipe bootstrap; a mismatched
*minor* is handled feature by feature in `wildcat_cs_init()`.

### 13.6.3 Capability overrides

`wildcat_screen_create()` builds a softpipe screen, saves its `destroy`,
`context_create` and `is_format_supported`, then overrides:

| capability | value | reason |
|---|---|---|
| `vendor_id` / `device_id` | `0x3d3d` / `pci_device_id` | the real PCI identity |
| `accelerated` | follows the native mode | `GLX_MESA_query_renderer` must say "yes" only when native submission is active |
| `legacy_fixed_function_api` | true | the whole API contract; see below |
| `video_memory` | `tex_pool_bytes >> 20` (128 MiB here) | only when accelerated and `GET_INFO` answered. Softpipe's inherited value describes **host RAM** — it reported 16,231 MiB on this board — so a GL application sizing its texture budget from it would be wildly wrong. This is the addressable texture pool, not a sum of the framebuffer, texture and display-list pools ([§1.5](01-hardware-overview.md)) |
| `query_memory_info` | false, and the screen hook is cleared | the ATI/NVX free-memory extensions are declined outright rather than answered from host RAM; the driver has no pool-aware free-memory query yet |
| `glsl_feature_level`, `glsl_feature_level_compatibility`, `essl_feature_level` | 0 | softpipe's shader support is an implementation detail of Mesa's fixed-function lowering |
| `compute` | false | no compute silicon |
| `npot_textures` | false | the sampler describes extents as log2 |
| `shader_stencil_export` | false | the native fragment path does not consume Gallium's shader stencil output; advertising softpipe's makes the state tracker lower `glDrawPixels(GL_STENCIL_INDEX)` to a sampled export shader whose output the backend ignores |
| `texture_shadow_map` | false | the vendor driver exposes GL 1.3 and does not advertise `ARB_shadow`; Mesa uses this as the gate for both GL 1.4 and 1.5 |
| `max_texture_2d_size` | 2048 | `wc3c_tex_extent_valid()` accepts only a power of two up to 2048 per dimension — a hardware limit **[VENDOR]**. Inheriting softpipe's 65536 made a conformance test ask the kernel for a 16 GiB mapping |
| `max_texture_cube_levels` | 12 | each face is its own 2D map |
| `max_texture_3d_levels` | 8 | a 3D texture is one map, so the per-map upload ceiling bounds it as a volume: 128³ × 4 = 8 MiB fits, 256³ × 4 = 64 MiB does not |
| `shader_caps[*].max_texture_samplers` / `max_sampler_views` | 0, except FRAGMENT = 2 | the fixed-function API and the hardware both have two units; `glActiveTexture` must reject every selector above unit 1 |

The renderer string names the exact path in use, which is what makes a
misconfiguration visible in `glxinfo`:

```c
if (wildcat->have_drm_info &&
    (wildcat->drm_info.features & DRM_WILDCAT_FEATURE_SUBMIT) &&
    wildcat_native_mode() != WILDCAT_NATIVE_OFF)
   return "Wildcat 4 / XVR-1200 (native draw submission)";
if (wildcat->have_drm_info &&
    (wildcat->drm_info.features & DRM_WILDCAT_FEATURE_GEOMETRY_UCODE))
   return "Wildcat 4 / XVR-1200 (geometry firmware; softpipe bootstrap)";
if (wildcat->have_drm_info)
   return "Wildcat 4 / XVR-1200 (DRM ABI; softpipe bootstrap)";
return "Wildcat 4 / XVR-1200 (softpipe bootstrap)";
```

`is_format_supported()` declines every `sample_count > 1`, so multisample FBOs
stay honest. The 4× native-window configuration is exposed through a separate
`is_native_window_msaa_supported()` callback that requires `FEATURE_MSAA4`, `sample_count == 4`, `double_buffered`, an XRGB colour format
and a Z16/Z24/Z32/none depth format.

**The scanout-size cache.** The kernel's render target is whatever the CRTC
displays, and it validates the client viewport's window-extent word against it,
so the target is not the driver's to choose. `wildcat_screen_scanout()` asks the
kernel again while the size is still unknown (a client may create its screen
before doing its own mode-set), and `wildcat_screen_invalidate_scanout()` drops the
cache when a new or resized display framebuffer disagrees with it — at the bind, again
before its first native draw, and once more after its first window-system flush, because
X may commit a fullscreen mode only then
([§12.2.4](12-buffers-and-presentation.md#1224-placing-a-gl-framebuffer-inside-the-target)). A
stale value makes the kernel reject every stream; one game hit exactly this by
creating its screen and then setting a 640×480 mode **[HW]**.

### 13.6.4 The fixed-function readers

The driver never guesses fixed-function state. It **reads** it out of the
programs Mesa generates for that state, and each reader follows the same safety
pattern:

- **The vertex transform** is read from the vertex program's tokens rather than
  by interpreting the program. A recognised program is still interpreted **once**
  and the two maps compared field for field before the reader is trusted for it;
  a disagreement *poisons* that program for the context's life and the
  interpreter keeps serving it. The checked set is a small per-context table
  keyed by token allocation plus shape (`WC_HWTL_CHECKED_MAX` = 8). This took
  Quake III from 29.5 to 32.3 fps **[HW]**. `WILDCAT_DUMP_VS=1` prints a new
  shader's shape; `WILDCAT_HWTL_READ=0` gives a same-build A/B.
- **A point-size tail** does not stop the reader. With `GL_POINT_DISTANCE_ATTENUATION` set,
  ffvertex appends `build_pointsize` to every program: the eye distance, the attenuation, and a
  clamp into `OUT[PSIZE].x`. yquake2 sets it globally. A triangle draw never reads that output, so
  when a program has a PSIZE output and no FOG output, instructions after the transform chain that
  write only temporaries or PSIZE are skipped. Nothing accepted reads those temporaries: copies read
  inputs, and the fog chain, which starts with the same `MUL`, is not looked for. Quake II's
  interpreter probes fell from 11,627 to 6 per run, and all six programs agreed **[HW]**.
- **The edge-flag copy** does not stop either reader. With per-vertex edge flags st opens the
  program with `MOV OUT[e].x, IN[m].xxxx` into the EDGEFLAG output, ahead of the transform chain
  (`nir_lower_passthrough_edgeflags`). The readers take that one instruction as the edge flag's map
  (x from the input's x) and count the chains without it; the interpreter, which copies all four
  channels of an output, is compared on the written channel only. Before this, every edge-flagged
  draw under a new matrix ran the interpreter: 400 such octagons a frame cost 53.6 against 27.2 ms
  **[HW]** ([§9.9.5](09-geometry-engine.md#995-edge-flags-and-long-polygons)).
- **A lit vertex program** carries lighting code, which the token reader refuses. A lit draw needs
  only the input count, the position map and plain-copy texture coordinates; the colour is the
  engine's own lighting. So `wc_hwtl_recognise_lit` reads them directly:
  - the position is the MVP rows the semantics table recorded (`STATE_MVP_MATRIX_TRANSPOSE`, one
    uniform per row) applied to the position input;
  - a texture coordinate is accepted only as a plain `MOV OUT, IN`.

  The same verify-once rule applies, with the colour excluded from the comparison. Before this,
  every new constant buffer (each object's own modelview) re-ran the interpreter: planet ran ~27,000
  probes a run, about 45% of its cycles. With the lit read it reaches the 75 Hz vblank cap
  **[HW]**. `WILDCAT_HWTL_READ_LIT=0` interprets lit programs again.
- **Vertex arrays** are decoded rather than refused. Every format Mesa can fetch as floats is
  decoded (`wc_hwtl_generic_fetch` beside the listed fast decoders), and the decoder is chosen before
  anything is emitted, so a format nothing can fetch is a fallback, never a dropped draw. A
  four-component position is taken when every w in the draw is 1 (`wc_hwtl_position_w_is_one`).
  Multi-draws, primitive restart and instancing loop natively (`wildcat_hwtl_draw_multi`); a
  sub-draw the engine path declines goes back to the draw module on its own. The scissor the
  engine path sends is GL's scissor intersected with the viewport, since the engine clips to the
  framebuffer only.
- **Points and lines** take the same path when unlit: `GL_POINTS`, `GL_LINES`, and line strips
  and loops under their own begin headers, packed in draw order
  ([§9.9.8](09-geometry-engine.md#998-points-and-lines)). Lighting, texgen, two units, clipping,
  multisampling, smooth points, sprites, per-vertex sizes, stippled strips and loops, per-vertex
  `GL_FLAT` lines and wide ones in a sub-framebuffer viewport keep the draw module.
- **Texture coordinates** are each read as an affine map of the vertex inputs. A map whose q row
  varies (a projective texture matrix), or a four-component texcoord array whose q reaches the output,
  is sent as the projective `(s, t, r, q)` on one 2D unit and divided per fragment
  ([§8.10.4](08-command-stream.md#8104-the-four-component-coordinate-is-projective-not-two-pairs));
  two units, lighting, fog, user clip, multisampling and polygon mode keep the divide at the vertex,
  which is exact only while q is constant across a primitive. A map of the position alone (object- or
  eye-linear generation, any texture matrix folded in) goes to the engine as object-linear planes, and a
  map of the vertex texcoord alone as a live texture matrix
  ([§9.16.3](09-geometry-engine.md#9163-planes-and-matrices)); a map that mixes the two stays in the
  packer.
- **The fragment environment** — the texture environment, fog scale/bias/colour,
  the `glBitmap` shape, the second-colour and two-sampler shapes — is recognised
  from token-exact program shapes and their constant buffers, not inferred from
  GL state the driver does not see.
- **Texgen** is recognised from the shader shape and verified against the
  interpreter on the entry's constant buffer, with the key hashing that buffer so
  a cache hit serves the same matrices.
- **Lighting** parameters are recovered through `struct wc_vs_semantics`, a
  recorded map of the program's `STATE_LIGHT_*` parameter slots, captured at
  `create_vs_state` time.

The CPU fixed-function transform executor (`wc_ffl`, counters `wc_ffl_runs` /
`wc_ffl_verts` / `wc_ffl_poisoned`) is the fallback when a program is not
recognised; `WILDCAT_FFL=0` disables it. It replaces the draw module's interpreter with a C
transcription of ffvertex's formula in two forms:

- the lit forms the engine refuses;
- **attenuated points**: the position, colour-0 and texcoord copies, and `build_atten_pointsize`
  (`d = |eye z|`, `size·rsq(a + d·(b + d·c))` clamped to `[min, max]`), from the
  `STATE_POINT_ATTENUATION` and `STATE_POINT_SIZE_CLAMPED` slots the semantics table records.
  These are yquake2's particles, which the hardware T&L path declines for their per-vertex size.
  Under `GL_CLAMP_VERTEX_COLOR` the colour copy is saturated, as the interpreted variant's is
  (measured: input 1.07, interpreter 1.0).

Either form runs beside the interpreter for its first four calls and is poisoned on any
disagreement. For a point program the unwritten `PSIZE.yzw` channels are excluded from that
comparison.

### 13.6.5 The command-stream layer

`struct wildcat_cs` owns one stream buffer (`WILDCAT_CS_MAX_WORDS` = 32768
words), its typed entry table, the kernel-shaped copy of that table, and a
circular DMA arena.

**The arena is a ring, not a buffer.** A single command buffer object forces a
rendezvous with the engine on every submission — the client cannot refill it
until the DMA has finished *reading* it — which cost 7.6 ms of a 45 ms Quake III
frame **[HW]**. Nothing needs that wait: every kernel path that must observe
queued draws drains the ring itself, and the DMA ring applies its own
backpressure. So each submission takes exactly the words it needs from a circular
arena, with a 256-entry fence FIFO recording which source-consumed sequence owns
which span. A ring of *whole* buffers does not help: each needs a full maximal slot, so 1 MiB
holds eight, and 94.8% of submissions still stalled **[HW]**. The default arena is 1024 KiB
(`WILDCAT_CS_ARENA_MAX_WORDS` = 262144 words).

**Cross-draw batching** (`WILDCAT_BATCH`, default on) lets `wildcat_cs_begin()`
append another complete state block to a stream that already holds committed
primitives, so one submission carries many GL draws: 154 submissions per Quake
III frame collapse to 7.4, and one 4000-triangle frame split into 154 draws goes
from 9.21 to 5.40 ms **[HW]**. Every path that must observe those primitives —
`FINISH`, `SWAP`, `CLEAR`, `READBACK`, every texture operation — flushes first,
so the batch is invisible to the rest of the driver.

**Per-block state deltas** (`WILDCAT_STATE_DELTA`, default on): the core block —
transform, viewport, clip/cull, raster, vertex modes, about 24 typed entries and
100 words a draw — depends only on `struct wildcat_cs_core_key`:

```c
struct wildcat_cs_core_key {
   uint32_t width, height, execute_function, stream_tex_bits;
   bool transform_valid, modelview_valid, texgen_enabled;
   float transform[16], modelview[16];
   struct wc3c_cull_state cull;
   struct wc3c_primitive_raster_state primitive_raster;
};
```

When the key matches what this batch already emitted, the core block is skipped
and only the texture-to-end sections go out — or nothing, when the texture and
fragment state match too. The kernel validator carries state across a batch and
checks a primitive against it, which is what makes that legal. The *rare* blocks
always force a full emission: MSAA, n-gons, polygon offset, polygon stipple,
lighting, clip planes and texgen (`wildcat_cs_rare_state_live()`). A client whose
core state moves on every draw pays nothing: after `WILDCAT_CS_MEMO_STREAK` (8)
consecutive full emissions the memo stands down until the next batch. Counters
`begin_full` / `begin_partial` / `begin_skipped` report the split.

**Persistent Cougar registers must be claimed, not assumed.** Cougar register 7's
stipple field, `CG_DLCTRL`'s ROP and the two texture combiner records have no
per-process lifetime: they stay latched in the device until something rewrites
them, and outlive the *process* that set them. A fresh context starting with
`prev = false` believes the register is already at its default, emits nothing,
and silently inherits whatever the last client left. Measured: a stipple probe
exited with a stipple armed and every GL client started after it in the same X
session drew stippled; a texture-environment probe left a `GL_BLEND` combiner
live and corrupted the next fresh pbuffer **[HW]**. So `wildcat_cs_init()` starts
all the trackers **armed**:

```c
cs->texture.prev_enabled = 1;
cs->texture.prev_wrap = ~0u;
cs->poly_stipple.prev_enabled = 1;
cs->logicop_prev = true;
```

The first frame of every context then writes each persistent register group to a
known default whether or not this client wants the feature.

**Feature gating.** `wildcat_cs_init()` derives about thirty-five capability booleans from
the feature mask, plus an environment variable for each that can turn it off
([§13.6.8](#1368-environment-variables)).

### 13.6.6 The fast packer

`wc_pack_fast_triangles()` is the common shape of a textured (or plain), unlit,
smooth triangle draw — most of a typical game frame — packed by a loop that
decides **nothing** per vertex. The general loop in `wildcat_hwtl_draw()` decides
every alternative (units, pass-through, lit, texgen, eye-space position, clamp,
index width) per vertex and carries all of that state across the loop; profiling
attributed 18.9% of Quake III's cycles to it **[HW]**. In the fast packer the
shape is proved once per draw and the loop is instantiated per index width, so a
vertex is: resolve the index, two texcoord loads, the colour (a constant, four
table lookups, or four loads), three position loads, and the packed stores.
`WILDCAT_PACK_FAST=0` routes every draw through the general loop.

Its per-draw state lives in the renderer object, **not** on
`wildcat_hwtl_draw()`'s stack:

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c */
struct wc_pack_fast {
   const uint8_t *tex_base;	/* NULL: untextured (no texcoord words) */
   const uint8_t *tex2_base;	/* unit 1's pair, or NULL (then 2 words) */
   const uint8_t *col_base;	/* NULL: constant colour (flat[]) */
   const uint8_t *pos_base;
   const void *idx;
   unsigned tex_stride, tex2_stride, col_stride, pos_stride;
   unsigned index_size;		/* 0, 1, 2 or 4 */
   unsigned start, max_index, stride;
   int bias;
   unsigned col_mode;		/* 0 flat, 1 RGBA8, 2 BGRA8, 3 float4 */
   bool rgba;
   float flat[4];
};
```

This is a real constraint, not a style preference: adding a 128-byte local to
`wildcat_hwtl_draw()` cost 2–5% on a scene benchmark through the pack loop's
register allocation **[HW]**. New reader or packer state goes behind a pointer,
and a change to that function is A/B'd interleaved before it is kept.

### 13.6.7 The ownership and fallback model

A draw is diverted to softpipe for a fixed set of reasons, each with its own
counter in the file-static `wildcat_drops`:

| counter | reason |
|---|---|
| `soft_texture_program` | a two-sampler fragment program this driver cannot express (painting it untextured is silently *wrong*, not merely unaccelerated) |
| `soft_cube_mipmap` | a cube sampler under a mipmapped min-filter; cubes are single-level on this silicon |
| `soft_logicop`, `soft_stencil`, `soft_poly_stipple` | the feature is missing from the kernel, or its knob is 0 |
| `soft_second_color` | a second colour the geometry path cannot carry |
| `soft_fog` | fog the geometry path declined; the exit report breaks it down by the first test that failed (`fog divert N x: …` — the fragment program, the fog constants, the modelview, or the geometry path's own decline) |
| `soft_fog_declined` | fog dropped after the gate had armed it — must stay zero |
| `soft_blend_equation` | a blend equation split the hardware cannot express |
| `soft_shader_depth` | the fragment program writes depth |
| `soft_samples_depth` | the fragment program samples depth |
| `soft_stencil_depth_equal` | a stencil/depth combination the hardware cannot express |
| `soft_owned_color`, `soft_owned_depth` | the buffer's newest pixels are in the software copy |
| `soft_hidden_unavailable` | a windowed drawable could not acquire a hidden-image lease — the kernel's eight-file table is full, or an exclusive double-buffer/multisample owner holds the display. Transient: the drawable retries at a later frame boundary ([§12.5.8](12-buffers-and-presentation.md)) |

Retired reasons keep their counters on purpose: the fallback stays, so one build
can A/B the hardware against it, and a counter that rises on a current kernel
with the knobs at their defaults is a regression.

**Ownership is sticky, which is why it is counted per reason.** Once a resource
is software-owned, every later draw against it follows, so a single unnecessary
divert can move a whole application onto the CPU while `GL_RENDERER` still says
"native draw submission" and only the frame rate shows it **[HW]**. Three
pointers track it, each holding a real reference so a freed-and-recycled
`pipe_resource` cannot false-match:

| pointer | set by | meaning |
|---|---|---|
| `native_color` / `software_color` | a successful native clear or draw / a true softpipe draw | which copy of the colour buffer is newest |
| `native_depth` / `software_depth` | the same, for depth | ditto |
| `native_stencil` | only an operation that actually put stencil on the hardware | ditto, for stencil |

**A divert hands its result back.** Left alone, only a native colour clear ends software
ownership: Quake III and Team Arena each ran at a fraction of a frame per second behind one
unrecognised fragment program **[HW]**. So after a divert the driver pushes the software
result back and makes the hardware the authority again — depth through `ZS_WRITE`, the exact
inverse of the depth readback, and colour as one native `GL_REPLACE` quad that samples an
upload of it (the vendor's colour `DrawPixels` wedges this board,
[§10.5.4](10-fragment-pipeline.md#1054-depth-write)). Only the draw's own screen rectangle moves,
in both directions. A pre-pass runs the draw through the backend's vertex path with emission
off to get its window-space bounds (`wildcat_vbuf_draw_bounds()`). That is sound only for a
plane the hardware owned before the divert: a plane softpipe already owned goes back whole, and
a push that fails leaves the plane with softpipe, which is then completed from the hardware
outside the rectangle (`wildcat_vbuf_fill_outside()`).

**Stencil ownership is separate from depth**, and conflating them cost fourteen
conformance tests **[HW]**. The two live in one Gallium resource and one pair of
hardware allocations, but they are written by different operations: a native
depth clear followed by all-software stencil work leaves depth legitimately
hardware-owned and stencil legitimately software-owned, for the same resource, at
the same instant. Reading the hardware stencil planes back on the strength of
*depth* ownership overwrote correct software stencil with planes nothing had ever
written.

**A state the stream layer refuses is a fallback, never a lost draw.** `wildcat_cs_begin` decides
every refusal before it emits anything and says so (`cs->begin_refused`); hardware T&L then hands the
draw to the draw module with the reason "the stream layer refused this state combination", so a
combination its own checks did not foresee still draws. What cannot go further is counted instead
of vanishing: a draw-module batch whose state is refused, and a hardware-T&L payload the stream layer
could not emit after packing, each print a "… NOT DRAWN" census line, and the gate fails on either.

**The geometry path is attempted before the divert decision**, and the reason is
fog. A fogged draw can only be fogged by the geometry engine: the draw module
pre-transforms the vertices and sends no matrix, so there is no eye space for the
engine to derive a fog coordinate from. When the geometry path declines a fogged
draw, the draw must go to **softpipe**, which fogs correctly on the CPU; letting
it reach the draw module instead silently drops the fog **[HW]**. The attempt is
guarded by `other_divert` so it cannot draw something that was going to be
diverted for an unrelated reason.

The census is file-static and reported from `atexit()`, not per context from
`destroy`: `wildcat_vbuf_destroy()` is not reached on a normal client exit (a
game may quit without tearing its GL context down), so a report there never
printed **[HW]**. Alongside the divert counters it reports frames, draws
submitted, texture uploads/hits/evictions and their bytes and time, hardware-T&L
draws and triangles, the fast-packed subset, the state-delta split, the
hardware-T&L fallback census by reason string, submission and batch accounting,
arena stalls, and the swap split. It also counts the hardware-T&L draws packed in
the eye-space lighting form, with their source vertices: their packed words carry
the modelview, so no cache keyed on the vertex data could reuse them. The per-draw
timers (texture sync, pack, a draw-module submit) run only under
`WILDCAT_DRAW_TIMING=1`. Under `vdso=0` every clock read is a system call, so they
are not a per-draw cost to pay by default, and the report says when those figures
were not measured.

### 13.6.8 Environment variables

All are read once and cached. Booleans use Mesa's `debug_get_bool_option`
spelling (`0`/`false`/`no` off).

| variable | default | effect |
|---|---|---|
| `WILDCAT_NATIVE` | 1 (`ON`) | 0 = `OFF`, leave the softpipe bootstrap untouched; 1 = `ON`, emit only when the bound framebuffer matches the live scanout; 2 = `FORCE`, emit regardless (a bring-up override whose result lands in the scanout, not in the framebuffer GL believes in) |
| `WILDCAT_HWTL` | on | hardware transform and lighting |
| `WILDCAT_HWTL_READ` | on | read the transform from vertex-program tokens instead of interpreting |
| `WILDCAT_HWTL_READ_LIT` | on | read a lit program's position and copied texcoords from the recorded MVP rows ([§13.6.4](#1364-the-fixed-function-readers)) |
| `WILDCAT_COLOR_CLAMP` | 2 | who clamps the vertex colour: 2 = the engine, except under the routines not measured; 1 = always the host; 0 = never ([§9.10.6](09-geometry-engine.md#9106-the-engine-clamps-the-vertex-colour)) |
| `WILDCAT_FFL` | on | the CPU fixed-function transform executor |
| `WILDCAT_PACK_FAST` | on | the fast packer |
| `WILDCAT_SP_DEFER` | on | hold softpipe's derived-state dirty bits back while draws go native |
| `WILDCAT_BATCH` | on | cross-draw batching |
| `WILDCAT_STATE_DELTA` | on | per-block state deltas |
| `WILDCAT_USER_CLIP` | on | user clip planes on the engine |
| `WILDCAT_POLYGON_MODE` | on | `glPolygonMode` LINE/POINT on the engine |
| `WILDCAT_FOG` | on | hardware fog |
| `WILDCAT_DRAW_TIMING` | off | time the texture sync, the pack and draw-module submits per draw for the atexit report |
| `WILDCAT_LIT_FOG` | on | fog beside lighting on the engine; 0 sends lit fogged draws to softpipe |
| `WILDCAT_TWO_SIDED_LIGHTS` | on | two-sided lighting with several lights, a position-dependent light or colour material on the engine; 0 sends those draws to the draw module |
| `WILDCAT_HW_FLAT` | 1 | `GL_FLAT` by the Cougar bit where replication cannot serve (position-dependent lighting); 0 = never, 2 = every filled flat draw |
| `WILDCAT_PSTIPPLE` | on | hardware polygon stipple |
| `WILDCAT_LOGICOP` | on | hardware logic op |
| `WILDCAT_TEXENV` | on | the read texture environment |
| `WILDCAT_STENCIL` | on | hardware stencil |
| `WILDCAT_LIGHTING` | on | fixed-function lighting on the engine |
| `WILDCAT_LIGHTING_COMPLEX` | on | the complex lit routine class (`=0` keeps it on the draw module) |
| `WILDCAT_TEXGEN` | on | sphere/normal/reflection texgen |
| `WILDCAT_LIT_TEXGEN` | 2 | lighting beside texgen: 2 = light function `0x82` with the raw normal, 1 = `0x81` with the host's eye-space normal, 0 = the draw module ([§9.16.6](09-geometry-engine.md#9166-lighting-beside-texgen)) |
| `WILDCAT_TEXGEN_LINEAR`, `WILDCAT_TEX_MATRIX` | on | a texcoord map of the position as the engine's object-linear planes, and of the vertex texcoord as its live texture matrix; 0 keeps the packer's per-vertex multiply ([§9.16.3](09-geometry-engine.md#9163-planes-and-matrices)) |
| `WILDCAT_LINE_STIPPLE_HW` | on | stippled `GL_LINES` by the Cougar's stipple; 0 keeps the draw module's stage ([§10.14.2](10-fragment-pipeline.md#10142-lines)) |
| `WILDCAT_NGON` | on | native quads/quad strips/polygons |
| `WILDCAT_NATIVE_QUADS` | on | filled quads and quad strips under their own begin headers ([§9.9.6](09-geometry-engine.md#996-filled-quads-and-quad-strips)) |
| `WILDCAT_NATIVE_STRIPS` | on | triangle strips and fans under their own begin headers; 0 = triangle lists ([§9.9.7](09-geometry-engine.md#997-triangle-strips-and-fans)) |
| `WILDCAT_HWTL_POINTS_LINES` | on | unlit points and lines on the engine in object space; 0 = the draw module ([§9.9.8](09-geometry-engine.md#998-points-and-lines)) |
| `WILDCAT_NATIVE_LINE_STRIPS` | on | line strips and loops under their own begin headers; 0 = the draw module ([§9.9.8](09-geometry-engine.md#998-points-and-lines)) |
| `WILDCAT_NATIVE_EDGES` | on | unfilled polygons with GL edge flags or more than 511 vertices as the edge-flagged class; 0 = the draw module ([§9.9.5](09-geometry-engine.md#995-edge-flags-and-long-polygons)) |
| `WILDCAT_MIPMAP` | 1 | mip-chain upload and filtering |
| `WILDCAT_TEX_SLOTS` | 1024 | resident texture slots, clamped to `WILDCAT_TEX_CACHE_SLOTS`; `=1` reproduces the pre-pool single-slot behaviour |
| `WILDCAT_CS_ARENA_KB` | 1024 | arena size, clamped between one maximal stream and 1 MiB |
| `WILDCAT_PACKED_VERTEX` | 2 | 0 = float vertex layouts, 1 = pack only the colour, 2 = also the xy position |
| `WILDCAT_TEXEL_FORMATS` | `0xfe` | mask of the native texel formats a texture may be stored in besides RGBA8 (bit n allows format n); 0 = RGBA8 only |
| `WILDCAT_TEXENV_COMBINE` | on | the `GL_COMBINE` environment on the engine |
| `WILDCAT_TWO_UNIT_MIPMAP` | on | a mip chain on each unit of a two-unit draw; 0 binds level 0 alone there |
| `WILDCAT_MIPMAP_3D` | on | a mip chain on a 3D texture; 0 keeps the base level and diverts such draws |
| `WILDCAT_LOD_BIAS` | on | the texture LOD bias on the engine; 0 diverts draws a bias would change |
| `WILDCAT_ENGINE_COPYTEX` | on | a copy from the current target into a texture by the engine copy |
| `WILDCAT_COPY_TRANSLATE` | on | an unscaled colour copy between two ordinary resources by CPU format translation; 0 keeps softpipe's blitter |
| `WILDCAT_PARTIAL_PRESENT` | on | pass the snapshot serial with a damage copy so the kernel may copy only the damaged region ([§12.15](12-buffers-and-presentation.md)); 0 always copies the whole buffer |
| `WILDCAT_CS_INPLACE` | on | submit the stream from where it was built; 0 copies it into the arena first |
| `WILDCAT_CULL_BASE_LEGACY` | off | 1 = the per-face cull pair keyed on the texture alone, with no live pair for a single 3D or cube unit ([§9.6.4](09-geometry-engine.md)) |
| `WILDCAT_HW_FLAT_CORNER` | 2 | which corner (0..2) of each emitted triangle the packer rotates the provoking vertex to under the Cougar flat-shade bit; a measuring override |
| `WILDCAT_TEXENV_ADD`, `WILDCAT_TEXENV_DECAL` | on | the `GL_ADD` and `GL_DECAL` environments; 0 diverts them again |
| `WILDCAT_TEX_ROWS`, `WILDCAT_TEX_RECT` | on | partial texture uploads by row band and by rectangle |
| `WILDCAT_TEX_REAP_UNUSED` | on | after each flush, free the native allocation of a texture whose only owner left is the residency cache; a long-lived compositor otherwise starves other files of texture memory |
| `WILDCAT_PUSHBACK` | on | hand a diverted draw's result back to the hardware; 0 = the old ownership latch |
| `WILDCAT_PUSHBACK_BOUNDS` | on | move only the draw's rectangle; 0 moves the whole framebuffer |
| `WILDCAT_PUSHBACK_FAIL` | 0 | test hook: 1 colour, 2 depth, 3 both pushes report failure without trying |
| `WILDCAT_OFFSCREEN_DEPTH` | on | admit an offscreen target that has a depth/stencil attachment |
| `WILDCAT_TEXCOPY` | on | a consumer asks the engine for a copy of a producer's target; 0 always maps the staged buffer |
| `WILDCAT_SNAPSHOT` | on | snapshot textures for window-system buffers |
| `WILDCAT_SNAPSHOT_WIDE` | on | snapshots up to 2048 texels wide; 0 = the 1024-wide control |
| `WILDCAT_DEPTH_FUNC` | −1 | force a depth comparison code (diagnostic) |
| `WILDCAT_TRACE` | off | one-shot explanatory log lines |
| `WILDCAT_TRACE_FRAME` | −1 | which frame to dump per-batch summaries for |
| `WILDCAT_TRACE_NFRAMES` | 1 | how many frames from there |
| `WILDCAT_DUMP_STREAM` | off | print each submission in host word order |
| `WILDCAT_NO_SUBMIT` | off | build everything, stop short of the ioctl |
| `WILDCAT_CLEAR_WAIT` | off | wait on each clear's sequence; on async-swap kernels the default skips it ([§12.4.7](12-buffers-and-presentation.md#1247-frame-pacing-what-the-client-actually-waits-on)) |
| `WILDCAT_DUMP_FS` | off | dump fragment programs the recognisers saw |
| `WILDCAT_DUMP_VS` | off | dump vertex programs |
| `WILDCAT_TEX_DUMP` | off | dump uploaded texels |
| `WILDCAT_LIGHT_DEBUG` | off (unset) | dump the recovered light table |
| `WILDCAT_SHADOW_DEPTH` | off | keep a software depth shadow in step |
| `WILDCAT_SHADOW_COLOR` | off | keep a software colour shadow in step |
| `WILDCAT_FORCE` | unset | a bisect knob taking the keywords `nodepth`, `noblend`, `nowrap`; it deliberately renders the wrong image |

`WILDCAT_DUMP_STREAM` plus `WILDCAT_NO_SUBMIT` is the pair a stream checker
consumes: the run reaches no engine, so it is safe with or without an X server
and needs no DRM master. `drm-wildcat`'s `make mesa-stream-gate` captures both
arms from the target and checks them in one command, precisely because capturing
a dump by hand is a step nobody takes and the checker drifted three ABI revisions
behind the driver as a result.

### 13.6.9 Changes outside the driver directory

The Mesa tree changes 68 files against its upstream base, Mesa 26.2.4. Twenty-six of them
are new files — the driver directory (20), the winsys (4) and the two build-tree probes; the
rest are build wiring plus about 25 small changes. **A change to a global Gallium or Mesa header forces a
whole-tree rebuild**, so plumbing is kept in the driver's own files and in the
state tracker wherever possible, and state is validated into existing pipe state
rather than given new state.

| file | change | why |
|---|---|---|
| `src/gallium/include/pipe/p_context.h` | `set_sample_coverage`, `accum` | exact GL coverage state for hardware whose control Gallium's reduced sample mask cannot express; a native accumulation callback whose success defers signed-16 software replay |
| `src/gallium/include/pipe/p_defines.h` | `enum pipe_accum_op`, `pipe_caps::legacy_fixed_function_api` | the six accumulation ops; the fixed-function API cap |
| `src/gallium/include/pipe/p_screen.h` | `is_native_window_msaa_supported` | a native-window-only multisample query that does not advertise general multisample resources |
| `src/mesa/main/dd.h` | `dd_function_table::Accum` | the native operation hook, called before software fallback |
| `src/mesa/state_tracker/st_context.c` | `st_accum` | maps GL accum ops onto `pipe_context::accum`, refuses `LOAD`/`ACCUM` whose read and draw buffers are not the same single colour buffer, and validates the blend state before native RETURN reads the colour mask |
| `src/mesa/main/accum.c`, `accum.h`, `mtypes.h`, `renderbuffer.c` | native-first operations and a bounded per-renderbuffer replay journal | the engine is authoritative while native calls succeed; deferred source snapshots reconstruct signed-16 state for fallback, and allocation/deletion discard the journal |
| `src/mesa/state_tracker/st_manager.c` | `legacy_fixed_function_api` zeroes core and ES versions and clamps compat to 1.5 | how the fixed-function contract is enforced despite softpipe's shader support |
| `src/mesa/state_tracker/st_extensions.c` | `disable_programmable_pipeline_extensions()`; a zero-instruction stage reports zero texture image units | a legacy driver still needs internal shaders for fixed-function lowering, but those must not expose a programmable API |
| `src/mesa/state_tracker/st_atom_msaa.c` | call `set_sample_coverage` when present | exact coverage state |
| `src/gallium/auxiliary/draw/*` | `draw_enable_line_smooth()`, `draw_enable_poly_stipple()`, `draw_enable_poly_offset_fill()`, and the gates honoured in `draw_need_pipeline`/`validate_pipeline` | a driver whose hardware carries AA lines, the stipple pattern or the polygon offset must keep those draw stages out of the pipeline; the stages stay *installed*, so softpipe still uses them on a divert |
| `src/mesa/main/ffvertex_prog.c`, `ff_fragment_shader.c`, `st_nir_lower_fog.c`, `prog_to_nir.c`, `st_program.c` | the fixed-function vertex stage emits **signed** eye Z and the paired fragment program takes the absolute value | interpolating `abs(Ze)` over-fogs a primitive that straddles the eye plane; only the paired fixed-function fragment program is affected, other stages keep receiving the absolute value |
| `src/gallium/frontends/dri/dri_helpers.c` | four byte-reversed 8888 rows (BGRX/BGRA/RGBX/RGBA8888), naming the *array* format in both columns | a big-endian X server's native depth-24 visual is BGRX8888; without these rows every DRI3 colour-buffer allocation failed **[HW]** |
| `src/gallium/frontends/dri/dri_screen.c` | the same array formats under `UTIL_ARCH_BIG_ENDIAN`, and a native-window-only 4× config loop built one ZS/double-buffer combination at a time | fourccs describe byte layout, the packed aliases do not coincide on big-endian; building one combination at a time keeps the callback's restrictions from being broadened by a Cartesian product |
| `src/gallium/frontends/dri/loader_dri3_helper.c` | the same four fourccs accepted as four bytes per pixel | same reason |
| `src/loader/loader.c`, `loader.h` | `loader_device_renders_on_primary_node()` matching DRM driver name `wildcat` | so "no render node found" is not read as "display-only" |
| `src/egl/drivers/dri2/platform_drm.c` | use that helper in `get_fd_render_gpu_drm()` | ditto |
| `src/egl/drivers/dri2/egl_dri2.c` | on the DRM platform, configs with different `NativeVisualID` never match | a DRM native visual is a fourcc; byte-reversed 8888 formats must stay distinct |
| `src/egl/drivers/dri2/platform_wayland.c` | the visual table names array formats in both columns; `create_wl_buffer()` refuses a fourcc with no table row instead of indexing row −1 | on big-endian the packed aliases paired `XRGB8888` with the wrong byte order, so an EGL Wayland client's images came back as BX24; the refused index was a SIGBUS on an alignment-strict host |
| `src/mesa/state_tracker/st_cb_drawpixels.c` | positive integral `glPixelZoom` as a nearest scaled blit | feeds the engine copy's zoom |
| `src/gallium/targets/dril/dril_target.c` | an accumulation-buffer variant of every single-sample config; `__DRI_ATTRIB_CONFIG_CAVEAT` reports it slow | EGL has no accumulation config attribute, but the DRI driver exposes Mesa's signed-16 software accumulation buffer, so Xorg's GLX list must match |
| `src/util/format/u_format_fxt1.c`, `u_format_latc.c` | an alignment- and endian-safe store macro replacing a cast | unaligned 64-bit stores fault on this architecture |
| `meson.build`, `meson.options`, `src/gallium/meson.build`, `targets/dri/meson.build`, `targets/dril/meson.build`, `pipe-loader/*`, `target-helpers/drm_helper*.h` | build wiring, the `wildcat` driver descriptor, the `xvr-1200-drm` dependency, and the two build-tree probes | registration with the pipe loader |

Two build-tree programs are produced when the driver is selected:
`wildcat-screen-probe` (screen creation and a capability report) and
`wildcat-triangle-probe`, which draws the same triangle twice — once from a
vertex array and once indexed with `ushort` indices — and takes
`[node] [width height] [modeset] [fragment]`. `modeset` makes the probe set the
mode itself, because the kernel's render target is whatever the CRTC displays.
Its readback is not the verdict in native mode; the emitted stream is.

Selecting `wildcat` also builds softpipe internally:

```meson
# mesa/src/gallium/meson.build
if with_gallium_softpipe or with_gallium_wildcat
  subdir('drivers/softpipe')
```

so listing `softpipe` in `gallium-drivers` adds only a separately selectable softpipe driver.
Both reference configurations list it, which keeps `GALLIUM_DRIVER=softpipe` available for
comparisons.

### 13.6.10 Build preset and language

The supported configuration is desktop OpenGL 1.x compatibility only, capped at GL 1.3: GLX on
X11, EGL on X11, Wayland and GBM, and no GLES, compute, video or Vulkan. The development tree on
the reference machine is configured as:

```sh
meson setup b-wildcat/ \
  -Dbuildtype=debugoptimized -Db_ndebug=true \
  -Dgallium-drivers=softpipe,wildcat -Dvulkan-drivers= -Dvulkan-layers= \
  -Dplatforms=x11,wayland -Dglx=dri -Dglvnd=enabled \
  -Degl=enabled -Dgbm=enabled -Dopengl=true \
  -Dgles1=disabled -Dgles2=disabled \
  -Dllvm=disabled -Dgallium-va=disabled -Dvideo-codecs= \
  -Dbuild-tests=false -Dtools= -Dvalgrind=disabled -Dlibunwind=disabled
```

The Debian package builds the same two Gallium drivers on sparc64 with the distribution's other
defaults. Three choices matter:

- **`glvnd=enabled`.** With glvnd disabled, a glvnd-linked client made its context current in
  Mesa's own EGL while its GL calls went through glvnd's `libOpenGL.so.0`, and `glGetString`
  returned NULL **[HW]**.
- **No LLVM.** LLVM's sparc64 target has no JIT, so llvmpipe exits with "Target has no JIT
  support", and merely compiling Gallium with LLVM lets that unusable path leak into
  fixed-function state-tracker operations.
- **NIR and `libglsl` still build, and must.** Modern Mesa generates internal vertex and
  fragment programs for lighting, texture combiners, fog and the other fixed-function state,
  converts them to NIR and lets softpipe translate the result. `libglsl` also holds shared
  `gl_nir_*` helpers used by that path, and there is no supported switch separating them from
  the GLSL parser and linker. The user-visible GLSL API is disabled by the capability mask
  instead.

**The `vbuf_render` backend must be C.** The Gallium headers it includes are C-only:
`draw/draw_vs.h` and `softpipe/sp_state.h` have a field named `delete`,
`draw/draw_vertex.h` uses `offsetof` on a runtime index, and none of the twelve private
draw/softpipe headers carries `extern "C"` guards (Mesa's `include/no_extern_c.h` forbids
wrapping the includes instead). The reference driver is C throughout.

## 13.7 The Xorg DDX (xorg-video-wildcat)

### 13.7.1 Module identity, probe and autoconfiguration

`wildcat_drv.so` is built with `name_prefix: ''` into
`<libdir>/xorg/modules/drivers`, alongside a static `libwildcat` and the
installed headers `wildcat/wildcat.h` and `wildcat/wildcat_drm.h`.

The driver's libpciaccess match is by **class only** — `0x00030000` with mask
`0x00ff0000`, i.e. any display-class device — and the real selection happens in
the platform probe, which requires the platform device's `attrs->driver` to be
`"wildcat"`. The PCI probe path additionally requires a `kmsdev` option naming
the node.

Autoconfiguration is the whole of `conf/10-wildcat.conf`, installed into
`<datadir>/X11/xorg.conf.d`:

```
Section "OutputClass"
	Identifier "Sun XVR-1200 (3Dlabs Wildcat 4)"
	MatchDriver "wildcat"
	Driver "wildcat"
	Option "PrimaryGPU" "yes"
EndSection
```

It matches the **DRM driver name**, not the PCI id, because Xorg's built-in PCI
table maps every 3Dlabs device to the old `glint` driver and otherwise falls back
to `modesetting`; neither drives this card. `PrimaryGPU "yes"` is required
because the XVR-1200 is PCI class `0x0380`, not VGA, so Xorg would not otherwise
adopt it as the boot GPU **[HW]**. With this file installed, a bare `Xorg` with
no `xorg.conf` comes up on the card at the EDID preferred mode with the hardware
cursor on.

`wildcat_pre_init()` logs the selected node, the host endianness and the scanout
fourcc, then an `X_CONFIG` "EXA policy" line naming the live
Upload/Solid/Copy/DriverPixmaps/DRI3Pixmaps/Present state and both minimum
rectangle thresholds, and an `X_INFO` line naming what is not implemented:
Composite, Xv, RandR transforms, leases and hotplug events.

### 13.7.2 libwildcat

A static library of five files (`wildcat_device.c`, `wildcat_bo.c`,
`wildcat_dirty.c`, `wildcat_2d.c`, `wildcat_endian.c`) with **no X dependency**:
the device/BO/dirty/2D wrapper, usable by tests and by any other consumer.

| group | functions |
|---|---|
| device | `wildcat_device_open`, `wildcat_device_adopt`, `wildcat_device_is_wildcat`, `wildcat_device_close` |
| buffers | `wildcat_bo_create_dumb`, `_map`, `_add_fb`, `_export_prime`, `_import_prime`, `_cpu_begin`, `_cpu_end`, `_rm_fb`, `_destroy` |
| damage | `wildcat_dirty_submit` |
| 2D | `wildcat_2d_fill`, `wildcat_2d_copy`, `wildcat_2d_upload` |
| formats | `wildcat_format_host_xrgb8888`, `wildcat_format_host_argb8888`, `wildcat_fourcc_name`, `wildcat_host_endian_name` |

The 2D wrappers validate ranges themselves before the ioctl, so a caller's own
bug is caught locally rather than as an `-EINVAL` from the kernel:

```c
/* xorg-video-wildcat/lib/wildcat_2d.c */
static int wildcat_2d_validate(const struct wildcat_device *dev,
			       const struct wildcat_bo *bo,
			       const struct wildcat_rect *rect)
{
	if (!dev || dev->fd < 0 || !bo || !bo->handle || !rect)
		return -EINVAL;
	if (rect->x1 >= rect->x2 || rect->y1 >= rect->y2 ||
	    rect->x2 > bo->width || rect->y2 > bo->height)
		return -ERANGE;
	return 0;
}
```

`wildcat_dirty_submit()` maps a rectangle list onto `drmModeDirtyFB` and, if a
multi-rectangle call is refused with `-EINVAL`, retries one rectangle at a time.

### 13.7.3 The scanout model

The X screen renders into a **cached shmem shadow** — a dumb BO, mapped and used
as the screen pixmap's storage — and the shadow is pushed into the fixed VRAM
scanout by `drmModeDirtyFB`. Damage is tracked with a `DamageCreate` on the root
pixmap and flushed from the block handler, from mode-set, from VT switch and from
`CloseScreen`.

The important detail is `wildcat_flush_damage()`'s **hardware_valid
subtraction**:

```c
/* xorg-video-wildcat/src/wildcat_screen.c */
	if (wc->hardware_valid_initialized)
		RegionSubtract(&submit, &submit, &wc->hardware_valid);
```

`hardware_valid` accumulates the regions whose pixels are already correct *in
VRAM* — every EXA-accelerated rectangle, and (under `ScanoutDirect`) the whole
screen when a native GL client has just presented a screen-sized window. Without
the subtraction the shadow upload would overwrite the engine's own output.
`wildcat_exa_forget_hardware()` empties the region after each successful flush.

### 13.7.4 EXA

`wildcat_exa_init()` fills an `ExaDriverRec` describing the shadow as memory
base, with `EXA_OFFSCREEN_PIXMAPS` (plus `EXA_HANDLES_PIXMAPS |
EXA_MIXED_PIXMAPS` when driver pixmaps are on), `pixmapOffsetAlign` and
`pixmapPitchAlign` of 1, and `maxX`/`maxY` set one past the screen because the X
server rejects copy boxes whose exclusive `x2`/`y2` equal the maximum. The EXA
module's four entry points are resolved from the loaded module by name
(`exaDriverAlloc`, `exaDriverInit`, `exaDriverFini`,
`exaGetPixmapDriverPrivate`).

Hooks: `PrepareSolid`/`Solid`/`DoneSolid`, `PrepareCopy`/`Copy`/`DoneCopy`,
`UploadToScreen`, `DownloadFromScreen`, `MarkSync`, `WaitMarker`,
`PrepareAccess`, `FinishAccess`, and — with driver pixmaps — `CreatePixmap2`,
`DestroyPixmap`, `ModifyPixmapHeader`, `PixmapIsOffscreen`,
`SharePixmapBacking`, `SetSharedPixmapBacking`.

The model is **cached shmem is authoritative**:

- `UploadToScreen` is installed only when `AccelUpload` is on; the Solid and Copy
  tables are always installed but *fail closed* when their option is off,
  because classic EXA refuses to initialise with a NULL `PrepareSolid` **[HW]**.
- `WaitMarker` records completion; it does not issue a DirtyFB. Damage flushing
  happens at the block handler and the lifecycle transitions, not on every wait.
- `DownloadFromScreen` reads the shmem shadow directly.
- Every accelerated rectangle is recorded in `hardware_valid`
  (`wildcat_exa_record_hardware()`), so the next shadow upload skips it.

Pixmaps are classified into four size buckets for statistics —
`WILDCAT_SIZE_TINY_MAX_PIXELS` 32×32, `WILDCAT_SIZE_SMALL_MAX_PIXELS` 128×128,
`WILDCAT_SIZE_MEDIUM_MAX_PIXELS` 512×512, and everything larger — and fills and
copies below `MinSolidPixels`/`MinCopyPixels` (default
`WILDCAT_DEFAULT_MIN_ACCEL_PIXELS` = 65536) stay on the CPU.

**Why Upload, Solid and Copy are opt-in.** All three are correct; none won
against the cached-shmem DirtyFB path in an application measurement. Narrow and
full `PutImage` lost 5.04% and 8.20%; `Copy` lost 84.49% on the 500×500
`x11perf` case and 7.75% on window resize; `Solid` won 58.63% on the 500×500
bucket alone, while smaller buckets and a complex widget-toolkit workload
regressed **[HW]**. The engine primitives are one-rectangle DMA operations
against a shadow the CPU can write at memory bandwidth, so the engine only wins
when the rectangle is large enough to amortise the submission.

**Current mixed-pixmap qualification (2026-11-04).** With the production
`DriverPixmaps=true`, EXA pins the screen pixmap in system memory and ordinary
root-window drawing bypasses these optional 2D hooks. Enabling all three options
therefore does not prove hardware use: the handoff-12 production trial recorded
zero Upload/Solid/Copy engine operations. Native GL snapshot composition uses
a separate clipped 3D path and can increment the Copy counter independently.
A reachable 2D engine comparison requires classic EXA in both controls
(`DriverPixmaps=false`, `DRI3Pixmaps=false`); that disables DRI2 and is not a
production configuration. See the
[handoff-12 execution record](../findings/final_push/12_execution_2026-11-04.md).

### 13.7.5 DRI2 AIGLX and DRI3/PRIME

The DRI2 provider exists so AIGLX (the X server's own indirect GL) has a driver
name and device to open. It registers `DRI2InfoRec` version 4 with
`driverName = "wildcat"` and `deviceName` = the **primary** node, creates buffers
as ordinary pixmaps and flinks their BOs, supports the accum/back/front/fake-front
attachments, and is skipped entirely when `DriverPixmaps` is off.

DRI3 is where a direct client gets its device. Three decisions matter:

**The primary node, not the render node.** `wildcat_dri3_open_client()` opens a
fresh fd on the primary node and authenticates it:

```c
/* xorg-video-wildcat/src/wildcat_dri3.c */
	fd = open(wc->dri3_node, O_RDWR | O_CLOEXEC);
	if (fd < 0) {
		wc->dri3_open_failures++;
		return BadAlloc;
	}
	if (drmGetMagic(fd, &magic) < 0 ||
	    drmAuthMagic(wc->dev.fd, magic) < 0) {
		close(fd);
		wc->dri3_open_failures++;
		return BadMatch;
	}
```

The Wildcat ABI puts submission behind `DRM_AUTH`, and DRM core refuses a render
client every ioctl that is not `DRM_RENDER_ALLOW` — which includes
`MODE_CREATE_DUMB`, `GETCRTC` and `GETRESOURCES`. A client on a render fd would
therefore lose its scanout query, its command arena and softpipe's own back
buffer; `MODE_CREATE_DUMB` on the render node returns "Permission denied"
**[HW]**. A *fresh* fd per call is required because the DRI3 reply takes
ownership of whatever is returned and the client closes it when done, so
returning the server's own fd would eventually take the master fd away from the X
server. The node path is resolved with `drmGetDevice2` rather than from the
driver's own record, because the server-fd path can store the literal
`"server-fd"` when the platform device carried no path.

**Protocol capped at 1.0.** `get_formats`, `get_modifiers` and
`get_drawable_modifiers` are left NULL because the X server's DRI3 1.2 format
mapper hard-codes depth 24 to canonical XR24, while native big-endian X pixels
are BX24 **[VENDOR]**.

**The driver must install the shm-fence hooks itself.** Every DRI3 client follows
its pixmap with `DRI3FenceFromFD`, and without `miSyncShmScreenInit()` the
server's `miSyncInitFenceFromFD()` has no `SyncFdScreenFuncs` to call and returns
`BadMatch`, which fails the client's buffer allocation and leaves it with no
colour buffer at all. In the reference X server the only caller of that function is
the glamor initialiser, so a driver that does not use glamor has to do it
itself **[VENDOR]**.

Import and export are strict: exactly one fd, depth 24, bpp 32, offset 0,
`DRM_FORMAT_MOD_INVALID`, stride at least `width * 4`. Import dups the incoming
fd (the caller keeps its own) and hands it to `SetSharedPixmapBacking`, which
consumes it on success and on failure alike.

### 13.7.6 Present

`wildcat_present_init()` registers a `present_screen_info_rec` with real
DRM MSC and vblank: `get_ust_msc` reads the CRTC sequence,
`queue_vblank` prefers `drmCrtcQueueSequence` and falls back to `drmWaitVBlank`,
and flips are synchronous page flips on the primary plane.

`wildcat_present_check_flip()` accepts a flip only for a window that exactly
covers the screen at the origin, with the CRTC enabled, active, unrotated, at
`(0,0)`, whose mode matches the screen size, whose pixmap matches the screen's
size, depth and bits-per-pixel, and whose BO is in host XRGB8888 — everything else
falls back to a copy, counted in `present_flip_rejections`.

`ScanoutDirect` asks a stricter question — is this window the scanout *and fully visible*:

```c
static Bool wildcat_present_window_is_scanout(ScreenPtr screen,
					      WindowPtr window)
{
	WindowPtr root = screen->root;

	return root && window->drawable.x == 0 && window->drawable.y == 0 &&
	       window->drawable.width == screen->width &&
	       window->drawable.height == screen->height &&
	       RegionEqual(&window->clipList, &root->winSize) &&
	       screen->GetWindowPixmap(window) == screen->GetScreenPixmap(screen);
}
```

It exists because a native GL client renders straight into the scanout, so the
shadow copy Present just made holds only whatever *software* wrote — for this
Gallium driver, the clear colour. Uploading it wipes the engine's frame, which is
exactly what was measured: 232 presents, 244 full-screen DirtyFB uploads, and a
flat colour on the glass **[HW]**. Claiming the screen as hardware-owned in
`present_flush` makes `wildcat_flush_damage()` subtract it, so the engine's
pixels survive. The claim is meaningful only for an exactly screen-sized window,
because the hardware viewport maps normalised device coordinates across the whole
target regardless of the drawable's size; the clip-list and pixmap tests keep it away from
a window with another stacked above it or one redirected by a compositing manager. What
the DDX still cannot do is tell the kernel about visibility
([§12.10.5](12-buffers-and-presentation.md#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path)).

### 13.7.7 Options

Every default below is from `xorg-video-wildcat/src/wildcat_options.c`. The
defaults **are** the production configuration: a bare X server with no
`xorg.conf` comes up with GL usable and the hardware cursor on.

| option | type | default | effect |
|---|---|---|---|
| `kmsdev` | string | unset | explicit DRM node for the PCI probe path |
| `NoAccel` | bool | false | skip EXA entirely |
| `Debug` | bool | false | extra cursor logging |
| `AccelUpload` | bool | **false** | `UploadToScreen` through `DRM_IOCTL_WILDCAT_2D_UPLOAD` |
| `AccelSolid` | bool | **false** | EXA solid fills through the engine |
| `AccelCopy` | bool | **false** | EXA screen-to-screen copies through the engine |
| `DriverPixmaps` | bool | true | driver-allocated pixmaps (required by DRI2 and DRI3) |
| `DRI3Pixmaps` | bool | true | DRI3 PRIME import/export |
| `DRI3Open` | bool | true | hand clients an authenticated primary-node fd |
| `Present` | bool | true | the Present extension: real MSC/vblank and full-screen flips |
| `HWCursor` | bool | true | the 32×32 hardware cursor |
| `ScanoutDirect` | bool | true | claim the scanout for an exactly screen-sized presented window |
| `MinSolidPixels` | integer | 65536 | smallest engine fill (clamped to ≥ 1) |
| `MinCopyPixels` | integer | 65536 | smallest engine copy (clamped to ≥ 1) |

`DRI3Pixmaps` requires `DriverPixmaps` and errors out if asked for without it.

### 13.7.8 Counters

`struct wildcat_screen` carries roughly 85 `uint64_t` counters covering DirtyFB
(calls, rectangles, pixels, bounding-box pixels, failures), RandR resize, EXA
upload (calls, bytes, per-reason rejections, hardware vs software, failures,
timeouts, the errno that disabled the hardware path), download, access,
wait-marker, solid and copy by size bucket, pixmap lifecycle (create, destroy,
live, peak, import, export, access), DRI3 (import, export, device open, each with
failures), Present (flush, flip rejections, scanout claims, vblank queued and
completed, flips, unflips) and cursor. They are dumped through `xf86DrvMsg` at
`CloseScreen` and are not otherwise surfaced at run time.

## 13.8 How the three fit together

**Mastership and authentication.** The X server is DRM master: it either adopts
the server fd handed to it by the platform device or calls `drmSetMaster()`
itself, and it sets `wc->master`, which gates every DirtyFB, cursor, mode-set and
flip path. A direct GL client reaches the engine as an **authenticated primary
client**: DRI3 opens a fresh primary-node fd for it and blesses its magic with
the server's master fd, after which the client's `DRM_AUTH` ioctls — `SUBMIT`,
`WAIT`, `CLEAR`, `TEXTURE`, `READBACK`, `COPY`, `TARGET`, `MSAA`, `ACCUM` and the rest — are
accepted, while `2D`, `2D_UPLOAD`, `FB_TRANSFER`, `PRESENT_COPY` and `SCANOUT_LEASE` remain the
master's alone.

**Without X.** Under a Wayland compositor the compositor is the DRM master, and each client
opens the render node with no authentication at all. Mesa then allocates through the GEM
winsys, renders into a private target it binds itself, and ends each frame with `FRAME`; the
compositor gets the frame by a snapshot, an engine copy, or a scanout lease
([§12.12](12-buffers-and-presentation.md#1212-render-node-clients-and-a-compositor)).

**The render target follows the CRTC.** There is no client-visible VRAM
allocator: the kernel binds the live scanout (or its one offscreen reservation)
as the render target and validates the client's viewport extent against it. That
one fact explains the scanout-size cache in Mesa, `TARGET`'s global exclusivity,
and why the client cannot choose a framebuffer size the CRTC is not showing.

**Fullscreen versus windowed.** A fullscreen client whose framebuffer equals the
scanout gets kernel double buffering: `SWAP` selects the completed image and the
VRT interrupt releases the held display-select, giving one overlapped engine
round-trip per frame. A **windowed** client has no image of its own, so its draws
land on a band at the top left of whatever image is being drawn into, and the
window itself is painted by X from the client's own buffer. Single-buffered, that
band is on the *displayed* image, and every windowed GL application shows a ghost
copy of its frame in the corner of the desktop — a windowed `glxgears` paints
its gears twice on the glass, every frame **[HW]**.
`DOUBLE_BUFFER ENABLE|HIDDEN` puts the band on the other image instead: the
device goes double-buffered with IMAGE0 displayed and IMAGE1 drawn, the readback
follows the draw image, and X's 2D writes keep going to IMAGE0.
Mesa asks for it at framebuffer bind — not at end of frame, because the first
frame is the one a screenshot catches — for any window-system display drawable
smaller than the scanout:

```c
/* mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c */
      if (wildcat_vbuf_fb_is_windowed_display(wvr, fb))
         (void)wildcat_cs_set_hidden_draw(&wvr->cs, true);
```

Mesa deliberately keeps `cs.double_buffered` **false** under hidden draw: the
windowed model is a single-glass rule set (freshen the front resource before the
window-system copy, checkpoint on attachment switch, copy the presented
attachment's shadow into its sibling at end of frame) and all of it still
applies; only the image the band lives in moved.

**What a frame costs.** Fullscreen: one overlapped round-trip. Windowed: three
serialized engine round-trips — the render-finished drain, a full readback of the
window from the glass into the client's buffer so the loader can composite it at
the window position, and a 2D DirtyFB upload of that buffer into IMAGE0. The
readback dominates; measured, `glxgears` runs about 25 fps windowed at 1024×768
and about 12 fps at 1920×1080, while fullscreen games sustain 38–44 fps **[HW]**.
Both are consequences of the fixed-scanout model and of an ABI with no
client-owned VRAM allocator, not of a defect in any of the three components.

**Where the X server's own time goes.** A profile of the X server during a
full-screen text scroll at 1920×1080 attributes 13.0% to the kernel's shadow →
IMAGE0 scanout upload inside DirtyFB and 10.8% to software glyph and fill
rendering into the shadow; there is no userspace hotspot in `wildcat_drv.so`
**[HW]**.

## 13.9 Packaging and deployment

**Naming.** Distribution package names use `xvr-1200`; the **code** keeps the
name `wildcat` everywhere — the module is `wildcat_kms.ko`, the DRM driver name
is `"wildcat"`, the Xorg module is `wildcat_drv.so` with `Driver "wildcat"`, the
firmware directory is `/lib/firmware/wildcat/`, and the Mesa knobs are
`WILDCAT_*`.

**Packages.** Each driver repository carries its Debian packaging on a branch named `debian`,
and the source tarball is a `git archive` of that branch, so a package is exactly one commit:

| package | built from | contents |
|---|---|---|
| `firmware-xvr-1200` | the vendor microcode | `wildcat/jfb.ucode` and `wildcat/jfb_pt.ucode`; `Architecture: all`, `non-free-firmware` |
| `xvr-1200-dkms` | `drm-wildcat` | the module source under DKMS (`BUILT_MODULE_NAME=wildcat_kms`, rebuilt for every installed kernel), `/etc/modules-load.d/wildcat.conf`, which loads it at boot, and `/etc/modprobe.d/wildcat.conf` with its production options; depends on `dkms` and `firmware-xvr-1200` |
| `xvr-1200-drm-dev` | `drm-wildcat` | `wildcat_drm.h`, `wildcat_cougar_regs.h` and `wildcat_3d_client.h` under `/usr/include/xvr-1200/`, and the `xvr-1200-drm` pkg-config file, whose version is the ABI |
| the Mesa packages | `mesa` | the distribution's Mesa with `softpipe` and `wildcat` built on sparc64; build-depends on `xvr-1200-drm-dev (>= 1.72)` |
| `xserver-xorg-video-xvr-1200` | `xorg-video-wildcat` | `wildcat_drv.so` and `10-wildcat.conf`; build-depends on `xvr-1200-drm-dev (>= 1.71)` |
| `xorg-server` | the distribution's | rebuilt with the Present alignment fix ([§12.10.6](12-buffers-and-presentation.md#12106-present-request-alignment-on-strict-alignment-hosts)) |

The microcode is the hardware vendor's property and is not redistributable in general; the
driver soft-fails without it. Mesa has **no runtime dependency** on the module: without
`FEATURE_SUBMIT` it falls back to softpipe. Because Mesa and the DDX compile against the
installed uAPI header, a change to the kernel ABI must be packaged and installed *before*
they are rebuilt.

**Module options.** `xvr-1200-dkms` installs `/etc/modprobe.d/wildcat.conf`, which pins
the two production settings, of which only `indirect_exec` differs from the built-in default
([§13.2.3](#1323-module-parameters)):

```
options wildcat_kms indirect_exec=1 present_copy=1
```

The initramfs carries a copy of `/etc/modprobe.d`, so rebuild it after changing the file when
the module loads from there.

**Drift gates.** Because three headers are vendored, `drm-wildcat/Makefile` has
targets whose only job is to prove nothing has diverged:

| target | checks |
|---|---|
| `oracle` | the host-compiled bootstrap, client-emitter, scanout, MSAA, accumulation, PLL and fast-clear producers against their expected output, then `cmp`s Mesa's two vendored headers, then runs `regaudit-check` |
| `regaudit` | decodes every Cougar bank-load word in the kernel tree and the Mesa driver through `wildcat_cougar_regs.h` and classifies each register DRIVEN-GL / DRIVEN-2D / BOOTSTRAP-ONLY / VALIDATOR-ONLY / TEST-ONLY / NEVER; `--sites` prints one line per decoded site, which is how a refactor proves it changed no command word |
| `regaudit-check` | the failing form: any word in the `0x61`–`0x64` range that does not decode is an error |
| `mesa-stream-check` | runs the stream checker over a captured `WILDCAT_DUMP_STREAM` dump |
| `mesa-stream-gate` | captures both arms from the target itself and checks them, because the manual form rots |

`wildcat_cougar_regs.h` additionally carries build-time assertions pinning every
bank word the tree emits, so a mistyped register name or a bank/offset pair
outside its window fails to compile rather than at run time.

**Development builds.** `make deploy` cross-builds and copies `wildcat_kms.ko` to a scratch
directory on the target, and `make load` loads it by hand and then registers it in the
profiler's build-id cache: the profiler looks for module files only under the module path, and
would otherwise show raw offsets for a module built with full debug information. The load line
the reference hardware gate requires is

```sh
insmod wildcat_kms.ko indirect_exec=1 present_copy=1
```

## 13.10 Open questions and unverified items

None of its own. This chapter describes the reference software; each hardware question it
touches is settled, or listed as open, in the chapter that owns the hardware.
