# 16. Wildcat III notes (6110/6210) from the RHEL3 driver

The x86 RHEL3 Linux driver package for these boards contains code for **two chip generations**:
Wildcat III (6110/6210, behind the "Python2" bus controller) and Wildcat 4 (7110/7210, behind the
"Mamba" bus controller). This chapter records every place those two paths diverge, because the
Wildcat III half is the only description of the older part anywhere in this document set. It is a
**pure disassembly chapter**: no Wildcat III board was available, nothing in it was executed, and
every statement about Wildcat III behaviour is **[VENDOR]** — read out of the vendor binaries, never
observed. It depends on [chapter 2](02-register-map.md) for register offsets and names,
[chapter 3](03-probe-init-and-safety.md) for the board configuration header and the initialisation
sequence, and [chapter 4](04-display-and-modeset.md) for the video PLL.

---

## 16.1 Scope and evidence base

### 16.1.1 The artefacts

Everything below comes from four files in one vendor package (`wildcat_6210.el3.up.3-05`), whose
`README` gives the driver version as `0.0.3`, release `05`, and states the platform as "Intel
processor based system running Red Hat Linux Enterprise version 3":

| File | What it is |
|---|---|
| `wildcat_drv.o` | the XFree86 DDX, an i386 ELF relocatable, not stripped, with the compiler's `FILE` symbols intact |
| `custom_build/wildcat_driver.o` | the prebuilt half of the DRM kernel module, linked against OS glue shipped as C source in the same directory |
| `wildcat_dri.so` | the direct-rendering client GL library |
| `wcgga3.img` | one Tomcat microcode container, 155 072 bytes, installed as `/etc/X11/wcgga3.img` |

The package name is that of a Wildcat III part (`6210`), and the driver inside it serves both
generations.

### 16.1.2 What is *not* covered

* **No Wildcat III hardware.** No 6110 or 6210 board was available. No register value, timing,
  failure mode or visual result attributed to Wildcat III here has been observed on silicon.
* **The driver cannot even bind on the board this document set is written for.** The reference
  board is PCI `3d3d:07a2`, and `WCInitHW` accepts only `0x07a1` and `0x07a3`
  ([§16.3.2](#1632-wcinithw-device-id--wildcatver-subsystem-id--wildcatrev)). Every policy the RHEL3
  driver keys on generation is therefore untested on the reference host as well.
* **No Wildcat III command stream, microcode or GL behaviour** is described. The only firmware image
  in the package is generation-agnostic ([§16.8.2](#1682-one-firmware-image-and-no-generation-check)),
  and nothing in it identifies a target part.
* Where a fact could not be established from the binaries with the tools at hand, this chapter says
  so in place and repeats it in [§16.14](#1614-open-questions-and-unverified-items).

### 16.1.3 "Wildcat III" names at least two different things

The phrase is overloaded, and conflating its senses produces wrong conclusions:

| Sense | Where it comes from | Test |
|---|---|---|
| **A driver family** | the RHEL3 DDX | PCI device id `0x07a1` and subsystem id `0x1040`/`0x1041`, giving `wildcatVer = 2` and `wildcatRev` 7 or 8 |
| **A board-header generation code** | board configuration header byte `0x21`, bits `[7:3]` | value `3` vs value `4` |
| **A source-file / symbol prefix** | the vendor's own file names and symbols (`WC3PassThroughMicrocode`, `__TC3ValidateSystem`, `c3valctx.c`) | none — see below |

The third sense is **not** a generation marker. The blob named `WC3PassThroughMicrocode` is
downloaded by the *Wildcat 4* machine start as well
([§16.8.1](#1681-wc3passthroughmicrocode-is-used-by-both-generations)), and the client library installs
its `TC3`/`C3` validator family unconditionally on a driver that serves both generations
([§16.10.3](#16103-the-client-librarys-two-validator-families)). Do not read a `3` in a vendor
symbol as "Wildcat III" **[VENDOR]**.

The first two senses are also not equivalent on the reference board, which is the sharpest single
result in this chapter: its board header reports generation **3**
([§16.5.2](#1652-the-generation-nibble)) while its PCI ids belong to neither RHEL3 family.

---

## 16.2 Where the split lives in the vendor driver

### 16.2.1 Two translation units, nine symbols

`wildcat_drv.o` retains the compiler's `FILE` symbols. Two of them are generation-specific and sit
first in the object, so their address ranges are contiguous and unambiguous **[VENDOR]**:

| Translation unit | `.text` range | Contributes |
|---|---|---|
| `wc4init.c` | `0x0000`–`0x1c56` | `WCOutputICS307DataBit`, `WCProgramICS307ClockGen`, `WCGetFSCPLLValue`, `WCDetermineWildcat4Configuration`, `WCProgramWildcat4Clocks`, `WCStartMachineWildcat4`, and the data object `WCICS397OutputDivide` |
| `wc3init.c` | `0x1c58`–`0x3501` | `WCDetermineWildcat3Configuration`, `WCProgramWildcat3Clocks`, `WCStartMachineWildcat3`, `WCDownloadPassThruMicrocode`, and the data object `WC3PassThroughMicrocode` |

Sizes, from the same symbol table **[VENDOR]**:

| Symbol | `.text` offset | Bytes |
|---|---|---|
| `WCOutputICS307DataBit` | `0x0000` | 89 |
| `WCProgramICS307ClockGen` | `0x0059` | 588 |
| `WCGetFSCPLLValue` | `0x02a5` | 548 |
| `WCDetermineWildcat4Configuration` | `0x04c9` | 3258 |
| `WCProgramWildcat4Clocks` | `0x1183` | 1804 |
| `WCStartMachineWildcat4` | `0x188f` | 967 |
| `WCDetermineWildcat3Configuration` | `0x1c58` | 2842 |
| `WCProgramWildcat3Clocks` | `0x2772` | 2348 |
| `WCStartMachineWildcat3` | `0x309e` | 1017 |
| `WCDownloadPassThruMicrocode` | `0x3497` | 107 |
| `WCICS397OutputDivide` | `.data + 0x0000` | 128 |
| `WC3PassThroughMicrocode` | `.data + 0x0080` | 544 |

Note the asymmetry already visible here: the *pass-through microcode downloader* lives in the
Wildcat III unit, and there is no Wildcat 4 counterpart.

### 16.2.2 Everything else in the DDX is generation-agnostic

Two record fields carry the generation: `wildcatVer` at driver-record offset `0x598` and
`wildcatRev` at `0x56c`. Searching the whole DDX for accesses to those two displacements finds
**every** generation-dependent decision in the binary **[VENDOR]**:

| Field | Site | What it does |
|---|---|---|
| `wildcatVer` | two stores in `WCInitHW` | the only writers: `2` for device `0x07a1`, `4` for `0x07a3` |
| `wildcatVer` | `wcLeaveGraphics` | `if (wildcatVer & 6)` — true for **both** 2 and 4, so not a generation branch; it gates setting bit 15 of BAR1 `0x300c` on the way out of graphics mode |
| `wildcatVer` | `WCSetupROMBIOSDDRCalibrationData` (once), `WCSetupDDRMemoryTiming` (three times) | DDR-timing policy, [§16.9](#169-ddr-memory-timing) |
| `wildcatRev` | four stores in `WCInitHW` | the only writers: 7, 8, 10, 11 |
| `wildcatRev` | three compares in `WCInitialize` | *the* generation branch, [§16.4](#164-the-branch-predicate-and-the-initialisation-chain) |
| `wildcatRev` | one compare in each configuration decoder | each decoder refuses a revision outside its own family |

There is no other test. In particular the **runtime mode-set path does not branch on generation at
all**: `wcSetMode` selects among `GetVideoPLLValue`, `GetGenlockPLLValue`,
`CalculateICS1562PllParameters` and `CalculateGenlockICS1562PllParameters` from board flags decoded
out of the configuration header, and neither `wildcatVer` nor `wildcatRev` is read anywhere inside
it **[VENDOR]**.

---

## 16.3 Board identification

### 16.3.1 The XFree86 probe tables

`WCProbe` hands XFree86 a vendor id and two chipset tables **[VENDOR]**:

```c
xf86MatchPciInstances("wildcat", 0x3d3d, WCChipsets, WCPciChipsets, ...);
```

The tables, read out of `.data` with their relocations resolved **[VENDOR]**:

| `WCChipsets` (24 bytes) | |
|---|---|
| `{ 0x07a1, "Python2 Bus Controller" }` | |
| `{ 0x07a3, "Mamba Bus Controller" }` | |
| `{ -1, NULL }` | |

| `WCPciChipsets` (36 bytes) | |
|---|---|
| `{ 0, 0x07a1, resVgaShared }` | |
| `{ 1, 0x07a3, resVgaShared }` | |
| `{ -1, -1, NULL }` | |

So the vendor driver attaches only to 3Dlabs devices `0x07a1` and `0x07a3`. The device id names a
**bus controller**, not a graphics chip.

### 16.3.2 `WCInitHW`: device id → `wildcatVer`, subsystem id → `wildcatRev`

`WCInitHW` reads `0x7c` bytes of PCI configuration space and switches on the device id at
configuration offset `0x02`, then on the subsystem device id at offset `0x2e` **[VENDOR]**:

| Config `0x02` | `wildcatVer` | log line | Config `0x2e` | `wildcatRev` | log line |
|---|---|---|---|---|---|
| `0x07a1` | 2 | `Python version 2` | `0x1040` | 7 | `Wildcat III 6210...` |
| | | | `0x1041` | 8 | `Wildcat III 6110...` |
| `0x07a3` | 4 | `Mamba` | `0x1045` | 10 | `Wildcat 4 7210...` |
| | | | `0x1046` | 11 | `Wildcat 4 7110...` |
| anything else | — | `Unsupported bus controller (0x%x)` and return failure | anything else | — | `Unsupported adapter (0x%x)` and return failure |

Two consequences matter for anyone reading this driver against real hardware:

* `wildcatVer` is `2` for Wildcat III, not `3`. The generation number and the version field do not
  agree; only the *header* generation nibble ([§16.5.2](#1652-the-generation-nibble)) spells 3.
* Device id `0x07a2` — the reference board — matches neither arm, so this driver prints
  `Unsupported bus controller` and refuses it **[VENDOR]**. See
  [§1.2](01-hardware-overview.md) and [§1.3](01-hardware-overview.md).

### 16.3.3 What identification does *not* affect

The rest of `WCInitHW` is one code path that both device-id arms jump into, and none of it depends on
generation **[VENDOR]**:

* PCI configuration writes: dword `0x4c` ← 0; dword `0x04` ← `(v & ~0x40) | 0x17`; dword `0x0c` |= `0xff00`.
* Aperture assignment: `n = (config byte 0x5c >> 5) & 7` selects three consecutive base-address
  registers, each masked to `0xffff0000` — `BAR[n+1]` becomes the register aperture pointer source,
  `BAR[n]` and `BAR[n+2]` the two memory apertures.
* The initial mapping uses `0x10000` as the length for all three regions, calls `WCInitialize`,
  then unmaps, restores the real sizes and maps again.
* Three 256-entry 16-bit tables in the driver record (at `+0x840`, `+0xa40`, `+0xc40`) are filled
  with `(i << 2) | (i >> 6)`, and `WCInitCougar` runs.

### 16.3.4 The kernel module's own scan

`WCScanBusesForDevices` in `wildcat_driver.o` walks the PCI bus space itself and repeats the same
decode for its own purposes. It is the module's **entire** knowledge of the two generations
**[VENDOR]**:

| Vendor:device | stores to device-extension `+0x11d0` | subsystem `0x1040`/`0x1041`/`0x1045`/`0x1046` → `+0xfc4` |
|---|---|---|
| `3d3d:07a1` | `2` | `7` / `8` / — / — |
| `3d3d:07a3` | `4` | — / — / `10` / `11` |

`+0x11d0` is the AGP transfer rate ([§16.10.1](#16101-agp-2x-versus-agp-4x)). `+0xfc4` is a board
revision code with **four writes and zero reads** in the whole module — nothing consumes it
**[VENDOR]**.

The OS glue that ships as source has no PCI table of its own:
`custom_build/wc_device.c`'s `WCPciVendorDeviceStatusCommandRead` is a thin wrapper around
`pci_read_config_word(PCI_VENDOR_ID)` and `pci_read_config_word(PCI_DEVICE_ID)`, and no source file
in `custom_build/` mentions `0x3d3d`, `0x07a1` or `0x07a3` **[VENDOR]**. The generation decision
lives entirely inside the prebuilt object.

---

## 16.4 The branch predicate and the initialisation chain

`WCInitialize` is the whole of the split, three lines of it. It branches on **`wildcatRev`**, not on
the device id, and the predicate is `wildcatRev <= 8` (the compiled form is `cmp $0x8, rev; ja`)
**[VENDOR]**:

```c
/* WCDetermineWildcat3Configuration / WCProgramWildcat3Clocks / WCStartMachineWildcat3
   are taken when wildcatRev <= 8, i.e. for revisions 7 and 8. */

dwDirectBurstSize = 0x400000 << (PY_SDRAMCSR >> 29);      /* both generations */
ErrorF("DirectBurst size: 0x%lx", dwDirectBurstSize);

if (!(rev <= 8 ? WCDetermineWildcat3Configuration(p)
               : WCDetermineWildcat4Configuration(p)))
        return 0;

for (n = 0; ; n++) {                                       /* up to 100 attempts */
        ok = (rev <= 8 ? WCProgramWildcat3Clocks(p) : WCProgramWildcat4Clocks(p));
        if (ok || n > 99)
                break;
}
if (!ok)
        return 0;

return (rev <= 8 ? WCStartMachineWildcat3(p) : WCStartMachineWildcat4(p)) ? 1 : 0;
```

Points a porter should take from this:

* **Clock programming is retried up to 100 times; machine start is not retried at all.** A clock
  failure is treated as transient, a machine-start failure as fatal.
* The DirectBurst aperture size is derived *before* the branch and identically for both generations,
  from the top three bits of `PY_SDRAMCSR` (BAR1 `0x3008`). See
  [§3.5](03-probe-init-and-safety.md).
* Because `wildcatRev` only ever holds 7, 8, 10 or 11, and each decoder additionally rejects a
  revision outside its own pair, the branch is equivalent to "Python2 board → Wildcat III path,
  Mamba board → Wildcat 4 path".

---

## 16.5 The configuration decoders

### 16.5.1 The header block: 80 bytes versus 84

Both decoders start by copying the board configuration header out of `PY_CONFIG_HEADER_REGION`
(word `0xca8`, BAR1 byte `0x32a0`) into a stack buffer, and they copy **different lengths**
**[VENDOR]**:

| Decoder | `memcpy` length | Header bytes available |
|---|---|---|
| `WCDetermineWildcat3Configuration` | `0x50` | `0x00`–`0x4f` |
| `WCDetermineWildcat4Configuration` | `0x54` | `0x00`–`0x53` |

Eighty bytes is also what the Solaris driver copies; the four extra bytes exist only for the
Wildcat 4 path. The header itself is described byte by byte in
[§3.4](03-probe-init-and-safety.md) and [§2.5](02-register-map.md); this chapter adds only the
generation-dependent part.

### 16.5.2 The generation nibble

Header byte `0x21`, bits `[7:3]`, is a generation code. Each decoder stores it into the driver
record at `+0x594` and then **refuses the board unless it matches its own generation**
**[VENDOR]**:

```c
/* WCDetermineWildcat3Configuration */
p->generation = header[0x21] >> 3;
if (p->generation != 3)
        return 0;

/* WCDetermineWildcat4Configuration */
p->generation = header[0x21] >> 3;
if (p->generation != 4)
        return 0;
```

On the reference board that byte is BAR1 `0x32c1`, and it reads **`0x1b`**, so the field is `3`
**[HW]** — the *Wildcat III* value, on a board the vendor DDX would only ever reach through its
Wildcat 4 branch if the PCI ids allowed it (they do not). Two independent corroborations of the same
reading appear later: the board's `PY_TBUSCTL` value matches the Wildcat III composition formula and
not the Wildcat 4 one ([§16.6.6](#1666-py_tbusctl-two-field-layouts)), and the Cougar word the
Wildcat III decoder hard-codes is exactly the value the board carries
([§16.5.5](#1655-constants-that-differ)).

Whatever this nibble encodes, it is **not** the same axis as the RHEL3 driver's Python2/Mamba split
**[INFERRED]**.

### 16.5.3 What is decoded identically

The two decoders read the header almost identically. Comparing every stack read against the copy
base, the **Wildcat III decoder reads a strict subset** of the bytes the Wildcat 4 decoder reads,
and the difference is exactly eight bytes **[VENDOR]**:

| Header byte | BAR1 | Read by | Feeds |
|---|---|---|---|
| `0x05` | `0x32a5` | Wildcat 4 only | the ICS307 channel-A target frequency (`MHz << 16`) |
| `0x2c` | `0x32cc` | Wildcat 4 only | the packed word written to PY word `0xc0c` (BAR1 `0x3030`) |
| `0x34`,`0x35`,`0x36` | `0x32d4`–`0x32d6` | Wildcat 4 only | the value written to Cougar word `0x2060` (BAR1 `0x8180`) |
| `0x50`,`0x51`,`0x52` | `0x32f0`–`0x32f2` | Wildcat 4 only | the packed word written to PY word `0xc0a` (BAR1 `0x3028`) |

Every other header byte either decoder touches — `0x04`, `0x06`, `0x07`, `0x10`–`0x13`, `0x18`–`0x1b`,
`0x20`–`0x2b`, `0x2d`–`0x33`, `0x37`–`0x4f` — is touched by both.

At record level the same picture holds: **79 record fields are written by both decoders**, ten only
by the Wildcat III decoder and fourteen only by the Wildcat 4 decoder **[VENDOR]**. The shared
opening block is byte-for-byte the same logic:

```c
n = header[0x04] & 0x0f;          /* rasterizer (Cougar) count */
p->numCougars = p->numTomcats = p->numCBuses = n;
p->tomcatsPerCBus = 1;
p->framebufferBytes = header[0x30] << 24;
/* ... clamp the global head count against n, then derive the per-head flag ... */
```

and so are the fixed geometry constants both write: the FSC PLL type `3`, framebuffer tile height
`0x20`, tile size `0x4000` bytes, FSC VCO window 400–800 MHz, and the five behaviour flags at record
offsets `0x545`–`0x548` and `0x549`.

### 16.5.4 Record fields written by only one decoder

**[VENDOR]**, offsets are into the DDX's per-screen record:

| Offset | Written by | Role, from its consumer |
|---|---|---|
| `0x54a` | Wildcat III | set to 1; **no reader in the DDX** |
| `0x604` | Wildcat III | `header[0x22] & 0x3f` → `PY_TBUSCTL[21:16]` |
| `0x608` | Wildcat III | `(header[0x20] >> 4) & 7` → `PY_TBUSCTL[26:24]` |
| `0x60c` | Wildcat III | `header[0x20] & 0x0f` → `PY_TBUSCTL[31:28]` |
| `0x610`,`0x614`,`0x618` | Wildcat III | constants `0x15`, `2`, `2` — the pre-clock `PY_TBUSCTL` triple |
| `0x61c` | Wildcat III | `header[0x2d] & 0x3f` → `PY_DCSR[13:8]` |
| `0x67b` | Wildcat III | `header[0x1a] bit 6` → gates BAR1 `0x31d0` bit 0 |
| `0x67c` | Wildcat III | `header[0x1b] bit 0` → gates BAR1 `0x3184` bit 3 |
| `0x558` | Wildcat 4 | set to 1 conditionally on `header[0x1b] bit 5` **and then again unconditionally** — see below |
| `0x55c` | Wildcat 4 | set to 1; **no reader in the DDX** |
| `0x5b0` | Wildcat 4 | `header[0x05] << 16` — the ICS307 channel-A target |
| `0x620` | Wildcat 4 | `((header[0x24] >> 4) & 3) << 8 \| header[0x22]` → `PY_TBUSCTL[21:12]` |
| `0x624` | Wildcat 4 | `(header[0x20] >> 4) & 7` → `PY_TBUSCTL[10:8]` **and** `[26:24]` |
| `0x628` | Wildcat 4 | `header[0x20] & 0x0f` → `PY_TBUSCTL[31:28]` |
| `0x62c`,`0x630`,`0x634` | Wildcat 4 | constants `0x1bc`, `1`, `2` — the pre-clock `PY_TBUSCTL` triple |
| `0x638` | Wildcat 4 | packed from `header[0x2b][7:4]`, `header[0x2c]`, `header[0x2d]` → BAR1 `0x3030` |
| `0x63c` | Wildcat 4 | packed from `header[0x50]`–`header[0x52]` → BAR1 `0x3028` |
| `0x674` | Wildcat 4 | `0x32` — the DirectBurst DDR eye-window percentage |
| `0x67e`,`0x67f` | Wildcat 4 | `header[0x1b]` bits 3 and 4; **no reader anywhere in the DDX** |

The double store to `+0x558` deserves a note. The Wildcat 4 decoder contains

```
845:  movzbl -0x5d(%ebp),%eax     ; header[0x1b]
849:  and    $0x20,%al
84d:  je     859
84f:  movl   $0x1,0x558(%esi)
859:  movl   $0x1,0x558(%esi)     ; ... and again, unconditionally
```

and it is the field's **only writer in the binary**, so the field is `1` after any successful
Wildcat 4 configuration decode regardless of the strap. On the Wildcat III path nothing writes it at
all, so it stays `0`. This matters in [§16.9](#169-ddr-memory-timing) **[VENDOR]**.

### 16.5.5 Constants that differ

Among the 79 fields both decoders write, four receive different values **[VENDOR]**:

| Record offset | Wildcat III | Wildcat 4 |
|---|---|---|
| `0x51d` | set to 1 when `header[0x1a] bit 1` is set, otherwise left zero | forced to `0`; `header[0x1a] bit 1` is never read |
| `0x549` | `(PY_DCSR & 0x00010000) == 0` — computed from a live register read | constant `1` |
| `0x554` (FSC reference clock) | `70 000 000`, or `67 500 000` when `header[0x1a] bit 4` is set | constant `70 000 000` |
| `0x664` (→ Cougar word `0x2060`, BAR1 `0x8180`) | constant `0x040e0002` | composed from `header[0x34]`–`header[0x36]` |

Two of these are worth pausing on.

**The FSC reference.** The Wildcat 4 decoder cannot select the 67.5 MHz variant — the value is a
literal. The reference board's `header[0x1a]` is BAR1 `0x32ba` and reads `0xbc`, i.e. bit 4 **set**
**[HW]**, and the video-PLL formula this document set validates on that board uses a 67.5 MHz
reference ([§2.8.2](02-register-map.md), [§4.6](04-display-and-modeset.md)). The strap that selects
it is read only by the *Wildcat III* decoder.

**Cougar word `0x2060`.** The Wildcat III decoder hard-codes `0x040e0002`. That is exactly the value
BAR1 `0x8180` holds on the reference board with no driver loaded **[HW]**
([§3.4.3](03-probe-init-and-safety.md)). The Wildcat 4 decoder computes the same register from three
header bytes instead.

The two decoders also differ in the DDR eye-window percentages they install: both set the
framebuffer window to `0x1e` and the texture window to `0x21`, but only the Wildcat 4 decoder sets
the **DirectBurst** window (`0x32`). Its consumer, `WCProcessDBMemoryDDRTestResults`, would read a
zero on the Wildcat III path **[VENDOR]**.

### 16.5.6 Dead outputs, and two unreachable board names

Both decoders format three strings into the record and none of them is ever read by the DDX
**[VENDOR]**:

| Field | Wildcat III | Wildcat 4 |
|---|---|---|
| chip name (`+0x294`) | `"Wildcat III 6210"` (rev 7) or `"Wildcat III 6110"` (rev 8) | `"Wildcat4 7210"` (rev 10) or `"Wildcat4 7110"` (rev 11) |
| board revision (`+0x394`) | `"54-00"` | `"54-00"` |
| version (`+0x399`) | four BCD digits from `header[0x10]`/`header[0x11]` | the same |

The revision check that guards these is real, though: a decoder reached with a `wildcatRev` outside
its own pair falls through to the failure return **[VENDOR]**.

Each decoder also formats a **board code name** into a stack buffer, guarded by record field
`+0x578`:

```c
/* WCDetermineWildcat3Configuration */
if (p->field_0x578 == 7 || p->field_0x578 == 8)
        xf86sprintf(scratch, "%s", "Jaguar");

/* WCDetermineWildcat4Configuration: the same shape, with a one-character constant */
```

`+0x578` has **two reads and no writer anywhere in the DDX**, and the record is allocated zeroed
(`XNFcalloc(0xf3c)`), so neither arm is ever taken **[VENDOR]**. `"Jaguar"` is the only Wildcat III
board code name present in any of the three vendor binaries. The buffer is never read either way.

---

## 16.6 Clock programming

### 16.6.1 Two clock generators — a driver policy, not a silicon fact

In the RHEL3 driver the association is rigid and one-to-one **[VENDOR]**:

| | Core-clock generator | Programmed by | Called only from |
|---|---|---|---|
| Wildcat III | ICS9161-class PLL | `WCSetupWildcatPLL` → `WCSCCalculateICS9161PllParameters` | `WCProgramWildcat3Clocks` |
| Wildcat 4 | ICS307 serial clock generator | `WCProgramICS307ClockGen` → `WCOutputICS307DataBit` | `WCProgramWildcat4Clocks` |

Neither routine has any other caller in the binary.

That rigidity is a property of *this* driver, not of the parts. The Solaris driver for the reference
board contains both an ICS9161 path and an ICS307 path with **no Wildcat III/Wildcat 4 distinction
anywhere**, selects between them from a board-header strap, and on the reference board takes the
**ICS9161** path ([§2.4.4](02-register-map.md), [§2.5](02-register-map.md)) **[VENDOR]**. So the
clock generator is a board-level choice; the RHEL3 driver just happens to serve a set of boards
where the choice and the generation coincide. Do not port "ICS9161 means Wildcat III" as a hardware
rule.

Neither generator programs a **pixel** clock. Both drive core/engine clocks only; the per-head video
clock is the on-chip FSC PLL in both cases
([§16.6.4](#1664-the-video-pll-two-solvers-one-encoder)).

### 16.6.2 Wildcat III: the ICS9161 path

**The solver.** `WCSCCalculateICS9161PllParameters(target, &fb, &ref, &post, &dbl, &vco, maxDbl)`
searches, in 16.16 fixed point **[VENDOR]**:

| Property | Value |
|---|---|
| reference | `0x000e5174` = 14.31818 MHz |
| VCO | `ref × doubler × (fb + 3) / (ref_div + 2)` |
| VCO window | accepted when `vco - 0x280000 <= 0x500000`, i.e. 40.0 – 120.0 MHz inclusive |
| output | `vco / post_divider` |
| tolerance | relative error `<= 0x106/65536`, about 0.40 % |
| loop order | doubler (outermost, `2,4,8,…` up to `maxDbl`) → post divider (`1,2,4,…,128`) → feedback (`1..127`) → reference divider (`1..127`, innermost) |
| tie-break | the first solution is taken; a later one replaces it only if its VCO is **strictly greater** |
| return | non-zero if at least one solution was found |

`maxDbl` is chosen by the caller: `4` for channel 1, `2` for channel 2 **[VENDOR]**.

**The word.** `WCSetupWildcatPLL(target, pRegisters, channel, &outDoubler)` packs the solution into
24 bits **[VENDOR]**:

| Bits | Field |
|---|---|
| `[6:0]` | reference divider |
| `[9:7]` | post-divider code: `0..7` for divisors `1,2,4,8,16,32,64,128` |
| `[16:10]` | feedback divider |
| `[23:17]` | zero for channel 1 |
| `+0x600000` | bits 21 and 22, OR'd in when `channel == 2` |

**The transfer.** Three byte-wide registers plus a strobe, each byte read back and compared
**[VENDOR]**:

```c
regs[0x31a4] = word        & 0xff;   if (regs[0x31a4] != that) fail;   /* word 0xc69 */
regs[0x31a8] = (word >> 8) & 0xff;   if (regs[0x31a8] != that) fail;   /* word 0xc6a */
regs[0x31ac] = (word >>16) & 0xff;   if (regs[0x31ac] != that) fail;   /* word 0xc6b */
regs[0x3190] = 1;                                                      /* word 0xc64 */
while (regs[0x3190] & 1)   ;         /* unbounded */
if (regs[0x3190] & 2)      fail;
WCWaitXMsec(10);
```

**A third, fixed word.** After each channel-1/channel-2 pair, `WCProgramWildcat3Clocks` pushes one
more 24-bit word through the same three registers and strobe **[VENDOR]**:

```c
uint third = 0x00c90000;
if (channel1_doubler == 4)
        third = 0x00c91000;
```

**Three defects, faithfully transcribed** — do not "fix" them when reading, but do not copy them
either **[VENDOR]**:

1. The wait on `0x3190` bit 0 is an **unbounded** spin. A part that never clears the bit hangs the
   X server.
2. On solver failure the packed word is left at `0`, and the function then writes those three zero
   bytes and strobes anyway before returning failure.
3. `*outDoubler` is stored **before** the success test, so on failure the caller reads an
   uninitialised local — and that value is what selects the third word above.

### 16.6.3 Wildcat 4: the ICS307 path

**The solver**, inside `WCProgramICS307ClockGen(p, target, pRegisters, dataMask, clockMask)`
**[VENDOR]**:

| Property | Value |
|---|---|
| reference | `0x00230000` = 35.0 MHz |
| VCO | `2 × 35 MHz × (fb + 8) / (ref_div + 2)` |
| VCO window | accepted when `vco - 0x370000 <= 0x1590000`, i.e. 55.0 – 400.0 MHz inclusive |
| phase-detector floor | `35 MHz / (ref_div + 2)` must exceed `0x3332/65536` ≈ 0.2 MHz |
| output | `vco / divisor`, divisor from the table below |
| tolerance | relative error `<= 0x106/65536`, the same as the ICS9161 solver |
| loop order | feedback (`4..0x1ff`) → reference divider (`1..0x7f`) → divider index (`0..7`) |
| tie-break | prefer the **smaller** reference divider; among equal reference dividers prefer the **larger** VCO |

The output-divider table is the data object `WCICS397OutputDivide` (the vendor's own spelling), eight
rows of four 32-bit words `{bit2, bit1, bit0, divisor}` **[VENDOR]**:

| bit2 | bit1 | bit0 | divisor |
|---|---|---|---|
| 0 | 0 | 1 | 2 |
| 1 | 1 | 0 | 3 |
| 0 | 1 | 1 | 4 |
| 1 | 0 | 0 | 5 |
| 1 | 1 | 1 | 6 |
| 1 | 0 | 1 | 7 |
| 0 | 1 | 0 | 8 |
| 0 | 0 | 0 | 10 |

**The word**, 24 bits, shifted out MSB first **[VENDOR]**:

| Bits | Field |
|---|---|
| `[6:0]` | reference divider |
| `[15:7]` | feedback divider (9 bits) |
| `[16]` | divider table column `bit0` |
| `[17]` | divider table column `bit1` |
| `[18]` | divider table column `bit2` |
| `[21:20]` | `0b11`, always |
| `[23:22]` | zero |

**The transfer** is bit-banged through BAR1 `0x31e8` (word `0xc7a`), the port described in
[§2.4.4](02-register-map.md) **[VENDOR]**:

```c
regs[0x31e8] = 0x2a;                     /* idle */
base = ~dataMask & 0x2a;                 /* clear this channel's bit out of the idle value */
regs[0x31e8] = base;
for (i = 0; i < 24; i++) {               /* MSB first */
        bit = (word >> 23) & 1;
        /* WCOutputICS307DataBit: */
        regs[0x31e8] = base | bit;             VideoPortStallExecution(10);
        regs[0x31e8] = base | bit | clockMask; VideoPortStallExecution(10);
        regs[0x31e8] = base | bit;             VideoPortStallExecution(10);
        word <<= 1;
}
regs[0x31e8] = 0x2a;                     /* idle, latches */
```

Three channels, with the masks `WCProgramWildcat4Clocks` passes **[VENDOR]**:

| Channel | `dataMask` | `clockMask` | Programmed with |
|---|---|---|---|
| A | `0x20` | `0x40` | the header-`0x05` frequency (record `+0x5b0`) |
| B | `0x08` | `0x10` | 35.0 MHz first, later the header-`0x06` frequency (record `+0x5b4`) |
| C | `0x02` | `0x04` | 35.0 MHz first, later the header-`0x12` or header-`0x48` frequency |

Note what the code actually varies: the **data value it ORs in is bit 0**, while `dataMask` only
selects which of bits 1, 3 and 5 is cleared out of the idle value `0x2a`. Whether bit 0 is a shared
serial-data line and bits 1/3/5 are per-channel selects, or whether this is a vendor bug, cannot be
decided from the binary — see [§16.14](#1614-open-questions-and-unverified-items).

### 16.6.4 The video PLL: two solvers, one encoder

The per-head pixel clock is the on-chip FSC PLL on **both** generations, and both paths end in the
same encoder `WCGetFSCPllRegisterValue` and index the same shared table `CGP1P2Combinations`. What
differs is the search in front of it **[VENDOR]**:

| | Wildcat III | Wildcat 4 |
|---|---|---|
| Solver | `GetVideoPLLValue` | `WCGetFSCPLLValue` |
| Called from | `WCDetermineWildcat3Configuration` (three sites) **and `wcSetMode`** | `WCDetermineWildcat4Configuration` only |
| Loop state | four file-static objects in `.bss` (`tol.1`, `n.2`, `m.3`, `p1p2Index.4`), reinitialised only when the reset argument is true — a **resumable** search | entirely on the stack |
| Multiplier sweep start | `M = 0x48` | `M = 200` for FSC PLL type 3 |
| VCO floor | hard-coded staircase by multiplier range (400 MHz below `M = 35`, 604 MHz for `35 <= M <= 50`, 700 MHz above) with a fixed 800 MHz ceiling | read from the record's VCO min/max fields |

Both decoders write 400 and 800 into those VCO fields, so the Wildcat III solver ignores the window
it was handed **[VENDOR]**. The encoding itself is in [§2.8.2](02-register-map.md) and the solver
semantics in [§4.6](04-display-and-modeset.md).

The runtime path uses `GetVideoPLLValue` for **both** generations: `wcSetMode` calls it (and
`GetGenlockPLLValue`, `CalculateICS1562PllParameters`, `CalculateGenlockICS1562PllParameters`) with
no reference to `wildcatVer` or `wildcatRev` **[VENDOR]**. `WCGetFSCPLLValue` is a
configuration-time-only routine.

### 16.6.5 The two sequences, side by side

Both routines have the same skeleton: quiesce, program the pre-clock T-bus values, bring the memory
CSR up, program the clock generator, release isolation, start the rasterizer routing, load the
memory-control words, then program the clock generator again with the *runtime* values. The
divergences are listed in bold **[VENDOR]**.

| # | `WCProgramWildcat3Clocks` | `WCProgramWildcat4Clocks` |
|---|---|---|
| 1 | `0x3184 \|= 3`, then `&= ~1` | identical |
| 2 | PCI config dword `0x4c` ← `1` | identical |
| 3 | **`0x3004 \|= 0x8000`** | **`0x3030 \|= 0xc00000`** |
| 4 | `0x3020 \|= 0xc00000` | `0x3020 \|= 0xc00000`, **then a 5 µs stall** |
| 5 | **`if (rec[0x67b]) 0x31d0 &= ~1`** | — |
| 6 | **`if (rec[0x67c]) 0x3184 \|= 8`** | **`0x3184 \|= 8` unconditionally** |
| 7 | `0x3184 \|= 4` | identical |
| 8 | **`0x3004 = (0x3004 & ~0x3f00) \| (rec[0x61c] << 8)`** | **ICS307 channel A ← `rec[0x5b0]`** |
| 9 | `if (strap) { 0x3198 = 2; 1 ms; 0x3198 = 3; }` | PCI config `0x4c` ← `0`; **`0x3030 = rec[0x638] \| 0xc00000`**; then the same `0x3198` pulse |
| 10 | **`0x3004 &= ~0x8000`; 1 ms; PCI config `0x4c` ← `0`** | **`0x3030 &= ~0x800000`; 1 ms; `0x3030 &= ~0x400000`** |
| 11 | `0x3004 \|= 0x80000` | `0x3004 \|= 0x80000`, **then `0x3028 = rec[0x63c]`** |
| 12 | the `PY_SDRAMCSR` programme (below) | identical |
| 13 | **ICS9161 channel 1 ← 35.0 MHz, channel 2 ← 35.0 MHz, then the fixed third word** | **ICS307 channel B ← 35.0 MHz, channel C ← 35.0 MHz** |
| 14 | 1 ms | 1 ms |
| 15 | **`0x3020 = (0x3020 & 0x08c0ffff) \| init0<<16 \| init1<<24 \| init2<<28`, with `0x15,2,2`** | **`0x3020 = (0x3020 & 0x08c008ff) \| init1<<8 \| init0<<12 \| init1<<24 \| init2<<28`, with `0x1bc,1,2`** |
| 16 | `0x3020 &= ~0x800000`; 1 ms; `0x3020 &= ~0x400000` | identical |
| 17 | `0x3184 &= ~2`; wait 100 ms | identical |
| 18 | shared video-PLL bank block: `0x44b0 = rec[0x5f8]`; `0x44c0 = 0x1000`; 10 µs; `0x44c0 = 0` | identical |
| 19 | `0x31a0 = 0`; wait 10 ms | identical |
| 20 | `CG_GSR (0x8040) = 0x010f01ff`; per-Cougar `CG_GCFG (0x8058)` loop through `CGConfigXlate`; restore routing | identical |
| 21 | `0x6050`, `0x40a0`, `0x44a0`, `0x6080`, `0x4090`, `0x4490` ← header-derived words | identical |
| 22 | `0x60c0 = 0x111`; 10 µs; `0x60c0 = 0`; wait 10 ms | identical |
| 23 | `0x3020 \|= 0xc00000`; `0x3184 \|= 1` | identical |
| 24 | **`0x3020 = (0x3020 & 0x08c0ffff) \| real0<<16 \| real1<<24 \| real2<<28`** | **`0x3020 = (0x3020 & 0x08c008ff) \| real1<<8 \| real0<<12 \| real1<<24 \| real2<<28`** |
| 25 | **ICS9161 channel 1 ← `rec[0x5b4]`, channel 2 ← 35.0 MHz, third word** | **ICS307 channel B ← `rec[0x5b4]`** |
| 26 | **`if (rec[0x67b]) 0x31d0 \|= 1`** | — |
| 27 | `0x3020 &= ~0x800000`; 1 ms; `0x3020 &= ~0x400000` | identical |
| 28 | `0x3184 &= ~1`; wait 11 ms | identical |
| 29 | **ICS9161 channel 1 ← `rec[0x5b4]`, channel 2 ← `rec[0x5bc]` or `rec[0x5c0]`, third word** | **ICS307 channel C ← `rec[0x5bc]` or `rec[0x5c0]`** |
| 30 | shared video-PLL bank block again, preceded by `0x80f4 = 0` | identical |
| 31 | wait 100 ms; return success | identical |
| — | failure epilogue: `0x31a0 = 0x80`; wait 10 ms; return failure | identical |

The `PY_SDRAMCSR` programme at step 12 is the same in both, and its poll is unusual enough to write
out literally **[VENDOR]**:

```c
static bool sdram_step(u32 *regs, u32 value)
{
        regs[0x3008 / 4] = value;
        for (i = 0; i <= 7; i++) {
                WCWaitXMsec(1);
                if (!(regs[0x3008 / 4] & 0x02000000))
                        return false;               /* jumps to the failure epilogue */
                regs[0x3008 / 4] = 0x02000000;      /* write-1-to-clear */
        }
        return true;
}
/* order: word0, word1, word2, word0, word3 -- the poll runs after word0 (twice) and word3 */
```

Bit 25 must read **set** on all eight passes; a clear bit aborts the whole routine. Nothing in the
binary explains the semantics of that bit.

The ICS9161's "channel 1 / channel 2" and the ICS307's "channel B / channel C" occupy the same
positions in the two sequences and receive the same frequencies, so they are the same two clocks by
role **[INFERRED]**. ICS307 **channel A** has no Wildcat III counterpart at all: the Wildcat III
sequence programs 35.0 MHz onto both its channels in that slot instead.

The two record fields holding 35.0 MHz (`+0x5b8` and `+0x5c4`) are written with the literal
`0x00230000` by **both** decoders — the same constant the ICS307 solver uses as its reference
**[VENDOR]**.

### 16.6.6 `PY_TBUSCTL`: two field layouts

`PY_TBUSCTL` is word `0xc08`, BAR1 `0x3020`. The two generations compose it differently, and this is
the cleanest place to see that the reference board is not a Wildcat 4 board in this driver's sense
**[VENDOR]**:

| Field | Wildcat III source | Wildcat III destination bits | Wildcat 4 source | Wildcat 4 destination bits |
|---|---|---|---|---|
| A | `header[0x22] & 0x3f` | `[21:16]` | `((header[0x24] >> 4) & 3) << 8 \| header[0x22]` | `[21:12]` |
| B | `(header[0x20] >> 4) & 7` | `[26:24]` | `(header[0x20] >> 4) & 7` | `[10:8]` **and** `[26:24]` |
| C | `header[0x20] & 0x0f` | `[31:28]` | `header[0x20] & 0x0f` | `[31:28]` |
| preserved | `value & 0x08c0ffff` | | `value & 0x08c008ff` | |

Apply both formulas to the reference board's header — `header[0x20]` = BAR1 `0x32c0` = `0x42`,
`header[0x22]` = `0x32c2` = `0x15`, `header[0x24]` = `0x32c4` = `0x05` **[HW]**:

| Formula | Composed value |
|---|---|
| Wildcat III | `0x15 << 16 \| 4 << 24 \| 2 << 28` = **`0x24150000`** |
| Wildcat 4 | `4 << 8 \| 0x15 << 12 \| 4 << 24 \| 2 << 28` = `0x24015400` |

The board reads `0x24150000` at BAR1 `0x3020` with no driver loaded **[HW]**
([§3.4.3](03-probe-init-and-safety.md)). The **Wildcat III** composition is the one the firmware
used. This is a third independent agreement with the header's generation nibble
([§16.5.2](#1652-the-generation-nibble)) and with the hard-coded Cougar `0x2060` value
([§16.5.5](#1655-constants-that-differ)).

### 16.6.7 Registers only one generation touches

**[VENDOR]**, and none of these has a name in the driver's own register dump, so they stay numeric:

| BAR1 | Word | Touched by | Use |
|---|---|---|---|
| `0x3190` | `0xc64` | Wildcat III only | ICS9161 strobe and status: write `1`, spin on bit 0, error on bit 1 |
| `0x31a4`,`0x31a8`,`0x31ac` | `0xc69`–`0xc6b` | Wildcat III only | ICS9161 data bytes, read back after each write |
| `0x31d0` | `0xc74` | Wildcat III only | bit 0 cleared early and set again late, gated by `header[0x1a] bit 6` |
| `0x3028` | `0xc0a` | Wildcat 4 only | loaded once with a word packed from `header[0x50]`–`header[0x52]` |
| `0x3030` | `0xc0c` | Wildcat 4 only | loaded with `0xc00000` then with `header[0x2b]`/`[0x2c]`/`[0x2d]`, then its bits 23 and 22 cleared in that order |
| `0x31e8` | `0xc7a` | Wildcat 4 only | ICS307 serial port |

`0x3030`'s packed word uses a field layout that mirrors `PY_TBUSCTL`'s — bits `[10:8]` from
`header[0x2d][7:5]`, `[21:12]` from `header[0x2c]` plus `header[0x2d][1:0]`, `[26:24]` from
`header[0x2d][4:2]`, `[31:28]` from `header[0x2b][7:4]` — which suggests a second T-bus-like control
block, but nothing in the binary names it **[INFERRED]**.

The Solaris driver *does* have a producer for `0x3028` in its shutdown path and none for the packed
form; see [§2.3](02-register-map.md) and [§3.12](03-probe-init-and-safety.md).

---

## 16.7 Machine start: one differing statement

`WCStartMachineWildcat3` and `WCStartMachineWildcat4` differ in **exactly one instruction sequence**.
Normalising both disassemblies for register allocation and for three extra `printDebug` calls (which
are 5-byte empty stubs, see [§16.12](#1612-what-is-identical)), the entire diff is **[VENDOR]**:

```
Wildcat 4:      PY_DCSR |= 0x10000000;                          /* set bit 28 */
Wildcat III:    PY_DCSR  = (PY_DCSR & 0xdfffffff) | 0x10010000;  /* clear 29, set 28 and 16 */
```

`PY_DCSR` is word `0xc01`, BAR1 `0x3004`. Neither bit 29 nor bit 16 is named by any vendor register
dump; what they do is **unknown**.

Everything else in the two functions is the same code. The shared sequence, in order **[VENDOR]**:

| Step | Write |
|---|---|
| 1 | `PY_CSR` (`0x3000`) ← `0x88000000` — `IE_TOMCAT \| IE_COUGAR` ([§2.6](02-register-map.md)) |
| 2 | `PY_DHWM` (`0x3068`) ← `0x00200020`; `PY_DTWM` (`0x306c`) ← `0x00200020` |
| 3 | `PY_FBPCTL` (`0x3010`) ← `0x40` |
| 4 | **the one differing `PY_DCSR` statement** |
| 5 | `PY_PUTPTR` (`0x302c`) ← `0x6000`; `PY_GETPTR` (`0x301c`) ← `0x8000` |
| 6 | `0x31bc` (word `0xc6f`) ← `0x40` |
| 7 | one Tomcat: `0x4040` ← `0x05020802`; otherwise `0x6040` ← `(nTomcats-1) \| (nCBuses-1)<<4 \| 0x05020800` |
| 8 | two nested counted loops over CBuses and Tomcats-per-CBus whose body only reads `0x1004 + (tc<<6) + (cbus<<8)` and discards it |
| 9 | `0x6010` ← `1` (start all Tomcats through the broadcast alias) |
| 10 | per Tomcat, poll `0x1004 + (tc<<6) + (cbus<<8)` bit 2 with up to 1 000 000 one-microsecond stalls |
| 11 | per Cougar `c`: install routing `0x010f0000 \| (0x101 << c)`, then write `CG_GCFG` (`0x8058`) as five nibbles — `[3:0]` = `CGConfigXlate[nCougars]`, `[7:4]` = `CGConfigXlate[cougarsPerHead]`, `[11:8]` = `c % cougarsPerHead`, `[15:12]` = the previous Cougar index (`nCougars-1` when `c == 0`), `[19:16]` = `c`; finally restore routing `0x010f01ff` |
| 12 | `CG_CSR` (`0x8044`) ← `0x00100001`, then per Cougar poll `CG_CSR` bit 2 with the same 1 000 000-iteration budget |
| 13 | `CG_RFRSHCTRL` (`0x80e8`), word `0x2060` (`0x8180`), `CG_FRMBUFMEMCTRL` (`0x80d8`), word `0x2058` (`0x8160`), `CG_TXTMEMCTRL` (`0x8098`) ← the header-derived values |
| 14 | `0x31c8` (word `0xc72`) ← `1` when there is more than one Cougar per head, else `0` |
| 15 | `CG_VIDCLKCTRL` (`0x80f4`) ← `0x01000000` when the shared-video-PLL strap and the head flag are both set, else `0x01000002` |
| 16 | `WCDownloadPassThruMicrocode()`, then `WCSetupDDRMemoryTiming()` |
| — | failure epilogue, both: `0x31a0` ← `0x80`; wait 10 ms; return failure |

Three of the registers in step 13 are marked **never write** for an inheriting driver in
[§2.8.4](02-register-map.md); this table records what the vendor's cold start does, not what a
driver on an already-initialised board should do. See [§3.7](03-probe-init-and-safety.md).

`CGConfigXlate` is a shared nine-entry table `{0,0,1,0,2,0,0,0,3}` indexed by rasterizer count and
by a per-head subsystem field; both generations' clock and machine-start code use it **[VENDOR]**.

---

## 16.8 The pass-through microcode and the geometry firmware

### 16.8.1 `WC3PassThroughMicrocode` is used by both generations

The blob lives in `wc3init.c`, and so does its downloader, but **both** machine-start functions call
it **[VENDOR]**:

```c
/* WCDownloadPassThruMicrocode, called from WCStartMachineWildcat3 AND
   WCStartMachineWildcat4 */
struct { u32 flags; const void *host; u32 bytes; /* ... */ u32 handle; } cb;
u32  immediate = 0xa0001011;
u32  done      = 0;

cb.flags  = 0x28;
cb.host   = WC3PassThroughMicrocode;
cb.bytes  = 0x220;                       /* 544 bytes */
cb.handle = 0;
WCDmaTransfer(p, &cb);                   /* one immediate word, one buffer */
return done != 0;
```

544 bytes is 17 records of 32 bytes, the Tomcat instruction width, and `0xa0001011` is the
control-store upload frame for exactly that: count `0x11`, line 1
([§7.4](07-tomcat-microcode.md), [§7.6](07-tomcat-microcode.md)). The blob is little-endian in the
object file, as an x86 driver's data would be; a big-endian host must swab it.

The important point for this chapter is the negative one: **the name is not evidence.** A Wildcat 4
board running the RHEL3 driver executes a blob called `WC3PassThroughMicrocode`.

### 16.8.2 One firmware image, and no generation check

The kernel module loads exactly one geometry firmware file, `/etc/X11/wcgga3.img`, through
`TCLoadCode`. The routine reads a 16-byte header, rejects the file if the byte at header offset
`0x0d` exceeds 3, allocates 20 bytes per segment from the byte at header offset `0x0c`, and reads the
segment table — with **no test of any hardware identifier** **[VENDOR]**.

There would be nothing to test in any case. The shipped image's first sixteen bytes are:

```
5443 4154  0df0 adba  0df0 adba  0d03 0000
 T C A T   0xbaadf00d  0xbaadf00d  13  3
```

Both identifier words are the placeholder `0xBAADF00D` **[VENDOR]**. The container format is
[§7.3](07-tomcat-microcode.md).

So the vendor's answer to "which firmware does a Wildcat III board load?" is: the same one, and the
file itself carries no way to tell. Whether the *segments* inside it are generation-portable cannot
be established from the package.

---

## 16.9 DDR memory timing

This is the one place outside `WCInitialize` where the DDX genuinely branches on generation.
`WCSetupDDRMemoryTiming` opens with **[VENDOR]**:

```c
if (rec[0x67d] && wildcatVer != 4) {
        WCSetupROMBIOSDDRCalibrationData(p);
        return true;                      /* install a factory table, skip the live scan */
}
/* ... otherwise allocate two 128 KiB buffers and run the full eye scan ... */
```

`rec[0x67d]` is `header[0x1b] bit 1`, decoded identically by both decoders. So:

| Board | DDR timing policy |
|---|---|
| Wildcat III with `header[0x1b] bit 1` set | install the ROM/FRU table, no live measurement |
| Wildcat III with that bit clear | full live eye scan |
| Wildcat 4, any strap | full live eye scan, always |

`WCSetupROMBIOSDDRCalibrationData` copies **0x40 bytes from register-aperture byte offset
`0x1F200`** — the FCode PROM / FRU window described in [§3.6](03-probe-init-and-safety.md) — and
installs six lane words per rasterizer into Cougar words `0x2064`–`0x2069` (BAR1
`0x8190`–`0x81a4`), bracketed by `CG_GSR` routing writes **[VENDOR]**.

Two defects in that routine, recorded and not corrected **[VENDOR]**:

1. **It reads outside its own mapping.** `WCMapMem` maps the register aperture with the length held
   at record offset `0x4d0`, and that field is `0x10000` throughout the initialisation path — the
   only writes to it are `WCInitHW`'s `0x10000` and the restore of the value it just saved. Reading
   `+0x1F200` is 64 KiB past the end. On the Wildcat 4 path the routine is unreachable
   (below), so the bug can only bite a Wildcat III board.
2. **It contains an unreachable arm.** Inside it, a `wildcatVer == 4 && rec[0x558] == 0` block
   assembles and writes BAR1 `0x3080`–`0x308c` (words `0xc20`–`0xc23`). The function is only called
   when `wildcatVer != 4`, so that block can never run.

The same `wildcatVer == 4 && rec[0x558] == 0` predicate guards two blocks inside
`WCSetupDDRMemoryTiming` itself, one of which writes the same four registers. Because
`WCDetermineWildcat4Configuration` sets `rec[0x558]` to `1` unconditionally and is its only writer
([§16.5.4](#1654-record-fields-written-by-only-one-decoder)), **those blocks are unreachable too**
**[VENDOR]**. The practical result: the RHEL3 DDX never writes BAR1 `0x3080`–`0x308c`, and never runs
the DirectBurst half of the eye scan, on either generation. The framebuffer and texture halves do
run on Wildcat 4.

---

## 16.10 What the kernel module and the client library distinguish

### 16.10.1 AGP 2x versus AGP 4x

The kernel module's only *consumer* of the generation is AGP setup. `WCScanBusesForDevices` stores
`2` for the Python2 board and `4` for the Mamba board into device-extension field `+0x11d0`;
`WCSetupAGP`, called immediately afterwards from `WCInitDmaRoutine`, is the only reader, at two
comparisons against `4` **[VENDOR]**:

| Site | Behaviour |
|---|---|
| Chipset special-casing | the Intel `8086:2550` and `8086:255d` host-bridge special cases that set or clear `WCAGPCalibrationCyclesPresent` / `WCAGPCalibrationCyclesEnabled` run **only when the rate is 4**. At rate 2 the same two chipsets clear a different, local flag and the calibration-cycle globals are left alone |
| The AGP command word | bit `0x200` is **set** when the rate is 4 and **cleared** otherwise, in the entries for both the graphics device and the host bridge, before the word is written to PCI configuration dword `0x78` |

Everything else in `WCSetupAGP` — aperture sizing, the capability walk, the enable sequence — is
generation-independent. The AGP machinery itself is [§6.12](06-dma-and-memory.md).

### 16.10.2 The revision code nothing reads

`WCScanBusesForDevices` also stores `7`, `8`, `10` or `11` into device-extension field `+0xfc4`,
mirroring the DDX's `wildcatRev`. A search of the whole module for that displacement finds four
stores and **no load** **[VENDOR]**. Nothing in the kernel half of the driver behaves differently per
board revision.

### 16.10.3 The client library's two validator families

`wildcat_dri.so` retains the vendor's source file names, and they come in pairs
**[VENDOR]**:

| Geometry-side pair | Rasterizer-side pair |
|---|---|
| `../source/tomcat/tcvalctx.c` | `../source/cougar/cgvalctx.c`, `cgtexture.c` |
| `../source/tomcat/t3valctx.c` | `../source/cougar/c3valctx.c`, `c3texture.c` |

with matching symbol pairs: `__TCValidateSystem` / `__TC3ValidateSystem`, `__TCValidateGeometry` /
`__TC3ValidateGeometry`, `__TCValidateTexturing` / `__TC3ValidateTexturing`, `__TCValidateLighting` /
`__TC3ValidateLighting`, `__TCValidateModelView` / `__TC3ValidateModelView`,
`__TCFillVertexExecAddressTable` / `__TC3FillVertexExecAddressTable`, `__CGValidateSystem` /
`__C3ValidateSystem`, `__CGValidateTexturing` / `__C3ValidateTexturing`,
`__CGValidateRasterizationRegisters` / `__C3ValidateRasterizationRegisters`, `__CGComputeLODBias` /
`__CG3ComputeLODBias`.

**Only the `3` family is wired in.** `WCRendInitializeContext` stores three function pointers into
the GL context, unconditionally and with no test of any kind **[VENDOR]**:

```
3f3c5:  movl   $0x1270a8,0x6a90(%ebx)   ; __TC3ValidateSystem
3f3cf:  movl   $0x12a628,0x6a94(%ebx)   ; __TC3ValidateModelView
3f3d9:  movl   $0xe7082,0x6bac(%ebx)    ; __CG3ComputeLODBias
```

The other family's root, `__TCValidateSystem`, has **zero callers and zero pointer references** in
the shipped library, and everything it reaches — `__TCValidateGeometry`, `__TCValidateLighting`,
`__TCValidateTexturing`, `__TCValidateFragment`, `__TCValidateFunctions`,
`__TCFillVertexExecAddressTable`, `__CGValidateSystem` and its callees, `__TCValidateModelView`,
`__CGComputeLODBias` — is called only from within that dead subtree **[VENDOR]**. (Two other
functions from the same translation unit, `__TCColorMaterial` and `__TCValidateModeFlags`, *are*
installed and live; the dead set is the validator tree, not the file.)

The kernel module carries only the `3`-family texture machine (`C3InitTextureMachine`,
`C3FillTextureFrame`, `TC3RCBankSelect`, …) with no non-`3` counterpart **[VENDOR]**.

`wildcat_dri.so` contains no PCI device- or subsystem-id constant and nothing resembling
`wildcatVer`/`wildcatRev`; it takes its configuration from the DDX and the kernel module
**[VENDOR]**.

**Whether the unused family is the Wildcat III code path cannot be decided here.** The shipped
library installs the `3` family unconditionally on a driver that serves both generations, and the
DDX's own `WC3PassThroughMicrocode` is likewise used by the Wildcat 4 machine start. Settling it
would need a Wildcat III command-stream capture to diff against, which does not exist.

---

## 16.11 FIFO and engine offsets

Three different numbers get called "the engine offset" in material about these boards. They are
three different things and only the first is established by the vendor binaries.

### 16.11.1 What the RHEL3 driver actually uses: BAR1 `0x1000`

The DDX's host PIO command port is the register aperture **plus `0x1000` bytes**, on **both**
generations. `WCInitCougar`, `WCWaitForPipelineIdle`, `WCClearFrameBuffer` and `WCDmaTransfer` all
compute it the same way and none tests `wildcatVer` or `wildcatRev` **[VENDOR]**:

```c
/* WCWaitForPipelineIdle; WCInitCougar, WCClearFrameBuffer and WCDmaTransfer are
   the same shape with different word counts */
u32 *port = (u32 *)((char *)pRegisters + 0x1000);

/* software free-space accounting, refreshed from PY_GRFSTAT (BAR1 0x3014) */
while (WC0->fifoFree <= 0x11)
        WC0->fifoFree = pRegisters[0x3014/4] & 0x3ff;
WC0->fifoFree -= 0x12;

WC_WRITE_FIFO(port,     0x00400011);   /* 17 words follow */
WC_WRITE_FIFO(port + 1, 0x5b000002);
WC_WRITE_FIFO(port + 2, 0x5a000000);
/* ... */
```

Two details: `WCInitCougar` pushes all nineteen words of its packet to the *same* address while
`WCWaitForPipelineIdle` walks consecutive dwords, so any address in the window enqueues; and both
carry a wrap that snaps the pointer back to the 1 KiB-aligned base when the packet would cross the
boundary, which at offset `0x1000` never fires **[VENDOR]**. Flow control is
[§5.3](05-2d-engine.md).

The current Linux driver and the Solaris driver use BAR1 `0x6000` for the same purpose
([§5.2](05-2d-engine.md), [§2.7.3](02-register-map.md)). Whether `0x1000` is an alias of the same
port on this silicon is **untested**: it falls inside the low 8 KiB that the Solaris driver maps but
never reads a register through ([§2.2.2](02-register-map.md)), and an untried BAR1 access on the
reference host is not a safe experiment ([§2.15](02-register-map.md)).

### 16.11.2 `0x6000` and `0x8000` as T-bus targets

Both machine-start functions load `PY_PUTPTR` (`0x302c`) with `0x6000` and `PY_GETPTR` (`0x301c`)
with `0x8000` — **identically, with no generation dependence** **[VENDOR]**.

Those are exactly the two T-bus destination values the current Linux driver uses in its DMA control
blocks (`drm-wildcat/wildcat_regs.h`):

```c
#define WC_TBUS_FIFO		0x6000	/* JFB/Cougar command FIFO (writes) */
#define WC_TBUS_FIFO_RD		0x4000	/* FIFO readback path (reads) */
#define WC_TBUS_DB_READ		0x8000	/* pbuffer pixel DB read (device -> host) */
#define WC_TBUS_NULL		0x40f0	/* no-op sink (vendor wait-all fence) */
```

So on Wildcat 4 hardware `0x6000` and `0x8000` are **two windows on the same part** — a command sink
and a pixel-read source — not two generations' engines **[INFERRED]**. See
[§6.3](06-dma-and-memory.md).

### 16.11.3 The "IFB engine at `0x8000`" claim

A third-party BSD console driver carries the constant

```c
/* netBSD/sys/dev/pci/wcfbreg.h */
#define WC_IFB_ENGINE		0x8000
#define WC_JFB_ENGINE		0x6000
```

and splits the generations at runtime by PCI subsystem id: `WC_XVR1200` (`0x10443d3d`) sets a
`sc_is_jfb` flag, everything else clears it, and only the JFB branch gets hardware acceleration —
the other branch allocates a software shadow buffer and uses the generic console raster routines.
**`WC_IFB_ENGINE` is never referenced**: it is the only occurrence of the symbol in the whole tree,
and that driver has no IFB drawing path at all **[VENDOR]**.

No vendor binary in the RHEL3 package distinguishes a command-FIFO window by generation. Treat
"`0x8000` is the older boards' engine" as **unverified here**.

---

## 16.12 What is identical

The list of things that do *not* change between the two generations is longer than the list that
does, and is the more useful result for anyone deciding how much of this driver is portable
**[VENDOR]**:

* The XFree86 driver entry points, options, DDC/EDID, cursor, DGA, XAA acceleration, DRI setup — one
  code path each.
* Board identification mechanics: the same configuration-space read, the same aperture-index rule,
  the same PCI command/latency writes, the same 256-entry gamma preload.
* The board configuration header layout, except for the eight bytes in
  [§16.5.3](#1653-what-is-decoded-identically).
* 79 record fields written by both decoders (the Wildcat III decoder writes 89 in all, the Wildcat 4
  decoder 93), with the same expressions except the four in
  [§16.5.5](#1655-constants-that-differ).
* The whole second half of the clock sequence from `PY_SDRAMCSR` onwards: the same CSR ordering and
  eight-pass polls, the same isolation release on `PY_TBUSCTL` bits 23 then 22, the same
  `0x3184 &= ~2` plus 100 ms wait, the same optional shared video-PLL bank write, the same
  `0x31a0 = 0`, the same `CG_GSR` and per-Cougar `CG_GCFG` loop, the same six memory-control writes,
  the same `0x60c0 = 0x111` strobe, and the same failure epilogue.
* Machine start, except one statement ([§16.7](#167-machine-start-one-differing-statement)).
* The pass-through microcode blob and its downloader
  ([§16.8.1](#1681-wc3passthroughmicrocode-is-used-by-both-generations)).
* The geometry firmware image and its loader ([§16.8.2](#1682-one-firmware-image-and-no-generation-check)).
* The host command-FIFO port and its flow control ([§16.11.1](#16111-what-the-rhel3-driver-actually-uses-bar1-0x1000)).
* The runtime mode-set path, including which PLL solver it calls
  ([§16.6.4](#1664-the-video-pll-two-solvers-one-encoder)).
* The client GL library, entirely.
* The kernel module, apart from the AGP rate ([§16.10.1](#16101-agp-2x-versus-agp-4x)).
* Every configuration option the package documents — dual display, vertical dual display, vertical
  blank synchronisation, hardware accumulation, multisample enable and slot control, dynamic slot
  size, global texture memory, occlusion test, frame-sequential stereo — is listed once in the
  package `README` with no per-generation caveat.

One further practical note: all of the driver's `printDebug`, `printDebugInt`, `printDebugLong`,
`printDebugSpaces`, `printFunc`, `printFuncStack` and `endFunc` routines are **five-byte empty
stubs** in the shipped object **[VENDOR]**. Generation-related trace strings such as
`Calling WCDetermineWildcat3Configuration ...` exist in `.rodata` but never reach the X log. Only the
`ErrorF` lines do — `Python version 2`, `Mamba`, the four board names, `Unsupported bus controller`,
`Unsupported adapter` and `DirectBurst size: 0x%lx`.

---

## 16.13 Relationship to the current Linux reference stack

None of the current stack supports Wildcat III, and none of it carries a generation switch
**[VENDOR]**:

* The kernel driver matches one PCI id:

  ```c
  /* drm-wildcat/wildcat_main.c */
  static const struct pci_device_id wildcat_ids[] = {
  	{ PCI_DEVICE(0x3d3d, 0x07a2) },	/* Wildcat-5110 silicon (XVR-1200/-600) */
  	{ }
  };
  ```

  and requests one firmware file, `wildcat/jfb.ucode` (`drm-wildcat/wildcat_ucode.c`).

* The Xorg driver matches by DRM driver name rather than by a PCI chipset table, which is the
  counterpart of the vendor DDX's `WCChipsets`/`WCPciChipsets`:

  ```
  # xorg-video-wildcat/conf/10-wildcat.conf
  Section "OutputClass"
  	Identifier "Sun XVR-1200 (3Dlabs Wildcat 4)"
  	MatchDriver "wildcat"
  	Driver "wildcat"
  	Option "PrimaryGPU" "yes"
  EndSection
  ```

* The Mesa Gallium driver takes all device information from the kernel driver's info ioctl
  (`struct drm_wildcat_get_info`, `mesa/src/gallium/winsys/wildcat/drm/wildcat_drm_winsys.c`) and
  has no PCI knowledge at all.

If someone ever brings a 6110 or 6210 to this stack, the pieces of this chapter that would matter
first are: the `wildcatRev`-based branch ([§16.4](#164-the-branch-predicate-and-the-initialisation-chain)),
the ICS9161 clock path ([§16.6.2](#1662-wildcat-iii-the-ics9161-path)), the different `PY_TBUSCTL`
field layout ([§16.6.6](#1666-py_tbusctl-two-field-layouts)), the extra `PY_DCSR` bits at machine
start ([§16.7](#167-machine-start-one-differing-statement)), and the ROM/FRU DDR-timing policy
([§16.9](#169-ddr-memory-timing)). Everything else in [chapters 3](03-probe-init-and-safety.md)
through [12](12-buffers-and-presentation.md) would have to be re-verified from scratch, because none
of it was derived from a Wildcat III part.

---

## 16.14 Open questions and unverified items

Nothing in this chapter was executed: no Wildcat III board was available, so every Wildcat III
statement is disassembly, not observation. None of the questions that remain affects an XVR-1200
driver.

**Unknown, and not needed for the XVR-1200:**

| Question | Why it does not matter here |
|---|---|
| what the board-header generation nibble (`header[0x21][7:3]`) encodes — the XVR-1200 reports `3`, which belongs to neither RHEL3 family | no XVR-1200 code path branches on it |
| whether the RHEL3 ICS307 bit-bang through BAR1 `0x31e8` is correct as written | the XVR-1200 clocks are programmed through the PLL words at `0x31a4`–`0x31ac` ([§3.7.2](03-probe-init-and-safety.md#372-the-clock-program)) |
| what BAR1 `0x3028` and `0x3030` control | the XVR-1200 sequence does not program them; save and restore `0x3028` verbatim ([§3.7.5](03-probe-init-and-safety.md#375-the-suspendresume-pair-and-its-restore-holes)) |
| which `PY_DCSR` bits 16 and 29 are — the whole machine-start difference between the generations | write the XVR-1200's own machine-start values ([§3.7.3](03-probe-init-and-safety.md#373-the-machine-start)) |
| whether any Wildcat III board sets `header[0x1a]` bit 4 (the 67.5 MHz reference) | the XVR-1200 sets it, which is all its driver reads |
| record field `+0x578`, and the flags at `0x549`, `0x54a` and `0x55c` | vendor-record fields with no consumer in any driver half that was read |
| whether Wildcat III silicon has the timing registers `0x3080`–`0x308c` | the XVR-1200's DDR path is [§3.7.4](03-probe-init-and-safety.md#374-ddr-timing-install-the-factory-table-or-run-the-eye-scan) |
| whether the unused `tcvalctx.c`/`cgvalctx.c` validator family is the Wildcat III path | the XVR-1200 stream follows the family the reference drivers use ([§8](08-command-stream.md)) |
| whether Wildcat III boards place a host command port at BAR1 `0x8000`, and whether `0x1000` aliases `0x6000` on Wildcat 4 | use `0x6000`; an untried BAR1 access can panic the host |
| what an eight-rasterizer configuration would be | the XVR-1200 has two |
| whether Wildcat III uses the same microcode container | the XVR-1200 container is [§7](07-tomcat-microcode.md) |
| whether the Wildcat III video-PLL VCO staircase (400 / 604 / 700 MHz) is a real constraint | the XVR-1200 solver uses a flat 400–800 MHz window ([§4](04-display-and-modeset.md)) |
