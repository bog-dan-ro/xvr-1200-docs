# 14. Porting guide: bringing up a driver on a new OS

This chapter is an ordering. It says which piece of the XVR-1200 to make work first, what each
piece unlocks, and which traps sit between them — so that a driver for NetBSD, Haiku, Genode, a
fresh Linux fork or anything else is built in the order that was proven to work rather than in the
order the hardware documentation happens to be written. It leans on every other chapter for detail:
the safety model and probe sequence are [chapter 3](03-probe-init-and-safety.md), the register
dictionary is [chapter 2](02-register-map.md), the command stream is
[chapter 8](08-command-stream.md), and the Linux reference stack this chapter keeps quoting is
described as a whole in [chapter 13](13-linux-reference-drivers.md). Nothing here is new hardware
evidence; it is the sequence, the decision points and the checklist.

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly (the vendor function or table is named), **[INFERRED]** consistent with the evidence but
not proven. An offset with no vendor name stays numeric.

---

## 14.1 Scope, prerequisites, and how to read the rest of this set

### 14.1.1 What the target system must provide

A port needs, in this order: PCI configuration-space access (dword reads at minimum), memory-mapped
BAR access, a coherent DMA allocator that can hand back bus addresses the device can fetch from,
one shared interrupt line, and — only from step 6 onwards — a way to load a firmware blob from the
filesystem at runtime. Nothing else. There is no AGP/GART on the reference host, so every host-memory
transfer is plain PCI DMA ([chapter 6](06-dma-and-memory.md)).

There is no requirement for the OS to have a modesetting framework, a GEM-style buffer manager or a
3D interface. Steps 1 to 4 produce a working accelerated console with none of those.

### 14.1.2 The ladder

| Step | Deliverable | Unlocks | Detail chapter |
|---|---|---|---|
| 0 | Safety rules understood and encoded | Everything; skipping this costs the machine | [§3.14](03-probe-init-and-safety.md) |
| 1 | Attach, map, identify, quiesce inherited state | Any register access at all | [§3.8](03-probe-init-and-safety.md) |
| 2 | Dumb console on the firmware's mode | A visible picture, no mode-set maths | [chapter 4](04-display-and-modeset.md), [chapter 12](12-buffers-and-presentation.md) |
| 3 | Real mode-set with the PLL | Arbitrary modes, resume from blank | [chapter 4](04-display-and-modeset.md) |
| 4 | 2D engine: fill, copy, host image write | Fast console, and the first command packets | [chapter 5](05-2d-engine.md) |
| 5 | DMA ring plus interrupts | Bulk transfer; the transport every later step uses | [chapter 6](06-dma-and-memory.md) |
| 6 | Microcode upload | The geometry stage; 3D at all | [chapter 7](07-tomcat-microcode.md) |
| 7 | 3D command stream, first triangle | Native rendering | [§8.1](08-command-stream.md), [chapter 9](09-geometry-engine.md) |
| 8 | Validation and ownership for untrusted clients | A GL driver that is not root-only | [§8.2](08-command-stream.md) |
| 9 | The GL feature ladder | Conformance and speed | [chapter 9](09-geometry-engine.md), [chapter 10](10-fragment-pipeline.md), [chapter 11](11-textures.md) |

Each step is independently useful and independently testable. Step 2 gives a console with no
mode-set code. Step 4 gives an accelerated console with no DMA. Step 5 gives fast scanout with no
microcode. A port may stop at any rung.

### 14.1.3 The reference implementation

The worked example throughout is the Linux DRM/KMS driver in `drm-wildcat/`, with the Mesa Gallium
driver in `mesa/src/gallium/drivers/wildcat/` and the Xorg DDX in `xorg-video-wildcat/` as the two
consumers that define the kernel's obligations. Two files in the kernel tree are written to be
portable and are the fastest way to start: `drm-wildcat/wildcat_pll.h` (the video PLL calculator,
integer-only, no OS dependencies, host-checkable) and `drm-wildcat/wildcat_3d_bootstrap.h` (the 3D
first-use bootstrap builder, which takes the caller's byte-order callback and is compiled both into
the kernel and into a host oracle). Both can be lifted verbatim.

---

## 14.2 Step 0 — the safety rules, before any code

Read [§3.14](03-probe-init-and-safety.md) and [§1.10](01-hardware-overview.md) in full before
writing a line. This section states only what changes the *design* of a port.

### 14.2.1 Why a bad access is fatal on this class of host, and what that forbids

On the reference host — sparc64, UltraSPARC IIIi — an MMIO access that takes a bus error is an
unconditional kernel panic **[HW]**. The deferred-error trap handler's entire recovery arm is gated
on the faulting address being main memory; an MMIO address is by definition not, so the handler
falls through to `panic()`. Exception-table fixups, fault-disable, `__get_user`-style tricks and
error-return wrappers all rely on the path that gate skips. The one bypass in the platform is
reserved for the PCI configuration-space accessors and is not reachable from a driver.

Three design consequences that a port cannot engineer around:

1. **There is no probing.** Every register a driver touches must be one that is already known to
   answer. See §14.2.2.
2. **A poisoned aperture cannot be recovered in software.** A wedged engine can poison the whole
   register aperture — the stalled engine never drains, writes retry until the bridge gives up, and
   the *next* ordinary display register access bus-errors **[HW]**. Only a board reset recovers that:
   a reboot did in the one measured case, and a power cycle always does. A wedge that leaves the
   registers answering is recoverable in place, by replaying the vendor's own initialisation, but
   only with accessors that can test the aperture first
   ([§3.7.6](03-probe-init-and-safety.md#376-warm-re-initialisation-and-in-place-recovery)). There is
   no engine-reset bit: the one the vendor's diagnostic dump names is never asserted by any vendor
   binary and reads zero at rest **[VENDOR]**.
3. **Never reset the function through the bus.** A power-management cycle (D0 → D3hot → D0) leaves
   configuration space byte-identical and every window still decoding, but the chip stops answering
   register reads and the next read panics **[HW]**. The function has no function-level reset.

A kernel patch on the reference host adds guarded MMIO accessors that return an error instead of
panicking ([§1.10.1](01-hardware-overview.md)); with them a driver can *detect* a poisoned aperture,
which is what makes in-place recovery safe to attempt. A port to a host with recoverable machine
checks has that freedom everywhere — but the driver still has to
behave, because the *device* half of the failure (a stalled request processor that never drains) is
a property of the silicon, not of the host.

### 14.2.2 The readable-offset allow-list and the read-twice rule

**Neither direction is the safe direction.** A plain 32-bit *read* of the wrong offset panics the
machine; register-file offset `0x00000` is proven fatal **[HW]**. "Read-only, therefore safe" is
false here, and so is "the vendor writes it, so it must be readable".

The rule that follows: a diagnostic tool reads only from a **compiled-in allow-list**, and the bar
for entry on that list is a *prior successful read of that exact offset on that board*. A guard that
merely validates a parsed number is not enough — a non-numeric argument parses to zero and reads
offset zero, which is the fatal one.

Two further reading rules:

- **Capture twice and diff.** A value that differs between back-to-back reads is not state. Doing
  this closed one register as write-only (its plausible-looking value was an artefact of the read
  path) and closed the upper bits of five others as not-restorable **[HW]**. See
  [§3.14.3](03-probe-init-and-safety.md).
- **Some reads have side effects.** Reading the Cougar request-FIFO port at register-file
  `0x804c` *pops* an entry; it is not a passive read **[VENDOR]**.

### 14.2.3 Wedge marking and refusal to re-bind

Because a wedge survives a driver unload but not a board reset, the driver must leave a mark whose
lifetime matches. The reference driver uses one byte of the device's own configuration space, at the
interrupt-line register:

| Value | Meaning |
|---|---|
| `0x00` | clean shutdown; board believed sane |
| `0x5a` | driving the engine right now (written immediately before the first MMIO write) |
| `0x5b` | engine wedged; the next load refuses until the board is reset |

`drm-wildcat/wildcat_main.c`, `wc_pci_preflight()` — it runs **before** the device is enabled and
before anything maps the aperture:

```c
static u8 wc_mark_read(struct pci_dev *pdev)
{
	u32 dw = 0xffffffff;

	if (pci_read_config_dword(pdev, PCI_INTERRUPT_LINE, &dw) ||
	    dw == 0xffffffff)
		return WC_MARK_CLEAR;	/* not answering config space at all */
	return (u8)(dw & 0xff);
}
```

Three details a port must copy:

- **Configuration space is a different mechanism** and answers when the memory aperture does not —
  but **dword reads only**. On the reference host the byte and word config paths launder the value
  through an uninitialised local and return stack garbage on a fault; only the size-4 path is
  fault-safe **[HW]**.
- The interrupt-line register is free scratch on this platform because the host bridge provides no
  interrupt-mapping callback, and the vendor driver writes the same byte itself (`ifb_pm_hw_init`
  stores `0x109` to config `0x3c`), which proves the device implements it read/write **[VENDOR]**.
- A board reset clears it: a warm reboot cleared it in the one measured case, so its lifetime is the
  wedge's **[HW]**.

⚠ **A refused probe leaves the module loaded but the device unbound.** A test that asserts on the
module list reports a false pass. Assert on the device's driver link and on the created device node.

### 14.2.4 Operational rules for the bring-up loop

These are cheap and they repeatedly turned a lost machine into a lost minute.

- **Flush filesystems before anything that might wedge or panic** — not only around driver load and
  unload, but before register batches, routing changes, mode-sets and new test binaries, and again
  between batches of a long capture.
- **Any deliberate wedge experiment runs with the framebuffer console disabled.** Its deferred-damage
  worker keeps drawing asynchronously and takes the bus error with no user action at all **[HW]**.
  The reference driver's `nofbdev=1` exists for exactly this.
- **On a wedge, abort immediately** — never issue another engine operation. A test loop that
  continued into the next configuration after a timeout took the machine below the point where the
  kernel could reboot itself **[HW]**.
- **Never pipe a test binary through a buffering filter.** A hang then leaves no evidence of which
  operation died. Flush every line to a file on the target.
- **Capture the error lines above a panic, not just the panic.** The fault address is the only thing
  that names the faulting offset; the decode is in [§3.3.3](03-probe-init-and-safety.md).

---

## 14.3 Step 1 — PCI attach, BAR mapping and identification

Full sequence: [§3.8](03-probe-init-and-safety.md). What follows is the porting-relevant shape.

### 14.3.1 Matching

The whole match is vendor `0x3d3d`, device `0x07a2`. The reference board reports subsystem
`0x3d3d:1044` **[HW]**, which is also what NetBSD's `wcfb` keys on to choose the JFB command-FIFO
aperture (`WC_XVR1200` = `0x10443d3d`) **[VENDOR]**. Do not build a model-name table from subsystem
ids: no sibling board was available to check one against, the vendor table that maps ids to model
strings does not map this one, and Solaris names the product from the framebuffer size instead. The
evidence and its limits are [§1.2](01-hardware-overview.md). `drm-wildcat/wildcat_main.c`:

```c
static const struct pci_device_id wildcat_ids[] = {
	{ PCI_DEVICE(0x3d3d, 0x07a2) },	/* Wildcat-5110 silicon (XVR-1200/-600) */
	{ }
};
```

Two constraints:

- **Function 0 only.** `wildcat_pci_probe()` returns `-ENODEV` for any other function; the second
  head has never been driven (§14.17).
- **The device is not VGA class** (class `0x0380`), so a display server's built-in PCI table will not
  select a driver for it. See §14.15.1.

The reference driver publishes no device alias, so it never autoloads; the packaged install
loads it explicitly at boot. A port should load by hand until step 4 is solid, so that a
half-working driver cannot take the console at boot.

### 14.3.2 The memory windows

| Window | Configuration offset | Size | Role |
|---|---|---|---|
| BAR0 | `0x10` | 128 MiB, prefetchable | framebuffer aperture |
| BAR1 | `0x14` | 128 KiB | register file |
| BAR2 | `0x18` | 32 MiB, prefetchable | display-list memory |
| ROM | `0x30` | 64 KiB | expansion ROM (FCode) |

**[HW]** Do not identify the register BAR by index alone across the family; [§3.3.2](03-probe-init-and-safety.md)
gives the size-match method the vendor driver uses. The NetBSD console driver hardcodes
configuration offsets `0x14` (registers) and `0x10` (framebuffer), which is correct for this board.

### 14.3.3 Inherited state: what the boot firmware leaves behind

The board arrives with a live display, a programmed mode, and — this is the trap — **bus mastering
enabled**, and a warm reboot does not reliably reset the transfer block. A stale control block can
therefore overwrite host memory the new driver has just allocated. The probe must clear bus
mastering and zero the transfer registers immediately after mapping, before allocating anything
**[HW]**:

```c
	pci_clear_master(pdev);
	wc_mark_write(pdev, WC_MARK_ACTIVE);
	writel(0, wc->regs + WC_DMA_CTRL);
	writel(0, wc->regs + WC_DMA_NEXTCB);
	writel(0, wc->regs + WC_DMA_CURCB);
	writel(0, wc->regs + WC_DMA_STATUS1);
	readl(wc->regs + WC_DMA_CTRL);
```

(`drm-wildcat/wildcat_main.c`, `wildcat_pci_probe()`.) Note the ordering: the breadcrumb is armed
*immediately before the first MMIO write*, so a failure that leaves the aperture poisoned is
indistinguishable from a wedge and the next load refuses rather than panicking.

⚠ A comparison that "disables transfers" and still sees memory corruption proves nothing unless it
actually cleared bus mastering; the firmware leaves it on and an early return can skip the clear.

### 14.3.4 Board parameters from the configuration-header straps

Single-byte reads from the board configuration header in the register file. Field map and byte order:
[§3.4](03-probe-init-and-safety.md). The four a minimal port needs:

| Offset | Meaning | Value on the reference board |
|---|---|---|
| `0x32a4` | rasterizer ("Cougar") count, low nibble | 2 |
| `0x32b2` | clock-generator C frequency in MHz; the driver stores it doubled | 182 stored, i.e. 91 MHz |
| `0x32b9` | flags: bit 2 timing-generator variant, bit 4 shared PLL bank, bit 7 one-rasterizer clock-control suppression | — |
| `0x32d0` | video memory in 16 MiB units | 8 → 128 MiB |
| `0x32e0` | texture memory: `(value >> 2) & 0xf` selects the size | — |

**[HW]** Implausible straps — a rasterizer count that is neither 1 nor 2, or a zero clock strap —
mean "this is not the board I think it is" and the reference probe refuses **[INFERRED]**. That is
worth copying: on this hardware a wrong assumption is not a wrong picture, it is a panic.

### 14.3.5 The subsystem routing register and the one value that must never be written

Every access to a per-Cougar register window is steered by the routing register at BAR1 `0x8040`.
The words a single-pipe port needs are derived from the rasterizer count
(`drm-wildcat/wildcat_main.c`):

```c
	mask = (1u << wc->num_cougars) - 1;
	wc->gsr_main  = (1u << 8) | 0x10f0000 | mask;	/* 0x010f0103 with two */
	wc->gsr_load  = 0x101 | 0x10f0000;
	wc->gsr_slave = wc->num_cougars >= 2 ?
			((mask & ~1u) | 0x200) | 0x10f0000 : 0;
```

`gsr_main` is the same value the boot firmware leaves programmed **[HW]**. The "slave" routing is
**not a second display head**: with two rasterizers on one pipe it is how the second rasterizer is
reached, and its branches do run on a single-head board.

The prohibition, stated precisely: **do not CPU-store to the command FIFO port at
BAR1 `0x6000 + 0` while the broadcast routing `0x010f01ff` is installed.** Ordinary displaced
register writes in that window under that routing are production-proven. The vendor never stores to
FIFO offset zero: every one of its writes into that window is displaced, and it feeds the FIFO by
DMA instead **[VENDOR]**. Full statement: [§1.10.4](01-hardware-overview.md).

---

## 14.4 Step 2 — a dumb framebuffer console on the firmware-programmed mode

The cheapest useful milestone. The boot firmware has already programmed a mode; a console only has
to read the geometry back and write pixels.

### 14.4.1 The minimal register set

| Offset | Name | Use |
|---|---|---|
| `0x8044` | `CG_CSR` | bit 2 = 2D engine idle/done |
| `0x8070` | `CG_DIRECT_ACCESS_DESKTOP_SIZE` | `(height-1) << 16 \| (width-1)` |
| `0x8074` | `CG_DIRECT_ACCESS_CONFIGURATION` | bits 23:16 = log2 of the stride in pixels |
| `0x8078` / `0x807c` | 32-bit image plane, buffers 0 / 1 | scanout base (bus address) |
| `0x8080` / `0x8084` | 8-bit overlay plane, buffers 0 / 1 | scanout base (bus address) |
| `0x80bc` / `0x80c0` | palette index / data | 10 bits per channel |
| `0x80e4` | display power state | 0 off, 1 suspend, 2 standby, 3 on |

**[HW]** The base registers hold **bus** addresses: subtract the framebuffer window's base to get an
offset into the mapped aperture. `drm-wildcat/wildcat_regs.h`, `wc_read_layout_8bpp()`:

```c
	l->width     = (res & 0xffff) + 1;
	l->height    = (res >> 16) + 1;
	l->stride_px = 1u << ((cfg >> 16) & 0xff);
	l->buf0      = readl(regs + WC_FB8_ADDR0) - barlow;
	l->buf1      = readl(regs + WC_FB8_ADDR1) - barlow;
```

That is the whole of what the NetBSD console driver reads, and it is enough for a text console.

### 14.4.2 The indexed overlay path first

Start on the 8-bit overlay plane, not the 32-bit image plane. The overlay is what the firmware
console is already using, so its per-pixel tag planes are already correct and nothing else has to be
initialised.

A palette entry is packed `(blue << 20) | (green << 10) | red`, ten bits per channel — **red in the
low bits** **[HW]** (`wc_clut_pack()`). A 3-3-2 ramp turns an 8-bit index into colour:

```c
	for (i = 0; i < 256; i++) {
		u32 r3 = (i >> 5) & 7, g3 = (i >> 2) & 7, b2 = i & 3;

		wc_clut_write(regs, i, wc_clut_pack(r3 * 1023 / 7,
						    g3 * 1023 / 7,
						    b2 * 1023 / 3));
	}
```

⚠ **Pixel value `0xff` in the overlay is a transparency key**: the converter shows the image plane
beneath instead of the palette entry. Measured by painting an index ramp and narrowing to single
indices — only `0xff` is transparent, `0xfe` renders opaque **[HW]**. A straight-through indexed
path must clamp to `0xfe`, or bold-white text renders as whatever garbage is in the unused image
plane.

There are **two** overlay buffers and the scanout is tagged per pixel, so a naive host write to one
of them shows a checkerboard. Two ways out: write both (the obvious one), or write buffer 0 and heal
buffer 1 with a single identity engine copy once step 4 exists — the engine's screen-to-screen copy
*reads* buffer 0 while its write broadcasts to both, proven by a clean picture and visibly faster
scrolling when the second host copy was replaced by one engine operation **[HW]**.

### 14.4.3 Host byte order versus device byte order in the scanout path

The framebuffer aperture is little-endian and the scanout order is **red-low**: a pixel is stored
with red in byte 0 **[HW]**. On a big-endian host the scanout path must do *two* things — byte-swap
the word, and swap red with blue. They are separate mistakes and each was made once; the second was
invisible on text and grey content and only showed on saturated colours.

A second, related trap: generic framebuffer format-conversion helpers assume the source holds
little-endian words, while a console layer writes host-native words. On a big-endian host the two
disagree and every pixel is swapped. The fix is a conversion that reads the source host-native, as
`drm-wildcat/wildcat_display.c`, `wc_convert_rect()` does:

```c
			u32 pix = s[x];		/* CPU-native, as fbcon stored it */
			u8 v = ((pix >> 16) & 0xe0) |	/* R 23:21 -> 7:5 */
			       ((pix >> 11) & 0x1c) |	/* G 15:13 -> 4:2 */
			       ((pix >>  6) & 0x03);	/* B  7:6  -> 1:0 */
```

Full endianness model: [§1.7](01-hardware-overview.md).

### 14.4.4 Truecolor next

Moving to the 32-bit image plane needs three things the overlay path did not.

1. **Initialise the hidden tag planes.** After a cold start the per-pixel sample/window/buffer tag
   planes describe the firmware console's layout, so naive host writes to the image plane scan out
   as tile-alternating garbage. One engine fast-clear packet re-initialises every pixel's tags to
   single-sample, buffer 0, after which the image plane is a plain linear framebuffer **[HW]**.
   That packet is `wc_fast_clear()` in `drm-wildcat/wildcat_regs.h` and needs step 4's framing, so
   in practice truecolor lands together with, or just after, the 2D engine.
2. **Write all four colour-mode descriptors** at `0x809c`, `0x80a0`, `0x80a4`, `0x80a8` to one value,
   so the per-pixel window tag becomes irrelevant. `0x00010000` and `0x00160400` render identically
   after the tag initialisation **[HW]**. The set the firmware leaves for the console is
   `0x00160400`, `0x00160551`, `0x00160792`, `0x00160550`, and putting it back is what makes a
   clean hand-back on shutdown. Write them inside a blanking window
   (`drm-wildcat/wildcat_modeset.c`, `wc_write_cmc()`).
3. **Fill both overlay buffers with `0xff`** — the transparency key — so the whole screen shows the
   image plane **[HW]**. This is the inverse of §14.4.2's clamp, and the two must not be confused.

After the tag initialisation **only image buffer 0 is scanned**; there is no dual-buffer mirroring at
32 bits per pixel **[HW]**, so the host-side double-write of the indexed path disappears.

### 14.4.5 Damage-driven flushing, and the cost of not having the engine

An uncached write to the aperture costs roughly 380 ns per four bytes, because each is an
uncoalesced transaction. A full 1920x1080 frame takes about 790 ms that way, against about 48 ms
through the engine **[HW]**. So: make the console damage-driven from the start, and treat step 4 as
the thing that makes it usable rather than as an optimisation.

Two damage rules that cost real debugging time:

- **A zero-clip damage request means a full-frame update by definition.** Treating it as "nothing
  changed" leaves stale pixels that look exactly like a rendering bug. Promote it to one explicit
  full-size rectangle (`drm-wildcat/wildcat_display.c`, `wildcat_fb_dirty()`) **[HW]**.
- **A cursor-plane update can pull the unchanged primary plane into the same commit**, and with no
  damage list that reports a full-frame update — so every pointer movement repaints the whole
  screen. Skip the flush when the framebuffer is unchanged and no damage rectangles were supplied
  (`wildcat_pipe_update()`) **[HW]**.

---

## 14.5 Step 3 — a real mode-set

Detail and register-by-register derivation: [chapter 4](04-display-and-modeset.md). This section is the
port's decision list.

### 14.5.1 What the boot firmware already published, and taking it for free

On an OpenFirmware machine the mode is available without any arithmetic. The device node carries
`width`, `height`, `v_freq`, `linebytes` and an EDID block **[HW]**; separately, the boot firmware
publishes a 256-byte communication area whose fields include a signature, a version that must be 1,
engine-coordination words, the active mode's geometry and porches, and the routing words for the
text overlay **[VENDOR]**. A console-only port should use these and skip step 3 entirely.

A port to a host with no such firmware interface has to do the mode-set, and then also has to solve
the monitor question — see §14.17.

### 14.5.2 The video PLL

Lift `drm-wildcat/wildcat_pll.h`. It is integer-only, has no OS dependencies, carries the vendor's
tables verbatim, and is validated on silicon: three auxiliary PLL words read off the live board
match the encoder bit for bit, and the video word decodes to a dot clock that agrees with the
measured scanout period to five decimal places **[HW]**.

The shape of the solver (`wc_pll_solve()`, from `jfb_calc_video_pll`):

- Reference is 67.5 MHz, a hard-coded literal in the video solver — the board strap agrees on this
  board; a 70 MHz-strap board would need the vendor's auxiliary solver instead **[VENDOR]**.
- Walk the pre-divider `n` upward; the divided unit must be at least 2.5 MHz.
- The oscillator output must fall in a band whose floor depends on the multiplier — 400, 604 or
  700 MHz for `m` in 3..34, 35..50, 51..72 — with an 800 MHz ceiling **[VENDOR]**. The lower bound
  was missing from a first decompilation and had to be recovered from the assembly.
- Acceptance is a symmetric tolerance band around the target, widened over successive passes.
- The 350 MHz cap is tested on the **request**, so a best-fit search can return a clock above it.

Word layout (`wc_pll_encode()`): bit 31 set, bits 30:24 a control byte banded by `m`, bits 23:20 and
19:16 the encoded output dividers, bits 13:8 the encoded `n`, bits 7:0 the encoded `m`. The `m` and
`n` codes are bit-windows into two byte tables, not plain values.

The load sequence is three writes and a delay (`wc_pll_load()`):

```c
	writel(word, wc->regs + WC_PLL_DATA);
	writel(0x1000, wc->regs + WC_PLL_STROBE);
	udelay(10);
	writel(0, wc->regs + WC_PLL_STROBE);
```

⚠ **Do not make the strobe a read-modify-write.** Across all four vendor binaries that register has
38 stores and zero reads, every one a literal `0x1000` or a literal `0` **[VENDOR]**; it reads back
bits that are not software state, so an RMW would OR hardware status into a load-enable mask.

**The high-clock path.** Above about 120 MHz with the first output divider selected, the word is
loaded once in a slowed (divided-down) form and the real word restored near the end of the sequence.
That path was first exercised at 1920x1080 — 148.5 MHz exactly — and was clean **[HW]**.

Validate the calculator on the build host before it ever reaches silicon.
`drm-wildcat/tests/check_wc_pll.c` does exactly that: it checks the encoder against words read off
live silicon, and compares the shipping solver against a branch-faithful transcription of the
vendor's over the entire request range.

### 14.5.3 Timing registers: half-pixels, half-lines, active-first

Two unit conventions decide whether the picture appears at all **[HW]**:

- **Horizontal values are in half-pixels** (two dots per clock).
- **Vertical values are in half-lines** — the mode table stores twice the usual line values.

Blanking is stored `total << 16 | active`; sync is `end << 16 | start`. From
`drm-wildcat/wildcat_modeset.c`:

```c
	u32 hss = (w >> 1) + ((mode->hsync_start - w) >> 1);
	u32 hse = hss + ((mode->hsync_end - mode->hsync_start) >> 1);
	u32 htot = hse + ((mode->htotal - mode->hsync_end) >> 1);
	u32 va = h * 2;
	u32 vss = va + (mode->vsync_start - mode->vdisplay) * 2;
	u32 vse = vss + (mode->vsync_end - mode->vsync_start) * 2;
	u32 vtot = vse + (mode->vtotal - mode->vsync_end) * 2;
```

written to `0x80fc` (horizontal sync), `0x80f8` (horizontal blank), `0x811c + 5*4` (vertical sync,
position 5) and `0x8104 + 5*4` (vertical blank, position 5), then committed by writing 1 to `0x80dc`.

⚠ Bit 5 of the timing-generator control register is a hardware status bit, not something to program:
the driver writes `0x030f1501` and reads back `0x030f1521` **[HW]**.

Every mode-set formula reproduces the firmware's own register values byte-exactly at 1280x1024, and
switches to 1024x768 and 800x600 produced formula-exact registers and a visually clean picture
**[HW]**. That byte-exact comparison against the firmware's programming is the single most valuable
test in this step and a port should build it first.

### 14.5.4 Resolver, pixel FIFO, converter routing and the multiview tail

These are the parts that make two rasterizers behave as one display. The derivations are in
[chapter 4](04-display-and-modeset.md); the arithmetic, from `wc_modeset()`:

```c
	ratio = ((achieved / 1000) << 14) / n / wc->clkgen_c2;
	fa  = (ratio * 24 + 0xffff) >> 16;
	fb1 = ((ratio * 79 + 0xffff) >> 16) + 6;
	fb2 = fb1 + fa;
	fc1 = ((ratio * 83 + 0xffff) >> 16) + 6;
	fc2 = fc1 + fa;
	...
	t = ((w + n - 1) / n + 31) >> 5;
	resolver = ((w - (t - 1) * n * 32 + n * 4 - 1) / (n * 4)) << 28 |
		   (h - 1) << 16 | t << 8;
```

The sequence runs the slave routing pass on a two-rasterizer board, reloads the converter control
per rasterizer each under its own routing, and finishes with the unblank pair and the multiview
tail. Copy the *order* as well as the values: it is the vendor's, and the delays in it are the
vendor's guards.

### 14.5.5 Buffer layout, mode admission and the host-decodable limit

The layout the mode-set programs is a simple stacked allocation from the aperture base — image
plane 0 and 1 (four bytes per pixel each), overlay 0 and 1 (one byte), depth, stencil, invalid, each
4 KiB-aligned, with the stride rounded up to a power of two. It reproduces the firmware's own layout
byte for byte at 1280x1024 **[HW]**.

⚠ **The host decodes a framebuffer access only inside a programmed plane, inside the desktop
rectangle, and below the `FB_INVALID` base**; anything else reads all-ones and drops writes, without
a bus error, and moving a descriptor moves the decode immediately with no strobe
([§1.5.2](01-hardware-overview.md#152-cpu-decode-through-bar0-follows-the-descriptors)) **[HW]**. So
the CPU reaches the planes the mode-set programs (image, overlay, depth, stencil) and nothing else —
not the private 3D reservation, and never texture memory. The reference mode admission lays the
plane ladder out — each plane's bytes per pixel times the power-of-two-pitch pixel count, each
rounded up to 4 KiB — and requires it, plus one more pixel count, to fit the framebuffer aperture:

```c
	static const u8 spans[] = { 4, 4, 1, 1, 4, 1 };
	...
	stride = 1u << order_base_2(mode->hdisplay);
	bytes = stride * mode->vdisplay;
	...
	for (i = 0; i < ARRAY_SIZE(spans); i++)
		end = ALIGN(end + (u64)spans[i] * bytes, SZ_4K);
	if (end + bytes > vram)
		return MODE_MEM;
```

With two Cougars on one head it additionally requires that the 3D target for the mode can be
planned, single- and double-buffered.

### 14.5.6 Display power states

The register at `0x80e4` encodes four states — 0 off, 1 suspend, 2 standby, 3 on. The states below
standby need the chip reprogrammed before video can be enabled again; the NetBSD console driver's
header says so and does not implement it **[VENDOR]**. Once a real mode-set exists this is cheap:
blank by writing 0, and re-enable by running the whole mode-set again, which is what the reference
driver does.

---

## 14.6 Step 4 — the 2D engine

Detail: [chapter 5](05-2d-engine.md). Word grammar: [§8.4](08-command-stream.md) and
[§8.5](08-command-stream.md).

### 14.6.1 The FIFO window, the packet header and the pass-through envelope

The 2D command FIFO is a **single register-file window** at `0x6000` on this board (older Wildcats
use `0x8000`); every word of a packet is written to that same address **[HW]**.

Every packet has the same shape:

```
  0x00400000 | body_words          PacketHeader: how many words follow
  0x5b000002                       envelope open token
  0x5a000000                       envelope open
  <routing pair>                   see §14.6.2
  <body>
  0x5a000001                       envelope close
  0x5b000001                       envelope close token
```

The macros are in `drm-wildcat/wildcat_cougar_regs.h`, with build-time assertions pinning each
constant. Note the count in the header covers the body **and** the framing words that follow it —
count them from the reference helpers rather than deriving them.

### 14.6.2 The routing pair that opens every packet

A standalone packet carries a pipeline-routing word and a load-routing word. The values the boot
firmware publishes for the text overlay, and the ones the NetBSD console driver hardcodes, are
`0x54ff0303` and `0x5c0000ff` **[HW]**. The reference driver builds the same pair through macros.
These are *shared state* — see [§8.5.2](08-command-stream.md) — which is why every self-contained
packet sets them rather than assuming them.

### 14.6.3 Fill, overlap-safe copy, and host image upload

Three producers cover everything a console or a display server needs. All three are `static inline`
in `drm-wildcat/wildcat_regs.h` and are short enough to transcribe directly.

**Solid fill** (`wc_fill_jfb()`), from the vendor DDX's `WCSetupForSolidFill` plus
`WCSubsequentSolidFillRect`: load the foreground colour (`0x61080000`), the raster operation
(`0x63004000`), the plane mask (`0x63008000`), then the `Rectangle2D` primitive `0x11000000` with a
destination origin and an extent, each packed `y << 16 | x`.

**Screen-to-screen copy** (`wc_copy_jfb()`): load the raster operation and plane mask, then the
copy primitive `0x33f01000 | direction` followed by destination, extent and source coordinates.
Overlap safety is a scan-direction choice, not a temporary buffer:

```c
	if (ddy < 1) {
		if (ddx < 1 || ddy != 0) {
			dir = 0;
		} else {			/* same row, dst right of src */
			dir = WC_BLT_BACKWARDS_X;	/* 5 */
			sx += w - 1;
			dx += w;
		}
	} else {				/* dst below src */
		dir = WC_BLT_BACKWARDS_Y;		/* 10 */
		sy += h - 1;
		dy += h;
	}
```

Note the asymmetry the vendor has: the source is biased to its last row/column and the destination
one *past* it.

**Host image upload** is an ordinary 2D command with the pixels inlined after the primitive word —
a raster-operation load, a plane-mask load, then a packet whose body is the image primitive
`0x31701080`, the destination position, the extent (`height << 16 | width`), and `width * height`
pixels **[HW]** (`drm-wildcat/wildcat_dma.c`, `wc_image_write_hdr()`). It rides the identical command
path, so it needs no new transfer mechanism — which is what makes step 5 a pure speed change rather
than a new protocol.

One property worth relying on: **the engine operates on the logical framebuffer**, so one operation
updates both window-tagged scanout buffers. An engine fill or copy never produces the checkerboard a
host-side single-buffer write does **[HW]**.

### 14.6.4 The idle poll: what it proves and what it does not

Poll `0x8044` bit 2. Bracket **every** packet — before, to be sure the engine is idle, and after, to
be sure the operation retired **[HW]**:

```c
static inline int wc_rop_wait(void __iomem *regs)
{
	int i;

	for (i = 1000000; i != 0; i--) {
		if (readl(regs + WC_STATUS) & WC_STATUS_DONE)
			break;
		udelay(1);
	}
	return i;
}
```

⚠ That bit is not a frame boundary. It, the parked transfer state and the input-FIFO word count can
**all** read idle while a rasterizer sweep is still in flight; a fourth condition — a status bit at
register-file `0x4010` — is the last rung of the vendor's drain ladder, and a buffer switch released
without it presents partial frames **[HW]**. Steps 4 and 5 do not need the fourth rung; step 7 does.

### 14.6.5 Interaction with the geometry stage, and restoring the 2D machine state

Two interactions that only appear once step 6 exists, and that are cheapest to design for now:

1. **Once geometry microcode is resident, a bare rasterizer register packet sent without its own
   pass-through envelope is parsed by the geometry stage as native commands and stalls the next
   transfer** **[HW]**. So the 2D machine-state restore opens and closes its own envelope
   (`wc_2d_machine_state_jfb()`), rather than relying on an enclosing one the way the vendor's
   `CGSetMachineState` does.
2. **A 3D submission changes shared geometry, fragment, colour-mode and stage state that the
   ordinary 2D producers inherit**, so a 2D operation issued after a 3D operation needs the machine
   state put back first **[HW]** (`drm-wildcat/wildcat_dma.c`, `wc_restore_2d_machine_locked()`).

Design the 2D layer so every producer is *independently framed* from the beginning. Retrofitting
that is more work than doing it once.

---

## 14.7 Step 5 — DMA ring and interrupts

Detail: [chapter 6](06-dma-and-memory.md).

### 14.7.1 The control block

32 bytes, eight words. The vendor names come from the driver's own descriptor dump **[VENDOR]**:

| Word | Field |
|---|---|
| 0 | scatter-gather table address (0 = none) |
| 1 | physical address offset — the host buffer |
| 2 | control bits and transfer count |
| 3 | run length / run skip |
| 4, 5 | block length / row length |
| 6 | transfer-bus destination |
| 7 | link address; 0 ends the chain |

Control bits in use: `0x04000000` interrupt when this block retires, `0x02000000` device-to-host,
count in the low 25 bits.

Transfer-bus destinations:

| Value | Destination |
|---|---|
| `0x6000` | command FIFO (host → device) |
| `0x4000` | FIFO readback path |
| `0x8000` | pixel read, device → host |
| `0x40f0` | a no-op sink, used for the vendor's wait-for-all fence |

⚠ **The engine fetches the control block from host memory little-endian even on a big-endian host,
and the command payload is likewise little-endian in host memory** **[HW]**. Proven positively — a
fence whose destination word only decodes correctly little-endian completes — and negatively — an
all-big-endian variant never completes. This is the single endianness boundary of the whole design;
see [§1.7.3](01-hardware-overview.md).

The first thing to build is that fence: a 4-byte transfer from a zero page to destination `0x40f0`.
It is invisible, it cannot draw anything wrong, and it proves the control-block layout, the byte
order, the bus-mastering state and the interrupt in one shot **[HW]**.

### 14.7.2 Starting a transfer, and the write that stalls the engine

```c
	writel(0, wc->regs + WC_DMA_CURCB);
	writel(0, wc->regs + WC_DMA_STATUS1);
	writel((u32)head_bus, wc->regs + WC_DMA_NEXTCB);
	readl(wc->regs + WC_DMA_CTRL);		/* posted-write flush */
	writel(WC_DMA_GO, wc->regs + WC_DMA_CTRL);
```

Nothing in either vendor driver shows that writing 0 to the control register aborts or resets a
transfer **[VENDOR]** — do not assume an abort exists.

⚠ **Writing the interrupt status register mid-operation, before the start, stalls the engine**: the
control register sticks at go-plus-busy and the block is never consumed **[HW]**. Keep the enables
statically armed instead of arming them per transfer.

### 14.7.3 The interrupt status register

One register carries enables, status and the shared-line gate **[HW]**:

- High byte (bits 31:24): per-source **enables**, equal to the status bits shifted left by eight.
- Bits 23:16: **status**, write-one-to-clear (bits 16..18 and 20..22 are evidenced W1C; two more are
  masked out of the vendor's own acknowledgement and are not decidable from the binaries).
- Bit `0x80`: "this device asserted" — the shared-line gate.

The vendor arms `0x8e000000` in both drivers **[VENDOR]**.

⚠ **Gating the handler on bit `0x80` alone is too strict and drops real completions.** Gate on any
real status bit while masking off the always-on enable byte **[HW]**:

```c
	if (!(status & (0x00ff0000 | WC_INTR_OURS))) {
		spin_unlock(&wc->irq_lock);
		return IRQ_NONE;	/* shared line, not us */
	}
```

The routed subsystem group is a **level** source driven by the OR of the per-rasterizer leaves, so
its leaf must be acknowledged before the top-level source, and the routing in force at the
acknowledgement must write-enable a superset of the routing that armed it. Getting that wrong
produces an interrupt storm rather than a lost interrupt; see [§3.9.4](03-probe-init-and-safety.md).

### 14.7.4 Completion: dequeued is not transferred

The engine parks with the next-block register at zero and the current-block register naming the last
block — **but it reaches that state when it dequeues the block, before the transfer finishes**.
Polling that pair alone exits too early and drops data on large transfers; the busy bit must also be
clear **[HW]**.

The same distinction applies to the last block of a chain: reaping or restarting it while busy is
still set lets the block and its payload be reused while the device is still reading them. That
corrupts **host** memory and surfaces later as unrelated crashes in other subsystems — a failure
that is extremely expensive to diagnose from the far end **[HW]**.

Complete on the interrupt, with a bounded register-poll fallback so a missed interrupt cannot hang:

```c
	if (param_dma_irq &&
	    wait_for_completion_timeout(&wc->dma_done, msecs_to_jiffies(100)))
		return 0;		/* completed via interrupt */
	...
	for (i = 3000000; i; i--) {
		if (!(readl(wc->regs + WC_DMA_CTRL) & WC_DMA_BUSY) &&
		    !readl(wc->regs + WC_DMA_NEXTCB))
			break;
		udelay(1);
	}
```

### 14.7.5 The chained ring

Synchronous start-wait-start per strip intermittently stalls the engine on rapid multi-strip work.
The chained ring removes it: build the next block, patch the predecessor's link, and re-check the
race — if the engine already drained (next-block zero and current-block naming the predecessor) the
link landed too late and the chain must be restarted at the new block **[HW]**. The reaper walks
in-flight slots oldest-first and applies the same restart from its side.

Measured with the ring: about 2275 strips with zero stalls, zero timeouts, zero missed interrupts
and byte-exact frames **[HW]**.

**Draining must require all three of**: the software ring empty, the next-block register zero, and
the busy bit clear **[HW]**.

Sizing in the reference driver: 64 ring slots, 256 KiB per slot, a 2 MiB bounce buffer, and the
per-submission command limit derived from one slot. The control blocks share a single coherent page,
so the slot count times 32 bytes must fit a page.

### 14.7.6 Vertical-blank interrupts and demand arming

Per head, demand-armed through the routed status register at `0x8044`: bit `0x10000` arms, bit
`0x1000000` is pending and write-to-clear, and the preserve mask is `0x007f000b` — dropping the arm
bit on the write-back self-disarms **[HW]**. The top-level enable for the group must also be armed.

This matters more than it looks. The operation that presents a frame is a control-plane fill, not a
register write, so it is **not atomic with respect to scanout**: issued mid-frame it switches part
way down the screen, measured at about 10% of frames **[HW]**. Holding it for the retrace interrupt
is what makes double buffering correct, and it is why step 7's presentation depends on step 5.

### 14.7.7 Teardown that cannot corrupt host memory

Shutdown order: disarm the blank interrupt, drain the ring (all three conditions), then release
buffers. Never free a payload buffer whose block might still be busy. Full order:
[§3.12](03-probe-init-and-safety.md).

---

## 14.8 Step 6 — microcode: container, upload and residency

Detail: [chapter 7](07-tomcat-microcode.md).

### 14.8.1 Read the container you actually have

Container images differ between vendor stacks: one format-2 image and one five-instruction-longer
format-3 image share header and segment layout, and the two platform images differ by exactly one
instruction **[VENDOR]**. Parse the container in hand; never assume a layout or an offset. The
reference parser accepts formats 2 and 3 and bounds every field.

The blobs are the hardware vendor's property and are not redistributable, so **both loads must fail
soft** and the 2D console must keep working without them **[INFERRED]**.

Container shape (`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load_geometry()`) **[VENDOR]**:

```
  "TCAT" | n_init (<= 0x400) | n_init initial-command words
  "TCAT" | format_version | software_version | packed type/segment counts
  segments: { id, class, load_address, size_in_32-byte_units (<= 0xfff) } + code
```

The reference driver additionally checks that the segments arrive in the expected order and that
each `(id, class, load address)` triple is one of the three legal shapes, and that the parse
consumes the file exactly.

### 14.8.2 Upload framing, and the fixed tail

Code goes to the command FIFO in chunks, each framed by one word:

```
  0xa0000000 | units | (unit_address << 12)   followed by units * 32 bytes of code
```

The unit address accumulates across chunks. Every segment other than segment 0 is preceded by a
two-word processor-select pair **[VENDOR]**.

After each segment the container's own initial commands are sent, followed by a fixed nine-word
tail:

```c
static const u32 wc_ucode_tail[9] = {
	WC_CG_PACKET_HEADER(8), WC_CG_ENVELOPE_OPEN_TOKEN, WC_CG_ENVELOPE_OPEN,
	WC_CG_SET_PIPELINE_ROUTING(0xff01ffu), WC_CG_LOAD_ROUTING_ALL,
	WC_CG_LOAD(0x63, CG_MSCTRL), 0x00000000,
	WC_CG_ENVELOPE_CLOSE, WC_CG_ENVELOPE_CLOSE_TOKEN,
};
```

⚠ **That tail contains no "start the processor" command.** The word `0x63010000` in it is a
per-register load whose low 24 bits are a population-count-framed register mask, and its single
operand goes to the multisample-mode register **[VENDOR]**. An older reading of it as an entry point
is wrong, and a port that treats it as one will look for a start mechanism that does not exist.

Nothing selects a geometry "personality" either: it is whichever program is resident at instruction
address 0 **[INFERRED]**.

### 14.8.3 Pass-through first, geometry second — and what each unlocks

**Pass-through** is a 17-unit program loaded at instruction address 1 (544 bytes). It is what makes
the geometry stage *forward* raw command streams to the rasterizers. Without any microcode a
transferred 2D packet is consumed and never draws, while the same packet written directly to the
FIFO window bypasses the geometry stage — which is exactly why a console needs no microcode at all
**[HW]**. So the rung pass-through unlocks is **2D over DMA**, and nothing more.

⚠ The pass-through blob ships with the processor-select prefix, but every vendor call site sends it
without the prefix — start from the frame word **[VENDOR]**:

```c
	if (get_unaligned_le32(fw->data) == WC_TC_LOAD_WCS_SYNC) {
		memcpy(b, fw->data + 8, fw->size - 8);
		ret = wc_dma_submit_sync(wc, wc->dmabuf_bus, fw->size - 8,
					 WC_TBUS_FIFO, 0);
	}
```

**Full geometry** is segment 0 — thousands of instructions at address 0, which overwrites the
pass-through program. It unlocks everything in steps 7 and 9. Raw pass-through-framed 2D packets
still pass through a resident geometry program, so the console does not have to be given up.

### 14.8.4 Residency policy and the constants the container does not carry

Cold-load residency differs between the two vendor stacks **[VENDOR]**: the Linux one uploads
segment 0 only and demand-loads an overlay later; the Solaris one uploads segment 0 and then
segment 12 before it reports firmware readiness. **Neither cold-loads segment 8.** The reference
driver follows the Solaris policy by default and keeps a switch for the other, which is the right
shape for a port: implement one, keep the other for A/B.

⚠ One driver-resident 25-word constant block — sample-point positions — is submitted after the
firmware load by one vendor stack and is **not carried in the container** **[VENDOR]**. A loader that
only replays the container omits it. It is `wc_tc3_ms_point_table[]` in
`drm-wildcat/wildcat_ucode.c`.

Ordering note: **load microcode after the first mode-set**, not before; see
[§3.8.7](03-probe-init-and-safety.md).

---

## 14.9 Step 7 — the 3D command stream and a first triangle

Detail: [chapter 8](08-command-stream.md) for the grammar, [chapter 9](09-geometry-engine.md) for what the
geometry stage does with it, [chapter 12](12-buffers-and-presentation.md) for presentation.

### 14.9.1 The division of labour

The client authors geometry; the kernel authors everything that names memory or hardware. Draw the
line here from the first triangle, because moving it later means re-validating everything.

| Word class | Owner | Why |
|---|---|---|
| Combined transform, model-view, normal matrix, viewport floats | client | derived from application state; no privilege |
| Clip mode and cull selectors, vertex-function selection | client | pure function selection |
| Primitive begin framing, vertices, terminator, flush trailer | client | primitive data; the kernel whitelists the opcodes |
| Drawable extent, clip rectangles, plane mask, colour mode | **kernel** | privileged surface state |
| Render-target base and stride | **kernel** | names memory |
| Transfer-bus destination, control blocks, routing, the start command | **kernel** | hardware |
| Firmware residency | **kernel** | hardware |

**[INFERRED]** — the split is a design decision, but each row is grounded: the vendor's own kernel
patched the privileged words from the looked-up drawable rather than trusting the client's copy.

### 14.9.2 The first-use bootstrap

Before a client's first primitive the kernel emits a fixed bootstrap. In the reference driver it is
three static state images plus their framing (`drm-wildcat/wildcat_3d_bootstrap.h`):

| Block | Words | Framing |
|---|---|---|
| System state | 702 | packet header `0x004002c2`, envelope open pair, image, envelope close pair |
| Engine state block | 203 | one word `0x48000000`, then the image |
| Vertex state | 898 | one word `0x10800382`, then the image |
| **Three images with their framing** | **1810** | |

Around them goes the same dynamic preamble every later submission carries: a 15-word clip frame, a
9-word colour-mode frame, and — **only for a private target** — a 22-word per-rasterizer pitch/base
frame, 46 words in all. A display target deliberately emits **no** explicit base frame, exactly as
both vendor stacks do for a window **[HW]**, so it is 22 words shorter.

The first-use preamble emits the clip frame, the three images, the clip frame *again* (the virgin
system image carries default clip highs that would otherwise limit the first draw), then the colour
mode and, for a private target, the target frame: **1871 words**, or 1849 for a display target. The
builder asserts that total rather than trusting the caller.

Write the builder so the same code runs in the driver and in a host-side oracle. That is what
`wildcat_3d_bootstrap.h` does — the caller supplies the sole endianness callback, and
`drm-wildcat/tests/wc3d_bootstrap_dump.c` runs the identical producer on the build host so a
bootstrap change can be diffed without touching hardware. It is the highest-value structural choice
in the whole 3D bring-up.

The vendor also keeps a per-context 812-byte engine state block, transferred to the command FIFO on
a context switch and read back out with the device-to-host bit set on switch-out; a fresh context's
saved image is marked invalid and skips the restore **[VENDOR]**. A single-client port does not need
it.

### 14.9.3 The target, colour-mode and clip frames

Three short frames, all bank-`0x64` loads inside their own envelope
(`wildcat_3d_bootstrap.h`):

- **Clip**, 15 words: `0x0040000e`, envelope, `0x640001ff`, then the window extent, the clip enable,
  three low/high clip pairs and the plane-mask control, then the envelope close.
- **Colour mode**, 9 words: `0x00400008`, envelope, `0x64000200` and the target's colour mode, then
  `0x63008000` and an all-ones write mask.
- **Target**, 22 words, private targets only: for each of the two rasterizers a per-rasterizer select
  word `0x54ff0300 | (1 << cougar)`, `0x64000c00` with the accumulation pitch/base and the pixel
  pitch/base, then the select word again, `0x64080200`, the colour mode and the pixel pitch/base.

The tile quantum for a private target is 32x32 pixels at 16 bytes — 16 KiB.

### 14.9.4 The minimal triangle stream, word by word

This is the smallest client-authored stream that has drawn a triangle on this hardware. From
`drm-wildcat/tests/wc3dtest.c`, `build_triangle()` — the entry class of each block is the validation
type of §14.10.2.

| # | Class | Words |
|---|---|---|
| 1 | `STATE_TRANSFORM` | `0x1d000010` + 16 floats (identity) |
| 2 | `STATE_VIEWPORT` | `0x10808006` + 6 floats, then the 12-word pass-through companion below |
| 3 | `STATE_CLIPCULL` | `0x1c010001`, `0x000000da` — clip mode disabled |
| 4 | `STATE_CLIPCULL` | `0x1c012801`, `0x00000000` — cull none |
| 5 | `STATE_RASTER` | `0x1c811003`, `0x000000d0`, `0x000000d1`, `0x000000d1` — triangle assembly |
| 6 | `STATE_CLIPCULL` | `0x1c014001`, `0x00000048` — the packed companion of row 5 |
| 7 | `STATE_CLIPCULL` | `0x1c01d801`, `0x00000000` — polygon offset off |
| 8 | `STATE_RASTER` | `0x1c41c002`, `0`, `0` |
| 9 | `STATE_RASTER` | `0x1c421002`, `0x3f000000`, `0x0000000c` — point defaults |
| 10 | `STATE_VMODES` | `0x1080b005` + five vertex-mode words, `0x20004302` x4 then `0x20004300` |
| 11 | `STATE_CLIPCULL` | `0x1c016801`, `0x000000bc` — vertex output function |
| 12 | `STATE_RASTER` | `0x1c40e002`, `0x000000b4`, `0x000000b4` — raster output |
| 13 | `STATE_RASTER` | `0x1c40f002`, `0x0000008f`, `0x0000008f` — clip output |
| 14 | `STATE_CLIPCULL` | `0x1c01d001`, `0x0000001a` — packed-vertex selector |
| 15 | `STATE_RASTER` | `0x1c413002`, `0x000000c4`, `0x000000c4` — per-face cull functions |
| 16 | `PRIM_TRIANGLES` | `0x6201433a`, begin word, 3 x 6 floats, `0x61c00000` |
| 17 | `FLUSH_TRAILER` | `0x00400006`, `0x5b000002`, `0x5a000000`, `0x63800000`, `0`, `0x5a000001`, `0x5b000001` |

The viewport transaction (rows 2) in full, because it is the load-bearing one:

```c
	emit(0x10808006);
	emit_f(xscale); emit_f((float)((double)xscale + 4096.005));
	emit_f(yscale); emit_f((float)((double)yscale + 4096.005));
	emit_f(zscale); emit_f(zscale);
	/* the same vendor validator appends this exact PassThrough block:
	 * fixed viewport origin, drawable extent, and live geometry mode. */
	emit(0x0040000b); emit(0x5b000002); emit(0x5a000000);
	emit(0x61000006); emit(0xfffffc00); emit(0xfffffc00);
	emit(0x64000001); emit((H - 1) << 16);
	emit(0x61000001); emit(0x80201000);
	emit(0x5a000001); emit(0x5b000001);
```

The begin word and the execution routine:

```c
	uint32_t exec_word = (exec_fn << 22) | 0x70000401;	/* fn = 0x10 */
	uint32_t iva = 0x70003400;				/* RGB3 + XYZ3 */
	uint32_t begin1 = (exec_word & 0x8ffffbfe) | iva | 3;	/* count in bits [8:0] */
```

⚠ **The correct execution-function value is `0x10`, giving `0x74000401`. Function 0 — `0x70000401` —
wedges the engine**; the clean-versus-wedge pair was measured on hardware **[HW]**.

The stream is stored **little-endian on any host**, and the entries must tile it exactly (§14.10.2).

### 14.9.5 Which single omission produces zero pixels, and how to tell that apart from a wedge

The state whose absence produced a cleanly-fencing submission with zero fragments was the
**complete viewport transaction** — the six-float packet *plus* its trailing pass-through block
carrying the fixed viewport origin, the drawable extent and the live geometry mode **[HW]**. The
target binding, the clip frame, the state frame and the primitive selector were each reverse
engineered, implemented and hardware-tested first, with no effect.

Carry the general lesson rather than the specific fix: **a clean fence with zero pixels does not
localise the fault.** A fence proves the transfer was consumed and nothing more. Before hunting,
separate the three outcomes:

| Symptom | Means |
|---|---|
| Submission refused by the validator | a framing or class problem; the validator names the entry |
| Fence completes, no pixels | missing or wrong *state*; the stream is well-formed |
| Fence never completes, engine stops answering | a wedge — abort, capture the fault lines, then recover or reboot (§14.2.1) |

### 14.9.6 Completion, presentation and reading pixels back

**A clean fence is not a finished frame.** It proves the transfer was consumed; it does not prove
the geometry stage, the rasterizer, the fragment system or the resolver finished **[HW]**. A port
needs a separate render-finish boundary, and the drain ladder for it is the one in §14.6.4 —
including the fourth rung at `0x4010`.

Two consequences for the interface:

- **Colour readback must go through the ordered engine path**, not a host aperture load. The engine
  read returns bytes in red-green-blue-alpha order and reads whichever image the current colour mode
  selects, which tracks the draw buffer — so reading the *front* buffer needs an explicit interface
  flag **[HW]**.
- **Presentation is a control-plane fill held for the blank interval** (§14.7.6), so the sequence a
  client waits on should publish at the flip, not at the call's return.

---

## 14.10 Step 8 — validation and the ownership model for untrusted clients

### 14.10.1 What a client may never author

Everything in the kernel column of §14.9.1's table. The negative form is the useful one: **no
physical address, no transfer-bus destination, no routing word, no control block, no firmware
location and no start command may cross the interface.** A client that needs a render target names
one from a small enumeration and the kernel derives the address.

### 14.10.2 Entry-typed validation

The client submits two arrays: the command words, and a table of typed entries describing how those
words are tiled. Each entry is `{ type, offset_words, words, flags }`. The rules:

1. Entries must **tile the stream exactly** — contiguous, in order, no gaps, no overlap, ending at
   the last word. A cursor tracks coverage, and a mismatch is refused. This is what stops an
   undescribed word from smuggling an opcode.
2. Each range's **leading word must match its class** whitelist.
3. **State-load ranges must satisfy the header's own word-count rule** — the low 16 bits of a
   register-load header carry the payload count ([§8.3.2](08-command-stream.md)).
4. At most 1024 entries per submission, and the word count is bounded by the ring slot size.

The client side must check the same tiling property before it copies, which is what lets the copy
trust each entry's bounds (`mesa/.../wildcat_cs.c`, `wildcat_cs_entries_tile()`).

⚠ **The payload rule.** Primitive entries have the shape
`<header><begin><payload...><terminator>`, and the payload floats are **already little-endian** when
the packer writes them. A class that is not listed as payload-carrying has its floats swapped a
second time — and the submission is then **accepted**, because the headers were swapped correctly,
and draws nothing **[HW]**. Every new primitive class must join that list:

```c
static bool
wildcat_cs_entry_carries_payload(uint32_t type)
{
   return type == WC3C_CMD_PRIM_TRIANGLES ||
          type == WC3C_CMD_PRIM_POINTS ||
          type == WC3C_CMD_PRIM_LINES ||
          type == WC3C_CMD_PRIM_QUADS ||
          type == WC3C_CMD_PRIM_QUAD_STRIP ||
          type == WC3C_CMD_PRIM_POLYGON;
}
```

### 14.10.3 How the client's stream reaches the kernel safely

Copy it. The kernel copies the words out of the client's own address space, validates the **copy**,
and hands that copy to the ring — so the engine reads the kernel's memory and never the client's,
and a thread rewriting the buffer after validation cannot change what the hardware runs.

⚠ **Do not read the client's stream through a second kernel mapping.** On this host that is a
data-cache aliasing bug: the two virtual addresses index different cache sets for one physical page,
so well-formed streams are intermittently refused **[HW]**. Measured over 40 runs of one test per
arm:

| Variant | Failures | GL clients |
|---|---|---|
| flush + second mapping | 4 / 40 | fine |
| flush + linear read | 39 / 40 | fine |
| full cache-range flush | 0 / 40 | **time out** |
| **copy from the client's own address** | **0 / 40** | fine |

Of the two flush-based alternatives, one is a no-op on this host (it defers on a page whose mapping
is not mapped, which a shared-memory object's never is) and the other is correct but far too slow to
ship. The fix is to remove the second mapping, not to chase the alias.

One interface note worth knowing: **adding a field after the last existing field of a request record
is backward compatible** — the interface layer zero-fills when the kernel's record is larger and
dispatches on the command number, not the size **[HW]**.

### 14.10.4 Permissions

The shipped model, from `drm-wildcat/wildcat_main.c` (full table:
[§13.2.5](13-linux-reference-drivers.md#1325-drm-driver-registration-and-ioctl-permissions)):

| Operation | Who | Why |
|---|---|---|
| Discovery, system-memory buffer allocation | any file, render node included | read-only, or touches no device memory |
| 2D fill/copy/upload, presentation copy, scanout lease | the mode-setting owner only | they draw into, or choose, what the display shows |
| 3D submission, wait, clear, texture, readback, depth write, render targets, copies into textures | an authenticated client or a render-node client | under a display server or compositor the *server* holds the mode-setting role, so an owner-only check would reject every client draw |
| target select, pixel copy, multisample, accumulation | an authenticated client only | they act on the shared display target or on device-global stores |

The render node is what a Wayland client uses. Every destination check then runs per file: a
render node may write only a private target it bound itself, and never the display
([§12.12.1](12-buffers-and-presentation.md#12121-what-a-render-node-may-do)).

### 14.10.5 Device-global state and per-file ownership

The 3D context, the texture pool and the buffering mode are **device-global**; the validator makes
submission *safe*, not *concurrent*. What makes several clients workable is ownership checked per
file on every operation:

- **One exclusive display owner at a time.** While a file holds the exclusive double buffer, every
  other file's draw, clear, copy and swap into the display is refused
  ([§12.10.5](12-buffers-and-presentation.md#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path)).
  Refusing the second client's claim protects nothing by itself: a refused client still drew into
  the displayed image until every operation checked ownership **[HW]**.
- **Two destinations at once.** The display target and one private target live in disjoint memory,
  and each operation programs the submitting file's own destination before building commands
  ([§12.2.6](12-buffers-and-presentation.md#1226-two-live-destinations-per-file-target-selection)).
- **Release on close, unconditionally.** Tie every exclusive resource to the file that acquired it.
  Gating the release on task identity is how the vendor's own kernel leaks its deferred-clear
  ownership.
- **Retire deferred state on close** — see the tag-plane trap in §14.13 — before the next client
  can arm its own.

---

## 14.11 Step 9 — the feature ladder

### 14.11.1 Order of enablement

Each rung is one measurable behaviour, enabled behind its own advertised feature bit, tested on
hardware, and only then followed by the next. The order below is the one that worked, and the
reasons are dependency, not taste.

1. **Depth, blend, alpha, scissor.** Pure fragment state; no new transport, and they make any real
   test content correct.
2. **Textures**, then **texture sampling**, then **texture environments read from the client's
   program shape** rather than guessed. A lone sampler that is never diverted but silently rendered
   as a fixed environment is worse than a divert.
3. **Hardware transform and cull.** Nothing new is transported — the transform packet and the cull
   registers are in the stream from the start — but the primitive must accept the cull-enabled
   execution routines, so the client can hand the hardware object-space vertices plus a real matrix.
4. **Points and lines** as native primitives with their own bounded raster state.
5. **Fog.** It has two producers in the vendor driver, which is why it looks unimplementable while
   only one has been read.
6. **Polygon offset, polygon stipple, logic op.**
7. **Multitexture**: first both units bound, then the per-attribute vertex stream that actually
   feeds a second coordinate set. Those are two separate rungs and the first is useless alone.
8. **User clip planes, polygon mode, texture-coordinate generation.**
9. **Fixed-function lighting**, simple form first (directional lights, object-space) and the complex
   routine class after.
10. **Multisampling, accumulation, the deferred clear, the in-framebuffer copy.**

### 14.11.2 Native on this silicon

Feature bits and their contracts are in `drm-wildcat/wildcat_drm.h`, one comment block per bit,
which is the authoritative list. Summarised:

**Geometry stage:** transform and backface cull; fog, including with two texture units; user clip
planes; polygon mode line and point; texture-coordinate generation (linear, sphere, normal,
reflection); fixed-function lighting including multiple, positional and attenuated lights and the
local viewer; separate specular colour; and native points, lines, quads, quad strips and polygons.

**Fragment pipeline:** depth, blend, alpha and scissor; polygon offset; colour logic operations;
polygon stipple; texturing with two units and read texture environments; four-sample multisampling;
accumulation operations; the deferred clear; and in-framebuffer copy with zoom.

**Stencil** is fully proven in hardware but ships disabled by default, because the software
rasterizer keeps a depth/stencil shadow whose interaction with the hardware planes is unresolved
**[HW]**.

### 14.11.3 Permanently on the host processor, with the reason

| Feature | Reason |
|---|---|
| Mipmapped cube maps | the sampler's map slots are faces **exclusive-or** levels, proven three ways in the vendor stack **[VENDOR]** |
| Per-vertex material changes | no vendor transport; refused by name |
| Two-sided and spot lighting | not expressible in the vendor's light state |
| Lighting plus generated texture coordinates in one draw | a single-block conflict; measured negative with a stream verified register by register **[HW]** |

**Do not plan on custom microcode to lift the ceiling.** The missing higher-version features are
sampler and counter features on the fragment side, and the geometry processor's only output is the
vertex-request path; one firmware image serves every vendor stack, including one that advertises a
higher API version **[VENDOR]**. See [chapter 7](07-tomcat-microcode.md).

### 14.11.4 Feature advertisement and version negotiation

One read-only discovery record carries a major and minor version, a 64-bit feature bitmap, the
firmware mode and version, the resident segment ids, the rasterizer count, the per-submission
command byte limit, the texture upload limit, the framebuffer size and the texture pool size
(`struct drm_wildcat_get_info`).

Two rules that a port should adopt verbatim:

- **Userspace must read the limits, not hardcode them.** Both the command limit and the texture
  limit have changed **[HW]**.
- **A feature bit means "the kernel accepts this operation now"**: advertise it only from live
  state — firmware resident, engine not wedged, targets planned — and never set a bit before every
  stream shape it covers is accepted.

A note on the texture pool number: texture memory is **mirrored across rasterizers** — both hold the
same texels at the same address — so a board specified at 256 MB has a 128 MB addressable pool;
address bit 31 selects the second bank and the remaining bits are a bank-local offset **[VENDOR]**.
Consecutive mipmap levels must be placed in **alternate** banks: doing so took trilinear fill from
67 to 157 megapixels per second **[HW]**.

---

## 14.12 The hardware-test discipline

### 14.12.1 One step, one hardware test, one commit

Finish a step, harden it, test it on the hardware, commit it — do not accumulate bring-up
scaffolding across steps **[INFERRED]**. Fast iteration inside a step is fine; the deliverable is
the hardened version. On this hardware the alternative is not slower progress, it is an unattributable
wedge with three uncommitted changes in flight.

### 14.12.2 Instruments before theories

Build the raw probe before the recognizer. A probe that drives the engine directly answers an engine
question faster than the full userspace path, and the pixels should agree before any state-reading
logic is written **[INFERRED]**.

Some questions cannot be answered by looking at memory at all. **Which plane is being displayed is
in no readable register** — display selection is a control-plane fill — so a memory grab cannot
answer a display question. The instrument that says what is actually scanned out is the frame
signature register at `0x80c8` (write zero to arm, bit 31 valid) **[HW]**.

### 14.12.3 Interleaved comparisons and the drift problem

Measurements drift across a boot at constant temperature — one benchmark moved from 33.9 to 32.5
frames per second **[HW]**. Small A/B comparisons must be **interleaved**, not run back to back.

And quiet the console first: a slow serial console injects its own faults into timed runs and
can raise a spurious driver warning **[HW]**.

### 14.12.4 A green suite is necessary and never sufficient

- **"No regressions" means a per-test difference against the last accepted result set.** A suite's
  own regression line within a single run compares against nothing, and diffing against the run that
  introduced a bug hides it **[HW]**.
- A change can pass a small gate and still regress dozens of tests in the full conformance
  profile **[HW]**.
- Harnesses report false greens: a test dictionary that silently refuses to overwrite an entry and
  a runner that swallows the run's exit status were both seen **[HW]**. Check the arm count and the
  test count of every run you quote.
- Run the full test set after **every** step, not at the end of a batch.

---

## 14.13 Trap checklist

They are ordered by the step at which they first bite.

| # | Trap | Rule |
|---|---|---|
| 1 | A read can panic the machine | Read only from an allow-list whose bar is a prior successful read of that exact offset (§14.2.2) |
| 2 | A single read is not evidence | Capture twice and diff before believing a value (§14.2.2) |
| 3 | PCI power-management reset | Never reset the function through the bus: config space survives, MMIO stops answering, the next read panics (§14.2.1) |
| 4 | Inherited bus mastering | Clear it and zero the transfer registers before allocating anything (§14.3.3) |
| 5 | The broadcast routing plus a CPU store to FIFO offset 0 | Fatal; restore the resting routing first (§14.3.5) |
| 6 | Overlay index `0xff` | It is a transparency key: clamp to `0xfe` for an indexed console, and fill with `0xff` for truecolor (§14.4.2, §14.4.4) |
| 7 | The hidden tag planes | One engine fast-clear after every mode-set, or the image plane scans out as tile garbage (§14.4.4) |
| 8 | Host versus device byte order | Byte-swap **and** swap red with blue; a generic converter assumes the wrong source order (§14.4.3) |
| 9 | Zero-clip damage | Means full-frame, not "nothing changed" (§14.4.5) |
| 10 | Cursor commits repainting the screen | Skip the flush when the framebuffer is unchanged and there is no damage (§14.4.5) |
| 11 | The PLL strobe | Write literals; never read-modify-write it (§14.5.2) |
| 12 | Host-decodable aperture | The CPU decodes only inside a programmed plane, inside the desktop rectangle and below the `FB_INVALID` base (§14.5.5) |
| 13 | The engine idle bit | Not a frame boundary; the fourth drain rung is at `0x4010` (§14.6.4) |
| 14 | 2D after 3D | Restore the 2D machine state, in its own envelope (§14.6.5) |
| 15 | Control-block byte order | Little-endian in host memory on every host (§14.7.1) |
| 16 | Arming interrupts per transfer | Writing the status register before a start stalls the engine (§14.7.2) |
| 17 | Gating the handler on the summary bit | Too strict; real completions are dropped (§14.7.3) |
| 18 | Dequeued is not transferred | Require the busy bit clear as well, or corrupt host memory (§14.7.4) |
| 19 | The microcode tail | Contains no start command; the personality is whatever sits at address 0 (§14.8.2) |
| 20 | The container in hand | Parse it; images differ between vendor stacks (§14.8.1) |
| 21 | The constant block the container omits | Submit it after the firmware load (§14.8.4) |
| 22 | Execution function 0 | Wedges the engine; the untextured triangle routine is `0x10` (§14.9.4) |
| 23 | A clean fence with no pixels | Not a wedge and not a validation failure; look for missing state (§14.9.5) |
| 24 | The payload double-swap | A primitive class missing from the payload list is accepted and draws nothing (§14.10.2) |
| 25 | A second kernel mapping of the client stream | Cache aliasing; copy from the client's own address (§14.10.3) |
| 26 | Registers with no enable bit | The stipple field and the raster-operation field stay latched and **outlive the process**; arm every previous-value tracker at initialisation so the first frame of every context writes a known default **[HW]** |
| 27 | Sticky ownership flags | Any software fallback marks the resource software-owned, and ownership returns only through a native operation the flag itself blocks — one spurious mark drops a whole application to the host processor for its lifetime, invisibly (19.1 → 0.1 frames per second with zero native draws, while the renderer string still claimed native) **[HW]**. Hand a diverted draw's result back to the hardware — depth by the host depth write, colour as a textured quad — over the draw's own rectangle ([§13.6.7](13-linux-reference-drivers.md#1367-the-ownership-and-fallback-model)). An ownership flag is per **buffer**, not per attachment: depth and stencil share a resource and legitimately disagree |
| 28 | The deferred-clear tag plane | A single draw issued while a deferred clear is armed destroys the **whole** tag plane, not just the pixels it covers. Materialise before every draw; a clear arriving under an armed tag must merge with it or materialise first **[HW]** |
| 29 | The invented refresh clock | A display server with no real frame counter substitutes a 60 Hz clock and caps every client that does not set a swap interval — measured at 59.7 frames per second on a 75.03 Hz screen **[HW]** (§14.15.1) |
| 30 | Windowed rendering | One surface serves both attachments and draws anchor at the top-left render band regardless of window position, while the client library's window-system copy paints at the **window's** position — so a window at the origin overwrites fresh pixels with stale ones. Freshen before the copy, checkpoint on the buffer switch **[HW]** (§14.15.2) |
| 31 | A user BAR mapping during an in-place recovery | The recovery worker cannot see a process that mapped BAR0 or BAR1 through sysfs or `/dev/mem`; a read of that mapping while the board is being re-initialised panics the host. Tools must stop touching their mappings once the driver reports a wedge **[HW]** (§14.2.1) |
| 32 | Old addresses from vendor binaries | Documents written against one build of a vendor binary cite addresses that do not hold in another; the deltas differ in sign and magnitude, so a carried-forward address lands on unrelated code and produces plausible but wrong evidence **[VENDOR]** |

---

## 14.14 What an existing console driver gives you, and what it does not

The NetBSD `wcfb` driver (`netBSD/sys/dev/pci/wcfb.c`, `wcfbreg.h`) is a **passive** console
framebuffer driver: it assumes the boot firmware has already programmed the mode, the PLLs, the
converter and the buffer bases.

**What it contributes** — and this is genuine independent confirmation, arrived at without the
vendor binaries:

| Element | Value to a port |
|---|---|
| Window mapping: configuration `0x14` registers, `0x10` framebuffer | confirms §14.3.2 |
| Engine window selection from the subsystem id (`0x10443d3d` selects the `0x6000` window) | confirms §14.6.1 |
| Ten register offsets: status/done, geometry, stride, both scanout base pairs, palette pair, power state | the whole of §14.4.1 |
| The raster-operation encodings and the blit direction bits | §14.6.3 |
| A complete, working PIO 2D packet including the routing words it hardcodes | §14.6.1–14.6.3 |
| The four-state power-register encoding | §14.5.6, a refinement over "write 3" |

**What it does not contribute**: no PLL arithmetic, no sync or blanking timing, no mode table or
mode-set state machine, no monitor data channel, no hardware cursor, and no recovery from a real
display power-down (its own header says the states below standby need the chip reprogrammed and it
does not do it) **[VENDOR]**.

Its attach routine dumps a block of display registers to the console — its authors were *observing*
what the firmware had programmed, because they had no mode-setting code either **[VENDOR]**.

So: a NetBSD port starts at step 2 for free and must still do steps 3 through 9.

---

## 14.15 The minimal contract a display server and a 3D driver need from the kernel

### 14.15.1 Display server

From `xorg-video-wildcat/`, the DDX needs only:

| Requirement | Used for |
|---|---|
| A device whose driver name it can match | configuration-less start — the device is not VGA class, so the server's built-in PCI table picks the wrong driver or none |
| Dumb buffer create / map / destroy | its pixmaps |
| Mode-set and page flip | the screen |
| A **real** frame counter and timestamp, plus a queued blanking event | presentation; without it the server invents a clock (trap 29) |
| Damage-rectangle flush | the path that carries most 2D output in practice |
| A cursor plane | so a software cursor is not composited into the scanout |
| Buffer export and import | its shared-pixmap protocol |

Everything else is optional acceleration. Notably, in the reference stack the engine-backed upload,
solid and copy hooks are **correct but opt-in**: none of them beat the plain damage-flush path on
the application workload, so the default set is damage flush plus hardware cursor plus real
presentation. A port should not assume its acceleration hooks are a win — measure them against the
flush path on a real application, not on a synthetic 2D benchmark.

The configuration-less start is one file:

```
Section "OutputClass"
	Identifier "Sun XVR-1200 (3Dlabs Wildcat 4)"
	MatchDriver "wildcat"
	Driver "wildcat"
	Option "PrimaryGPU" "yes"
EndSection
```

### 14.15.2 3D driver

Smaller still. The whole userspace-to-kernel handshake in the reference Mesa winsys is one discovery
call (asked again at the shorter size an older kernel takes) and a major-version check. Buffers come from the generic dumb-buffer winsys on a primary node
and from system-memory GEM objects on a render node, where dumb buffers are refused
([§13.6.2](13-linux-reference-drivers.md#1362-file-roles)):

```c
   info.size = sizeof(info);
   have_info = drmIoctl(fd, DRM_IOCTL_WILDCAT_GET_INFO, &info) == 0;
   if (!have_info) {
      /* A kernel older than features2 takes only its own size. */
      memset(&info, 0, sizeof(info));
      info.size = offsetof(struct drm_wildcat_get_info, features2);
      have_info = drmIoctl(fd, DRM_IOCTL_WILDCAT_GET_INFO, &info) == 0;
   }
   have_info = have_info && info.abi_major == DRM_WILDCAT_ABI_MAJOR;
```

Beyond that it needs **submit** and **wait**, and then — one at a time, as the ladder climbs — a
clear, a texture allocate/upload, a readback, a copy, a target select and the presentation control.

Where a userspace 3D driver attaches is worth stating, because it decides how much work a port has:
the reference driver replaces the software rasterizer's *rasterize* stage, at the point where the
draw module hands over finished vertex positions. Everything above that — immediate mode, vertex
arrays, indexed drawing — arrives in the same shape and needs no separate path, and strips, fans and
quads are decomposed for free.

### 14.15.3 Discovery and versioning

One record, read-only, render-allowed, carrying versions, a feature bitmap, firmware state, board
parameters and every limit. See §14.11.4. Keep the major version as the compatibility gate, add
fields only at the end of the record, and never let a client hardcode a limit.

---

## 14.16 Notes per target system

**NetBSD.** Starts with the console driver of §14.14 and its module glue. Two specifics: the generic
firmware-framebuffer driver cannot initialise on this card — the boot firmware does not publish the
properties it inspects — and it greedily claims both PCI functions if configured, so it must be kept
out of the kernel configuration **[HW]**. The console driver reaches the accelerated path only for
the XVR-1200 subsystem id; other Wildcats fall back to a shadow framebuffer.

**A fresh Linux fork.** The reference driver is the answer; the only thing worth restating is that
an out-of-tree module must be rebuilt for each kernel version when symbol versioning is off, and
that a *bind* failure whose log banner has lost the driver name is a host memory-management symptom,
not a property of this card — one such symptom class was a platform bug, fixed in the host kernel,
after which load/unload cycles are clean **[HW]**.

**Haiku, Genode and other non-POSIX targets.** The two portable files (§14.1.3) compile with
`stdint.h` and nothing else. The parts that need real OS support are: coherent DMA memory whose bus
address the device can fetch from, one interrupt, and a way to serialise every engine producer
against every other one — the reference driver uses a single mutex for all of 2D, scanout, microcode
and 3D, and that is not an accident, since they all feed one FIFO.

**Any host with recoverable machine checks.** The device-side failure modes are unchanged; only the
consequences of touching a poisoned aperture differ. Keep the allow-list and the breadcrumb anyway —
they are cheap, and the breadcrumb is what turns "the board is behaving strangely" into a one-line
answer.

---

## 14.17 Open questions and unverified items

A port inherits the hardware questions still open in the chapter that owns each subject; this
guide has none of its own. The ones that change a port's design rather than a detail:

- **The second display head** is untouched: function 1 has never been driven, and interlace,
  stereo, genlock and the other mode flags were never ported
  ([§4](04-display-and-modeset.md), [§1](01-hardware-overview.md)).
- **A cold start on a host whose firmware never initialised the board.** The vendor initialisation
  is documented and replays on a warm board
  ([§3.7](03-probe-init-and-safety.md#37-the-vendor-initialisation-sequence)); it has never run on a
  board nothing else had initialised, and everything in §14.5 was validated against a board the boot
  firmware had already programmed.
- **Why the Cougar cannot answer a register read while an engine copy completes, or while it waits
  in the command stream.** The rule that avoids both is measured; the mechanism is not
  ([§11.14.6](11-textures.md#11146-the-engine-copy-into-a-texture-and-its-width-limit),
  [§12.4.5](12-buffers-and-presentation.md#1245-the-vendors-alternative-an-in-stream-vblank-wait)).
- **X-aware fullscreen exclusivity** is a design gap of the reference stack, not a hardware question,
  but every port that runs a display server meets it
  ([§12.10.5](12-buffers-and-presentation.md#12105-scanoutdirect-and-why-the-damage-flush-is-the-real-presentation-path)).
