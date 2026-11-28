# 6. DMA engine, interrupts and memory management

This chapter documents the board's bus-master DMA engine — its register file, its 32-byte control
block, the chained ring protocol, completion and interrupt semantics — and the memory it moves data
between: host memory on a virtually-indexed-cache sparc64 host, and the card's framebuffer, texture
and display-list pools. It assumes the board layout and safety rules of
[chapter 1](01-hardware-overview.md) and the register conventions of
[chapter 2](02-register-map.md); the command words the engine carries are
[chapter 8](08-command-stream.md), the microcode that rides the same transport is
[chapter 7](07-tomcat-microcode.md), and presentation (which is what most held rings are waiting
for) is [chapter 12](12-buffers-and-presentation.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** what a vendor driver does (the vendor function or table is named), **[INFERRED]** consistent with the evidence but
not proven. An offset with no vendor name stays numeric; where nothing is known the text says
"unknown".

---

## 6.1 Scope: one engine, two host-side protocols

Everything the card consumes from host memory arrives through one DMA engine. It fetches a chain of
32-byte **control blocks** from host memory, and for each block moves a byte count between a host
bus address and an on-chip **TBus destination** — normally the Cougar command FIFO. Command words,
microcode, texture texels, 2D image uploads and geometry streams are all the same transport; only
the payload and the destination differ. The engine can also move device to host (a "read" block),
which is how texture readback, pixel readback and the render-finished boundary are built.

The reference Linux driver drives that engine with two protocols, serialized against each other by
one producer mutex (`drm-wildcat/wildcat_dma.c`):

| Protocol | Used by | Shape |
|---|---|---|
| Synchronous single chain | probe self-tests, microcode upload, texture readback, pixel/depth/stencil readback, framebuffer-memory transfers, the render-finish drain, the non-ring scanout fallback | 1–3 control blocks in one page, start, wait for the completion interrupt (bounded register poll as fallback) |
| Chained ring | damage flushes, geometry submissions, texture uploads, queued presents | 64 control blocks in one page plus 64 payload slots; the producer appends and returns, the interrupt handler reaps |

They never overlap: every synchronous submission drains the ring first, under the same mutex. That
is a deliberate simplification of the vendor's design, which runs one queue for everything
([§6.6](#66-the-vendor-queue-machine)).

---

## 6.2 The DMA register file

The DMA engine lives in the "Python" register block at BAR1 `0x3000`. The full Python register
table — including the registers this chapter never drives, and the at-rest values measured for them
— is [§2.3.1](02-register-map.md), and `PY_SDRAMCSR`'s bit map is [§2.3.5](02-register-map.md). The
rows below are the ones a DMA implementation touches.

Their names come from the RHEL3 Linux kernel driver's own `/proc` dump routine
`WCReadProcRegisters`, which reads Python words `0xc00`–`0xc02`, `0xc05`–`0xc08`, `0xc0b` and
`0xc10`–`0xc1c`, prints each register's name, and for three of them prints the name of every bit
**[VENDOR]**. (`PY_FBPCTL`, word `0xc04`, is *not* in that dump: it is named only by the RHEL3 DDX's
own register dump `WCDumpRegs` **[VENDOR]**, and the string does not appear in the kernel object at
all.) A dash in the role column means the register is *named only* — no consumer in this stack
establishes what it does, and the expansion of the name is not evidence.

| Byte offset | Word index | Vendor name | Role |
|---|---|---|---|
| `0x3000` | `0xc00` | `PY_CSR` | interrupt status, per-source enables, asserted summary |
| `0x3014` | `0xc05` | `PY_GRFSTAT` | graphics FIFO occupancy (see [§6.7.5](#675-draining)) |
| `0x3018` | `0xc06` | `PY_GETCNT` | readback length, written by the vendor PIO path before a FIFO read |
| `0x3040` | `0xc10` | `PY_DMACSR` | DMA control/status: GO and busy |
| `0x3044` | `0xc11` | `PY_DCBA` | current / last-executed control-block bus address |
| `0x3048` | `0xc12` | `PY_DLA` | next control-block bus address (DMA link address) |
| `0x304c` | `0xc13` | `PY_DSGTA` | DMA scatter-gather table address |
| `0x3050` | `0xc14` | `PY_DPA` | DMA physical address |
| `0x3054` | `0xc15` | `PY_DTC` | DMA transfer control + count |
| `0x3058` | `0xc16` | `PY_DRLS` | run length / run skip |
| `0x305c` | `0xc17` | `PY_DBRUN` | block length / block skip |
| `0x3060` | `0xc18` | `PY_DBROW` | row length / row skip |
| `0x3064` | `0xc19` | `PY_DTPTR` | — |
| `0x3068` | `0xc1a` | `PY_DHWM` | water mark; the vendor drivers' initialisation writes `0x00200020` ([§6.2.3](#623-what-programs-the-rest-of-the-block)) |
| `0x306c` | `0xc1b` | `PY_DTWM` | water mark; the vendor drivers' initialisation writes `0x00200020` |
| `0x3070` | `0xc1c` | `PY_DTTC` | — |

`PY_DSGTA`, `PY_DPA`, `PY_DTC`, `PY_DRLS`, `PY_DBRUN`, `PY_DBROW` and `PY_DLA` are the per-block
registers the engine loads from control-block words 0, 1, 2, 3, 4, 5 and 7 respectively; the
correspondence is exact for words 0/1/2/7 (the bit names of `PY_DTC` decode control-block word 2
verbatim) and **[INFERRED]** for the three strided words **[VENDOR]**.

### 6.2.1 The four registers a transfer needs

A driver needs only four of them. The reference header states the working subset
(`drm-wildcat/wildcat_regs.h`):

```c
#define WC_DMA_CTRL		0x3040	/* write WC_DMA_GO to start; bit2 = busy */
#define WC_DMA_CURCB		0x3044	/* executing/last CB bus addr (:=0 pre-GO) */
#define WC_DMA_NEXTCB		0x3048	/* head/next CB bus addr; 0 = chain done */
#define WC_DMA_STATUS1		0x3050	/* extra completion status (:=0 pre-GO) */
#define WC_DMA_GO		0x00000003
#define WC_DMA_BUSY		0x00000004
```

`PY_DMACSR`'s three bits are vendor-named, so the ubiquitous GO value `3` decodes exactly
**[VENDOR]**:

| Bit | Vendor name | Meaning |
|---|---|---|
| `0x4` | `DMA_ACTIVE` | engine busy (read) |
| `0x2` | `ENDLINK_INT_EN` | raise the end-of-link interrupt |
| `0x1` | `DMA_EN` | run |

`GO = DMA_EN | ENDLINK_INT_EN`. Bus addresses are 32-bit: the reference driver sets a 32-bit DMA
mask for both streaming and coherent allocations because the control-block words and these registers
hold 32-bit addresses.

`WC_DMA_STATUS1` is the reference driver's name for `0x3050`, the vendor's `PY_DPA`: the driver
zeroes it before GO and never reads it, so its header comment describes that use rather than the
vendor name ([§6.14](#614-open-questions-and-unverified-items) item 1). The pseudocode in this
chapter uses the vendor names; the C uses the driver's.

### 6.2.2 PY_CSR: status, per-source enables, and the asserted summary

`PY_CSR` at `0x3000` carries three independent things in one word **[VENDOR]**:

- **bits 16..23** — one pending status bit per interrupt source;
- **bits 24..31** — the matching per-source **enable**, at `status << 8`;
- **bit 7** — `INT_ACTIVE`, the "an interrupt is asserted" summary used as the shared-line gate.

Four independent citations pin the enable byte: the RHEL3 `WCIrqInstall` ORs `0x8e000000` into the
register straight after installing the handler, and `0x8e000000 >> 8` is exactly the four status
bits that routine services; the RHEL3 interrupt routine drops precisely `0x02000000|0x04000000`
(the DMA-done pair, shifted) when DMA interrupts are software-disabled; the Solaris `ifb_intr`
piotest path writes `~(0x80000 << 8) & 0xff000000` to silence one source; and the Solaris
`ifb_dma_intr` acknowledgement writes `status & 0x770000 | 0xff000000`, clearing status while
holding every enable **[VENDOR]**.

`PY_CSR` bit 2 is `GE_RST` and bit 8 is a PCI clock-stop condition (Solaris prints "Unexpected PCI
clock stop" on it) **[VENDOR]**. The rest of the controller — every source, the acknowledgement
rule, the routed leaf — is [§3.9](03-probe-init-and-safety.md); what the DMA engine needs from it is
[§6.5](#65-interrupts).

### 6.2.3 What programs the rest of the block

The **vendor drivers' own initialisation** — the Solaris `Init3` sequence and its RHEL3 counterpart
`WCStartMachineWildcat4` — programs the water marks and the FIFO pointers, and both write the
identical values **[VENDOR]**:

| Register | Value written |
|---|---|
| `PY_DHWM` (`0x3068`) | `0x00200020` |
| `PY_DTWM` (`0x306c`) | `0x00200020` |
| `PY_FBPCTL` (`0x3010`) | `0x00000040` |
| `PY_DCSR` (`0x3004`) | one read-modify-write: Solaris `(old & 0xdfffffff) \| 0x10000000`, RHEL3 `old \| 0x10000000` |
| `PY_PUTPTR` (`0x302c`) | `0x00006000` |
| `PY_GETPTR` (`0x301c`) | `0x00008000` |

This is *not* boot-firmware programming: it is driver code in both vendor stacks. The reference
Linux driver's probe never writes any of these registers and works, so whatever the boot firmware
leaves behind is workable. Its in-place recovery does write exactly these values, as part of the
replayed machine start, and the board runs normally afterwards **[HW]**
([§3.7.6](03-probe-init-and-safety.md)) — so the vendor values are known to be good on this board.
What the firmware leaves in them has never been read back.

---

## 6.3 The control block

### 6.3.1 The eight words

The wire descriptor the engine fetches is 32 bytes of eight words. Every field name below is printed
by the RHEL3 driver's own descriptor dump `WCDumpDmaDescriptor`, and the producer
`WCSetupDmaDescriptor` plus both consumers (`WCQueueDmaDescriptor`,
`WCRemoveCompletedDescriptors`) agree **[VENDOR]**.

| Word | Byte | Vendor name | Contents |
|---|---|---|---|
| 0 | `0x00` | `scatterGatherTableAddress` | bus address of a host page table; 0 for a contiguous transfer |
| 1 | `0x04` | `physicalAddressOffset` | the host bus address of this block's payload — but a byte offset into the first page of the table when word 0 is non-zero ([§6.6.4](#664-host-scatter-gather)) |
| 2 | `0x08` | `controlAndTransferCount` | control bits + byte count; loaded into `PY_DTC` |
| 3 | `0x0c` | `runLengthRunSkip` | `skip << 16 \| length` |
| 4 | `0x10` | `blockLengthBlockSkip` | `skip << 16 \| length` |
| 5 | `0x14` | `rowLengthRowSkip` | `skip << 16 \| length` |
| 6 | `0x18` | `tBusPhysicalAddress` | on-chip destination ([§6.3.3](#633-tbus-destinations)) |
| 7 | `0x1c` | `linkAddress` | bus address of the next control block; **0 ends the chain** |

The reference builder writes exactly this and leaves the strided words zero
(`drm-wildcat/wildcat_dma.c`):

```c
static void wc_dma_build_cb(__le32 *cb, dma_addr_t bus, u32 len, u32 tbus,
			    u32 ctrl, dma_addr_t link)
{
	cb[0] = 0;					/* no scatter table */
	cb[1] = cpu_to_le32((u32)bus);
	cb[2] = cpu_to_le32((len & WC_CB_COUNT_MASK) | ctrl);
	cb[3] = 0;					/* no run/skip */
	cb[4] = 0;
	cb[5] = 0;
	cb[6] = cpu_to_le32(tbus);
	cb[7] = cpu_to_le32((u32)link);
}
```

### 6.3.2 controlAndTransferCount

Word 2 decodes with the `PY_DTC` bit names, verbatim from the same vendor dump **[VENDOR]**:

| Bit | Vendor name | Meaning |
|---|---|---|
| `0x80000000` | `AGP_CYCLE_EN` | the payload address is in the AGP aperture ([§6.12](#612-agp)) |
| `0x40000000` | `DMA_TILE_EN` | tiled transfer; word 3–5 describe the tiling |
| `0x20000000` | `UALIGNED_CYC_TERM` | unaligned-cycle termination; exact semantics **unknown** |
| `0x10000000` | `DMA_RLS_EN` | run-length/skip transfer enabled |
| `0x08000000` | `DB_MEM_SEL` | the payload lives in direct-burst memory, not system memory |
| `0x04000000` | `CB_INT_EN` | raise the completion interrupt when this block retires |
| `0x02000000` | `TO_MEMORY` | device to host (a read) |
| `0x01ffffff` | — | byte count (25 bits, so 32 MiB − 1 maximum) |

`CB_INT_EN` is a **per-block interrupt enable**, not an end-of-list marker: Solaris `ifb_dma_link`
sets it exactly when the request carries a completion condition variable **[VENDOR]**. It usually
lands on the last block of a transfer, but nothing in the hardware ties it to the end of a chain:
word 7 is what ends a chain.

The reference driver names the two bits it uses and the count mask, and nothing else
(`drm-wildcat/wildcat_regs.h`):

```c
#define WC_CB_WORDS		8
#define WC_CB_BYTES		0x20
#define WC_CB_INT_EN		0x04000000	/* interrupt when this CB retires */
#define WC_CB_READ		0x02000000	/* device -> host */
#define WC_CB_COUNT_MASK	0x01ffffff	/* byte count */
```

### 6.3.3 TBus destinations

Word 6 selects where on the chip the bytes go (or come from). Four values are established
**[VENDOR]** / **[HW]**:

| Value | Name in the reference driver | Direction | Use |
|---|---|---|---|
| `0x6000` | `WC_TBUS_FIFO` | host → device | the Cougar command FIFO — commands, texels, microcode, inline pixels |
| `0x4000` | `WC_TBUS_FIFO_RD` | device → host | the FIFO readback path |
| `0x8000` | `WC_TBUS_DB_READ` | device → host | the pixel / direct-burst read path used by every readback chain |
| `0x40f0` | `WC_TBUS_NULL` | host → device | a no-op sink; the vendor's wait-all fence writes four bytes here |

The vendor additionally forms `sel << 10 | 0x4000` from a request's Tomcat-FIFO selector when the
`TC_FIFO_SELECT` flag is set, which is what selects one Tomcat's FIFO for a read **[VENDOR]**.
`0x6000` is the same window the CPU must never store to directly under a broadcast routing
([§1.10](01-hardware-overview.md)) — through DMA it is the normal path, and that is exactly how the
vendor feeds it.

### 6.3.4 Byte order

**The engine fetches control blocks, and their payloads, little-endian from host memory — on a
big-endian host too** **[HW]**. The proof is a fence block whose word 6 is `0x40f0`: stored
little-endian it completes; an all-big-endian probe timed out, which is what a wrong TBus target
would do. The vendor SPARC driver reaches the same bytes by mapping its DMA memory with a
byte-swapping access attribute; the reference driver stores little-endian directly with
`cpu_to_le32()` and uses no-swap coherent allocations. Both produce identical wire bytes.

Command words in the payload follow the same rule. Texel bytes do **not**: they are a byte sequence
and are `memcpy`'d unswapped, which is endian-neutral by construction ([chapter 11](11-textures.md)).

### 6.3.5 Sizes and alignment

- Byte count fits 25 bits (32 MiB − 1) per block. Chains carry more.
- The reference driver only ever issues dword-multiple counts from dword-aligned coherent buffers.
  Whether the engine accepts a byte-granular count or an unaligned address is **unknown**; the
  `UALIGNED_CYC_TERM` bit suggests there is a mode for it, and nothing in this stack exercises it.
- A single command-FIFO transfer has a much lower practical ceiling than the count field — see
  [§6.8.2](#682-strips-the-command-buffer-threshold-and-the-stall-it-avoids).

---

## 6.4 Driving one transfer

### 6.4.1 Start on an idle engine

Both vendor drivers use the identical sequence (Solaris `ifb_dma_start`, RHEL3
`WCQueueDmaDescriptor`) **[VENDOR]**, and the reference driver copies it:

```text
if (PY_DMACSR & DMA_ACTIVE) return           /* busy: do not touch */
PY_DCBA  = 0
PY_DPA   = 0
PY_DLA   = head control-block bus address
read PY_DMACSR                               /* posted-write flush */
PY_DMACSR = 3                                /* DMA_EN | ENDLINK_INT_EN */
read PY_DMACSR
```

The Solaris driver also rewrites `PY_CSR = 0xff000000` (all enables) just before GO; the RHEL3
driver arms `0x8e000000` conditionally. The reference driver does **neither**, for a hardware
reason: see [§6.5.4](#654-two-hard-rules).

Bus mastering must be enabled explicitly, with `pci_set_master()`. The boot firmware leaves it on at
cold boot, so a first driver load appears to work without it; the Linux managed-device teardown
clears it on unload and does not restore it, so without an explicit enable a *reloaded* driver's DMA
silently times out **[HW]**.

### 6.4.2 Appending to a running chain, and the patch-versus-completion race

To extend a running chain, patch the previous block's `linkAddress` with the new block's bus address
and then **re-read the engine**: if it had already drained past that block, the patch landed too
late and the new block must be started explicitly. This re-check is the vendor's, and the Linux
form is the normative one because the Solaris queue's busy-flag handling is ambiguous **[VENDOR]**.

The reference append adds one term the vendor's does not: the parked state can also be observed
while the previous transfer is still in flight, so the restart is issued only when busy is clear
(`drm-wildcat/wildcat_dma.c`, `wc_ring_append_ctrl_locked()`):

```c
		wc->cbring[prev * WC_CB_WORDS + 7] = cpu_to_le32(cb_bus);
		wmb();			/* link visible before we read the engine */
		nextcb = readl(wc->regs + WC_DMA_NEXTCB);
		curcb  = readl(wc->regs + WC_DMA_CURCB);
		ctrl   = readl(wc->regs + WC_DMA_CTRL);
		if (nextcb == 0 && curcb == prev_bus &&
		    !(ctrl & WC_DMA_BUSY)) {
			wc->ring_restarts++;
			writel(cb_bus, wc->regs + WC_DMA_NEXTCB);
			readl(wc->regs + WC_DMA_CTRL);
			writel(WC_DMA_GO, wc->regs + WC_DMA_CTRL);
			readl(wc->regs + WC_DMA_CTRL);
		}
```

Solaris synchronises the patched link word for the device immediately after writing it
(`ddi_dma_sync` of four bytes at the block's `+0x1c`) **[VENDOR]** — control-block memory must be
coherent or explicitly synchronised. On the reference host it is coherent, and a store barrier is
enough.

### 6.4.3 Completion: dequeue is not transfer end

`PY_DLA` reaches zero as soon as the engine **dequeues** the last control block, while its payload
can still be moving. Treating the parked state (`PY_DLA == 0 && PY_DCBA == this block`) as
completion is wrong in two escalating ways **[HW]**:

1. a producer that refills the source buffer then races an in-flight read and drops data — this
   showed up as partially painted rectangles;
2. issuing a new GO in that window overlaps transfers, and was later observed as unrelated
   host-memory corruption diagnosed far away from the driver.

The correct register-only test for a single transfer is therefore **both** conditions:

```text
!(PY_DMACSR & DMA_ACTIVE)  &&  PY_DLA == 0
```

Busy alone is insufficient because there is a window right after GO in which it has not asserted
yet. The reference driver's reaper likewise refuses to retire a slot, or to kick a late link, while
busy is set.

### 6.4.4 The synchronous form: interrupt first, bounded poll as a fallback

`wc_dma_submit_sync()` takes the producer mutex, drains the ring, builds one control block with
`CB_INT_EN`, and calls the shared kicker. The kicker prefers the interrupt and keeps the poll only
so a lost interrupt cannot hang (`drm-wildcat/wildcat_dma.c`, `__wc_dma_kick_wait_locked()`):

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
	if (!i) {
		...
		ret = -ETIMEDOUT;
		wc_engine_wedge(wc, where);
	}
```

If the engine is already busy on entry the submission returns `-EBUSY` rather than blocking:
busy-waiting there (three seconds, in the version that did) turns an occasional engine stall into a
multi-second freeze of the whole machine **[HW]**. Reliability of the interrupt path was measured at
2000 back-to-back flushes with zero missed interrupts and zero timeouts **[HW]**.

### 6.4.5 Multi-block chains: command, ordered read, close

Any chain is built by linking blocks through word 7 and putting `CB_INT_EN` **only on the terminal
block**, so completion cannot be signalled before the last bytes land. The canonical three-block
shape — texture readback and colour/depth/stencil readback — is:

| Block | Payload | TBus | Control |
|---|---|---|---|
| 0 | command words that set up the read | `0x6000` | link → block 1 |
| 1 | the landing buffer | `0x8000` | `TO_MEMORY`, link → block 2 |
| 2 | the closing envelope words | `0x6000` | `CB_INT_EN`, link 0 |

The framebuffer-memory store and the render-finish drain use the same shape with two blocks, having
no closing words to send.

The bytes in block 1 can only be produced by the engine after block 0's commands have executed, which
is what makes the chain an ordering primitive and not just a transfer
([§6.9.1](#691-two-sequences-source-consumed-and-render-finished)). After the interrupt the reader
issues a DMA read barrier before touching the landing buffer.

---

## 6.5 Interrupts

The interrupt controller itself — all eight sources in `PY_CSR`, the status/enable/summary layout,
what is and is not write-1-to-clear, the routed second-level leaf, the routing superset invariant
and the leafless-acknowledgement bound — is [§3.9](03-probe-init-and-safety.md). This section covers
only what the DMA engine needs from it.

### 6.5.1 The two DMA sources

| Status bit | Vendor name | Meaning | What the reference driver does |
|---|---|---|---|
| `0x00020000` | `INT_DMA_END_CB` | a control block carrying `CB_INT_EN` retired | reap the ring, complete a synchronous waiter |
| `0x00040000` | `INT_DMA_END_LINK` | the chain ended — the engine stopped, possibly with work still queued behind a late link | the same reap; the Solaris driver restarts its queue on this bit **[VENDOR]** |

Both are the vendor's names, from the same `/proc` dump as the register names **[VENDOR]**, and both
are armed together and permanently: `WC_INTR_DMA_GROUP` is `0x00060000`, so the steady-state enable
byte is `0x06000000` (`drm-wildcat/wildcat_regs.h`). Neither distinguishes *which* block retired —
the reaper works that out from `PY_DLA`/`PY_DCBA` ([§6.7.3](#673-reaping-and-restart)).

Two further sources touch DMA indirectly. The routed subsystem group (`INT_COUGAR`, `0x00080000`)
carries both the paused-DMA indication that a `PAUSE_DMA` control block signals through
([§6.6.2](#662-the-flag-vocabulary)) and the vertical-retrace edge that releases a held ring
boundary ([§6.7.4](#674-the-held-boundary)). `INT_BUS_ERROR` (`0x00010000`) is the engine's own
failure report: the Solaris handler decodes the PCI configuration status word and prints Data
Parity / Target Abort / Master Abort / System Error / Detected Parity, then clears them through
configuration space **[VENDOR]**.

### 6.5.2 The shared-line gate and the acknowledgement

The line is shared with other devices, so the handler must decide "is this ours" before doing
anything. Gating on the summary bit alone is **too strict** — DMA completions do not reliably set
it, and real completions are returned as not-ours if the test is that narrow **[HW]**
(`drm-wildcat/wildcat_dma.c`, `wc_irq()`):

```c
	if (!(status & (0x00ff0000 | WC_INTR_OURS))) {
		spin_unlock(&wc->irq_lock);
		return IRQ_NONE;	/* shared line, not us */
	}
```

Acknowledgement writes the seen status bits back **together with the enable byte**. Writing status
alone would clear every enable on the first interrupt:

```c
	/* W1C-ack every top-level status bit we saw; preserve demand enables. */
	writel((status & WC_INTR_ACK_MASK) | wc_intr_enable_mask(wc),
	       wc->regs + WC_INTR_STATUS);
	readl(wc->regs + WC_INTR_STATUS);	/* posted-write flush */
```

with `WC_INTR_ACK_MASK = 0x00ffffff` (`drm-wildcat/wildcat_regs.h`). Note what that mask means
literally: the driver echoes the whole low 24 bits **as read**, so bits 0..15 — `GE_RST` (bit 2) and
the PCI-clock-stop condition (bit 8) included — are written back with the values they had. On a
healthy board those read 0, so in practice the write carries bits 16..23; a port that would rather
not echo the low half at all can narrow the mask to `0x00ff0000`.

Which of bits 16..23 are genuinely write-1-to-clear is only partly proven — the vendor's own
acknowledgement mask is `0x770000`, excluding the two group bits, whose leaves it services instead
**[VENDOR]**. The argument and its consequences are [§3.9.2](03-probe-init-and-safety.md); for the
DMA sources it does not arise, since both are acknowledged in that mask by every driver here.

### 6.5.3 The routed subsystem group, as the DMA paths see it

`INT_COUGAR` is **level-driven by a second-level register**, the routed Cougar status/control word
at BAR1 `0x8044`: its leaf flags must be cleared before the top-level bit is acknowledged, or the
level immediately reasserts. Two of those leaf flags belong to this chapter — the vertical-retrace
pending bit `0x01000000`, which is the edge that releases a held ring boundary
([§6.7.4](#674-the-held-boundary)), and the paused-DMA indication `0x10000000`, which is how a
vendor `PAUSE_DMA` control block reports that it has halted the engine **[VENDOR]**. The full leaf
map, its preserve mask, the routing invariant that must hold across an acknowledgement and the
bound on leafless acknowledgements (`WC_SUBSYS_NOLEAF_MAX`, `drm-wildcat/wildcat_regs.h`) are
[§3.9.3](03-probe-init-and-safety.md)–[§3.9.6](03-probe-init-and-safety.md).

The consequence for a DMA implementation is narrow but absolute: a level source whose leaf the
current routing cannot reach cannot be acknowledged at all, and the handler re-enters forever — a
measured 11,280,843 interrupts in five seconds with the routing parked on one rasterizer **[HW]**.
Any code that narrows the routing around a transfer must mask the source first.

### 6.5.4 Two hard rules

**Never write `PY_CSR` between preparing a control block and writing GO.** Doing so stalls the
engine: the control register sticks at `0x7` (`GO|BUSY`) and the block is never consumed **[HW]**.
This is why the reference driver keeps its enables statically armed and never re-arms mid-submit,
unlike both vendor drivers, which rewrite the enable byte just before GO. Acknowledging *after* a
completion is safe and is what the handler does.

**Never read the engine's registers once it is wedged.** A wedged board can stop answering MMIO
entirely, and on sparc64 an MMIO bus error is an unrecoverable panic, not a fault the kernel can fix
up. The interrupt handler returns immediately if the wedge flag is set — a shared line keeps firing
for the *other* device on it, and one such read was captured as a deferred-error panic from an idle
CPU **[HW]**. The drain and the teardown do the same.

Two distinct failures are both called a wedge here, and the rule above is written for the worse of
them:

| Class | What happened | Registers |
|---|---|---|
| DMA timeout | a transfer did not complete inside its deadline; the driver latches the engine wedged and rejects new work | the aperture still answers, which is what makes the recovery instrument of [§6.13](#613-parameters-instruments-and-counters) readable |
| Aperture poisoned | a FIFO write under a bad routing; stores to the command-FIFO window collect excessive retries until the bridge gives up | **every** subsequent MMIO access, including an unrelated display register, takes the fatal bus error **[HW]** |

With ordinary accessors nothing can tell the two apart — the latch is set in both cases and the
second class answers no read that could distinguish them — so every automatic path (the handler, the
drain, the teardown, the recovery report) treats the latch as the worse class and stops touching
registers. A **guarded** read ([§1.10.1](01-hardware-overview.md)) does distinguish them: it
returns `-EIO` on a poisoned aperture and a value on a responsive one. That is the reference
recovery's preflight, and it decides the outcome: the DMA-timeout class is recovered in place by
replaying the vendor initialisation, the poisoned class needs a reboot
([§3.7.6](03-probe-init-and-safety.md)).

### 6.5.5 What the reference driver arms, and when

The DMA group is armed permanently and every other source is demand-armed, through a single
enable-byte computer that every writer of the enable byte must go through
([§3.9.1](03-probe-init-and-safety.md) quotes it in full, `drm-wildcat/wildcat_dma.c`,
`wc_intr_enable_mask()`). With no display or thermal demand the register therefore reads
`0x06000000`. For comparison, both vendor drivers arm `0x8e000000` — `IE_TOMCAT | IE_COUGAR |
IE_END_LINK | IE_END_CB` — the RHEL3 driver by OR-ing it in at handler installation, the Solaris
driver by writing it during initialisation **[VENDOR]**.

Interrupt setup is four lines at the end of `wc_dma_init()` (`drm-wildcat/wildcat_dma.c`):
acknowledge whatever is stale by writing back the low 24 bits, install the enable mask, read back to
flush the posted write.

```c
	v = readl(wc->regs + WC_INTR_STATUS);
	writel(v & 0x00ffffff, wc->regs + WC_INTR_STATUS);
	writel(wc_intr_enable_mask(wc), wc->regs + WC_INTR_STATUS);
	readl(wc->regs + WC_INTR_STATUS);
```

---

## 6.6 The vendor queue machine

The reference driver implements a deliberate subset. This section documents the full vendor design,
because a port to another OS may want more of it — and because the names in it are the vocabulary
the rest of this chapter uses.

### 6.6.1 Four objects

| Object | Size | Role |
|---|---|---|
| request | `0x48` | the submission record a caller fills in: flags, host buffer, byte count, run/group/volume geometry, immediate words, DMA handles, completion flag |
| descriptor object (the vendor calls it the *descriptor*) | `0x64` | software tracking for one contiguous block of wire control blocks: count, in-progress flag, memory type, page-table and control-block bus addresses, event objects |
| DMA object | `0x50` | a pinned host buffer: id, hash link, completion event, kernel I/O buffer, page table and its bus address, locked address and size, memory type |
| queue state | `0xd5c` | the device extension: the private DMA memory pool, the in-progress queue head/tail, 68 named statistics counters, an embedded copy of the hardware and system configuration |

Three of the four field maps come from the driver's own `/proc` dump routines, which print the
original field names: `WCDumpDmaObject` for the DMA object, `WCDumpDmaDescriptor` for the descriptor object
and for the wire control blocks, and `WCDumpDmaQueues` for the queue state's counters
**[VENDOR]**.
The request has **no** dump routine: its layout is reconstructed from its consumers
(`WCDmaTransfer`, `JJYWCDmaTransfer`, `CGReadData`, `CGWriteData`), so the field names used for it
here are descriptive rather than vendor-printed **[INFERRED]**. Its *flag word* is the exception —
the descriptor copies it verbatim, so the dump names every bit ([§6.6.2](#662-the-flag-vocabulary)).

The queue state's private pool is worth noting for a port: a single **`0x80000` byte physically
contiguous DMA pool** with a first-fit, offset-sorted free list of 24-byte nodes, 16-byte allocation
rounding, bidirectional coalescing, and a 64-bucket hash keyed on `(address >> 13) & 0x3f`
**[VENDOR]**. Control blocks, page tables and preambles are all carved out of it.

### 6.6.2 The flag vocabulary

Request and descriptor share one flag word, and the dump names all eighteen bits **[VENDOR]**:

| Bit | Name | Bit | Name |
|---|---|---|---|
| `0x1` | `CGR_FIFO` | `0x800` | `PREAMBLE_CGR_FIFO` |
| `0x4` | `READ` | `0x1000` | `PAUSE_DMA` |
| `0x8` | `PREAMBLE` | `0x2000` | `SCHEDULE_DPC` |
| `0x10` | `NO_EVENT` | `0x4000` | `FRAME_TRACKING` |
| `0x20` | `WAIT` | `0x8000` | `TC_FIFO_SELECT` |
| `0x40` | `RLL` | `0x10000` | `SYNC_EVENT_HANDLE` |
| `0x80` | `TILE` | `0x20000` | `FLUSH_CPU_CACHES` |
| `0x100` | `AGP` | `0x40000` | `AGP_CALIBRATION` |
| `0x200` | `NEXT_DMA_HANDLE` | | |
| `0x400` | `DMA_CHAIN` | | |

`PAUSE_DMA` is the most surprising one: such a control block deliberately **halts** the engine and
signals through the routed register's paused-DMA bit; the vendor interrupt handler then locates the
paused descriptor and resumes the chain **[VENDOR]**. Nothing in the reference driver uses it.

### 6.6.3 Transfer types and memory types

`WCSetupDmaDescriptor` takes a `memoryType` and a `transferMode`. The dump prints the memory-type
names **[VENDOR]**:

| `memoryType` | Name | Shape |
|---|---|---|
| 1 | System Memory | locked host pages, described by a page table |
| 2 | Direct Burst Memory | on-card direct-burst region |
| 3 | AGP System Memory | AGP-resident host memory |
| 4 | Preamble Memory | the immediate-word buffer carved from the private pool |

| `transferMode` | Effect on word 2 |
|---|---|
| 1 | contiguous |
| 2 | runs — `\| 0x10000000` (`DMA_RLS_EN`) |
| 3 | tiled — `\| 0x50000000` (`DMA_TILE_EN \| DMA_RLS_EN`) |

### 6.6.4 Host scatter-gather

For locked host memory the vendor's `WCCreatePageTableForKernelAddr` and
`WCCreatePageTableForUserAddr` build a page table of one 32-bit physical address per 4 KiB page
**plus a trailing sentinel** entry — the physical address of one global scratch page, filled with
the poison word `0xda1eda1e` so that a stray access into it is identifiable **[VENDOR]**. Why the
extra entry exists is **[INFERRED]**: the likeliest reading is that the engine prefetches one entry
past the end of a transfer, and the sentinel keeps that fetch inside a page the driver owns. A
scatter transfer is then emitted as one control block per page, whose address word carries the page
frame OR-ed with the page offset, chained through `linkAddress`, with the interrupt bit on the last.

The alternative is word 0: a single control block whose `scatterGatherTableAddress` points at that
page table. In that form word 1 is reinterpreted — it is a byte offset into the *first page of the
table*, not a bus address: the vendor's own descriptor dump walks such a transfer as
`0x1000 − physicalAddressOffset` bytes out of the first page and `0x1000` bytes out of each page
after it **[VENDOR]**. The reference driver has never exercised word 0 (it always transfers from
physically contiguous coherent memory), so its behaviour is **[VENDOR]**-only.

### 6.6.5 Strided transfers

Words 3, 4 and 5 describe a three-level strided transfer, each packed as `skip << 16 | length`. The
request side names them run length/pitch/count, group pitch/count and volume pitch/count. The
vendor has dedicated split helpers — contiguous merging, run splitting, and splitting on tile
boundaries — and the tile splitter was not analysed, so the tile pitch source, the maximum
single chunk and the destination alignment it enforces are **unknown**. The reference driver emits
neither strided nor tiled blocks.

### 6.6.6 Preambles, immediate words, FIFO selection and the PIO crossover

A request may carry **immediate words** (the vendor's "preamble"), pushed ahead of the payload; they
are copied into preamble memory and the descriptor gets its own memory type for them. `CGR_FIFO`
and `TC_FIFO_SELECT` choose which on-chip FIFO receives the data, which is what forms word 6.

Below a size threshold, **and only when the request also carries the `CGR_FIFO` flag**, the vendor
does not use DMA at all: `CGReadData` and `CGWriteData` fall back to a PIO path that moves the words
through a 1 KiB FIFO window with a wrapping pointer, budgeted from `PY_GRFSTAT` (free space for
writes, the output-FIFO quantity for reads) and using `PY_GETCNT` as the readback length. The
thresholds are exported tunables defaulting to **20000 bytes for reads** and **64000 bytes for
writes** **[VENDOR]**. A small transfer without that flag still goes through the engine.

### 6.6.7 Completion, deferred processing and event fences

Completion in the vendor kernel is two-stage **[VENDOR]**:

1. the interrupt handler reaps — moves finished descriptor objects from the in-progress queue to a
   completed queue and schedules one bottom half;
2. the bottom half frees control-block and preamble memory, then signals the descriptor's event
   object, the separate sync-event object (unless `NO_EVENT`), and a global event object, and
   returns the descriptors to the free chain.

A descriptor object is judged complete when `PY_DLA == 0` and `PY_DCBA` equals
`control_block_base + (count − 1) * 0x20` — i.e. the engine consumed its last block; it is still in
progress if `PY_DLA` matches any of its blocks.

### 6.6.8 Adaptive interrupt mode, and the wait-all fence

The vendor runs an **adaptive** interrupt policy: when the in-progress queue is empty and no
deferred work is pending, it disables the two completion enables and reaps synchronously,
re-enabling them only when a submission actually needs asynchronous completion (a paused, deferred,
frame-tracking or sync-event request; an event object without `NO_EVENT`; or a chained handle whose
event is still unsignalled) **[VENDOR]**. The reference driver deliberately keeps its enables
constant instead; whether the adaptive mode buys anything on this platform has never been measured.

The **wait-all fence** is a single control block that transfers four bytes from a zeroed page to the
no-op TBus sink with the interrupt bit set, waited on through a global completion event
(`WCWaitForAllDMAsToComplete`) **[VENDOR]**. It is exactly reproducible and the reference driver
ships it as a probe self-test (`drm-wildcat/wildcat_dma.c`, `wc_dma_fence_test()`):

```c
	ret = wc_dma_submit_sync(wc, wc->dmabuf_bus, 4, WC_TBUS_NULL, 0);
```

Its control word is `0x04000004` — `CB_INT_EN` plus a count of four. This one submission proves
fetch, execute, complete and interrupt without touching any visible state, and it is the right first
thing to make work on a new OS.

A wait-all also arms a one-shot flag in the vendor's queue state: the *next* transfer after it
prepends a four-byte dummy control block of its own, a device-to-host read (control word
`0x02000004`) targeting TBus `0x4010` rather than the no-op sink. The producer
(`WCWaitForAllDMAsToComplete`) sets the flag and `WCDmaTransfer` tests and clears it **[VENDOR]**.
Why the engine needs that block is **unknown**.

### 6.6.9 Defects in the vendor's own machine

Four are documented from the shipped RHEL3 object and are worth not reproducing **[VENDOR]**:

- interrupt-setup errors are swallowed, so a failed installation can leave close waiting forever;
- later initialisation failures do not unwind the DMA and interrupt state already established;
- one free path passes the wrong argument to the allocator's free routine;
- the descriptor-chain cleanup loop frees only the **head's** control-block memory, leaking the
  rest of a multi-object chain.

### 6.6.10 What a minimal ring actually needs

Everything above reduces, for a fresh driver, to:

1. coherent memory for control blocks and payloads (or explicitly synchronised memory);
2. `pci_set_master()`;
3. the start sequence of [§6.4.1](#641-start-on-an-idle-engine);
4. the append re-check of [§6.4.2](#642-appending-to-a-running-chain-and-the-patch-versus-completion-race);
5. the two-condition completion test of [§6.4.3](#643-completion-dequeue-is-not-transfer-end);
6. a handler that gates on any status bit or the summary bit, acknowledges with the enable byte
   preserved, and reaps.

Scatter-gather, strided modes, preamble memory, AGP, pause/resume and adaptive interrupts are all
optional; the reference driver ships none of them and runs the full GL stack.

---

## 6.7 The reference ring

### 6.7.1 Geometry and allocation

`drm-wildcat/wildcat_kms.h`:

```c
#define WC_RING_SLOTS		64
#define WC_RING_MASK		(WC_RING_SLOTS - 1)
#define WC_RING_SLOT_BYTES	(256 * 1024)
```

Constraints, enforced at build time: the slot count is a power of two (masked indexing) and all
control blocks fit **one page** — 8 KiB on this host, which holds up to 256 of them. The payload
slots are 64 separate coherent allocations of 256 KiB, 16 MiB in total; each slot's capacity is kept
under the vendor command-buffer threshold so one slot is never split by hardware
([§6.8.2](#682-strips-the-command-buffer-threshold-and-the-stall-it-avoids)). Allocation soft-fails:
if any of it fails the ring stays off and DMA falls back to the synchronous single-block path.

Separately, the synchronous path owns one page for its control-block chain (at most three blocks are
used) and a **2 MiB coherent bounce** (the same header):

```c
#define WC_DMABUF_SIZE	SZ_2M
```

2 MiB rather than 1 MiB because a 512×512 RGBA8 texture is exactly 1 MiB of texels and did not fit
alongside the command header — and 512×512 is one of the commonest texture sizes there is, so the
smaller bounce silently drew those textures untextured **[HW]**.

Ring depth is client run-ahead: every slot queued behind a held boundary is a frame's worth of CPU
work that can overlap the vertical-blank wait. At 64 slots a client queues about a frame ahead of
the engine; at 16, a draw-heavy benchmark filled the ring roughly 0.4 times per frame and slept
about 2.7 ms per frame in the hold wait **[HW]**. The cost of the deeper ring is only coherent
memory.

### 6.7.2 Reserve, build, append

The producer holds `dma_mutex` for the whole reserve-build-append cycle, so no other producer's words
can land inside a multi-block segment. Reservation reaps first and only then sleeps
(`drm-wildcat/wildcat_dma.c`, `wc_ring_reserve_locked()`):

- reap under the interrupt lock; if `head - tail < WC_RING_SLOTS` the slot is free;
- otherwise sleep in 10 ms slices on the ring wait queue (each wakeup reaps again, so one lost
  interrupt cannot manufacture a permanently full ring);
- if the ring is full because everything is queued behind a **held** boundary, wait up to 30 ms for
  the boundary to open and then force it;
- at 500 ms of wall clock, log the engine registers, count a timeout, and wedge the engine.

The comment on that last step is a design rule worth carrying: the loop must not `continue` past the
deadline check, because a hold that can never release would otherwise spin forever under the
producer mutex and starve the machine while the network stack still answers.

Append writes the block and either starts the chain (ring empty), or patches the predecessor and
re-checks (ring running), or only patches (a boundary is held). **Every ring control block carries
`CB_INT_EN`** — timely reaping is what keeps a 64-deep ring ahead of a multi-strip frame — whereas a
synchronous multi-block chain puts the bit on the terminal block only.

### 6.7.3 Reaping and restart

The reaper walks slots oldest-first and uses the vendor's own test: a slot is still executing if
`PY_DLA` points at its control block; otherwise the engine has advanced past it. At the end of a
chain it handles the late-link race from the reap side (`drm-wildcat/wildcat_dma.c`,
`wc_ring_reap()`):

```c
		if (nextcb == 0 && curcb == cb_bus) {
			u32 link = le32_to_cpu(wc->cbring[slot * WC_CB_WORDS + 7]);

			if (ctrl & WC_DMA_BUSY)
				break;
			if (link) {		/* engine parked before a late link */
				wc->ring_restarts++;
				writel(link, wc->regs + WC_DMA_NEXTCB);
				readl(wc->regs + WC_DMA_CTRL);
				writel(WC_DMA_GO, wc->regs + WC_DMA_CTRL);
				readl(wc->regs + WC_DMA_CTRL);
			}
		}
```

This is the vendor's restart path, reached from the reaper instead of from the producer. Restarts
are counted: in a sustained multi-strip hammer they are **zero** (the chain never drains empty); in
a lightly spaced run they were about 0.7 % of submissions **[HW]**.

Retiring a geometry slot publishes the source-consumed sequence
([§6.9.1](#691-two-sequences-source-consumed-and-render-finished)). The reaper runs from the
interrupt handler and from a process-context poll, so a missed interrupt costs latency, not
correctness.

### 6.7.4 The held boundary

A queued present is expressed as a **held boundary**: the display-select control block is built and
its slot reserved, but its predecessor's `linkAddress` is deliberately left zero, so the engine
executes everything before it and parks. The blanking-interval interrupt then issues the ordinary
start sequence of [§6.4.1](#641-start-on-an-idle-engine) — `PY_DCBA = 0`, `PY_DPA = 0`,
`PY_DLA = the held block`, GO — and *not* the reaper's bare link-and-GO kick: every release runs
against an engine the readiness test below has already shown parked, so the zeroing is safe, and the
queued present then uses exactly the same start form as the synchronous one
(`drm-wildcat/wildcat_dma.c`, `wc_ring_release_held()`). Anything appended after the boundary links
normally and therefore executes after the flip, which is what lets a present return immediately
without losing ordering.

Releasing the boundary requires a seven-term readiness test — two software conditions and five
register reads — because the earlier terms can all read idle while a rasterizer sweep is still in
flight (`drm-wildcat/wildcat_dma.c`, `wc_irq()`):

```c
				ready = wc->ring_held_flushed &&
					wc->ring_tail == wc->ring_held_pos &&
					!readl(wc->regs + WC_DMA_NEXTCB) &&
					!(readl(wc->regs + WC_DMA_CTRL) &
					  WC_DMA_BUSY) &&
					(readl(wc->regs + WC_STATUS) &
					 WC_STATUS_DONE) &&
					(readl(wc->regs + WC_PY_GRFSTAT) &
					 WC_GRFSTAT_IN_MASK) ==
					WC_GRFSTAT_IN_EMPTY &&
					(readl(wc->regs + WC_TC_STAT) &
					 WC_TC_STAT_IDLE);
```

Two of those reads are vendor drain semantics **[VENDOR]**:

- `PY_GRFSTAT`'s low ten bits are a **free-space** counter for the graphics input FIFO: `0x100` is
  empty and the value falls as the FIFO fills — hence the vendor's ubiquitous idle spin
  `(value & 0x3ff) != 0x100`. Bits 16..25 are the output-FIFO quantity in units of two words
  ([§2.3.4](02-register-map.md)).
- BAR1 `0x4010` is `TC_CSR`, the per-Tomcat status register; bit `0x4` means idle
  ([§2.7.1](02-register-map.md)). It is the last rung of the vendor's ladder, and it is the one that
  catches an in-flight sweep **[HW]**.

The presentation policy built on top of this — when a boundary may be released, what a late edge is,
and why a dropped frame beats a torn one — is [chapter 12](12-buffers-and-presentation.md).

### 6.7.5 Draining

`wc_ring_drain()` (`drm-wildcat/wildcat_dma.c`) reaps until the ring is empty **and** the engine is parked and not busy, then waits
for the raster operation to go idle. It refuses to touch registers on a wedged engine (see
[§6.5.4](#654-two-hard-rules)); a wedged engine cannot be drained by definition, and what actually
protects host memory in that case is clearing bus mastering immediately afterwards.

The wait is in two stages, and the discipline of each matters more than it looks.

**Stage one, the ring.** Reap until the ring is empty, the engine is parked and `WC_DMA_BUSY` is
clear:

```c
	deadline = ktime_add_ms(ktime_get(), 500);
	for (spin = 1; ; spin++) {
		...
		idle = wc->ring_head == wc->ring_tail &&
		       !(ctrl & WC_DMA_BUSY) && !nextcb;
		...
		if (spin < WC_DRAIN_SPINS) {
			udelay(10);		/* ~640 us of cheap polling */
			continue;
		}
		wait_event_hrtimeout(wc->ring_wq,
			READ_ONCE(wc->ring_tail) != tail || wc_engine_is_wedged(wc),
			min_t(ktime_t, remaining, ms_to_ktime(1)));
	}
```

The short spin comes first because the engine is normally within tens of microseconds of done by
the time anything drains it: in a measured 50 s of mixed drawing, 10011 drains needed **one** sleep
between them **[HW]**. Sleeping on the first poll instead costs every drain a wakeup, and the arms
that drain many times per frame lose 4–27% for it.

Past that budget the wait is long by definition, and then the CPU must be given back. The waitqueue
is woken by the IRQ reaper on every retired descriptor — every ring control block sets
`WC_CB_INT_EN` ([§6.3.2](#632-controlandtransfercount)) — with an hrtimer cap of one millisecond as
the missed-interrupt fallback. It is not decoration: about a third of those sleeps end on the timer
rather than on an interrupt.

That cap must be an hrtimer. An ordinary millisecond sleep here is a **ten** millisecond minimum at
the reference kernel's tick rate — longer than the frame the drain is waiting for. Every present
and every finish calls this, so the cost is per frame: with a client that does not wait after each
draw, a 4000-triangle frame takes 19.7 ms instead of 3.6 ms, and the difference is one sleep
**[HW]**. The deadline is real wall-clock time, not an iteration count.

**Stage two, the rasterizer.** A drained ring is not a finished frame
([§6.9.1](#691-two-sequences-source-consumed-and-render-finished)): source DMA retires long before a
large composite leaves the fragment pipeline, so the drain ends by waiting for `WC_STATUS_DONE`.
This is where a fill-bound frame's time actually is — in the same 50 s, 14.80 s of it **[HW]**.
Spinning through all of it at `udelay(1)` per microsecond made a compositor spend three quarters of
a CPU inside the submit ioctl while the engine, not the CPU, set the frame rate **[HW]**.

`WC_STATUS_DONE` carries no enabled completion interrupt here ([§6.5.1](#651-the-two-dma-sources)),
so there is nothing to sleep on and it has to be polled: `WC_ROP_SPINS` microseconds of `udelay(1)`,
which covers an ordinary 2D op outright, then `usleep_range()` between polls. With that, a
1920×1080 fill arm keeps its frame rate to within half a percent and its client's CPU time falls
from 15.0 s to 0.65 s for the same 15 s of drawing **[HW]**.

**Between the stages: a queued texture copy.** Stage two reads the Cougar, and the Cougar must not be
read while an engine texture copy executes ([§11.14.6](11-textures.md)). If a copy was queued on the
ring and has not been retired, the drain first runs the ordered flush/read render finish
([§6.9.1](#691-two-sequences-source-consumed-and-render-finished)). That finish completes only after
the copy has drained, so it is the copy's completion. It also lifts the IRQ deferral. If the finish
cannot run because the DMA engine is still busy, the drain returns without polling and queues a
retry. A drain therefore needs `dma_mutex`, even from the display pipe, because the finish uses the
dedicated control blocks.

Stage two does **not** wedge the engine when its budget runs out. The register poll it replaced
returned a failure the callers ignored, its real budget was seconds, and a wedge costs at best a full
re-initialisation and at worst a reboot ([§6.7.6](#676-wedge-detection-and-one-way-shutdown)); so it
warns, rate-limited, and proceeds. Stage one's 500 ms deadline does wedge, unchanged, and its warning names
the calling function.

Both stages re-test the wedge latch on every iteration, not only after sleeping: another thread can
wedge the engine while this one waits, and the register read is exactly the access that then takes
an unrecoverable bus-error trap ([§6.5.4](#654-two-hard-rules)).

The counters for both stages are in the shutdown summary and in `wildcat_state`
(`drain_spins`, `drain_sleeps`, `drain_poll_timeouts`, `drain_wait_ns`, and the `drain_idle_*`
set), which is how the split above is read off a run rather than guessed.

### 6.7.6 Wedge detection and one-way shutdown

Any timeout — synchronous kick, ring space, drain — wedges the engine. That is a **one-way** state:
new DMA, 2D and 3D work is rejected, held boundaries are dropped so their waiters do not sleep out
full timeouts, queued geometry jobs are given a terminal error, and every waiter is woken. The latch
does not distinguish the two failure classes of [§6.5.4](#654-two-hard-rules) — a timeout is the
usual way the *aperture-poisoning* class is first noticed, so from the latch onwards the driver
assumes the aperture may be dead and stops reading registers.

Before the latch, every wait that gives up records what the engine looked like:
`wc_stuck_snapshot()` reads the input FIFO (`PY_GRFSTAT`), both Tomcats' `TC_CSR` and
`LAST_VAL_HDR`, `CG_CSR` and `PY_CSR` through the guarded accessor `sparc64_readl_guarded()`, so a
unit that stopped answering returns an error instead of a deferred-error panic, and puts them in the
log and in the frozen DMA trace (`stuck`, `stuck-tomcat`). Four stalls read the first four
without a fault, two of them all seven **[HW]**; it is what showed that the 3D-to-2D stall of
[§5.14.3](05-2d-engine.md#5143-when-the-restore-runs) stops in the Tomcats, not the Cougar.

The wedge is also persisted in the device's own PCI configuration space, in the interrupt-line byte,
so a later module load refuses to bind instead of walking into a possibly poisoned aperture and
panicking. The marker values, the preflight rule and the two ways to clear a stale marker by hand
are [§1.10.7](01-hardware-overview.md).

Configuration space is the only safe aperture on a dead board: a configuration read of a
non-answering device returns `0xffffffff` instead of panicking — **dword reads only**, because the
byte and half-word paths on this architecture launder the value through an uninitialised local. A
board reset clears the marker; what recovers which kind of wedge is
[§3.14.8](03-probe-init-and-safety.md).

Teardown order is fixed and every step matters:

1. mark stopping, so new submissions are rejected;
2. cancel deferred work and wait it out;
3. take the producer mutex and drain the ring (skipped if wedged);
4. disable all enables and acknowledge every pending status bit;
5. write 0 to `PY_DMACSR` and poll busy clear;
6. **`pci_clear_master()`** — the hard safety boundary;
7. zero `PY_DLA`, `PY_DCBA`, `PY_DPA`;
8. synchronize the interrupt before the coherent memory is released.

Step 5 is an **[INFERRED]** stop, not a vendor-derived one: nothing in either vendor driver shows
that writing 0 to `PY_DMACSR` aborts or resets a transfer. Step 6 is what actually prevents the
board from following a stale control block into memory the kernel is about to reuse — a stale bus
master surviving teardown is the best explanation for delayed, unrelated kernel crashes observed
after old unloads **[HW]**. Note also that a PCI power-management reset is **not** an alternative:
on this board it leaves configuration space byte-identical, the chip stops answering MMIO, and the
next register read panics the machine **[HW]**.

The same quiesce runs at **probe entry**, before anything else is allocated: clear inherited bus
mastering and zero the four DMA registers immediately after mapping the register aperture. A warm
reboot does not reliably reset the DMA block, and the firmware leaves bus mastering **on**, so a
stale control block can otherwise scribble into memory the new driver has not even allocated yet
**[HW]**.

### 6.7.7 Two locks: the build and the engine

`dma_mutex` does two jobs at once:
- it is the **producer lock**: the 3D context (targets, preambles, the fast-clear tag, MSAA, the
  scanout lease), ring slot reservation and validation state;
- it guarantees that **nobody else drives the engine**.

The second job is what makes every producer wait while one holder waits for the GPU: a drain, a
render finish, a synchronous transfer. To be able to separate the two, the engine side has its own
lock, `engine_mutex` (`drm-wildcat/wildcat_kms.h`, `wc_engine_lock()`).

It is held across every use of the engine that needs the engine to itself:
- a ring drain (`wc_ring_drain()`), including the copy witness it may run;
- a dedicated control-block run (`__wc_dma_kick_wait_locked()`), which covers synchronous
  transfers, readbacks and the finish triplet of [§6.9.2](#692-the-render-finished-chain);
- a ring link: `wc_ring_append_ctrl_locked()` and the held boundary of
  [§6.7.4](#674-the-held-boundary);
- the 2D machine restore and the 2D PIO sequences that follow it;
- the board reinitialisation of the recovery worker.

The rules:
- **Lock order** is `render_target_mutex` → `dma_mutex` → `engine_mutex`, never the reverse.
- It is taken **inside** a `dma_mutex` section, at the start of that section's engine span. Taking it
  again from the same task is a no-op.
- `wc_dma_unlock()` ends the section and releases it, so a span always runs to the end of its
  section and no exit path can leak it. Every `dma_mutex` unlock in the driver goes through it.
- While `dma_mutex` still serializes every producer, the engine lock **never contends**. Adding it
  changed no behaviour.
- The engine primitives listed above **assert** it. A miss is counted in `wildcat_state`
  (`engine_lock … engine primitives ran without it`) and warned about once, never fatal.

Deliberately outside it, and outside `dma_mutex` too:
- GSR writes and `wc_rop_wait()` on the display-enable path (the modeset and its fast clear);
- the VRT interrupt's release of a held boundary, and `wc_swap_release_hold()`. Both run under
  `irq_lock`, only at a quiesced boundary.
- The MISR reader and the debugfs engine dump take `dma_mutex` only by `trylock`. A split that lets
  producers run while another task holds the engine has to give these readers an engine `trylock`
  as well, because the Cougar answers no read while it waits.

---

## 6.8 Scanout over DMA

### 6.8.1 The host-to-framebuffer image-write primitive

Uploading host pixels into the framebuffer is not a memory-to-memory DMA: it is a 2D command with
the pixels **inlined after the primitive word**, so it rides the ordinary command-FIFO path, and the
vendor DDX builds the identical sequence **[VENDOR]**. Three packets go out back to back: a
seven-word ROP load (`WC_CG_LOAD(0x63, CG_DLCTRL)` = `0x63004000`, value `0x00330000` = copy), a
seven-word plane-mask load (`WC_CG_LOAD(0x63, CG_IMGWRTMASK)` = `0x63008000`), then the image-write
packet — header `w * h + 7`, primitive word `0x31701080`, `(y << 16 | x)`, `(h << 16 | w)`, `w * h`
pixel words, closing envelope. The exact word sequence is [§5.10.1](05-2d-engine.md), and the
plane-mask rule that makes every X-facing writer carry `0x00ffffff` rather than a full word — the
alpha plane belongs to the GL stack — is [§5.7.2](05-2d-engine.md). The reference builder is
`wc_image_write_hdr()` / `wc_build_image_write()` in `drm-wildcat/wildcat_dma.c`.

What matters here is the transport: the whole three-packet sequence, pixels included, is **one DMA
payload to TBus `0x6000`**, built into a ring slot by the CPU. The pixels are verbatim 32-bit words
in the aperture's red-low order, converted during that build; nothing converts them on the way in.
The destination is the engine's current surface, and the caller must have restored the 2D machine
state through the programmed-I/O port before the payload is submitted, because the DMA'd packet
assumes it.

### 6.8.2 Strips, the command-buffer threshold, and the stall it avoids

One image-write command must stay under a hard limit (`drm-wildcat/wildcat_dma.c`):

```c
#define WC_IMGWR_MAX_WORDS	0x17f3c		/* 98108 words ≈ 384 KB */
```

That number is the vendor DDX's own command-buffer threshold **[VENDOR]**. Above it the engine
**stalls** — the control register sticks at `GO|BUSY`, the completion never arrives and the display
freezes **[HW]**. A ring slot is 256 KiB, comfortably below it, so a strip is never split by
hardware.

Size is not the whole story. Rapid *stop-start* submission of many strips stalls the engine well
below that limit too: a full-frame flush is roughly 22–32 back-to-back strips, and under that
succession one strip's transfer wedges, with every following one failing. It is not size-driven (a
91 KiB strip stalled where a 79 KiB one was fine) and it is not the engine drain **[HW]**. A chained
ring avoids it: the engine walks one continuous chain instead of being restarted per strip.
Measured that way, roughly 2275 strips went through with zero stalls, zero timeouts, zero missed
interrupts, landing byte-exact at every sampled column **[HW]**.

The ring flush therefore takes the producer mutex, drains the ring and restores the 2D machine state
once up front — which is what serialises it against a held boundary and against queued 3D, and what
makes the DMA'd packet legal at all — then splits the damage rectangle into whole-row strips sized
to one slot, converts each strip's pixels into the aperture's red-low order in its slot with the
CPU, appends every strip without waiting, and **drains again at the end of the flush**
(`drm-wildcat/wildcat_dma.c`, `wc_flush_rect32_dma_ring()`). Strips pipeline within a flush; flushes
are separated by that closing drain, so a following flush cannot recycle a slot whose read is still
in flight — a compositor doing rapid full-window redraws outruns fully-asynchronous reuse **[HW]**.

### 6.8.3 Measured throughput, and the CPU fallback

A full-frame 1920×1080 update takes about **790 ms** through uncached CPU stores to the aperture and
about **48 ms** through DMA image-write — roughly sixteen times faster. Each uncached 4-byte
aperture write costs about **380 ns**, an uncoalesced PCI transaction apiece **[HW]**.

On the DMA path the CPU's share is the conversion of each strip into its slot, and that is bound by
memory latency, not arithmetic: the shadow was written by X a window or a frame earlier and the ring
cycles 64 slots of 256 KiB, so both the source and the destination are cold. `wc_fb_row_to_dma()`
(`drm-wildcat/wildcat_kms.h`) therefore decides the format once per row, reads the source two pixels
per 64-bit load and prefetches both streams one 256-byte step ahead, once per 64-byte line — the
source with the kernel's `prefetch()` (`#one_write`, into L2; a read prefetch on UltraSPARC III fills
only the FP-side prefetch cache) and the slot with `prefetchw()`. A prefetch never faults, so running
past either buffer is harmless. Measured in the X server under a scripted window drag, the
conversion costs **8.3 ns per pixel** — about 17 ms of CPU for a full 1920×1080 frame **[HW]**. All
scanout paths (ring, synchronous, CPU) and the 2D upload ioctl share the helper.

Both paths survive as runtime alternatives: `dma_scanout=0` selects the CPU copy, `dma_ring=0`
selects the synchronous per-strip DMA path (which is correct for isolated single-strip updates and
is the one that stalls on multi-strip flushes). The X server's accelerated upload rides the same
kernel image-write path and keeps an exact shadow mirror as its fallback
(`xorg-video-wildcat/src/wildcat_exa.c`); see [chapter 5](05-2d-engine.md) and
[chapter 13](13-linux-reference-drivers.md).

---

## 6.9 Ordered jobs: geometry, textures, readbacks

### 6.9.1 Two sequences: source-consumed and render-finished

The driver publishes **two** monotonic sequences per device, and the distinction is the single most
important semantic in this chapter (`drm-wildcat/wildcat_kms.h`):

```c
	u64 submit_seq_next;		/* last assigned submit sequence (0 = none) */
	u64 submit_seq_dma_done;	/* last source-buffer-reusable sequence */
	u64 submit_seq_render_done;	/* last fragment-drained sequence (FINISH) */
```

- **source-consumed** advances in the ring reaper when a job's terminal control block has been
  consumed. It means the kernel-owned source slot may be reused. It does **not** mean the geometry,
  fragment and resolver stages have finished the draw.
- **render-finished** advances only from an explicit finish operation, or from a display-target swap
  at the moment its held boundary is actually released — never from a raw DMA interrupt.

Both vendor stacks expose exactly the same boundary: DMA consumption is proved as a host ownership
event in Solaris and RHEL3, while "the resolver has finished the draw" is not implied by it
**[VENDOR]**. The wait interface selects between them with one flag (`DRM_WILDCAT_WAIT_RENDER`),
polls the ring once even for a zero timeout so a lost final interrupt cannot hide an
already-consumed block, and then sleeps in 10 ms slices up to a 10 s cap.

### 6.9.2 The render-finished chain

The stronger boundary is an **ordered dependent read**: a broadcast fragment-flush request followed
by a device-to-host read whose bytes the engine can only produce after the preceding fragment work
has drained. That is the vendor's own shape — the Solaris GL flush-and-sync path appends a
seven-word flush trailer and then, in its stronger variant, performs a 1×1 read-back through the
same ordered path **[VENDOR]**. The reference chain (`drm-wildcat/wildcat_dma.c`,
`wc_3d_render_finish_locked()`):

```c
	wc_dma_build_cb(cb0, wc->dmabuf_bus,
			command_words * sizeof(__le32),
			WC_TBUS_FIFO, 0, cb1_bus);
	wc_dma_build_cb(cb1, wc->dmabuf_bus + WC_FINISH_DRAIN_OFFSET,
			sizeof(*drain), WC_TBUS_DB_READ,
			WC_CB_READ | WC_CB_INT_EN, 0);
```

The landing word is poisoned before the chain runs, and the interrupt is enabled only on the read
block. `wc_3d_render_finish()` drains the ring first, reasserts the main graphics-subsystem routing
word — the all-rasterizer route built at probe, `CG_GSR` ([§1.8.1](01-hardware-overview.md)) — runs
the chain, and only then advances the render-finished sequence.

The same rule applies to reading pixels: **a drained ring is not a finished frame**. Colour readback
must therefore be an ordered engine read through the same FIFO as the draws. Draining the ring and
then reading the aperture with the CPU returns stale pixels: on the fourth full-screen quad of a
read-stress test it returned the **third** quad's colour **[HW]**. The display signature changed on every iteration, so the
pixels were landing — only the reader was wrong. `wc_color_readback_locked()`
(`drm-wildcat/wildcat_dma.c`) is the three-block chain of [§6.4.5](#645-multi-block-chains-command-ordered-read-close), tiled over at
most 32 rows at a time (`WC_READBACK_MAX_HEIGHT`, width up to 2048), with the rows flipped on the
way out because the engine's origin is the lower edge.

### 6.9.3 Texture upload as ring jobs; readback as a drained chain

The two directions are deliberately asymmetric.

**Upload** is appended to the ring as an ordered segment — open, chunks sized to a slot, close — all
under the producer mutex so no other producer's words land inside it, and the ioctl returns without
waiting. It therefore sits behind the draws already queued and ahead of those that follow, which is
the ordering a drain would otherwise have to buy. Appending the upload instead of draining and
transferring synchronously is worth about 15 % on a texture-heavy game (33.6 → 38.7 fps) and cuts
its kernel sleeps from about 200 per 12 s to 3 **[HW]**. If a segment is left open by an error
mid-way the driver wedges the engine rather than let a later draw discover a broken texture
machine.

The vendor's own segment split is the model: the first segment carries the command header plus as
many texels as fit and each further segment is one bare envelope word plus more texels, with no
second header — the map's configuration and address are established once
(`C3RestoreMap`) **[VENDOR]**. The vendor splits at its 22-bit segment count; the reference driver
splits at the slot or bounce size, and the protocol is the same either way.

**Readback** keeps the drained synchronous three-block form (commands → device-to-host read →
close). Both directions share one ceiling (`drm-wildcat/wildcat_kms.h`):

```c
#define WC_TEX_CHUNK_TEXEL_BYTES	(WC_DMABUF_SIZE - 0x100 - 0x200)
#define WC_TEX_MAX_READBACK_BYTES	WC_TEX_MAX_TEXEL_BYTES
#define WC_TEX_MAX_TEXEL_BYTES	(2048u * 2048u * 4u)
```

A map that fits the bounce, less the command header and close tail, is read in one device-to-host
transfer; a larger one is received through a chain of bounded coherent receive buffers, the save
command itself still naming the whole map. An upload streams. Either way the bound is what the
sampler's configuration word can describe.

### 6.9.4 Framebuffer-memory transfers and their packet window

The Solaris power-management path stores and restores framebuffer contents with the engine rather
than by CPU-reading the aperture, and the reference driver ports that framing as a bounded
diagnostic interface. Opcode `0x59` stores graphics memory to the host; opcode `0x58` restores it
from address/data pairs terminated by `0xffffffff` **[VENDOR]**.

The engine address is not a linear aperture offset — address bits 28..31 select one of four engine
regions per Cougar (`drm-wildcat/wildcat_dma.c`):

```c
static u32 wc_fb_engine_address(u32 region, u32 word_offset)
{
	return BIT(28u + region) | word_offset;
}
```

and each transfer is routed to one Cougar with a pipeline-routing word plus a load-routing mask
(`drm-wildcat/wildcat_dma.c`, `wc_fb_route_words()`):

```c
	*route = 0x54ff0000u | (mask << 8) | mask;
	*mask_word = 0x5c000000u | mask;
```

The accepted transfer domain is exactly the vendor producer's, and one restriction beyond it is
hardware-proved (`drm-wildcat/wildcat_kms.h`):

```c
#define WC_FB_MIN_TRANSFER_WORDS 0x00000200u
#define WC_FB_MAX_TRANSFER_WORDS 0x00002000u
#define WC_FB_WORD_ALIGNMENT     0x00000800u
#define WC_FB_ADDRESS_WINDOW_WORDS 0x00010000u
```

512 words is the vendor's 8 KiB allocation quantum after it is split over the four regions; 8192
words is the vendor's chunk limit; offsets are `0x800`-word aligned. **A single packet must not
cross a 65536-word address window**: bisection showed the same transfer succeeding on both sides of
such a boundary and failing across it **[HW]**. The cause is unexplained.

### 6.9.5 The client-side command arena

The GL client's half of the ordering contract is a **circular word arena**, not a buffer
(`mesa/src/gallium/drivers/wildcat/wildcat_cs.h`):

```c
#define WILDCAT_CS_MAX_WORDS 32768u
#define WILDCAT_CS_ARENA_MAX_WORDS (1024u * 1024u / 4u)
#define WILDCAT_CS_FENCES 256u
```

Each submission takes exactly the words it needs, and a fence FIFO of 256 `(end position, sequence)`
pairs records which source-consumed sequence owns which span. A stall happens only when the write
cursor laps the engine; with typical streams of about 1200 words a 1 MiB arena holds more than a
frame's worth. The reservation waits only for the newest span it is about to overwrite, since
sequences are monotonic, so it costs at most one wait call — normally returning immediately.

A ring of whole command buffers does not work: every submission needs a maximal slot, so 1 MiB buys
eight of them, one lap is eight submissions, and 94.8 % of submissions stall **[HW]**. Sizing the
reservation to the actual stream is the point. The environment variable `WILDCAT_CS_ARENA_KB` sizes
the arena at run time (default 1024, clamped between one maximal stream and 1 MiB);
`WILDCAT_CS_ARENA_KB=128` shrinks it to exactly one maximal stream, which reproduces the
one-submission-at-a-time rendezvous for an A/B on a single build.

There is deliberately **no wait after a submission**. Every kernel operation that must observe queued
draws drains the ring itself, and the arena's own reuse is fenced per span.

The kernel caps one draw at a ring slot minus its own privileged prefix
(`drm-wildcat/wildcat_main.c`):

```c
#define WC_SUBMIT_MAX_WORDS	((WC_RING_SLOT_BYTES / 4) - \
				 WC3D_MAX_DRAW_PREFIX_WORDS)
```

The prefix is dominated by a 1871-word first-use context block ([chapter 8](08-command-stream.md)), so the
usable ceiling is about 63 500 words, reported to userspace as `max_command_bytes`.

---

## 6.10 Host memory rules on this platform

### 6.10.1 Coherent allocations, no swap, and the bus-master lifetime

All engine-visible host memory in the reference driver is coherent (`dma_alloc_coherent`) with a
32-bit mask, written little-endian, and ordered with plain memory barriers — a store barrier before
the engine can fetch a chain, a DMA read barrier after a device-to-host completion. The vendor x86
path instead flushes host caches before a transfer (a per-line store-fence loop, or a whole-cache
writeback-invalidate with an SMP broadcast, exposed as the `FLUSH_CPU_CACHES` request flag); on this
coherent host no equivalent is needed **[VENDOR]**.

The lifetime rule is absolute: **no coherent buffer may be freed while bus mastering is on**. That
is what fixes the ordering of teardown in [§6.7.6](#676-wedge-detection-and-one-way-shutdown).

### 6.10.2 Virtual-cache aliasing: read through the mapping that wrote

The host's D-cache indexes on virtual bits above the page offset, so two virtual mappings of one
physical page are two different cache sets. When the kernel read a client's command buffer through
its own mapping while the client wrote through another, it intermittently validated a word the
client never wrote — captured twice as a vertex float and a vertex-mode word from an **earlier trip
around the client's ring**, where a fixed header should have been **[HW]**.

Measured failure rates over 40 runs of the same test make the mechanism unambiguous — with no
effective flush, the alias choice only decides *which* stale data is read:

| Variant | Failures | GL clients |
|---|---|---|
| per-page flush + second kernel mapping | 4 / 40 | fine |
| per-page flush + linear kernel mapping | **39 / 40** | fine |
| per-range cache invalidate | 0 / 40 | **time out** |
| copy from the client's own address | **0 / 40** | fine |

Both flush-based fixes are traps **[HW]**:

- the per-page flush is a **no-op** for a kernel reader of shmem-backed pages: it flushes only when
  the folio's mapping is mapped, and otherwise defers to a *user* page-fault path that never runs
  for a kernel reader;
- the per-range invalidate is correct but issues one store-and-barrier per 32-byte line on a path a
  game takes hundreds of thousands of times per demo — every GL client timed out.

The fix is to remove the second alias: copy from the client's own address. That is coherent **by
construction**, because it is the very alias whose stores are being observed. The uAPI field is
`drm_wildcat_submit::commands` — a plain user pointer to `command_words` little-endian words in the
calling process's own address space, not a buffer-object handle — and `drm-wildcat/wildcat_drm.h`
records the reasoning at the field itself. The trust boundary is unchanged: the copy is
bounds-checked, the copy is validated, and the engine executes that same copy from a kernel ring
slot, never client memory.

Cache-colour congruence cannot be arranged as an alternative **[INFERRED]**: the shared-mapping
alignment quantum is 16 KiB, giving exactly two colours — one fixed by the buffer's mapping offset
and one by each page's physical address — and the backing pages are physically scattered, so no
single base address can make them agree.

### 6.10.3 The same hazard on the scanout path, and the mapping that cures it

The submit path could remove the second alias by copying from the client's own address. The scanout
path cannot: the pixels belong to a GEM object the X server writes through its own cached mapping,
and the display code has to read them from the kernel. `drm_gem_shmem_vmap()` is free to pick the
opposite cache colour, so a small damage upload reads **stale pixels** — old cursor or glyph bytes
— and both the CPU copy and the DMA image-write faithfully reproduce the stale read **[HW]**.

The reference driver gives scanout readers a second, read-only mapping with different cache
attributes, built once per object and kept for its lifetime
(`drm-wildcat/wildcat_gem.c`, `wc_gem_scanout_read_map()`):

```c
	prot = __pgprot(pgprot_val(PAGE_KERNEL) & ~_PAGE_CV_4U);
	map = vmap(shmem->pages, obj->size >> PAGE_SHIFT, VM_MAP, prot);
```

Clearing **CV** while leaving **CP** set means reads are cached physically rather than virtually, so
they cannot see a stale virtual alias. The mapping is never written through, and it takes its own
page pin (`drm_gem_shmem_pin_locked()`) so it stays valid after the atomic state's ordinary vmap is
released; both are dropped when the object is freed.

It is deliberately narrow, and returns `NULL` — meaning *use the standard mapping* — in three cases:
a host that is not sparc64, a sun4v host (`tlb_type == hypervisor`, whose caches are physically
indexed), and an imported dma-buf, whose mapping and cache policy belong to its exporter. The
display path treats `NULL` as "nothing special to do" and only substitutes the pointer when one
came back:

```c
/* drm-wildcat/wildcat_display.c */
	source = wc_gem_scanout_read_map(state->fb->obj[0]);
	if (IS_ERR(source)) { ... return PTR_ERR(source); }
	if (source)
		iosys_map_set_vaddr(&shadow->data[0],
				   (void *)source + state->fb->offsets[0]);
```

The hook that makes this possible is `.gem_create_object = wc_gem_create_object` in the
`drm_driver`, which wraps the shmem object in a driver structure carrying the extra mapping.

**The rule for a port.** On a virtually-indexed-cache host, *every* kernel reader of pages a client
writes needs either the writer's own mapping or a mapping whose attributes make the read coherent.
Per-page cache flushing is not a third option: as [§6.10.2](#6102-virtual-cache-aliasing-read-through-the-mapping-that-wrote)
shows, it is a no-op for a kernel reader of shmem pages.

### 6.10.4 Page-align hot buffers

A hot store stream into a page-aligned buffer is materially faster than into a plain 16-byte-aligned
allocation. Interleaved medians of a command-stream build-and-convert probe, 4000 triangles, three
repetitions of at least ten seconds **[HW]**:

| Arena | Frame medians | Share of the frame in the convert-and-store stage |
|---|---|---|
| plain allocation, 16-byte aligned | 4.797 / 4.552 ms | 39.5 % / 38.5 % |
| 8 KiB-aligned allocation | **4.300 / 4.066 ms** | 29.3 % / 29.7 % |
| memory-mapped buffer object (page-aligned) | 4.235 / 4.167 ms | 27.9 % / 29.4 % |

That is about 10 % of whole-frame time, and about **50 % more time inside the stage itself**
(≈1.90 ms against ≈1.26 ms). A memory-mapped buffer object matches page-aligned plain memory within
noise — the mapping is not magic, it is merely page-aligned for free.

Per-frame L1 store misses (220.7k against 218.5k), last-level cache misses (19.3k both) and TLB
misses are **the same** between the two arms, so the cost is **stall cycles on the store stream, not
extra memory traffic**. The microarchitectural cause is unproved and is deliberately not guessed
at.

Practical consequence: any buffer a client streams command words through must be page-aligned. If
the client's arena is ever converted away from a mapped buffer object, it must use an aligned
allocation, not plain `malloc()`.

### 6.10.5 Payload lifetime versus slot reuse

Because the engine reads the kernel's slot and not the caller's memory, a caller's source may be
freed as soon as the append returns — the damage flush says so explicitly. What may **not** happen is
reusing a *slot* before its control block retires. Three mechanisms enforce that, and all three are
needed:

- reservation waits for a free slot (bounded, then wedges);
- the reaper refuses to retire the terminal block while busy is set;
- a flush drains before returning, so a later flush cannot recycle a slot under an in-flight read.

---

## 6.11 Device memory

### 6.11.1 Apertures and fitted capacities

Three memories, hardware-proved rather than inferred **[HW]**:

| Pool | Fitted | Host visibility |
|---|---|---|
| Framebuffer (DDR) | 128 MiB | BAR0, but CPU decode is descriptor-gated |
| Texture | 128 MiB per Cougar × 2 = 256 MiB fitted; 128 MiB useful mirrored | none — engine only |
| Display-list | 32 MiB | BAR2, plain memory |

Each figure was proved by writing a unique address-dependent pattern to every tested word, reading
the complete span back, rejecting aliases and restoring the original contents byte-exact before any
timing **[HW]**. Measured transfer rates, counting payload once:

| Path | Upload | Download |
|---|---|---|
| framebuffer, all eight Cougar/region routes | ≈ 112 MB/s | ≈ 110 MB/s |
| texture, either bank | ≈ 217 MB/s | ≈ 218–230 MB/s |
| display-list aperture, CPU `memcpy` | ≈ 327 MB/s | ≈ 17 MB/s |
| theoretical bus ceiling | 528 MB/s | — |

The framebuffer and texture figures include the ioctl, the kernel bounce copy, the engine packet and
the completion wait. Note the display-list aperture's extreme read/write asymmetry: it is a
write-mostly memory from the CPU's point of view.

The reference driver maps only **two** apertures — the register block and the framebuffer aperture.
BAR2 is not mapped at all.

CPU access to the framebuffer aperture decodes only inside the planes, inside the desktop
rectangle and below the FB_INVALID base ([§1.5.2](01-hardware-overview.md)); that is an
addressing rule, not a capacity claim. The reference driver's mode check requires the whole plane
ladder of a mode to fit the aperture ([§14.5](14-porting-guide.md)).

### 6.11.2 The display region map

At mode set the driver installs seven consecutive 4 KiB-aligned spans from the aperture base,
reproducing the vendor's layout exactly (`drm-wildcat/wildcat_modeset.c`):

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

The stride is the width rounded **up** to a power of two — `stride = 1 << ceil(log2(width))`, so a
1024-pixel width keeps a 1024-pixel stride and 1280 and 1920 both give 2048. The hardware forces it:
`CG_DIRECT_ACCESS_CONFIGURATION` (BAR1 `0x8074`, the reference header's `WC_CONFIG`) encodes the
stride as `log2(pixels)` in an exponent field, so no other value is expressible. IMAGE and DEPTH
occupy four bytes per pixel; OVERLAY, STENCIL and INVALID one. The stride rule in full, the register
writes and the display semantics are [§4.3.1](04-display-and-modeset.md) onwards.

### 6.11.3 The tiled render-target reservation

Everything the 3D engine renders into is one kernel-owned reservation placed **above every
programmed display span** and bounded by the aperture size (`drm-wildcat/wildcat_3d_bootstrap.h`,
`wc3d_plan_target()`). The allocation quantum is a tile:

```c
#define WC3D_TILE_BYTES			0x4000u
```

16384 bytes **per tile** is proved two independent ways from the vendor's own size helpers, and
corroborated by a sample-size helper that multiplies by `0x4000` single-sample and `0x8000`
multisample **[VENDOR]**. The tile's *pixel* geometry is **[INFERRED]**: the allocation arithmetic
(`+0x1f >> 5` in both the vendor's helpers and this driver's) implies 32 per-Cougar-share pixels by
32 lines, which would make the per-pixel storage 16 bytes — but the vendor's own framebuffer blit
helper advances x by `0x40` per tile, and that factor of two is **unresolved**. Nothing in the
vendor code states a bytes-per-pixel figure.

The arithmetic, per Cougar (same header):

```c
	per_width = (width + num_cougars - 1) / num_cougars;
	pitch32 = (per_width + 31) >> 5;
	pitch64 = (per_width + 63) >> 6;
	rows = (height + 31) >> 5;
	color_per_cougar = pitch32 * rows * WC3D_TILE_BYTES;
	accum_per_cougar = pitch64 * rows * WC3D_TILE_BYTES;
	total = (color_per_cougar + accum_per_cougar) * num_cougars;
```

So the reservation is a colour half and an accumulation half, the latter at half the horizontal tile
pitch, contiguous, with accumulation starting at the first tile after colour. The reservation base
must be `num_cougars * 0x4000`-aligned and each per-Cougar offset `0x4000`-aligned.

**The address a render target hands the engine is not an aperture address.** It is a per-Cougar byte
offset shifted right by 14 — a per-Cougar *tile index* measured from the start of the framebuffer
aperture — packed with the pitch (same header, `wc3d_rebase_target()`, which `wc3d_plan_target()`
tail-calls):

```c
	target->pixel_pitch_base = (target->pitch32 << 16) |
		(wc3d_u32)(per_cougar_offset >> 14);
	target->accum_pitch_base = (target->pitch64 << 16) |
		(wc3d_u32)accum_base_tile;
```

The display block's buffer bases, by contrast, are physical aperture addresses
([§6.11.2](#6112-the-display-region-map)). **The two encodings must never be mixed**; both pitch and
tile index are bounded to 16 bits. The multisample store uses the same tile size and adds a top bit
to its base word. Accumulation and multisample semantics are
[chapter 10](10-fragment-pipeline.md).

### 6.11.4 The vendor on-card allocators

Two vendor allocators manage the same aperture, and a port that needs dynamic on-card allocation
should copy one of them rather than invent a third.

The **Solaris** allocator is one resource map per pipe over the whole aperture. Allocations are
per-Cougar sizes that must be 8 KiB-aligned in total, and the value handed back is the global byte
offset divided by the Cougar count **[VENDOR]**.

The **Linux vendor** allocator is a different shell over the same idea, and its structures are
declared by a header shipped with the RHEL3 driver package (`bufmgt.h`) **[VENDOR]**. Its units are
tile indices, not bytes:

- an address-ordered node list plus a free list kept ascending by size, and smallest-fit allocation
  — the search takes the first free node at least as large as the request;
- a **fixed** zone, for things handed out as hardware pointers (the scanout buffers), carved from
  the **low** tile indices of the managed range; and a **movable** zone, for anything reachable only
  through a handle (textures, back, depth, stencil), carved from the **high** end of whichever free
  block the search chose. The shipped header's comment describes the fixed zone as allocated "from
  the top of memory"; the directions given here are what the code does;
- an **on-demand** compactor — run only when an allocation cannot be satisfied — which migrates the
  movable blocks upward one at a time, each move followed immediately by its own callback;
- a reset that tells every owner its memory is lost.

The two callback messages are literally `MEMORY_LOST` (on a resolution change) and `BASE_MOVED`, and
**both carry the allocation's handle, not an address** — the owner re-learns its base by calling the
allocator's handle-to-base map routine, which is exactly what the vendor's own accumulation-buffer
callback does **[VENDOR]**. The handle table is eight buckets, which is adequate because every
lookup is on an allocation path, never on a per-draw path.

The reference driver implements neither: it takes one static reservation at mode set and re-plans it
on a mode change.

### 6.11.5 Texture memory: blocks, banks and the mip-level alternation rule

Texture memory is a **separate address space with no base**: the vendor seeds each Cougar's free list
with one extent covering `size >> 11` blocks and never adds an aperture offset anywhere in the path
**[VENDOR]**. A bad texture address therefore cannot reach the framebuffer.

```c
/* drm-wildcat/wildcat_kms.h */
#define WC_TEX_BLOCK_BYTES_LOG2	11
#define WC_TEX_BLOCK_ADDRS	0x200u	/* 2048 bytes / 4-byte address unit */
```

One allocator block is **2048 bytes**, and the address field counts **4-byte units**, so a block is
`0x200` address units; both facts are pinned by the vendor free-list routines, which compute
`blocks * 0x200 + address` throughout **[VENDOR]**. Splitting is at plain block granularity from
either end and freeing coalesces against both neighbours. For an RGBA8 2D level the block count is
`ceil(w/16) * ceil(h/32)` — 16 × 32 × 4 bytes is exactly one block.

**Banks.** Each Cougar's 128 MiB is two 64 MiB banks. **Address bit 31 selects the bank and bits
30:0 are a bank-local dword offset**, so bank 1 begins at hardware word `0x80000000`, not at a
linear half-span offset. The Solaris allocate/free pair closes the encoding in both directions: it
stores `bank-local offset | (bank << 31)` and, on free, extracts bit 31 and masks it off
**[VENDOR]**. The generic RHEL3 allocator instead marks addresses at or above a wrap threshold with
bit 31 while *retaining* the linear offset in the low bits; that malformed form is what made
high-bank sampling fail while upload and readback passed **[HW]**. The board-specific encoding wins.

The reference driver keeps a linear address internally (so indexing and coalescing stay simple) and
converts at the interface boundary (`drm-wildcat/wildcat_main.c`):

```c
static u32 wc_tex_encode_address(const struct wildcat_device *wc, u32 logical)
{
	if (wc->tex_wrap_bit && logical >= wc->tex_wrap_bit)
		return 0x80000000u | (logical - wc->tex_wrap_bit);
	return logical;
}
```

`tex_wrap_bit` is one bank's span in dword units, computed as `(bytes >> 11) << 8` — the same
expression the vendor's texture machine uses for its address wrap bit **[VENDOR]**.

Pool size comes from a board strap nibble at BAR1 `0x32e0`, decoded exactly as the vendor DDX
decodes it ([§1.5.3](01-hardware-overview.md)). A nibble the driver does not recognise falls back to
the **smallest size the vendor DDX can report**, 16 MiB (`WC_TEX_POOL_BYTES_MIN`, halved again in
the `tex_upper_half=0` recovery mode), rather than to a guessed capacity — so an unknown board still
gets a working pool and no address can be handed out past the end of the smallest board this driver
could be running on. The bank wrap bit is computed from the same fallback, so an unknown strap can
never turn the upper bank into an unflagged linear address. In the mirrored allocation mode the
driver uses, one allocation is tracked once and its texels are broadcast to both Cougars at the same
address, so the useful resident set is 128 MiB while the fitted aggregate is 256 MiB.

**The mip-level bank rule.** Consecutive mip levels must be placed in **alternate banks**. That is
the vendor's own placement rule: its per-level allocator hands the previous level's masked address
to the free-list search, which *prefers* a block whose masked address differs — an exact-size
non-matching block wins immediately and a matching one is only the fallback **[VENDOR]**. The reason
is visible in the fill rate: a trilinear *minification* fetch reads two levels, and with every level
in one bank it fills at **67 Mpixel/s** against ≥ 236 Mpixel/s for every other filter combination;
with levels alternating it fills at **157 Mpixel/s**, 2.35× **[HW]**. On a texture-heavy game the
placement is worth +18–24 % (30.6 → 36.1 and 31.0 → 38.4 fps) and takes the present-time engine
drain from 8.6 ms to 2.7 ms **[HW]**.

The allocation interface therefore carries the mip level, and the allocator best-fits inside the
preferred bank's part of each free extent, carving at the bank boundary when an extent straddles it
and falling back to a plain packed-low fit when that bank is full (`drm-wildcat/wildcat_main.c`,
`wc_tex_pool_take()`). The preferred bank is `level & 1`.

Two traps when measuring this **[HW]**: a benchmark needs a **fresh pool per arm**, because after one
run frees a couple of thousand allocations the free list is fragmented across both banks and even
the packed-low arm alternates by accident; and the game's own configuration file archives the
texture-filter mode, so an arm that does not set it explicitly may not be trilinear at all.

Residency, binding and the sampler's view of these addresses are [chapter 11](11-textures.md).

### 6.11.6 The engine-region view of framebuffer memory

Framebuffer memory as the *engine* addresses it is not the linear aperture: it is
**2 Cougars × 4 regions × a 16 MiB address period per region = 128 MiB**. All eight routes hold
distinct data simultaneously, which is what makes the total physical rather than aliased, and
`C0/R0/0x400800` was shown to overwrite and read back exactly at `C0/R0/0x800` **[HW]**. A capacity
walk therefore starts at the vendor's first non-zero word address and walks exactly one rotated
period, so every physical word appears once.

### 6.11.7 Display-list memory and direct-burst memory

In the Solaris driver's vocabulary the on-board display-list aperture and dynamically allocated host
DMA memory are **different things**, and the names are easy to confuse: the on-board BAR is carved
into fixed command-buffer slots, while the host allocation is a reusable 128 KiB DMA buffer
**[VENDOR]**.

The on-board pool is 255 slots of `0x20000` bytes plus `0xc0` of per-slot overhead — a `0x200c0`
stride — giving 31.875 MiB of usable command payload out of the 32 MiB aperture **[VENDOR]**.
Whether it would make a faster submission source than coherent host memory is an open question: it
is measurably faster to *write* from the CPU, but using it requires mapping the aperture, slot
ownership, completion integration, and proof that the DMA engine accepts those source addresses.

**Direct-burst memory** is the same on-card pool seen from the DMA engine: it has its own
control-block selector bit (`DB_MEM_SEL`), its own memory type in the descriptor dump, and its own
error interrupt, and the vendors' own field names put it behind BAR2 — the Solaris driver sizes
BAR2 and carves its command-buffer slots from it, and the RHEL3 DDX derives a
DirectBurst size from `PY_SDRAMCSR` that equals BAR2's length ([§1.5.4](01-hardware-overview.md))
**[VENDOR]**. The Linux vendor object lays out 72 fixed request-buffer strides over the
direct-burst size — six of `0x30000` bytes then 66 of `0xc000` — and exposes the remainder as a
4 KiB-rounded first-fit allocator **[VENDOR]**; in both vendor stacks, then, the pool holds request
buffers. But in the shipped RHEL3 object the direct-burst *mapping* entry points are two-instruction
stubs that immediately return the failure value, and every caller treats non-zero as failure — so
that build closes no working direct-burst transport, and no driver in this set has fetched a
control-block payload from it.

---

## 6.12 AGP

AGP is bus glue for the Wildcat III / Wildcat 4 **PC add-in cards**. The XVR-1200 is a PCI-X board;
on the reference host there is no graphics aperture and no GART, so none of the AGP paths are ever
entered and every host transfer is ordinary PCI bus-master DMA **[VENDOR]**.

For a port to an AGP add-in card, the RHEL3 driver package's own `wc_agp.c` documents the whole
path **[VENDOR]**: `WCAgpSetupInfo` acquires the AGP backend and copies the aperture base and size;
`WCAgpSetupMtrr` adds a write-combining memory-type range over that aperture;
`WCAllocAgpMem`/`WCBindAgpMem` allocate GART entries by page count and bind them at a page offset
within the aperture; `WCFillupAgpHashTable` tracks the bound regions in an eight-bucket table
indexed **round-robin** by a monotonic counter (`WCAgpMemHashTable[WCAgpMemHashCount & hashMask]` —
it is not a hash of anything); and `WCAgpInitScheduleTimer` / `WCAgpInitStartDpc` /
`WCAgpInitCalTimer` build the recalibration chain of an outer one-second timer
(`WC_AGP_CAL_SCHEDULE_TIMER_PERIOD_IN_SEC`), a deferred procedure, and an inner timer around each
calibration window. What the calibration transfer's payload is, and what condition it measures, is
**unknown**.

On the wire, an AGP transfer is marked by `AGP_CYCLE_EN` in control-block word 2, and the bus address
is computed as `(virtual address − object base) + object offset + an aperture base held in the
device extension` **[VENDOR]**.

The client-side ring also selects between AGP and system memory: its header field says which, and
the ring is **7 slots** in AGP mode against **3** in system-memory mode, each slot `0x1400` bytes
**[VENDOR]**. On a PCI-X host only the system-memory mode is reachable — which is also the mode any
Linux 2.4 machine without an AGP chipset used, so it is the better-tested path.

Finally, note that the shipped RHEL3 kernel object has the AGP **and** direct-burst mapping entry
points compiled out as one- or two-instruction failure stubs **[VENDOR]**. The source describes a
build-time-optional path; the shipped binary does not implement it.

---

## 6.13 Parameters, instruments and counters

Every DMA path in the reference driver is gated by a module parameter, and the defaults are the
production configuration (`drm-wildcat/wildcat_main.c`):

| Parameter | Default | Effect |
|---|---|---|
| `dma` | 1 | set up the engine, the IRQ and the coherent allocations; 0 = PIO only |
| `dma_irq` | 1 | interrupt-signalled completion with a bounded poll fallback; 0 = poll only |
| `dma_ring` | 1 | chained ring for scanout and texture upload; 0 = synchronous per-strip |
| `dma_scanout` | 1 | damage flushes go through DMA image-write; 0 = CPU aperture copy; 2 = verbose |
| `dma_drain` | 1 | engine-idle wait around synchronous scanout strips |
| `dmatest` | 0 | probe self-tests, cumulative except level 2: `>=1` no-op fence; `==2` 2D fill through the FIFO (with a programmed-I/O fill as positive control); `>=3` image-write; `>=4` adds the wide-strip test |
| `dmabench` | 0 | N full-frame CPU-versus-DMA flushes at probe, timed |
| `tex_upper_half` | 1 | use both texture banks; 0 restricts the pool to bank 0 (recovery) |
| `tex_level_bank` | 1 | consecutive mip levels alternate banks; 0 packs low (A/B) |
| `tex_alloc_high` | 0 | diagnostic: carve from the top of the pool, forcing bank-1 addresses |

The probe self-tests are layered so a failure localises itself: the **fence** proves fetch, execute,
complete and interrupt without touching visible state; the **FIFO fill** proves that a DMA'd 2D
packet reaches the engine, with a PIO fill of a separate rectangle as a positive control; the
**image-write** and **wide-strip** tests prove the scanout primitive; a short **warm-up** loop runs a
handful of small image-writes; and `dmabench` is the A/B of the two full-frame scanout paths.

Two files under `/sys/kernel/debug/dri/<n>/` expose runtime state. **`wildcat_state`** prints
interrupt counts by source, the last status word, the leafless-acknowledgement run and whether the
source was masked, hold-wait counts, and texture-pool occupancy including ring uploads and
bank-placed levels. **`wildcat_recover`** is the recovery view: the wedge flag, the live `PY_CSR` /
`PY_DMACSR` / `PY_DCBA` / `PY_DLA` values with a hint when the chain is not advancing, ring-full
waits and timeouts, draw rejections by site, and the PCI command word with its bus-master bit
spelled out. Their full field lists are [§15.2](15-testing-and-instruments.md).

Both files **read registers** while the engine is healthy, and neither writes the FIFO. Once the
wedge latch is set, `wildcat_recover` stops reading registers altogether and reports only the
recovery state (attempts, successes, the last result), because on the poisoned class of
[§6.5.4](#654-two-hard-rules) any ordinary read panics the machine; it also declines while an
engine texture copy has the Cougar busy ([§11.14.6](11-textures.md)). With the lab parameter
`unwedge=1`, reading it queues the in-place recovery worker — it never clears the latch on its
own.

The per-device counters worth having in any port: submitted, reaped, restarts (late-link races),
ring-full waits, ring timeouts, drain calls and drain sleeps, interrupt totals split by source, poll
fallbacks, and hold waiters. The distinction between hardware latency and driver sleep is the
one that finds performance bugs; the sleep counters exist precisely for that
([chapter 15](15-testing-and-instruments.md)).

---

## 6.14 Open questions and unverified items

**Open, and worth an experiment:**

1. **The on-board display-list / direct-burst pool as a submission source.** The CPU writes it at
   327 MB/s against a 112–217 MB/s engine path, and both vendors keep request buffers there
   ([§6.11.7](#6117-display-list-memory-and-direct-burst-memory)), but no driver in this set has
   fetched a control-block payload from it with `DB_MEM_SEL`. Mapping BAR2, setting the bit on a
   no-op fence and checking it retires would settle whether the engine accepts it.
2. **The vendor's DMA engine features nobody here has used**: the scatter-gather table word
   (control-block word 0, [§6.6.4](#664-host-scatter-gather)), the strided run/block/row words and
   tiled transfers ([§6.6.5](#665-strided-transfers) — the tile splitter was not analysed, so
   its pitch source, chunk size and alignment are unknown), byte-granular or unaligned transfers
   (`UALIGNED_CYC_TERM`), `PAUSE_DMA`, and the adaptive polled-completion mode. None is needed for a
   working stack; each would need its own proof.
3. **Why a framebuffer-memory packet may not cross a 65536-word address window**
   ([§6.9.4](#694-framebuffer-memory-transfers-and-their-packet-window)). The limit is proved by
   bisection; its cause is not known. Split at the window.

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| what `PY_DPA` and `PY_DTC` hold at completion | zero `PY_DPA` before GO; never read either |
| whether writing 0 to `PY_DMACSR` stops an in-flight transfer | clear bus mastering, which is what makes teardown safe ([§6.7.6](#676-wedge-detection-and-one-way-shutdown)) |
| whether `INT_COUGAR` and `INT_TOMCAT` are write-1-to-clear, and the naming tension on bit 23 | service the leaves; write back only what was observed ([§3.9](03-probe-init-and-safety.md)) |
| what raises the direct-burst error interrupt | leave it disabled; nothing in this stack uses the pool |
| why the vendor prepends a dummy read block to the transfer after a wait-all fence | omit it: the reference driver issues the same fence block and the transfers after it work without the dummy ([§6.6.8](#668-adaptive-interrupt-mode-and-the-wait-all-fence)) |
| the AGP calibration transfer and the AGP fields of the vendor queue state | not reachable on this PCI-X board ([§6.12](#612-agp)) |
| the microarchitectural cause of the page-alignment store penalty | page-align every hot buffer ([§6.10.4](#6104-page-align-hot-buffers)) |
| the pixel geometry of the `0x4000`-byte render-target tile | plan targets by the allocation arithmetic of [§6.11.3](#6113-the-tiled-render-target-reservation), which is what the engine consumes |

Two items earlier editions listed here are settled. The vendor's water-mark, FIFO-pointer,
`PY_FBPCTL` and `PY_DCSR` values are written by the reference driver's in-place recovery and the board
runs normally afterwards ([§6.2.3](#623-what-programs-the-rest-of-the-block)). And a DMA'd 2D stream
needs some resident microcode but not the pass-through image specifically: under the full geometry
image alone, framed raw 2D lands byte-exact ([§5.15.2](05-2d-engine.md)).
