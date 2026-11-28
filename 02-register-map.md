# 2. Register map

This chapter is the register dictionary for the XVR-1200: what lives at each BAR1 offset, which
names come from the vendor binaries, what each bit means where that is proven, and which offsets are
safe to touch. It assumes the addressing rule, endianness model, routing model and safety rules of
[chapter 1](01-hardware-overview.md) and does not repeat their rationale. The protocol *sequences*
that use these registers belong to later chapters — probe and reset in
[chapter 3](03-probe-init-and-safety.md), mode-set in [chapter 4](04-display-and-modeset.md), DMA and
interrupts in [chapter 6](06-dma-and-memory.md), the command stream in
[chapter 8](08-command-stream.md) — and are cross-linked rather than duplicated.

---

## 2.1 Conventions

### 2.1.1 Addressing

Registers are addressed by **word index**; the BAR1 byte offset is `index * 4`. The RHEL3 DDX maps
the register window as `unsigned int *` and indexes it directly, so its dump function
`WCDumpRegs` prints word indices, while the Solaris `jfb` driver maps sub-windows and uses byte
displacements. Both resolve to the same BAR1 offsets **[VENDOR]**:

| Block | Word range | BAR1 byte range |
|---|---|---|
| Python (bus controller) | `0xc00`–`0xc1c`, `0xca8` | `0x3000`–`0x3070`, `0x32a0` |
| Tomcat, per unit | `0x1004`, `0x1008`, `0x1010` (+ per-unit base) | `0x4010`, `0x4020`, `0x4040` (+ base) |
| Cougar display / CRTC | `0x2010`–`0x206b` | `0x8040`–`0x81ac` |
| Cougar pipeline banks | `0x2080`–`0x20df` | `0x8200`–`0x837c` |
| Cougar indexed LUT ports | `0x20e4`–`0x20ef` | `0x8390`–`0x83bc` |
| GPIO / serial (byte-wide) | `0xc6c`–`0xc7a` | `0x31b0`–`0x31e8` |
| Tomcat broadcast alias (offset 0 = the command FIFO port) | `0x1800`+ | `0x6000`+ |

Throughout this chapter a register is written as its **BAR1 byte offset** (`0x8044`) with the word
index given alongside (`0x2011`) wherever a vendor name is attached to the word index. The Cougar
pipeline register file (§2.12, §2.13) is the one exception: it is given as **word indices only**,
because those registers are written through the command stream and are never addressed by an MMIO
byte offset. `cbus` and `tc` below are the CBus and Tomcat unit indices; the block codenames
themselves are defined in the glossary, [§1.12](01-hardware-overview.md).

### 2.1.2 Where names come from

A register name in this document is only used if a vendor binary prints or stores it. Four name
sources exist, in descending strength **[VENDOR]**:

| Source | Binary | Covers | Style |
|---|---|---|---|
| `WCReadProcRegisters` | RHEL3 kernel driver | Python words `0xc00`–`0xc02`, `0xc05`–`0xc08`, `0xc0b`, `0xc10`–`0xc1c`; Tomcat `0x1004`/`0x1008`/`0x1010`; and every bit name in `PY_CSR`, `PY_DMACSR`, `PY_DTC` | `PY_*`, `TC_*` |
| `WCReadProcCougarReg` | RHEL3 kernel driver | most Cougar words `0x2010`–`0x2059` and `0x2080`–`0x20ef` | short `CG_*` |
| `WCDumpRegs` | RHEL3 DDX | the same Cougar words plus the eight the kernel dump omits (`0x2018`, `0x2019`, `0x202d`–`0x2030`, `0x2033`, `0x208e`), and the two Python words the kernel dump omits — `0xc04` `PY_FBPCTL` and `0xca8` `PY_CONFIG_HEADER_REGION` | long `__CG_REG_*` / `__CG_PCI_REG_*` |
| `WCReadProcStatus` | RHEL3 kernel driver | `TC_CSR` error bits; `CG_CSR` bits; the request-FIFO port `0x2013`; the three readback registers `0x205d`–`0x205f` | short `TC_*`/`CG_*`, plus prose bit labels |

The two Cougar dumps are **one source, not two**: they share the `0x208b` double-read and the
`0x2099` mislabel (§2.12.5), so agreement between them is not corroboration. Anything they do not
name — including every offset in the `0x31xx` GPIO block and several display words the mode-set path
writes — **stays numeric** here. A proven *function* is not a name:
for example BAR1 `0x31e4` carries the board's LM75 I²C lines, but no vendor binary names word
`0xc79`, so it is spelled numerically and only its bits are described.

Two corpora are searched for the exhaustive negatives this chapter states. **The four vendor
binaries** are the RHEL3 kernel driver (`wildcat_driver.o`), the RHEL3 DDX (`wildcat_drv.o`), the
RHEL3 client GL driver (`wildcat_dri.so`) and the Solaris kernel driver (`jfb`). **The nine vendor
binaries** adds the Solaris DDX (`ddxSUNWjfb.so.1`), the Solaris GL device handler
(`oglSUNWjfb.so.7`), the Solaris GL core (`oglSUNWcore.so.7`) and the `jfbdaemon` and `fbconfig`
userland programs. A negative below names the corpus it was searched over; where it says only "any
vendor binary", the four are meant.

Register *values* are quoted from three kinds of evidence and tagged accordingly: **[HW]** measured
on an XVR-1200, **[VENDOR]** derived from a vendor binary, **[INFERRED]** consistent with the
evidence but not proven.

### 2.1.3 Routed access, posted writes, and reading twice

Accesses to the Cougar display window `0x8000`–`0x83ff` are **routed** by `CG_GSR` (§2.9): a read
under a multi-Cougar routing is not attributable to one Cougar, and a write reaches only the Cougars
the routing write-enables. The Python, Tomcat and GPIO blocks are not routed.

Writes are posted. The vendor's idiom is to follow a control write with a dummy read — `jfb`'s
`ifb_poke32` verify-reads `CG_CSR` before the store and its callers read `PY_DMACSR` (`0x3040`)
afterwards **[VENDOR]**. The Linux driver mirrors this with a `readl()` of the register it just wrote
(or of `0x3040`) after every control write.

Some offsets return a different value on two back-to-back reads under identical conditions. That is
not state and cannot be saved and restored (§2.14). **Capture any state set twice and diff it**
before treating a readback as a register's contents; the driver's lifecycle instrument does exactly
that and marks unstable fields.

---

## 2.2 The PCI function and the BAR1 aperture

### 2.2.1 Function and BARs

The graphics function is PCI `3d3d:07a2` (`drm-wildcat/wildcat_main.c`):

```c
static const struct pci_device_id wildcat_ids[] = {
	{ PCI_DEVICE(0x3d3d, 0x07a2) },	/* Wildcat-5110 silicon (XVR-1200/-600) */
	{ }
};
/* No MODULE_DEVICE_TABLE on purpose: no modalias -> udev cannot autoload. */
```

BAR0 is the framebuffer aperture, BAR1 the register aperture, BAR2 the 32 MiB display-list memory
aperture — which is also the vendor's "DirectBurst" or "DB" memory
([§1.5.4](01-hardware-overview.md)); see [§1.2](01-hardware-overview.md) for how the drivers
identify them without trusting BAR numbers. **BAR1 is 128 KiB**: the Solaris attach path reads the register-set size and refuses the
device unless it is exactly `0x20000` **[VENDOR]**, and the userland reader maps that length
(`drm-wildcat/tests/wcreg.c`):

```c
#define RES1 "/sys/bus/pci/devices/0003:00:02.0/resource1"
#define BAR1_LEN 0x20000
```

The RHEL3 DDX maps only the low 64 KiB (a region size of `0x10000`) — it has no use for the PROM
window above it **[VENDOR]**.

### 2.2.2 The vendor's five register windows

`ifb_attach` carves BAR1 into five register mappings plus the two memory apertures **[VENDOR]**:

| BAR1 offset | Length | Vendor pointer | Purpose |
|---|---|---|---|
| `0x00000` | `0x02000` | (unnamed) | mapped, then used **only** as a virtual-address→PFN source for `mmap`; no register is read through it |
| `0x02000` | `0x0c000` | general registers | the general register window: Python, Tomcat, GPIO, straps, and the Cougar block |
| `0x08000` | `0x00400` | display registers | the routed Cougar display window, mapped a second time on its own |
| `0x0a000` | `0x00400` | direct-access registers | an alias of the display window (see §2.2.3) |
| `0x10000` | `0x10000` | FRU configuration | the FCode PROM aperture: the board header copy at BAR1 `0x1f1a0`, the DDR-timing table the vendor installs at `0x1f200`, and the `0x800`-byte FRUID container at `0x1f400` — three adjacent objects, all read on this board ([§1.9.2](01-hardware-overview.md), [§3.6.3](03-probe-init-and-safety.md)) **[HW]** |

All five register windows are mapped with the same byte-swapped little-endian access attribute,
while the framebuffer and DVMA apertures use two *different*, non-swapping attributes — the
distinction that becomes `readl`/`writel` for registers and raw big-endian access for the
framebuffer on a big-endian host **[VENDOR]**. See [§1.7](01-hardware-overview.md).

Because the general-register mapping is BAR1 + `0x2000`, word N of it in the Solaris driver is BAR1 byte `0x2000 + 4N`, and
a Python word index is `N + 0x800`. This is pinned three independent ways: the mapping offsets, the
Solaris display-register layout (the control/status word at offset 68 inside a window based at
`0x8000` ⇒ BAR1 `0x8044`, which is exactly where the RHEL3 kernel's ISR forms its address), and the
constant `0x8e000000` written to the same register by both drivers **[VENDOR]**.

### 2.2.3 What the aperture actually decodes

Measured by scanning two distinctive offsets (`+0x40` and `+0x5c`) at `0x400` granularity **[HW]**:

| BAR1 range | Behaviour |
|---|---|
| `0x8000`–`0x83ff` | the real display window (Cougar words `0x2000`–`0x20ff`) |
| `0x8400`–`0x9fff` | reads `0xffffffff` |
| `0xa000`–`0xa3ff` | **alias** of the routing-selected `0x8000` window, for reads and writes |
| `0xa400`–`0xafff` | address echo: `0xa45c` reads `0x8010a45c`, `0xa85c` reads `0x8010a85c` |
| `0xb000`–`0xb3ff` | **alias** of the routing-selected `0x8000` window, for reads and writes |
| `0xb400`–`0xbfff` | the same address echo |
| `0xc000`–`0xffff` | reads `0xffffffff` |
| `0x10000`+ | not registers: the PROM aperture |

The alias claim is strong: 14 registers were read in each of the three windows under three
routings; under the routing that selects only the second Cougar exactly one register differed
(`CG_VTGCTRL`), and **both aliases followed it** — which a fixed per-Cougar aperture could not do
**[HW]**. Writes alias as well: `CG_CURSORPOS` written through `0xa0b0`, and separately through
`0xb0b0`, read back through `0x80b0` as written **[HW]**. The vendor uses the write alias too: the
Solaris driver's `jfb_video_init` clears the four multisample-link banks through `0xa000` on every
mode-set (direct-access words `0x18`/`0x19`/`0x56`/`0x57` = BAR1
`0xa060`/`0xa064`/`0xa158`/`0xa15c`, written under the resting routing), and its attach path clears
`[0x4f]` = `0xa13c` as well. Those stores and the mapping call are the complete use of the window in
that binary; no vendor binary references `0xb000` at all **[VENDOR]**. Why the block decodes at
`0x8000`, `0xa000` and `0xb000` but **not** `0x9000` is unknown, and nothing depends on it: a driver
can use `0x8000` for everything.

**This table is not a licence to read.** It records offsets that were read without faulting; a read
elsewhere in the same 4 KiB page took an irrecoverable bus error and panicked the machine. See
§2.15 and [§1.10.2](01-hardware-overview.md).

---

## 2.3 The Python block

The Python ASIC is the PCI/bus controller: DMA engine, SDRAM/TBus control, interrupt summary. It
is the only block whose registers *and* whose register bits carry vendor names, because the RHEL3
kernel's `/proc` dump prints both.

### 2.3.1 The named registers

Names from the RHEL3 kernel's `WCReadProcRegisters`, except `PY_FBPCTL` (`0xc04`) and
`PY_CONFIG_HEADER_REGION` (`0xca8`): that dump reads neither word, and only the RHEL3 DDX's
`WCDumpRegs` prints those two names **[VENDOR]**. Values in the last column are what the board reads
with the boot firmware's programming in place and no driver loaded, where they have been measured
**[HW]**.

| Word | BAR1 | Name | Role | At rest |
|---|---|---|---|---|
| `0xc00` | `0x3000` | `PY_CSR` | interrupt enables, status and the "ours" summary (§2.3.2) | `0x00000000` |
| `0xc01` | `0x3004` | `PY_DCSR` | display-list / SDRAM routing control | `0xd27913d9` |
| `0xc02` | `0x3008` | `PY_SDRAMCSR` | SDRAM control and status (§2.3.5) | `0x6a104023` |
| `0xc04` | `0x3010` | `PY_FBPCTL` *(DDX dump only)* | framebuffer port control | — |
| `0xc05` | `0x3014` | `PY_GRFSTAT` | graphics FIFO status (§2.3.4) | — |
| `0xc06` | `0x3018` | `PY_GETCNT` | — | — |
| `0xc07` | `0x301c` | `PY_GETPTR` | — | — |
| `0xc08` | `0x3020` | `PY_TBUSCTL` | TBus timing control | `0x24150000` |
| `0xc0b` | `0x302c` | `PY_PUTPTR` | — | — |
| `0xc10` | `0x3040` | `PY_DMACSR` | DMA control/status (§2.3.3) | `0x00000000` |
| `0xc11` | `0x3044` | `PY_DCBA` | DMA control-block address | — |
| `0xc12` | `0x3048` | `PY_DLA` | DMA link address | — |
| `0xc13` | `0x304c` | `PY_DSGTA` | DMA scatter-gather table address | — |
| `0xc14` | `0x3050` | `PY_DPA` | DMA physical address | — |
| `0xc15` | `0x3054` | `PY_DTC` | DMA transfer control (§2.3.3) | — |
| `0xc16` | `0x3058` | `PY_DRLS` | DMA run-length/skip | — |
| `0xc17` | `0x305c` | `PY_DBRUN` | — | — |
| `0xc18` | `0x3060` | `PY_DBROW` | — | — |
| `0xc19` | `0x3064` | `PY_DTPTR` | — | — |
| `0xc1a` | `0x3068` | `PY_DHWM` | high-water mark **[INFERRED]** from the abbreviation; the Solaris machine start writes `0x00200020` **[VENDOR]** | — |
| `0xc1b` | `0x306c` | `PY_DTWM` | target water mark **[INFERRED]**; same constant **[VENDOR]** | — |
| `0xc1c` | `0x3070` | `PY_DTTC` | — | — |
| `0xca8` | `0x32a0` | `PY_CONFIG_HEADER_REGION` *(DDX dump only)* | board configuration header (§2.5) | see §2.5 |

The name table in the RHEL3 kernel binary reaches no further than word `0xc1c`, and it is not dense
even there: `WCReadProcRegisters` reads `0xc00`–`0xc02`, `0xc05`–`0xc08`, `0xc0b` and
`0xc10`–`0xc1c`, so `0xc03`, `0xc04`, `0xc09`, `0xc0a` and `0xc0c`–`0xc0f` get no name from it
**[VENDOR]**. Nothing in any of the four vendor binaries names `0xc0a`, `0xc61`, `0xc62`, `0xc66`, `0xc68`, `0xc6f`, `0xc70`,
`0xc72`, `0xc76`–`0xc7b` **[VENDOR]** — those stay numeric (§2.3.6, §2.4).

### 2.3.2 `PY_CSR` (`0x3000`)

The bit names are printed verbatim by the vendor dump. The layout is regular: bit *n*+8 of the
status byte is its enable **[VENDOR]**.

| Bit | Name | Meaning |
|---|---|---|
| `0x80000000` | `IE_TOMCAT` | enable for `INT_TOMCAT` |
| `0x40000000` | `IE_DB_ERROR` | enable for `INT_DB_ERROR` |
| `0x20000000` | `IE_FIFO_UNDERFLOW` | enable |
| `0x10000000` | `IE_FIFO_OVERFLOW` | enable |
| `0x08000000` | `IE_COUGAR` | enable for the routed subsystem source |
| `0x04000000` | `IE_END_LINK` | enable |
| `0x02000000` | `IE_END_CB` | enable |
| `0x01000000` | `IE_BUS_ERROR` | enable |
| `0x00800000` | `INT_TOMCAT` | board-level group; the vendor dispatches thermal and monitor leaves on it (§2.6.3) |
| `0x00400000` | `INT_DB_ERROR` | direct-burst memory error |
| `0x00200000` | `INT_FIFO_UNDERFLOW` | output FIFO underflow |
| `0x00100000` | `INT_FIFO_OVERFLOW` | input FIFO overflow |
| `0x00080000` | `INT_COUGAR` | routed subsystem group; level-driven from the Cougar leaves (§2.6.2) |
| `0x00040000` | `INT_DMA_END_LINK` | a linked control block retired |
| `0x00020000` | `INT_DMA_END_CB` | a control block retired |
| `0x00010000` | `INT_BUS_ERROR` | PCI bus error; the vendor then decodes and W1Cs PCI config status |
| `0x00001000` | *(unnamed)* | set by the vendor attach for this device id, cleared by its clock shutdown, re-set by its clock restore; meaning **unknown** |
| `0x00000100` | *(unnamed)* | PCI clock stop — named only by a vendor diagnostic string |
| `0x00000080` | `INT_ACTIVE` | "an interrupt is asserted"; the shared-line gate |
| `0x00000004` | `GE_RST` | named by the dump; **nothing in four vendor binaries ever asserts it** (§2.6.5) |

The driver's definitions and the enable relationship (`drm-wildcat/wildcat_regs.h`):

```c
#define WC_INTR_STATUS		0x3000	/* vendor PY_CSR */
#define WC_PY_CSR		WC_INTR_STATUS
#define WC_INTR_OURS		0x00000080	/* INT_ACTIVE */
#define WC_INTR_ACK_MASK	0x00ffffffu	/* the status bits wc_irq() writes back W1C; bits 31:24 are never written */
#define WC_INTR_GE_RST		0x00000004	/* GE_RST */
#define WC_INTR_EN(status)	((u32)(status) << 8)
#define WC_INTR_EN_VENDOR	0x8e000000
```

`0x8e000000` = `IE_TOMCAT | IE_COUGAR | IE_END_LINK | IE_END_CB` is what the Solaris machine-start
routine writes and what the RHEL3 kernel's IRQ install ORs in **[VENDOR]**; the Linux driver
reaches the identical value from its own demand-arming mask **[HW]**.

### 2.3.3 `PY_DMACSR` and the DMA ring registers

| Bit of `0x3040` | Name | Meaning |
|---|---|---|
| `0x4` | `DMA_ACTIVE` | engine busy |
| `0x2` | `ENDLINK_INT_EN` | interrupt at end of link |
| `0x1` | `DMA_EN` | run |

`PY_DMACSR` is also the vendor's universal posted-write flush target **[VENDOR]**. The driver's
register set and its start sequence (`drm-wildcat/wildcat_regs.h`, `wildcat_dma.c`):

```c
#define WC_DMA_CTRL		0x3040	/* write WC_DMA_GO to start; bit2 = busy */
#define WC_DMA_CURCB		0x3044	/* executing/last CB bus addr (:=0 pre-GO) */
#define WC_DMA_NEXTCB		0x3048	/* head/next CB bus addr; 0 = chain done */
#define WC_DMA_STATUS1		0x3050	/* extra completion status (:=0 pre-GO) */
#define WC_DMA_GO		0x00000003
#define WC_DMA_BUSY		0x00000004
```

```c
	writel(0, wc->regs + WC_DMA_CURCB);
	writel(0, wc->regs + WC_DMA_STATUS1);
	writel((u32)head_bus, wc->regs + WC_DMA_NEXTCB);
	readl(wc->regs + WC_DMA_CTRL);		/* posted-write flush */
	writel(WC_DMA_GO, wc->regs + WC_DMA_CTRL);
	readl(wc->regs + WC_DMA_CTRL);
```

The 32-byte control block the engine fetches from host memory is **little-endian** regardless of
host order, and its word 2 uses the same bit names the dump prints for `PY_DTC` (`0x3054`) — which
is how the control-block layout is independently confirmed **[VENDOR]**:

| Bit | `PY_DTC` name |
|---|---|
| `0x80000000` | `AGP_CYCLE_EN` |
| `0x40000000` | `DMA_TILE_EN` |
| `0x20000000` | `UALIGNED_CYC_TERM` |
| `0x10000000` | `DMA_RLS_EN` |
| `0x08000000` | `DB_MEM_SEL` |
| `0x04000000` | `CB_INT_EN` |
| `0x02000000` | `TO_MEMORY` (device → host) |
| `0x01ffffff` | byte count |

(`drm-wildcat/wildcat_dma.c`)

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

Word 6 is the TBus target: `0x6000` the command FIFO, `0x4000` the FIFO readback path, `0x8000` a DB
pixel read, `0x40f0` a null sink used as a wait-all fence. The full ring protocol is
[§6.7](06-dma-and-memory.md).

### 2.3.4 `PY_GRFSTAT` (`0x3014`)

Low 10 bits are a **free-space** counter for the graphics **input** FIFO: `0x100` is empty and the
value falls as the FIFO fills, so the occupancy is `0x100 − (v & 0x3ff)` — which is literally how
`WCReadProcStatus` computes what it prints ("Python Input FIFO has %ld words in it") — hence the
vendor's ubiquitous `(v & 0x3ff) != 0x100` idle spin **[VENDOR]**. Bits 16–25 are an
**output**-FIFO quantity in units of two words. Bit `0x8000` reads **1 when the path is drained**:
the RHEL3 upload and cache-flush ladders spin first until `(v & 0x3ff) == 0x100` and then until
`(v & 0x8000) != 0` **[VENDOR]**. The register reads `0x00008100` at idle on this board **[HW]**.
The bit has no name in any binary, so "set = the flush may proceed" is **[INFERRED]**
(`drm-wildcat/wildcat_regs.h`):

```c
#define WC_PY_GRFSTAT		0x3014
#define WC_GRFSTAT_IN_MASK	0x3ffu
#define WC_GRFSTAT_IN_EMPTY	0x100u
```

This register is one rung of the engine-idle ladder in §2.7.4: the DMA-side rungs can all read idle
while command words still sit in this FIFO **[HW]**.

### 2.3.5 `PY_SDRAMCSR` (`0x3008`)

Live value `0x6a104023` **[HW]**. Every bit is sourced **[VENDOR]** except two:

| Bits | Live | Meaning |
|---|---|---|
| `31:29` | `0b011` | read-only DirectBurst-size strap; the DDX computes `0x400000 << value` and prints it as "DirectBurst size" ⇒ 32 MiB here |
| `28` | 0 | never written |
| `27` | 1 | **never written by any binary**; read-only, no vendor name — **unknown** |
| `26` | 0 | a conditional configuration term, zero on this board |
| `25` | 1 | CBR (CAS-before-RAS) refresh event, **write-1-to-clear**; the vendor diagnostic string is "Did Not receive CBR Event" |
| `24` | 0 | a command bit of the first configuration word |
| `23` | 0 | written 1 by the last configuration word, reads 0 ⇒ **self-clearing command bit** |
| `22:16` | `0x10` | latched from board-header byte `0x32e3` |
| `15` | 0 | written 1, reads 0 ⇒ **self-clearing command bit** |
| `14` | 1 | **never written by any binary**; read-only, no vendor name — **unknown** |
| `13:12` | 0 | self-clearing command bits |
| `11:7` | 0 | latched from board-header byte `0x32e2`; degenerate (zero) on this board **[INFERRED]** |
| `6:0` | `0x23` | latched from board-header byte `0x32e1` |

The only values any vendor binary ever writes here are the four configuration words derived from the
board header plus the literal `0x02000000` that clears the CBR event **[VENDOR]**, so a "does the
live register equal the configured word" test can never pass. Compare only the latched fields:
`(live & 0x007f007f) == (derived & 0x007f007f)`, which covers bits 22:16 and 6:0. Bits 11:7 are
left out on purpose — their latching is **[INFERRED]** and the field is zero on this board either
way, so including them would test nothing and could fail on a board where it is not zero.

### 2.3.6 Python-block words with no vendor name

Every one of these is written by the vendor's clock or mode-set paths and named by **nobody**. The
Linux driver uses the ones the mode-set needs and leaves the rest alone.

| BAR1 | Word | What it is proven to do | Evidence |
|---|---|---|---|
| `0x3028` | `0xc0a` | the vendor's clock shutdown stores a bare `3` or `6`; its restore clears bits 0–2, leaving 0. No producer of this word exists in the Solaris driver, while the DDX *does* compute a value for it from the board header | **[VENDOR]** |
| `0x3184` | `0xc61` | the reset/clock lever both re-init paths pulse: `\|= 3`, `&= ~1`, `\|= 0x10` for this device id, `\|= 8` (gated by a board-config flag), `\|= 4`. Shutdown does `\|= 1`, 10 µs, `&= ~1`, then `&= ~4` and `&= ~0x10`. Restore pulses `\|= 0xc`, `&= ~0xc`, `\|= 3`, `&= ~3` 10 µs apart. The RHEL3 DDX performs the identical sequence | **[VENDOR]** |
| `0x3188` | `0xc62` | multiview/genlock handshake. The driver writes `0x20` after the scanout layout; the vendor's multi-pipe path drives `0xc`/`0xe` patterns through it | **[VENDOR]** |
| `0x3190`, `0x31a4`, `0x31a8`, `0x31ac` | `0xc64`, `0xc69`–`0xc6b` | the ICS9161 clock-generator bridge: reprogrammed to a safe word at shutdown and to the runtime word by the clock programmer | **[VENDOR]** |
| `0x3198` | `0xc66` | a reset pulse gated by a board-config flag: write `2`, wait 1 ms, write `3`. Both vendor drivers, identically | **[VENDOR]** |
| `0x31a0` | `0xc68` | written `0` at the start of the mode-set register load; the DDX also writes `0x80` on an error path | **[VENDOR]** |
| `0x31bc` | `0xc6f` | machine start writes `0x40`; the mode-set writes `0x40` or `0` for pipe 0 from a mode flag. The Linux driver writes `0` | **[VENDOR]** |
| `0x31c0` | `0xc70` | clock source plus per-head monitor-present inputs — bit table in §2.4.2 | **[VENDOR]** |
| `0x31c8` | `0xc72` | machine start writes `1` when there is more than one Cougar per pipe, else `0` | **[VENDOR]** |
| `0x31ec` | `0xc7b` | touched by the vendor shutdown only when board-header byte `0x32bb` bit 4 is set — clear on this board, so never executed here | **[VENDOR]** |

The driver's three (`drm-wildcat/wildcat_regs.h`):

```c
/* Python/global block */
#define WC_PY_MVIEW_MODE	0x3188	/* 0xc62 multiview/genlock handshake */
#define WC_PY_MODE_ACK		0x31a0	/* 0xc68 mode-change ack */
#define WC_PY_INTERLACE		0x31bc	/* 0xc6f interlace control (pipe 0) */
```

---

## 2.4 The GPIO and serial-bus block, `0x31b0`–`0x31e8`

One contiguous **byte-wide** region. Every vendor write into it, across two operating systems and
two CPU endiannesses, is a plain 32-bit store of a value ≤ `0xff`; the only read-modify-writes exist
to preserve bits *below* 8 **[VENDOR]**. Nothing names any of these words, so they stay numeric.

| BAR1 | Word | Function | Implemented bits |
|---|---|---|---|
| `0x31b0` | `0xc6c` | per-head DDC (monitor I²C) | 0–3 head 0, 4–7 head 1 |
| `0x31c0` | `0xc70` | clock source + monitor-present inputs | 0–5 proven, 6–7 live but unknown |
| `0x31d8` | `0xc76` | power-margining level | 7:4 code, 3:0 always `0xf` |
| `0x31dc` | `0xc77` | power-margining level | as above |
| `0x31e0` | `0xc78` | power-margining level | as above |
| `0x31e4` | `0xc79` | LM75 I²C + thermal gate | 0–5 proven, 6–7 live but unknown |
| `0x31e8` | `0xc7a` | ICS307 clock-generator serial port | 0–6 |

### 2.4.1 The bit-banged I²C ports (`0x31b0`, `0x31e4`)

Both ports use the same nibble layout **[VENDOR]**:

| Bit within the nibble | Direction | Line |
|---|---|---|
| 0 | drive (1 = released/high) | SDA |
| 1 | drive (1 = released/high) | SCL |
| 2 | sense (read-only) | SDA |
| 3 | sense (read-only) | SCL |

`0x31b0` head 0 is bits `[3:0]` and head 1 is bits `[7:4]`; `0x31e4` uses the low nibble only, and
the vendor's write of a bare 2-bit value zeroes the other head's drive bits on the DDC port
**[VENDOR]**. The Linux driver registers **two** buses through the kernel's bit-bang algorithm, both
at shift 0: the LM75 sensor on `0x31e4` (SCL sensing off) and the **head-0** DDC on `0x31b0` (SCL
sensing on, so a monitor may stretch the clock). The shift-4 head-1 DDC nibble is supported by the
accessors but no bus is registered on it (`drm-wildcat/wildcat_main.c`, the two `wc_i2c_register()`
calls; `drm-wildcat/wildcat_i2c.c`, `wc_i2c_write()` / `wc_i2c_getsda()`):

```c
static void wc_i2c_write(struct wc_i2c_bus *bus)
{
	writel((bus->out << bus->shift) | bus->sticky, bus->ctl);
}

static int wc_i2c_getsda(void *data)
{
	struct wc_i2c_bus *bus = data;

	return (readl(bus->ctl) >> (bus->shift + 2)) & 1;
}
```

`sticky` exists because of the next two bits.

### 2.4.2 `0x31c0` — clock source and monitor presence

| Bit | Meaning | Evidence |
|---|---|---|
| 0 | re-derived from bit 3 by software; meaning unproved | **[VENDOR]** mode-set and monitor ISR both do `if (v & 8) v \|= 1`; RHEL3's ISR and the vendor shutdown clear bits 0 and 4 first |
| 1 | **monitor-connect latch**: set by every connect *and* disconnect on either head. **Write-1-to-clear**: a write of 0 leaves it set. While it is set the board sends **no video signal** on head 0 (the scanout signature keeps running) and holds `INT_TOMCAT` asserted | **[HW]**; **[VENDOR]** both monitor ISRs gate on mask `0x2`, print "detected FP connect" and write the word back with the bit set |
| 2 | set unconditionally at mode-set | **[VENDOR]** |
| 3 | **head-0 display present** (read-only input); follows a plug and unplug live | **[VENDOR]** the DDX's EDID routine returns without attempting EDID when this bit is clear for head 0; **[HW]** |
| 4 | re-derived from bit 5 by software; meaning unproved. Setting it by hand, live or across a mode set, changes nothing visible on head 0 | **[VENDOR]**; **[HW]** |
| 5 | **head-1 display present** (read-only input); follows a plug and unplug live | **[VENDOR]** the same routine selects mask `0x20` for head 1; **[HW]** |
| 6, 7 | live (read 1) but no vendor code touches them | **unknown** |

The driver reads the two presence bits and replays the vendor's read-modify-write
(`drm-wildcat/wildcat_regs.h`, `wildcat_modeset.c`):

```c
#define WC_PY_CLKSRC		0x31c0
#define WC_PY_CLKSRC_DISP0	0x00000008	/* head-0 display present */
#define WC_PY_CLKSRC_DISP1	0x00000020	/* head-1 display present */
```

```c
	clksrc = readl(regs + WC_PY_CLKSRC);
	...
	v = clksrc | 4;
	if (clksrc & 8)
		v = clksrc | 5;
	if (v & 0x20)
		v |= 0x10;
	writel(v, regs + WC_PY_CLKSRC);
```

That write-back also acknowledges bit 1, as a side effect. The group handler and the thermal telemetry
pass acknowledge it directly, with the RHEL3 interrupt routine's sequence (`wildcat_i2c.c`,
`wc_connect_ack_locked()`; [§3.10.7](03-probe-init-and-safety.md)):

```c
	v &= ~(WC_PY_CLKSRC_BIT0 | WC_PY_CLKSRC_BIT4);
	if (v & WC_PY_CLKSRC_DISP0)
		v |= WC_PY_CLKSRC_BIT0;
	if (v & WC_PY_CLKSRC_DISP1)
		v |= WC_PY_CLKSRC_BIT4;
	writel(v, wc->regs + WC_PY_CLKSRC);	/* bit 1 written as 1: the acknowledge */
```

### 2.4.3 `0x31e4` — LM75 thermal sensor and the interrupt gate

Bits 0–3 are the I²C lines of §2.4.1. In addition:

| Bit | Meaning |
|---|---|
| `0x10` | the LM75 **OS (overtemp) pin** as seen by the GPU — read-only, and the leaf that discriminates a thermal event inside the shared `INT_TOMCAT` group **[VENDOR]** |
| `0x20` | thermal-interrupt gate. **Writable and sticky** — measured with the module unloaded: read `0xcf`, write `0xef`, read back `0xef`, restore `0xcf` **[HW]** |

Idle value with nothing armed is `0xcf` **[HW]**. Because every bit-bang write is a bare store of a
2-bit value, bit 5 is destroyed by ordinary I²C traffic; the vendor's own thermal ISR clears its own
gate this way, so exactly one trip can ever be reported. The Linux driver keeps the bit in
`wc_i2c_bus.sticky` so a transaction cannot disarm it (`drm-wildcat/wildcat_i2c.c`):

```c
	i2c_lock_bus(&bus->adap, I2C_LOCK_ROOT_ADAPTER);
	bus->sticky |= WC_I2C_SENSOR_INT_EN;
	writel((bus->out << bus->shift) | bus->sticky, bus->ctl);
	i2c_unlock_bus(&bus->adap, I2C_LOCK_ROOT_ADAPTER);
```

The sensor itself is a 7-bit-address `0x48` LM75. The vendor arms it with T_hyst, then T_os, then
config, in that order **[VENDOR]** (`drm-wildcat/wildcat_regs.h`):

```c
#define WC_LM75_ADDR		0x48	/* jfb sends 0x90/0x91 = 0x48<<1 */
#define WC_LM75_REG_TEMP	0	/* s16, 9 bits used, 0.5 C/LSB in the top bits */
#define WC_LM75_REG_CONF	1	/* u8 */
#define WC_LM75_REG_THYST	2	/* s16, same encoding as temp */
#define WC_LM75_REG_TOS		3	/* s16, same encoding as temp */
#define WC_LM75_TOS_RAW		0x4600	/* 70.0 C */
#define WC_LM75_THYST_RAW	0x4100	/* 65.0 C */
#define WC_LM75_CONF_INTR_MODE	0x02
```

Config bit 1 selects the LM75's interrupt mode, in which OS latches on a trip and is released by
reading any register — the property that makes a mask-and-defer interrupt handler correct. The bit
*meaning* is from the sensor's datasheet; the binary proves only the value `0x02` **[VENDOR]**. The
end-to-end path is proven on hardware: a forced trip reaches the handler within 100 ms with zero
spurious passes **[HW]**. See [§3.10](03-probe-init-and-safety.md).

### 2.4.4 Power margining (`0x31d8`, `0x31dc`, `0x31e0`) and the ICS307 port (`0x31e8`)

The only producer of the three margining registers is a vendor routine that writes `code << 4 | 0xf`
from a per-subsystem table (three levels, one triplet per board id). All nine stores are plain
32-bit stores of a bare byte; there is **no read** anywhere — the vendor's read-back ioctl returns a
software cache **[VENDOR]**. The clock shutdown parks `0x31dc` and `0x31e0` at `0xf0`; `0x31d8` is
not touched by the lifecycle at all. Live low bytes on this board: `0x31d8` `0xff`, `0x31dc` `0x5f`,
`0x31e0` `0x6f` **[HW]**. Which rail they control, and the step size, are **unknown**.

`0x31e8` is the ICS307 clock generator's serial port. Both vendor drivers drive it identically: an
idle byte, then 24 iterations of `{ base|bit; 10 µs; base|bit|clock; 10 µs; base|bit }`, then the
idle byte again to latch. The DDX drives three channel line-pairs (data/clock `0x20`/`0x40`,
`0x08`/`0x10`, `0x02`/`0x04`, idle `0x2a`); the Solaris driver drives two (idle `0x0a`)
**[VENDOR]**. Neither ever reads it back. On this board the board header selects the **ICS9161**
path instead (§2.5), so this port is not used here.

### 2.4.5 Only the low byte is state

For `0x31c0`, `0x31d8`, `0x31dc`, `0x31e0` and `0x31e4`, **bits 31:8 are a read-path artefact, not
register state** **[HW]**. The same register read in two contexts at the same instant returns
different upper bits while the low byte is invariant:

| BAR1 | Read from userland | Read from inside the kernel |
|---|---|---|
| `0x31c0` | `0xbc0455fd` | `0x100023fd` |
| `0x31d8` | `0xbc0455ff` | `0x100023ff` |
| `0x31dc` | `0x3eb43e5f` | `0x8455005f` |
| `0x31e0` | `0xbc04556f` | `0x1000236f` |
| `0x31e4` | `0x3eb43eef` | `0x845500ef` |

The upper bits resemble board-header words, but **no producer copies a header word into these
registers in any of the four vendor binaries** — an exhaustive negative **[VENDOR]**. The practical
consequences: treat only bits 7:0 as state, never read-modify-write the upper bits back, and accept
the vendor's byte-wide save of `0x31dc`/`0x31e0` as adequate. What loads the echo is **unknown**.

---

## 2.5 The board configuration header, `0x32a0`–`0x32f3`

`PY_CONFIG_HEADER_REGION` (word `0xca8`) is a **byte-addressed** strap block. The Solaris driver
copies 80 bytes from it (`0x32a0`–`0x32ef`); the RHEL3 DDX copies `0x54` = 84 bytes and indexes
them as a structure, and its producer for Python word `0xc0a` reads `0x32f0`–`0x32f2`, so the block
extends at least that far **[VENDOR]**. Only the first 80 bytes have been read through BAR1 on this
board; the FCode PROM holds the same 80 bytes at offset `0xf1a0` followed by `00 00 00 4f`, which is
what `0x32f0`–`0x32f3` would hold if the window mirrors the PROM copy ([§1.9.1](01-hardware-overview.md))
**[HW]**:

```
32a0  3d 3d a2 07 02 00 55 84 01 00 80 03 3d 3d 44 10
32b0  44 10 5b 71 01 00 00 f8 7a 1b bc 07 00 01 00 00
32c0  42 1b 15 b8 05 26 04 38 00 05 06 00 00 13 0a dc
32d0  08 33 2a 35 02 00 8e a7 c6 f6 60 80 06 00 c0 00
32e0  37 23 00 10 00 08 00 00 53 55 04 bc 00 3e b4 3e
```

Five anchors fix the byte order independently of any assumption: `0x32a0`–`0x32a3` = `3d 3d a2 07`
(the PCI id, little-endian), `0x32a6` = `0x55` (85 MHz), `0x32b2` = `0x5b` (91 MHz), `0x32bb` =
`0x07`, `0x32e8` = `0x53` (83 MHz) **[HW]**.

The fields the Linux driver reads, with the vendor's own decode **[VENDOR]**. The full field map,
including the fields this chapter does not use, is [§1.9.1](01-hardware-overview.md) and
[§3.4.2](03-probe-init-and-safety.md):

| Byte | Field | Value here |
|---|---|---|
| `0x32a4` | `& 0xf` = total Cougar count | 2 |
| `0x32a6` | runtime TCR clock, MHz (TCR is the vendor's label; the expansion is **unknown**) | `0x55` = 85 |
| `0x32b2` | single-Cougar core clock, MHz (the driver doubles it for the pixel-FIFO maths) | `0x5b` = 91 |
| `0x32b9` | bit 2 = VTG control base bit 18; bit 4 = shared video-PLL bank; bit 7 = suppress the one-Cougar video-clock bit 1 | — |
| `0x32ba` | bit 4 set ⇒ the 67.5 MHz reference variant (the vendor's label for this clock is FSC; the expansion is **unknown**) | `0xbc` |
| `0x32bb` | bit 3 clear ⇒ the ICS9161 clock path (not ICS307) | `0x07` |
| `0x32d0` | VRAM size in 16 MiB units | 128 MiB |
| `0x32e0` | `(v >> 2) & 0xf` = texture-memory code | `0xd` = 128 MiB **per Cougar**; the addressable space is also 128 MiB because allocation is mirrored ([§11.2.2](11-textures.md)) |
| `0x32e1`, `0x32e2`, `0x32e3` | latched fields of `PY_SDRAMCSR` (§2.3.5) | — |
| `0x32e8` | multi-Cougar core clock, MHz | `0x53` = 83 |

(`drm-wildcat/wildcat_regs.h`)

```c
/* Board config-header straps (byte reads; DetermineConfiguration3) */
#define WC_STRAP_NCOUGARS	0x32a4	/* & 0xf = total cougar count */
#define WC_STRAP_CLKGENC0	0x32b2	/* clkgen C0 MHz; the selected frequency is this * 2 */
#define WC_STRAP_FLAGS		0x32b9	/* bit2: VTG bit18; bit4: shared PLL bank; bit7: suppress 1-cougar VCC bit1 */
#define WC_STRAP_VRAM		0x32d0	/* VRAM size in 16MB units */
#define WC_STRAP_TEXMEM		0x32e0	/* (v >> 2) & 0xf -> texture memory size */
```

The probe reads exactly these five bytes and refuses to bind on an implausible Cougar count or a
zero clock; that check is quoted in [§1.9.1](01-hardware-overview.md) and
[§3.4.4](03-probe-init-and-safety.md).

The texture-memory nibble is decoded by table, and an unrecognised code means "no pool" rather than
a guess (`drm-wildcat/wildcat_main.c`):

```c
static u32 wc_texmem_from_strap(u8 strap)
{
	switch ((strap >> 2) & 0xf) {
	case 0x4:		return 0x1000000u;	/*  16 MB */
	case 0x8:		return 0x2000000u;	/*  32 MB */
	case 0x9: case 0xc:	return 0x4000000u;	/*  64 MB */
	case 0xa: case 0xd:	return 0x8000000u;	/* 128 MB */
	case 0xe:		return 0x10000000u;	/* 256 MB */
	default:		return 0;
	}
}
```

Other header fields are consumed by the vendor's machine start and land verbatim in Cougar
registers: `CG_TXTMEMCTRL` (`0x8098` = `0xdc00c000`), `CG_FRMBUFMEMCTRL` (`0x80d8` = `0x6a550133`),
`CG_RFRSHCTRL` (`0x80e8` = `0x00000680`), the unnamed `0x8160` (`0x60f6c6a7`) and `0x8180`
(`0x040e0002`), plus `PY_TBUSCTL` — all measured identical to the values the vendor would derive,
because the boot firmware already programmed them **[HW]**. See [§3.4](03-probe-init-and-safety.md).

Bytes `0x32ac`–`0x32b1` read `3d 3d 44 10 44 10` — the subsystem id `3d3d:1044` with the device
half repeated. The bus controller loads configuration dword `0x2c` from this very header word, along
with the vendor/device, class/revision and the device-specific dwords `0x44`, `0x50` and `0x58`
([§1.2.1](01-hardware-overview.md), [§1.9.1](01-hardware-overview.md)) **[HW]**; drivers read the
subsystem from configuration space, which is why no binary reads it here. The DDX renders the second
copy at `0x32b0`/`0x32b1` as a board version string **[VENDOR]**.

---

## 2.6 Interrupts and acknowledgement routing

### 2.6.1 The two levels

There is a single top-level status register, `PY_CSR`, and two second-level *leaves* that must be
serviced through other registers:

| `PY_CSR` bit | Leaf | Where the leaf lives |
|---|---|---|
| `INT_COUGAR` `0x00080000` | per-Cougar vertical-retrace (VRT) / paused-DMA flags | routed `CG_CSR` at `0x8044` (§2.11.1) |
| `INT_TOMCAT` `0x00800000` | LM75 OS pin; flat-panel connect | `0x31e4` bit 4; `0x31c0` bit 1 |
| `0x00770000` (the six DMA/error bits) | none | acknowledged in `PY_CSR` itself |

### 2.6.2 What is write-1-to-clear, and what is not

Bits 16–18 and 20–22 are **evidenced W1C**: the vendor's DMA ISR acknowledges them by writing them
back as 1 with the mask `0x770000` **[VENDOR]**. Bit 19 (`INT_COUGAR`) and bit 23 (`INT_TOMCAT`) are
deliberately *excluded* from that mask, and their W1C-ness is **not decidable** from the binaries;
for both, the vendor services the second-level leaf instead.

`INT_COUGAR` is **level-driven**, proven by exhaustive negative: no ordinary vendor path ever writes
it back as 1, yet the shipping driver does not livelock, and when the vendor cannot service the leaf
it masks `IE_COUGAR` and retries in 10 ms — the remedy for a level, not for a latch **[VENDOR]**.
Whether the level is the OR of the raw per-Cougar pending bits or of `(pending & enable)` is
**unknown**.

The Linux driver writes all of bits 0–23 back (`WC_INTR_ACK_MASK`); for a bit that is not W1C that
write is inert.

### 2.6.3 The acknowledgement order

Leaf first, then the top-level source, then re-install the enable byte (`drm-wildcat/wildcat_dma.c`):

```c
	if (status & WC_INTR_SUBSYS) {
		u32 csr = readl(wc->regs + WC_STATUS);
		u32 ack = csr & WC_STATUS_KEEP;
		...
		writel(ack, wc->regs + WC_STATUS);
		readl(wc->regs + WC_STATUS);
	}
	...
	if (status & WC_INTR_TOMCAT)
		wc_thermal_irq(wc);

	/* W1C-ack every top-level status bit we saw; preserve demand enables. */
	writel((status & WC_INTR_ACK_MASK) | wc_intr_enable_mask(wc),
	       wc->regs + WC_INTR_STATUS);
	readl(wc->regs + WC_INTR_STATUS);	/* posted-write flush */
```

The enable byte has exactly one writer, so a park or a thermal mask cannot clobber an enable it does
not know about (`drm-wildcat/wildcat_dma.c`, `wc_intr_enable_mask()`):

```c
u32 wc_intr_enable_mask(const struct wildcat_device *wc)
{
	u32 sources = WC_INTR_DMA_GROUP;

	if ((wc->vblank_irq_enabled || wc->swap_vrt_armed) &&
	    !wc->vblank_polling && !wc->gsr_park_depth && !wc->subsys_stormed)
		sources |= WC_INTR_SUBSYS;
	if (wc->thermal_irq_armed && !wc->thermal_irq_pending &&
	    !wc->thermal_irq_stormed)
		sources |= WC_INTR_TOMCAT;
	return WC_INTR_EN(sources);
}
```

### 2.6.4 The routing invariant, and the storm it prevents

Because `INT_COUGAR` is a level and a leaf acknowledgement only reaches the Cougars the routing
write-enables:

> **The routing in force at the acknowledgement must write-enable a superset of the Cougars
> write-enabled by the routing in force when the source was armed.**

Violating it livelocks the line. Measured in a controlled five-second park on one Cougar of two:
**11 280 843 interrupts, ≈2.26 M/s**, with `PY_CSR` reading `0x8e080080` — `INT_SUBSYS` and
`INT_ACTIVE` set and every error bit clear — recovering the instant the resting routing was restored
**[HW]**. The driver bounds it as a backstop (`drm-wildcat/wildcat_regs.h`):

```c
/* Consecutive INT_SUBSYS acks with no reachable leaf before the source is
 * masked.  1024 is ~700 us of livelock at the measured 2.26 M/s and cannot be
 * reached with a sane routing, where every edge carries a leaf bit. */
#define WC_SUBSYS_NOLEAF_MAX	1024u
```

Copying the vendor's shape here would be wrong: its acknowledgement loop is per-pipe, but this board
has one pipe, so the loop runs once and installs the Cougar-0-only word — one of the two routings
that storm. The vendor is safe because it *arms* under that same word. The invariant is symmetry,
not iteration **[VENDOR]**.

### 2.6.5 `GE_RST` and the vendor's real reset levers

`PY_CSR` bit 2 is named `GE_RST` by the dump and **nothing more can be proved**. Every `PY_CSR`
write in all four vendor binaries has been enumerated; none sets bit 2 (two read-modify-write masks
merely preserve it) **[VENDOR]**. It reads 0 at rest **[HW]**. The vendor's actual reset controls are
BAR1 `0x3184`, BAR1 `0x3198` and PCI config dword `0x4c` bit 0 (§2.3.6). Writing `GE_RST` to find
out what it does is exactly the class of experiment the safety rules forbid.

---

## 2.7 The Tomcat window and the command FIFO port

### 2.7.1 Per-unit addressing

Tomcat registers live at

```
BAR1 0x4000 + cbus * 0x400 + tc * 0x100 + reg
```

with three named registers **[VENDOR]**:

| Word | Offset within the unit | Name |
|---|---|---|
| `0x1004` | `+0x10` | `TC_CSR` |
| `0x1008` | `+0x20` | `LAST_VAL_HDR` (the dump's own spelling — no `TC_` prefix) |
| `0x1010` | `+0x40` | `TC_CONFIG` |

`TC_CSR` bits, from `WCReadProcStatus` **[VENDOR]**: `0x4` idle, `0x100` REQ error, `0x200` CRS
error, `0x1000` `PROC_ERR_0`, `0x2000` `PROC_ERR_1`. On this board `0x4010` reads `0x00000c05` —
read twice, identically **[HW]** (`drm-wildcat/wildcat_regs.h`). After a geometry-engine stall both
units read `0x00000511` — REQ error, not idle — with the same `LAST_VAL_HDR` on both
([§5.14.3](05-2d-engine.md#5143-when-the-restore-runs)) **[HW]**:

```c
#define WC_TC_STAT		0x4010
#define WC_TC_STAT_IDLE		0x4u
```

### 2.7.2 The broadcast alias at `0x6000`

`BAR1 0x6000 + X` is the **broadcast alias** of `0x4000 + cbus*0x400 + tc*0x100 + X`. The vendor's
machine start settles it without a datasheet: it writes `TC_CONFIG` at `0x4040` when there is one
Tomcat and at `0x6040` otherwise, starts every Tomcat with a single write of `1` to `0x6010`, and
then polls readiness per unit at `0x4010 + stride` **[VENDOR]**. The same window carries the clock
registers (§2.8), whose broadcast forms are `0x6050`, `0x6080`, `0x60a0`, `0x60b0`, `0x60c0`.

### 2.7.3 Offset zero is the command FIFO port

`BAR1 0x6000 + 0` is the Cougar/JFB command FIFO when written by the CPU
(`drm-wildcat/wildcat_regs.h`):

```c
#define WC_JFB_ENGINE	0x6000	/* Cougar/JFB 2D command FIFO (PIO) */
```

The aperture rule, which is about the port and not about the routing:

> **Never CPU-store to BAR1 `0x6000 + 0` while the broadcast routing `0x010f01ff` is installed.**
> Restore the resting routing first.

A fast-clear packet pushed word-by-word into that port under that routing took a bus error at
`afar 0x7f700106000` and panicked the machine **[HW]**. Ordinary *displaced* writes in the `0x6000`
window under the broadcast routing are production-proven — the mode-set path does them on every
mode-set — and the vendor's own machine start contains no undisplaced store into this window at all;
it feeds the FIFO by DMA to TBus target `0x6000` instead **[VENDOR]**.

### 2.7.4 The engine-idle ladder

Four rungs, and the last one is not optional: the DMA-side rungs can all read idle while a
rasterizer sweep is still in flight, which presents a partial frame **[HW]**
(`drm-wildcat/wildcat_dma.c`):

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

---

## 2.8 Clock and PLL registers

### 2.8.1 The bank layout

Clock registers are per-bank inside the Tomcat window, stride `0x400`; only banks 0 (`0x4000`) and 1
(`0x4400`) are ever addressed individually **[VENDOR]**:

| BAR1 | Word | Role |
|---|---|---|
| `0x4090` / `0x4490` | `0x1024` / `0x1124` | memory-clock configuration, per bank |
| `0x40a0` / `0x44a0` | `0x1028` / `0x1128` | auxiliary (FSC) PLL data |
| `0x40b0` / `0x44b0` | `0x102c` / `0x112c` | **video PLL data** |
| `0x40c0` / `0x44c0` | `0x1030` / `0x1130` | PLL load strobe for that bank |
| `0x6050`, `0x6080` | `0x1814`, `0x1820` | memory-clock, broadcast |
| `0x60a0`, `0x60b0` | `0x1828`, `0x182c` | auxiliary / video PLL data, broadcast |
| `0x60c0` | `0x1830` | strobe, broadcast |

None of these has a vendor name; their *functions* are proved by their producers **[VENDOR]**. When
the board straps a shared video-PLL bank — true here — the per-pipe stride disappears and pipe 0's
bank is used for every pipe.

### 2.8.2 The video PLL word

31-bit-wide fields over the vendor's tables, with a 67.5 MHz reference on this board
(`drm-wildcat/wildcat_pll.h`):

```
  bit  31     : 1
  bits 30..24 : ctrl[m]
  bits 23..20 : Pval[p2]
  bits 19..16 : Pval[p1]
  bits 15..14 : 0
  bits 13.. 8 : n_code(n)
  bits  7.. 0 : m_code(m)
```

```c
static inline u32 wc_pll_encode(u32 m, u32 n, u32 p1, u32 p2)
{
	return 0x80000000u | (wc_pll_ctrl(m) << 24) |
	       ((u32)wc_pll_pval[p2] << 20) | ((u32)wc_pll_pval[p1] << 16) |
	       (wc_pll_n_code(n) << 8) | wc_pll_m_code(m);
}
```

Output is `67500 kHz * M / (N * P1 * P2)`, with `M` 3–72 and a VCO floor banded by `M`. The encoding
is **hardware-validated** against three words this driver never writes, so they carry the boot
firmware's programming: the two auxiliary-PLL banks `0x40a0` = `0xaa57004e` and `0x44a0` =
`0xaa67281d`, and the unused pipe-1 video bank `0x44b0` = `0xb26728f8`. The encoder reproduces all
three bit-for-bit **[HW]**. The pipe-0 video word `0x40b0` = `0xa9273f78` decodes to 78 750 kHz and
agrees with the measured scanout period to 0.0000 % **[HW]**, but it is the driver's *own* output
and so is a timing check, not independent validation of the encoding. Field semantics and the solver
are [§4.6](04-display-and-modeset.md).

### 2.8.3 The load strobe, and why it must not be a read-modify-write

(`drm-wildcat/wildcat_modeset.c`, `wc_pll_load()`)

```c
/* PLL bank load strobe (pipe 0 == the shared bank at the same offset) */
static void wc_pll_load(struct wildcat_device *wc, u32 word)
{
	writel(word, wc->regs + WC_PLL_DATA);
	writel(0x1000, wc->regs + WC_PLL_STROBE);
	udelay(10);
	writel(0, wc->regs + WC_PLL_STROBE);
}
```

`0x1000` is bit 12 of a per-PLL load-enable mask: the sibling bank strobes `0x44c0` with `0x1000`,
and the broadcast `0x60c0` is strobed with `0x111` by the clock programmer and `0x1111` by the clock
shutdown — one bit per data word, though which bit belongs to which word is **unknown**
**[VENDOR]**. No vendor binary ever *reads* any of the three strobe offsets. Across the four vendor
binaries they take **38 stores = 19 assert/deassert pairs**: 16 pairs of literal `0x1000` on the
video/FSC banks `0x40c0` and `0x44c0`, and 3 pairs of literal `0x111` on the memory bank `0x60c0`,
each assert followed after ~10 µs by a literal `0` **[VENDOR]**.

`0x40c0` is **write-only** (§2.14): its read value varies under identical conditions, so a
read-modify-write would OR non-state into a load-enable mask **[HW]**.

### 2.8.4 Registers that must never be written

| BAR1 | Word | Name | Why |
|---|---|---|---|
| `0x8140` | `0x2050` | `CG_BUSPLLCTRL` | board-header bus-PLL value |
| `0x8144` | `0x2051` | `CG_TXTPLLCTRL` | board-header texture-PLL value |
| `0x8148` | `0x2052` | `CG_FRMBUFPLLCTRL` | board-header framebuffer-PLL value |
| `0x80d8` | `0x2036` | `CG_FRMBUFMEMCTRL` | DDR timing |
| `0x80e8` | `0x203a` | `CG_RFRSHCTRL` | DRAM refresh |

**[VENDOR]** — the same five listed in [§1.10.6](01-hardware-overview.md). Note also that the
vendor's clock shutdown parks `CG_BUSPLLCTRL` at `0x001ac100` and
**nothing in that driver ever restores it** — a real hole in its own lifecycle, transcribed here
rather than corrected.

`CG_VIDPLLCTRL` (`0x80f0`, word `0x203c`) is **never written by any vendor driver**: the Solaris
display-register structure has a hole where it would be, the 41 stores of the mode-set register load
do not include its displacement, and the DDX only *reads* it in its register dump — that dump is the
sole source of the name **[VENDOR]**. Live value `0x801080f0` **[HW]**. The per-mode clock is
programmed through the `0x40b0`/`0x40c0` pair instead.

---

## 2.9 The graphics subsystem routing register

`CG_GSR`, BAR1 `0x8040` (word `0x2010`). Fresh-boot value `0x010f0103` **[HW]**.

```
  bits 31:16 : 0x010f, fixed in every word any vendor or the Linux driver installs
  bits 15:8  : a one-hot select
  bits  7:0  : a per-Cougar mask
```

The words the drivers install are composed from a fixed base and a per-Cougar select
(`drm-wildcat/wildcat_regs.h`):

```c
#define WC_GSR_ROUTE_BASE	0x010f0000u
#define WC_GSR_ROUTE_COUGAR(i)	(0x101u << (i))
#define WC_GSR_ROUTE_ALL	0x1ffu
#define WC_GSR_BOOT		0x010f0103
```

| Name | Value here | Use |
|---|---|---|
| main | `0x010f0103` | the resting routing; scanout composition happens under it |
| load | `0x010f0101` | Cougar 0 only |
| slave | `0x010f0202` | the second Cougar of the same head |
| broadcast | `0x010f01ff` | everything selected |
| per-Cougar walk | `(0x101 << i) \| 0x010f0000` — `0x010f0101`, `0x010f0202` here | selects one Cougar so a read is attributable to it; the form both vendor dumps install before reading a routed register |

How the three working words are derived from the Cougar count, and the storm rule that governs
moving between them, are [§1.8.1](01-hardware-overview.md).

That the low byte is specifically a **write**-enable and `[15:8]` a read-select is **[INFERRED]**
(the vendor reads four registers under the load word and writes the same four under the main word);
the arithmetic only proves that different low bytes address different Cougar sets. What the nine low
bits of `0x010f01ff` individually mean is **unknown**.

Writing the register is not a bare store. Whenever the `0xff00` field changes, the vendor strobes
`CG_DOG_TRACK_TIMING` (`0x80cc`, word `0x2033`) with its own value ten times; and any routing that
selects fewer Cougars than the one the routed subsystem source was armed under must be entered
through the park helper, which masks that source first (§2.6.4). The reference driver carries both
rules in one function — the second as a machine-checkable warning
(`drm-wildcat/wildcat_modeset.c`, `wc_write_gsr()`):

```c
	if (!wc->gsr_park_depth &&
	    (wc_intr_enable_mask(wc) & WC_INTR_EN(WC_INTR_SUBSYS)) &&
	    ((wc->gsr_main & 0xffu) & ~(val & 0xffu)))
		drm_WARN_ONCE(&wc->drm, true,
			      "GSR %08x drops cougar(s) %02x with the routed subsystem IRQ armed\n",
			      val, (wc->gsr_main & 0xffu) & ~(val & 0xffu));

	writel(val, wc->regs + WC_CG_GSR);
	if ((old ^ val) & 0xff00)
		for (i = 0; i < 10; i++)
			writel(readl(wc->regs + WC_CG_DOG_TRACK),
			       wc->regs + WC_CG_DOG_TRACK);
```

Two routings also produce two distinct stable scanout compositions, so a routing walk is visible on
screen for its duration **[HW]**.

---

## 2.10 The Cougar display and CRTC block

Words `0x2010`–`0x206b`, BAR1 `0x8040`–`0x81ac`, routed by `CG_GSR`. "Short name" is the RHEL3
kernel dump's spelling; a blank means the register has **no vendor name** and stays numeric. The
`Driver` column names the constant in `drm-wildcat/wildcat_regs.h` where one exists. Values in
`At rest` are the boot-firmware state with no driver loaded **[HW]**.

| Word | BAR1 | Short name | Driver | At rest | Notes |
|---|---|---|---|---|---|
| `0x2010` | `0x8040` | `CG_GSR` | `WC_CG_GSR` | `0x010f0103` | §2.9 |
| `0x2011` | `0x8044` | `CG_CSR` | `WC_STATUS` | `0x00000005` | §2.11.1 |
| `0x2012` | `0x8048` | `LAST_VALID_HEADER` | `WC_CG_LAST_VALID_HDR` | `0x5b000001` | §2.11.2 |
| `0x2013` | `0x804c` | *(status dump only)* | `WC_CG_REQ_FIFO` | — | **a read POPS**, §2.11.2 |
| `0x2014` | `0x8050` | `CG_FRMLN` | `WC_CG_FRAME_LINE` | `0x00320147` | §2.11.3 |
| `0x2015` | `0x8054` | `CG_FRMLNINT` | — | `0x00000000` | scanline interrupt compare; never programmed |
| `0x2016` | `0x8058` | `CG_GCFG` | — | `0x00001011` | Cougar/pipe composition; inherited from the boot firmware |
| `0x2017` | `0x805c` | `CG_RSLVRCTRL` | `WC_CG_RESOLVER` | `0x83ff1400` | resolver tile geometry |
| `0x2018` | `0x8060` | — (DDX: `__CG_REG_MULTISAMPLE_EVEN_LINK`) | `WC_CG_MSLINK0` | `0x00003fdf` | Solaris string "MultisampleLinkBank0" |
| `0x2019` | `0x8064` | — (DDX: `__CG_REG_MULTISAMPLE_ODD_LINK`) | `WC_CG_MSLINK1` | `0x14003bff` | "MultisampleLinkBank1" |
| `0x201a` | `0x8068` | `CG_DSPCLPLOWPOS` | `WC_CG_CLIP_LOW` | `0x00000000` | `y<<16 \| x` |
| `0x201b` | `0x806c` | `CG_DSPCLPHIGHPOS` | `WC_CG_CLIP_HIGH` | `0x03ff04ff` | `y<<16 \| x` |
| `0x201c` | `0x8070` | `CG_DADSKTPSIZE` | `WC_RESOLUTION` | `0x03ff04ff` | `(h-1)<<16 \| (w-1)`; also clips CPU decode of every plane to this rectangle ([§1.5.2](01-hardware-overview.md)) |
| `0x201d` | `0x8074` | `CG_DACFG` | `WC_CONFIG` | `0x1a0b0088` | bits 23:16 = log2(stride px) |
| `0x201e` | `0x8078` | `CG_IMGBUFBASE0` | `WC_FB32_ADDR0` | `0x08000000` | bus address in BAR0 |
| `0x201f` | `0x807c` | `CG_IMGBUFBASE1` | `WC_FB32_ADDR1` | `0x08800000` | |
| `0x2020` | `0x8080` | `CG_OVRLYBUFBASE0` | `WC_FB8_ADDR0` | `0x09000000` | |
| `0x2021` | `0x8084` | `CG_OVRLYBUFBASE1` | `WC_FB8_ADDR1` | `0x09200000` | |
| `0x2022` | `0x8088` | `CG_DEPTHBUFBASE` | `WC_CG_DEPTH_ADDR` | `0x09400000` | |
| `0x2023` | `0x808c` | `CG_STENBUFBASE` | `WC_CG_STENCIL_ADDR` | `0x09c00000` | |
| `0x2024` | `0x8090` | `CG_FRMBUFINVLDBASE` | `WC_CG_INVALID_ADDR` | `0x09e00000` | never CPU-decodable, and nothing at or above it decodes ([§1.5.2](01-hardware-overview.md)) |
| `0x2025` | `0x8094` | `CG_TXTPRECTRL` | — | `0x00000000` | **no producer in any vendor binary** |
| `0x2026` | `0x8098` | `CG_TXTMEMCTRL` | — | `0xdc00c000` | bits 31:28 are the texture-size nibble of strap `0x32e0`; read, never write |
| `0x2027`–`0x202a` | `0x809c`–`0x80a8` | `CG_CLRMODECTRL0..3` | `WC_COLOR_MODE0` | see §2.10.2 | |
| `0x202b` | `0x80ac` | `CG_CURSORCTRL` | `WC_CG_CURSOR_CTRL` | `0x00001e1f` | §2.10.3 |
| `0x202c` | `0x80b0` | `CG_CURSORPOS` | `WC_CG_CURSOR_POS` | `0x80000001` | |
| `0x202d` | `0x80b4` | — (DDX: `__CG_REG_CURSOR_SHAPE_DATA`) | `WC_CG_CURSOR_SHAPE` | — | auto-incrementing port |
| `0x202e` | `0x80b8` | — (DDX: `__CG_REG_CURSOR_PALETTE_DATA`) | `WC_CG_CURSOR_PALETTE` | — | auto-incrementing port |
| `0x202f` | `0x80bc` | — (DDX: `__CG_REG_PALETTE_INDEX`) | `WC_CMAP_INDEX` | — | §2.10.4 |
| `0x2030` | `0x80c0` | — (DDX: `__CG_REG_PALETTE_DATA`) | `WC_CMAP_DATA` | — | auto-incrementing, not readable |
| `0x2031` | `0x80c4` | `CG_RAMDACCTRL` | `WC_CG_RAMDAC_CTRL` | `0x08330000` | per-Cougar index in bits 15:12 |
| `0x2032` | `0x80c8` | `CG_MISRSTAT` | `WC_MISR` | — | §2.11.5 |
| `0x2033` | `0x80cc` | — (DDX: `__CG_REG_DOG_TRACK_TIMING`) | `WC_CG_DOG_TRACK` | `0x90206c20` | the routing strobe of §2.9 |
| `0x2034` | `0x80d0` | `CG_PIXELFIFODACTRL` | `WC_CG_FIFO_DA_CTRL` | — | pixel-FIFO timing bytes |
| `0x2035` | `0x80d4` | `CG_PIXELFIFOCTRL` | `WC_CG_FIFO_CTRL` | — | |
| `0x2036` | `0x80d8` | `CG_FRMBUFMEMCTRL` | — | `0x6a550133` | **never write** |
| `0x2037` | `0x80dc` | — | `WC_CG_TIMING_LATCH` | — | written `1` after all timing registers; a commit/latch strobe **[INFERRED]** |
| `0x2038` | `0x80e0` | `CG_EXTEVENTCTRL` | — | — | **no producer in any vendor binary** |
| `0x2039` | `0x80e4` | `CG_DPMSCTRL` | `WC_DPMS_STATE` | `0x00000003` | 0 off, 1 suspend, 2 standby, 3 on |
| `0x203a` | `0x80e8` | `CG_RFRSHCTRL` | — | `0x00000680` | **never write** |
| `0x203b` | `0x80ec` | `CG_VTGCTRL` | `WC_CG_VTG_CTRL` | `0x030f1521` | §2.10.5 |
| `0x203c` | `0x80f0` | `CG_VIDPLLCTRL` | — | `0x801080f0` | **never written by any vendor driver** (§2.8.4) |
| `0x203d` | `0x80f4` | `CG_VIDCLKCTRL` | `WC_CG_VIDEO_CLK_CTRL` | — | §2.10.5 |
| `0x203e` | `0x80f8` | `CG_HORZBLANK` | `WC_CG_HBLANK` | — | `total<<16 \| active`, in **pixel pairs** (value = pixels / 2) |
| `0x203f` | `0x80fc` | `CG_HORZSYNC` | `WC_CG_HSYNC` | — | `end<<16 \| start`, in **pixel pairs** |
| `0x2040` | `0x8100` | `CG_HORZSHFTEN` | `WC_CG_HSHIFT_EN` | — | |
| `0x2041`–`0x2046` | `0x8104`–`0x8118` | `CG_VERTBLANKP0..P5` | `WC_CG_VBLANK_P(i)` | — | half-lines |
| `0x2047`–`0x204c` | `0x811c`–`0x8130` | `CG_VERTSYNCP0..P5` | `WC_CG_VSYNC_P(i)` | — | half-lines |
| `0x204d` | `0x8134` | `CG_MVDCTRL` | `WC_CG_MVIEW_DONE` | — | |
| `0x204e` | `0x8138` | `CG_MVPIXELALGNCTRL` | `WC_CG_MVIEW_ALIGN` | — | |
| `0x204f` | `0x813c` | `CG_MVPIXELALGNDLY` | — | — | four vendor producers; the Linux driver never writes it |
| `0x2050`–`0x2052` | `0x8140`–`0x8148` | `CG_BUSPLLCTRL`, `CG_TXTPLLCTRL`, `CG_FRMBUFPLLCTRL` | — | — | **never write**; `0x8140` has never been read here either (§2.15.3) |
| `0x2053`–`0x2055` | `0x814c`–`0x8154` | — | — | — | no vendor name, no producer, never read on this board |
| `0x2056` | `0x8158` | — | `WC_CG_MSLINK2` | `0x000011db` | Solaris string "MultisampleBank2Link" |
| `0x2057` | `0x815c` | — | `WC_CG_MSLINK3` | `0x01000ac0` | "MultisampleBank3Link" |
| `0x2058` | `0x8160` | — | — | `0x60f6c6a7` | a board-header value installed at machine start; **unnamed** |
| `0x2059` | `0x8164` | `CG_MVDRAWSTAT` | `WC_CG_DRAW_STAT` | `0x00000000` | §2.11.4 |
| `0x205a`–`0x205c` | `0x8168`–`0x8170` | — | — | — | no vendor name, no producer, never read on this board |
| `0x205d`–`0x205f` | `0x8174`–`0x817c` | *(status dump only)* | — | — | the three readback registers, §2.11.6; guarded idle reads are stable |
| `0x2060` | `0x8180` | — | — | `0x040e0002` | board-header value; **unnamed** |
| `0x2061`–`0x2063` | `0x8184`–`0x818c` | — | — | — | no vendor name, no producer, never read on this board |
| `0x2064` | `0x8190` | — | — | `0x16131412` | DDR timing word selected from the PROM table; **unnamed** |
| `0x2065` | `0x8194` | — | — | `0x19161514` | DDR timing word; **unnamed** |
| `0x2066` | `0x8198` | — | — | `0x0f11100e` | DDR timing word; **unnamed** |
| `0x2067` | `0x819c` | — | — | `0x16151616` | DDR timing word; **unnamed** |
| `0x2068` | `0x81a0` | — | — | `0x12131412` | DDR timing word; **unnamed** |
| `0x2069` | `0x81a4` | — | — | `0x16181617` | DDR timing word; **unnamed** |
| `0x206a` | `0x81a8` | — | `WC_CG_UNBLANK0` | — | written `0xffffffff`; "output unblank" **[INFERRED]** |
| `0x206b` | `0x81ac` | — | `WC_CG_UNBLANK1` | — | written `0x03ffffff` |

### 2.10.1 Scanout geometry

`WC_RESOLUTION` is `(h-1) << 16 | (w-1)`; `WC_CONFIG` carries `log2(stride in pixels)` in bits
23:16 over a constant the mode-set supplies (`logw << 16 | 0x1a000088`, matching the boot value
`0x1a0b0088` at a 2048-pixel stride). The scanout base registers hold **bus addresses** inside
BAR0, so a driver subtracts BAR0's base to get an aperture offset (`drm-wildcat/wildcat_regs.h`):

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

Buffer placement is [§4.3.2](04-display-and-modeset.md) and
[§12.3.1](12-buffers-and-presentation.md); the CPU-decodable span is
[§4.3.3](04-display-and-modeset.md).

### 2.10.2 Colour-mode descriptors (CMC)

Four descriptors select how the RAMDAC interprets a pixel, chosen per pixel by a hidden tag plane.
The values the vendor firmware and Solaris ever program, and the driver's own
(`drm-wildcat/wildcat_regs.h`):

```c
#define WC_CMC_IMAGE32		0x00010000	/* Linux/RHEL3 truecolor value */
#define WC_CMC_IMAGE24_NATIVE	0x00160400	/* Solaris/OBP-native TC24 value */
/* Console/OBP restore set for slots 0..3: */
#define WC_CMC_CONSOLE0		0x00160400	/* TC24 image (unused at console) */
#define WC_CMC_CONSOLE1		0x00160551	/* 8bpp indexed overlay (console) */
#define WC_CMC_CONSOLE2		0x00160792	/* LUT-routed 24-bit image */
#define WC_CMC_CONSOLE3		0x00160550	/* 8bpp gray overlay */
```

The four boot values were captured with the module unloaded **[HW]**; a lifecycle that hands the
console back must restore these, not the driver's truecolor word. The driver writes **all four**
slots with the same value so the per-pixel tag becomes irrelevant, inside a vblank window
(`drm-wildcat/wildcat_modeset.c`):

```c
/* Write the four CG_COLOR_MODE_CTRL descriptors inside a vblank window. */
void wc_write_cmc(struct wildcat_device *wc, const u32 cmc[4])
{
	int i;

	wc_vblank_window_open(wc, false);
	for (i = 0; i < 4; i++)
		writel(cmc[i], wc->regs + WC_COLOR_MODE0 + 4 * i);
	wc_vblank_window_close(wc);
}
```

Descriptor semantics are [§4.5.1](04-display-and-modeset.md) and
[§12.2.2](12-buffers-and-presentation.md).

### 2.10.3 Cursor

A 32×32 4-bpp RAMDAC sprite. `CG_CURSORCTRL` carries an **op-class tag** in bits 18:16 that selects
which auto-incrementing port the following writes feed: the vendor writes tag 2 (`0x020000`) for a
position update and tag 6 (`0x060000`) for a shape or palette load **[VENDOR]**. The reference
driver writes tag 6 for **every** cursor operation, moves included, and the cursor works on
hardware; tag 2 has not been shown to be required **[HW]**.

The rest of the word: bits 7:0 and 15:8 are the X and Y **edge-clip** amounts — the columns and rows
to skip when the sprite hangs off the left or top edge, which is what the reference driver writes
there ([§4.14.1](04-display-and-modeset.md)) — and bit 19 is the doublewide stretch, cleared by the
mode-set. The boot value `0x00001e1f` has no tag selected and `0x1e`/`0x1f` in those two bytes
**[HW]**; whether the boot firmware is using them as a size−1 pair is **unknown**. `CG_CURSORPOS` is
`Y << 16 | X` with 12-bit fields and bit 31 = hidden.

(`drm-wildcat/wildcat_regs.h`)

```c
#define WC_CURSOR_ENABLE	0x00060000	/* CURSOR_CONTROL enable/mode bits */
#define WC_CURSOR_OFF		0x80000000	/* CURSOR_POSITION bit31 = cursor off */
#define WC_CURSOR_PAL_RESET	0x80000000	/* CURSOR_PALETTE_DATA index reset */
#define WC_CURSOR_SIZE		32		/* hw cursor is 32x32 (WCInitHWCursor) */
#define WC_CURSOR_SHAPE_DWORDS	128		/* 32x32 * 4bpp = 512 B = 128 dwords */
```

The shape port takes 128 dwords (nibble per pixel, index 0 transparent); the palette port takes a
reset word then the colours (`drm-wildcat/wildcat_cursor.c`):

```c
	writel(WC_CURSOR_ENABLE, wc->regs + WC_CG_CURSOR_CTRL);
	for (i = 0; i < WC_CURSOR_SHAPE_DWORDS; i++)
		writel(shape[i], wc->regs + WC_CG_CURSOR_SHAPE);
	writel(WC_CURSOR_PAL_RESET, wc->regs + WC_CG_CURSOR_PALETTE);
	writel(fg, wc->regs + WC_CG_CURSOR_PALETTE);
	writel(bg, wc->regs + WC_CG_CURSOR_PALETTE);
```

A move rewrites only control and position, with off-screen edges handled by a clip shift:

```c
	writel(WC_CURSOR_ENABLE | (clipy << 8) | clipx,
	       wc->regs + WC_CG_CURSOR_CTRL);
	writel((((u32)cy & 0xfff) << 16) | ((u32)cx & 0xfff),
	       wc->regs + WC_CG_CURSOR_POS);
```

### 2.10.4 CLUT

Write the entry index to `0x80bc`, then stream values to `0x80c0`, which auto-increments. Entries
are 10 bits per channel packed blue:green:red (`drm-wildcat/wildcat_regs.h`):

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

**The CLUT cannot be read back** — a software shadow is the only restore source **[VENDOR]**.

### 2.10.5 Timing, VTG and the video clock

The two axes use **different** units, and the horizontal one is easy to invert. Horizontal registers
count **pixel pairs** — two dots per clock, so the register value is half the pixel count, and the
active field is `w >> 1`: at 1280×1024 `CG_HORZBLANK`'s active half is `0x280` = 640 = 1280/2.
Vertical registers count **half-lines**, twice the line value; the vendor's mode tables store twice
the VESA line values and the hardware confirms it (`CG_VERTBLANKP5` = `0x08540800` = 2132<<16 | 2048
for 1024 active of 1066 total) **[HW]**. Only the P5 pair is programmed with real values; P0–P4 are
written zero on a single-head board (`drm-wildcat/wildcat_modeset.c`, `wc_modeset()`).

`CG_VTGCTRL` is composed from a base, the two sync polarities, a dots-shift field and — on the final
enable write only — a further `0xf0000` (`drm-wildcat/wildcat_regs.h`):

```c
#define WC_VTG_CTRL_BASE	0x2		/* the vendor's base word... */
#define WC_VTG_CTRL_BIT18	0x40000		/* ...or 0x40002 on the boards that strap bit 18 (wc->vtg_bit18) */
#define WC_VTG_CTRL_HSYNC_POS	0x1000000	/* DRM_MODE_FLAG_PHSYNC */
#define WC_VTG_CTRL_VSYNC_POS	0x2000000	/* DRM_MODE_FLAG_PVSYNC */
```

The shift field and the final word, from `drm-wildcat/wildcat_modeset.c`, `wc_modeset()`:

```c
	shift = n == 1 ? 5 : n * 4 + 0xd;
	vtg_full = vtg | shift << 8;
	...
	vtg_final = (vtg_full & ~2u) | 1;
	vtg_final |= 0xf0000;
```

The complete bit inventory, as far as it is proven:

| Bit(s) | Meaning |
|---|---|
| `0` | enable; set only by the final write |
| `1` | video-timing **blank**, 1 = blanked — the timing write carries it set, the final enable write clears it, and the vendor's DPMS routine toggles this bit and nothing else. No binary names it; the meaning is **[INFERRED]** from those two behaviours |
| `5` | read-only hardware status: the driver writes `0x030f1501` and reads back `0x030f1521` **[HW]** |
| `15:8` | dots-per-clock shift = `5` for one Cougar, `4n + 0xd` otherwise (`0x15` for two) **[VENDOR]** |
| `19:16` | the final enable write sets all four (`\| 0x000f0000`), and the boot value `0x030f1521` already contains them. Two are named separately by the vendor: **bit 16 sync-on-green** and **bit 17 composite sync**, which it *clears* on those paths (neither reference driver drives them); **bit 18** is the one board-header strap `0x32b9` bit 2 selects in the base word (`WC_VTG_CTRL_BIT18`, §2.5) **[VENDOR]**. What bit 19 means is **unknown** |
| `24`, `25` | positive HSync, positive VSync **[VENDOR]** |

`CG_VIDCLKCTRL` carries a dots-per-clock field `dpc<<20 | dpc<<16 | dpc<<12` with
`dpc = log2(Cougar count)` — `0x00111000` for two Cougars, `0` for one, plus bit 1 on a one-Cougar
board whose strap `0x32b9` bit 7 does not suppress it. It is written **five** times across the
mode-set: bare, `| 0x01000000`, `| 0x01000001` under the slave routing, `| 0x01000001` again under
the load routing, then `| 0x03000001` after the timing word — with a 1000 µs settle after each of
the first four **[VENDOR]**. The ordered transcript is [§4.9.1](04-display-and-modeset.md).

### 2.10.6 Multisample link banks

Four registers, `0x8060`, `0x8064`, `0x8158`, `0x815c`. The boot firmware leaves all four **set**;
both the Solaris driver's video init and the Linux driver clear them to zero before loading a mode
**[HW]**. The two vendor halves reach them through *different* apertures for the same registers: the
RHEL3 kernel writes `0x8060`/`0x8064`/`0x8158`/`0x815c` directly (`CGInitMSBuffer`, value
`0xf00000`, under the broadcast routing), while the Solaris driver writes the `0xa000` alias of the
same window (`0xa060`/`0xa064`/`0xa158`/`0xa15c`, value `0`, under the resting routing) — see
§2.2.3 **[VENDOR]**.

---

## 2.11 Cougar status and diagnostic registers

### 2.11.1 `CG_CSR` (`0x8044`, word `0x2011`)

One register carries the request-processor status *and* the routed interrupt leaf.

| Bit | Meaning | Evidence |
|---|---|---|
| `0x1` | written to start the Cougars at machine start | **[VENDOR]** |
| `0x4` | **idle** — the vendor prints "Cougar:%ld is not idle" when clear | **[VENDOR]** |
| `0x10` | request data present; drain through `0x804c` | **[VENDOR]** |
| `0x100` | request error — "Cougar:%ld has a request error" | **[VENDOR]** |
| `0x10000` | VRT (vblank) interrupt enable | **[VENDOR]** |
| `0x20000` | a second per-head enable; named only from a vendor header, **unproven** | **[INFERRED]** |
| `0x1000000` | VRT pending; **W1C** — the vendor ORs it into the write only when the read showed it set | **[VENDOR]** |
| `0x10000000` | paused-DMA pending | **[VENDOR]** |

(`drm-wildcat/wildcat_regs.h`)

```c
#define WC_STATUS	0x8044
#define WC_STATUS_DONE	0x00000004	/* 2D engine idle/done */
#define WC_STATUS_VRT_EN	0x00010000	/* enable vblank flag */
#define WC_STATUS_VRT_PEND	0x01000000	/* vblank pending (w1c) */
#define WC_STATUS_PAUSE_PEND	0x10000000	/* paused-DMA pending (w1c) */
#define WC_STATUS_KEEP		0x007f000b	/* bits preserved on write */
#define WC_CSR_REQ_DATA		0x00000010	/* request data present (0x804c) */
#define WC_CSR_REQ_ERR		0x00000100	/* request error */
```

`0x007f000b` is the vendor's own keep mask, used on every read-modify-write of this register. The
Solaris `jfb_vrt_intr` keeps bit 16 with that mask while something still wants VRT and drops it with
the variant `0x7e000b` when nothing does; the RHEL3 kernel's enable updater
(`WCUpdateInterruptsCallback`) clears the same bit with `& 0xfffeffff` instead **[VENDOR]**. Boot
value `0x00000005`, loaded value `0x00010005` — bit 16 is the driver's **[HW]**.

One vendor path is defective and is transcribed here rather than corrected:
`jfb_clr_pending_vrt_intr`'s "clear pending *without* preserving the enable" branch writes
`(csr & 0x7f000b) | 0x01000000`, and `0x7f000b` *contains* bit 16 — so an already-set enable
survives and that branch never actually disarms VRT. The only caller that takes it is that driver's
suspend path **[VENDOR]**.

### 2.11.2 Last valid header and the request FIFO

`0x8048` holds the last command header the Cougar accepted; the boot value `0x5b000001` is a
PassToken close **[HW]**. `0x804c` is the request-FIFO read port and **every read pops a word** —
`WCReadProcStatus` drains up to ten while `CG_CSR & 0x10` stays set, re-reading `CG_CSR` between
each **[VENDOR]**. Both are only attributable to one Cougar under a single-Cougar routing.

The driver exposes both read-only, with the destructive pop behind a module parameter
(`wildcat_kms.reqfifo_peek=1`) and the per-Cougar walk — which writes `CG_GSR` — behind another
(`wildcat_kms.cougar_probe=1`). Decoding the header is [§8.4.2](08-command-stream.md).

### 2.11.3 `CG_FRMLN` (`0x8050`, word `0x2014`)

The beam position. Measured over 4000 samples at 1920×1080 **[HW]**:

| Bits | Meaning |
|---|---|
| `[15:0]` | **half-lines**, counting 0 through exactly `2 * vtotal` (maximum observed 2250, the programmed value) |
| `[20:16]` | a 5-bit frame counter, wrapping every 32 frames and advancing at the refresh rate (59.66/s measured) |
| `21` | set in all 4000 samples; meaning **unknown** |
| `[31:22]` | zero in all samples; **unproven** |

(`drm-wildcat/wildcat_scanout.h`)

```c
#define WC_FRMLN_HALF_LINE_MASK	0x0000ffffu
#define WC_FRMLN_FRAME_MASK	0x001f0000u
#define WC_FRMLN_FRAME_SHIFT	16
#define WC_FRMLN_UNKNOWN21	0x00200000u
```

The half-line unit is confirmed against the timing registers the same driver programs. It is
read-only here and is the source for scanout-position timestamps
([§4.12.1](04-display-and-modeset.md)).

`CG_FRMLNINT` (`0x8054`) is a scanline **interrupt compare** by name; it has never been programmed
or tested.

### 2.11.4 `CG_MVDRAWSTAT` (`0x8164`, word `0x2059`)

**Read-only** — nothing in nine binaries writes it. The bit layout comes from the vendor's frame
tracking arithmetic, calibrated by a companion routine that fills its inputs from the cached vertical
blank end and width — which fixes the units as **scanlines** **[VENDOR]**:

| Bits | Meaning |
|---|---|
| `[15:0]` | current scan line within the frame |
| `[19:16]` | frame counter since tracking began |
| `20` | missed/overflow flag |
| `[31:21]` | **unproven** |

⚠ The vendor's `CGFrameTracking` reads this register with the **broadcast** routing `0x010f01ff`
installed. Do not copy that routing: it is the one the aperture rule of §2.7.3 forbids around the
FIFO port. The vendor's own user-space path `CGGetFrameUsage` uses the per-head form
`(0x101 << head) | 0x010f0000` instead, which is the safe shape and the one to replay **[VENDOR]**.

It reads `0x00000000` on this board under all three routings, at idle and after 2D and 3D work,
because nothing arms frame tracking — the vendor's user-space path refuses unless a swap interval is
set **[HW]**. It is *not* a primitive counter. `CG_FRMLN` is the answer to "where is the beam";
this register is surfaced but unused. Whether reading it is destructive is **unknown**.

### 2.11.5 `CG_MISRSTAT` (`0x80c8`, word `0x2032`)

A frame-signature register: write 0 to arm, and the next whole frame is signed.

| Bit | Meaning |
|---|---|
| `31` | VALID |
| `30` | discarded by the vendor without comment; **unknown** |
| `[29:0]` | the signature (`0x3fffffff`) |

(`drm-wildcat/wildcat_main.c`, `wc_misr_access()`)

```c
#define WC_MISR_VALID	BIT(31)
#define WC_MISR_SIG	0x3fffffffu

static void wc_misr_access(struct wildcat_device *wc, bool arm, u32 *out)
{
	if (arm) {
		writel(0, wc->regs + WC_MISR);
		readl(wc->regs + WC_DMA_CTRL);
	} else {
		*out = readl(wc->regs + WC_MISR);
	}
}
```

The read of `PY_DMACSR` after arming is the vendor's own flush **[VENDOR]**. Two other things the
vendor does around it were **measured harmful and rejected**: routing the read to the load word
never went VALID here and broke frame atomicity, and bracketing arm and read with vblank waits was
ineffective and perturbing **[HW]**. Why the routed read does not go VALID on this
one-pipe/two-Cougar board is **unknown**. Uses are [§15.3](15-testing-and-instruments.md).

### 2.11.6 The three readback registers

`WCReadProcStatus` also reads three registers that have **never been read on this board**
**[VENDOR]**:

| Word | BAR1 | Name | Decode |
|---|---|---|---|
| `0x205d` | `0x8174` | Pipeline Routing Readback | `0x08000000` subsystem is the RBUS token owner · `0x10000000` pass-through mode · `0x20000000` RBUS processing a read/blit · `0x40000000` RBUS ready · `0x80000000` last word of read/blit in the setup-unit output FIFO |
| `0x205e` | `0x8178` | Subblock Status Readback | 16 FIFO not-empty/not-full flags, then per-subblock idle bits: request processor, setup-unit input mux, setup unit, RBUS→SU, RP→SU, pixel iterator, texel iterator, texture processor, RBUS→TP, SU→TP, RBUS→texel input, readback controller, resolvers 0–3 |
| `0x205f` | `0x817c` | RBus Status Readback | printed raw; no bit decode in the vendor driver |

These names are `WCReadProcStatus`'s own phrasing and they are the best available description of
the Cougar's internal architecture. Reading them here would be a first read of an unproven offset (§2.15).

---

## 2.12 The Cougar pipeline register file

Words `0x2080`–`0x20ef` (BAR1 `0x8200`–`0x83bc`). These are **written through the command stream**,
not by MMIO stores; the vendor's `/proc` dump does read them through the display window. The
machine-checked form of everything in this section is `drm-wildcat/wildcat_cougar_regs.h` — the
register enum, the four bank bases, the load-word macros and the build-time assertions — and the
Mesa driver carries a byte-identical copy of that file.

### 2.12.1 The bank windows and the load word

Four windows of 24 consecutive registers, one opcode each. Two further load opcodes, `0x6d` and
`0x6e`, address register files that are **not** in this map at all (§2.12.4):

| Opcode | Name | Window |
|---|---|---|
| `0x61` | LoadRasterizationRegisters | `0x2080`–`0x2097` |
| `0x62` | LoadTextureRegisters | `0x2098`–`0x20af` |
| `0x63` | LoadFragmentRegisters | `0x20b0`–`0x20c7` |
| `0x64` | LoadFragmentSystemRegisters | `0x20c8`–`0x20df` |

(`drm-wildcat/wildcat_cougar_regs.h`)

```c
/* The command word that loads ONE register out of bank `op`. */
#define WC_CG_LOAD(op, off) \
	(WC_CG_OPCODE(op) | (1u << ((unsigned int)(off) - WC_CG_BANK_##op##_BASE)))

/* ...and one that loads an inclusive RUN of registers, `first` through `last`
 * (payloads still follow in ascending register order). */
#define WC_CG_LOAD_RANGE(op, first, last) \
	(WC_CG_OPCODE(op) | \
	 ((2u << ((unsigned int)(last) - WC_CG_BANK_##op##_BASE)) - \
	  (1u << ((unsigned int)(first) - WC_CG_BANK_##op##_BASE))))
```

Word count is `popcount(mask) + 1`; payloads follow in **ascending register order**. The map from
bank bit to register offset is **derived, not read from a name table** — no binary prints a bank word
beside a register name — and is pinned by roughly twenty semantic coincidences plus about fifty
build-time assertions in the header, so a wrong base is a build failure rather than a silent
behaviour change **[INFERRED]**. The strongest single confirmation: a nine-operand Solaris word
lands on nine consecutively named registers whose names *are* the operand names.

Words in the `0x61`–`0x64` range that are **not** bank loads must not be decoded through the
formula: the geometry primitive terminator `0x61c00000` and the six primitive BEGIN words are
consumed by the Tomcat microcode, never by the Cougar bank decoder.

### 2.12.2 Bank contents

Bank `0x61` — LoadRasterizationRegisters, `0x2080`–`0x2097`:

| Word | Name | Word | Name |
|---|---|---|---|
| `0x2080` | `CG_GCR` | `0x208c` | `CG_DEPTH` |
| `0x2081` | `CG_VPXOFF` | `0x208d` | `CG_DEPTHFACTOR` |
| `0x2082` | `CG_VPYOFF` | `0x208e` | *(hole)* polygon-offset units |
| `0x2083` | `CG_PTCTRL` | `0x208f` | `CG_TXTS` |
| `0x2084` | `CG_LNCTRL` | `0x2090` | `CG_TXTT` |
| `0x2085` | `CG_LNSTPAT` | `0x2091` | `CG_TXTR` |
| `0x2086` | `CG_LNSMTHFILTER` | `0x2092` | `CG_TXTQ` |
| `0x2087` | `CG_PLYGNCTRL` | `0x2093` | `CG_FOGCLR` &nbsp;⚠ mislabel, §2.12.5 |
| `0x2088` | `CG_USRCLRIMGCLMPLOW` | `0x2094` | `CG_BGCLR` |
| `0x2089` | `CG_USRCLRIMGCLMPHIGH` | `0x2095` | `CG_SPECCLR` |
| `0x208a` | `CG_ZOOMX` | `0x2096` | `CG_FOGFACTOR` |
| `0x208b` | `CG_ZOOMY` | `0x2097` | *(hole)* |

Bank `0x62` — LoadTextureRegisters, `0x2098`–`0x20af`:

| Word | Name | Word | Name |
|---|---|---|---|
| `0x2098` | `CG_TXTCFG` | `0x20a4` | `CG_TXTMAP9BASEADD` |
| `0x2099` | `CG_TXTBDRCLR` &nbsp;⚠ mislabel, §2.12.5 | `0x20a5` | `CG_TXTMAP10BASEADD` |
| `0x209a` | `CG_TXTLODCLMP` | `0x20a6` | `CG_TXTMAP11BASEADD` |
| `0x209b` | `CG_TXTMAP0BASEADD` | `0x20a7` | `CG_TXTMAP12BASEADD` |
| `0x209c` | `CG_TXTMAP1BASEADD` | `0x20a8` | `CG_TXTMAP13BASEADD` |
| `0x209d` | `CG_TXTMAP2BASEADD` | `0x20a9` | `CG_TXTMAP14BASEADD` |
| `0x209e` | `CG_TXTMAP3BASEADD` | `0x20aa` | `CG_TXTMAP15BASEADD` |
| `0x209f` | `CG_TXTMAP4BASEADD` | `0x20ab` | *(hole)* texture colour key |
| `0x20a0` | `CG_TXTMAP5BASEADD` | `0x20ac` | *(hole)* misc control |
| `0x20a1` | `CG_TXTMAP6BASEADD` | `0x20ad` | *(hole)* GL border colour, packed RGBA8 |
| `0x20a2` | `CG_TXTMAP7BASEADD` | `0x20ae` | `CG_TXTSETUPPTR` |
| `0x20a3` | `CG_TXTMAP8BASEADD` | `0x20af` | `CG_TXTSETUPCTRL` |

Bank `0x63` — LoadFragmentRegisters, `0x20b0`–`0x20c7`:

| Word | Name | Word | Name |
|---|---|---|---|
| `0x20b0` | `CG_TXTENV` | `0x20bc` | `CG_BLNDREF` |
| `0x20b1` | `CG_TXTENVBLNDCLR` | `0x20bd` | `CG_BLNDMASK` |
| `0x20b2` | `CG_FOGCTRL` | `0x20be` | `CG_DLCTRL` |
| `0x20b3` | `CG_SCISSORLOW` | `0x20bf` | `CG_IMGWRTMASK` |
| `0x20b4` | `CG_SCISSORHIGH` | `0x20c0` | `CG_MSCTRL` |
| `0x20b5` | `CG_CLRTST1CTRL` | `0x20c1`–`0x20c6` | *(holes)* |
| `0x20b6` | `CG_CLRTST2CTRL` | `0x20c7` | *(hole)* the flush-trailer register |
| `0x20b7` | `CG_ADTSTCTRL` | | |
| `0x20b8` | `CG_STENCTRL` | | |
| `0x20b9` | `CG_STEN` | | |
| `0x20ba` | `CG_BLNDCTRL` | | |
| `0x20bb` | `CG_BLNDCNSTCLR` | | |

Bank `0x64` — LoadFragmentSystemRegisters, `0x20c8`–`0x20df`:

| Word | Name | Word | Name |
|---|---|---|---|
| `0x20c8` | `CG_WNDORG` | `0x20d4` | `CG_MSBUFRDBASE` |
| `0x20c9` | `CG_DSKTPCLPCTRL` | `0x20d5` | `CG_MSBUFWRTBASE` |
| `0x20ca` | `CG_DSKTPCLP0LOW` | `0x20d6` | `CG_FASTCLREN` |
| `0x20cb` | *(hole; clip 0 HIGH by sequence)* | `0x20d7` | `CG_FASTCLRIMGEN` |
| `0x20cc` | `CG_DSKTPCLP1LOW` | `0x20d8` | `CG_FASTCLRIMG` |
| `0x20cd` | `CG_DSKTPCLP1HIGH` | `0x20d9` | `CG_FASTCLRDEPTH` |
| `0x20ce` | `CG_DSKTPCLP2LOW` | `0x20da` | `CG_FASTCLRSTEN` |
| `0x20cf` | `CG_DSKTPCLP2HIGH` | `0x20db` | `CG_PIXELBUFRDBASE` |
| `0x20d0` | `CG_MSKCTRL` | `0x20dc`–`0x20df` | *(holes)* |
| `0x20d1` | `CG_PLSCTRL` | | |
| `0x20d2` | `CG_ACCUMBUFBASE` | | |
| `0x20d3` | `CG_PIXELBUFWRTBASE` | | |

Holes are offsets neither dump names. Five of them have a **proven function** but still no name, and
must not be given invented `CG_*` spellings: `0x208e` polygon-offset units (paired with `0x208d` in
the word `0x61006000`), `0x20ab` texture colour key, `0x20ac` misc control (the texture colour
mask), `0x20ad` the GL border colour, and `0x20c7` the flush trailer both vendors emit as
`0x63800000`.

### 2.12.3 The indexed LUT ports

Six index/data pairs sit **above** the last bank window and have no bank bit; fixed-length bulk
opcodes load them **[VENDOR]**:

| Words | Ports | Opcode | Total words (header + payload) |
|---|---|---|---|
| `0x20e4`/`0x20e5` | `CG_PIPECLRTBLINDX`/`DATA` | `0x65` LoadPipelineColorTable | `0x101` |
| `0x20e6`/`0x20e7` | `CG_CLRMTRXINDX`/`DATA` | `0x66` LoadColorMatrix | `0x15` |
| `0x20e8`/`0x20e9` | `CG_PLGNSTPINDX`/`DATA` | `0x67` LoadPolygonStipple | `0x21` |
| `0x20ea`/`0x20eb` | `CG_FOGTBLINDX`/`DATA` | `0x68` LoadFogTable | `0x21` |
| `0x20ec`/`0x20ed` | `CG_JTROFFTBLINDX`/`DATA` | `0x6a` LoadJitterOffsetTable | `0x81` |
| `0x20ee`/`0x20ef` | `CG_JTRSHFLTBLINDX`/`DATA` | **none known** | — |

Opcodes `0x69`, `0x6b` and `0x6c` are absent from the vendor validator's table, so the last pair is
an honest gap: either the port is MMIO-only or there is an opcode that has not been seen. One
candidate exists and is unproven — the reference driver emits `0x6c000000` followed by 32 zero words
inside the multisample frame, and 32 is the size of the jitter-shuffle table
([§8.4.2](08-command-stream.md)). Whether that word loads this port is **unknown**.

### 2.12.4 Registers that are not in this map

Two opcodes are shaped like bank loads but target register files that no vendor name table covers
and that no MMIO offset reaches.

`0x6d LoadTexStageRegisters`: the word is `0x6d << 24 | stage << 16 | mask`, with a **16-bit** mask
(the vendor validator masks with `0xffff`, not `0xffffff`) and stage `0xff` meaning broadcast. Each
stage has four registers — combine equation, RGB source/operand control, alpha source/operand
control, environment colour — and none of them is in the MMIO map **[VENDOR]**
(`drm-wildcat/wildcat_cougar_regs.h`):

```c
#define WC_CG_OP_LOAD_TEX_STAGE_REGISTERS	0x6d	/* 16-bit mask */
#define WC_CG_OP_LOAD_FAST_CLEAR_GRADIENT_REGS	0x6e
```

Instances: `0x6d00000f`, `0x6d01000f` and `0x6d02000f` load all four registers of stages 0, 1 and 2
(`drm-wildcat/wildcat_3d_client.h`), and `0x6dff0001` is the RHEL3 kernel's broadcast teardown of
register 0. See [§11.10.1](11-textures.md).

`0x6e LoadFastClearGradientRegs` is a `popcount(mask) + 1` register load like the four banks, with a
24-bit mask, but its target register file is likewise absent from the MMIO map and its register
names are **unknown**. The Solaris DDX's tracer string table is the only place it is named, spelled
`LoadFastClearGradiengRegs` — vendor typo included **[VENDOR]**. See
[§8.4.2](08-command-stream.md).

### 2.12.5 Four defects in the vendor name tables

Four defects, none of them "fixed" here. Two — 2 and 4 — appear in **both** dump functions, which is
what proves the two name tables are one source rather than two independent transcriptions. Defects 1
and 3 are the kernel dump's alone; the DDX table gets both of those right **[VENDOR]**:

1. *(kernel dump only)* `CG_TXTS` (`0x208f`) is read and printed **twice**, and `0x208e` is skipped
   entirely. The DDX long-name table does print `0x208e`, as `__CG_PCI_REG_DEPTH_BIAS`; that
   reading is unproven here, so the offset stays numeric.
2. *(both dumps)* The line labelled `CG_DSKTPCLP0HIGH` **reads `0x208b`** (which is `CG_ZOOMY`)
   instead of the `0x20cb` its position demands. `0x20cb` therefore has no verbatim name and is
   named only by sequence. The DDX dump has the identical defect: it reads byte `0x822c` twice.
3. *(kernel dump only)* `CG_FOGCLR` on `0x2093` is a **mislabel** — the register is the 2D
   **foreground** colour. The working fog path sends the fog colour to `CG_FOGCTRL`'s group and the
   ramp through opcode `0x68`, and never sets bank-`0x61` bit 19; the 2D solid fill loads `0x2093`
   with a foreground colour and renders correctly. The DDX long-name table calls it
   `__CG_PCI_REG_FG_COLOR` — the right name — which the reference driver keeps as the alias
   `CG_PCI_FG_COLOR`.
4. *(both dumps)* `CG_TXTBDRCLR` on `0x2099` is a **mislabel** — that register takes the packed
   size/format/wrap word, and the GL border colour is at `0x20ad`. Three producers in two
   independent vendor code bases agree: a texture record's payloads land in wire order with the
   address-mode word second and the border colour last (bit 21 of the bank word).

### 2.12.6 Decoded bit fields

The full decodes belong to chapters 9–11; the ones already proven at register level:

| Register | Field | Meaning |
|---|---|---|
| `CG_PLYGNCTRL` `0x2087` | `[4:0]` / `[9:5]` | X / Y stipple pattern phase |
| | `[14:10]` / `[19:15]` | X / Y index mask, `size - 1` |
| | `23` | polygon offset armed |
| | `29` | opaque/background enable |
| | `30` | stipple enable |
| | `31`, `28` | polygon smooth |
| `CG_TXTENV` `0x20b0` | `[2:0]` | RGB function: 1 REPLACE, 2 MODULATE, 3 DECAL, 4 BLEND |
| | `[5:3]` | alpha function: 1 REPLACE, 2 MODULATE, 4 BLEND — no DECAL code is ever emitted in this field |
| `CG_CLRTST1CTRL` `0x20b5` | `[23:0]` | key colour |
| | `25` | compare enable **[INFERRED]** — the only producer sets it on enable and there is no disable path |
| `CG_GCR` `0x2080` | `0` | geometry mode |
| `CG_USRCLRIMGCLMPLOW/HIGH` | — | colour-clamp min / max, driven by a colour-clamp GL extension |
| `CG_ZOOMX`/`CG_ZOOMY` | — | an s12.19 pair |

Two derived constants worth quoting because they are asserted at build time
(`drm-wildcat/wildcat_cougar_regs.h`):

```c
#define WC_CG_PLYGNCTRL_STIPPLE_ENABLE		0x40000000u
#define WC_CG_PLYGNCTRL_STIPPLE_XMASK(n)	(((n) - 1u) << 10)
#define WC_CG_PLYGNCTRL_STIPPLE_YMASK(n)	(((n) - 1u) << 15)
```

### 2.12.7 Registers with no enable bit latch across processes

`CG_PLYGNCTRL` and `CG_DLCTRL` are gated by **no mode enable outside themselves** — unlike the
registers the geometry-mode word (`CG_GCR`) re-arms every frame. Whatever a client last wrote,
including `CG_PLYGNCTRL` bit 30 and the `CG_DLCTRL` raster operation, stays latched in the device
until something rewrites it, and **outlives the process** that set it: a
fresh context that believes the register is at its default emits nothing and silently inherits the
previous client's value **[HW]**. Any driver tracking "did I already write this register" must arm
that tracker at initialisation so the first frame of every context writes a known default. Registers
gated by a geometry-mode enable bit are not exposed, because the mode word goes out every frame.

---

## 2.13 Driven and never-driven: the audit

`drm-wildcat/tests/regaudit.py` parses the register header, decodes every bank word in the kernel
driver and the Mesa driver, and classifies each of the 96 banked registers by what the emitting file
means: `DRIVEN-GL` (a GL path computes the value), `DRIVEN-2D` (a KMS/2D path does),
`BOOTSTRAP-ONLY` (only the replayed vendor default state writes it), `NEVER`.

The tool's raw output classes **41 of the 96** banked registers as not reachable from a GL call or
the KMS/2D path (raw: 36 `DRIVEN-GL`, 19 `DRIVEN-2D`, 33 `BOOTSTRAP-ONLY`, 8 `NEVER`). **Two of the
constants it decodes are false positives**, and the corrected result is the interesting one:
`0x63adc42b` and `0x62fc4c5b` are entries of the two multisample jitter tables in
`drm-wildcat/wildcat_dma.c`, not command words — their top bytes merely collide with bank opcodes,
exactly the hazard the tool's own exclusion list exists for. Removing them moves twelve registers
and raises the not-reachable count to **53**:

| Class | Count | Meaning |
|---|---|---|
| `DRIVEN-GL` | 36 | a GL path computes the value |
| `DRIVEN-2D` | 7 | reachable only from the 2D/KMS path |
| `BOOTSTRAP-ONLY` | 40 | written once by the replayed vendor default state |
| `NEVER` | 13 | no producer anywhere in either driver |

**Never driven (corrected):** `0x2097`, `0x20ae`, `0x20af`, `0x20c1`, `0x20c2`, `0x20c3`, `0x20c4`,
`0x20c5`, `0x20c6`, `0x20dc`, `0x20dd`, `0x20de`, `0x20df`.

**Driven from the 2D path only:** `0x208c` `CG_DEPTH`, `0x2093` (the 2D foreground colour),
`0x20c9` `CG_DSKTPCLPCTRL`, `0x20d0` `CG_MSKCTRL`, `0x20d2` `CG_ACCUMBUFBASE`, `0x20d4`/`0x20d5`
`CG_MSBUFRDBASE`/`WRTBASE`. "The register works" and "GL can reach it" are different claims for
these.

Independently of what *this* stack drives, four registers have **no producer in any of nine vendor
binaries** **[VENDOR]**:

| Register | Note |
|---|---|
| `CG_TXTSETUPPTR` `0x20ae` | the only **named** register inside the four bank windows that no vendor binary writes; the unnamed holes `0x2097`, `0x20c1`–`0x20c6` and `0x20dc`–`0x20df` have no producer anywhere either |
| `CG_TXTPRECTRL` `0x2025` | appears only in the two register-dump functions |
| `CG_EXTEVENTCTRL` `0x2038` | the "external sync / genlock gate" reading is **refuted**: the whole genlock and framelock path uses `0x3188`, `0x31a0`, `0x204d`, `0x204e`, `0x204f` |
| `CG_CLRTST2CTRL` `0x20b6` | written only by the bulk default-state word, value `0x07000000`; what that value means is **unknown** |

Display-block registers the Linux stack never writes: `0x2015`, `0x2016`, `0x2025`, `0x2026`,
`0x2036`, `0x2038`, `0x203a`, `0x203c`, `0x204f`, `0x2050`–`0x2052`, `0x2058`, `0x205d`–`0x205f`,
`0x2060`, `0x2064`–`0x2069`; plus the four it only ever reads — `0x2012`, `0x2013` (a read pops),
`0x2014` and `0x2059`.

Neither the Mesa driver nor the Xorg driver maps MMIO at all: Mesa carries a byte-identical copy of
the register header purely to build command words, and the Xorg driver probes through the kernel
mode-setting interface. **All register access in this stack is in the kernel driver** **[INFERRED]**
— from inspection of both trees, not from a runtime check.

---

## 2.14 Write-only, destructive-read and unstable registers

| Register | Behaviour |
|---|---|
| `0x40c0` | **Write-only.** Its read value is not state: it depends on *who* reads and on which register was read immediately before. Pristine it reads `0x00000001`; six identical back-to-back reads from userland all returned `0x00010005`; from inside the kernel it reads `0x00320872`; and after a predecessor read of `0x805c`, `0x3008` or `0x40b0` it returns `0x01010005`, `0x00320874` or `0x0036078a` respectively. It is not the predecessor's data either. Never read-modify-write it **[HW]** |
| `0x44c0`, `0x60c0` | the same strobe register in the sibling and broadcast banks. **Never read on this board**; the vendor writes both and reads neither **[VENDOR]**, so treating them as write-only is **[INFERRED]** |
| `0x31c0`, `0x31d8`, `0x31dc`, `0x31e0`, `0x31e4` | bits 31:8 are not state (§2.4.5); only the low byte is **[HW]** |
| `0x804c` | a read **pops** the request FIFO and consumes anything behind it **[VENDOR]** |
| `0x80bc`/`0x80c0` (CLUT) | not readable; a software shadow is the only restore source **[VENDOR]** |
| `0x80b4`/`0x80b8` (cursor shape/palette) | auto-incrementing write ports; not readable **[VENDOR]** |
| `PY_SDRAMCSR` bits 15 and 23 | self-clearing command bits: written 1, read 0 **[VENDOR]** |
| `PY_SDRAMCSR` bit 25 | W1C (the CBR event) **[VENDOR]** |
| `PY_CSR` bits 16–18, 20–22 | W1C **[VENDOR]**; bits 19 and 23 **not decidable** |
| `CG_CSR` bit 24 | W1C **[VENDOR]** |
| `CG_CSR` bits 24/28, `CG_FRMLN`, DMA pointers | genuinely live — they differ between back-to-back reads because the hardware is advancing, not because the read is unstable |

The discipline that finds these: **capture the whole state set twice and diff it.** A field that
differs between two back-to-back reads cannot be restored by writing the saved value. The driver's
lifecycle instrument does exactly this and prints `NOT STABLE` per field; it is how the `0x40c0`
question was closed for free.

---

## 2.15 Read safety

On this platform an MMIO bus error is a **kernel panic**, not an error return, in either direction —
read or write. A wedged engine poisons the entire BAR1 aperture. See
[§1.10](01-hardware-overview.md) and [§3.14](03-probe-init-and-safety.md); the rules that bear on
the register map are:

- **Read only from an enumerated allowlist**, never from a rule about which ranges "look mapped".
  The bar for adding an offset is a **prior successful read of that exact offset on this board**.
  "The vendor writes it" is not enough.
- **No sweep or range mode.** Both panics that cost a power cycle came from reading offsets chosen
  by a rule rather than by enumeration.
- Decode any panic with `BAR1 offset = AFAR − 0x7f700100000`; the `ERROR(n):` lines above the panic
  are the only thing that names the offset.
- PCI **config** space is safe by comparison and is the only aperture that answers on a dead device
  — but **dword reads only**.

### 2.15.1 Proven fatal

| Access | Result |
|---|---|
| 32-bit **read** of BAR1 `0x00000` | irrecoverable bus error, panic (`afar 0x7f700100000`) **[HW]** |
| CPU **store** to BAR1 `0x6000 + 0` under routing `0x010f01ff` | irrecoverable bus error, panic (`afar 0x7f700106000`) **[HW]** |
| any ordinary MMIO access once a wedge has poisoned the aperture | panic. A *guarded* read (§2.15.5) returns `-EIO` instead; the board then needs a reboot or a power cycle **[HW]** |
| any MMIO access after a PCI power-management reset | config space survives byte-identical, MMIO is dead **[HW]** |

### 2.15.2 Read successfully on this board

These are the offsets that constitute the allowlist: every one has a prior successful read on this
board. Anything not listed here has never been read.

| Group | Offsets |
|---|---|
| Python | `0x3000`, `0x3004`, `0x3008`, `0x3014`, `0x3020`, `0x3040`, `0x3044`, `0x3048`, `0x3050` |
| GPIO | `0x31b0`, `0x31c0`, `0x31d8`, `0x31dc`, `0x31e0`, `0x31e4` |
| Straps | `0x32a0`–`0x32ef` (as bytes or as 20 words) |
| Tomcat / clocks | `0x4010`, `0x4020`, `0x40a0`, `0x40b0`, `0x40c0`, `0x4410`, `0x4420`, `0x44a0`, `0x44b0` |
| Display window | every word `0x8040`–`0x8098` **except `0x804c`** (a read pops the request FIFO, §2.11.2, and it has never been read here); `0x809c`–`0x80a8`; `0x80ac`, `0x80b0`, `0x80c4`, `0x80c8`, `0x80cc`, `0x80d8`, `0x80e4`, `0x80e8`, `0x80ec`, `0x80f0`; `0x8118`, `0x8130`, `0x8158`, `0x815c`, `0x8160`, `0x8164`, `0x8180`, `0x8190`–`0x81a4` |
| Alias probe | `+0x40` and `+0x5c` at `0x400` steps across `0x8000`–`0xbfff`, plus `0xc000`, `0xe000`, `0x10000`, `0x18000` |
| PROM window | `0x1f200`–`0x1f22f` (DDR table), `0x1f400`–`0x1f40f` (FRUID header), `0x1fb33`–`0x1fbdf` (the ManR record) — all byte-identical to the expansion-ROM BAR |
| Guarded, by the vendor re-initialisation replay ([§3.7.6](03-probe-init-and-safety.md)) | `0x3184`, `0x3190`, `0x31a4`, `0x31a8`, `0x31ac`, `0x31d0`; `0x4090` (`0x101`), `0x4490` (`0x110`), `0x6050` (`0x001b8233`), `0x6080` (`0x00138446`); `0x80f4`. Each was read through the guarded accessor and the replay completed, so each answers; the values in brackets are the healthy ones the replay checks before it will run |
| Guarded status experiment | `0x8174`, `0x8178`, `0x817c`; values and limits below |

The idle status experiment read `0x4020=0x00403007`, `0x4420=0x00403007`,
`0x8174=0x48ff0303`, `0x8178=0xfffffe00`, `0x817c=0x058005b1`, twice with identical
values **[HW]**. X and graphics/MISR readers were stopped, `nofbdev=1`, `sync` preceded
the module, and every access used `sparc64_readl_guarded`. This establishes healthy idle
readability, not safe post-wedge reads or writable/restorable state.

### 2.15.3 Cited by the vendor's save list, but never read here

These offsets are **not** in the allowlist. The vendor's own save list reads them, so they are
plausible, but "the vendor reads it" is not warrant enough on a board where a bad read is a panic.
The reference driver reads them only behind `wildcat_kms.lifecycle=2`, and that path **announces
each offset before touching it** so a fault names its own cause.

| Group | Offsets |
|---|---|
| Python | `0x3028` |
| GPIO | `0x3198` (the vendor and the re-initialisation replay only ever write it) |
| Display window | `0x80d0`, `0x8140` |

The same opt-in tier re-reads `0x3004` and `0x3020`, which *do* have a prior successful read; they
are in the tier only because the unconditional capture does not take them.

`0x804c` is also deliberately excluded from the userland tools, because the read pops the FIFO.
`0x44c0`, its broadcast alias `0x60c0`, and the unnamed words inside `0x8000`–`0x80ff` that appear
in neither table above are **suspect** — they are the unseparated candidates for one of the two
panics — and have not been read since.

### 2.15.4 The breadcrumb

Because a wedged board panics on the next probe's first register access, the driver records its
state in PCI config space — the one aperture that still answers — and refuses to bind if the
previous run did not end cleanly (`drm-wildcat/wildcat_kms.h`):

```c
#define WC_MARK_CLEAR	0x00	/* clean shutdown; board believed sane */
#define WC_MARK_ACTIVE	0x5a	/* driving the engine right now */
#define WC_MARK_WEDGED	0x5b	/* engine wedged; refuse re-probe until reset */
```

It is written to `PCI_INTERRUPT_LINE`, which is free scratch on this host bridge and which the
vendor driver itself writes — proving the device implements it read/write **[VENDOR]**. A board
reset clears it: a power cycle through PCI `RST#`, and in the one measured case a warm reboot as well
([§1.10.7](01-hardware-overview.md)) **[HW]**. Override with `wildcat_kms.ignore_wedge=1` only if
the board is known sane.

### 2.15.5 Guarded accessors

On a kernel that provides them (`SPARC64_HAVE_GUARDED_MMIO`, [§1.10.1](01-hardware-overview.md)),
`sparc64_readl_guarded()` returns `-EIO` instead of panicking when the device answers with a bus
error. That changes the read-safety rule in one way only: a guarded read of an offset outside the
allowlist risks a *failed* read, not the machine. It does not make the offset safe to use, and it
does not protect writes — a posted write can still fault after the guard window closes. The reference
driver reaches for the guarded form only where a wedge is first noticed, and keeps ordinary
`readl()` everywhere else, because every guarded access takes a global lock:

| Access | Why it is guarded |
|---|---|
| the interrupt handler's routed `CG_CSR` read, and the read that flushes its leaf acknowledgement | the first register an interrupt touches after the Cougar stops answering |
| `CG_FRMLN` for DRM's scanout-position query, and in the in-stream vertical-retrace wait | DRM calls it unprompted, from vblank timestamping and cursor updates |
| `CG_CSR` for the vertical-retrace enable/disable and arm/disarm, and when a texture copy re-enables the routed interrupt | reached during teardown after a fault |
| `CG_MISRSTAT` | a debugfs read can arrive at any time |
| `0x3004` and `CG_CSR` in recovery's preflight | proves the aperture answers before any reset write |

When one of them fails, the driver latches its wedge state, writes the breadcrumb, and — with a
guarded store to `PY_CSR` — masks every board interrupt source. Without that last step the still
answering Python block keeps asserting the shared line, the handler can no longer service the leaf,
and the operating system disables the interrupt line for good, which also kills a later in-place
recovery **[HW]**.

---

## 2.16 Open questions and unverified items

**Still open, and worth settling.** Each of these has a safe experiment that would close it.

- **Status interpretation under load.** `LAST_VAL_HDR` (`0x4020`/`0x4420`) and the three
  readback registers `0x8174`–`0x817c` now have successful, stable idle reads (§2.15.2).
  `LAST_VAL_HDR` has also been read during two live stalls, through the guarded accessor, after the
  timeout and before the wedge latch: the same word on both units each time, `0x3f800000` and
  `0x76c17442`, neither a header the driver emits
  ([§5.14.3](05-2d-engine.md#5143-when-the-restore-runs)). What the register holds exactly — the last
  header accepted, or the word that was refused — is not established. Still never read them after
  the latch.
  The second Tomcat's `TC_CSR` (`0x4410`) also answers `0x00000c05` **[HW]**.
  `0x804c` remains excluded: it pops the request FIFO, so read it only the way the vendor
  does — while `CG_CSR` bit 4 says a word is present.
- **`CG_FRMLNINT` (`0x8054`)**, the scanline-interrupt compare. Never programmed by any vendor
  binary or by this stack; its compare layout and its interrupt source are unknown. Nothing needs
  it — vertical retrace is a separate, working source (§2.11.1).
- **Why a frame-signature read routed to one Cougar never goes VALID on this board, and what
  `CG_MISRSTAT` bit 30 is.** Read the signature under the resting routing and mask with
  `0x3fffffff`, as §2.11.5 says.

**Unknown, and not needed by a driver.** No vendor binary names or decodes these, and no feature of
either reference driver depends on them. Leave them at the boot firmware's value or replay the
vendor constant, as the "instead" column says.

| Item | Instead |
|---|---|
| `PY_CSR` bit 2 `GE_RST`; bit `0x1000`, which the Solaris attach sets for this device id and its clock shutdown clears | never assert `GE_RST`; the reference stack never sets `0x1000` and the board runs without it |
| `PY_CSR` bits 19 and 23 — write-1-to-clear, level or latched; and whether bit 19 ORs raw or enabled leaves | acknowledge the leaves, then write the observed status back (§2.6.3) |
| `PY_SDRAMCSR` bits 14 and 27, and whether bits 11:7 latch | compare only `& 0x007f007f` (§2.3.5) |
| `PY_DCSR`, `PY_TBUSCTL`, `PY_FBPCTL`, `PY_DHWM`, `PY_DTWM`, `PY_PUTPTR`, `PY_GETPTR` beyond the constants machine start writes | inherit the boot values, or replay the vendor constants (§2.3.1, [§3.7.3](03-probe-init-and-safety.md)) |
| `CG_CSR` bit `0x20000` (a second per-head enable, named only in a vendor header) | leave it clear |
| the upper 24 bits of `0x31c0`–`0x31e4`, and bits 6–7 of `0x31c0` and `0x31e4` | treat only the low byte as state, and preserve bits 6–7 as read (§2.4.5) |
| which rail the power-margining codes in `0x31d8`–`0x31e0` control, and the step size | do not touch them; the boot firmware's levels are the vendor's |
| the ICS307 port `0x31e8` | not used on this board, whose header selects the ICS9161 path |
| the flat-panel-connect leaf (`0x31c0` bit 1) | never seen to fire; keep the storm latch that bounds it |
| the bit layouts of `CG_TXTPRECTRL`, `CG_TXTSETUPCTRL`, `CG_BLNDREF`, `CG_BLNDMASK`, and `CG_CLRTST2CTRL`'s default `0x07000000` | leave them at the reset image's values ([§10.3.4](10-fragment-pipeline.md), [§10.20](10-fragment-pipeline.md)) |
| whether `CG_CLRTST1CTRL` bit 25 is the sole colour-key enable | not used by GL; a 2D colour key would have to measure it first ([§5.12.2](05-2d-engine.md)) |
| the opcode, if any, that loads `CG_JTRSHFLTBLINDX`/`DATA`, and the register file behind `0x6e` | emit only the vendor's exact words for those frames ([§8.4](08-command-stream.md), [§10.17](10-fragment-pipeline.md)) |
| `CG_VTGCTRL` bit 19 | write `0xf0000` on the final enable, as the vendor does (§2.10.5) |
| `CG_FRMLN` bit 21 and bits 31:22; `CG_MVDRAWSTAT` above bit 20 | use only the decoded fields |
| the individual meaning of the nine low bits of the `CG_GSR` words | install only the composed words of §2.9 |
| why the display window decodes at `0xa000`/`0xb000` but not `0x9000`; the address echo; which offsets in `0x0000`–`0x2fff` decode | use `0x8000`; never read below `0x3000` |
| what a read of `0x40c0` returns | never read it |

Registers that have **no vendor name** — `0x3028`, `0x3184`, `0x3188`, `0x3190`–`0x31ac`, `0x31bc`,
`0x31c8`, `0x31ec`, the display words `0x2037`, `0x2058`, `0x2060`, `0x2064`–`0x206b`, and the bank
holes of §2.12.2 — are not open questions: no binary will ever name them, so they stay numeric, and
their proven functions are recorded where they are used.
