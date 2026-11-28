# 5. The 2D engine

This chapter documents the ROP/2D engine reached through the command FIFO at BAR1 offset
`0x6000`: how the FIFO is fed, what the packets look like, which primitives are proven, how 2D and 3D
work share the same silicon, what a safe kernel-owned 2D interface looks like, and — because it is
the only large consumer of that interface — what the Xorg driver built on it does and why its engine
hooks default off. It assumes the
board model, endianness rules and safety constraints of [chapter 1](01-hardware-overview.md), the
register names of [chapter 2](02-register-map.md), and the DMA control-block protocol of
[chapter 6](06-dma-and-memory.md). The general command-stream grammar shared with 3D is
[chapter 8](08-command-stream.md); the fragment state these packets set is
[chapter 10](10-fragment-pipeline.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** what a vendor driver does (the function or table is named), **[INFERRED]** consistent with the evidence but not
proven. Offsets with no vendor name stay numeric.

---

## 5.1 Scope, and the two ways to reach the engine

### 5.1.1 There is no separate blitter

The "2D engine" is not a distinct block. It is the Cougar request processor executing a different
subset of the same opcode space the geometry path uses: `Rectangle2D`, the blit dispatcher and the
host-image write are Cougar opcodes exactly like `RasterizeTriangle` is, and they arrive through the
same FIFO port, obey the same packet framing and share the same fragment registers
([§1.4.4](01-hardware-overview.md)) **[VENDOR]**. Everything in this chapter is therefore a special
case of [chapter 8](08-command-stream.md); it is separated out because the 2D subset is the part that
works with no microcode resident and is what a console, an Xorg driver or a bring-up probe
needs first.

### 5.1.2 Two transports, one queue

| Transport | Path | Requirement |
|---|---|---|
| CPU stores (PIO) | `writel()` into BAR1 offset `0x6000` (`WC_JFB_ENGINE`) | none — works with no Tomcat microcode at all **[HW]** |
| DMA | a control block whose TBus destination word (the DMA engine's destination bus, [§1.4](01-hardware-overview.md)) is `0x6000` (`WC_TBUS_FIFO`) | passes *through* the Tomcat, so some microcode image must be resident ([§7.5](07-tomcat-microcode.md)) **[HW]** |

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_JFB_ENGINE	0x6000	/* Cougar/JFB 2D command FIFO (PIO) */
...
/* TBus destinations (word 6): */
#define WC_TBUS_FIFO		0x6000	/* JFB/Cougar command FIFO (writes) */
#define WC_TBUS_FIFO_RD		0x4000	/* FIFO readback path (reads) */
#define WC_TBUS_DB_READ		0x8000	/* pbuffer pixel DB read (device -> host) */
#define WC_TBUS_NULL		0x40f0	/* no-op sink (vendor wait-all fence) */
```

Both transports feed one queue and the same request processor consumes them, which is why a producer
that mixes them must serialise (see [§5.15.5](#5155-serialising-pio-against-dma)). The other three
TBus destinations exist for completeness: `0x4000` is the FIFO readback path, `0x8000` the pixel-DB
read target, and `0x40f0` a no-op sink the vendor uses as a wait-all fence **[VENDOR]**.

Which transport a driver should choose is a size question, not a correctness one. Small fixed
packets with no inline pixel payload (a solid fill, a copy, the fast clear) are cheapest as PIO: no
bounce buffer, no control block, no completion interrupt. A packet carrying pixels is a DMA payload,
because the alternative is one CPU store per pixel through the BAR0 aperture, which costs about
**380 ns per uncached 4-byte store** — roughly 780 ms for a full 1920×1080 frame, against 48–71 ms for the same
frame by DMA **[HW]** ([§5.15.2](#5152-raw-2d-under-geometry-microcode),
[§6.8.3](06-dma-and-memory.md)).

### 5.1.3 The vendor's PIO window is not this port

The RHEL3 kernel driver does not push its PIO packets at `0x6000`. Its FIFO writes go to a 256-word
(`0x400`-byte) window at BAR1 `0x1000`, with a write pointer that walks forward and resets to the
window base whenever the next packet would cross the end, under the free-space rule of
[§5.3.1](#531-the-vendors-free-space-rule-and-the-reference-drivers-idle-bit) **[VENDOR]**:

```
/* CGSetMachineState, RHEL3 wildcat_driver.o — the wrap, before a 3-word packet */
if (((uintptr_t)p & 0x3ff) + 12 >= 0x400)
        p = (u32 *)((uintptr_t)p & ~0x3ffu);
```

`CGTestPioWrite` writes the same window in `0x80`-word chunks with the same wrap. The 256-word
capacity is exactly what `PY_GRFSTAT`'s `0x100`-free-words-means-empty baseline implies
([§5.3.1](#531-the-vendors-free-space-rule-and-the-reference-drivers-idle-bit)). The reference Linux
driver writes single self-contained packets to `0x6000` instead and has never needed the pointer walk
or the wrap there **[HW]**; whether the two apertures are the same queue is **unknown**
([§5.20](#520-open-questions-and-unverified-items)).

---

## 5.2 The FIFO port: word order, endianness and the one fatal access

### 5.2.1 Every word on the wire is 32-bit little-endian

The device is little-endian; the reference host is big-endian sparc64. There is exactly one
conversion per boundary and each boundary is proven separately:

| Boundary | Conversion | Note |
|---|---|---|
| PIO command words | `writel()` | the accessor already byte-swaps on this host, so the emitter passes host-order constants **[HW]** |
| DMA command payload in host memory | `cpu_to_le32()` on every word | built by hand; the words must be little-endian *in memory* before the engine fetches them **[HW]** |
| DMA control blocks | `cpu_to_le32()` on build, `le32_to_cpu()` on the link word | a separate boundary from the payload, proven separately **[HW]** |
| Inline pixels inside an image write | already-converted, copied verbatim | see [§5.10.2](#5102-pixels-are-copied-verbatim-in-scanout-wire-order) |

The consequence for a porter: the *same* packet is spelled two different ways depending on transport.
The one packet the tree carries in both spellings is the 22-word ROP fill — identical words,
different conversion owner:

```c
/* drm-wildcat/wildcat_regs.h, wc_rop_jfb() — PIO */
writel(WC_CG_PACKET_HEADER(22), reg);
writel(WC_CG_ENVELOPE_OPEN_TOKEN, reg);
...
/* drm-wildcat/wildcat_dma.c, wc_build_rop_fill() — the same packet as a DMA payload */
b[i++] = cpu_to_le32(WC_CG_PACKET_HEADER(22));
b[i++] = cpu_to_le32(WC_CG_ENVELOPE_OPEN_TOKEN);
```

(The 15-word `wc_fill_jfb` packet of [§5.8](#58-solid-fill) has no DMA twin; it is PIO only.)

Do not add a second, "global" byte-order switch: every builder converts unconditionally with
`cpu_to_le32()`, and a driver-wide endianness selector has no boundary it can correctly own.

### 5.2.2 The one access that is fatal

> **Never CPU-store to the FIFO command port at BAR1 `0x6000 + 0` while the broadcast routing
> `0x010f01ff` is installed.** Restore the resting routing first.

The rule is narrow, and the narrowness matters. The prohibition is about the **aperture word under
that routing**, not about the routing word itself: the reference driver writes `0x010f01ff` on every
mode-set and then writes *displaced* registers in the same window under it, in production, with no
fault **[HW]**. A blanket "never install `0x010f01ff`" would forbid a sequence that works. What is fatal is a fast-clear packet pushed word by word into
offset `+0` of that window: the store takes a deferred bus error, which on sparc64 is a kernel panic
and not an error return ([§3.14.4](03-probe-init-and-safety.md)) **[HW]**.

The vendor never does it either. In the Solaris `jfb` driver every `Init3` store into the `0x6000`
window is displaced (offsets `+0x40` and `+0x10`) and there is no store to offset 0
anywhere, while `jfb_flush_one_screen` feeds the FIFO by DMA to TBus `0x6000` rather than by a CPU
store **[VENDOR]**. A useful corollary: the vendor machine-start sequence is *not* excluded by this
rule, because all of its writes in that window are of the displaced kind.

### 5.2.3 Re-assert the routing before every FIFO write

The rule above is enforced structurally rather than remembered: every 2D entry point in the reference
driver writes the known-good resting routing into `CG_GSR` immediately before pushing words —
`wc_2d_op()`, `wc_2d_upload()`, the machine-state restore, the fast-clear retire and the mode-set
fast-clear site. The two producers that do not (the 8-bpp heal copy in `wildcat_flush_rect()` and the
probe self-test) run only under a routing the mode-set path has already restored; a port should
re-assert unconditionally.

```c
/* drm-wildcat/wildcat_dma.c, wc_2d_op() */
wc_write_gsr(wc, wc->gsr_main);		/* known-good routing (no-op if set) */
ret = wc_restore_2d_machine_locked(wc);
```

`gsr_main` is the value scanout rests under, composed as
`0x010f0000 | (1 << 8) | ((1 << nCougars) - 1)`; on this two-Cougar board that is `0x010f0103`
(`WC_GSR_BOOT`), which is also the value read at a fresh boot **[HW]**. Routing is covered in [§1.8.1](01-hardware-overview.md) and
[§2.9](02-register-map.md); for 2D the only rule that matters is that a FIFO write must never be
issued under a routing the producer did not choose.

---

## 5.3 Flow control

### 5.3.1 The vendor's free-space rule, and the reference driver's idle bit

The vendor gates PIO FIFO writes on a free-space count; the reference driver does not, and uses the
engine-idle bit instead. Every RHEL3-kernel FIFO producer — `CGSetMachineState`, `CGTestPioWrite`,
`CGFBufBlit` — spins on a cached free-word count and refills it from `PY_GRFSTAT`, then subtracts the
packet's own word count from the cache **[VENDOR]**:

```
/* CGSetMachineState, RHEL3 wildcat_driver.o — before its 3-word packet; the
   same shape guards its 7- and 18-word packets and every other FIFO producer */
while (fifo_words_available < 3)
        fifo_words_available = regs[0xc05] & 0x3ff;
fifo_words_available -= 3;
```

`regs` is a pointer to 32-bit words, so index `0xc05` is BAR1 byte `0x3014` — `PY_GRFSTAT`.

The reference Linux driver builds much smaller, self-contained packets at the `0x6000` port and
relies on the engine-idle bit of the routed Cougar status register `WC_STATUS` (`0x8044`, the
vendor's `CG_CSR` word `0x2011`): bit `0x4` set means idle/done. A producer waits for idle before it
pushes and again after it pushes:

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_STATUS	0x8044
#define WC_STATUS_DONE	0x00000004	/* 2D engine idle/done */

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

The spin is bounded (one million microsecond iterations); a timeout is a wedge, not a retry
([§5.3.3](#533-the-wedge-latch)). The vendor's own status decode `WCReadProcStatus` confirms the bit
names: its `/proc` dump prints `CG_CSR` and reports "Cougar:%ld is not idle" on bit `0x4`, "has a
request error" on bit `0x100`, and request data present on bit `0x10` **[VENDOR]**.

The reference driver reads the same count for a different job — as a drain rung, not as a gate. Its
sense is the one a porter is most likely to invert: `PY_GRFSTAT` (`0x3014`, vendor-named in the RHEL3
kernel's register dump) carries in its low 10 bits the number of **free** words in the 256-word
graphics input FIFO, so `0x100` means empty and the occupancy is `0x100 - (v & 0x3ff)` — exactly the
form the same `/proc` decode prints as "Python Input FIFO has %ld words in it" **[VENDOR]**. Hence
the vendor's ubiquitous `(v & 0x3ff) != 0x100` drained-spin. Bits 16–25 report an output-FIFO quantity in units of
two words **[VENDOR]**.

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_PY_GRFSTAT		0x3014
#define WC_GRFSTAT_IN_MASK	0x3ffu
#define WC_GRFSTAT_IN_EMPTY	0x100u
```

Input-FIFO overflow and output-FIFO underflow are named interrupt sources in `PY_CSR` (`0x3000`) at
bits `0x00100000` (`INT_FIFO_OVERFLOW`) and `0x00200000` (`INT_FIFO_UNDERFLOW`) **[VENDOR]**. The
reference driver acknowledges them and has no recovery for them; nothing has been observed to raise
them.

### 5.3.2 The drain ladder

"Idle" has four rungs, and the first three can all read idle while a rasterizer sweep is still in
flight **[HW]**. The ladder as the reference driver runs it:

| Rung | Test | Register |
|---|---|---|
| 1 | all DMAs complete | `WC_DMA_CTRL` (`0x3040`) bit `0x4` clear **and** `WC_DMA_NEXTCB` (`0x3048`) zero |
| 2 | graphics input FIFO empty | `WC_PY_GRFSTAT` (`0x3014`) low 10 bits `== 0x100` |
| 3 | Cougar idle | `WC_STATUS` (`0x8044`) bit `0x4` set |
| 4 | Tomcat idle | `WC_TC_STAT` (`0x4010`) bit `0x4` set |

The vendor's own sequence has the same four rungs in the same order but a different rung 3: its
`TCProcessRequestBuffer` tests all-DMAs-complete → `PY_GRFSTAT` empty → `PY_GRFSTAT` bit `0x8000` →
Tomcat idle **[VENDOR]**. `WC_STATUS` bit `0x4` is the reference driver's substitute for that third
rung; both bits are readable live on this board **[HW]**.

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_TC_STAT		0x4010
#define WC_TC_STAT_IDLE		0x4u
```

Rung 4 is what distinguishes "the command was consumed" from "the picture is finished": a
bottom-up full-screen clear released against the first three rungs was cut mid-sweep and presented a
partial frame **[HW]**. Ordinary 2D producers use rung 3 alone (`wc_rop_wait`) and are correct
because they also drain the DMA ring first; anything that *releases a frame* needs all four
([§12.4](12-buffers-and-presentation.md)), and so does the transition from geometry to 2D state
([§5.14.3](#5143-when-the-restore-runs)): after 3D work the Cougar can read idle while Tomcat still
holds the tail of a frame.

### 5.3.3 The wedge latch

A timeout on any of these waits latches the device:

```c
/* drm-wildcat/wildcat_dma.c */
static void wc_engine_wedge(struct wildcat_device *wc, const char *where)
{
	if (atomic_cmpxchg(&wc->engine_wedged, 0, 1) == 0) {
		...
		wc_mark_write(to_pci_dev(wc->drm.dev), WC_MARK_WEDGED);
		...
		drm_err(&wc->drm,
			"engine wedged after %s; rejecting new DMA/2D/3D work\n",
			where);
	}
}
```

Once latched, every 2D entry point returns `-EIO` before touching a register. The latch is
load-bearing, not cosmetic: while it held, the machine stayed up and 2D failed cleanly **[HW]**.
Three properties a porter must reproduce:

1. **Reloading the driver is not a recovery.** A fresh probe has no memory of the wedge, walks to
   display enable, writes the FIFO on the way, collects PCI retries at `0x6000`, and the next
   ordinary register read takes an irrecoverable bus error — a panic **[HW]**. What does recover
   depends on the wedge: a responsive aperture can be re-initialised in place, a poisoned one needs a
   reboot ([§3.14.8](03-probe-init-and-safety.md)).
2. **It must be persisted outside the driver.** The reference driver writes a one-byte breadcrumb
   into the device's own PCI configuration space so a later load refuses instead of panicking. It
   uses the `PCI_INTERRUPT_LINE` byte — writable, ignored by this device, and preserved across a
   driver reload — writing a wedge marker from the latch and clearing it on a clean teardown, so a
   fresh probe reads the marker and refuses before it touches a register.
3. **A wedge poisons the aperture once geometry microcode is resident**, and an unattended damage
   worker will walk into it on its own — the console flush path reaches the FIFO from a workqueue
   with no user action, and the resulting fault arrives as a *register* bus error, not a DMA
   timeout, so the latch never even sets **[HW]**. Without geometry microcode resident the same
   naked access does nothing at all, which is the negative control that proves the mechanism.

> **Any deliberate wedge experiment must run with the in-kernel console client disabled** — the
> reference driver's `nofbdev=1`. Without it there is no window in which to observe anything: the
> damage worker reaches the poisoned aperture from a workqueue within a frame or two and panics the
> machine with no user action **[HW]**. Wedge handling as an instrument is
> [§15.13.1](15-testing-and-instruments.md).

---

## 5.4 Packet framing

Every 2D packet has the same three-layer shape: a chunk header, a PassThrough/PassToken envelope,
and a body of opcode words each of which carries its own length rule.

### 5.4.1 The chunk header

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_PACKET_HEADER_TAG		0x40	/* bits [23:16] of the DMA chunk prefix */
#define WC_CG_PACKET_HEADER(body_words) \
	((unsigned int)WC_CG_PACKET_HEADER_TAG << 16 | (unsigned int)(body_words))
```

The header's top byte is **zero**, so it lands in neither opcode space and the request processor
consumes it before dispatch **[VENDOR]**. `0x40` is a tag at bits [23:16], not an opcode top byte —
a blanket "the top byte is the opcode" rule mislabels it. The low half is the count of body words
that follow. The Solaris command-stream validator `process_cougar` recognises it as a chunk-length
prefix outside its opcode switch **[VENDOR]**.

### 5.4.2 The PassThrough/PassToken envelope

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_ENVELOPE_OPEN_TOKEN	WC_CG_PASS_TOKEN(2)	/* 0x5b000002 */
#define WC_CG_ENVELOPE_OPEN		WC_CG_PASS_THROUGH(0)	/* 0x5a000000 */
#define WC_CG_ENVELOPE_CLOSE		WC_CG_PASS_THROUGH(1)	/* 0x5a000001 */
#define WC_CG_ENVELOPE_CLOSE_TOKEN	WC_CG_PASS_TOKEN(1)	/* 0x5b000001 */
```

The body opens with `PassToken(2)` then `PassThrough(0)` and closes with `PassThrough(1)` then
`PassToken(1)`. The RHEL3 system validator opens every Cougar register frame this way and closes it
this way **[VENDOR]**.

**The envelope's "PassThrough" has nothing to do with the pass-through microcode image of
[§5.15](#515-carrying-2d-packets-over-dma), nor with the routing pass-through bit the vendor's status
decode prints; the three uses of the word are unrelated
([§1.8.5](01-hardware-overview.md)).**

**This envelope is functional protocol, not decoration.** With geometry microcode resident, a Cougar
register load sent without it is parsed by the Tomcat as its own command and stalls the FIFO. The
reference driver hit this twice: sending the 2D machine-state record naked left the following DMA
stuck with the control register reading `0x00000007` forever **[HW]**. The rule applies to every
`0x5x`/`0x6x`-class word in every submission, PIO or DMA. It is also precisely why raw 2D packets
survive resident geometry microcode at all ([§5.15.2](#5152-raw-2d-under-geometry-microcode)).

There are two ways to satisfy it, and both are the vendor's:

- **Inline framing per sub-packet** — what the reference driver does everywhere, and what every
  emitter in this chapter shows.
- **A stream-level open section** — the RHEL3 kernel's `CGSetMachineState` sets bit 31 of its
  machine-state word, emitting `{0x00400002, 0x5b000002, 0x5a000000}` once, after which raw Cougar
  register writes stream unframed until the matching close **[VENDOR]**. Mixing the two is an
  error: the reference driver's producers are independently framed, so its machine-state restore
  closes the section it opens rather than leaving it open ([§5.14.2](#5142-the-restore-packet)).

### 5.4.3 Length rules inside the body

A body word's length depends on its opcode. The three rules a 2D packet meets:

| Word class | Body length |
|---|---|
| One-word opcodes (`0x54`, `0x5a`, `0x5b`, `0x5c`, `Rectangle2D` `0x11`) | 1 word, plus whatever fixed operands the primitive's caller appends |
| Bank load (`0x61`–`0x64`) | `popcount(word & 0xffffff) + 1`; payloads follow in **ascending register order** |
| Host image write (`0x31701080`) | 1 opcode word + 2 packed operand words (dest origin `(y<<16)\|x`, extent `(h<<16)\|w`) + `w * h` inline pixel words; with its own envelope the chunk header therefore carries `w * h + 7` |

The bank-load rule is the one that bites: the decoder consumes exactly `popcount(mask)` payload
words, so a group word whose payload list is short by one silently swallows the next command word.
[§5.11.3](#5113-a-naming-tension-worth-knowing-about) is a live instance of exactly that ambiguity.

Note that the geometry classes use a different rule again: a register-load word's payload count lives
in bits [10:0] ([§8.3.2](08-command-stream.md)), while the chunk header's own count is its low 24
bits. Do not carry the 2D reading across.

---

## 5.5 Routing words inside the stream

Two opcodes route *inside* the command stream and must not be confused with the `CG_GSR` register:

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_SET_PIPELINE_ROUTING(operand) \
	(WC_CG_OPCODE(WC_CG_OP_SET_PIPELINE_ROUTING) | (unsigned int)(operand))
#define WC_CG_SET_PIPELINE_LOAD_ROUTING(mask) \
	(WC_CG_OPCODE(WC_CG_OP_SET_PIPELINE_LOAD_ROUTING) | (unsigned int)(mask))
#define WC_CG_LOAD_ROUTING_ALL		WC_CG_SET_PIPELINE_LOAD_ROUTING(0xffu)
```

- **`SetPipelineRouting` (`0x54`)** selects which Cougar functional units the following packets
  target **[VENDOR]**.
- **`SetPipeLineLoadRouting` (`0x5c`)** selects which Cougars receive the following register loads;
  bit *n* selects Cougar *n*, and `0xff` is the vendor's everything-selected word that every stream
  restores afterwards **[VENDOR]**.

The standalone 2D packets in the reference driver carry a fixed pair:

| Word | Value | Where |
|---|---|---|
| `SetPipelineRouting` | `0x54ff0303` | `wc_fill_jfb`, `wc_copy_jfb`, `wc_rop_jfb`, `wc_fast_clear` |
| `SetPipeLineLoadRouting` | `0x5c0000ff` | the same four |
| `SetPipelineRouting` (machine-state restore) | `0x54ff03ff` | `wc_2d_machine_state_jfb` |

The 24-bit `SetPipelineRouting` operand is only partly decoded. What is citable is that bits [15:8]
carry the subsystem / Cougar mask: the RHEL3 DDX composes its restore word as
`0x54ff00ff | ((1 << numCougars) - 1) << 8` (`WCSubsequentScreenToScreenCopy`), which on this
two-Cougar board evaluates to `0x54ff03ff` — the same word the RHEL3 kernel takes from its screen
record's colour-routing field, whose subsystem mask is 3 here **[VENDOR]**. The reference tree names
that word the *colour* route and `0x54ff0303` the *alpha* route (`WC3D_MSAA_COLOR_ROUTE` /
`WC3D_MSAA_ALPHA_ROUTE`, `drm-wildcat/wildcat_3d_bootstrap.h`).

The low byte's meaning is **unknown**. `0x54ff00ff` is the vendor's one-unit broadcast word,
`0x540800ff` is what the client-side validator `__C3ValidateSystem` emits with two texture units
enabled, and `0x54ffffff` is what the RHEL3 kernel's tile-move blit `CGFBufBlit` sends **[VENDOR]**.
A port should therefore copy the exact word its reference packet uses rather than compose one: the
four standalone 2D producers use `0x54ff0303` and the machine-state restore uses `0x54ff03ff`, both
proven as literals on hardware **[HW]**. The general grammar of these two opcodes is
[§8.5](08-command-stream.md).

The DDX additionally takes a per-display-segment routing word `0x54ffNNff` out of its screen-segment
descriptor ([§5.11.4](#5114-the-vendors-per-segment-routing)). A single-display driver does not need
the segment machinery.

---

## 5.6 The register banks a 2D packet loads

### 5.6.1 The bank-load word

Four opcodes each load a window of 24 consecutive Cougar registers. The command word is
`opcode << 24 | bitmask`, where bit *k* selects the register at `base + k`; the payload count is the
mask's popcount and payloads follow in ascending register order **[VENDOR]**.

| Opcode | Vendor name | Window |
|---|---|---|
| `0x61` | `LoadRasterizationRegisters` | `0x2080`–`0x2097` |
| `0x62` | `LoadTextureRegisters` | `0x2098`–`0x20af` |
| `0x63` | `LoadFragmentRegisters` | `0x20b0`–`0x20c7` |
| `0x64` | `LoadFragmentSystemRegisters` | `0x20c8`–`0x20df` |

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_LOAD(op, off) \
	(WC_CG_OPCODE(op) | (1u << ((unsigned int)(off) - WC_CG_BANK_##op##_BASE)))

#define WC_CG_LOAD_RANGE(op, first, last) \
	(WC_CG_OPCODE(op) | \
	 ((2u << ((unsigned int)(last) - WC_CG_BANK_##op##_BASE)) - \
	  (1u << ((unsigned int)(first) - WC_CG_BANK_##op##_BASE))))
```

The window bases are **derived**, not read from a name table: no binary prints a bank word next to a
register name. The reference header pins them with a block of build-time assertions, one per word
the tree actually emits, so a wrong base is a compile failure rather than a wedged board — the same
technique is worth copying into any port.

### 5.6.2 The three single registers a 2D packet loads

| Load word | Register | Meaning | Payload |
|---|---|---|---|
| `0x61080000` | `0x2093` `CG_PCI_FG_COLOR` | 2D foreground colour | hardware red-low pixel value |
| `0x63004000` | `0x20be` `CG_DLCTRL` | ternary ROP / logic-op control | see [§5.7.1](#571-cg_dlctrl-holds-two-x11-gx-selectors) |
| `0x63008000` | `0x20bf` `CG_IMGWRTMASK` | plane / RGBA write mask | see [§5.7.2](#572-cg_imgwrtmask-and-the-alpha-plane-doctrine) |

`0x2093` carries two vendor names and both are real. The RHEL3 kernel's own register dump labels it
`CG_FOGCLR`; the DDX's long-name table calls it `CG_PCI_FG_COLOR`; the working 2D solid fill loads it
with a foreground colour and renders correctly **[HW]**, while the hardware fog path sends its colour
to `CG_FOGCTRL`'s group and never emits a bank-`0x61` bit-19 load at all **[VENDOR]**. The reference
header keeps the dump's verbatim name and defines `CG_PCI_FG_COLOR` as an alias for code that means
foreground. See [§9.15](09-geometry-engine.md) for the fog side.

### 5.6.3 The two composite groups

Two multi-register groups recur verbatim in the 2D packets and are worth naming:

```c
/* drm-wildcat/wildcat_cougar_regs.h */

/* Fragment group of the 2D ROP fill / blit: alpha+depth test control, then the
 * run CG_DLCTRL (ternary ROP), CG_IMGWRTMASK (planemask), CG_MSCTRL. */
#define WC_CG_2D_FRAGMENT_GROUP \
	(WC_CG_LOAD(0x63, CG_ADTSTCTRL) | \
	 WC_CG_LOAD_RANGE(0x63, CG_DLCTRL, CG_MSCTRL))

/* The same group as the machine-state packet sends it: plus CG_STEN. */
#define WC_CG_2D_FRAGMENT_GROUP_STEN \
	(WC_CG_2D_FRAGMENT_GROUP | WC_CG_LOAD(0x63, CG_STEN))

/* Fragment-system group of the 2D packets: window origin + desktop-clip enable,
 * then mask control + plane-set (colour) mode. */
#define WC_CG_2D_WINDOW_GROUP \
	(WC_CG_LOAD_RANGE(0x64, CG_WNDORG, CG_DSKTPCLPCTRL) | \
	 WC_CG_LOAD_RANGE(0x64, CG_MSKCTRL, CG_PLSCTRL))
```

Their values and payload orders, which fall out of the ascending-register rule:

| Group word | Registers, in payload order |
|---|---|
| `0x6301c080` | `CG_ADTSTCTRL` `0x20b7`, `CG_DLCTRL` `0x20be`, `CG_IMGWRTMASK` `0x20bf`, `CG_MSCTRL` `0x20c0` |
| `0x6301c280` | the above plus `CG_STEN` `0x20b9`, which sorts second |
| `0x64000303` | `CG_WNDORG` `0x20c8`, `CG_DSKTPCLPCTRL` `0x20c9`, `CG_MSKCTRL` `0x20d0`, `CG_PLSCTRL` `0x20d1` |

---

## 5.7 ROP and plane mask

### 5.7.1 `CG_DLCTRL` holds two X11 GX selectors

`CG_DLCTRL` (`0x20be`, load word `0x63004000`) is the ternary raster-operation control. Its field map
comes from the vendor's fragment-register validator `__CGValidateFragmentRegisters`, whose store is
the authority **[VENDOR]**:

| Bits | Field |
|---|---|
| 19:16 | ternary ROP selector A |
| 23:20 | ternary ROP selector B — the validator writes the **same** code to both **[VENDOR]** |
| 0 | a flag whose only known source is the vendor clear producer's packed-colour bit; what the hardware does with it is untraced, and every driver in this set writes 0 **[INFERRED]** |
| others | zero |

**The selector is literally the X11 `GX*` ROP code.** That is why the three constants a 2D driver
needs look the way they do:

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_ROP_CLEAR	0x00000000
#define WC_ROP_COPY	0x00330000
#define WC_ROP_SET	0x00ff0000
```

`GXcopy` is 3, duplicated into both nibbles gives `0x33`; `GXset` is `0xf`, giving `0xff`; `GXclear`
is 0. All sixteen selector values were confirmed on hardware through the GL logic-op path
([§10.10](10-fragment-pipeline.md)) **[HW]**. GL numbers `GL_CLEAR`…`GL_SET` as `0x1500`…`0x150f`
precisely so that `enum & 0xf` *is* the GX code, so no translation table is needed anywhere.

**The DDX does not duplicate the nibble.** Its helper `wcSetROP` writes `rop << 16`, and its callers
are the XAA hooks `WCSetupForSolidFill`, `WCFillSolidRects`, `WCSetupForScreenToScreenCopy` and
`WCFillImageWriteRects`, which `WCInitXAA` installs with every ROP flag word zero — so the framework
hands them the raw X11 `alu` and a `GXcopy` fill programs `CG_DLCTRL = 0x00030000`: selector A
only, selector B left zero **[VENDOR]**. Both forms are in use in the vendor stack, sometimes in one
binary: the RHEL3 kernel's `CGSetMachineState` writes `0x00030000` in its 7-word screen-select packet
and `0x00330000` in its 18-word default-state packet, and the client-side
`__CGValidateFragmentRegisters` always duplicates **[VENDOR]**. Whether the two selectors must agree
for a 2D primitive is therefore **unknown**; the reference driver always sends the duplicated form,
which is proven **[HW]**.

One published ROP list circulating from third-party sources gives `0x00cc` for XOR. That does not fit
the proven encoding — under the duplicated-nibble rule `GXxor` (6) is `0x00660000` — and should be
treated as an unverified transcription. Only the three constants above are emitted by any driver in
this set.

### 5.7.2 `CG_IMGWRTMASK` and the alpha-plane doctrine

`CG_IMGWRTMASK` (`0x20bf`, load word `0x63008000`) is the per-plane write mask. Every X-facing 2D
writer in the reference driver carries `0x00ffffff` and leaves bits 31:24 alone:

```c
/* drm-wildcat/wildcat_dma.c */
#define WC_2D_PLANEMASK	0x00ffffffu
```

The reason is an ownership rule rather than a hardware constraint. The X server runs a depth-24
visual, so X, the console and every damage flush own the RGB bytes only — while the GL stack reads
real destination alpha back from the same glass. A full-word 2D write therefore destroys state it has
no claim to: the window-system copy lands as a damage write and zeroes the alpha a client has just
drawn **[HW]**. Diagnostic and internal writers
(self-test fills, benchmarks, the tag machinery) keep writing full words, and the 3D paths are
untouched.

The oracle for this — the hardware test that decides, without a human looking at the screen, whether
the rule still holds — is explicit: the upload test snapshots the destination alpha bytes, performs
two uploads from sources with non-zero alpha, and requires the glass alpha byte-identical throughout
(`drm-wildcat/tests/wc2dupload.c`) **[HW]**.

---

## 5.8 Solid fill

### 5.8.1 The packet

`Rectangle2D` (opcode `0x11`, word `0x11000000`) fills a rectangle of the engine's current surface
with the foreground colour under the current ROP and plane mask. The reference emitter is the RHEL3
DDX's `WCSetupForSolidFill` + `WCSubsequentSolidFillRect` sequence wrapped in the standalone routing
and envelope framing:

```c
/* drm-wildcat/wildcat_regs.h */
static inline void wc_fill_jfb(void __iomem *regs, int x, int y, int w, int h,
			       u32 colour, u32 rop, u32 planemask)
{
	void __iomem *reg = regs + WC_JFB_ENGINE;

	writel(WC_CG_PACKET_HEADER(15), reg); writel(WC_CG_ENVELOPE_OPEN_TOKEN, reg); writel(WC_CG_ENVELOPE_OPEN, reg);
	writel(WC_CG_SET_PIPELINE_ROUTING(0xff0303u), reg); writel(WC_CG_LOAD_ROUTING_ALL, reg);	/* spr / splr */
	writel(WC_CG_LOAD(0x61, CG_PCI_FG_COLOR), reg);
	writel(colour, reg);					/* foreground */
	writel(WC_CG_LOAD(0x63, CG_DLCTRL), reg);
	writel(rop, reg);					/* ROP */
	writel(WC_CG_LOAD(0x63, CG_IMGWRTMASK), reg);
	writel(planemask, reg);					/* planemask */
	writel(WC_CG_OPCODE(WC_CG_OP_RECTANGLE_2D), reg);	/* Rectangle2D */
	writel(WC_COORDS(x, y), reg);				/* dest origin */
	writel(WC_COORDS(w, h), reg);				/* extent */
	writel(WC_CG_ENVELOPE_CLOSE, reg); writel(WC_CG_ENVELOPE_CLOSE_TOKEN, reg);
}
```

Fifteen body words. Coordinates are packed by one macro used everywhere in this chapter:

```c
#define WC_COORDS(x, y)	(((u32)(y) << 16) | ((x) & 0xffff))
```

so the primitive takes `(y << 16) | x` then `(h << 16) | w` — origin then extent, both in screen
pixels of the engine's current surface. That surface is the 32-bpp IMAGE plane after the truecolor
mode-set ([§4.5.3](04-display-and-modeset.md)).

`colour` is the **hardware** pixel value, red-low; the caller converts
([§5.10.2](#5102-pixels-are-copied-verbatim-in-scanout-wire-order)). `rop` is a pre-shifted ROP word,
normally `WC_ROP_COPY` so the destination becomes the foreground.

### 5.8.2 What a fill is used for

Besides the obvious, the 2D solid fill is on the hot path of GL workloads: a single-buffered
`glClear` is implemented in the kernel by calling the same whitelisted primitive
(`drm-wildcat/wildcat_main.c`, the `SUBMIT_CLEAR` branch), because a full-screen `Rectangle2D` is the
cheapest way to paint the whole surface. A double-buffered clear takes the fragment-clear packet
instead, so that the *hidden* image changes ([§12.3](12-buffers-and-presentation.md)).

### 5.8.3 Proven cases

The fill oracle checks nine cases byte-exactly against the requested canonical `XRGB8888` value at
every corner and the centre: a full-frame clear, red/green/blue rectangles, a 1×1, an odd 3×7, an odd
17×3, the bottom-right boundary rectangle, and a full-width one-pixel line — all pass **[HW]**.

---

## 5.9 Screen-to-screen copy

### 5.9.1 The packet

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_JFB_BLIT_MODE	0x2200010d
#define WC_JFB_BLIT		0x33f01000
#define WC_BLT_BACKWARDS_Y	(0x08 | 0x02)
#define WC_BLT_BACKWARDS_X	(0x04 | 0x01)
```

The copy dispatcher is `0x33f01000 | dir` followed by three packed coordinate words **in the order
destination, extent, source**. The shipped truecolor emitter is modelled directly on the DDX's
`WCSubsequentScreenToScreenCopy` single-display path:

```c
/* drm-wildcat/wildcat_regs.h, wc_copy_jfb() — 14 body words */
writel(WC_CG_PACKET_HEADER(14), reg); writel(WC_CG_ENVELOPE_OPEN_TOKEN, reg); writel(WC_CG_ENVELOPE_OPEN, reg);
writel(WC_CG_SET_PIPELINE_ROUTING(0xff0303u), reg); writel(WC_CG_LOAD_ROUTING_ALL, reg);	/* spr / splr */
writel(WC_CG_LOAD(0x63, CG_DLCTRL), reg);
writel(WC_ROP_COPY, reg);				/* ROP = copy */
writel(WC_CG_LOAD(0x63, CG_IMGWRTMASK), reg);
writel(planemask, reg);					/* planemask */
writel(WC_JFB_BLIT | dir, reg);				/* copy primitive */
writel(WC_COORDS(dx, dy), reg);				/* dest */
writel(WC_COORDS(w, h), reg);				/* extent */
writel(WC_COORDS(sx, sy), reg);				/* source */
writel(WC_CG_ENVELOPE_CLOSE, reg); writel(WC_CG_ENVELOPE_CLOSE_TOKEN, reg);
```

Note what is *not* here: no geometry-mode load, no window group, no `0x2200010d` prefix. A copy needs
only the ROP and the plane mask, and it inherits the rest ([§5.14](#514-2d-after-3d)).

### 5.9.2 Direction bits and the anchor asymmetry

The dispatcher's low bits select a scan direction:

| `dir` | Meaning |
|---|---|
| 0 | forward (top-left to bottom-right) |
| 5 (`0x04 \| 0x01`) | X backward — right to left |
| 10 (`0x08 \| 0x02`) | Y backward — bottom to top |
| 15 | both |

When a backward axis is selected the two anchors move **asymmetrically**: the source anchor becomes
the inclusive last pixel (`sx += w - 1`) while the destination anchor becomes one past the end
(`dx += w`). This was verified byte-identical against the DDX emitter **[VENDOR]** and is the detail
most likely to be got wrong in a port:

```c
/* drm-wildcat/wildcat_regs.h, wc_copy_jfb() */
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

### 5.9.3 Overlap rules

Two facts make overlapping copies simple:

1. **The truecolor copy's rule is single-axis.** Destination below source picks `dir` 10; otherwise
   same-row-with-destination-right picks 5; otherwise 0. `wc_copy_jfb` never emits 15, and neither
   does the DDX emitter it reproduces: `WCSubsequentScreenToScreenCopy` emits only 0, 5 or 10
   **[VENDOR]**. The 8-bpp `wc_rop_jfb` applies the two axes *independently* and therefore does emit
   15 when both move backwards ([§5.9.4](#594-the-8-bpp-overlay-variant-and-why-two-copy-packets-exist)),
   as does the vendor's own tile-move blit `CGFBufBlit`, which sends `0x33f0100f` **[VENDOR]**.
   Whether 15 is ever *required*, or whether the Y-backward scan alone suffices, has not been tested
   **[INFERRED]**; a port should copy one rule, not blend them.
2. **One operation is overlap-correct for the whole rectangle.** The engine writes the logical
   framebuffer from one source read, so there is no need to tile the copy or split it by quadrant
   **[HW]**.

The oracle covers this exhaustively: all eight overlapping shift directions (down-right, down-left,
up-right, up-left, right, left, straight down, straight up) with source and destination overlapping,
plus four disjoint cases and a fill-then-copy ordering case, verified against a computed per-row
guard pattern — 33 checks pass under both pass-through and full geometry microcode **[HW]**.

### 5.9.4 The 8-bpp overlay variant, and why two copy packets exist

The tree carries a *second* emitter, `wc_rop_jfb`, and it is not a general truecolor copy. It is the
larger 22-word packet that additionally loads geometry mode and the window group. Two producers drive
it, both on the 8-bpp overlay: the heal copy below, and the `dmatest=2` probe self-test
([§5.18.4](#5184-probe-time-self-tests)), which passes `src == dst` with `WC_ROP_SET` — the packet's
documented *fill* form ("for a fill, pass src == dst and rop = `WC_ROP_CLEAR`/`WC_ROP_SET` with the
desired planemask", `drm-wildcat/wildcat_regs.h`). The same stream rendered as a DMA payload is
`wc_build_rop_fill` (`drm-wildcat/wildcat_dma.c`).

The heal copy is three statements, and the first of them is load-bearing: the leading read is a
**posted-write fence**. The CPU's stores into the source rows are still posted, and reading one dword
back from the region just written forces them out before the engine reads that VRAM. Any engine
operation whose source the CPU has just written needs the same fence.

```c
/* drm-wildcat/wildcat_display.c, the 8bpp branch of wildcat_flush_rect() */
readl(wc->fb + wc->buf0 + row_off);
wc_rop_wait(wc->regs);
wc_rop_jfb(wc->regs, 0, rect->y1, 0, rect->y1,
	   wc->width, drm_rect_height(rect),
	   WC_ROP_COPY, 0xff);
wc_rop_wait(wc->regs);
```

That works because of a proven asymmetry: **on the 8-bpp overlay the copy reads its source from
buffer 0 while its write broadcasts to both WID (per-pixel window-id) buffers** **[HW]**. The proof
is an identity copy — converted rows written into buffer 0 only, then a copy of the same rows to the same place; the screen
came out clean instead of checkerboarded, which it would have been had the read been WID-resolved.
The plane mask here is `0xff` because the surface is 8 bits per pixel. See
[§4.4.3](04-display-and-modeset.md) for the overlay's two-buffer model.

This packet does not serve a truecolor client copy: reused there it writes **nothing**, and the
destination reads back as the clear colour **[HW]**. The truecolor copy is `wc_copy_jfb`. A stream
proven on one plane in one colour mode is not proven on another.

### 5.9.5 The other users of the `0x33` dispatcher

The same opcode appears in two more places in the reference stack, with different operands, and they
must not be conflated with the 2D blit:

| Word | User | Notes |
|---|---|---|
| `0x33f01000 \| dir` | the 2D screen-to-screen copy in this section | three packed coordinate words |
| `0x33f01300 \| dir` | the vendor's in-framebuffer pixel copy | float destination, fixed-point raster position, its own direction rule — [§5.12.4](#5124-the-other-engine-copy-family) |
| `0x33f01008` | the vendor's whole-drawable accumulation copy | [§10.18](10-fragment-pipeline.md) |

---

## 5.10 Host image write

### 5.10.1 The three-packet sequence

Uploading host pixels into a framebuffer rectangle is a 2D command with the pixels inlined after the
primitive word. The DDX emits exactly these bytes in `WCFillImageWriteRects`, unconditionally, with
no branch on which microcode is resident — and it could not have such a branch, since microcode
loading is kernel-side **[VENDOR]**.

```
ROP-load : 0x400006 5b000002 5a000000 0x63004000 (rop<<16) 5a000001 5b000001
PM-load  : 0x400006 5b000002 5a000000 0x63008000 (planemask) 5a000001 5b000001
image    : (0x400000|(w*h+7)) 5b000002 5a000000 0x31701080
           (y<<16|x) (h<<16|w) [w*h pixels] 5a000001 5b000001
```

Three independently framed packets: a 7-word ROP load, a 7-word plane-mask load, and the image packet
whose header carries `w * h + 7` body words.

The vendor additionally brackets the whole sequence with `wcEnableMidlevelClipping` /
`wcDisableMidlevelClipping` and sets `NeedToSync` on the way out; when a rectangle exceeds
its command-buffer threshold it re-emits one packet per row (header `0x00400000 | (w + 7)`, extent
`(1 << 16) | w`), and when a single row still does not fit it refuses with
`"Error: Pixmap too large in WritePixmap Function"` **[VENDOR]**. The reference driver programs no
clip at all ([§5.11.2](#5112-the-kernels-client-facing-primitives-do-not-clip)) and splits into as
many whole rows as fit. The builder in the reference driver:

```c
/* drm-wildcat/wildcat_dma.c */
#define WC_IMGWR_HDR_WORDS	20	/* ROP(7) + PM(7) + image framing(6) */
#define WC_IMGWR_OVERHEAD	(WC_IMGWR_HDR_WORDS + 2)  /* + trailer */

static unsigned int wc_image_write_hdr(u32 *b, int x, int y, int w, int h,
				       u32 planemask)
{
	unsigned int i = 0, n = (unsigned int)w * h;
	...
	/* image-write primitive + dest rect */
	b[i++] = cpu_to_le32(WC_CG_PACKET_HEADER(n + 7));
	b[i++] = cpu_to_le32(WC_CG_ENVELOPE_OPEN_TOKEN);
	b[i++] = cpu_to_le32(WC_CG_ENVELOPE_OPEN);
	b[i++] = cpu_to_le32(0x31701080);
	b[i++] = cpu_to_le32(((u32)y << 16) | ((u32)x & 0xffff));
	b[i++] = cpu_to_le32(((u32)h << 16) | ((u32)w & 0xffff));
	return i;
}
```

Twenty header words plus two trailer words of overhead; the caller writes `w * h` pixel words in
between and then the two closing envelope words. The primitive draws into the engine's current
surface, 32 bits per pixel, with `ROP = copy`.

`0x31701080` is emitted verbatim by every driver that uses it and its low bits are not decoded.

### 5.10.2 Pixels are copied verbatim, in scanout wire order

There is no format conversion in the engine: the words placed in the command payload must already be
in the scanout's wire order — **red-low little-endian, memory bytes `[R, G, B, X]`** **[HW]**. The
upload ioctl therefore takes canonical `XRGB8888` and the kernel applies the conversion per pixel as
it fills the bounce buffer:

```c
/* drm-wildcat/wildcat_kms.h */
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

On a big-endian host the composition of the red/blue swap and the little-endian store is *exactly* an
eight-bit left rotate — `XXRRGGBB` becomes `RRGGBBXX`. Spelling the identity directly matters: the
generic expression compiled to roughly 18–20 scalar shuffle instructions per pixel in the scanout
loop, and replacing it removed about 10% of a controlled resize's instruction count **[HW]**.

Getting this wrong is invisible on grey and text content and obvious on anything coloured: a plain
`cpu_to_le32()` here produces a red/blue-swapped image **[HW]**.

### 5.10.3 One command has a size ceiling, and splitting is by whole rows

```c
/* drm-wildcat/wildcat_dma.c */
/* Max words in ONE image-write command. The engine STALLS (ctrl stuck 0x7,
 * display frozen) on transfers much larger than this — hw-hit with ~1MB
 * strips. Value = the DDX's command-buffer threshold (wcAllocCmdBuffer),
 * the vendor's proven per-flush cap. Larger flushes must be split into
 * multiple image-writes under this size. */
#define WC_IMGWR_MAX_WORDS	0x17f3c		/* 98108 words ≈ 384 KB */
```

98,108 words, about 384 KiB. The engine was measured to stall on transfers of roughly 1 MB, with the
DMA control register stuck at `0x7` and the display frozen **[HW]**; the exact ceiling was never
bisected. The value used instead is the DDX's own command-buffer high-water mark — `wcAllocCmdBuffer` allocates a `0x18000`-word command buffer and sets the
threshold 196 words below its end **[VENDOR]** — so it is a known-good bound, not a measured
limit **[INFERRED]**.

Splitting is only ever done at **whole-row boundaries**, but the three consumers cap a strip
differently, and only two of them are inside the vendor envelope:

| Consumer | Pixel words per command | When one row does not fit |
|---|---:|---|
| `wc_2d_upload()` — the upload ioctl | `min(WC_IMGWR_MAX_WORDS, WC_DMABUF_SIZE/4) − WC_IMGWR_OVERHEAD` = 98,086 | returns `-E2BIG` |
| `wc_flush_rect32_dma_ring()` — ring scanout | `WC_RING_SLOT_BYTES/4 − WC_IMGWR_OVERHEAD` = 65,514 | logs and drops the flush |
| `wc_flush_rect32_dma_sync()` — synchronous scanout | `WC_DMABUF_SIZE/4 − WC_IMGWR_OVERHEAD` = 524,266 | logs and drops the flush |

```c
/* drm-wildcat/wildcat_dma.c, wc_2d_upload() — the only consumer that applies
 * the vendor cap; its own comment: "The 2 MiB shared bounce is larger than the
 * vendor command-buffer envelope; obey the stricter 0x17f3c-word limit". */
const unsigned int max_words =
	min_t(unsigned int, WC_IMGWR_MAX_WORDS,
	      WC_DMABUF_SIZE / sizeof(u32));
const unsigned int cap_px = max_words - WC_IMGWR_OVERHEAD;
...
rows_per = cap_px / w;
if (!rows_per)
	return -E2BIG;
```

The upload path and the ring path stay under `WC_IMGWR_MAX_WORDS` — the ring because its 256 KiB
slot is smaller than the envelope in the first place. The synchronous path does **not**: with
`WC_DMABUF_SIZE` at `SZ_2M` it caps on the bounce alone, so a full-width 1080p strip builds a single
image-write of about 2 MiB, more than five times the vendor's 384 KiB ceiling. That path is an A/B
fallback only ([§5.15.4](#5154-synchronous-strips-stall-the-chained-ring-does-not)); a port should
apply the `min()` the upload path applies.

---

## 5.11 Clipping and the window group

### 5.11.1 What the window group carries

Clip state for 2D lives in the bank-`0x64` window group `0x64000303`
([§5.6.3](#563-the-two-composite-groups)): window origin, desktop-clip control, mask control and the
plane-set (colour) mode. The reference driver emits it in exactly three places — the machine-state
restore, the 8-bpp heal copy `wc_rop_jfb`, and that same packet rendered as a DMA payload by
`wc_build_rop_fill` — and never in the fill, copy or image-write producers.

The Cougar's own scissor and clip-rectangle registers are a fragment-stage facility that no 2D
producer in this set drives; they are [§10.11](10-fragment-pipeline.md).

### 5.11.2 The kernel's client-facing primitives do not clip

`wc_fill_jfb` and `wc_copy_jfb` program **no** clip at all. They rely on the surface established by
the machine-state restore, and the ioctl validator rejects an out-of-bounds rectangle rather than
letting the engine clip it:

```c
/* drm-wildcat/wildcat_main.c, wildcat_2d_ioctl() */
/* Rectangle within the live mode, overflow-safe ... The engine would clip
 * anyway, but we reject rather than clip. */
if (!a->w || !a->h || a->w > wc->width || a->h > wc->height ||
    a->dst_x > wc->width - a->w || a->dst_y > wc->height - a->h)
	return -EINVAL;
if (is_copy &&
    (a->src_x > wc->width - a->w || a->src_y > wc->height - a->h))
	return -EINVAL;
```

A copy is bounded twice: the second test repeats the same subtraction for the **source** origin.
Omitting it lets the engine read outside the surface.

Whether the engine honours the clip-render control and clip-rectangle registers on the truecolor
IMAGE plane the way it does on the vendor's segmented overlay has therefore **never been tested**
here.

### 5.11.3 A naming tension worth knowing about

In `wc_rop_jfb` and in the third-party `wcfb`/`ifb` streams it was transcribed from, the window group
is followed by these words:

```
0x64000303            the window group
0x00000000            CG_WNDORG
0x00000000            CG_DSKTPCLPCTRL
0x00030000            CG_MSKCTRL
0x2200010d            ← named WC_JFB_BLIT_MODE by the reference header
0x33f01000 | dir      the copy dispatcher
```

The reference header calls `0x2200010d` "the `ImageFromTexture`-class blit-mode prefix", following
the Solaris validator's name for opcode `0x22` and the observed position just before the dispatcher.
But the vendor's own bank-load length rule ([§5.4.3](#543-length-rules-inside-the-body)) says
`0x64000303` takes **four** payload words, and only three follow before it — which places
`0x2200010d` as the group's fourth payload, i.e. as a `CG_PLSCTRL` value, not as an opcode at all.
Three observations bear on it:

- The vendor emits this group with exactly four payloads, the fourth being its colour-mode word:
  `CGSetMachineState` sends `0x64000303`, the window origin, its clip-enable mask, `0x00030000`, and
  its default colour-mode word (`0x02000104`); the DDX's `WCSetupDefaultMachineState` and the RHEL3
  kernel's `CGFBufBlit` send the same four-payload shape **[VENDOR]**. The payload count and the slot
  are therefore settled; only the value's meaning is open.
- `CG_PLSCTRL` values elsewhere in this stack have the same shape (`0x02000104` for normal
  IMAGE0 colour mode, `0x00000098` for fast-clear mode).
- The shipped truecolor copy `wc_copy_jfb` omits the whole window-group block *and* `0x2200010d` and
  is correct on hardware, so whatever the word is, the blit dispatcher does not require it **[HW]**.

The word also appears in no vendor binary: neither the RHEL3 DDX, the RHEL3 kernel driver nor the
RHEL3 client library contains an instruction operand or a data word `0x2200010d`, and the DDX's own
copy emitter `WCSubsequentScreenToScreenCopy` sends the dispatcher with no such prefix **[VENDOR]**.
What the value means as a colour mode is not decoded **[INFERRED]**, and it is recorded as an open
question ([§5.20](#520-open-questions-and-unverified-items)); do not build a port's naming on the
opcode reading.

Similarly, `0x00030000` in the `CG_MSKCTRL` slot and `0x80000000` in the `CG_ADTSTCTRL` slot of
`wc_rop_jfb`'s fragment group are deliberately left as bare numbers in the reference tree: the
register each belongs to is pinned by position, but no citable decode of the *value* exists. Note
that `0x00030000` is also a vertex-target value in the geometry stream, so a blanket name would be
wrong.

### 5.11.4 The vendor's per-segment routing

The RHEL3 DDX supports a display split across segments and keeps a two-entry descriptor array in its
device record (stride `0x30`) holding, per segment, width/height, a clip rectangle whose minimum
corner is also that segment's framebuffer origin, a subsystem routing word at `+0x20` and a pipeline
routing word `0x54ffNNff` at `+0x24`. Its copy and read emitters clip each blit to the segment with a
rectangle-intersection helper and emit the segment's routing pair **[VENDOR]**. Single-display code
paths — including everything in this chapter — do not use this.

### 5.11.5 The vendor's replayable 2D context block

The DDX pre-builds a whole command packet *inside* its device record (header `0x400030`, spanning
offsets `0x2c`–`0xe8`), whose value slots are the named 2D state fields: clip-render control, line
stipple control and pattern, mono-pattern control, foreground and background colour, the clip
rectangle's two corners, the ROP word, the plane mask, and two render-state words — opened and closed
by the usual envelope **[VENDOR]**. The driver dirties the value fields and replays the block to
restore 2D context. A porter wanting cheap state restore has a working design there; note that the
*other* words in that range are opcode and framing constants, not scalar fields.

---

## 5.12 Vendor 2D primitives this stack does not drive

The vendor's 2D vocabulary is larger than what the open stack emits. The following are documented
from the DDX and the Solaris validator but are **not exercised on silicon by any driver in this set**
— a porter should treat them as leads, not as working code.

### 5.12.1 The unused draw primitives

| Word | Validator name / DDX use | Layout | DDX emitter |
|---|---|---|---|
| `0x12000000 \| (y%8)<<16 \| (x%8)<<11` | `Rectangle2DFastFill` / mono 8×8 pattern fill | `(y<<16)\|x`, `(h<<16)\|w`; one 10-word packet that also carries the `0x61000080` `CG_PLYGNCTRL` load with `0x40039c00 \| hasBackground<<29 \| paty<<5 \| patx` | `WCSubsequentMono8x8PatternFillRect` |
| `0x21000000` | `Image` / two-point line | `(ya<<16)\|xa`, `(yb<<16)\|xb`, `0x80000000` flags | `wcDrawTwoPointLine` |
| `0x32000080 \| hasBg<<11` | `RasterizeLine` / mono image (1-bpp colour-expanding glyph blit) | `(y<<16)\|x`, `(h<<16)\|w`, then packed 1-bpp rows | `WCWriteBitmap`, the glyph renderers |
| `0x41f01000` | `ReadColorImage` / screen to host, via DMA | per segment: routing, `(y<<16)\|x`, `(h<<16)\|w`, four `0x51000000` | `WCReadPixmap` |
| `0x25`, `0x26` | `ImageScale`, `Copy` | — | not observed in any emitter |

**[VENDOR]** for all rows. As with `0x22` ([§5.11.3](#5113-a-naming-tension-worth-knowing-about)) and
`0x33` ([§5.9.5](#595-the-other-users-of-the-0x33-dispatcher)), the Solaris validator's name and the
DDX's use disagree for three of these opcodes; the reference header keeps the validator name.

The mono pattern fill deserves a note because its control register *is* driven here, for a different
purpose. `CG_PLYGNCTRL` (`0x2087`, load word `0x61000080`) carries one stipple field that both the
DDX's 8×8 pattern fill and GL's 32×32 polygon stipple use, and the split is pinned by having two
independent producers write it **[VENDOR]**:

```c
/* drm-wildcat/wildcat_cougar_regs.h */
#define WC_CG_PLYGNCTRL_STIPPLE_ENABLE		0x40000000u
#define WC_CG_PLYGNCTRL_STIPPLE_XMASK(n)	(((n) - 1u) << 10)
#define WC_CG_PLYGNCTRL_STIPPLE_YMASK(n)	(((n) - 1u) << 15)
```

| Bits | Field |
|---|---|
| 4:0 | X pattern phase (the DDX supplies `patx`; GL leaves it zero) |
| 9:5 | Y pattern phase (`paty`) |
| 14:10 | X index mask, `size - 1` |
| 19:15 | Y index mask, `size - 1` |
| 29 | opaque / background enable — the DDX's `hasBackground` **[VENDOR]** |
| 30 | stipple enable |

Bits 30 and [19:10] decode the DDX's 8×8 constant `0x40039c00` and GL's 32×32 `0x400ffc00` exactly,
which is the evidence for those fields; bit 29 comes from the DDX's own background flag and is
exercised by neither constant. The pattern data itself is loaded by opcode `0x67` `LoadPolygonStipple`, a fixed
`0x21`-word bulk transfer. See [§10.12](10-fragment-pipeline.md) for the GL side, which *is* proven on
hardware.

The two-point line's companion registers `CG_LNCTRL`/`CG_LNSTPAT` (`0x2084`/`0x2085`, load word
`0x61000030`) are likewise driven — but by the GL line path, not by a 2D line packet
([§10.14](10-fragment-pipeline.md)).

### 5.12.2 The transparency / colour key

The DDX helper `wcSetTransparencyColor` loads `CG_CLRTST1CTRL` (`0x20b5`, load word `0x63000020`)
with `(color & 0x00ffffff) | 0x02000000`, and emits nothing at all when its caller passes
`0xffffffff` **[VENDOR]**. That makes it a latching register with no disable path in the vendor's own
driver: no DDX writer ever clears `0x20b5`, and the default-state masks `0x6301c280` and `0x6301cf9f`
both exclude it, so one keyed blit leaves the key armed for everything after it **[VENDOR]**. Bit 25
is set on every enable and reads as the compare-enable **[INFERRED]**. Nothing in this stack drives
the register, and its behaviour on the truecolor IMAGE plane is unknown.

### 5.12.3 Colour readback is not `ReadColorImage`

`0x41f01000` `ReadColorImage` is the DDX's screen-to-host path, with the pixels returned by a
subsequent DMA. It is **not** how the reference driver reads pixels back. Readback there goes through
the vendor's ordered engine chain instead ([§12.6](12-buffers-and-presentation.md)), for a reason
worth repeating here: a drained DMA ring only says the *command source* was consumed; it does not say
the frame is finished ([§5.3.2](#532-the-drain-ladder)) **[HW]**.

### 5.12.4 The other engine copy family

The vendor has a second in-framebuffer copy, the one behind `glCopyPixels`, and it is a genuinely
different frame. It operates on the bound 3D colour target, not on the 2D surface, and it ships in
the reference driver as its own ioctl.

```c
/* drm-wildcat/wildcat_3d_bootstrap.h */
#define WC3D_COPY_WORDS	38u
#define WC3D_COPY_ZOOM_WORDS	46u
```

Differences from the 2D blit, all of which matter:

| | 2D blit ([§5.9](#59-screen-to-screen-copy)) | pixel copy |
|---|---|---|
| render command | `0x33f01000 \| dir` | `0x33f01300 \| dir` |
| destination | packed integer `(y<<16)\|x` | IEEE-754 floats anchored at 2048 |
| source | packed integer | packed integer, top-origin, anchored per direction bits |
| direction bits | `0x1`/`0x2` = X/Y backward pairs | `0x1` X right-to-left, `0x2` Y top-anchored, `0x4` X source right-anchored, `0x8` Y source bottom-anchored |
| direction rule | destination-below → 10; same-row-right → 5; else 0 | disjoint or source-above → `0x8`; source below or right → `0x2`; source left → `0x7`; identity → 0 |
| header | — | `0x64080a00` (the readback frame's colour-mode/source-base pair plus `CG_PIXELBUFWRTBASE`) |

```c
/* drm-wildcat/wildcat_3d_bootstrap.h, wc3d_copy_direction() */
if (ax >= (int)width || ay >= (int)height)
	return 0x8u;
if (ddy > 0)
	return 0x8u;
if (ddy < 0 || ddx > 0)
	return 0x2u;
if (ddx < 0)
	return 0x7u;
return 0;
```

The frame also carries a pixel-zoom pair (`CG_ZOOMX`/`CG_ZOOMY`, load word `0x61000c00`, signed 12.19
with 1.0 = `0x00080000`) and restores both zoom and viewport origin afterwards so the operation is
self-contained. Full treatment belongs to [§12.8](12-buffers-and-presentation.md); it appears here
only so that a reader does not mistake one `0x33` word for the other.

### 5.12.5 The engine fast clear is also a 2D packet

The fast clear that initialises the hidden per-pixel tag planes is built from the same vocabulary —
a bank-`0x61` pair zeroing `CG_DEPTH` and `CG_PCI_FG_COLOR`, a bank-`0x64` pair loading
`CG_PLSCTRL := 0x98` (fast-clear mode) and `CG_ACCUMBUFBASE := tile pitch`, then a `Rectangle2D`
whose extent is `(vdisplay << 16) | (tiles × cougars × 64)` — a tile-derived width wider than the
mode, not the mode width — and finally `CG_PLSCTRL := 0x02000104` to restore normal mode, all inside
the same routing and envelope framing (`drm-wildcat/wildcat_regs.h`, `wc_fast_clear()`). It is
required once after every mode-set before 32-bpp scanout; without it the tags still describe the boot
firmware's console layout and the image scans out as tile-alternating garbage **[HW]**. It is
described where it belongs, in [§4.5.2](04-display-and-modeset.md) and
[§10.17](10-fragment-pipeline.md), and is mentioned here only because it uses the 2D packet grammar
and the same `wc_rop_wait` discipline.

Consequently, **both** 2D entry points materialise an armed fast-clear tag before they touch the
colour planes:

```c
/* drm-wildcat/wildcat_dma.c, first statement under dma_mutex in
 * wc_2d_op() and wc_2d_upload() */
wc_3d_fastclear_retire_locked(wc);
```

Both are consumers that can expose the colour planes to a reader which does not resolve a tag — the
CPU aperture — or that change the target the tag belongs to, so the tag has to be materialised
first.

---

## 5.13 The shared surface: what a 2D packet draws into

A 2D primitive has no target operand. It draws into whatever surface the Cougar's fragment-system
registers currently select — after the truecolor mode-set, the 32-bpp IMAGE plane at VRAM offset 0
([§4.3.2](04-display-and-modeset.md)). Three consequences shape every interface in this chapter:

1. **2D is only available in truecolor.** The kernel refuses the 2D ioctls with `-EOPNOTSUPP` when
   the device is in 8-bpp overlay mode, and advertises the feature bit only in truecolor.
2. **2D and 3D share one glass.** The in-kernel console client, the X server's damage flush and a
   GL client's render target are all the same IMAGE plane, so ownership has to be arbitrated
   explicitly ([§5.16.5](#5165-ownership-conflicts-around-the-shared-surface)).
3. **2D is not self-sufficient.** It inherits raster state it does not establish — which is the
   subject of [§5.14](#514-2d-after-3d).

---

## 5.14 2D after 3D

The 3D side of this boundary — which fragment state persists across a submission and why — is
[§10.21](10-fragment-pipeline.md).

### 5.14.1 The failure mode

Any 3D fragment operation leaves shared Cougar geometry, fragment, colour-mode and texture-stage
state selected for 3D. The ordinary 2D producers set only ROP and plane mask and inherit the rest, so
before this was handled **one bare 3D clear silently killed 2D** **[HW]**:

- fills returned success — no error, no wedge flag — and the framebuffer did not change;
- readback showed a *mix* of stale values, not a clean "nothing happened";
- the console stopped repainting, because the scanout flush uses the same image-write path;
- 3D kept working, because the 3D preamble re-establishes its own state on every submission;
- texture upload and readback did **not** trigger it, which narrowed the trigger to the fragment
  path rather than FIFO traffic in general.

A reproducer is three commands: run the 2D validator (33 pass), issue exactly one 3D clear, run it
again (11 pass, 22 fail).

The obvious fix is **wrong**: adding `wc_rop_jfb`'s geometry-mode and window-group blocks to the
fill, copy and image-write producers breaks 2D outright on a fresh boot, before any 3D operation —
33/0 down to 11/22 **[HW]**. The fill,
copy and image-write primitives do not want that particular window/clip setup.

### 5.14.2 The restore packet

The cure is the vendor's own transition. The RHEL3 kernel's `CGSetMachineState`, moving from geometry
DMA state `0x20` to `0x80000010`, drains DMA, opens a stream-level PassThrough section and emits an
18-word default 2D raster-state packet including geometry control, ROP, plane mask, the normal IMAGE0
colour mode `0x02000104` and a final texture-stage record `0x6dff0001` **[VENDOR]**.

The DDX splits the same transition across two submissions rather than framing it inline:
`WCSetupDefaultMachineState` sends
`{0x00400011, 0x5b000002, 0x5a000000, 0x54ff00ff, 0x5c0000ff, 0x61000001, 0, 0x6301c280, 0, 0,
0x00330000, 0xffffffff, 0, 0x64000303, 0, 0, 0x00030000, 0x02000104}` — opening the envelope and
leaving it open, with a different routing word and no texture-stage record — and
`WCFinishDefaultMachineState` closes it later with `{0x00400004, 0x54ff00ff, 0x5c0000ff, 0x5a000001,
0x5b000001}` **[VENDOR]**. That is the stream-level form of
[§5.4.2](#542-the-passthroughpasstoken-envelope), not the inline form; the reference driver frames
its own record instead.

The reference driver emits it as `3 + 18 + 3 = 24` words through the PIO FIFO — an open envelope, the
17-word body under its own `0x00400011` header, then a close envelope — because its own producers are
independently framed and must not inherit an open section:

```c
/* drm-wildcat/wildcat_regs.h */
#define WC_2D_MACHINE_STATE_WORDS	24

static inline void wc_2d_machine_state_jfb(void __iomem *regs)
{
	void __iomem *reg = regs + WC_JFB_ENGINE;

	/* CGSetMachineState bit31: enter PassThrough context. */
	writel(WC_CG_PACKET_HEADER(2), reg);
	writel(WC_CG_ENVELOPE_OPEN_TOKEN, reg);
	writel(WC_CG_ENVELOPE_OPEN, reg);

	writel(WC_CG_PACKET_HEADER(17), reg);
	writel(0x54ff03ff, reg);		/* screen 0's colour routing */
	writel(WC_CG_LOAD_ROUTING_ALL, reg);		/* screen 0's clip routing */
	writel(WC_CG_LOAD(0x61, CG_GCR), reg); writel(0, reg);
	writel(WC_CG_2D_FRAGMENT_GROUP_STEN, reg);
	writel(0, reg); writel(0, reg); writel(0x00330000, reg);
	writel(0xffffffff, reg); writel(0, reg);
	writel(WC_CG_2D_WINDOW_GROUP, reg);
	writel(0, reg); writel(0, reg); writel(0x00030000, reg);
	writel(0x02000104, reg);		/* normal IMAGE0 colour mode */
	writel(0x6dff0001, reg); writel(0, reg);

	/* Close before the next independently framed PIO or DMA producer. */
	writel(WC_CG_PACKET_HEADER(2), reg);
	writel(WC_CG_ENVELOPE_CLOSE, reg);
	writel(WC_CG_ENVELOPE_CLOSE_TOKEN, reg);
}
```

Decoded through the group rules of [§5.6.3](#563-the-two-composite-groups), the body is:

| Word | Meaning |
|---|---|
| `0x54ff03ff`, `0x5c0000ff` | colour routing, clip routing |
| `0x61000001`, `0` | `CG_GCR` geometry mode := 0 |
| `0x6301c280` + `0, 0, 0x00330000, 0xffffffff, 0` | `CG_ADTSTCTRL`, `CG_STEN`, `CG_DLCTRL` := `GXcopy`, `CG_IMGWRTMASK` := all, `CG_MSCTRL` |
| `0x64000303` + `0, 0, 0x00030000, 0x02000104` | `CG_WNDORG`, `CG_DSKTPCLPCTRL`, `CG_MSKCTRL`, `CG_PLSCTRL` := normal IMAGE0 colour mode |
| `0x6dff0001`, `0` | texture-stage load, all stages, register 0 |

**Framing is the load-bearing part.** The first implementation sent the inner 17-word record naked;
under geometry microcode the Tomcat parsed the register loads as native commands and the following
image-write DMA stalled with the control register at `0x00000007` **[HW]**.

### 5.14.3 When the restore runs

It is lazy and gated on a flag that only a fragment operation sets:

```c
/* drm-wildcat/wildcat_dma.c */
static int wc_restore_2d_machine_locked(struct wildcat_device *wc)
{
	if (!wc->context3d.machine_3d)
		return 0;
	ret = wc_3d_settle_locked(wc);		/* FIFO empty, ladder bit, Tomcat idle */
	if (ret)
		return ret;
	if (!wc_rop_wait(wc->regs)) {
		wc_stuck_snapshot(wc, 1, "3D-to-2D pre-restore idle timeout");
		wc_engine_wedge(wc, "3D-to-2D pre-restore idle timeout");
		return -ETIMEDOUT;
	}
	wc_write_gsr(wc, wc->gsr_main);
	wc_2d_machine_state_jfb(wc->regs);
	if (!wc_rop_wait(wc->regs)) {
		wc_stuck_snapshot(wc, 2, "3D-to-2D machine-state timeout");
		wc_engine_wedge(wc, "3D-to-2D machine-state timeout");
		return -ETIMEDOUT;
	}
	wc->context3d.machine_3d = false;
	return 0;
}
```

The caller has already drained the DMA ring and holds the single producer mutex. Every 2D consumer
routes through it: the fill/copy ioctl, the upload ioctl, and both scanout flush paths.

**The transition waits for the geometry engine, not just for the ring.** A drained ring says that
the DMA engine has pushed its words into the input FIFO, and `WC_STATUS_DONE` says that the Cougar
is idle — and the Cougar idles between primitives while Tomcat is still transforming a frame's last
batch. `wc_3d_settle_locked()` therefore first waits for rungs 2 to 4 of the ladder
([§5.3.2](#532-the-drain-ladder)): input FIFO empty, the ladder bit, Tomcat idle. Nearly every
transition finds them already true, at the cost of two register reads; the rest spin briefly and
then sleep. A geometry engine that has not drained in two seconds has stopped, and that is a wedge.
`wildcat_state` reports the waits on its `restore_settle` line.

Without that wait, the PassThrough packet can enter the FIFO behind the unfinished tail of a frame.
Xorg with xfwm4's XRender compositor and a windowed Quake III `four` timedemo hit it in seven of nine
runs, always in the same stretch of the demo, on two kernels; with the wait, twenty of twenty runs
passed **[HW]**:

- sampled immediately after the transition's 24 words, the one transition of 2440 that found
  Tomcat busy, with 135 words of the frame still queued ahead of the PassThrough packet
  (`PY_GRFSTAT 0x61`, `TC_CSR 0x401`), is the one that stalled;
- afterwards **both** Tomcats read `TC_CSR 0x511` — `0x100`, REQ error — with the same
  `LAST_VAL_HDR` on both units and no command header the driver emits (`0x3f800000`, `1.0f`, in one
  stall; `0x76c17442` in another), and the FIFO was empty: nothing overflowed and nothing moved again;
- the stall shows either as `3D-to-2D machine-state timeout` (the Cougar never finishes, `CG_CSR`
  `0x10001`), or, when the Cougar happens to finish, as a ring drain timeout with `NEXTCB == CURCB`
  behind the next image-write, with the 256-word FIFO full (`PY_GRFSTAT 0x0a`);
- it is timing-sensitive: a build that only read four status registers before the 24 words never
  stalled in thirteen runs.

How the Tomcats lose their framing is not known — no word of the transition is either value. The
vendor kernel performs this transition after `CGWaitDma()` (a four-byte fence to the null sink
`0x40f0`, i.e. DMA consumed) and gates each PIO word on `PY_GRFSTAT` free space
([§5.3.1](#531-the-vendors-free-space-rule-and-the-reference-drivers-idle-bit)) **[VENDOR]**;
nothing shows it waiting for Tomcat idle there. The settle is the stronger condition and costs
nothing measurable.

**A read-only 3D operation dirties this state too.**
Colour readback, depth/stencil readback, the native engine copy and the framebuffer transfer all
replace `CG_GCR` and the colour mode exactly as a draw does, and a hidden-window colour readback
additionally leaves **IMAGE1** selected. A 2D text upload issued afterwards inherits that selection
and skips the restore entirely unless the state was marked dirty — glyphs then land in the wrong
image and the console corrupts while GL is running **[HW]**. All four set the flag:

```c
		/* In particular, hidden-window readback selects IMAGE1. Without
		 * this, text DMA after a read-only GL operation inherits that
		 * selection and skips wc_restore_2d_machine_locked(). */
		wc->context3d.machine_3d = true;
```

Texture upload and readback still do **not** set it: they never reproduced the transition, and they
do not touch the window or fragment state the 2D producers inherit **[HW]**.

The general rule for a port: the flag must be set by **everything that writes the shared window,
fragment or colour-mode state**, not by everything that draws. "Read-only" is a statement about
pixels, not about device state.

Repeating the restore on every 2D command would be wrong as well as wasteful: it can reach the
geometry-only state before microcode is resident, which is why the gate exists.

### 5.14.4 Regression cover

Because the failure is silent and order-dependent, the transition is covered by re-running the whole
2D validator immediately after the 3D tests, as a separate test, in both the fast and the slow
regression group:

```sh
# drm-wildcat/tests/run-suite.sh
# the whole 2D validator again, after the 3D tests
reg wc2d_after_3d 120 ./wc2dtest
...
reg wc2d_after_depth 120 ./wc2dtest
```

Both report 33/0 **[HW]**. A port that omits the restore will see exactly the symptom of
[§5.14.1](#5141-the-failure-mode) and no error anywhere.

---

## 5.15 Carrying 2D packets over DMA

### 5.15.1 There is no separate 2D DMA mechanism

A 2D packet reaches the FIFO as an ordinary control-block payload: the payload *is* the packet
stream, the control block's TBus destination word is `0x6000`, and completion is the control block
retiring. Everything about the control-block layout, the GO protocol and interrupt reaping is
[§6.3](06-dma-and-memory.md) and [§6.4](06-dma-and-memory.md).

### 5.15.2 Raw 2D under geometry microcode

Which microcode image is resident, and how residency is tracked, is
[§7.5](07-tomcat-microcode.md) and [§7.11](07-tomcat-microcode.md).

Raw 2D packets pass through the resident full geometry microcode and land byte-exact: a full
1920×1080 frame plus 300 glyph-sized rectangles read back 0 bad out of 1260 samples, three runs in a
row **[HW]**. No guard against raw 2D DMA under geometry microcode is therefore needed, and forcing
the CPU aperture path in that case would cost an order of magnitude for nothing.

**That works precisely because each sub-packet carries its own inline PassThrough framing**
([§5.4.2](#542-the-passthroughpasstoken-envelope)); the geometry program's command parser forwards
framed content to the Cougars. Keep that invariant for any new raw packet.

The residual cases in which the reference driver still blocks raw DMA are honest exceptions, not
policy: no microcode requested at all, a failed microcode upload, or a warm-up that never verified.

The cost of the geometry parser is measurable and small. On the **synchronous per-strip** path, DMA
scanout of a full 1080p frame is about 9% slower under geometry microcode than under the pass-through
*microcode image* (70.8 ms versus 64.9 ms), and both are 11–12× faster than the CPU aperture path at
about 781 ms **[HW]**. The chained ring is faster again — about 48 ms for the same frame
([§6.8.3](06-dma-and-memory.md)).

### 5.15.3 The post-microcode drop window

After a geometry-microcode load the first few raw image writes are **consumed without landing**, and
the pattern is land–drop–land rather than a clean prefix, so "one write landed" does not prove the
window is closed **[HW]**. The reference driver primes past it at probe with six throwaway writes to
a bottom-corner rectangle:

```c
/* drm-wildcat/wildcat_dma.c */
void wc_dma_warmup(struct wildcat_device *wc)
{
	u32 len;
	int y, i;

	if (!wc->truecolor || !wc->stride_px || wc->height < 64)
		return;
	y = wc->height - 40;
	for (i = 0; i < 6; i++) {
		if (!wc_rop_wait(wc->regs))
			return;
		len = wc_build_image_write(wc->dmabuf, 0, y, 32, 32, NULL, 0);
		wc_dma_submit_sync(wc, wc->dmabuf_bus, len, WC_TBUS_FIFO, 0);
		wc_rop_wait(wc->regs);
	}
}
```

Why the window exists, and whether it is count-based or time-based, is unknown. A later
control that sampled twelve fresh rows per load — before any warm-up, with 0/1/4/32 null fences,
a 10 ms delay, without the point table, and under the vendor idle ladder — matched every time and
did not reproduce the window, so it does not classify the mechanism either. Keep the six writes.

### 5.15.4 Synchronous strips stall; the chained ring does not

`dma_ring=0 dmabench=50` reproduces ctrl 7 twice, including
after a fresh reboot, with a single host-to-FIFO CB whose link is zero. The
benchmark constructs its shared bounce outside `dma_mutex` while fbcon
can use it, so this control has a software race; the race's
role in the wedge and the rare production ring/ordered-read stalls are
unproved.

The reference driver carries two carriage strategies, and the difference is not cosmetic.

**Synchronous per-strip DMA** (GO, wait, GO) intermittently stalls the engine on rapid multi-strip
flushes. A full-frame console flush is about 22 back-to-back strips, and one of them would get stuck
with the DMA control register reading `0x00000007` forever, freezing the display and failing every
following strip **[HW]**. It was not caused by the drain waits, since it reproduces with them
disabled, and size does not explain *those* strips — a 728×32 strip stalled while a 41×1920 band was
fine. Every strip on this path is capped at `WC_IMGWR_MAX_WORDS` like every other consumer
([§5.10.3](#5103-one-command-has-a-size-ceiling-and-splitting-is-by-whole-rows)). With that cap,
about 220 back-to-back full-frame strips and 2,176 console flushes ran without a stall, and a random
1920×1080 frame arrived in IMAGE0 byte-exact **[HW]**. The stall was never reproducible on demand,
so this does not show it is gone. The path is kept only as an A/B alternative (`dma_ring=0`).

**The chained ring** is the vendor's protocol, ported from `WCQueueDmaDescriptor` and
`WCRemoveCompletedDescriptors` **[VENDOR]**: append each control block by patching the predecessor's
link address, with a race re-check — if `NEXTCB` reads 0 and `CURCB` equals the previous block, the
engine drained before the patch landed, so restart at the new block — and reap in the interrupt
handler. With it, the multi-strip stall is gone.

Flow control for the ring is its **depth**, not a hardware level:

```c
/* drm-wildcat/wildcat_kms.h */
#define WC_RING_SLOTS		64
#define WC_RING_MASK		(WC_RING_SLOTS - 1)
#define WC_RING_SLOT_BYTES	(256 * 1024)
```

A producer with no free slot sleeps until the reaper frees one. Depth is a performance parameter,
because it is the client's run-ahead: every slot queued behind a held frame swap is a frame's worth
of CPU work that can overlap the vertical-blank wait. At 16 slots, workloads with many batches per
frame filled the ring behind the held swap and moved their sleep out of the client and into the
kernel's ring-full wait; 64 slots of 256 KiB recovered several frames per second, at a cost of 16 MiB
of coherent bounce **[HW]**. It did **not** remove the per-frame sleep: with 64 slots the same
workloads still slept roughly 3 ms per frame in the swap hold, so ring depth was not the last waiter
([§6.7.1](06-dma-and-memory.md); the remaining one is the deferred fast clear of
[§10.17](10-fragment-pipeline.md)) **[HW]**. Each *flush* still drains before returning, so
its bounce slots cannot be reused while their DMA is in flight — a fully asynchronous variant raced
faster than the DMAs retired under a compositor doing rapid full-window redraws. Strips *within* a
flush still pipeline.

### 5.15.5 Serialising PIO against DMA

Because both transports feed one queue, a producer pushing PIO words must first make sure no
control block is still feeding the FIFO. The reference driver does this with one mutex and one drain:

```c
/* drm-wildcat/wildcat_dma.c, wc_2d_op() */
wc_ring_drain(wc);			/* no scanout DMA on the FIFO */
if (wc_engine_is_wedged(wc)) {
	ret = -EIO;
	goto out;
}
if (!wc_rop_wait(wc->regs)) {		/* engine idle before we push */
	ret = -ETIMEDOUT;
	wc_engine_wedge(wc, "2D pre-submit idle timeout");
	goto out;
}
```

`dma_mutex` is the single producer lock across geometry, scanout and 2D. `wc_ring_drain()` reaps
until the ring is empty, checks the DMA control register and `NEXTCB`, and finishes with
`wc_rop_wait()`; a drain timeout wedges the engine loudly rather than returning quietly.

The 2D fill and copy use PIO on purpose: the packets are small and fixed with no inline pixels, so
there is nothing for a bounce buffer to carry, and this is the same path the fast clear and the
overlay heal already drive. The upload uses DMA, because it carries pixels.

### 5.15.6 The module parameters that shape the 2D paths

The truecolor damage flush is the driver's busiest 2D consumer, and its transport is selectable:

| Parameter | Default | Meaning |
|---|---|---|
| `dma_scanout` | 1 | 1 = DMA image-write; 0 = CPU `memcpy_toio` through the BAR0 aperture; 2 = as 1, plus a per-flush log |
| `dma_ring` | 1 | 1 = chained control-block ring; 0 = synchronous per-strip |
| `dma_drain` | 1 | engine drain around strips on the synchronous path |
| `heal` | 1 | 8-bpp only: engine identity copy heals buffer 1 from buffer 0, versus a CPU mirror |
| `ucode` | 2 | 0 = none (blocks raw DMA), 1 = pass-through, 2 = full geometry |

Only the first three select a transport: `heal` selects the 8-bpp mirroring strategy
([§5.9.4](#594-the-8-bpp-overlay-variant-and-why-two-copy-packets-exist)) and `ucode` the resident
microcode image ([§7.5](07-tomcat-microcode.md)).

```c
/* drm-wildcat/wildcat_dma.c */
void wc_flush_rect32_dma(struct wildcat_device *wc,
			 struct drm_plane_state *state,
			 const struct drm_rect *rect)
{
	if (param_dma_ring && wc->ring_ok)
		wc_flush_rect32_dma_ring(wc, state, rect);
	else
		wc_flush_rect32_dma_sync(wc, state, rect);
}
```

---

## 5.16 The kernel interface: a validator that admits rectangles, never words

### 5.16.1 The design rule

The interface exposes *operations*, not command words. Userspace supplies an opcode selector, a
rectangle and a colour; the kernel builds every FIFO word, owns all MMIO, routing, serialisation,
drain and timeout, and never accepts a raw command, a pointer to device memory or a physical address.
That rule is what makes a 2D fast path safe to expose on a board where a mis-routed FIFO write is a
machine check ([§5.2.2](#522-the-one-access-that-is-fatal)).

### 5.16.2 The two requests

```c
/* drm-wildcat/wildcat_drm.h */
#define DRM_WILDCAT_2D_FILL	1
#define DRM_WILDCAT_2D_COPY	2

struct drm_wildcat_2d {
	__u32 op;		/* DRM_WILDCAT_2D_FILL | DRM_WILDCAT_2D_COPY */
	__u32 handle;		/* GEM handle of the active scanout framebuffer */
	__u32 flags;		/* must be 0 */
	__u32 color;		/* FILL: XRGB8888; COPY: must be 0 */
	__u32 dst_x;
	__u32 dst_y;
	__u32 w;
	__u32 h;
	__u32 src_x;		/* COPY source; FILL: must be 0 */
	__u32 src_y;
	__u32 pad;		/* must be 0 */
};

#define DRM_WILDCAT_2D		0x01
#define DRM_IOCTL_WILDCAT_2D \
	DRM_IOW(DRM_COMMAND_BASE + DRM_WILDCAT_2D, struct drm_wildcat_2d)
```

```c
struct drm_wildcat_2d_upload {
	__u32 handle;		/* GEM handle of the active scanout framebuffer */
	__u32 flags;		/* must be 0 */
	__u32 dst_x;
	__u32 dst_y;
	__u32 w;
	__u32 h;
	__u32 src_pitch;	/* bytes between source rows; >= w * 4 */
	__u32 pad;		/* must be 0 */
	__u64 pixels;		/* userspace pointer to native XRGB8888 */
};

#define DRM_WILDCAT_2D_UPLOAD	0x09
#define DRM_IOCTL_WILDCAT_2D_UPLOAD \
	DRM_IOW(DRM_COMMAND_BASE + DRM_WILDCAT_2D_UPLOAD, \
		struct drm_wildcat_2d_upload)
```

Fixed-width records, 44 and 40 bytes, pinned by static assertions on size *and* field offsets in the
consumer's test suite (`xorg-video-wildcat/tests/unit/test_uapi_layout.c`), with a separate test that
holds the userspace copy of the header byte-compatible with the kernel's. The upload is a **separate**
request rather than an extension of the first: adding a pointer to the fixed 44-byte record would have
changed its ioctl number.

Both are DRM-master only. There is no render-node path, because the ownership rule below has no
meaning for a render client.

### 5.16.3 The validator

Four independent checks, in order:

```c
/* drm-wildcat/wildcat_main.c, wildcat_2d_ioctl() */
if (a->flags || a->pad)
	return -EINVAL;
if (!wc->truecolor)		/* engine surface is the IMAGE plane only */
	return -EOPNOTSUPP;
if (!wc->width || !wc->height)	/* no modeset has established a surface */
	return -EIO;

switch (a->op) {
case DRM_WILDCAT_2D_FILL:
	is_copy = false;
	if (a->src_x || a->src_y)
		return -EINVAL;
	break;
case DRM_WILDCAT_2D_COPY:
	is_copy = true;
	if (a->color)
		return -EINVAL;
	break;
default:
	return -EINVAL;
}
```

1. **Cross-field zero checks.** Every field the operation does not use must be zero — `flags`, `pad`,
   the source coordinates on a fill, the colour on a copy. This is what makes it safe to add fields
   in the reserved space later.
2. **Rectangle bounds, overflow-safe by construction.** Width and height are bounded against the live
   mode *first*, so the subtraction used for the origin bound cannot underflow (see the snippet in
   [§5.11.2](#5112-the-kernels-client-facing-primitives-do-not-clip)). A COPY is bounded **twice** —
   the same subtraction is repeated for the source origin in a separate statement:

```c
if (is_copy &&
    (a->src_x > wc->width - a->w || a->src_y > wc->height - a->h))
	return -EINVAL;
```

   Omitting the second test accepts a copy whose source lies outside the live mode and lets the
   engine read off the surface — exactly the class of hole this interface exists to close.

3. **Ownership.** The target handle must be **both** file-owned and the framebuffer currently bound
   to the CRTC's primary plane, checked under the plane's modeset lock:

```c
obj = drm_gem_object_lookup(file, a->handle);
if (!obj)
	return -ENOENT;
drm_modeset_lock(&plane->mutex, NULL);
scanout_match = plane->state && plane->state->fb &&
		plane->state->fb->obj[0] == obj;
drm_modeset_unlock(&plane->mutex);
```

   This ties the engine to a buffer the caller owns *and* is actually displaying. No address, pointer
   or FIFO word crosses the boundary.
4. **Copy the source before touching hardware** (upload only). Every requested row is copied into
   kernel storage before anything is submitted, so a faulting source pointer cannot leave a
   partially uploaded rectangle and the caller's pointer has no lifetime past the call. The
   allocation is page-aligned because the reference driver uses `vmalloc` even for a small upload;
   the byte-swapping loops that follow read it linearly, so the alignment is worth preserving in a
   port **[INFERRED]**.

   On the upload path this copy happens **before** check 3, not after: the whole source is allocated
   and copied, and only then are the GEM handle and the scanout binding tested. An `-EINVAL` there
   costs a copy, but it can never leave a partial rectangle on the glass.

The negative matrix the oracle requires the validator to reject, all eleven: bad op, non-zero flags,
non-zero pad, zero width, zero height, out-of-bounds origin, an extent that overflows the width,
a huge width chosen to overflow the arithmetic, source set on a fill, colour set on a copy, and an
invalid GEM handle **[HW]**.

### 5.16.4 Completion semantics

`wc_2d_op` returns only after the primitive has retired (`wc_rop_wait` after the packet), and
`wc_2d_upload` returns only after the final strip's DMA has completed *and* the engine has drained.
Return 0 therefore means the pixels are on the glass and the caller may immediately reuse or free the
source. The upload oracle proves this the hard way: it overwrites the source buffer immediately after
the ioctl returns and then verifies the destination **[HW]**.

Error returns are as narrow as the checks: `-EOPNOTSUPP` when the mode or transport cannot serve the
operation, `-EIO` when the engine is wedged, `-ENODEV` when the driver is shutting down,
`-ETIMEDOUT` on a bounded wait expiring (which also wedges), `-E2BIG` when a single row cannot fit
one command, `-EINVAL`/`-ENOENT`/`-EOVERFLOW` from the validator, and — upload only —
`-EFAULT` when the source rows cannot be copied (nothing has been submitted at that point) and
`-ENOMEM` when the kernel-side row buffer cannot be allocated.

### 5.16.5 Ownership conflicts around the shared surface

Because the 2D surface is also the console's framebuffer and a GL client's render target, four
guards exist in the reference driver that a porter will need equivalents for:

- **The console must not write a scanout somebody else owns.** The in-kernel console client shares
  the IMAGE plane with the render target, and the framework's damage worker performs no ownership
  test. Console damage is therefore *dropped* (not deferred) while a userspace master owns the
  scanout. The console client is distinguishable for free: it passes a null file pointer, while every
  userspace damage request carries a real one **[HW]**.
- **A cursor-only commit must not repaint the screen.** A cursor-plane commit pulls the unchanged
  primary plane into the same atomic state and, with no damage clips, the damage helper reports a
  full frame — so every mouse movement would upload the whole screen. The update path skips a primary
  plane whose framebuffer is unchanged and which carried no damage clips **[HW]**.
- **A zero-clip full-frame damage request must stay distinguishable from that case.** The convention
  that zero clips means "the whole frame" is preserved by promoting it to an explicit clip before the
  atomic helper; passing it through unchanged made it indistinguishable from a cursor-only commit and
  silently dropped X server updates **[HW]**.
- **The scanout upload is suppressed entirely under a fullscreen double-buffered GL client**, because
  an upload between two swaps wipes the frame that just landed. This was measured, not argued: over a
  101-frame run the kernel counted perfectly alternating rendered and black frames
  ([§12.5](12-buffers-and-presentation.md)) **[HW]**.

### 5.16.6 Feature advertisement

```c
/* drm-wildcat/wildcat_main.c, wildcat_get_info_ioctl() */
if (wc->truecolor)	/* engine FILL/COPY on the IMAGE-plane scanout */
	info->features |= DRM_WILDCAT_FEATURE_ACCEL_2D;
if (wc->truecolor && wc->dma_ok && !wc->raw_dma_blocked &&
    !READ_ONCE(wc->dma_stopping) && !wc_engine_is_wedged(wc))
	info->features |= DRM_WILDCAT_FEATURE_2D_UPLOAD;
```

Fill and copy need only a truecolor surface, since they are PIO. Upload additionally needs DMA up,
raw DMA unblocked, the driver not shutting down and the engine not wedged. A client must consult
these bits rather than assuming the ioctls exist.

---

## 5.17 The Xorg DDX

The DDX's overall architecture, its full option set and its counters are
[§13.7](13-linux-reference-drivers.md); this section covers only what a *2D engine* consumer must get
right, and why the engine hooks it exposes are off by default.

### 5.17.1 The architecture: a cached shadow is authoritative

The X server's front buffer is a **cached shared-memory mapping**, and it — not VRAM — is
authoritative for pixels. Rendering happens into it with the CPU; a damage flush uploads the changed
rectangles into the scanout. That is the whole design, and it exists because of the memory hierarchy:

| Mapping | Sequential write | Sequential read | `memcpy` to map |
|---|---|---|---|
| cached dumb/shared-memory | 3.171 GiB/s | 2.376 GiB/s | 1.791 GiB/s |
| the BAR0 framebuffer aperture | ~0.0708 GiB/s | ~0.0108 GiB/s | — |

**[HW]**, at 64 KiB working sets; large working sets fall with cache pressure but neither shared-memory
path has aperture behaviour.

The engine hooks are therefore *additions* to that path, not replacements for it.

### 5.17.2 The userspace shim

The library layer is thin — one range check and one ioctl per operation:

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

The public surface a port would reimplement is four calls — `wildcat_2d_fill`, `wildcat_2d_copy`,
`wildcat_2d_upload`, `wildcat_dirty_submit` — over three structs: `wildcat_device` (which carries the
DRM file descriptor the shim validates), `wildcat_bo` and `wildcat_rect`
(`xorg-video-wildcat/include/wildcat/wildcat.h`).

The damage path is the fourth of those, and it carries one non-obvious fallback: a multi-rectangle
submission refused with `-EINVAL` is retried one rectangle at a time
(`xorg-video-wildcat/lib/wildcat_dirty.c`, `wildcat_dirty_submit()`). Any other error propagates.

### 5.17.3 The acceleration hooks

Three hooks map onto the three kernel operations. Their acceptance tests are deliberately narrow:

| Hook | Accepts only |
|---|---|
| `PrepareSolid` / `Solid` | the option enabled; the front pixmap; `GXcopy`; a plane mask whose low 24 bits are all set (`planemask & 0x00ffffff == 0x00ffffff`, so X's all-ones mask qualifies; the alpha byte is ignored and the colour is masked to `0x00ffffff` before submission) |
| `PrepareCopy` / `Copy` | the option enabled; the front pixmap; source and destination the *same* pixmap; `GXcopy`; the same plane-mask test |
| `UploadToScreen` | the option enabled; the front pixmap; a non-null source; a pitch of at least `w * 4`; an in-bounds rectangle |

Because the hooks never accept a non-copy ROP, the accelerated paths never need to program anything
but `WC_ROP_COPY` — which is also why the plane-mask doctrine of
[§5.7.2](#572-cg_imgwrtmask-and-the-alpha-plane-doctrine) is expressible as a single constant.

Four behaviours are worth copying into any driver built on this interface:

1. **Keep the shadow mirror exact in both paths.** The accelerated path writes the shared-memory mirror
   *and* issues the engine operation; `DownloadFromScreen` reads the mirror, and the mirror is the
   recovery source if an ioctl or a later engine operation fails.
2. **Flush older damage first, then issue the engine operation**, so a direct engine write cannot be
   overtaken by a later upload of stale rows. The touched rectangle is then recorded in a
   `hardware_valid` region which the next damage submission subtracts — those pixels are already
   correct in VRAM.
3. **Fail closed, permanently.** On the first ioctl failure the hook disables itself and logs, and
   the driver falls back to mirror plus damage flush. Timeouts are counted separately.

```c
/* xorg-video-wildcat/src/wildcat_exa.c, wildcat_exa_solid() */
wc->solid_disable_errno = ret;
wc->accel_solid = FALSE;
xf86DrvMsg(wc->scrn->scrnIndex, X_ERROR,
	   "disabling 2D Solid after ioctl failure: %s (%d); "
	   "the shmem mirror will be recovered by DirtyFB\n",
	   strerror(-ret), ret);
```

4. **`MarkSync`/`WaitMarker` are CPU-coherence markers, not scanout fences.** Treating the wait as a
   fence and issuing a damage flush from every one of them makes any measurement of the hooks
   meaningless, because the flush cost then dominates everything. Recorded as a marker only, a
   five-cycle run produces one wait and four damage submissions per cycle **[HW]**.

```c
/* xorg-video-wildcat/src/wildcat_exa.c */
static void wildcat_exa_wait_marker(ScreenPtr screen, int marker)
{
	...
	/*
	 * The cached shmem mirror is authoritative and every registered EXA
	 * operation completes its CPU-visible work synchronously.  DirtyFB is a
	 * scanout update, not an EXA CPU-coherence fence; BlockHandler and the
	 * KMS/VT/close paths flush it separately.
	 */
	wc->wait_marker_calls++;
	wc->marker_flushed = marker;
}
```

One framework quirk: the acceleration layer requires the solid and copy callback tables to be
non-null even when the option is disabled — omitting them fails with
`ExaDriverRec::PrepareSolid must be non-NULL`. The callbacks stay registered and reject in
`Prepare*`.

### 5.17.4 Thresholds, buckets and counters

The size buckets and the option/counter machinery are [§13.7.4](13-linux-reference-drivers.md) and
[§13.7.8](13-linux-reference-drivers.md); what matters for the engine interface is that a threshold
exists at all, and what it is:

```c
/* xorg-video-wildcat/src/wildcat_driver.h */
#define WILDCAT_SIZE_TINY_MAX_PIXELS	(32 * 32)
#define WILDCAT_SIZE_SMALL_MAX_PIXELS	(128 * 128)
#define WILDCAT_SIZE_MEDIUM_MAX_PIXELS	(512 * 512)
...
#define WILDCAT_DEFAULT_MIN_ACCEL_PIXELS	65536
```

The engine paths are taken only above a size threshold, 65,536 pixels by default for both solid and
copy (`MinSolidPixels`, `MinCopyPixels`). Every hook counts calls, pixels, hardware versus software
paths, rejections by reason, failures and timeouts, bucketed tiny/small/medium/large — which is what
turns "the hook was engaged" from an assumption into a measurement.

### 5.17.5 Why the shadow-plus-damage path wins

**All three engine hooks default off.** The options exist (`AccelSolid`, `AccelCopy`, `AccelUpload`)
and default `FALSE`; the production defaults are stated in the driver's own option table
(`xorg-video-wildcat/src/wildcat_options.c`), which also carries the reason.

The measurements, against the driver's own no-acceleration baseline **[HW]**:

| Case | Bucket | Baseline ops/s | Hook ops/s | Delta |
|---|---|---:|---:|---|
| Solid | 10×10 rectangle | 818,000 | 529,000 | −35.33% |
| Solid | 100×100 rectangle | 7,750 | 6,900 | −10.97% |
| Solid | 500×500 rectangle | 336 | 533 | **+58.63%** |
| Copy | 10×10 window→window | 49,100 | 38,500 | −21.59% |
| Copy | 100×100 window→window | 4,960 | 5,110 | +3.02% |
| Copy | 500×500 window→window | 425 | 65.9 | **−84.49%** |

Upload's application medians were +5.04% (dirty) and +8.20% (full) — slower — with no consistent win
on a Qt widget workload.

The negative result is meaningful only because the hooks were genuinely engaged when measured:
1,144,740 upload calls moving 20.53 GB with zero rejections in a full-session run and, on a Qt widget
workload, 1,146 solid calls of which 168 reached the engine (the rest fell below the size threshold)
and 446 copy calls all of which did, with zero failures **[HW]**.

The cause was attributed rather than guessed. A profile of the copy regression showed +9.5% elapsed
and +9.0% instructions with 838 versus 668 damage calls, and the dominant driver hotspot was the
*scanout upload*, not the 2D completion loop **[HW]**: copy forces more flush boundaries and more
synchronous engine sequencing, and the mirror-plus-ioctl shape cannot turn that into an application
win.

The scanout upload is the inherent cost of this architecture in any case. A profile of the X server
during a full-screen text scroll at 1920×1080 attributes 13.0% to the kernel's scanout upload inside
the damage path and 10.8% to software glyph and fill rendering into the cached shadow **[HW]**.

### 5.17.6 What the DDX deliberately does not do

Composite acceleration is not attempted: it would need a two-texture, alpha-only, arbitrary-
destination interface that does not exist, and no measurement exists either way. There is no video
overlay and no rotation. The generic mode-setting X driver cannot consume a private fill/copy
interface at all without a GL-based acceleration layer, which is why a device-specific driver was
needed before the kernel 2D path could reach ordinary desktop drawing **[INFERRED]**.

The GL client driver never calls the 2D ioctls; it carries a copy of the interface header only.

### 5.17.7 Measurement and EXA routing

The decision is measured with a 64-slot ring **[HW]**.
Production mixed EXA pins the screen pixmap in system memory: enabling the
three options produces no ordinary 2D engine operations. Native GL snapshot
presentation is a separate clipped 3D path and can independently increment
the Copy counter. Options alone therefore cannot establish engagement.

A matched classic-EXA experiment disables DriverPixmaps/DRI3Pixmaps on both
sides; this also disables DRI2, so it is a diagnostic configuration. The
clean timing-only shadow/engine/engine/shadow comparison, fourteen samples
per control, takes **4893.853 versus 5360.708 ms** per twelve-action mixed Qt
sample: **9.54% slower** with the engine. All three hardware counters are
positive, ioctl failures are zero, image hashes agree and the kernel-message
diff is empty. A broad sweep includes large-fill wins, but does
not overturn this application result.

The defaults stay off. Production EXA's pinned-root routing is an additional issue a
redesign must address while retaining native GL.

---

## 5.18 Instruments and oracles

The instrument set as a whole, and the measurement discipline these oracles follow, is
[chapter 15](15-testing-and-instruments.md).

### 5.18.1 Reading back what the engine wrote

The BAR0 framebuffer aperture is a **prefetchable, therefore cacheable** mapping, and the engine
writes VRAM behind the CPU's back. Two rules follow, and both are visible in the oracle
([§15.4.1](15-testing-and-instruments.md)):

```c
/* drm-wildcat/tests/wc2dtest.c */
#define THRASH_BYTES (4u << 20)
static void cache_flush(void)
{
	volatile long s = 0;
	unsigned i;
	if (!thrash) return;
	for (i = 0; i < THRASH_BYTES / sizeof(long); i++)
		s += thrash[i];
	(void)s;
}
```

1. **Evict before every sample** by reading a buffer larger than the L2 cache (1 MiB on this host).
2. **Never re-read a region.** The host bridge caches prefetchable-BAR0 reads and returns stale data
   on a re-read, which the CPU-side thrash does not evict. The oracle allocates fresh non-overlapping
   tiles so each verification region is read exactly once, and compares against a *computed* expected
   value rather than a previous read.

Colour is checked endian-independently, by reading the three colour bytes at their memory positions:

```c
/* IMAGE0 stores pixels little-endian, red-low: memory bytes [R,G,B,X]. Read the
 * 3 colour bytes of pixel (x,y) directly — endian-independent. */
static void bar_rgb(unsigned x, unsigned y, uint8_t *r, uint8_t *g, uint8_t *b)
{
	size_t off = ((size_t)y * STRIDE_PX + x) * 4;
	*r = bar0[off + 0];
	*g = bar0[off + 1];
	*b = bar0[off + 2];
}
```

Copies are checked against a per-row **guard pattern** — a non-uniform colour per row — so that a
mis-scan (wrong direction, wrong stride) cannot masquerade as a pass.

### 5.18.2 The upload oracle

`drm-wildcat/tests/wc2dupload.c` adds three things the fill/copy oracle cannot cover: a padded source
pitch, a payload deliberately larger than the vendor command envelope so that whole-row splitting is
forced, and the source overwrite immediately after the ioctl returns that proves the synchronous
completion contract. It also carries the alpha-preservation check of
[§5.7.2](#572-cg_imgwrtmask-and-the-alpha-plane-doctrine).

```c
/* drm-wildcat/tests/wc2dupload.c */
#define VENDOR_MAX_WORDS 0x17f3cu
#define IMAGE_OVERHEAD_WORDS 22u
...
if ((uint64_t)width * height <=
    VENDOR_MAX_WORDS - IMAGE_OVERHEAD_WORDS) {
	fprintf(stderr, "mode is too small to exercise a split upload\n");
	return 1;
}
```

### 5.18.3 The engine instrument

When the FIFO does wedge, the useful question is *which word wedged it*. A debug file reads the
Cougar status register and the last valid request header (`0x8048`, word `0x2012`, which the vendor's
`WCReadProcStatus` prints as "Last Valid Header" and its register dump names
`__CG_REG_LAST_VALID_REQUEST_HEADER`), and decodes the header into an opcode name and, for a bank
load, the register indices its mask selects
([§15.2.3](15-testing-and-instruments.md)):

```
/* drm-wildcat/wildcat_main.c, wc_decode_cmd_header() */
case 0x61: base = 0x2080; break;
case 0x62: base = 0x2098; break;
case 0x63: base = 0x20b0; break;
case 0x64: base = 0x20c8; break;
...
seq_printf(m, WC_DBG_PAD "%u word(s), reg",
	   hweight32(hdr & ~WC_CG_OPCODE_MASK) + 1);
for (i = 0; i < 24; i++)
	if (hdr & BIT(i))
		seq_printf(m, " 0x%04x", base + i);
```

The opcode-name table is transcribed from the Solaris validator, so the names it prints are the
vendor's own **[VENDOR]**. The default read touches no register that changes state.

Two knobs are deliberately off because neither can be read-only, and a porter building the same
instrument should keep both explicit:

- reading the request-FIFO port (word `0x2013`) **pops** the FIFO;
- walking the Cougars one at a time **writes** `CG_GSR`, which changes scanout composition while it
  runs — and it takes the producer mutex with a try-lock, so the instrument never blocks behind a
  wedged producer, which is the case it exists for.

### 5.18.4 Probe-time self-tests

Two module parameters exercise the 2D path directly at probe. The `dmatest` settings are thresholds
(`>=`), except the FIFO test, which runs only at exactly 2:

| Setting | What it does |
|---|---|
| `dmatest=1` | a no-op DMA fence — nothing is drawn; it proves only that the engine retires a control block |
| `dmatest=2` | **8-bpp overlay mode only** — it logs `FIFO DMA test skipped in truecolor` and returns otherwise, so pair it with `truecolor=0`. DMAs a real 2D fill packet into the FIFO, with a `wc_rop_jfb` PIO fill (`src == dst`, `WC_ROP_SET`) as a positive control; the verdict keys off the DMA rectangle's colour transition only, because the PIO control can race a console redraw |
| `dmatest=3` | DMAs a host image write of a known value into the IMAGE plane and reads the centre pixel back |
| `dmatest=4` | DMAs a **full-width multi-row** image write carrying a per-pixel positional pattern `(row << 16) \| col` and verifies a grid of pixels in-driver, without `/dev/fb0` — the deterministic answer to whether wide image writes scramble |
| `dmabench=N` | times N full-frame flushes each way, BAR0 aperture versus DMA image write |

### 5.18.5 Where the 2D tests sit in the regression suite

The regression suite runs the 2D fill/copy validator and the upload oracle early, before any 3D test,
and then runs the 2D validator **again** after the 3D group and again after the slower depth group
([§5.14.4](#5144-regression-cover)). That ordering is the cover for the shared-state transition and
should be reproduced in any port.

---

## 5.19 Porting checklist

A minimal but correct 2D bring-up, in the order that works:

1. **Establish the surface.** Mode-set into 32-bpp IMAGE-plane scanout and run the engine fast clear
   once ([§4.5.2](04-display-and-modeset.md), [§10.17](10-fragment-pipeline.md)). Without it the tag
   planes still describe the boot firmware's layout and everything you draw scans out as garbage.
2. **Write the idle wait first**, bounded, with a wedge latch behind it
   ([§5.3](#53-flow-control)). Do not add a 2D primitive until a timeout has somewhere to go.
3. **Re-assert the resting routing before every FIFO write**, and never CPU-store to offset `+0` of
   the FIFO window under the broadcast routing ([§5.2.2](#522-the-one-access-that-is-fatal)).
4. **Emit the solid fill by PIO** ([§5.8](#58-solid-fill)). Fifteen body words, full envelope. Verify
   by reading the aperture back with the cache discipline of
   [§5.18.1](#5181-reading-back-what-the-engine-wrote) — a visual check will lie to you.
5. **Add the copy** ([§5.9](#59-screen-to-screen-copy)), and test every one of the eight overlapping
   shift directions against a per-row guard pattern. The source/destination anchor asymmetry under a
   backward axis is the thing that breaks.
6. **Add the host image write** ([§5.10](#510-host-image-write)) once DMA works. Convert pixels to
   red-low order, keep one command under `0x17f3c` words, and split only at whole rows.
7. **Restore the 2D machine state after any 3D fragment work**
   ([§5.14](#514-2d-after-3d)) — 24 words, correctly framed, gated on a flag a fragment operation
   sets. Skipping this produces a silent failure with no error anywhere.
8. **Carry every raw packet with its own inline envelope** if geometry microcode may be resident, and
   prime past the post-load drop window ([§5.15](#515-carrying-2d-packets-over-dma)).
9. **Serialise PIO against DMA on one producer lock**, and drain the ring before pushing PIO words.
10. **If you expose an interface, expose rectangles, not words** — with cross-field zero checks,
    overflow-safe bounds against the live mode, and an ownership rule that ties the operation to a
    buffer the caller owns *and* is displaying ([§5.16](#516-the-kernel-interface-a-validator-that-admits-rectangles-never-words)).
11. **Expect the accelerated hooks to lose** against a cached shadow plus a batched damage upload on
    this hardware, and measure before believing otherwise
    ([§5.17.5](#5175-why-the-shadow-plus-damage-path-wins)).

---

## 5.20 Open questions and unverified items

**Open, with a known way to close them:**

1. **Why the synchronous scanout path stalled** with the DMA control register stuck at `0x7`
   ([§5.15.4](#5154-synchronous-strips-stall-the-chained-ring-does-not)). The strips that stalled
   were small, so size does not explain those; but that path is also the one consumer that builds
   image-writes past the vendor's `0x17f3c`-word command envelope
   ([§5.10.3](#5103-one-command-has-a-size-ceiling-and-splitting-is-by-whole-rows)). Capping it like
   the upload path and re-running the multi-strip flush would separate the two causes. The chained
   ring, which is the default, does not stall.
2. **The post-microcode drop window** ([§5.15.3](#5153-the-post-microcode-drop-window)) — why the
   first few image writes after a geometry load are consumed without landing, and whether the window
   is counted or timed. Six throwaway writes at probe absorb it; nothing else depends on the answer.

**Vendor 2D vocabulary never driven on this hardware** — documented in
[§5.12](#512-vendor-2d-primitives-this-stack-does-not-drive), and a driver that wants any of these
must prove it first: the mono 8×8 pattern fill (`0x12`), the colour-expanding mono image used for
glyphs (`0x32`), the two-point line (`0x21`) and its stipple registers, `ImageScale` (`0x25`), the
plain `Copy` (`0x26`), `ReadColorImage` (`0x41f01000`) and its per-segment protocol, the
transparency key `CG_CLRTST1CTRL` (and whether its bit 25 is the sole enable), the clip-render
control and clip rectangles on the truecolor IMAGE plane, and the 2D texture-coordinate registers
`0x208f`–`0x2091` a textured `Rectangle2D` would need. Composite acceleration would need all of the
last three plus a two-texture, alpha-only, arbitrary-destination kernel interface.

**Unknown, and not needed** — each with what to do instead:

| Question | Instead |
|---|---|
| what `0x2200010d` means as a `CG_PLSCTRL` value | omit it — the shipped truecolor copy does ([§5.11.3](#5113-a-naming-tension-worth-knowing-about)) |
| the values `0x00030000` (`CG_MSKCTRL`) and `0x80000000` (`CG_ADTSTCTRL`) in the overlay heal packet, and why the machine-state packet writes `CG_ADTSTCTRL := 0` instead | copy the packet that is proven for the plane you draw on |
| whether the two ternary ROP selectors in `CG_DLCTRL` must agree | always send the duplicated nibble ([§5.7.1](#571-cg_dlctrl-holds-two-x11-gx-selectors)) |
| the low byte of the `SetPipelineRouting` operand | emit the exact literal the proven packet uses ([§5.5](#55-routing-words-inside-the-stream)) |
| whether the vendor's free-space rule is required at the `0x6000` port, and whether the vendor's `0x1000` PIO window is the same queue | send single self-contained packets to `0x6000` between engine-idle waits ([§5.3.1](#531-the-vendors-free-space-rule-and-the-reference-drivers-idle-bit)); never touch BAR1 below `0x3000` |
| whether batching rectangles would let the accelerated solid hook win | keep the shadow-plus-damage path ([§5.17.5](#5175-why-the-shadow-plus-damage-path-wins)) |
| a safe unprivileged (render-node) 2D path | 2D is master-only: its ownership rule is "the framebuffer on the CRTC" |
