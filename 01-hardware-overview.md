# 1. Hardware overview

This chapter introduces the Sun XVR-1200 / 3DLabs Wildcat 4 board: its PCI identity, the chips on
it and how they are wired, the BAR layout and register-window scheme, the endianness model, and the
safety rules that constrain every access a driver makes. It is the entry point for the rest of the
set: the full register dictionary is [chapter 2](02-register-map.md), the bring-up sequence is
[chapter 3](03-probe-init-and-safety.md), scanout and mode-set are
[chapter 4](04-display-and-modeset.md), and the command stream that drives the engine is
[chapter 8](08-command-stream.md). Nothing here assumes any of those; everything here is assumed by
all of them.

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly or the vendor's own patents (the vendor function, table or document is named),
**[INFERRED]** consistent with evidence but not proven. Offsets with no vendor name stay numeric.
"The vendor binaries" means four objects throughout this set: the RHEL3 Linux X driver
(`wildcat_drv.o`), its kernel module (`wildcat_driver.o`), its client GL library (`wildcat_dri.so`),
and the Solaris `jfb` driver together with its `jfbdaemon` helper. Third-party open-source drivers
(NetBSD `wcfb`, OpenBSD `ifb`) are cited by name where they are used, and carry no evidence tag:
they are other people's readings of the same hardware, not vendor evidence.

---

## 1.1 The board and the reference host

The XVR-1200 is a Sun graphics accelerator built around 3DLabs Wildcat 4 silicon. OpenBoot
publishes it as one device node with these properties **[HW]**:

| OpenFirmware property | Value on the reference board |
|---|---|
| node | `/pci@1f,700000/SUNW,XVR-1200@2` |
| `name` | `SUNW,XVR-1200` |
| `model` | `SUNW,375-3101` |
| `version` | `@(#)jfb.fth 1.10 03/04/03 SMI` (the FCode build) |
| `width` / `height` / `v_freq` | `0x500` / `0x400` / `0x3c` — 1280x1024 at 60 Hz |
| `linebytes` | `0x800` (2048) |
| `monitor_mode` | `0x12` |
| `no_edid_blks` / `edid_data` | `2`, and a 128-byte EDID block is present |
| `dev-comm` | present, 4 bytes — a pointer into the boot firmware's own address space |
| `s-fru-dev` / `s-fru-offset` / `s-fru-len` | `fcode-prom` / `0x0000f400` / `0x800` |

The reference host for everything measured in this document set is a Sun Blade 2500: UltraSPARC
IIIi, sun4u, **big-endian sparc64**, with the card at PCI address `0003:00:02.0`. Wherever a
statement below says "the host is big-endian", that is the machine meant. There is no AGP/GART on
this platform, so every host-memory transfer is plain PCI DMA
([§6.12](06-dma-and-memory.md)) **[HW]**.

The current open reference stack for this board is three trees, and they are the tie-breaker for
every fact in this set:

| Tree | Role |
|---|---|
| `drm-wildcat/` | Linux DRM/KMS kernel driver (`wildcat_kms.ko`): mode-set, scanout, DMA, microcode upload, 2D and 3D submission |
| `mesa/src/gallium/drivers/wildcat/` | Mesa Gallium driver — the GL client |
| `xorg-video-wildcat/` | Xorg DDX; its chipset string is `3Dlabs Wildcat 4 / Sun XVR-1200` |

Mesa's `GL_RENDERER` for the board is `Wildcat 4 / XVR-1200 (native draw submission)` only when the
kernel advertises native submission (`DRM_WILDCAT_FEATURE_SUBMIT`) **and** the client's own native
mode is on (`WILDCAT_NATIVE` not 0); otherwise the string names how far the stack got — `(geometry
firmware; softpipe bootstrap)`, `(DRM ABI; softpipe bootstrap)` or `(softpipe bootstrap)`
(`mesa/src/gallium/drivers/wildcat/wildcat_screen.c`, `wildcat_get_name()`).

---

## 1.2 PCI identity

### 1.2.1 Identity and configuration header

The function the driver binds is `3d3d:07a2`, subsystem `3d3d:1044`. That is the whole PCI id
table in `drm-wildcat/wildcat_main.c`:

```c
static const struct pci_device_id wildcat_ids[] = {
	{ PCI_DEVICE(0x3d3d, 0x07a2) },	/* Wildcat-5110 silicon (XVR-1200/-600) */
	{ }
};
```

There is deliberately **no** `MODULE_DEVICE_TABLE`, so the module never autoloads; it is insmod'd by
hand (`drm-wildcat/README.md`).

The first sixteen configuration dwords of a healthy, driverless card read **[HW]**:

```
 0: 07a23d3d   10: 08000008   20: 00000000   30: 00120000
 4: 02b00006   14: 00100000   24: 00000000   34: 00000068
 8: 03800001   18: 02000008   28: 00000000   38: 00000000
 c: 00804010   1c: 00000000   2c: 10443d3d   3c: 00000100
```

| Field | Value | Note |
|---|---|---|
| vendor:device | `3d3d:07a2` | 3DLabs |
| command / status | `0x0006` / `0x02b0` | memory decode **and bus mastering both on**, I/O decode off — the boot firmware leaves the card mastering with no driver bound, so a probe must quiesce the inherited DMA itself ([§3.8](03-probe-init-and-safety.md)) |
| class / revision | `0x038000` / `0x01` | display controller, other |
| header type | `0x80` | multi-function |
| subsystem | `3d3d:1044` | the XVR-1200 board id |
| BAR0 | `0x08000008` | 128 MiB, prefetchable — framebuffer aperture |
| BAR1 | `0x00100000` | 128 KiB — MMIO register block |
| BAR2 | `0x02000008` | 32 MiB, prefetchable — display-list memory |
| expansion ROM | `0x00120000` | 64 KiB FCode PROM, ROM-enable bit clear |
| capability pointer | `0x68` | a stub Power Management capability, version 1, no D1/D2, PME from no state |
| interrupt pin / line | `1` / used as a driver breadcrumb, see [§1.10.7](#1107-the-breadcrumb-and-what-a-refused-probe-looks-like) |

The device-specific dwords above the standard header are not all zero. Read with a driver bound
(`lspci -xxx`) they are **[HW]**:

```
40: 00000000   44: 84550002   48: 00000000   4c: 00000000
50: 715b1044   54: 00000000   58: 07bc1b7a   5c: 55220210
60: 00000000   64: 00000000   68: 00010001   (PM capability)
```

Dwords `0x44`, `0x50` and `0x58` are byte-for-byte copies of board-header words `0x32a4`, `0x32b0`
and `0x32b8` ([§1.9.1](#191-the-board-configuration-header)), just as the standard
vendor/device, class/revision and subsystem dwords are copies of header words `0x32a0`, `0x32a8` and
`0x32ac` **[HW]**. The bus controller evidently builds its configuration header from the board
header; [§1.9.1](#191-the-board-configuration-header) has the comparison. Dword `0x4c` is a
reset strobe the vendor pulses around its clock sequence ([§3.7.1](03-probe-init-and-safety.md)),
and dword `0x5c` is the BAR-block selector of [§1.2.3](#123-which-bar-is-which-without-trusting-bar-numbers).

BAR1's CPU-side (JBus) base on the reference host is `0x7f700100000`; that constant is what turns a
fault address into a register offset ([§1.10.3](#1103-decoding-a-panic)) **[HW]**.

### 1.2.2 The second function

A second PCI function `0003:00:02.1` exists on the same device. Its configuration space is a
minimal display-class header **[HW]**:

| Field | Value |
|---|---|
| vendor:device / subsystem | `3d3d:07a2` / `3d3d:1044` — the same ids as function 0 |
| class / revision / header type | `0x038000` / `0x01` / `0x80` |
| command | `0x0000` — memory decode **off**, bus mastering off |
| BAR0 | one 32-bit non-prefetchable memory BAR, **8 KiB**; the boot firmware assigns it (bus `0x00130000`) but leaves decode disabled |
| other BARs, expansion ROM, interrupt pin | none |
| capabilities | the same stub PM capability at `0x68` |

The boot firmware runs no FCode on it: its device-tree node is a generic `display@2,1` with only the
standard PCI properties. Neither vendor driver drives it. The Solaris driver's attach explicitly
refuses a device node with exactly two register sets — `if (nregs == 2) return -1` in `ifb_attach`
— which is precisely this function's shape (configuration space plus one BAR) **[VENDOR]**, and the
second display head that the Solaris driver does expose (minor nodes `jfb%da` and `jfb%db`, created
only for subsystem `0x1044`) lives on **function 0**, not here **[VENDOR]**. What the 8 KiB BAR
decodes is unknown, and nothing needs it: leave the function unbound and its decode disabled.
`wildcat_pci_probe()` refuses it outright:

```c
	if (PCI_FUNC(pdev->devfn) != 0)
		return -ENODEV;		/* head 0 only for now */
```

Function 1 still matters in one place: anything that quiesces the board as a whole — the in-place
recovery of [§1.10.1](#1101-an-mmio-bus-error-is-a-kernel-panic-not-an-error-return) — clears bus
mastering on both functions and refuses to run while some other driver holds function 1.

### 1.2.3 Which BAR is which, without trusting BAR numbers

Two open-source console drivers and one vendor driver each identify the register BAR differently,
and a port should pick the most robust of the three:

- NetBSD's `wcfb` driver maps configuration offset `0x14` (BAR1) as registers and `0x10` (BAR0) as
  the framebuffer (`sys/dev/pci/wcfb.c`, `wcfb_attach()`).
- The Solaris `jfb` driver validates the index instead of trusting it blindly: `ifb_attach` tests
  `ddi_dev_regsize(nregs-3) == 0x20000` (128 KiB); if that fails it adjusts `nregs` by exactly
  +1 or −1 (chosen on whether `regsize(0) == 0`), re-tests **once**, and otherwise fails the attach.
  All five of its register windows are then carved out of `nregs-3`, the framebuffer comes from
  `nregs-4` and the auxiliary memory aperture from `nregs-2` **[VENDOR]**.
- The Linux driver maps by index (`pcim_iomap(pdev, 1, 0)` for registers, `pcim_iomap(pdev, 0, 0)`
  for the aperture) because it binds exactly one device id.

Configuration word `0x5c` is a BAR-block selector on this family. The RHEL3 `WCInitHW` forms an
index from it, `n = (cfg[0x5c] & 0xe0) >> 5`, and then assigns three *consecutive* PCI memory bases
from that index: `BAR[n]` is the linear framebuffer, `BAR[n+1]` the MMIO register block and
`BAR[n+2]` the DirectBurst memory, which `WCPreInit` prints under exactly those three names
**[VENDOR]**. The Solaris `jfb` attach reads the same field as a byte offset into the BAR block,
`off = (cfg32(0x5c) & 0xe0) >> 3`, and then reads the three BAR dwords at `0x10 + off`, `0x14 + off`
and `0x18 + off` **[VENDOR]**; OpenBSD's `ifb` spells it the same way
(`IFB_PCI_CFG_BAR_OFFSET(x) = (x & 0xe0) >> 3`). On the XVR-1200 the dword reads `0x55220210`, so
the field is `0x10 & 0xe0 = 0`: index 0, framebuffer = BAR0, registers = BAR1, DirectBurst = BAR2
**[HW]**. A driver for this board can therefore map by index; one that wants to cover siblings
should honour the selector and, like `jfb`, confirm the register BAR by its size.

---

## 1.3 The Wildcat family, and where the XVR-1200 sits

### 1.3.1 Lineage

Tomcat and Cougar are the vendor's own names for the two graphics chips, and they appear in patent
**US6577316B2** *"Wide Instruction Word Graphics Processor"* (divisional **US6948087B2**), assigned
through the Intergraph Intense3D → 3DLabs line, which names Tomcat as the geometry processor and
Cougar as the rasterizer and describes a 256-bit horizontal-microcode instruction word over a
control store of roughly four thousand lines **[VENDOR]**.

### 1.3.2 The vendor drivers' own model tables

The RHEL3 Linux driver's PCI **device id** table is a *bus-controller* table, not a chip-family
table. `WCInitHW` reads the configuration header and switches on it **[VENDOR]**:

| device id | vendor string | `wildcatVer` | subsystem → model |
|---|---|---|---|
| `0x07a1` | `Python version 2` / `Python2 Bus Controller` | 2 | `0x1040` → Wildcat III 6210 (rev 7), `0x1041` → Wildcat III 6110 (rev 8) |
| `0x07a3` | `Mamba` | 4 | `0x1045` → Wildcat 4 7210 (rev 10), `0x1046` → Wildcat 4 7110 (rev 11) |
| anything else | `Unsupported bus controller (0x%x)` | — | the function returns failure |

`wildcatVer` has exactly two writers in the whole binary, both inside `WCInitHW`. **Device id
`0x07a2` reaches neither**, so the RHEL3 x86 driver would refuse this board, and every policy that
driver keys on `wildcatVer`, `wildcatRev` or subsystem id has never run on an XVR-1200 **[VENDOR]**.

There is no second, independent split. `WCInitialize` picks the Wildcat III or the Wildcat 4
*configuration*, *clock* and *machine-start* routine from `wildcatRev` alone — the same
`wildcatRev > 8` test three times — and `wildcatRev` has no writer outside the `WCInitHW` table
above. Nothing else in the binary keys on a board id: the immediates `0x1044` and `0x1047` do not
occur anywhere in it, and neither does the string `XVR`, so a board that fails `WCInitHW` reaches
neither configuration path **[VENDOR]**.

`WCDetermineWildcat4Configuration` applies a second gate of its own once it is reached. It copies
`0x54` bytes of the board configuration header ([§1.9.1](#191-the-board-configuration-header)) and
returns failure unless header byte `0x32c1 >> 3` equals **4**; `WCDetermineWildcat3Configuration` is
the same code demanding **3** **[VENDOR]**. On this board that byte reads `0x1b`, so the field is
**3** — the Wildcat III value **[HW]**. [Chapter 16](16-wildcat3-notes.md) compares the two decoders
in full.

The Solaris `jfb` driver is the one that actually ships on `0x07a2`: individual steps inside
`ProgramClocks3` are gated on `(dwPciVendorDeviceId >> 16) == 0x7a2` — the read-modify-write of
Python word `0xc61` (BAR1 `0x3184`) among them — and `ifb_board_bringup` refuses a vendor id other
than `0x3d3d` **[VENDOR]**. Its userspace `fbconfig` picks the product name from the framebuffer size —
`0x08000000` prints `XVR-1200`, anything else prints `XVR-600` **[VENDOR]**.

NetBSD's `pcidevs` calls device `0x07a2` `WILDCAT 5110`; that is NetBSD's label, not a vendor
string. Its `wcfb` driver uses the **subsystem** to choose the command-FIFO aperture: `0x10443d3d`
(`WC_XVR1200`) selects the JFB path with the FIFO at `0x6000`, everything else the IFB path with the
engine at `0x8000` (`sys/dev/pci/wcfbreg.h`).

A related generation split appears in the boot firmware's shared block: signature `0x05140213` marks
a JFB board (XVR-1200) — that value has a vendor producer, `ifb_attach` **[VENDOR]**. The companion
value `0x09209911` for an IFB board (Wildcat 5110/6210/7210 class) comes from OpenBSD's `ifb`
header, not from a vendor binary.

> **Naming caution.** Calling the XVR-1200 a "Wildcat 4 7110" is **[INFERRED]** lineage only. The one
> vendor table that maps a subsystem id to the string "7110" maps `0x1046`, and this board is
> `0x1044`. What is proven is: device id `0x07a2`, subsystem `0x3d3d:0x1044`, a board-header
> generation nibble of 3, and that the driver which actually claims `0x07a2` is the Solaris `jfb`
> driver. No RHEL3 code path was ever entered on this board.

---

## 1.4 Block architecture

```
        host (big-endian sparc64)
                │  PCI
   ┌────────────┴───────────────────────────────────────────────┐
   │ Python — bus controller ASIC (PY_* registers, BAR1 0x3000) │
   │   • PCI target: BAR0 aperture, BAR1 registers, BAR2 memory │
   │   • DMA engine (control-block chains) + TBus master        │
   │   • interrupt aggregator (PY_CSR)                          │
   └───────┬──────────────────────────┬─────────────────────────┘
     TBus  │ (to the CBuses)          │  BAR1 register windows
           ▼                          ▼
   ┌───────────────┐                 ┌──────────────────────────┐
   │  Tomcat(s)    │────────────────►│  Cougar 0    Cougar 1    │
   │  256-bit VLIW │  command words  │  (rasterizers, CG_*)     │
   │  geometry /   │                 │  RP, SU, Pixel/Texel     │
   │  command proc │                 │  Iter, TP, 4 Resolvers   │
   │  microcode    │                 │  RBUS interconnect       │
   └───────────────┘                 └───────────┬──────────────┘
                                                 │
                                      framebuffer/texture/DB memory
                                                 │
                                            RAMDAC / scanout
```

### 1.4.1 Python — the bus controller

"Python" is the vendor codename for the PCI/MMIO bus-controller chip: the Solaris driver's register
symbol for the MMIO BAR is `REGNUM_PYTHON`, and the RHEL3 DDX prints `Python2 Bus Controller` /
`Mamba` for the two device ids it knows **[VENDOR]**. Its register file starts at BAR1 `0x3000`
(word index `0xc00`) and almost every name in it comes from the vendor kernel driver's own `/proc`
dump, `WCReadProcRegisters`: `PY_CSR 0x3000`, `PY_DCSR 0x3004`, `PY_SDRAMCSR 0x3008`,
`PY_GRFSTAT 0x3014`, `PY_GETCNT 0x3018`, `PY_GETPTR 0x301c`, `PY_TBUSCTL 0x3020`, `PY_PUTPTR 0x302c`,
`PY_DMACSR 0x3040`, `PY_DCBA 0x3044`, `PY_DLA 0x3048`, `PY_DSGTA 0x304c`, `PY_DPA 0x3050`,
`PY_DTC 0x3054`, and `PY_DRLS`…`PY_DTTC` at `0x3058`…`0x3070` **[VENDOR]**. Two further names are
carried only by the DDX's own register dump, `WCDumpRegs`: `PY_FBPCTL` at BAR1 `0x3010` (word
`0xc04`) and `PY_CONFIG_HEADER_REGION` at BAR1 `0x32a0` (word `0xca8`), the board configuration
header of [§1.9.1](#191-the-board-configuration-header) **[VENDOR]**. The kernel driver's name table
covers words `0xc00`–`0xc1c` only, and apart from `0xca8` no higher word is named in any binary, so
higher offsets stay numeric.

`PY_CSR` is also the interrupt aggregator: bits 31..24 are the per-source enables (enable =
status << 8), bits 23..16 the statuses, and bit 7 is the "interrupt asserted" summary the shared-IRQ
handler gates on. Details and the W1C caveats are in [§6.5](06-dma-and-memory.md).

### 1.4.2 Tomcat — the geometry/command processor

Tomcat is a VLIW processor that runs uploaded microcode; it is *not* a shader unit. It parses the
command stream delivered over DMA, decodes state packets, and programs the Cougars **[VENDOR]**.
Its per-unit register window is at BAR1 `0x4000 + cbus*0x400 + tc*0x100`, with `TC_CSR` at `+0x10`
(word `0x1004`, bit 2 = idle), `LAST_VAL_HDR` at `+0x20` (word `0x1008`) and `TC_CONFIG` at `+0x40`
(word `0x1010`) — all three printed under those names by the vendor kernel driver's per-unit `/proc`
status dump **[VENDOR]**.
BAR1 `0x6000 + X` is the **broadcast alias** of that window: the vendor's initialisation writes
`TC_CONFIG` at `0x4040` when there is one Tomcat and at `0x6040` otherwise, and starts every Tomcat
with a `1` to `0x6010` **[VENDOR]**. Offset `0` of that same window is the command FIFO port
([§1.8.4](#184-two-ways-into-the-command-fifo)).

The reference driver's engine-drain ladder reads `WC_TC_STAT` — BAR1 `0x4010`, which is CBus 0 /
Tomcat 0's own `TC_CSR`, not the broadcast alias. It reads `0x00000c05` on this board — bit 2 set,
i.e. idle — on two consecutive probe reads **[HW]**.

The Tomcat topology comes from the same board-header byte as the Cougar count. Both vendor
configuration decoders — the RHEL3 `WCDetermineWildcat4Configuration` and the Solaris
`DetermineConfiguration3` that actually ships for this board — set
`numCougars = numTomcats = numCBuses = header[0x32a4] & 0xf` and `numTomcatsPerCBus = 1`
**[VENDOR]**. On this board that nibble is 2 ([§1.9.1](#191-the-board-configuration-header)), so the
vendor drives **two Tomcats on two CBuses, one per CBus** — which is why `0x4000` and `0x4400` are
the two per-unit banks it ever addresses individually. The Solaris start sequence `Init3`, which ran
on this very board under Solaris, programs the broadcast `TC_CONFIG` at `0x6040` with
`(numTomcatsPerCBus - 1) | (numCBuses - 1) << 4 | 0x05020800` = `0x05020810`, then dummy-reads and
polls `TC_CSR` of **both** units (`0x4010` and `0x4410`) until each reports idle
([§3.7.3](03-probe-init-and-safety.md)) **[VENDOR]**. Under Linux, a guarded read of `0x4410` on
an idle board answers `0x00000c05`, the same word as `0x4010`, stable across two reads **[HW]** —
so the second unit's `TC_CSR` exists, decodes, and reports idle (bit 2). The `0x44xx` bank is not an
alias of `0x40xx`: the registers the recovery snapshot reads from both banks differ —
`0x4090 = 0x00000101` against `0x4490 = 0x00000110`, and `0x40a0 = 0xaa57004e` against
`0x44a0 = 0xaa67281d` **[HW]**. The board has two Tomcats.

The reference Linux driver never uses the number: it drains through `0x4010` only, and reads neither
the second unit's `0x4410` nor the broadcast alias `0x6010`. That is a simplification of the
reference driver, not evidence that only one unit exists ([§2.7](02-register-map.md)).

### 1.4.3 Cougar — the rasterizer

Cougar is the fixed-function rasterizer: setup, interpolation, texturing and per-fragment operations
are hardwired logic driven by registers Tomcat (or the host, in 2D) writes **[VENDOR]**. The board
carries **two** Cougars driving **one** display pipe; the vendor's configuration code sets
`dwNumPipes = 1` and derives `dwNumCougars = dwNumCougarsTotal / dwNumPipes = 2`, and its "slave"
routing pass addresses the *second Cougar of the same head*, never a second head **[VENDOR]**.

The vendor's own status dump (`WCReadProcStatus`, register `0x205e`) names the Cougar's internal
blocks, which is the only architectural description of the chip that comes from the silicon's own
vocabulary **[VENDOR]**:

> Request Processor (RP) · SU input mux · Setup Unit (SU) · RBUS→SU path · RP→SU path ·
> Pixel Iterator (PI) · Texel Iterator · Texture Processor (TP) · RBUS→TP path · SU→TP path ·
> RBUS→texel-input-of-PI · RBUS readback controller · Resolvers 0–3

Register `0x205d` decodes as pipeline-routing readback and names three more concepts: "graphics
subsystem is the RBUS token owner", "pass-through mode", and "RBUS ready". `0x205f` is printed raw
as RBus status.

**RBUS** is therefore the Cougar-internal interconnect; **CBus** is the bus that carries Tomcat
units (it is the stride in the per-Tomcat window and appears in the vendor topology fields
`numTomcatsPerCBus` / `numCBuses`); **TBus** is the DMA engine's destination bus, whose targets the
driver names in `drm-wildcat/wildcat_regs.h`:

```c
/* TBus destinations (word 6): */
#define WC_TBUS_FIFO		0x6000	/* JFB/Cougar command FIFO (writes) */
#define WC_TBUS_FIFO_RD		0x4000	/* FIFO readback path (reads) */
#define WC_TBUS_DB_READ		0x8000	/* pbuffer pixel DB read (device -> host) */
#define WC_TBUS_NULL		0x40f0	/* no-op sink (vendor wait-all fence) */
```

### 1.4.4 The 2D engine is the same request processor

There is no separate blitter. The 2D ROP path pushes command words at the same FIFO port and is
consumed by the same Cougar request processor as 3D work; only the opcodes differ. That is why the
console works with no microcode loaded at all ([§1.8.4](#184-two-ways-into-the-command-fifo)) and
why NetBSD `wcfb`, OpenBSD `ifb` and `drm-wildcat` all emit the identical 2D packet
([chapter 5](05-2d-engine.md)).

---

## 1.5 The memory system

The board has three sized memory pools — framebuffer, texture and display-list — of which texture
memory has no host aperture at all. The vendor's fourth memory *type*, DB ("Direct Burst"), is the
display-list pool under another name ([§1.5.4](#154-display-list-memory-bar2-and-db-memory)).

| Pool | Size on this board | Host visibility |
|---|---|---|
| Framebuffer (DDR) | 128 MiB | BAR0, 128 MiB prefetchable — but CPU decode is descriptor-gated, see below |
| Texture memory | 128 MiB per Cougar, two Cougars | **no aperture** — reached only through the command stream / DMA |
| Display-list memory | 32 MiB | BAR2, plain readable/writable memory |
| DB ("Direct Burst") memory | the same 32 MiB — the vendor DDX derives the size from `PY_SDRAMCSR` | BAR2: the vendor's name for the display-list pool **[VENDOR]**; see [§1.5.4](#154-display-list-memory-bar2-and-db-memory) |

Solaris `fbconfig -prconf` on this board reports exactly those figures — Total Video Memory
134217728, Total Texture Memory 268435456, Total Display List Memory 33554432 **[HW]**.
These are separate pools, not one interchangeable allocation budget. What a GL driver should
report as its "video memory" is the **addressable texture pool** — 128 MiB in the mirrored mode of
[§1.5.3](#153-texture-memory-and-its-banks) — not the sum of the three pools and certainly not
host RAM: a Gallium driver that inherits softpipe's capability reports the host's memory instead
(16,231 MiB on the reference host) **[HW]**. The reference Mesa driver takes the figure from the
kernel's discovery ioctl (`tex_pool_bytes`), and `glxinfo -B` then reports `Video memory: 128MB`
**[HW]**. It also withholds the ATI/NVX free-memory queries, which it cannot answer from the device
allocator.

### 1.5.1 Framebuffer planes

The framebuffer is not a linear surface: it is a set of planes, each located by its own base
register in the Cougar display window. The values the boot firmware leaves for a 1280x1024 mode,
read with no driver loaded, are **[HW]**:

| Plane | Base register | Bus address | Offset from BAR0 base |
|---|---|---|---|
| IMAGE0 (32bpp) | `0x8078` | `0x08000000` | 0 |
| IMAGE1 (32bpp) | `0x807c` | `0x08800000` | +8 MiB |
| OVERLAY0 (8bpp) | `0x8080` | `0x09000000` | +16 MiB |
| OVERLAY1 (8bpp) | `0x8084` | `0x09200000` | +18 MiB |
| DEPTH | `0x8088` | `0x09400000` | +20 MiB |
| STENCIL | `0x808c` | `0x09c00000` | +28 MiB |
| FB_INVALID | `0x8090` | `0x09e00000` | +30 MiB |

Geometry comes from two more registers in the same window: `0x8070` holds `(h-1)<<16 | (w-1)` and
`0x8074` holds the scanout stride as `log2(stride in pixels)` in bits 23:16, over a constant
`0x1a000088` **[HW]**. The live value `0x1a0b0088` therefore means a 2048-pixel stride. The pure
decoder is `wc_read_layout_8bpp()` in `drm-wildcat/wildcat_regs.h`:

```c
	l->width     = (res & 0xffff) + 1;
	l->height    = (res >> 16) + 1;
	l->stride_px = 1u << ((cfg >> 16) & 0xff);
```

Beyond these visible planes there are **hidden per-pixel tag planes** — sample, window-id and buffer
tags — that the CPU cannot address at all. They matter to a driver author immediately: after a cold
boot they still describe the firmware console's layout, so CPU writes into the IMAGE plane scan out
as tile-alternating garbage until the engine's fast clear reinitialises them **[HW]**. See
[§4.5](04-display-and-modeset.md), [§10.17](10-fragment-pipeline.md) and
[§12.3](12-buffers-and-presentation.md); the plane geometry itself is
[§4.3](04-display-and-modeset.md).

### 1.5.2 CPU decode through BAR0 follows the descriptors

BAR0 is 128 MiB, but the CPU path does not see linear memory. A CPU access through BAR0 decodes
only when **all three** of these hold **[HW]**:

1. **It falls inside a plane.** The planes are the ranges that the IMAGE0/1, OVERLAY0/1, DEPTH and
   STENCIL base registers (`0x8078`–`0x808c`) currently point at. Moving a base register moves the
   decoded range immediately, with no strobe.
2. **The pixel it addresses lies inside the desktop rectangle.** The direct-access desktop size
   register `0x8070` (`(h-1) << 16 | (w-1)`) clips every plane. With the stride from `0x8074`, an
   address `base + (y * stride + x) * bytes_per_pixel` decodes only for `x < w` and `y < h`: the
   stride padding to the right of the visible width, and every row from `h` down, read
   `0xffffffff` and drop writes. Measured at 1920×1080 on a 2048-pixel stride, on both the 32-bpp
   DEPTH plane (byte `+0x1dfc` of a row decodes, `+0x1e00` does not) and the 8-bpp STENCIL plane
   (byte 1919 of a row decodes, 1920 does not; row 1080 does not).
3. **It lies below the FB_INVALID base** (`0x8090`). The INVALID region never decodes, and nothing
   at or above its base decodes either, even inside a plane that has been moved there.

There is no fixed size cap. At 1280×1024 the INVALID base sits at +30 MiB, so a STENCIL plane moved
to +40 MiB does not decode, which looks like a cap until INVALID is moved too. With INVALID moved to +40 MiB and STENCIL to +33 MiB, the stencil plane
decodes at +33 and +35 MiB; with STENCIL moved to +31.5 MiB and INVALID left at +31.64 MiB, the
plane decodes up to exactly the INVALID base and not a byte further **[HW]**.

Accesses that do not decode are harmless: reads return `0xffffffff` and writes are dropped, with no
bus error **[HW]**. Because the driver places FB_INVALID itself, at the end of its layout, the real
constraint on CPU access is only that the CPU-touched planes lie below whatever INVALID base the
layout chooses.

**These are CPU decode windows, not a linear physical-VRAM mapping.** A bounded 2026-11-03
experiment moved IMAGE1's window to the private reservation's numerical offset, with the later
plane boundaries moved after it. The window decoded, but still accessed the original IMAGE1
backing: a one-word write through the moved window appeared in the original IMAGE1 window after
descriptor restoration, and not in a complete ordered readback of the private target **[HW]**.
All descriptor values and the word were restored. Thus this method cannot directly measure the
private allocation's in-tile layout. See
`findings/final_push/10_presentation_hardware_2026-11-03.md`.

The Linux driver's former fixed 30 MiB test has been removed. `wc_modeset()` caches the programmed
INVALID offset as `cpu_vram_bytes`; CPU diagnostics use that span, and `wc_mode_check()` requires
the full aligned descriptor ladder, invalid span and private 3D reservation to fit BAR0.
The framebuffer coordinate caps and CPU conversion row have both been raised to 4096 pixels.

The 2026-11-03 raster witnesses pass at 1920×1600 (CPU window 49,152,000 bytes) and 2304×1024
(62,914,560 bytes, CPU upload with a 4096-pixel stride) **[HW]**. Their private reservations end at
126,156,800 and 123,731,968, below 128 MiB. The attached monitor does not advertise those timings;
the evidence proves generated scanout and storage bounds, not monitor acceptance.
See [§4.7.4](04-display-and-modeset.md#474-mode-admission-in-the-linux-driver) and
`findings/phase6_kms/h11_large_focused_2026-11-03.log`.

DEPTH, STENCIL and FB_INVALID may land past the CPU-touched planes, exactly as the vendor driver
places them. The rest of mode admission is [§4.7](04-display-and-modeset.md).

### 1.5.3 Texture memory and its banks

Texture memory is a **separate address space with no base and no aperture**. Each Cougar has
128 MiB arranged as two 64 MiB banks; address bit 31 selects bank 1 and the remaining bits are a
**bank-local dword offset**, as the Solaris allocate/free pair proves (it stores
`bank-local offset | (bank << 31)` and strips bit 31 on free) **[VENDOR]**. The two Cougars are
driven **mirrored** — both hold the same texels at the same address — so the 256 MiB the board
advertises is 128 MiB of unique, addressable texture space. The kernel driver's discovery ioctl says
this in the ABI header itself (`drm-wildcat/wildcat_drm.h`, `tex_pool_bytes`).

The fitted size is a board strap, decoded exactly as the vendor DDX decodes it
(`drm-wildcat/wildcat_main.c`):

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

This board's strap byte at `0x32e0` is `0x37`, so `(0x37 >> 2) & 0xf == 0xd` — 128 MiB per Cougar
**[HW]**. Allocation granularity, the free list and the bind-address encoding are in
[chapter 11](11-textures.md).

### 1.5.4 Display-list memory (BAR2) and DB memory

BAR2 is 32 MiB of plain memory. It is **not** scanned out: isolated full-region fills leave the
scanout signature unchanged **[HW]**. The Solaris driver slices it into fixed command-buffer slots;
the Linux driver does not map it at all. Measured throughput through the CPU aperture is strongly
asymmetric — writes are more than an order of magnitude faster than reads **[HW]**; see
[§6.11](06-dma-and-memory.md).

The same pool is also a memory *type* of the DMA engine, "DB" ("Direct Burst"): `PY_DTC` carries a
`DB_MEM_SEL` bit, the descriptor dumper prints a memory type for it, and `PY_CSR` bit 22 is named
`INT_DB_ERROR` ("Direct Burst Memory Error") **[VENDOR]**. TBus target `0x8000` is the DB read path.

Its size and its aperture are both derivable from the vendor DDX. `WCInitialize` prints
`Determining DirectBurst Size...` and computes

```
dwDirectBurstSize = 0x400000 << (PY_SDRAMCSR >> 29)
```

from BAR1 `0x3008`, then prints `DirectBurst size: 0x%lx` **[VENDOR]**. This board's `PY_SDRAMCSR`
reads `0x6a104023` with and without a driver loaded, so the shift is 3 and the size is `0x2000000`
— 32 MiB, exactly `pci_resource_len(BAR2)` and exactly the "Total Display List Memory" figure the
vendor tool reports **[HW]**. `WCInitHW` assigns the base alongside it as the third of three
consecutive PCI memory bases ([§1.2.3](#123-which-bar-is-which-without-trusting-bar-numbers)), and
`WCPreInit` errors out with `No valid DirectBurst addresses in PCI config space` when they are
missing **[VENDOR]**. The Solaris driver is explicit about the same aperture: `ifb_attach` sizes
register set `nregs-2` — BAR2 on this board — into its field `dwDbmemBytes`, maps it as its "DB
memory", and carves that very mapping into the fixed command-buffer slots (`pDbmemBufPool`) that
the rest of the vendor stack calls display-list buffers **[VENDOR]**. "Display-list memory",
"DirectBurst memory" and "DB memory" are therefore three vendor names for one 32 MiB pool, BAR2.
The full `PY_SDRAMCSR` bit decode is [§3.5.3](03-probe-init-and-safety.md).

---

## 1.6 BAR1 at a glance

BAR1 is 128 KiB. Registers are addressed by **word index**, and the byte offset is
`index * 4` — the RHEL3 DDX maps the window as `unsigned int *` and indexes it directly, so
Cougar word `0x2010` is byte `0x8040` and Python word `0xc00` is byte `0x3000` **[VENDOR]**. The
header states the rule as code (`drm-wildcat/wildcat_cougar_regs.h`):

```c
/* Register BAR (fn0 BAR1) byte offset of a Cougar word index. */
#define WC_CG_BYTE(off)		((unsigned int)(off) * 4u)
```

| BAR1 range | Contents |
|---|---|
| `0x0000`–`0x1fff` | the Solaris driver maps a `0x2000`-long region here and uses it **only** as an address source for `mmap`; no register in it is named or read, and a read of offset 0 is fatal ([§1.10.2](#1102-never-read-an-offset-that-has-not-been-read-before)) |
| `0x2000`–`0x2fff` | the base of the vendor's general register mapping (Solaris `pCougarRegs` = BAR1 + `0x2000`); no offset inside it is separately named ([§2.2](02-register-map.md)) |
| `0x3000`–`0x3070` | Python block: `PY_CSR`, DMA engine, TBus control ([§2.3](02-register-map.md)) |
| `0x3080`–`0x31af` | unnamed Python words the vendor reads and writes (`0x3184`, `0x3190`, `0x3198`, …) |
| `0x31b0`–`0x31e8` | byte-wide GPIO/serial ports: DDC, clock-source and monitor-present, power margining, LM75, ICS307 |
| `0x32a0`–`0x32ef` | `PY_CONFIG_HEADER_REGION` — the board configuration header (straps), byte-addressed ([§1.9.1](#191-the-board-configuration-header)) |
| `0x4000 + cbus*0x400 + tc*0x100`, words `0x1004`/`0x1008`/`0x1010` | per-Tomcat `TC_CSR`, `LAST_VAL_HDR` and `TC_CONFIG`; banks `0x4000` and `0x4400` are the two the vendor addresses individually. The PLL words below share this address range |
| `0x4090`, `0x40a0`, `0x40b0`, `0x40c0` (words `0x1024`, `0x1028`, `0x102c` = `WC_PLL_DATA`, `0x1030` = `WC_PLL_STROBE`) and the sibling bank at `+0x400`: `0x4490`, `0x44a0`, `0x44b0`, `0x44c0` | video-PLL banks. The `0x400` stride here is the PLL bank / pipe, **not** the CBus; pipe 0 is the shared bank ([§4.6](04-display-and-modeset.md)) |
| `0x6000` | broadcast alias of the Tomcat window; **offset 0 is the command FIFO port** |
| `0x8000`–`0x83ff` | the routed Cougar display window (words `0x2000`–`0x20ff`) |
| `0x8400`–`0x9fff` | unbacked in the scanned offsets — reads returned `0xffffffff` |
| `0xa000`–`0xa3ff`, `0xb000`–`0xb3ff` | **aliases** of the routed `0x8000` window, for reads and writes; the Solaris driver maps `0xa000` as its "direct access" window |
| `0xa400`–`0xafff`, `0xb400`–`0xbfff` | address echo (the read returns a value derived from the address) |
| `0xc000`–`0xffff` | unbacked in the scanned offsets |
| `0x10000`–`0x1ffff` | an aperture onto the 64 KiB FCode PROM — byte-identical to the expansion-ROM BAR over every range a driver reads ([§1.9.2](#192-fru-and-the-factory-data-in-the-prom)) |

Three cautions on that table. First, it is a **map of offsets that were read successfully**, not a
licence to read anything inside a listed range: see [§1.10.2](#1102-never-read-an-offset-that-has-not-been-read-before).
Second, the `0xa000`/`0xb000` aliases follow the routing exactly as `0x8000` does: under a routing
that selects only the second Cougar, one register's value changed and *both* aliases followed it,
which makes them aliases of the routing-selected window rather than fixed per-Cougar apertures
**[HW]**. Writes alias too: a cursor position written through `0xa0b0`, and again through `0xb0b0`,
read back through `0x80b0` as written **[HW]**. The Solaris driver relies on that — it clears the
multisample link registers through `0xa000` at attach and at every mode-set **[VENDOR]**. Nothing
needs the aliases; the reference driver uses `0x8000` throughout. Third, the Cougar *pipeline* registers `0x2080`–`0x20df` are **written** only through the command
stream, never by an MMIO store ([§1.8.3](#183-the-four-cougar-bank-windows)); the vendor's own
`/proc` dump does *read* them through this window.

The complete dictionary is [chapter 2](02-register-map.md).

---

## 1.7 Endianness

The device is little-endian; the reference host is big-endian. Four separate conversions follow, and
mixing them up is the most common porting mistake on this board.

### 1.7.1 Registers

Register accesses are little-endian. The kernel driver uses `readl()`/`writel()`, which swab on
sparc64; the userspace tools do it explicitly (`drm-wildcat/tests/wcconfig.c`):

```c
static uint32_t reg_rd(volatile uint32_t *bar1, uint32_t off)
{
	return __builtin_bswap32(bar1[off / 4]);	/* LE regs, BE host */
}
```

The Solaris driver reaches the same bytes by mapping its five **register** windows with a
little-endian access attribute, `ifb_littleEnd` (a `DDI_STRUCTURE_LE_ACC` descriptor) **[VENDOR]**.
Its framebuffer and DVMA windows use two *different* attributes, `fbmap_attr` and `nosw_attr`, which
are not the little-endian one — the three must not be flattened into one rule.

### 1.7.2 The framebuffer aperture is red-low

Pixels in the aperture are stored little-endian with **red in byte 0** — the byte order is
`[R, G, B, X]`. A host-native `0x00RRGGBB` word must therefore become a rotate on a big-endian host
(`drm-wildcat/wildcat_kms.h`):

```c
static inline u32 wc_xrgb_to_dma(u32 v)
{
#ifdef __BIG_ENDIAN
	return rol32(v, 8);
#else
	return cpu_to_le32(wc_xrgb_to_rlow(v));
#endif
}
```

Solaris reaches the identical bytes with a red-low visual; its framebuffer mapping uses `fbmap_attr`,
whose endianness field has not been decoded — unknown — so the red-low byte order is what the visual
and the Linux rotate agree on, not something read off that attribute. **There is no alternate
big-endian scanout mode** — do not go looking for one **[HW]**. The CLUT is red-low too: an entry
packs as `(B10 << 20) | (G10 << 10) | R10` (`wc_clut_pack()`);
see [§4.13](04-display-and-modeset.md).

### 1.7.3 Command and DMA words in host memory

DMA control blocks (8 words, `0x20` bytes) and their payloads are **little-endian in host memory**.
This was settled on hardware: a fence control block completed only when word 6 (the TBus target) was
written little-endian, and an all-big-endian probe timed out **[HW]**. Every builder in
`drm-wildcat/wildcat_dma.c` therefore uses `cpu_to_le32()` unconditionally:

```c
static void wc_dma_build_cb(__le32 *cb, dma_addr_t bus, u32 len, u32 tbus,
			    u32 ctrl, dma_addr_t link)
{
	cb[0] = 0;					/* no scatter table */
	cb[1] = cpu_to_le32((u32)bus);
	cb[2] = cpu_to_le32((len & WC_CB_COUNT_MASK) | ctrl);
	...
	cb[6] = cpu_to_le32(tbus);
	cb[7] = cpu_to_le32((u32)link);
}
```

Command-stream words are 32-bit little-endian on the wire, and the Tomcat microcode container is a
little-endian file copied raw into little-endian host memory ([chapter 7](07-tomcat-microcode.md)).

### 1.7.4 Byte streams that are not words

Two regions are **byte streams** and must not be read with a word accessor that swaps: the board
configuration header ([§1.9.1](#191-the-board-configuration-header)), whose multi-byte fields are
little-endian within the stream, and the FRU page in the expansion ROM, whose strings are plain
ASCII and whose one timestamp is a **big-endian** `time_t` **[HW]**.

---

## 1.8 Routing and register windows

### 1.8.1 The graphics subsystem routing register (GSR)

BAR1 `0x8040` (Cougar word `0x2010`, `CG_GSR`) decides which Cougar(s) an access to the display
window reaches and which Cougars a routed status acknowledgement can touch. The fresh-boot value on
this board is `0x010f0103` **[HW]**. The driver derives its three working words from the Cougar
count exactly as the vendor's configuration routine does (`drm-wildcat/wildcat_main.c`):

```c
	mask = (1u << wc->num_cougars) - 1;
	wc->gsr_main  = (1u << 8) | 0x10f0000 | mask;
	wc->gsr_load  = 0x101 | 0x10f0000;
	wc->gsr_slave = wc->num_cougars >= 2 ?
			((mask & ~1u) | 0x200) | 0x10f0000 : 0;
```

| Word | Value here | Use |
|---|---|---|
| `gsr_main` | `0x010f0103` | resting routing; scanout composition happens under it |
| `gsr_load` | `0x010f0101` | Cougar 0 only, for the per-unit programming pass |
| `gsr_slave` | `0x010f0202` | the *second Cougar of the same head* |
| broadcast | `0x010f01ff` | everything selected; the vendor's mode-set tail leaves it installed |

Writing the GSR is not a bare store. `CGWriteSubsystemRoutingRegister` strobes a timing register ten
times whenever the `0xff00` field changes, and the driver reproduces it in its routing-write helper
(`drm-wildcat/wildcat_modeset.c`, `wc_write_gsr()`; the guard that enforces the symmetry rule below
is elided here):

```c
	writel(val, wc->regs + WC_CG_GSR);
	if ((old ^ val) & 0xff00)
		for (i = 0; i < 10; i++)
			writel(readl(wc->regs + WC_CG_DOG_TRACK),
			       wc->regs + WC_CG_DOG_TRACK);
```

Which of the nine low bits means what is **not decoded**; only the composed words above are proven.

**Routing and interrupts interact, dangerously.** The routed subsystem interrupt source is
level-driven by the OR of the Cougar leaves, but a leaf acknowledgement only reaches the Cougars the
routing write-enables. Installing a routing that selects **fewer** Cougars than the one the source
was armed under leaves a leaf unreachable and the line re-fires forever — measured as roughly thirty
million interrupts in three minutes, about 165 000 per second, cured only by restoring the resting
routing **[HW]**. The rule is symmetry: the acknowledging routing must write-enable
a superset of the arming routing. `wc_gsr_park()` / `wc_gsr_unpark()` implement it by masking the
source first, moving the routing, and acknowledging only after the routing is back.

### 1.8.2 Register windows are per-Cougar

Because the display window is routed, a read taken under a multi-Cougar routing is not attributable
to one Cougar. The vendor's own dumps re-route to a single Cougar with `(0x101 << i) | 0x010f0000`,
read, then restore **[VENDOR]**. A difference between two Cougars' readbacks is only real if the
driver's own two-pass programming has been ruled out first: the driver's second-pass write produces
exactly such a per-Cougar delta **[HW]**.

### 1.8.3 The four Cougar bank windows

The Cougar pipeline registers `0x2080`–`0x20df` are loaded **through the command stream**, in four
windows of 24 consecutive registers each. The command word is
`opcode << 24 | 1 << (offset - base)`; the word count is `popcount(mask) + 1`; payloads follow in
ascending register order (`drm-wildcat/wildcat_cougar_regs.h`):

| Opcode | Name | Window |
|---|---|---|
| `0x61` | LoadRasterizationRegisters | `0x2080`–`0x2097` |
| `0x62` | LoadTextureRegisters | `0x2098`–`0x20af` |
| `0x63` | LoadFragmentRegisters | `0x20b0`–`0x20c7` |
| `0x64` | LoadFragmentSystemRegisters | `0x20c8`–`0x20df` |

```c
#define WC_CG_LOAD(op, off) \
	(WC_CG_OPCODE(op) | (1u << ((unsigned int)(off) - WC_CG_BANK_##op##_BASE)))
```

The opcode names come from the Solaris `jfbdaemon` helper's command-stream validator,
`process_cougar`, which accepts each opcode under the vendor's own name **[VENDOR]**. The
**bank-to-offset map itself is derived, not read from a name table** — no binary prints a bank word
next to a register name — which is why the header carries build-time assertions pinning every word
the tree emits **[INFERRED]**. Six indexed lookup ports (`0x20e4`–`0x20ef`) are outside the banks and
are loaded by fixed-length bulk opcodes instead. The full Cougar-space grammar, including the load
formula and the word count, is [§8.4](08-command-stream.md).

### 1.8.4 Two ways into the command FIFO

There are exactly two ways to feed the engine, and they differ in whether the Tomcat sees the words:

- **CPU (PIO) stores to BAR1 `0x6000`** bypass the Tomcat and reach the Cougar request processor
  directly. This is why the 2D console works with no microcode loaded **[HW]**.
- **DMA to TBus target `0x6000`** passes *through* the Tomcat, so it needs microcode resident —
  either the small pass-through image or the full geometry container **[HW]**.

### 1.8.5 "Pass-through" means three different things

The word appears in three unrelated places, and they have never been tied together on hardware —
treat them as distinct until they are:

1. **The PassThrough envelope.** Every Cougar register frame is opened with `PassToken(2)` then
   `PassThrough(0)` and closed with `PassThrough(1)` then `PassToken(1)`
   (`drm-wildcat/wildcat_cougar_regs.h`):

   ```c
   #define WC_CG_ENVELOPE_OPEN_TOKEN	WC_CG_PASS_TOKEN(2)	/* 0x5b000002 */
   #define WC_CG_ENVELOPE_OPEN		WC_CG_PASS_THROUGH(0)	/* 0x5a000000 */
   #define WC_CG_ENVELOPE_CLOSE		WC_CG_PASS_THROUGH(1)	/* 0x5a000001 */
   #define WC_CG_ENVELOPE_CLOSE_TOKEN	WC_CG_PASS_TOKEN(1)	/* 0x5b000001 */
   ```

   A bank load sent **naked** while geometry microcode is resident is parsed by the Tomcat as its own
   command and stalls the FIFO — a wedge, not an error **[HW]**. With no geometry microcode resident
   the same naked command is harmless, which is the negative control that proves the mechanism.
2. **Pass-through microcode** — a small Tomcat image whose job is to forward Cougar words, so that
   DMA'd 2D works without the full geometry container ([chapter 7](07-tomcat-microcode.md)).
3. **A "pass-through mode" status bit** in the Cougar's pipeline-routing readback (`0x205d`
   bit `0x10000000`) **[VENDOR]**.

Two more routing opcodes travel *inside* the stream and must not be confused with the GSR:
`SetPipelineRouting` (`0x54`) and `SetPipeLineLoadRouting` (`0x5c`, where bit *n* makes Cougar *n*
the destination of the register loads that follow). Every multi-word Cougar chunk — sent by DMA or
pushed word-by-word by the CPU; the driver's PIO 2D emitters lead with it too — is additionally
prefixed by a `PacketHeader` word: tag `0x40` in bits 23:16 and the body word count in the low half.
Its top byte is zero, so it lands in neither opcode space and is consumed before dispatch
**[VENDOR]**. See [§8.4](08-command-stream.md).

---

## 1.9 Board configuration: straps, FRU and inherited state

### 1.9.1 The board configuration header

BAR1 `0x32a0`–`0x32ef` — `PY_CONFIG_HEADER_REGION`, Python word `0xca8`
([§1.4.1](#141-python--the-bus-controller)) — holds an 80-byte block the Solaris driver copies
wholesale (the RHEL3 DDX copies 84 bytes, `0x32a0`–`0x32f3`). It is
**byte-addressed with little-endian multi-byte fields**,
which is proven three ways in the binaries — the Solaris copy routine's own byte-swap list, the way
the DDX renders a version string out of two of its bytes, and agreement between the x86 and SPARC
drivers — and confirmed by five live anchors on the board **[HW]**.

Read as a byte stream, this board's header is **[HW]**:

```
32a0  3d 3d a2 07 02 00 55 84 01 00 80 03 3d 3d 44 10
32b0  44 10 5b 71 01 00 00 f8 7a 1b bc 07 00 01 00 00
32c0  42 1b 15 b8 05 26 04 38 00 05 06 00 00 13 0a dc
32d0  08 33 2a 35 02 00 8e a7 c6 f6 60 80 06 00 c0 00
32e0  37 23 00 10 00 08 00 00 53 55 04 bc 00 3e b4 3e
```

**Where it comes from.** The same 80 bytes are stored in the FCode PROM at offset `0xf1a0`,
byte-for-byte, followed at `0xf1f0` by `00 00 00 4f` — the four bytes the RHEL3 DDX's 84-byte copy
would read at `0x32f0`–`0x32f3` **[HW]**. The bus controller also loads part of the header into its
PCI configuration space: header words `0x32a0`, `0x32a8`, `0x32ac`, `0x32a4`, `0x32b0` and `0x32b8`
equal configuration dwords `0x00` (vendor/device), `0x08` (class/revision), `0x2c` (subsystem),
`0x44`, `0x50` and `0x58` exactly; `0x32b4` and `0x32bc` have no counterpart (configuration `0x54`
and `0x5c` differ) **[HW]**. The header is therefore the board's configuration image, and the BAR1
window is a read-only view of it.

| Offset | Value here | Meaning | Evidence |
|---|---|---|---|
| `0x32a0`/`0x32a2` | `3d3d` / `07a2` | PCI vendor and device, little-endian | [HW] |
| `0x32a4` | `0x02` | `& 0xf` = total Cougar count | [VENDOR] |
| `0x32a6` | `0x55` | runtime bus clock, 85 MHz (the vendor field `dwTcrBusRuntimeFreq`) | [VENDOR] |
| `0x32ac`/`0x32ae` | `3d3d` / `1044` | the PCI subsystem vendor and id: identical to configuration dword `0x2c`, which is where every driver reads it | [HW] |
| `0x32b0`/`0x32b1` | `44 10` | rendered by the DDX as a board version string | [VENDOR] |
| `0x32b2` | `0x5b` | clock-generator channel C target for a **single-head** configuration, 91 MHz; the driver stores it doubled | [VENDOR] |
| `0x32b9` | `0x1b` | flags: bit 2 = VTG control bit 18, bit 4 = shared PLL bank, bit 7 = suppress a one-Cougar clock bit | [VENDOR] |
| `0x32ba` | `0xbc` | bit 4 set = the 67.5 MHz video-PLL reference variant | [VENDOR] |
| `0x32bb` | `0x07` | bit 3 clear selects the ICS9161 clock-generator branch rather than ICS307 | [VENDOR] |
| `0x32c1` | `0x1b` | `>> 3` is a family field. The Solaris decoder that ships for this board finishes decoding the header only when it is 3; the RHEL3 `WCDetermineWildcat4Configuration` demands 4 and `WCDetermineWildcat3Configuration` demands 3. This board reads 3 ([§1.3.2](#132-the-vendor-drivers-own-model-tables)) | [VENDOR] |
| `0x32d0` | `0x08` | framebuffer size in 16 MiB units → 128 MiB | [VENDOR] |
| `0x32e0` | `0x37` | `(v >> 2) & 0xf` = texture-memory size code → 128 MiB per Cougar | [VENDOR] |
| `0x32e8` | `0x53` | the same channel C target for a **dual-head** configuration, 83 MHz; not selected on this one-head board | [VENDOR] |

The head-count selector between the two channel-C targets is the number of display **heads**, not
the number of Cougars: `WCDetermineWildcat4Configuration` sets a single-screen flag from
`head count == 1` and then takes `0x32b2` under it and `0x32e8` otherwise, doubling whichever it
picked **[VENDOR]**. This board is two Cougars on one head, so it takes the `0x32b2` value.

The complete byte map, and the register words the header composes, are
[§3.4](03-probe-init-and-safety.md). The Linux driver reads exactly four of these at probe and
refuses to bind on an implausible result — a good template for a port, because it fails early
instead of mis-programming clocks (`drm-wildcat/wildcat_main.c`, `wildcat_pci_probe()`):

```c
	wc->num_cougars = readb(wc->regs + WC_STRAP_NCOUGARS) & 0xf;
	wc->clkgen_c2 = (u32)readb(wc->regs + WC_STRAP_CLKGENC0) * 2;
	strap = readb(wc->regs + WC_STRAP_FLAGS);
	wc->vtg_bit18 = strap & 0x04;
	wc->suppress_1c_vcc_bit1 = strap & 0x80;
	if ((wc->num_cougars != 1 && wc->num_cougars != 2) || !wc->clkgen_c2) {
		dev_err(&pdev->dev,
			"implausible config straps: %u cougars, clkgen*2 %u\n",
			wc->num_cougars, wc->clkgen_c2);
		return -ENODEV;
	}
	wc->tex_mem_bytes = wc_texmem_from_strap(readb(wc->regs +
						       WC_STRAP_TEXMEM));
```

**Framebuffer size has two vendor producers and they can disagree.** Solaris takes it from the PCI
register-set size; the RHEL3 driver takes `byte[0x32d0] << 24`. On this board both give
`0x08000000`, and the Linux driver reports `pci_resource_len(pdev, 0)` — the aperture — as
`vram_bytes` **[VENDOR]**. A board whose fitted memory differs from its aperture would break the
equivalence; keep the two notions separate in a port.

### 1.9.2 FRU and the factory data in the PROM

The top of the 64 KiB FCode PROM holds three objects a driver may want, at fixed offsets
**[HW]**:

| PROM offset | Length | Contents |
|---|---|---|
| `0xf1a0` | 80 (+4) | the board configuration header of [§1.9.1](#191-the-board-configuration-header) |
| `0xf200` | 48 | the factory DDR delay-tap table: six words per rasterizer, installed by the vendor at machine start ([§3.6.3](03-probe-init-and-safety.md)) |
| `0xf400` | `0x800` | the Sun FRUID container that the boot firmware's `s-fru-dev`/`s-fru-offset`/`s-fru-len` properties (`fcode-prom`, `0xf400`, `0x800`) point at |

The FRUID container opens with a segment table (`08 00 01 10 85 01` then segment `SD` at container
offset `0x733`, length `0xcd`), and that segment holds one Sun "ManR" manufacturing record: a
four-byte record header at `0xfb33` (`f8 00 10 b7`, 183 bytes of payload) and then the fields
**[HW]**:

| PROM offset | Field |
|---|---|
| `0xfb37` | manufacture timestamp, big-endian `time_t` — `0x421a46bf`, 2005-02-21 20:38:23 UTC |
| `0xfb3b` | product description, 80 bytes (`Sun XVR-1200 Graphics Accelerator`) |
| `0xfb8b` | manufacture location, 64 bytes |
| `0xfbcb` | Sun part number, 7 ASCII digits (`3753101`) |
| `0xfbd2` | Sun serial number, 6 ASCII characters (`011880`) |
| `0xfbd8` | vendor code, 2 bytes |
| `0xfbda` | hardware dash level and revision, 2 + 2 ASCII characters, printed as `-NN revRR` |
| `0xfbde` | short name, 16 bytes (`SUNW,XVR-1200`) |
| — | the PROM banner is found by scanning the image for `@(#)` |

Solaris `fbconfig -prconf` on this board prints Type `XVR-1200`, serial `3753101011880` (part
number and serial run together), hardware revision `-04 rev50`, manufacture date
`Mon Feb 21 22:38:23 2005` — the same timestamp, rendered in a UTC+2 local time zone — and PROM
information `@(#)jfb.fth 1.10 03/04/03 SMI` **[HW]**. The Solaris driver's own "serial FRU image"
call, `jfb_getsfru_image`, copies exactly `0x800` bytes from `s-fru-offset`, i.e. this container
**[VENDOR]**.

Two ways reach the PROM, and they read identically **[HW]**:

- **The expansion-ROM BAR**, with the ROM-enable bit set in configuration dword `0x30` for the
  duration of the copy (`drm-wildcat/tests/wcconfig.c`). The sysfs `rom` node truncates at the end
  of the FCode image chain, below `0xf1a0`, so the raw ROM window is required.
- **BAR1 `0x10000`**, the window the Solaris driver maps for its FRU and DDR reads. Over the DDR
  table, the container header and the whole ManR record it returns exactly the ROM BAR's bytes.

### 1.9.3 What the boot firmware has already done

By the time an OS driver loads, OpenBoot has programmed the clocks, the SDRAM/DDR controls, TBus
timing, the texture and framebuffer memory controls, the colour-mode descriptors and the palette,
and it is scanning out. Every board-header-derived word that has been compared — `PY_TBUSCTL`,
`CG_FRMBUFMEMCTRL`, `CG_TXTMEMCTRL`, `CG_RFRSHCTRL`, the unnamed Cougar words `0x2058` and `0x2060`,
and three auxiliary video-PLL frequency words — matched byte-exact against what the firmware had
already left in the registers, and `PY_SDRAMCSR` reads identically before and after the Linux driver
loads **[HW]**; the table is [§3.4.3](03-probe-init-and-safety.md). The Linux driver consequently
**inherits** that state rather than replaying the vendor's clock and start sequences; the vendor
sequence itself is [§3.7](03-probe-init-and-safety.md) and what the reference probe actually replays
is [§3.8](03-probe-init-and-safety.md).

The colour-mode descriptors the firmware leaves are four distinct words — `0x00160400`, `0x00160551`,
`0x00160792`, `0x00160550` — and any lifecycle that hands the console back must restore *those*, not
the driver's own truecolor value **[HW]**. See [§4.5](04-display-and-modeset.md).

---

## 1.10 Hard safety rules

Read this section before writing a single register. On this platform the usual assumptions —
"a read is harmless", "a reset recovers", "an error returns an error" — are all false.

### 1.10.1 An MMIO bus error is a kernel panic, not an error return

On sparc64/Cheetah+, a deferred error trap whose fault address is not main memory is
**unconditionally fatal** on a stock kernel. In the kernel's own handler the exception-table search
that would turn a faulting access into an error return lives *inside* the "is this main memory?"
arm; an MMIO address takes the other arm, `recoverable` is forced to zero, and the function panics.
The one bypass (`pci_poke_in_progress`) is declared in a private arch header and is never exported,
so no module can arm it, and there is no PCI error-recovery callback path in the sparc64 code at all
**[HW]**.

Consequences a driver author must internalise:

- No ordinary `readl()`/`writel()` on this board can be made safe by a fixup, a fault-disable, or a
  try/catch of any kind.
- A wedge can poison the *whole* BAR1 aperture, not just the FIFO: stores to `0x6000` collect
  "Excessive Retries" until the bridge gives up, and the **next ordinary register access** — a
  display register — takes the bus error **[HW]**.
- Therefore `rmmod` followed by `insmod` on a wedged card is a guaranteed panic, not a retry: a
  fresh probe has no memory of the wedge and touches the FIFO on its way to enabling the console.
- With a framebuffer console attached, the deferred-damage worker will panic the machine on its own
  within a frame or two, with no user action. Any deliberate wedge experiment must run with the
  console disabled (`nofbdev=1` on the reference driver).

**Guarded accessors.** The reference platform's kernel carries a small patch that gives drivers
the configuration-space accessors' protection for MMIO: `sparc64_readl_guarded()` and
`sparc64_writel_guarded()`, announced by `SPARC64_HAVE_GUARDED_MMIO`, run one access inside the
same poke window the trap handlers already honour and return `-EIO` instead of panicking. Each takes
a global lock and two `membar #Sync`, so they are for the few accesses where a wedge is first
noticed, not for ordinary I/O; and a posted *write* can still fault after the window closes, so the
reads are the protective ones. One real bus error — a routed Cougar status read on a wedged engine —
has been survived this way, with the host still reachable over the network **[HW]**. The reference
driver guards exactly the accesses that can run unprompted on a wedged board: the first Cougar
status read in the interrupt handler, the scanout-position read DRM calls for vblank timestamps,
the vertical-retrace arm and disarm, the frame-signature reads, and the recovery preflight. A
failed guarded access latches the driver's wedge state and refuses all later engine work.

**Two kinds of wedge.** What can be done after a wedge depends on whether the registers still
answer **[HW]**:

| Wedge | What it looks like | Recovery |
|---|---|---|
| **Responsive aperture** | a DMA transfer never completes: the DMA control register sticks at `0x7`, current == next control block, but register reads still succeed (guarded) | in place, by replaying the vendor's complete clock and machine-start sequence and reloading the microcode ([§3.7.6](03-probe-init-and-safety.md)) — measured to restore 2D, DMA uploads and native 3D without a reboot |
| **Poisoned aperture** | a guarded register read returns `-EIO` | none in place. A warm reboot reset the board in the one measured case — breadcrumb cleared, engine idle — and a power cycle is the fallback |

In-place recovery must not run on a poisoned aperture: its first act is a guarded read of two
registers, and it stops there if either faults.

### 1.10.2 Never read an offset that has not been read before

A plain 32-bit **read** of BAR1 offset 0 panicked the machine **[HW]**. So did two other read
batches during range scanning. Unbacked offsets *sometimes* return `0xffffffff` or an address echo
without faulting, which is exactly what makes range scanning so dangerous: it looks safe until it
is not, and the surviving log gives no clue which offset did it.

The rule the reference driver follows:

> Read only offsets that have a prior successful read **on this board**. No range sweeps. No
> "by symmetry with the neighbouring register". Announce an offset on the console *before* reading
> it the first time, so the last line before a panic names it.

The driver encodes this as a two-tier list, neither of which runs at probe: both are lab-only
captures, off by default, taken from a read of the `wildcat_recover` debugfs node with the module
parameter `lifecycle=1` (tier 1) or `lifecycle=2` (tier 1 and tier 2). Tier 1 is read freely
(`drm-wildcat/wildcat_main.c`, `wc_lifecycle_save_tier1()`): `0x3000`, `0x3008`, `0x3040`, `0x31c0`,
`0x31d8`, `0x31dc`, `0x31e0`, `0x31e4`, `0x40a0`, `0x40b0`, `0x40c0`, `0x44a0`, `0x44b0`, `0x8040`,
`0x8044`, `0x805c`, `0x8060`, `0x8064`, `0x8098`, `0x80c4`, `0x80d8`, `0x80e8`, `0x80ec`, `0x8158`,
`0x815c`, and `0x32a0`–`0x32ec`. Tier 2 offsets are vendor-cited but have never been read here, and
each one is printed before it is touched:

```c
	for (i = 0; i < ARRAY_SIZE(tier2); i++) {
		drm_info(&wc->drm, "lifecycle tier2: about to read 0x%04x (%s)\n",
			 tier2[i].off, tier2[i].name);
		*slot[i] = readl(wc->regs + tier2[i].off);
	}
```

One vendor-cited offset in the display window is deliberately kept **out** of both tiers: a read of
`0x804c` (Cougar word `0x2013`) is believed to pop the Cougar request FIFO **[INFERRED]**. The
vendor's own drain loop reads it up to ten times while the Cougar status register says data is
present, which is strong evidence, but no hardware experiment has confirmed the pop. The reference
driver never reads it, and neither should a port.

### 1.10.3 Decoding a panic

Capture the `ERROR(n):` lines *above* the panic — they carry the fault address, and nothing else
names the offset. Then:

```
BAR1 offset = afar - 0x7f700100000
```

The separate "PCI AFAR" line is PCI-local instead (BAR1 decodes at PCI `0x00100000`), so a PCI AFAR
of `0x00106000` is BAR1 `0x6000` **[HW]**.

### 1.10.4 The FIFO port and the broadcast routing

The precise rule is about the **aperture**, not the routing:

> Do not CPU-store to the FIFO command port at BAR1 `0x6000 + 0` while the broadcast routing
> `0x010f01ff` is installed. Restore the resting routing first.

A fast-clear packet pushed word-by-word into `0x6000 + 0` under that routing produced a fatal bus
error **[HW]**. What is *not* forbidden: the mode-set path writes `0x010f01ff` and then writes
ordinary **displaced** registers in that window on every mode-set, and that is production-proven;
the vendor's own start sequence — the Solaris `jfb` driver's `Init3` — writes only displaced offsets
there, `+0x10` (broadcast `TC_CSR`) and `+0x40` (broadcast `TC_CONFIG`), and never offset 0; it feeds
the FIFO by DMA to TBus target `0x6000` instead **[VENDOR]**. The scanout path restores the resting
routing before it touches the FIFO, and says so in place (`drm-wildcat/wildcat_display.c`).

### 1.10.5 Never PCI-reset the card

The function has no FLR; the only reset method Linux offers it is the power-management
transition, selected merely because the PM capability says `NoSoftRst-`. Performed on a healthy card
with no driver bound, it left configuration space **byte-identical** across all sixteen header
dwords, all BARs still decoding, status clean — and the chip stopped answering MMIO. The next
register read panicked **[HW]**. The reference platform's kernel therefore carries a PCI quirk that
marks this device (`3d3d:07a2`, subsystem `3d3d:1044`) `PCI_DEV_FLAGS_NO_PM_RESET`, so that no
generic path — `reset_method`, VFIO, a hot-reset request — can choose it; on a kernel without the
quirk, write an empty string to both functions' `reset_method` files. The card sits alone on its
host bridge's root bus, so there is no secondary-bus reset either, and the bridge control bit that
Sun's other host bridges use for PCI `RST#` (bit 8 of the PBM control register) has no observable
reset effect on this one: pulsed with the card unbound, it left the breadcrumb of
[§1.10.7](#1107-the-breadcrumb-and-what-a-refused-probe-looks-like) intact **[HW]**.

The reset that *does* exist is the vendor's own: the Solaris driver's reset ioctl marks the
microcode invalid and re-runs the complete power-management initialisation — PCI command, the
configuration-dword-`0x4c` strobe, the whole clock program and the machine start — and reloads the
microcode **[VENDOR]**. It needs a responsive aperture, and it is what the in-place recovery of
[§1.10.1](#1101-an-mmio-bus-error-is-a-kernel-panic-not-an-error-return) replays
([§3.7.6](03-probe-init-and-safety.md)). The configuration-dword-`0x4c` pulse on its own is not a
reset: a `1 → 0` pulse on a stalled DMA engine cleared its registers (control `0x7` → 0) but the
next microcode upload still timed out **[HW]**.

Related: neither vendor driver ever clears the memory-decode or bus-master bits of the PCI command
register; the vendor's only fault-time action is to write back the latched PCI error status bits.
The vendor also has **no watchdog**: the Solaris `jfb` driver's `ifb_dma_idle` prints
"DMA not responding after %d seconds" and simply returns, and its `jfb_wait_piosafe` prints and keeps
waiting **[VENDOR]**. `GE_RST` (`PY_CSR` bit 2) is a **name only**: it appears in the vendor `/proc`
dump and no code in any vendor binary asserts it **[VENDOR]**; it reads 0 at rest on this board
**[HW]**. The reference driver's interrupt acknowledgement writes the sampled low 24 bits back, so
the bit has in fact been written back as read for the driver's whole history, with no observable
effect. Nothing needs it: the reset that works is the full re-initialisation above.

**The inherited bus master is a hard rule, not a detail.** The boot firmware leaves PCI bus
mastering *enabled* ([§1.2.1](#121-identity-and-configuration-header)) and a warm reboot does not
reliably reset the DMA block, so a stale control-block chain can still be live when a driver
attaches. Kill the inherited command — `pci_clear_master()` and the DMA engine's own control
registers — **before** allocating any object whose address such a chain could reach, and re-enable
mastering only when DMA is actually wanted ([§3.8](03-probe-init-and-safety.md)).

### 1.10.6 Registers that must never be written, and one that must never be read-modify-written

Five Cougar registers hold board-header-derived clock and DRAM values and must never be written
(`drm-wildcat/wildcat_cougar_regs.h`): `CG_FRMBUFMEMCTRL` (`0x2036`), `CG_RFRSHCTRL` (`0x203a`),
`CG_BUSPLLCTRL` (`0x2050`), `CG_TXTPLLCTRL` (`0x2051`), `CG_FRMBUFPLLCTRL` (`0x2052`) **[VENDOR]**.

The video-PLL strobe at `0x40c0` has **38 stores and zero reads** across the four vendor binaries,
every one of them a literal `0x1000` or a literal `0`. Never turn its load sequence into a
read-modify-write: its read value is not software state, and feeding it back would OR hardware bits
into a load-enable mask **[HW]**. Two back-to-back reads return different values, so whatever a
read returns is not the register's content; treat the strobe as write-only and never read it.

### 1.10.7 The breadcrumb, and what a refused probe looks like

Whatever the recovery story, the driver's first job is to stop *compounding* a wedge. It persists a
one-byte marker in the device's own configuration space at the interrupt-line byte, which is free
scratch on this platform (the host bridge never assigns it, and the vendor driver writes the same
byte itself, which proves the device implements it read/write) (`drm-wildcat/wildcat_kms.h`, written
by `wc_mark_write()` in `wildcat_main.c`):

```c
#define WC_MARK_CLEAR	0x00	/* clean shutdown; board believed sane */
#define WC_MARK_ACTIVE	0x5a	/* driving the engine right now */
#define WC_MARK_WEDGED	0x5b	/* engine wedged; refuse re-probe until reset */
```

`wc_pci_preflight()` runs **before** the device is enabled and before the aperture is mapped, reads
configuration space only, and refuses to bind on `ACTIVE` or `WEDGED`. The mark is armed immediately
before the first `writel()` and cleared only by a clean removal or a clean system shutdown — and
neither clears it while the driver's wedge latch is set, so a wedge survives `rmmod` and the next
probe still refuses. That is fail-safe by construction: the risky direction is to forget to set the
mark, not to forget to clear it. A successful in-place recovery re-arms `ACTIVE`; a failed one leaves
`WEDGED`.

A board reset clears it too. A power cycle does, through PCI `RST#`; and so did a warm reboot after a
poisoned-aperture wedge — the mark read `WEDGED` before `reboot` (the shutdown path leaves it alone
on a wedged board), `00` on the next boot, and the engine status read idle with no request error
**[HW]**. One measurement, but it is the case that matters: the configuration byte did not survive
the reboot, so neither did the wedge.

Clearing a stale mark by hand is deliberate: the refusal message itself prints both ways to do it —
`setpci -s <BDF> INTERRUPT_LINE=00`, or loading with the module parameter `ignore_wedge=1` (default
0), which logs a warning and proceeds into MMIO anyway.

Two operational notes: configuration space stays readable on a dead device **[HW]**, but use
**dword reads only** — in the sparc64 host code the size-1 and size-2 configuration paths launder the
value through an uninitialised local and overwrite the safe preset with stack garbage on a fault
**[INFERRED]** (read from the host's configuration accessors, not measured). And a refused probe
leaves the module *loaded* with the device
*unbound*, so a test must assert on the driver link and the DRM node, never on the module list.

### 1.10.8 Working discipline

- **Capture state twice and diff it.** A value that differs between back-to-back reads is not state.
  This is how the PLL strobe was shown to be write-only **[HW]**.
- **`sync` before anything that might wedge** — not only module load/unload, but any register batch
  that could stall the engine.
- **Rule out your own writes before calling a difference silicon**
  ([§1.8.2](#182-register-windows-are-per-cougar)).
- **Never write a Cougar register frame outside the PassThrough envelope**
  ([§1.8.5](#185-pass-through-means-three-different-things)).

---

## 1.11 Capability envelope

What the silicon can and cannot do, so a port knows what it is aiming at:

| Area | Capability |
|---|---|
| OpenGL class | Fixed-function, ceiling **OpenGL 1.3**. The vendor's own client library reports `1.3` with two texture units **[VENDOR]** |
| Blocked above that | GL 1.4 by absent depth-texture/shadow hardware; GL 1.5 by an absent occlusion counter — only a boolean depth-visibility flag exists **[VENDOR]** |
| Programmability | None in the fragment domain. The Tomcat runs vendor microcode; there are no shaders ([chapter 7](07-tomcat-microcode.md)) |
| Texture units | 2 ([chapter 11](11-textures.md)) |
| Multisampling | 4x, on this two-Cougar truecolor configuration, and only with the Tomcat primitive execute table installed — which the reference driver does only when loaded with `indirect_exec=1` ([§10.15](10-fragment-pipeline.md)) |
| Fixed-function stages in hardware | depth, stencil, blend, logic op, polygon stipple, scissor, fog, lighting, texgen, user clip planes, accumulation ([chapters 9](09-geometry-engine.md) and [10](10-fragment-pipeline.md)) |
| 2D | Solid fill, screen-to-screen copy, host image write, ternary ROPs, plane mask ([chapter 5](05-2d-engine.md)) |
| Cursor | One hardware sprite, 32x32, 4 bits per pixel (128 dwords of shape) ([§4.14](04-display-and-modeset.md)) |
| Displays | Hardware has two heads' worth of routing vocabulary; **one head is driven**, and the "slave" routing addresses the second Cougar of that head, not a second display ([§4.16](04-display-and-modeset.md)) |
| Sensors | An LM75 thermal sensor on a bit-banged bus ([§3.10](03-probe-init-and-safety.md)), and a per-head DDC/EDID channel ([§4.15](04-display-and-modeset.md)) |

The kernel driver reports what a given board and firmware combination actually supports through one
read-only discovery ioctl, `DRM_IOCTL_WILDCAT_GET_INFO`, whose fields include `abi_major` and
`abi_minor`, the PCI device and subsystem ids, the Cougar count, the firmware mode, version and
resident groups, `max_command_bytes` and `max_texture_bytes`, a feature bitmap, `vram_bytes` (the
BAR0 length) and `tex_pool_bytes` (`drm-wildcat/wildcat_drm.h`). A client should ask rather than
assume — several features are conditional on the microcode mode, the Cougar count and the truecolor
scanout being active, and the two `max_*_bytes` ceilings are kernel-dependent and must never be
hardcoded.

---

## 1.12 Glossary

| Term | Meaning |
|---|---|
| **Tomcat** (`TC_*`) | The VLIW geometry/command processor that runs uploaded microcode and drives the Cougars. Named in patent US6577316B2 |
| **Cougar** (`CG_*`) | The fixed-function rasterizer. Two per board here. Internal blocks: Request Processor, Setup Unit, Pixel Iterator, Texel Iterator, Texture Processor, four Resolvers |
| **Python** (`PY_*`) | The PCI/MMIO bus-controller ASIC: BAR decode, DMA engine, interrupt aggregation. Register block at BAR1 `0x3000` |
| **CBus** | The bus that carries Tomcat units; the `0x400` stride in the per-Tomcat register window |
| **TBus** | The DMA engine's destination bus. Targets: `0x6000` command FIFO, `0x4000` FIFO readback, `0x8000` DB read, `0x40f0` null sink |
| **RBUS** | The Cougar-internal interconnect, named by the vendor's status-register bit decode |
| **GSR** | Graphics Subsystem Routing register, BAR1 `0x8040`. Selects which Cougars a display-window access and a routed acknowledgement reach |
| **SPR / SPLR** | `SetPipelineRouting` (opcode `0x54`) and `SetPipeLineLoadRouting` (opcode `0x5c`) — in-stream routing words, unrelated to the GSR |
| **PassThrough / PassToken** | Opcodes `0x5a` / `0x5b`. The four-word envelope that must enclose every Cougar register frame |
| **Pass-through microcode** | The small Tomcat image that forwards Cougar words, enabling DMA'd 2D without the geometry container |
| **PacketHeader** | The DMA chunk prefix: tag `0x40` in bits 23:16, body word count in the low half. Consumed before dispatch |
| **IMAGE0 / IMAGE1** | The two 32-bit-per-pixel framebuffer planes |
| **OVERLAY0 / OVERLAY1** | The two 8-bit indexed planes composited over the image plane; index `0xff` is the transparency key |
| **WID** | Per-pixel window id; selects which colour-mode descriptor a pixel resolves through |
| **CMC** | Colour-mode control — the four descriptors at BAR1 `0x809c`, `0x80a0`, `0x80a4` and `0x80a8` that a WID selects between ([§4.5](04-display-and-modeset.md)) |
| **Tag plane / control planes** | Hidden per-pixel sample/WID/buffer tags the CPU cannot address; reinitialised by the engine fast clear |
| **Fast clear** | An engine operation that rewrites the tag planes (and, in the GL path, arms a deferred clear) |
| **DB memory** | "Direct Burst" memory: the vendor's DMA memory-type name for the 32 MiB BAR2 display-list pool, with its own error interrupt |
| **Display-list memory** | The 32 MiB BAR2 pool the vendor slices into command-buffer slots. Not scanned out |
| **LMM** | The vendor binaries' name for the on-card memory manager and its tile-based addressing; it does not appear in the reference drivers. `WCDetermineWildcat4Configuration` sets a framebuffer tile of `0x4000` bytes per Cougar and a tile height of 32 lines; the pixel breakdown of that tile is unproven **[VENDOR]** |
| **Bank window** | One of the four 24-register Cougar windows loaded by opcodes `0x61`–`0x64` |
| **Primitive execute table** | The five-entry Tomcat primitive dispatch table, installed after the first context bootstrap and **only** when the reference driver is loaded with `indirect_exec=1` (default off) ([chapter 7](07-tomcat-microcode.md)) |
| **Routine id / function selector** | A one-byte microcode function number carried in a state word — vertex output, cull, raster output, texgen, lighting, clip. Firmware-defined; not decodable from the driver ([chapter 9](09-geometry-engine.md)) |
| **Vertex mode / VMODES** | The Tomcat vertex-mode word (target, two-unit, fog, polygon mode, separate specular bits) and the state class that carries it |
| **Envelope** | Shorthand for the PassThrough/PassToken bracket around a register frame |
| **Breadcrumb** | The one-byte wedge marker the driver keeps in PCI configuration space |
| **MISR** | The frame-signature register (`0x80c8`) — the only instrument that reports what is actually scanned out ([chapter 15](15-testing-and-instruments.md)) |
| **VRT** | Vertical retrace. Enable and pending bits live in the routed Cougar status register `0x8044` |
| **Strap** | A byte of the board configuration header (`PY_CONFIG_HEADER_REGION`, BAR1 `0x32a0`), read as a hardware configuration input |
| **VTG** | Video timing generator — the Cougar block that produces the scanout timing ([§4.8](04-display-and-modeset.md)) |
| **FRU** | Field-replaceable-unit data: product, manufacturer, serial and revision strings in the expansion ROM |

---

## 1.13 Open questions and unverified items

Everything below is genuinely unsettled. None of it blocks a driver: each item says what to do
instead.

1. **How work is split between the two Tomcats.** Both exist
   ([§1.4.2](#142-tomcat--the-geometrycommand-processor)); the reference driver drains through
   `0x4010` only, and nothing it does depends on which unit runs a primitive.
2. **What the second PCI function's 8 KiB BAR decodes.** Its decode has never been enabled and no
   vendor driver binds it ([§1.2.2](#122-the-second-function)). Leave it disabled.
3. **What else the configuration-dword-`0x4c` strobe resets.** A `1 → 0` pulse clears a stalled
   DMA engine's registers and nothing more that has been observed
   ([§1.10.5](#1105-never-pci-reset-the-card)). Use it only as part of the vendor's full
   re-initialisation, which includes it.
4. **`PY_CSR` bit 2 (`GE_RST`).** Vendor-named, reads 0 at rest, asserted by no code in any vendor
   binary. Do not assert it; the full re-initialisation is the reset that is known to work.
5. **Whether the summary interrupt bits `PY_CSR` 19 and 23 are write-1-to-clear in silicon.** Both
   vendors deliberately leave them out of their acknowledgement and clear the sources underneath
   instead. Do the same ([§3.9](03-probe-init-and-safety.md)); writing them back as read has been
   inert for the reference driver's whole history.
6. **Why the display window decodes at `0xa000` and `0xb000` but not at `0x9000`, and what the
   address echo above `0xa400`/`0xb400` is.** Nothing needs either; use `0x8000`.
7. **Header words `0x32b4`/`0x32b6` (`01 00 00 f8`) and `0x32f0`–`0x32f3`.** The bus controller
   does not copy the first pair into configuration space and no binary consumes it; the second is
   read only by the RHEL3 DDX, and its PROM copy is `00 00 00 4f` ([§1.9.1](#191-the-board-configuration-header)).
8. **Whether a warm reboot resets *every* poisoned-aperture wedge.** It did the one time it was
   measured ([§1.10.7](#1107-the-breadcrumb-and-what-a-refused-probe-looks-like)). Keep the
   breadcrumb refusal regardless: if the mark survives a reboot, power-cycle.
9. **Why a stalled geometry processor makes the bridge retry rather than abort.** It is the
   mechanism that poisons the whole aperture; guarded reads detect the result without explaining
   it.
