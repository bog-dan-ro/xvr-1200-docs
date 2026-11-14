# 3. Probe, initialisation, reset and safety

This chapter is the bring-up path: how a driver takes an XVR-1200 from the state the boot firmware
leaves it in to a state where the display, the DMA engine, the interrupt line and the sensors are
usable, and how it puts the board back again. It also states the safety model the whole document
set assumes — an MMIO bus error on the reference host is a kernel panic, not an error return, so
the order of operations in a probe is a safety property and not a matter of taste. It depends on
the aperture and endianness model of [chapter 1](01-hardware-overview.md) and the offsets of
[chapter 2](02-register-map.md); the mode-set it enables is [chapter 4](04-display-and-modeset.md),
the DMA engine it arms is [chapter 6](06-dma-and-memory.md), and the microcode it uploads is
[chapter 7](07-tomcat-microcode.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly (the vendor function is named), **[INFERRED]** consistent with the evidence but not
proven. An offset with no vendor name stays numeric.

Four vendor binaries are cited throughout this chapter: the Solaris `jfb` kernel driver, and the
RHEL3 Linux stack's X driver (`wildcat_drv.o`), kernel driver (`wildcat_driver.o`) and client GL
driver (`wildcat_dri.so`). "All four vendor binaries" below means exactly that set.

---

## 3.1 Scope: bring-up on a board the firmware has already initialised

There are two ways to bring this board up, and they are not equally available.

**Replay.** Reproduce what the vendor drivers do at attach: program the clock tree, run the SDRAM
control sequence, program bus timing, start the geometry processors and rasterizers, install the
board-derived rasterizer state, and install DDR timing. This is what Solaris `jfb` does through
`ifb_attach → ifb_pm_hw_init → ifb_hw_init → jfb_init → ProgramClocks3 + Init3`, and what the RHEL3
X driver does through `WCInitHW → WCInitialize → WCProgramWildcat4Clocks + WCStartMachineWildcat4`
**[VENDOR]** — though that driver's board table refuses device id `0x07a2` before it ever reaches
that chain, so everything below citing it describes the vendor's *intent*, never a run on this board
([§3.7.4](#374-ddr-timing-install-the-factory-table-or-run-the-eye-scan)). It is fully replayable
only on a board that already answers MMIO ([§3.7.7](#377-what-is-replayable-and-what-is-not)).

**Inherit.** Take the firmware's initialisation as given and program only what changes: mode-set,
scanout layout, interrupts, DMA, microcode. This is what the Linux reference driver does, and a
live register comparison justifies it: every board-derived value the vendor's configuration code
computes from the board header is already correct in the registers before any OS driver runs
**[HW]** ([§3.4.3](#343-derived-words-the-registers-the-header-composes)). `PY_SDRAMCSR`
(BAR1 `0x3008`) reads `0x6a104023` both with and without the driver loaded **[HW]**.

A port should inherit. Replay is documented here because it is the only description of what the
board actually needs, because a port that must survive a firmware that did *not* initialise the
card needs it, and because the suspend/resume and warm-re-init transactions are built out of the
same pieces. It is not documented because it is recommended.

What the boot firmware has already done, on the reference machine: programmed the clocks, the
SDRAM/DDR controls, the bus timing, the texture and framebuffer memory controls, the colour-mode
descriptors and the palette, and it is scanning out at the mode published in the device tree
**[HW]** ([§1.9.3](01-hardware-overview.md)).

---

## 3.2 The platform constraint that shapes the whole sequence

Read this before [§3.8](#38-the-reference-probe-step-by-step). The probe order below is not
arbitrary; almost every step is placed where it is because of this section.

### 3.2.1 An MMIO bus error is a panic; configuration space is not

On sparc64/Cheetah+, an MMIO access that receives a bus-error response arrives as a **deferred
error trap**. The kernel's handler places the entire recovery arm — the exception-table search that
would turn a faulting access into an error return — inside a test for "is this fault address main
memory?". An MMIO address is not main memory, so the handler forces the access unrecoverable and
panics. The one bypass in that handler is reserved for configuration-space accessors; its state
variables live in a private architecture header and none is exported, so no loadable module can arm
it, and that architecture has no PCI error-recovery callback path at all. The handler's structure,
the unexported bypass and the accessor defect below are read from the reference host's own kernel
sources (`arch/sparc/kernel/traps_64.c` and `arch/sparc/kernel/pci_common.c`); the panic itself has
been taken on this board **[HW]**.

Consequences a driver author must internalise:

- No register read or write on this board can be made safe by a fixup, a fault-disable, or a
  try/catch of any kind. **Neither direction is the safe direction**: a plain 32-bit read of the
  wrong offset panics the machine exactly as a write does, and BAR1 offset 0 is proven fatal to
  read **[HW]**.
- Once a wedge has poisoned the aperture, nothing short of a board reset recovers it — a warm
  reboot did in the one measured case, and a power cycle always does. A wedge that leaves the
  registers answering is different: replaying the vendor's own initialisation recovers it in place
  ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery),
  [§3.14.8](#3148-recovery-and-the-evidence-to-capture-first)).
- A kernel patch on the reference host gives drivers guarded `readl`/`writel` accessors that run
  inside the configuration accessors' fault window and return `-EIO` instead of panicking
  ([§1.10.1](01-hardware-overview.md)). They are what makes it possible to *detect* a poisoned
  aperture, and to probe one before attempting recovery.
- **PCI configuration space is a different mechanism and stays usable.** The accessor pre-sets the
  caller's variable and writes it back only if the access did not fault, so a dead device reads
  all-ones instead of panicking. ⚠ *Dword reads only* — the byte and word paths launder the value
  through an uninitialised local and return stack garbage on a fault. That defect has never been
  exercised deliberately; it is read from the accessor's source. The reference driver states the
  rule in `drm-wildcat/wildcat_kms.h` above the breadcrumb constants and obeys it in
  `wc_mark_read()`.

### 3.2.2 What that forces on the probe

1. Everything that can be decided in configuration space is decided **before** the device is
   enabled and before any aperture is mapped ([§3.8.2](#382-preflight-in-configuration-space-only)).
2. The first MMIO access is chosen, not incidental, and something durable is written down
   immediately before it ([§3.8.4](#384-the-first-mmio-writes)).
3. Nothing reads an offset that has not been read successfully on this hardware before
   ([§3.14.2](#3142-read-only-from-an-allow-list)).
4. Teardown must be able to complete **without** touching engine registers, because by the time
   teardown runs the engine may be wedged ([§3.12](#312-shutdown-and-teardown-order)).

---

## 3.3 Identifying the board

### 3.3.1 The configuration header

The full sixteen-dword header of a healthy driverless card is in
[§1.2.1](01-hardware-overview.md); the fields that matter to a probe:

| Field | Value | Consequence for a probe |
|---|---|---|
| vendor:device | `3d3d:07a2` | the only id the reference driver binds |
| subsystem | `3d3d:1044` | reported through the discovery ioctl; not used to gate binding |
| class / revision | `0x038000` / `0x01` | **not** a VGA-class device: nothing claims it as the boot GPU by class |
| header type | `0x80` | multi-function: function 1 is a minimal display function with one disabled 8 KiB BAR that no vendor driver binds ([§1.2.2](01-hardware-overview.md)); leave it unbound |
| command / status | `0x0006` / `0x02b0` | memory decode **and bus mastering both on** with no driver bound — the firmware leaves an inherited master enable the probe must clear ([§3.8.3](#383-aperture-eviction-mapping-and-the-bus-master-quiesce)) |
| capability pointer | `0x68` | a stub Power Management capability — the only "reset" the function advertises, and it must never be used ([§3.14.7](#3147-what-must-never-be-done)) |
| interrupt pin / line | `1` / `0x00` | the host bridge assigns no interrupt line on this platform, so the line byte is free scratch; the reference driver keeps its wedge breadcrumb there ([§3.14.5](#3145-the-breadcrumb-guard)) |

Two binding rules the reference driver applies, both in `drm-wildcat/wildcat_main.c`:

```c
static const struct pci_device_id wildcat_ids[] = {
	{ PCI_DEVICE(0x3d3d, 0x07a2) },	/* Wildcat-5110 silicon (XVR-1200/-600) */
	{ }
};
/* No MODULE_DEVICE_TABLE on purpose: no modalias -> udev cannot autoload. */
```

```c
	if (PCI_FUNC(pdev->devfn) != 0)
		return -ENODEV;		/* head 0 only for now */
```

The missing device table is deliberate: on a board where a wrong access can cost the machine, a
driver that cannot be loaded by accident is worth more than one that loads itself.

### 3.3.2 The apertures, and finding the register BAR without trusting BAR numbers

| Aperture | Firmware assignment on the reference board | Size | Contents |
|---|---|---|---|
| BAR0 | bus `0x08000000`, prefetchable | 128 MiB | framebuffer aperture |
| BAR1 | bus `0x00100000` | 128 KiB | register block |
| BAR2 | bus `0x02000000`, prefetchable | 32 MiB | display-list memory |
| expansion ROM | bus `0x00120000`, ROM-enable clear | 64 KiB | FCode PROM, and the FRU page ([§3.6](#36-fru-and-factory-data-in-the-fcode-prom)) |

**[HW]**, cross-checked against the firmware's own `assigned-addresses` property.

The Solaris driver does not trust a BAR index blindly either; it validates one. `ifb_attach` reads
the node's register count `nregs` and tests `ddi_dev_regsize(nregs-3)` against `0x20000` (128 KiB).
If that fails it adjusts `nregs` by exactly **+1 or −1** — the direction chosen on whether
`regsize(0) == 0` — re-tests **once**, and otherwise fails the attach **[VENDOR]**. `nregs-3` is then
the register set, `nregs-4` the framebuffer aperture and `nregs-2` an auxiliary aperture. It is still
an index rule, just counted from the end of the list and validated by size, which tolerates a ±1
shift of the enumeration. The auxiliary aperture is BAR2, which the Solaris driver sizes into its
"DB memory" field and carves into command-buffer slots ([§1.5.4](01-hardware-overview.md)); the
three ways the open and vendor drivers identify the register BAR are compared side by side in
[§1.2.3](01-hardware-overview.md). The Linux reference driver maps by index, which is correct for
the one device id it binds:

```c
	wc->regs = pcim_iomap(pdev, 1, 0);	/* register BAR */
	wc->fb   = pcim_iomap(pdev, 0, 0);	/* FB aperture */
```

Inside BAR1 the vendor maps **five** sub-windows rather than the whole block **[VENDOR]**:

| BAR1 offset | Length | Vendor pointer | Note |
|---|---|---|---|
| `0x00000` | `0x02000` | (unnamed) | mapped, but used only as a virtual-address→page-frame source for `mmap`; no register is read through it |
| `0x02000` | `0x0c000` | `pCougarRegs` | Python, Tomcat, GPIO, straps and the Cougar block |
| `0x08000` | `0x00400` | `pDisplayRegs` | the routed display window, mapped a second time on its own |
| `0x0a000` | `0x00400` | `pDirectAccessRegs` | an alias of the display window, for reads and writes |
| `0x10000` | `0x10000` | `pFruConfigRegs` | the FCode PROM aperture ([§3.6](#36-fru-and-factory-data-in-the-fcode-prom)) |

The full decode of the two `0x400` windows is [§2.2.2](02-register-map.md). Every offset quoted out
of that disassembly as `pCougarRegs + X` is BAR1 `0x2000 + X`; this is the single commonest
transcription error when reading the vendor code.

### 3.3.3 Decoding a fault address back to a BAR1 offset

On the reference host BAR1's CPU-side base is `0x7f700100000`, pinned by two independent faults
**[HW]**:

```
BAR1 offset = AFAR - 0x7f700100000
```

The separate bus-local fault line is PCI-local instead (BAR1 decodes at PCI `0x00100000`), so a PCI
fault address of `0x00106000` is BAR1 `0x6000`. Capture the platform error lines *above* a panic:
the fault address is the only thing that names the offset, and a panic without it is
unattributable.

### 3.3.4 What the boot firmware already tells you, at zero MMIO cost

The device tree node carries the console mode, the monitor's EDID and the board identity without a
single register access **[HW]** — see the property table in [§1.1](01-hardware-overview.md). Three
properties matter to bring-up specifically: `width`/`height`/`v_freq`/`linebytes` describe the mode
the firmware is scanning out; `no_edid_blks`/`edid_data` carry the monitor EDID; and
`s-fru-dev`/`s-fru-offset`/`s-fru-len` (`fcode-prom`, `0xf400`, `0x800`) locate the FRU image
([§3.6](#36-fru-and-factory-data-in-the-fcode-prom)).

Because the card is PCI class `0x0380` rather than a VGA-class device, nothing adopts it
automatically. An X server without a configuration file needs an explicit output class matching the
kernel driver by name (`xorg-video-wildcat/conf/10-wildcat.conf`):

```
Section "OutputClass"
	Identifier "Sun XVR-1200 (3Dlabs Wildcat 4)"
	MatchDriver "wildcat"
	Driver "wildcat"
	Option "PrimaryGPU" "yes"
EndSection
```

---

## 3.4 The board configuration header (straps) at BAR1 `0x32a0`

### 3.4.1 Extent and byte order

The Solaris driver copies **80 bytes**, `0x32a0`–`0x32ef`; the RHEL3 X driver copies **84 bytes**,
`0x32a0`–`0x32f3` — four bytes past the Solaris window — and consumes **three** of them
(`0x32f0`–`0x32f2`) that Solaris never reads **[VENDOR]**. The block is
byte-addressed with **little-endian** multi-byte fields.

The byte order is proven three ways inside the binaries, with no reference to any live reading
**[VENDOR]**:

| # | Evidence |
|---|---|
| 1 | The Solaris copy routine `copy_idprom3` copies the 80 bytes and then byte-swaps **six 16-bit fields** at relative offsets `0`, `2`, `0xc`, `0xe`, `0x14`, `0x16`. A swap is needed only if the on-card fields are the opposite endianness from the big-endian host — and the swap list also pins the field boundaries. |
| 2 | The RHEL3 driver renders a four-digit board version out of bytes `0x32b1`/`0x32b0` as `"1044"`. The other byte order yields a five-character string. |
| 3 | The x86 and SPARC drivers agree on which byte is the low half of each header `u16` (for example the register word composed from `0x32d4`–`0x32d6`, and the refresh-control field). |

Nine derived register words reproduce measured silicon exactly under this byte order and none does
under the other ([§3.4.3](#343-derived-words-the-registers-the-header-composes)); two more do so
outside that table — `PY_DCSR` bits 13:8 ([§3.4.2](#342-field-map)) and the latched `PY_SDRAMCSR`
fields ([§3.5.3](#353-directburst-memory-and-the-py_sdramcsr-readback-model)) **[HW]**.

### 3.4.2 Field map

Live bytes on the reference board **[HW]**:

```
      +0 +1 +2 +3 +4 +5 +6 +7 +8 +9 +a +b +c +d +e +f
32a0  3d 3d a2 07 02 00 55 84 01 00 80 03 3d 3d 44 10
32b0  44 10 5b 71 01 00 00 f8 7a 1b bc 07 00 01 00 00
32c0  42 1b 15 b8 05 26 04 38 00 05 06 00 00 13 0a dc
32d0  08 33 2a 35 02 00 8e a7 c6 f6 60 80 06 00 c0 00
32e0  37 23 00 10 00 08 00 00 53 55 04 bc 00 3e b4 3e
```

The same block viewed as a register is [§2.5](02-register-map.md); the field map below is the full
one.

| Offset | Here | Meaning | Evidence |
|---|---|---|---|
| `0x32a0` / `0x32a2` | `3d3d` / `07a2` | PCI vendor / device. Corroborated by the vendor's own gate on device id `0x7a2` | [VENDOR] |
| `0x32a4` | `0x02` | `& 0xf` = total rasterizer (Cougar) count | [VENDOR] |
| `0x32a6` | `0x55` | runtime bus clock, 85 MHz | [VENDOR] |
| `0x32a7` | `0x84` | auxiliary PLL frequency, `+200` MHz | [VENDOR] |
| `0x32ac` / `0x32ae` | `3d3d` / `1044` | the PCI subsystem vendor and id: the bus controller loads configuration dword `0x2c` from this word, so drivers read it there ([§1.9.1](01-hardware-overview.md)) | [HW] |
| `0x32b0` / `0x32b1` | `44` / `10` | four BCD digits rendered as a board version string | [VENDOR] |
| `0x32b2` | `0x5b` | single-rasterizer core clock, 91 MHz. The reference driver stores it doubled as its clock-generator parameter | [VENDOR] |
| `0x32b3` | `0x71` | auxiliary PLL frequency, `+100` MHz | [VENDOR] |
| `0x32b4` / `0x32b6` | `0x0001` / `0xf800` | two further 16-bit fields; no reader in any binary, and not copied into configuration space | boundaries [VENDOR], meaning **unknown** |
| `0x32b8` | `0x7a` | auxiliary PLL frequency, `+100` MHz | [VENDOR] |
| `0x32b9` | `0x1b` | flags strap: bit 2 selects the alternate video-timing-generator control base, bit 4 marks a shared video-PLL bank, bit 7 suppresses a single-rasterizer clock-control bit | [VENDOR] |
| `0x32ba` | `0xbc` | bit 4 set selects the 67.5 MHz frequency-synthesiser reference — the value the video-PLL formula uses ([§4.6.1](04-display-and-modeset.md)) | [VENDOR] |
| `0x32bb` | `0x07` | bit 3 clear selects the ICS9161 clock-generator branch rather than ICS307 | [VENDOR] |
| `0x32c0`–`0x32c7`, `0x32c9`–`0x32cb` | — | bus-timing and memory-clock source fields ([§3.4.3](#343-derived-words-the-registers-the-header-composes)) | [VENDOR] |
| `0x32cd` | `0x13` | `& 0x3f` = `PY_DCSR` bits 13:8 | [VENDOR] |
| `0x32ce` / `0x32cf` | `0x0a` / `0xdc` | pixel-clock window: minimum 10 MHz; maximum single-pipe `+100` = 320 MHz | [VENDOR] |
| `0x32d0` | `0x08` | framebuffer size in 16 MiB units → 128 MiB | [VENDOR] |
| `0x32d1`–`0x32d6` | — | framebuffer-memory-control and one unnamed rasterizer register | [VENDOR] |
| `0x32d7`–`0x32da` | — | a second unnamed rasterizer register, nine sub-fields | [VENDOR] |
| `0x32db`/`0x32dc` | — | refresh control | [VENDOR] |
| `0x32dd`–`0x32e0` | — | texture-memory control | [VENDOR] |
| `0x32e0` | `0x37` | `(v >> 2) & 0xf` = texture-memory size code → 128 MiB **per rasterizer** | [VENDOR] |
| `0x32e1`–`0x32e3` | — | SDRAM CSR2 and CSR3 command-word fields ([§3.5.3](#353-directburst-memory-and-the-py_sdramcsr-readback-model)) | [VENDOR] |
| `0x32e4` / `0x32e5` | `0x00` / `0x08` | SDRAM CSR0 command-word fields | [VENDOR] |
| `0x32e6` / `0x32e7` | `0x00` / `0x00` | SDRAM CSR1 command-word fields | [VENDOR] |
| `0x32e8` | `0x53` | multi-rasterizer core clock, 83 MHz | [VENDOR] |
| `0x32e9`–`0x32eb` | — | dual-pipe variant of the `0x1820` memory-clock word | [VENDOR] |
| `0x32ec` | `0x00` | selects the dual-pipe form of the two per-rasterizer memory-clock registers `0x1024`/`0x1124` | [VENDOR] |
| `0x32ed` / `0x32ee` / `0x32ef` | `0x3e` / `0xb4` / `0x3e` | pixel-clock maxima, each `+100`: 162 MHz per head, 280 MHz dual, 162 MHz per head | [VENDOR] |
| `0x32f0`–`0x32f2` | `00 00 00` in the PROM copy | consumed only by the RHEL3 driver, past the 80-byte Solaris window; the FCode PROM's copy of the header continues `00 00 00 4f` here ([§1.9.1](01-hardware-overview.md)) | [VENDOR], value [HW] |

### 3.4.3 Derived words: the registers the header composes

The vendor's configuration routine composes real register values out of header bytes. Every word
below was derived from the header alone and then found byte-exact in silicon. Three of them —
`CG_FRMBUFMEMCTRL`, `CG_TXTMEMCTRL` and `CG_RFRSHCTRL` — plus `PY_SDRAMCSR`
([§3.5.3](#353-directburst-memory-and-the-py_sdramcsr-readback-model)) and the three auxiliary PLL
words were confirmed on a board with **no OS driver loaded**, which is the strongest single piece of
evidence that the firmware has already run the vendor's own initialisation **[HW]**. The remaining
three rows match live readings taken with a driver loaded, not a driverless capture; the "measured"
column says which is which:

| Register | BAR1 | Composed from header bytes | Derived | Measured |
|---|---|---|---|---|
| `PY_TBUSCTL` | `0x3020` | `0x32c2 & 0x3f`, `(0x32c0 >> 4) & 7`, `0x32c0 & 0xf` | `0x24150000` | `0x24150000`, driver loaded |
| `CG_FRMBUFMEMCTRL` (`0x2036`) | `0x80d8` | `0x32d1`–`0x32d3`, plus two unconditional constants | `0x6a550133` | `0x6a550133`, **driverless** |
| `CG_TXTMEMCTRL` (`0x2026`) | `0x8098` | `0x32dd`–`0x32e0` | `0xdc00c000` | `0xdc00c000`, **driverless** |
| `CG_RFRSHCTRL` (`0x203a`) | `0x80e8` | `0x32db \| (0x32dc & 0xf) << 8` | `0x00000680` | `0x00000680`, **driverless** |
| word `0x2058` | `0x8160` | `0x32d7`–`0x32da`, nine sub-fields | `0x60f6c6a7` | `0x60f6c6a7`, driver loaded |
| word `0x2060` | `0x8180` | `0x32d4`–`0x32d6` | `0x040e0002` | `0x040e0002`, driver loaded |
| auxiliary PLL words ([§4.6](04-display-and-modeset.md)) | `0x44b0`/`0x40a0`/`0x44a0` | `0x32a7+200`, `0x32b3+100`, `0x32b8+100` = 332/213/222 MHz | `0xb26728f8`/`0xaa57004e`/`0xaa67281d` | identical, **driverless** |

`PY_TBUSCTL` is a tier-2 offset for the reference driver — vendor-cited, never read by it
([§3.14.2](#3142-read-only-from-an-allow-list)) — and the two unnamed words have never appeared in a
driverless capture, so none of those three rows can be used as evidence about the firmware's own
bring-up. The other four can.

Words `0x2058` and `0x2060` have no name in any vendor register dump and stay numeric.

**Two** registers in that list are marked **NEVER WRITE** in `drm-wildcat/wildcat_cougar_regs.h`,
along with **three** more: `CG_FRMBUFMEMCTRL` (`0x2036`), `CG_RFRSHCTRL` (`0x203a`), `CG_BUSPLLCTRL`
(`0x2050`), `CG_TXTPLLCTRL` (`0x2051`), `CG_FRMBUFPLLCTRL` (`0x2052`). `CG_TXTMEMCTRL` (`0x2026`) is
in the table above but carries no such marking in the header. All five hold
board-derived clock and DRAM values **[VENDOR]**; an inheriting driver has no reason to touch them
and every reason not to.

### 3.4.4 What a minimal port must read

The reference driver reads exactly four strap bytes and refuses to bind on an implausible result.
Failing early is much better than mis-programming a clock on a board where a wedge may cost a reboot
(`drm-wildcat/wildcat_main.c`, `wildcat_pci_probe()`):

```c
	wc->num_cougars = readb(wc->regs + WC_STRAP_NCOUGARS) & 0xf;	/* 0x32a4 */
	wc->clkgen_c2 = (u32)readb(wc->regs + WC_STRAP_CLKGENC0) * 2;	/* 0x32b2 */
	strap = readb(wc->regs + WC_STRAP_FLAGS);			/* 0x32b9 */
	wc->vtg_bit18 = strap & 0x04;
	wc->suppress_1c_vcc_bit1 = strap & 0x80;
	if ((wc->num_cougars != 1 && wc->num_cougars != 2) || !wc->clkgen_c2) {
		dev_err(&pdev->dev,
			"implausible config straps: %u cougars, clkgen*2 %u\n",
			wc->num_cougars, wc->clkgen_c2);
		return -ENODEV;
	}
	wc->tex_mem_bytes = wc_texmem_from_strap(readb(wc->regs +
						       WC_STRAP_TEXMEM));	/* 0x32e0 */
```

The offset names are `WC_STRAP_NCOUGARS`, `WC_STRAP_CLKGENC0`, `WC_STRAP_FLAGS` and
`WC_STRAP_TEXMEM` in `drm-wildcat/wildcat_regs.h`. The same function then derives the texture wrap
point from the size — substituting the 16 MiB floor when the strap decoded to zero, exactly as the
pool sizer does ([§3.5.2](#352-texture-memory-per-rasterizer-and-mirrored)) — so that an
unrecognised strap can never turn the upper bank into an unflagged linear address.

---

## 3.5 Memory sizing

### 3.5.1 Framebuffer memory: two vendor producers, one number

| Producer | Rule | Value here |
|---|---|---|
| Solaris `ifb_attach` | PCI aperture size of the register set below the 128 KiB register BAR, via `ddi_dev_regsize` **[VENDOR]** | `0x08000000` |
| RHEL3 `WCDetermineWildcat4Configuration` (and its Wildcat III twin) | header `byte[0x32d0] << 24` **[VENDOR]** | `0x08000000` |
| PCI aperture length of BAR0 | — **[HW]** | `0x08000000` |

All three agree on this board. The reference driver uses the **aperture length** everywhere —
discovery ioctl, render-target planning, transfer bounds — and never reads the strap
(`pci_resource_len(pdev, 0)` in `wildcat_main.c` and `wildcat_3d.c`, `wc_3d_target_update()`).

The two notions are not the same thing and can legitimately differ on another board revision: the
header byte states how much memory is *fitted*, the aperture states how much is *addressable*. Keep
them separate in a port, and note the Solaris rule is a code invariant about list position, not
about BAR0. The Solaris driver also truncates the size to 32 bits; a port should not reintroduce
that.

### 3.5.2 Texture memory: per rasterizer, and mirrored

Texture memory is decoded from header byte `0x32e0` with the vendor's exact, gapped table. The gaps
and the two-codes-one-size pairs are the vendor's; an unrecognised nibble makes the vendor's own
probe fail, and the reference decoder returns zero rather than guessing, because guessing here would
hand out addresses past the end of real memory (`drm-wildcat/wildcat_main.c`) **[VENDOR]**:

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

**That size is per rasterizer, not per board.** The vendor seeds every rasterizer's free list with
the whole value and nothing divides by the rasterizer count **[VENDOR]**. In the mirrored
allocation mode both rasterizers hold the same texels at the same address, so the reference board's
`0x37 → 128 MB` means 256 MB fitted and **128 MB addressable**. The discovery ioctl reports the
addressable figure as `tex_pool_bytes`, and `drm-wildcat/wildcat_drm.h` says so in place.

The decoder's zero is not the end of it. Its two consumers — the pool sizer `wc_texmem_usable()` and
the wrap-point calculation in the probe — both substitute `WC_TEX_POOL_BYTES_MIN` (`0x1000000`, the
smallest size the vendor DDX can report) for a zero, so an unrecognised strap still yields a live
16 MiB pool whose wrap point is derived from that same 16 MiB. A port must keep those two
substitutions consistent: if the size falls back and the wrap point does not, the upper bank becomes
an unflagged linear address.

Within one rasterizer, address bit 31 selects the second bank and the remaining bits are a
bank-local dword offset **[VENDOR]**. The reference driver reproduces the encoding
(`wc_tex_encode_address()`/`wc_tex_decode_address()`). Details of the pool and the bank rules are
[chapter 11](11-textures.md).

### 3.5.3 DirectBurst memory, and the `PY_SDRAMCSR` readback model

`PY_SDRAMCSR` (BAR1 `0x3008`) reads `0x6a104023` on the reference board, with and without a driver
loaded **[HW]**. It is worth understanding because it is the one place a probe can *read* a
hardware-strapped size, and because it demonstrates that a vendor register does not read back what
the vendor wrote to it.

| Bits | Live | Source | Verdict |
|---|---|---|---|
| 31:29 | `0b011` | **Read-only DirectBurst-size strap.** The RHEL3 driver computes `0x400000 << (reg >> 29)` before any configuration and prints it as "DirectBurst size" ⇒ 32 MiB here | [VENDOR] |
| 28 | 0 | never written | consistent |
| 27 | 1 | never written by any vendor binary; no name anywhere | **unknown**, stays numeric |
| 26 | 0 | a conditional configuration term, 0 on this board | consistent |
| 25 | 1 | **CBR (CAS-before-RAS) refresh event, write-1-to-clear** — the vendor's own message names it during the precharge and mode-set loops | [VENDOR] |
| 24 | 0 | a command bit of the first configuration word | consistent |
| 23 | 0 | written 1 by the last configuration word, reads 0 ⇒ **self-clearing command bit** | [VENDOR] |
| 22:16 | `0x10` | `(byte[0x32e3] & 0x7f) << 16`, latched | [VENDOR] |
| 15 | 0 | written 1 by three configuration words, reads 0 ⇒ self-clearing | [VENDOR] |
| 14 | 1 | never written by any vendor binary; no name anywhere | **unknown**, stays numeric |
| 13:12 | 0 | self-clearing command bits | consistent |
| 11:7 | 0 | `(byte[0x32e2] & 0x1f) << 7`, 0 on this board — cannot be discriminated here | [INFERRED] latched |
| 6:0 | `0x23` | `byte[0x32e1] & 0x7f`, latched | [VENDOR] |

The identity that closes it: the last configuration word the vendor computes for this board is
`0x00908023`; masking it to the latched bits gives `0x00100023`, and the hardware-only remainder is
`0x6a004000`, whose OR is exactly the live value **[VENDOR]** + **[HW]**. A port that wants to
check "is this board configured as I expect?" should compare
`(live & 0x007f007f) == (derived & 0x007f007f)` and nothing wider.

---

## 3.6 FRU and factory data in the FCode PROM

### 3.6.1 One PROM, two apertures

The 64 KiB FCode PROM is reachable two ways, and the two vendor drivers use different ones:

- **Through the expansion-ROM BAR.** The ROM-enable bit in configuration dword `0x30` must be set
  for the copy and cleared afterwards. The sysfs `rom` node truncates to the declared image chain,
  so the FRU page above it is not visible that way; the raw window is required **[HW]**.
- **Through BAR1 `0x10000`.** The Solaris driver maps BAR1 offset `0x10000`, length `0x10000`, as
  its FRU/config window **[VENDOR]**. It is the same PROM: over the DDR table, the FRUID header and
  the whole manufacturing record it returns exactly the bytes the ROM BAR does **[HW]**.

`drm-wildcat/tests/wcconfig.c` uses the first route:

```c
	pread(cf, cfg, 4, 0x30);
	cfg[0] |= 1;				/* ROM enable (LE byte 0) */
	pwrite(cf, cfg, 4, 0x30);
	...					/* mmap 64 KiB, copy, munmap */
	cfg[0] &= ~1;
	pwrite(cf, cfg, 4, 0x30);
```

### 3.6.2 What the PROM holds above the FCode

Three objects sit at fixed offsets near the top of the 64 KiB image **[HW]**:

| PROM offset | Contents |
|---|---|
| `0xf1a0` | a copy of the 80-byte board header of [§3.4](#34-the-board-configuration-header-straps-at-bar1-0x32a0), followed by `00 00 00 4f` |
| `0xf200` | the factory DDR delay-tap table, 48 bytes ([§3.6.3](#363-the-factory-ddr-calibration-table)) |
| `0xf400` | the `0x800`-byte Sun FRUID container that the firmware's `s-fru-*` properties point at |

The container's one record of interest is the manufacturing record, whose fields — timestamp,
description, location, part and serial numbers, revision, short name — are laid out in
[§1.9.2](01-hardware-overview.md) with the values this board carries. The timestamp is a big-endian
`time_t` at `0xfb37`; the vendor tool prints the same instant in local time. The vendor's
"serial FRU image" call returns exactly the `0x800`-byte container **[VENDOR]**.

### 3.6.3 The factory DDR calibration table

The Solaris driver installs DDR delay timing from a table in this same PROM window rather than
measuring it. `jfb_setup_DDR_memory_timing` assembles six little-endian words byte by byte and
writes them to rasterizer registers `0x2064`–`0x2069` (BAR1 `0x8190`–`0x81a4`) under one routing,
then the second rasterizer's six under another, then restores the broadcast routing **[VENDOR]**:

Source addresses below are **BAR1** offsets inside the PROM window at BAR1 `0x10000`; the PROM
offset is the BAR1 offset minus `0x10000`.

```
routing 0x010F0101 (rasterizer 0):
  0x2064 <- LE32(BAR1 0x1F200)   0x2065 <- LE32(BAR1 0x1F204)
  0x2066 <- LE32(BAR1 0x1F210)   0x2067 <- LE32(BAR1 0x1F214)
  0x2068 <- LE32(BAR1 0x1F218)   0x2069 <- LE32(BAR1 0x1F21C)
routing 0x010F0202 (rasterizer 1, only if more than one):
  0x2064 <- LE32(BAR1 0x1F208)   0x2065 <- LE32(BAR1 0x1F20C)
  0x2066 <- LE32(BAR1 0x1F220)   0x2067 <- LE32(BAR1 0x1F224)
  0x2068 <- LE32(BAR1 0x1F228)   0x2069 <- LE32(BAR1 0x1F22C)
routing 0x010F01FF
```

The routine returns void and has no failure path: DDR cannot fail the vendor's machine start.
The x86 driver reads the identical 64 bytes at the identical offset with a `memcpy` and distributes
them to the identical registers, which is an independent cross-architecture confirmation of both
the table's location and the little-endian assembly **[VENDOR]**.

The table is where the binaries put it: PROM `0xf200`–`0xf22f` holds 48 bytes of taps, and
`LE32(0xf200)` = `0x16131412` is exactly what rasterizer 0's `0x2064` reads live — the boot firmware
installed this table **[HW]**. The FRU container at `0xf400` is a separate object `0x200` bytes
further on. The reference driver reads neither: it inherits the firmware's installation, and its
in-place recovery re-installs the taps it captured from the live registers at probe.

Registers `0x2064`–`0x2069` are per-byte-lane DDR delay-tap registers: **four 8-bit lane fields per
word**, each holding a tap in the range 0..63 **[VENDOR]**. The reference board reads
`0x2064 = 0x16131412` — the four byte-aligned taps `0x12`, `0x14`, `0x13`, `0x16`, exactly the shape
the vendor's own calibration algorithm produces **[HW]**.

---

## 3.7 The vendor initialisation sequence

### 3.7.1 The attach chain

```
ifb_attach
 └ ifb_pm_hw_init
    ├ PCI configuration space: command = (old & 0xfffc) | 2, 20 ms delay,
    │                          configuration dword 0x4c = 0, interrupt line = 0x09
    ├ ifb_hw_init
    │  └ jfb_init
    │     ├ jfb_get_config    (DetermineConfiguration3: read the board header, §3.4)
    │     ├ ProgramClocks3    (§3.7.2)
    │     └ Init3             (§3.7.3)
    └ per-pipe mode-set, multisample-link restore, CLUT (head 0 only),
      cursor shape, cursor colour
```
**[VENDOR]**

`ifb_hw_init` is *called by* `ifb_pm_hw_init`, not a sibling of it, and `ifb_pm_hw_init` is far more
than a configuration-space preamble: everything from the per-pipe mode-set down runs inside it after
the machine start returns. That nesting is what gives the vendor's warm re-init
([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)) its reach: calling `ifb_pm_hw_init` alone
re-runs the per-pipe mode-set, the multisample-link restore, the CLUT and the cursor, and re-runs
`jfb_init` as well whenever the saved power level is not already the running one **[VENDOR]**.
Nothing in the evidence names configuration dword `0x4c`, so it stays numeric.

Note what `ifb_pm_hw_init` does **not** do: neither vendor driver ever clears the memory-decode or
bus-master bits of the PCI command register **[VENDOR]**. The reference Linux driver deliberately
does clear bus mastering at probe ([§3.8.3](#383-aperture-eviction-mapping-and-the-bus-master-quiesce)) —
a divergence, and a considered one.

### 3.7.2 The clock program

`ProgramClocks3` establishes low power-up clocks, runs the SDRAM control sequence, programs bus
timing, configures the auxiliary PLLs and clock routing, then selects the runtime board clocks
**[VENDOR]**. On the reference board it programs a power-up staging pair of 50 MHz bus / 35 MHz
core before selecting the runtime 85/91 MHz, and takes the ICS9161 clock-generator branch (header
byte `0x32bb` bit 3 clear).

On that branch every clock change is three serial words into the clock generator — two frequency
words from the vendor's solver and a control word that is a literal apart from one bit — written
through a three-byte port at BAR1 `0x31a4`–`0x31ac` and a strobe at `0x3190`. The procedure and the
words this board needs follow the transcript below.

The SDRAM sequence has a shape worth recording because it is the only vendor loop that polls:

```
write CSR0 ; 8 x { 1 ms ; read ; require bit 25 (CBR event) ; write bit 25 }
write CSR1 ; write CSR2 ; write CSR0 ; 8 x { same }
write CSR3 ;                           8 x { same }
```

If a CBR event does not arrive the vendor prints "Did Not receive CBR Event during precharge" (or
"during mode set") and fails **[VENDOR]**. The last value written to `PY_SDRAMCSR` by either driver
is the literal `0x02000000`, not the configuration word — which is why a naive "does the register
read back what I wrote?" check can never pass ([§3.5.3](#353-directburst-memory-and-the-py_sdramcsr-readback-model)).

**The complete sequence for this board.** Every step below is `ProgramClocks3`'s, with the branch
this board's header selects and the values its configuration decoder computes from that header. The
reference driver's in-place recovery ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery))
runs this sequence on the reference board, through guarded accessors, and the board comes back
working — which is what proves the transcript, not just the decompilation **[VENDOR]** +
**[HW]**. "RMW" is a read-modify-write; "cfg" is PCI configuration space.

| # | Access | Value on this board, and the header field behind it |
|---|---|---|
| 1 | RMW `0x3184` | `\|= 3`, then `&= ~1` |
| 2 | cfg dword `0x4c` | `1`, then 1 µs |
| 3 | RMW `PY_DCSR` `0x3004`; RMW `PY_TBUSCTL` `0x3020` | `\|= 0x8000`; `\|= 0x00c00000` |
| 4 | RMW `0x3184` | `\|= 0x10` — only for device id `0x07a2` |
| 5 | RMW `0x31d0` | `&= ~1` — only when header `0x32ba` bit 6 is set; **clear on this board, so skipped** |
| 6 | RMW `0x3184` | `\|= 8` when header `0x32bb` bit 0 is set (it is), then `\|= 4` |
| 7 | RMW `PY_DCSR` | bits 13:8 = header `0x32cd & 0x3f` = `0x13` |
| 8 | `0x3198` | `2`, 1 ms, `3` — when header `0x32b9` bit 5 is clear (it is) |
| 9 | RMW `PY_DCSR`; cfg `0x4c`; RMW `PY_DCSR` | `&= ~0x8000`, 1 ms; `0`, 1 µs; `\|= 0x80000` |
| 10 | `PY_SDRAMCSR` `0x3008` | the SDRAM loop above with CSR0 `0x01000400`, CSR1 `0x00009000`, CSR2 `0x00908100`, CSR3 `0x00908023` ([§3.5.3](#353-directburst-memory-and-the-py_sdramcsr-readback-model)) |
| 11 | ICS9161 | power-up clocks: bus 50 MHz (word `0x002c82`), core 35 MHz (`0x61fcb3`), control `0xc90000` — see below |
| 12 | RMW `PY_TBUSCTL` | `(v & 0x08c0ffff) \| 0x22150000` (the staging timing `0x15`/`2`/`2`), then `&= ~0x00800000`, 1 ms, `&= ~0x00400000` |
| 13 | RMW `0x3184`; delay | `&= ~2`; 100 ms |
| 14 | `0x44b0`, strobe `0x44c0` | the auxiliary video-PLL word computed from header `0x32a7` (`0xb26728f8`); strobe `0x1000`, 10 µs, `0` — only with a shared video-PLL bank on a single-pipe board (both true) |
| 15 | `0x31a0`; delay | `0`; 10 ms |
| 16 | `CG_GSR` `0x8040`, then per Cougar *i* | `0x010f01ff`; then route `(0x101 << i) \| 0x010f0000` and write `CG_GCFG` `0x8058` = `0x00001001` (*i* = 0), `0x00010001` (*i* = 1); then route `0x010f01ff` |
| 17 | memory and auxiliary clocks | `0x6050` = `0x001b8233`, `0x40a0` = `0xaa57004e`, `0x44a0` = `0xaa67281d`, `0x6080` = `0x00138446`, `0x4090` = `0x101`, `0x4490` = `0x110`; then strobe `0x60c0` with `0x111`, 10 µs, `0`; 10 ms |
| 18 | RMW `PY_TBUSCTL`; RMW `0x3184`; RMW `PY_TBUSCTL` | `\|= 0x00c00000`; `\|= 1`; `(v & 0x08c0ffff) \| 0x24150000` (the runtime timing from header `0x32c0`/`0x32c2`) |
| 19 | ICS9161 | runtime bus 85 MHz (`0x01182f`), core still at 35 MHz (`0x61fcb3`), control `0xc91000` |
| 20 | RMW `0x31d0` | `\|= 1` — the same header condition as step 5; **skipped here** |
| 21 | RMW `PY_TBUSCTL`; RMW `0x3184`; delay | `&= ~0x00800000`, 1 ms, `&= ~0x00400000`; `&= ~1`; 11 ms |
| 22 | ICS9161 | runtime bus 85 MHz (`0x01182f`), runtime core 91 MHz (`0x610013`), control `0xc91000` |
| 23 | `CG_GSR`, `CG_VIDCLKCTRL` `0x80f4`, `0x44b0`, strobe `0x44c0` | `0x010f01ff`; `0`; the auxiliary PLL word again; `0x1000`, 10 µs, `0` (same condition as step 14) |
| 24 | delay | 100 ms |

The board-derived words in steps 14 and 17 are what the configuration decoder computes from the
header (§3.4); on a board that has been running they are also exactly what the registers hold, which
is how the recovery path obtains them — it snapshots them at probe and refuses to run if any of them
differs from the expected value.

**Programming the ICS9161.** Each "ICS9161" step writes three 24-bit words through the same port:
for each word, store its three bytes, low byte first, into `0x31a4`, `0x31a8` and `0x31ac`, reading
each back and failing on a mismatch; then write `1` to `0x3190`, poll until bit 0 clears (10 000 ×
1 µs), and fail if bit 1 is then set ("ICS9161 programming error") **[VENDOR]**. The first two words
are the frequency words the vendor's solver produces for the bus clock and the core clock; the
third is the control word `0xc90000`, ORed with `0x1000` when the bus-clock solution used the ×4
doubler — the only data-dependent bit. The three byte registers rest at `00 10 c9` on the reference
board **[HW]**, the runtime control word. The frequency-word solver itself is described with the
other generation's clock code in [§16.6.2](16-wildcat3-notes.md).

⚠ **`ProgramClocks3`'s very first hardware access is an unprotected read-modify-write of BAR1
`0x3184`** (`|= 3`), and the RHEL3 equivalent opens with the byte-identical statement. Neither uses
the vendor's own fault-protected accessors for it **[VENDOR]**. On the reference host that single
statement is the panic of [§3.2.1](#321-an-mmio-bus-error-is-a-panic-configuration-space-is-not) if
the aperture is poisoned. A replay must therefore prove the aperture answers first — the reference
recovery does two guarded reads before its first write — and should issue every access through
the guarded accessors.

The RHEL3 driver wraps the whole clock program in a **100-attempt retry loop** — positive evidence
that the sequence fails often enough to need one, and costless on x86 where a dead read returns
all-ones. That loop must not be transcribed to a platform where a dead read is a panic **[VENDOR]**.

### 3.7.3 The machine start

`Init3` starts the geometry processors and the rasterizers and installs the board-derived
rasterizer state: colour-mode descriptors and palette, `CG_TXTMEMCTRL`, `CG_FRMBUFMEMCTRL`,
`CG_RFRSHCTRL`, the two unnamed words `0x2058`/`0x2060`, video clock controls, and DDR timing
**[VENDOR]**. Its ordered write list, with the constants it uses on this board — in the address
expressions, `cbus` is the command-bus index and `tc` the geometry unit within it
([§2.7.1](02-register-map.md)):

| Step | Access | Value and note |
|---|---|---|
| arm the interrupt controller | `PY_CSR` (BAR1 `0x3000`) | `0x8e000000` — the enables for the board-level group, the routed subsystem group and the two DMA-completion sources. The RHEL3 kernel driver ORs the identical constant at IRQ install |
| DMA watermarks, framebuffer-port control | `PY_DHWM` `0x3068`, `PY_DTWM` `0x306c`, `PY_FBPCTL` `0x3010` | `0x00200020`, `0x00200020`, `0x40` |
| `PY_DCSR` read-modify-write | BAR1 `0x3004` | `(old & 0xdfffffff) \| 0x10000000` |
| FIFO pointers | `PY_PUTPTR` `0x302c`, `PY_GETPTR` `0x301c` | `0x00006000`, `0x00008000` |
| interlace control | BAR1 `0x31bc` | `0x40` |
| geometry-processor configuration | BAR1 `0x4040` if there is exactly one unit, else the broadcast `0x6040` | `0x05020802` for the single-unit case; otherwise `(unitsPerCBus − 1) \| (nCBuses − 1) << 4 \| 0x05020800`. This board has two units, one per CBus, so it takes the broadcast branch: `0x6040` = `0x05020810` |
| dummy read per unit | read BAR1 `0x4010 + cbus*0x400 + tc*0x100` | result stored and discarded, once for every `cbus` × `tc` — `0x4010` and `0x4410` here. The reads are the only ordering barrier between the configuration write and the start write |
| start all geometry processors | write the broadcast `0x6010` | `1` |
| per-unit readiness poll | read BAR1 `0x4010 + cbus*0x400 + tc*0x100` | poll bit 2 (idle), 1 µs per try, up to 1 000 000 tries per unit — `0x4010` and `0x4410` here |
| per-rasterizer configuration | route `0x010f0000 \| (0x101 << i)`, write `CG_GCFG` (BAR1 `0x8058`), then restore the broadcast `0x010f01ff` | `CGConfigXlate[total] \| CGConfigXlate[perPipe] << 4 \| (i % perPipe) << 8 \| ((i ? i : total) − 1) << 12 \| i << 16`, with `CGConfigXlate` = `{0,0,1,0,2,0,0,0,3}`: `0x00001011` and `0x00010111` here — not the `0x1001`/`0x10001` the clock program wrote |
| rasterizer restart | `CG_CSR` (BAR1 `0x8044`) | `1`, then poll bit 2 per rasterizer under the per-rasterizer routing |
| colour-mode descriptors | `CG_CLRMODECTRL0..3` (BAR1 `0x809c`–`0x80a8`) | `0x00160400`, `0x00160551`, `0x00160792`, `0x00160550` — the same four words the teardown restores ([§3.12](#312-shutdown-and-teardown-order)); what each encodes is [§4.5.1](04-display-and-modeset.md) |
| palette seed | `CG_PALETTE_INDEX` `0x80bc`, then `CG_PALETTE_DATA` `0x80c0` twice | `0`, then `0x3fffffff` and `0` |
| board-derived rasterizer state | `CG_RFRSHCTRL`, word `0x2060`, `CG_FRMBUFMEMCTRL`, word `0x2058`, `CG_TXTMEMCTRL` | the composed values of [§3.4.3](#343-derived-words-the-registers-the-header-composes), in that order |
| DDR timing | [§3.6.3](#363-the-factory-ddr-calibration-table) | unconditional, cannot fail |

The RHEL3 machine start runs the same sequence with a handful of different constants — `PY_CSR`
`0x88000000`, a differing `PY_DCSR` statement, `CG_CSR` `0x00100001` — and its own full ordered write
list is [§16.7](16-wildcat3-notes.md).

Two structural facts follow from this sequence and are used elsewhere in this document set.

**BAR1 `0x6000 + X` is the broadcast alias of the per-unit window `0x4000 + cbus*0x400 + tc*0x100 + X`**
([§2.7.2](02-register-map.md)). `Init3` itself proves it by using the two windows for the same
registers — `0x4040`/`0x6040` and `0x4010`/`0x6010` **[VENDOR]**. The only banks any vendor code
addresses individually are bank 0 (`0x4000`) and bank 1 (`0x4400`).

**Every store the machine start makes into the `0x6000` window is displaced** — `+0x10`, `+0x40` —
and there is no store to offset 0 of that window anywhere in the vendor code; the command FIFO is
fed by DMA instead **[VENDOR]**. That is precisely the boundary of the aperture rule in
[§3.14.4](#3144-the-one-write-that-poisons-the-aperture).

### 3.7.4 DDR timing: install the factory table, or run the eye scan

The two vendor drivers do opposite things, and the choice is a generation policy of the driver, not
a property of the silicon **[VENDOR]**:

| | Solaris `jfb_setup_DDR_memory_timing` | RHEL3 `WCSetupDDRMemoryTiming` |
|---|---|---|
| Method | install six words per rasterizer from the factory PROM table | live data-eye scan |
| Sweep | none | 64 delay taps per byte lane, over framebuffer, texture and DirectBurst apertures |
| Selection | — | build linked lists of contiguous passing windows, take the longest, place the sample point at `start + length * eye_percent/100` (30 % framebuffer, 33 % texture, 50 % DirectBurst) |
| Host memory | none | four buffers totalling 8.25 MiB |
| Failure | impossible — returns void | **hard, unretried abort of board initialisation**: no fallback timing, no default, and the early-exit paths leave every rasterizer in the test configuration |

**The RHEL3 driver does not support this board at all.** Its board table accepts device id `0x7a1`
(Wildcat III, subsystems `0x1040`/`0x1041`) and `0x7a3` (Wildcat 4, subsystems `0x1045`/`0x1046`);
`0x07a2` falls through to an "Unsupported bus controller" refusal and returns **[VENDOR]**. Every
policy that driver keys on generation — the scan-versus-install choice included — has therefore
never run on this board.

**A port should install, not scan.** The driver that ships on this device id installs; the factory
table is present; the live tap register already matches its shape; and the scan needs a dozen
engine-driving helpers running *before* the machine is fully started.

### 3.7.5 The suspend/resume pair, and its restore holes

The vendor's power-management pair is `jfb_shutdown_clocks` (suspend) and `jfb_restore_clocks` +
`ifb_pm_hw_init` (resume). Anyone porting a lifecycle should know its three asymmetries **[VENDOR]**:

| Register | What happens | Verdict |
|---|---|---|
| `CG_BUSPLLCTRL` (`0x2050`, BAR1 `0x8140`) | shutdown parks it at `0x001AC100`; **no code in that driver ever writes it again**, and there is no per-bank alias to fall back on | the one unconditional hole. Either the rasterizer restart reloads it from a strap (**[INFERRED]**, unprovable from the binary) or the vendor leaks it. Save and restore it explicitly |
| PY word `0xc0a` (BAR1 `0x3028`) | shutdown does a **plain 32-bit store** of `3` or `6`, destroying every other bit; the restore then clears bits 0..2, leaving 0 | save it verbatim. The x86 driver composes a full packed word for this register out of the board header; the Solaris driver has no producer for it at all |
| `0x31dc` / `0x31e0` | read 32 bits wide, saved and restored **8 bits** wide | not a data-loss bug: the upper 24 bits of this register group are not state at all ([§3.14.3](#3143-capture-twice-and-diff)). Save the full word anyway — it costs nothing |

⚠ The reference Linux driver implements **no** suspend/resume: its `pci_driver` structure in
`drm-wildcat/wildcat_main.c` registers only `probe`, `remove` and `shutdown`, and carries no power-
management operations at all. Everything in this section is derived from the vendor binaries, so
there is no reference implementation to copy; a port that needs system suspend must build the
save/restore list itself, starting from the freely-readable offsets in
[§3.14.2](#3142-read-only-from-an-allow-list).

The PLL data registers `+0xa0`/`+0xb0` *are* fully restored on this board, but through a different
address than the one that clobbered them: the shutdown parks them through the **broadcast** alias
(`0x60a0`/`0x60b0`) with the constant `0xA1000180`, and the resume restores them **per bank**
(`0x40a0`, `0x44a0`, `0x40b0`, `0x44b0`) **[VENDOR]**. The park constant decodes uniquely to
M=3, N=64, P1=P2=8 — the numerical minimum of the PLL encoder's domain
([§4.6.2](04-display-and-modeset.md)), far below the VCO floor the solver observes
([§4.6.3](04-display-and-modeset.md)), so it is a hard-coded park value and not a solver output
**[VENDOR]**; that its *purpose* is
"stop the PLL at its slowest setting" is **[INFERRED]**. The residual hole is narrow: the broadcast
write reaches every bank the `0x6000` window covers, while the bring-up writes only banks 0 and 1.

Register `0x31d8` is **not** touched by the suspend/resume pair — its only writers are the vendor's
power-margining ioctls — so it needs no restore and is useful only as a witness that a transaction
did not disturb it **[VENDOR]**.

The multisample link banks and the fast-clear registers *are* saved and restored, at full width,
by dedicated helpers **[VENDOR]**.

### 3.7.6 Warm re-initialisation and in-place recovery

**The vendor's warm re-init.** The vendor exposes a warm re-init to userland (`ifb_ioctl_reset`).
It is not a PCI reset and not a D-state change **[VENDOR]**:

```
invalidate microcode state (valid/ready/in-progress flags, version, pass-through flag)
bump the mode generation; per pipe, zero the saved multisample-link shadow
set the debug/quiesce flags; save the shared comm block; disable console output
if (flags & 0x10) == 0: wait for PIO-safe, and return the errno if it fails
ifb_pm_hw_init                 <-- no clock shutdown, no D-state change
clean the DMA queue; wake the vertical-retrace waiters; clear the quiesce flags
enable console output; if no live contexts: load the pass-through microcode,
                                            flush graphics, mark the microcode valid
```

Two properties make it the better model for a port than the suspend/resume pair:

- **It never calls the clock shutdown**, so none of the registers with restore holes in
  [§3.7.5](#375-the-suspendresume-pair-and-its-restore-holes) is ever written. A warm re-init
  modelled on it has no restore hole at all.
- It is gated on a quiescent system with **no live contexts**, and it skips its own drain because
  the flag it sets turns the wait off.

It also zeroes the saved multisample-link shadow *before* the re-init, so those banks are
unconditionally lost across it. Do not copy that; save them separately.

**In-place recovery in the reference driver.** `drm-wildcat/wildcat_recovery.c` turns the same
idea into wedge recovery, behind the module parameter `auto_recover` (default off). It applies only
to a wedge that leaves the registers answering — in practice a DMA transfer that never completes,
with the DMA control register stuck at `0x7` and the current and next control-block pointers equal
— and it needs the guarded accessors. At probe, with the board healthy, it reads and checks:

- the 80-byte board header, word for word, against the one this sequence was transcribed for;
- the board-derived clock words the replay will rewrite (`0x6050`, `0x6080`, `0x4090`, `0x4490`,
  `0x40a0`, `0x44a0`, `0x44b0`, plus `CG_RFRSHCTRL`, `0x8180`, `CG_FRMBUFMEMCTRL`, `0x8160`,
  `CG_TXTMEMCTRL` and `CG_VIDCLKCTRL`), refusing to arm if any differs from the expected value;
- each rasterizer's six DDR tap words, under that rasterizer's routing.

When the driver later latches a wedge, a worker:

1. waits until every client has released its GPU resources — textures, render targets, the
   scanout lease, the 3D context's owners — and returns `-EBUSY` until then, retrying when the last
   one closes;
2. refuses if anything else is bound to PCI function 1;
3. makes two guarded reads (`PY_DCSR` and `CG_CSR`) and stops if either faults — a poisoned
   aperture is never written;
4. stops the thermal worker, waits out the interrupt handler, clears bus mastering on both
   functions, and writes `WEDGED` into the breadcrumb;
5. replays `ProgramClocks3` (§3.7.2) and `Init3` (§3.7.3) through guarded accessors, re-installing
   the snapshotted DDR taps instead of reading the PROM;
6. discards the dead ring, invalidates every outstanding fence with `-EIO`, forgets the 3D context
   and the microcode state, re-enables interrupts and bus mastering, and clears the wedge latch;
7. reloads the microcode, restores the committed display and cursor state, re-plans the render
   target, and primes the first-use geometry context with an ordered flush before 2D resumes;
8. on success writes `ACTIVE` back into the breadcrumb; on any failure re-latches the wedge, clears
   bus mastering and leaves `WEDGED`.

Measured on the reference board **[HW]**: a deliberately induced DMA-timeout wedge (a 32-deep
scanout chain stuck at control `0x7`) was recovered in about two seconds with the kernel driver
still loaded and the machine never rebooted; fresh clients then passed a typed upload with pixel
readback (22/22), the native triangle test (23/23) and the 2D test (33/33). A client that held a
texture across the wedge deferred the reset until it closed; the second attempt then succeeded.
Restoring the firmware alone is not enough: uploads fail their pixel checks until the first-use
geometry context is re-established, which is why step 7 primes it **[HW]**.

What it does **not** cover: a poisoned aperture (step 3 refuses; the board needs a reboot), live
GPU resources (clients see `-EIO` and must reopen), and anything but the measured board — it
refuses unless subsystem `0x1044` with two rasterizers matches the expected header.

⚠ **Nothing may touch a BAR through a user mapping while the replay runs.** The worker waits for
the GPU resources it can see, but not for a process that mapped BAR0 or BAR1 itself — through
`/sys/bus/pci/devices/…/resourceN` or `/dev/mem`. While the clocks and SDRAM are being
reprogrammed the board answers no access, and a read in that window is a bus error the host
cannot recover from even when a *user* program issued it: the address is not main memory. Measured
with a diagnostic upload tool that kept reading its BAR0 mapping after the wedge:
`afsr 0000080005000000` "Bus error response from system bus", `afar 000007f708250100` = BAR0 +
`0x250100`, a user-space `TPC`, 133 ms after the recovery began — a kernel panic **[HW]**. The
driver has no way to take such a mapping away at recovery time: Linux revokes user mappings of
device memory only when a driver *claims* the region, and only with `CONFIG_IO_STRICT_DEVMEM`,
which sparc64 cannot enable (it depends on `STRICT_DEVMEM`, which needs a `devmem_is_allowed()`
the architecture does not provide). Claiming the BARs exclusively would instead refuse every user
mapping while the driver is bound, which also locks out every diagnostic tool. So the rule is on
the tools: stop reading the mapping once the driver reports a wedge.

Two steps of the transcript depend on the board header, and the reference replay reads both rather
than assuming them (`drm-wildcat/wildcat_reinit.h`). The geometry-processor configuration takes the
unit count from header `0x32a4 & 0xf`, one unit per CBus as the vendor does. So this board gets the
broadcast `0x6040` = `0x05020810`, and both `0x4010` and `0x4410` are read and polled (§3.7.3). Steps
5 and 20 run only when header `0x32ba` bit 6 is set, which on this board it is not (§3.7.2).

### 3.7.7 What is replayable, and what is not

| Leg | Replayable on a responsive board? | Note |
|---|---|---|
| Configuration-space preamble | yes | config space never faults ([§3.2.1](#321-an-mmio-bus-error-is-a-panic-configuration-space-is-not)) |
| Clock program | **yes, measured** | the complete transcript for this board is §3.7.2; the frequency-word solver for other boards is the vendor's, [§16.6.2](16-wildcat3-notes.md) |
| Machine start | **yes, measured** | §3.7.3; the unit and rasterizer counts come from the header (§3.4) |
| DDR timing | yes | install the factory table, [§3.6.3](#363-the-factory-ddr-calibration-table), or re-install the taps read from a healthy board |
| Mode-set | yes | fully reconstructed, [chapter 4](04-display-and-modeset.md) |
| Microcode and first-use context | yes | [chapter 7](07-tomcat-microcode.md); the first-use context must be primed again before 2D or uploads are trusted |
| Any of it on a **poisoned** aperture | **no** | the first access is a bus error; probe with a guarded read first, and reboot instead |

A warm re-initialisation is a lifecycle transaction on a board whose registers answer. It is not a
cure for a poisoned aperture, and attempting it there with ordinary accesses has killed a machine.

## 3.8 The reference probe, step by step

### 3.8.1 The ordered step list

The order is fixed by safety, not convenience (`drm-wildcat/wildcat_main.c`,
`wildcat_pci_probe()`):

| # | Step | Why here |
|---|---|---|
| 1 | refuse any PCI function but 0 | |
| 2 | **configuration-space preflight** | before the device is enabled and before anything is mapped |
| 3 | enable the device | |
| 4 | evict whatever owns the framebuffer aperture | a firmware simple-framebuffer or an in-tree framebuffer driver for the same device |
| 5 | allocate the DRM device, map BAR1 and BAR0 | |
| 6 | **clear PCI bus mastering** | before allocating any object whose address a stale control block could corrupt |
| 7 | **write the breadcrumb** | immediately before the first MMIO |
| 8 | **first MMIO**: zero four DMA registers, read one back | a quiesce, chosen deliberately |
| 9 | read the four straps; refuse implausible values | [§3.4.4](#344-what-a-minimal-port-must-read) |
| 10 | compute the three routing words and the texture wrap point | [§3.8.5](#385-routing-words) |
| 11 | allocate the staging buffer for the scanout path | |
| 12 | register the two bit-banged I2C buses; probe the sensor | soft-fail |
| 13 | DMA and IRQ setup | soft-fails into programmed-I/O only |
| 14 | reset the 3D context; build the texture pool; capture the recovery snapshot | the snapshot only when `auto_recover=1` and the guarded accessors exist ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)) |
| 15 | mode configuration, connector, display pipe | |
| 16 | vblank init — only if an IRQ was obtained | |
| 17 | cursor plane; debugfs; register the DRM device; the `mem_info_vram_total`/`_used` sysfs attributes | the attributes are informational and soft-fail |
| 18 | fbdev/console emulation, unless disabled | this is what sets the first mode |
| 19 | DMA self-tests (optional), **then microcode**, then the warm-up | [§3.8.7](#387-ordering-microcode-loads-after-the-first-mode-set) |
| 20 | start the thermal monitor; arm in-place recovery | the monitor needs the IRQ if interrupt delivery is wanted; recovery arms only if step 14 captured a snapshot |

### 3.8.2 Preflight in configuration space only

```c
static int wc_pci_preflight(struct pci_dev *pdev)
{
	u32 vid = 0xffffffff, cmdsts = 0xffffffff;
	u8 mark;

	if (pci_read_config_dword(pdev, PCI_VENDOR_ID, &vid) ||
	    vid == 0xffffffff) {
		dev_err(&pdev->dev,
			"preflight: device does not answer PCI config space; refusing\n");
		return -ENODEV;
	}
	(void)pci_read_config_dword(pdev, PCI_COMMAND, &cmdsts);
	mark = wc_mark_read(pdev);
	dev_info(&pdev->dev,
		 "preflight: id %08x, cmd/status %08x, breadcrumb %02x\n",
		 vid, cmdsts, mark);
	...
	if (mark != WC_MARK_ACTIVE && mark != WC_MARK_WEDGED)
		return 0;
	...						/* refuse, see §3.14.5 */
}
```

The latched PCI error status bits are **logged and never gated on**: firmware probing can
legitimately leave them set, and the host bridge's own code notes that excessive retries may not be
visible in configuration status at all. Diagnosis only.

### 3.8.3 Aperture eviction, mapping, and the bus-master quiesce

Something else may own the framebuffer aperture when the driver binds — the firmware's
simple-framebuffer, or an in-tree framebuffer driver matching the same device. Evict it before
mapping.

Bus mastering is then cleared, and this is not cosmetic:

```c
	/* OpenBoot leaves PCI bus mastering enabled and a warm reboot does not
	 * reliably reset the Wildcat DMA block.  Kill any inherited command
	 * before allocating objects whose addresses a stale CB could corrupt.
	 * wc_dma_init() explicitly restores PCI MASTER when DMA is requested. */
	pci_clear_master(pdev);
```

The DMA setup re-enables it explicitly, and must: the firmware happens to leave mastering on at
cold boot, so a first load works without it, but the driver-model teardown clears mastering on
unload and enabling the device again does not restore it — a reloaded driver's DMA silently times
out otherwise **[HW]**.

### 3.8.4 The first MMIO writes

```c
	wc_mark_write(pdev, WC_MARK_ACTIVE);
	writel(0, wc->regs + WC_DMA_CTRL);	/* 0x3040 */
	writel(0, wc->regs + WC_DMA_NEXTCB);	/* 0x3048 */
	writel(0, wc->regs + WC_DMA_CURCB);	/* 0x3044 */
	writel(0, wc->regs + WC_DMA_STATUS1);	/* 0x3050 */
	readl(wc->regs + WC_DMA_CTRL);
```

Three properties: it is a **quiesce** (the DMA block is the one unit that can be following a stale
control block into host memory); it touches only offsets with a long history of successful access;
and it is preceded by the breadcrumb write, so from this instant on a failure that leaves the
aperture poisoned is indistinguishable from a wedge and the next load refuses rather than panicking.

### 3.8.5 Routing words

The three subsystem-routing words are computed exactly as the vendor computes them for pipe 0
**[VENDOR]**:

```c
	mask = (1u << wc->num_cougars) - 1;
	wc->gsr_main  = (1u << 8) | 0x10f0000 | mask;
	wc->gsr_load  = 0x101 | 0x10f0000;
	wc->gsr_slave = wc->num_cougars >= 2 ?
			((mask & ~1u) | 0x200) | 0x10f0000 : 0;
```

On a two-rasterizer single-pipe board that is `0x010f0103` / `0x010f0101` / `0x010f0202`, and the
fresh-boot value of `CG_GSR` (BAR1 `0x8040`) is `0x010f0103` **[HW]** — so the driver's resting
routing is the firmware's.

The vendor's own pipe count is **1** on this board: it is set unconditionally at attach, and the
configuration routine leaves it at 1 for a two-rasterizer board **[VENDOR]**. The "slave" routing
therefore brings up the **second rasterizer of one head**, not a second display head. This matters
for interrupts ([§3.9.4](#394-the-superset-invariant-and-the-parked-routing-storm)).

### 3.8.6 The soft-fail policy

Everything optional soft-fails, because a dead convenience must not cost the display:

| Subsystem | Failure behaviour |
|---|---|
| sensor I2C bus | warn; no hwmon, no thermal interrupt |
| DDC I2C bus | warn; no EDID, connector falls back to a generic mode list |
| no LM75 answer | informational; no hwmon channel |
| no PCI IRQ, IRQ request fails, no 32-bit DMA mask, coherent allocation fails | warn; DMA disabled, programmed I/O only |
| scanout ring allocation fails | warn; synchronous per-strip DMA fallback |
| microcode absent or malformed | informational; the driver works without geometry, and raw 2D-over-DMA stays blocked |

Only two *device-specific* checks are hard failures: an unmapped BAR, and implausible straps. The
rest of the failure surface is the ordinary driver-model kind, and every one of these aborts the
bind with its error: a PCI function other than 0, a refused configuration-space preflight (the
device silent, or a breadcrumb refusal), the device enable, the aperture eviction, the DRM device
allocation, the scanout staging-buffer or 8bpp scratch allocation, and each DRM object and
registration step — mode-configuration init, connector init, display-pipe init, vblank init and the
device registration. A port should build those error paths before it builds the optional ones.

### 3.8.7 Ordering: microcode loads after the first mode-set

```c
	if (!param_nofbdev)
		drm_fbdev_shmem_setup(dev, 0);
	...
	/* Probe-time DMA self-tests (see param_dmatest). The FIFO test needs
	 * the initial fbdev modeset to have run (stride_px/buf0 valid) AND
	 * the Tomcat microcode (a DMA'd command stream dies in the ucode-less
	 * geometry stage — hw-observed), so ucode loads in between. */
	if (wc->dma_ok && param_dmatest >= 1)
		wc_dma_fence_test(wc);
	wc_ucode_load(wc);
	if (wc->dma_ok && !wc->raw_dma_blocked)
		wc_dma_warmup(wc);
```

Two constraints produce this order **[HW]**:

1. The DMA self-tests that touch the framebuffer need a valid stride and scanout base, which only
   exist once a mode has been set. With console emulation enabled, that happens when fbdev sets its
   mode; with `nofbdev=1` nothing sets a mode until a client does.
2. A DMA'd command stream passes through the geometry stage, and with no microcode resident it is
   consumed and nothing reaches the rasterizers. Programmed I/O into the FIFO window bypasses the
   geometry processor, which is why the 2D console never needed microcode.

Until the upload succeeds, `raw_dma_blocked` is set and every raw-DMA producer in the driver checks
it. Container format and upload protocol are [chapter 7](07-tomcat-microcode.md).

### 3.8.8 What the driver publishes about the board

A client should ask rather than assume — several capabilities depend on the microcode mode, the
rasterizer count and the scanout format. `DRM_IOCTL_WILDCAT_GET_INFO` (`drm-wildcat/wildcat_drm.h`)
returns:

| Field | Source |
|---|---|
| `abi_major` / `abi_minor` | compile-time |
| `pci_device_id`, `pci_subsystem_vendor`, `pci_subsystem_device` | configuration space |
| `num_cougars` | strap `0x32a4` |
| `firmware_mode`, `firmware_version`, `resident_group_a`, `resident_group_b` | microcode upload state |
| `vram_bytes` | `pci_resource_len(pdev, 0)` — the BAR0 aperture |
| `tex_pool_bytes` | the addressable texture pool, **not** the fitted size ([§3.5.2](#352-texture-memory-per-rasterizer-and-mirrored)) |
| `max_command_bytes`, `max_texture_bytes` | kernel-side limits; userspace must not hardcode them |
| `features` | a bitmap gated on DMA, ring, microcode mode, rasterizer count, truecolor scanout, and the wedge latch |

The ioctl is strict on entry: `size` must equal the structure size and every reserved field
(including the output-only `max_texture_bytes`) must be zero, which is what makes adding fields
safe.

---

## 3.9 Interrupts

### 3.9.1 `PY_CSR`: sources, enables, summary bit

`PY_CSR` at BAR1 `0x3000` is the interrupt controller. The name and every bit name below come from
the RHEL3 kernel driver's own register dump `WCReadProcRegisters`, which reads Python word `0xc00`
and prints it as `PY_CSR:` **[VENDOR]**.

- Bits **31:24** are the per-source **enables**, and `enable = status << 8`.
- Bit **7** is the "interrupt asserted" summary (vendor `INT_ACTIVE`) — the shared-line ownership
  test.
- Bits **23:16** are the status bits.

| Status bit | Vendor name | Meaning |
|---|---|---|
| `0x00000004` | `GE_RST` | graphics-engine reset — **a name only**, see [§3.14.7](#3147-what-must-never-be-done) |
| `0x00000080` | `INT_ACTIVE` | interrupt asserted (summary) |
| `0x00000100` | — | unexpected PCI clock stop |
| `0x00010000` | `INT_BUS_ERROR` | PCI bus error |
| `0x00020000` | `INT_DMA_END_CB` | DMA end of control block |
| `0x00040000` | `INT_DMA_END_LINK` | DMA end of link |
| `0x00080000` | `INT_COUGAR` | routed subsystem group ([§3.9.3](#393-the-routed-subsystem-group-and-its-leaf)) |
| `0x00100000` | `INT_FIFO_OVERFLOW` | input FIFO overflow |
| `0x00200000` | `INT_FIFO_UNDERFLOW` | output FIFO underflow |
| `0x00400000` | `INT_DB_ERROR` | DirectBurst memory error |
| `0x00800000` | `INT_TOMCAT` | the board-level group; the Solaris driver's thermal and flat-panel leaves hang off it ([§3.10](#310-the-thermal-guard)) |

The vendor's machine start arms `PY_CSR = 0x8e000000` — the enables for `INT_TOMCAT`,
`INT_COUGAR`, `INT_DMA_END_LINK` and `INT_DMA_END_CB` — and the RHEL3 kernel driver ORs the
identical constant at IRQ install **[VENDOR]**. The reference Linux driver reaches the same value
independently, by demand-arming, and that is what the register reads while it is loaded; with the
module unloaded `PY_CSR` reads `0x00000000`, so **every enable bit on this board is software's**
**[HW]**. That is also a bound on how far the boot firmware's bring-up goes: it leaves every
board-derived clock and DRAM value programmed
([§3.4.3](#343-derived-words-the-registers-the-header-composes)) but leaves the interrupt enables
clear, so what it runs is not a complete `Init3`.

The single computer of the enable byte is worth copying verbatim — every site that writes the
enable byte must go through one function, or it will silently drop a demand-armed source it does
not know about (`drm-wildcat/wildcat_dma.c`):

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

### 3.9.2 Acknowledgement: what is write-1-to-clear, and what is not decidable

Only status bits **16..18 and 20..22** are evidenced write-1-to-clear: the vendor's DMA handler
acknowledges exactly the mask `0x00770000` by writing those bits back as 1 **[VENDOR]**.

Bits **19** (`INT_COUGAR`) and **23** (`INT_TOMCAT`) are deliberately excluded from that mask, and
for both the vendor services the second-level **leaf** instead. Whether either is write-1-to-clear
in silicon cannot be read off the binaries. The reference driver's acknowledgement mask is
`WC_INTR_ACK_MASK` = `0x00ffffff`, so it writes back every status bit it *observed* set anywhere in
bits 0..23 — never a bit it did not see set — on the theory that a write to a non-write-1-to-clear
bit is inert. On a healthy board only bits 16..23 are ever set, so in practice that is bits 16..23;
bit 2 (`GE_RST`) reads 0 and is therefore written back as 0, not skipped
([§3.14.7](#3147-what-must-never-be-done)). The thermal path does not rely on the theory either way
— it masks the source and defers.

`INT_COUGAR` is **level-driven**, proven by an exhaustive negative plus the fact that the vendor
driver ships: no ordinary vendor path ever writes it back as a 1, yet it does not livelock; and
when the vendor cannot service the leaf it **masks the enable and retries 10 ms later**, which is
the remedy for a level source, not for a latched one **[VENDOR]**.

### 3.9.3 The routed subsystem group and its leaf

The second-level leaf of `INT_COUGAR` is the per-rasterizer status register `CG_CSR` (`0x2011`,
BAR1 `0x8044`):

| Bit | Meaning | Semantics |
|---|---|---|
| `0x00010000` | vertical-retrace enable | plain level enable |
| `0x01000000` | vertical-retrace pending | write 1 to clear |
| `0x10000000` | paused-DMA indication | write 1 to clear |
| `0x007f000b` | surrounding bits both drivers preserve across an acknowledgement | — |

**[VENDOR]**. The preserve mask is the identical constant in the vendor and in the reference driver
(`WC_STATUS_KEEP`).

Access to that leaf is **routed**: the low byte of `CG_GSR` is a per-rasterizer select, and the
vendor *builds* the word that way (`main = ... | mask`, `slave = ((2^n − 2) | 0x200)`, all = `0x1ff`)
**[VENDOR]**. That the low byte is specifically a *write-enable* is **[INFERRED]**; the invariant
below needs only "different low bytes address different rasterizer sets", which the formula proves.

A routing write also strobes the dog-track timing register (`0x2033`, BAR1 `0x80cc`) ten times —
read, write back — whenever the `0xff00` field of the routing word changes. The reference driver
reproduces this (`drm-wildcat/wildcat_modeset.c`, `wc_write_gsr()`), and so does the userspace
register tool.

### 3.9.4 The superset invariant, and the parked-routing storm

> **The routing in force at the acknowledgement must write-enable a superset of the rasterizers
> write-enabled at the arm.**

| Case | Arm routing → set | Ack routing → set | Safe? |
|---|---|---|---|
| vendor, ordinary pass | `0x010f0101` → {C0} | `0x010f0101` → {C0} | yes |
| vendor, deferred palette/colour-mode pass | `0x010f0101` → {C0} | `0x010f0103` → {C0,C1} | yes |
| reference driver, production | `0x010f0103` → {C0,C1} | `0x010f0103` | yes |
| routing parked on one rasterizer with the source armed | `0x010f0103` → {C0,C1} | `0x010f0101` → {C0} | **no** |

**[VENDOR]** for the first two rows, **[HW]** for the last two.

The vendor is *not* immune because it iterates per pipe — on this board that loop runs once and
installs the single-rasterizer routing, one of the two words that storms. It is immune because it
**arms under the same word it acknowledges under** **[VENDOR]**.

Violating the invariant is measurable and severe: with the routing parked on one rasterizer while
both had the retrace enable set, the line took **11,280,843 interrupts in 5 s** (about 2.26 M/s)
with `PY_CSR` reading `0x8e080080` — the routed-subsystem status bit set and every error bit clear.
Restoring the two-rasterizer routing acknowledged both leaves in one write and stopped it instantly
**[HW]**.

Two further vendor behaviours, recorded so nobody copies them: the vendor's own "clear pending
retrace" routine is defective — its disarm branch writes a mask that still contains the enable bit,
so the enable survives and its only caller never actually disarms; and the vendor leaves the
routing parked on the last pipe's load word when its handler returns, with nothing to restore it
**[VENDOR]**.

The vendor serialises everything that touches the routing with **one interrupt-blocking driver
mutex**, created with the interrupt block cookie, held across its whole handler and taken by every
routing writer **[VENDOR]**. That is its GSR lock. The reference driver has no single lock with
that coverage and relies instead on ordering plus the park primitive below.

### 3.9.5 Parking the routing safely

The remedy is to mask the source **before** the routing narrows, and to acknowledge the leaf
**after** the routing is restored (`drm-wildcat/wildcat_modeset.c`):

```c
void wc_gsr_park(struct wildcat_device *wc, u32 route)
{
	unsigned long flags;

	spin_lock_irqsave(&wc->irq_lock, flags);
	if (!wc->gsr_park_depth++)
		wc->gsr_park_saved = readl(wc->regs + WC_CG_GSR);
	wc_intr_rearm(wc);		/* drops WC_INTR_SUBSYS, keeps the rest */
	wc_write_gsr(wc, route);
	spin_unlock_irqrestore(&wc->irq_lock, flags);
}

void wc_gsr_unpark(struct wildcat_device *wc)
{
	...
	if (--wc->gsr_park_depth)
		goto out;
	wc_write_gsr(wc, wc->gsr_park_saved);
	csr = readl(wc->regs + WC_STATUS);
	ack = (csr & WC_STATUS_KEEP) | WC_STATUS_VRT_PEND;
	if (wc->vblank_irq_enabled || wc->swap_vrt_armed)
		ack |= WC_STATUS_VRT_EN;
	if (csr & WC_STATUS_PAUSE_PEND)		/* only W1C what is actually set */
		ack |= WC_STATUS_PAUSE_PEND;
	writel(ack, wc->regs + WC_STATUS);
	readl(wc->regs + WC_STATUS);		/* posted-write flush */
	wc->subsys_stormed = false;		/* a deliberate re-arm clears the latch */
	wc_intr_rearm(wc);
	...
}
```

Parks nest and only the outermost restores. The masking goes through the single enable-mask
computer, so a park cannot clobber a thermal or DMA enable it does not know about. The broadcast
routing `0x010f01ff` is a superset of everything and needs no masking, though using the helper
there costs nothing.

The routing writer also carries a backstop that fires if any caller narrows the routing while the
source is armed:

```c
	if (!wc->gsr_park_depth &&
	    (wc_intr_enable_mask(wc) & WC_INTR_EN(WC_INTR_SUBSYS)) &&
	    ((wc->gsr_main & 0xffu) & ~(val & 0xffu)))
		drm_WARN_ONCE(&wc->drm, true,
			      "GSR %08x drops cougar(s) %02x with the routed subsystem IRQ armed\n",
			      val, (wc->gsr_main & 0xffu) & ~(val & 0xffu));
```

A mode-set is the other place the routing narrows; the display path keeps the source masked for its
whole duration by disabling vblank and disarming the retrace before the pipe is touched
([chapter 4](04-display-and-modeset.md)).

### 3.9.6 Bounding a leaf you cannot reach

A level source with nothing pending in the reachable leaf is the signature of an armed leaf on a
rasterizer the current routing does not write-enable. The handler bounds it: after
`WC_SUBSYS_NOLEAF_MAX` = **1024** consecutive acknowledgements that find no leaf, it masks the
source, names the offending routing word in the log, and reports it in the state file. Any
deliberate re-arm clears the latch. 1024 acknowledgements is about **450 µs** of livelock at the
2.26 M interrupts/s measured in
[§3.9.4](#394-the-superset-invariant-and-the-parked-routing-storm), and cannot be reached with a sane
routing, where every edge carries a leaf bit.

Recovery was proved: after re-arming, the driver took 120 consecutive hardware vertical blanks at
60.338 Hz **[HW]**.

### 3.9.7 The handler

`drm-wildcat/wildcat_dma.c`, `wc_irq()`, in order:

1. **Wedge short-circuit.** If the engine is already marked wedged, return "not mine" immediately
   without reading anything. A wedged board can stop answering MMIO, the shared line keeps firing
   for the other device on it, and a register read from the handler has taken the fatal bus error
   **[HW]**.
2. Read `PY_CSR`. **"Ours"** = any status bit in `0x00ff0000` **or** the summary bit `0x80`.
   Gating on the summary bit alone was too strict — DMA-done did not reliably set it.
3. If the routed subsystem bit is set — and an engine texture copy has not deferred that source
   ([§11.14.6](11-textures.md)) — read the leaf with a **guarded** read where the platform offers
   one. If that read faults, latch the wedge, mask every board source with a guarded store to
   `PY_CSR` ([§2.15.5](02-register-map.md)) and return; otherwise build the acknowledgement out of
   the preserve mask plus whichever of the retrace-enable, retrace-pending and paused bits apply,
   service the vblank — including releasing a swap held for this retrace
   ([§12.4](12-buffers-and-presentation.md)) — apply the no-leaf bound, then write the leaf
   acknowledgement and read it back (guarded again).
4. If the board-level group bit is set: dispatch the thermal leaf handler. **Before** the top-level
   acknowledgement, because that write is what installs the updated enable byte.
5. Write `(status & WC_INTR_ACK_MASK) | wc_intr_enable_mask(wc)` — acknowledge every top-level
   status bit seen, preserve the demand enables — and read back to flush the posted write.
6. If a DMA-group bit is set: reap the ring and complete the synchronous waiter.

Interrupt setup itself is four lines at the end of `wc_dma_init()`: acknowledge anything stale by
writing back the low 24 bits, then install the enable mask, then read back.

### 3.9.8 Steady state

On the reference board with a mode set and no client work, the only interrupt source is the
vertical retrace: **301 interrupts in 5 s at 60.2 Hz**, one per vertical blank, with `PY_CSR`
reading `0x8e000000` — enables only, no latched status **[HW]**. Anything else is a defect worth
chasing.

---

## 3.10 The thermal guard

### 3.10.1 The sensor bus and the LM75

The guard has two delivery modes, chosen by the `thermal_irq` module parameter: `1` (the default)
is the interrupt-driven path described below, `0` the 1 Hz poll it replaced. The parameter table is
[§13.2.3](13-linux-reference-drivers.md).

Two bit-banged I2C buses hang off general-purpose register bits **[HW]**:

| Bus | BAR1 | Idle value |
|---|---|---|
| board sensor (LM75) | `0x31e4` | `0xcf` |
| monitor DDC | `0x31b0` | — |

Within one nibble the layout is: **drive** SDA bit 0, SCL bit 1 (a written 1 releases the line);
**sense** SDA bit 2, SCL bit 3 **[VENDOR]** + **[HW]**. On the **DDC** register `0x31b0` that nibble
repeats per head — head 0 uses bits [3:0], head 1 bits [7:4] **[VENDOR]**. On the **sensor** register
`0x31e4` there is only one bus, in bits [3:0]; bits 4 and 5 are not I2C at all
([§3.10.2](#3102-the-vendor-arm-transaction-and-the-gate-bit)). The reference driver therefore
registers **both** buses with a shift of 0.
The vendor writes a bare 32-bit store of a two-bit value, so **every I2C edge zeroes the rest of
the register** — which is the single most important fact about this bus
([§3.10.4](#3104-the-sticky-gate-bit)).

The sensor is an LM75 at 7-bit address `0x48`. Register map, as the vendor addresses it
**[VENDOR]**:

| Register | Contents | Width |
|---|---|---|
| 0 | temperature | s16, top 9 bits significant, 0.5 °C per LSB |
| 1 | configuration | u8 |
| 2 | hysteresis setpoint (`T_hyst`) | s16, same encoding |
| 3 | overtemperature setpoint (`T_os`) | s16, same encoding |

```c
	*mdeg = ((s16)(out[0] << 8 | out[1]) >> 7) * 500;
```

The reference driver wraps both buses in the kernel's bit-banging I2C algorithm so the host does
the protocol, at 5 µs per edge (about 100 kHz, DDC-safe). It registers **clock sensing on the DDC
bus only**: the vendor never senses clock on the sensor bus, so the adapter's self-test is not
gambled on an unproven bit; DDC provably senses it, because clock stretching is real there.

### 3.10.2 The vendor arm transaction, and the gate bit

`jfb_thermal_arm` writes, in this order **[VENDOR]**:

| # | Action | Value |
|---|---|---|
| 1 | LM75 register 2, hysteresis setpoint | `0x4100` = 65.0 °C |
| 2 | LM75 register 3, overtemperature setpoint | `0x4600` = 70.0 °C |
| 3 | LM75 register 1, configuration | `0x02` |
| 4 | LM75 register 1, **read, result discarded** | releases a latched pin |
| 5 | sensor register `0x31e4` `\|= 0x20` | the gate bit |
| 6 | `PY_CSR`, conditionally set the board-level enable | only if not already set |

**The order matters.** Because every bit-bang write zeroes bit 5, the gate can only be set *after*
all LM75 traffic — and the vendor never redoes it afterwards.

Two bits of that register are not I2C **[VENDOR]**:

- **Bit 4** is the LM75's overtemperature pin as seen by the graphics chip: a read-only level, and
  the leaf that discriminates a thermal event inside the shared board-level group. The vendor never
  writes it, and derives detect-versus-clear from a *software* flag instead — a scheme that
  desynchronises permanently on one missed edge. Do not build an edge detector on this bit.
- **Bit 5** is a **writable gate**. With no driver loaded the register read `0xcf`, a write of
  `0xef` read back `0xef`, and a restore returned it to `0xcf` **[HW]**. This closes the question of
  whether the vendor's arm bit does anything, and it makes the vendor driver measurably defective on
  this point: its first thermal interrupt reads the sensor, which bit-bangs the register, which
  clears its own gate. Exactly one "detected" message can ever print and "cleared" never can.

Configuration value `0x02` selects the LM75's **interrupt (latching) mode**: the overtemperature
pin latches on a trip and is released by reading any register. The bit *meanings* are from the
device datasheet, not from the binary — the binary proves only the value **[INFERRED]** — and this
is the single most load-bearing datasheet-sourced fact in the port, because latching mode is what
makes mask-and-defer safe.

### 3.10.3 Why the port masks and defers instead of servicing

One arm transaction costs **430 register writes, 163 reads and 708 µs of programmed delay**; one
temperature read is about 237 µs of busy-wait and ~210 uncached register accesses, worst case
around 870 µs with retries and bus resets **[VENDOR]**. The vendor can afford that inside its
handler because it runs as a blockable interrupt *thread* and its sensor lock is an adaptive mutex.
A Linux hard interrupt handler cannot: the host I2C layer takes a sleeping lock.

So the hard handler does three things and nothing else (`drm-wildcat/wildcat_i2c.c`,
`wc_thermal_irq()`): discriminate on the leaf; if the leaf is ours, drop our enable and mark the
work owed; schedule the worker. The worker's sensor read is simultaneously the measurement and the
acknowledgement, and it re-arms **only once the leaf reads clear**.

On a shared line that is not optional — masking is the only thing that bounds a source the handler
cannot clear.

### 3.10.4 The sticky gate bit

Because a bare drive write would zero the gate, the reference driver keeps it in a **sticky mask**
OR'd into every drive write, rather than doing a read-modify-write per edge
(`drm-wildcat/wildcat_kms.h`, `struct wc_i2c_bus`; `drm-wildcat/wildcat_i2c.c`):

```c
static void wc_i2c_write(struct wc_i2c_bus *bus)
{
	writel((bus->out << bus->shift) | bus->sticky, bus->ctl);
}
```

`sticky` is written only under the I2C core's adapter lock, or before the adapter is registered, and
the interrupt handler never touches it. Arm and disarm take the adapter lock explicitly so they
cannot race a transaction's own write of the same register. Costing no MMIO read per edge, it also
cannot pick up the read-only sense bits.

### 3.10.5 Arm, disarm, and restoring the firmware's thresholds

Unlike the vendor, the port **saves what it displaces** (`drm-wildcat/wildcat_i2c.c`,
`wc_thermal_irq_arm()`):

```c
	ret = wc_lm75_read16(bus, WC_LM75_REG_TOS, &tos);
	if (!ret)
		ret = wc_lm75_read16(bus, WC_LM75_REG_THYST, &thyst);
	if (!ret)
		ret = wc_lm75_read8(bus, WC_LM75_REG_CONF, &conf);
	...					/* on failure: stay in polled mode */
	ret = wc_lm75_write16(bus, WC_LM75_REG_THYST, WC_LM75_THYST_RAW);
	if (!ret)
		ret = wc_lm75_write16(bus, WC_LM75_REG_TOS, WC_LM75_TOS_RAW);
	if (!ret)
		ret = wc_lm75_write8(bus, WC_LM75_REG_CONF, WC_LM75_CONF_ARM);
	if (ret) {
		/* An earlier write in the sequence may have landed, leaving the
		 * sensor with our T_hyst against the firmware's T_os.  Nothing
		 * else will ever undo it. */
		wc_lm75_write16(bus, WC_LM75_REG_THYST, wc->thermal_saved_thyst);
		wc_lm75_write16(bus, WC_LM75_REG_TOS, wc->thermal_saved_tos);
		wc_lm75_write8(bus, WC_LM75_REG_CONF, wc->thermal_saved_conf);
		wc->thermal_regs_saved = false;
		return ret;
	}
	i2c_lock_bus(&bus->adap, I2C_LOCK_ROOT_ADAPTER);
	bus->sticky |= WC_I2C_SENSOR_INT_EN;
	writel((bus->out << bus->shift) | bus->sticky, bus->ctl);
	i2c_unlock_bus(&bus->adap, I2C_LOCK_ROOT_ADAPTER);
```

Three details are load-bearing. The three reads come first and are the *only* record of what the
firmware had programmed. The rollback fires only when a write **after the first one** fails — a
failure of the very first write leaves the sensor untouched, but a failure of the second or third
leaves this driver's `T_hyst` standing against the firmware's `T_os`, and nothing else in the system
would ever undo that. And the gate bit goes in under the I2C adapter lock, so it cannot race a
transaction's own write of the same register; the interrupt enable is armed afterwards under the
interrupt lock, through the single enable-mask computer of
[§3.9.1](#391-py_csr-sources-enables-summary-bit).

`wc_thermal_irq_disarm()` runs the reverse order: drop the enable first (the line may be shared and
still live), cancel the worker, clear the gate bit under the adapter lock, restore the saved
thresholds.

The vendor's disarm, for contrast, is three instructions: clear bit 5. It does not shut the sensor
down, does not clear the interrupt enable, and does not restore the thresholds — so a vendor attach
permanently overwrites whatever the firmware had programmed **[VENDOR]**.

### 3.10.6 Trip policy and telemetry

| Constant | Value | Meaning |
|---|---|---|
| `WC_THERMAL_TRIP_MDEG` | 70 000 | throttle at 70 °C — the vendor's own setpoint |
| `WC_THERMAL_HYST_MDEG` | 65 000 | restore at or below 65 °C |
| `WC_THERMAL_RECHECK_MS` | 20 | while hot, delay each new draw submission by 20 ms |
| `WC_THERMAL_POLL_MS` | 1 000 | telemetry interval in polled mode |
| `WC_THERMAL_IRQ_POLL_MS` | 10 000 | telemetry interval in interrupt mode |
| `WC_THERMAL_IRQ_RETRY_MS` | 200 | backoff after an I2C failure or a still-asserted leaf |
| `WC_THERMAL_IRQ_SPURIOUS_MAX` | 32 | consecutive leaf-clear passes tolerated before giving the source up |

Throttling delays new submissions rather than failing the client or touching clocks or scanout: a
ring slot holds at most one draw, so delaying each new producer materially reduces sustained engine
load and is invisible to the application.

The throttle state is derived from the temperature measured on **every pass**, never from a
remembered edge — deliberately unlike the vendor's software toggle. The vendor's thermal handler,
for the record, writes no register beyond the I2C edges: it never changes clocks, fan, DMA rate or
submission **[VENDOR]**.

Interrupt delivery earns the slow telemetry interval, but only while the source is genuinely armed:
if it was given up, or is masked awaiting the worker, the poll stays fast, so the guard cannot
silently become ten times less responsive than the `thermal_irq=0` polled mode it replaced.

### 3.10.7 The second leaf: the monitor-connect latch

The board-level group has a second member: the monitor-connect latch, bit 1 of BAR1 `0x31c0`
([§2.4.2](02-register-map.md)). Every connect and disconnect, on either head, sets it. It is
write-1-to-clear, and while it is set two things hold **[HW]**:

- the board sends no video signal on head 0, although the scanout signature keeps running;
- the group stays asserted.

Acknowledging it restores the picture at once, with no mode set, whatever is on head 1 **[HW]**.
Both vendor monitor handlers acknowledge it inside the interrupt **[VENDOR]**. The handler runs RHEL3
`WCInterruptRoutine`'s sequence first (`wc_connect_ack_locked()`):
1. clear bits 0 and 4;
2. re-derive them from the present bits 3 and 5;
3. write the word back with bit 1 still set.

Only then does it look at the LM75 leaf. The thermal telemetry pass runs the same acknowledge,
which covers three cases:
- `thermal_irq=0`, where the group is never armed;
- a group given up as stormed;
- an event that arrives before the group is armed.

With the interrupt, a plug or unplug costs a monitor resync; with only the 1 s poll, about a second
of black **[HW]**. `wildcat_state` counts both (`connect_leaf`).

Each acknowledgement also tells userspace. It (re)arms a delayed work item that runs once the latch
has been quiet for 1 s (`WC_CONNECT_SETTLE_MS`) and sends a `HOTPLUG=1` uevent on the card, so a
compositor or X re-probes; a burst coalesces into one. The delay is measured, not a guess: pulling
head 0's cable latched 10 times within a second, and a re-probe made as the cable went back in read
no EDID (the 23-mode fallback) where one a little later read all 256 bytes **[HW]**.

The connectors report their monitor from the present bits of `0x31c0` — bit 3 for head 0, bit 5 for
head 1 — the bits the vendor reads before it attempts EDID (`WCdoDDC`, mask 8 for monitor 0 and
`0x20` for monitor 1) **[VENDOR]**; a disconnected head reads no DDC. The event is usually the uevent
alone (`drm_sysfs_hotplug_event()`): `drm_kms_helper_hotplug_event()` also hands it to the fbdev
client, which with no master re-probes and commits a mode set on head 0, and a TV on head 1 drops
its hot-plug line whenever it goes to standby. Only when head 0's live present bit disagrees with
what its connector last probed does the full event go out, so the console follows a head-0 monitor
and a head-1 flap stays a bare uevent. Measured with the console on head 0 and X down: an unplug
gave 3 latches, one event, `disconnected`, no modes and the CRTC off; the replug gave one latch, one
event, `connected` with the full EDID, the CRTC on, and the console back without a key press. A
monitor in DPMS standby keeps bit 3 set, so it stays connected. Switching a head-1 TV on gave one
acknowledgement from the interrupt and one uevent **[HW]** (`connect_leaf` counts the uevents and,
of them, the head-0 status changes).

Unacknowledged, a single plug leaves the screen dark until a mode set happens to write the bit back
([§2.4.2](02-register-map.md)), and holds the group up.

A third, unknown member could still hold the group up. Acknowledging a level-driven member without
masking it would livelock the line, and the kernel's spurious-interrupt watchdog cannot save the
machine, because the handler legitimately claims every pass. So after 32 consecutive passes with
neither leaf set, the driver gives the source up and reverts to polling, saying so in the log.
Evidence: `findings/phase6_kms/connect_leaf_2026-11-08.md`, `h11_hotplug_2026-11-03.log`.

### 3.10.8 The forced-trip instrument

"It armed and stayed quiet" is not evidence that the path can fire, and the board idles far below
the trip. The `wildcat_thermal_probe` debugfs file (`wc_thermal_probe_run()`) drops `T_os` 5 °C below
the current temperature, waits, restores it, waits for the re-arm, and reports every counter at each
step. Every state change it makes is on the LM75: it touches no GPU register beyond the I2C GPIO at
BAR1 `0x31e4` that the bus itself drives, plus read-only samples of that register and `PY_CSR` at
each step of the report.

Measured end to end **[HW]**: one interrupt within 100 ms, zero spurious passes, two clean re-arms,
the storm latch untripped, and the source left armed with the leaf clear. The sensor register read
`...ef` (leaf clear) at every sample point because the worker's read had already released the
latched pin — itself evidence that the configuration value selects the mode the datasheet describes.

---

## 3.11 DDC and EDID

The vendor gates its whole EDID attempt on the clock-source register BAR1 `0x31c0`: bit 3 means a
display is present on head 0, bit 5 on head 1 **[VENDOR]**. Its EDID read is a standard 128-byte
DDC2 transfer from address `0x50` with clock stretching, header and checksum verification
**[VENDOR]**.

The reference driver lets the host I2C layer do the protocol and the DRM core do the parsing, over
the head-0 bus registered in [§3.10.1](#3101-the-sensor-bus-and-the-lm75)
(`drm-wildcat/wildcat_display.c`):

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
	return count;
```

Three notes for a port. The vendor's per-head write zeroes the *other* head's drive bits on every
write, so a driver that only ever drives head 0 must use a shift of 0 and leave the upper nibble
alone. The no-EDID fallback is a generic mode list with a 1920x1080 preference, which the connector
then prunes through the mode check ([chapter 4](04-display-and-modeset.md)). And the firmware
already publishes the monitor's EDID and the boot mode in the device tree, which is a zero-MMIO way
to learn the console mode before any bus is touched **[HW]**.

---

## 3.12 Shutdown and teardown order

The remove path is (`drm-wildcat/wildcat_main.c`, `wildcat_pci_remove()`):

```c
	wc_mem_info_unregister(pdev, wc);
	WRITE_ONCE(wc->dma_stopping, true);
	wc_recovery_stop(wc);			/* cancel and wait out the recovery worker */
	wc_thermal_monitor_stop(wc, !wc_engine_is_wedged(wc));	/* no I2C on a dead board */
	wc_mark_teardown(pdev, wc);		/* CLEAR -- unless the engine is wedged */
	drm_dev_unplug(dev);
	drm_atomic_helper_shutdown(dev);	/* pipe_disable drains the ring */
	wc_dma_shutdown(wc, pdev);
	wc_tex_pool_fini(wc);
```

`wildcat_pci_shutdown()` is the same sequence minus the memory-info node, `drm_dev_unplug()` and
`wc_tex_pool_fini()`. Both paths stop the recovery worker before anything else can race it, restore
the sensor only while the board still answers, and clear the breadcrumb only for a clean engine:

```c
static void wc_mark_teardown(struct pci_dev *pdev, struct wildcat_device *wc)
{
	if (wc_engine_is_wedged(wc))
		return;
	wc_mark_write(pdev, WC_MARK_CLEAR);
}
```

An unconditional clear here once let a teardown that had *recognised* the wedge — and skipped its
register accesses for that reason — erase the very mark that would have stopped the next probe,
which then panicked the machine on its first register access **[HW]**.

DMA teardown is where the ordering earns its keep (`drm-wildcat/wildcat_dma.c`,
`wc_dma_shutdown()`):

| # | Step | Why |
|---|---|---|
| 1 | set the stopping flag, cancel the swap worker and the texture-copy witness worker | both touch the ring and the dedicated control blocks |
| 2 | take the producer mutex, drain the ring | **skipped entirely if the engine is wedged** |
| 3 | if wedged, jump straight to step 7 | a wedged board may no longer answer MMIO at all |
| 4 | mask all enables and acknowledge every pending status bit | |
| 5 | stop the DMA controller (`WC_DMA_CTRL = 0`) | |
| 6 | poll the busy bit for up to 10 ms | warn, do not hang, if it does not clear |
| 7 | **`pci_clear_master()`** | the hard safety boundary |
| 8 | zero the control-block registers (skipped if wedged) | |
| 9 | synchronise the interrupt, drop the geometry microcode state | the handler is device-managed and is released after remove returns |

Step 7 is the load-bearing one, and the source says so:

```c
	/* This is the hard safety boundary: after clearing PCI MASTER the board
	 * cannot follow a stale CB into memory which devres is about to free. */
	pci_clear_master(pdev);
```

An empty software ring is **not** sufficient: the next-control-block register reaches zero before
the busy bit necessarily clears, and a stale bus master continuing after the coherent allocations
are freed produces delayed, apparently unrelated crashes elsewhere in the kernel **[HW]**.

The ring drain refuses to touch engine registers once the engine is wedged, on either the runtime
or the teardown path — a wedge once turned every subsequent reboot into a panic requiring a manual
power cycle, with the fault taken inside the drain called from the shutdown path **[HW]**:

```c
	if (wc_engine_is_wedged(wc))
		return;
```

When the driver is in truecolor mode, the pipe-disable path additionally puts the **console
colour-mode descriptors** back, so whatever scans out next sees the overlay model the firmware left;
in the 8bpp fallback the descriptors are not rewritten, because nothing displaced them. The four
values are
`0x00160400`, `0x00160551`, `0x00160792`, `0x00160550` for slots 0..3 **[HW]** — visible only with
no driver loaded, because unloading does not reset the hardware. The overlay *bytes* are gone; only
the colour model is restored.

---

## 3.13 Module reload (a host-kernel note, not a device property)

On the reference Linux host, repeated load/unload of an out-of-tree module was corrupting driver
state and oopsing the next load. The root cause is **not** in this device: the generic `execmem`
module-memory allocator began setting `VM_FLUSH_RESET_PERMS` unconditionally on module memory for an
architecture that cannot change the direct map, and live module pages were recycled into the slab
allocator. With that corrected, **107 load/unload cycles ran clean**, including in the default
console configuration **[HW]**.

Two operational residues survive:

- The console-disabled configuration (`nofbdev=1` on the reference driver) is not needed for
  reloading. It is **mandatory for any deliberate wedge experiment**
  ([§3.14.7](#3147-what-must-never-be-done)).
- Module version checking is off on that host, so every out-of-tree module must be rebuilt per
  kernel version.

A port to another OS should treat this section as a warning about the class of problem — the driver
was exonerated by reproducing the corruption with an 80-line stub that contained no device code at
all — not as anything to implement.

---

## 3.14 Safety

### 3.14.1 The failure model

| Access | On a healthy board | On a poisoned aperture |
|---|---|---|
| PCI configuration dword read/write | works | works; a dead device reads all-ones |
| PCI configuration byte/word read | works | **returns stack garbage** — never use it here |
| ordinary MMIO read | works | **kernel panic** |
| ordinary MMIO write | works | **kernel panic** |
| guarded MMIO read ([§1.10.1](01-hardware-overview.md)) | works, slower | returns `-EIO`; measured once on this board |
| guarded MMIO write | works, slower | `-EIO` if the fault lands inside the window; a posted write can still fault later |

A wedged engine poisons the **whole** BAR1 aperture, not only the FIFO: the stalled engine never
drains, stores to the FIFO port collect PCI "Excessive Retries" until the bridge gives up, and the
**next ordinary register access** — a display register — takes the bus error **[HW]**. The two
fatal accesses recorded decoded to BAR1 `0x6000` (the FIFO port, on the retry side) and BAR1
`0x8040` (`CG_GSR`, an ordinary display register, on the fatal side).

### 3.14.2 Read only from an allow-list

Unbacked offsets *sometimes* return all-ones or an address echo without faulting, which is exactly
what makes range scanning dangerous: it looks safe until it is not, and the surviving log names
nothing. Two read-caused panics are on record **[HW]**: a plain read of BAR1 offset 0, and one
earlier batch that contained both a never-before-read offset (`0x44c0`) and a blind `0x8000`–`0x80ff`
sweep. Because that batch was piped through a block-buffering pipe, which of the two killed it was
never established.

> Read only offsets that have a prior **successful read on this board**. No range sweeps. No "by
> symmetry with the neighbouring register". Announce an offset on the console *before* reading it
> the first time, so the last line before a panic names it.

The reference driver encodes this as a two-tier list in its lifecycle capture
(`drm-wildcat/wildcat_main.c`). Tier 1 is read freely: `0x3000`, `0x3008`, `0x3040`, `0x31c0`,
`0x31d8`, `0x31dc`, `0x31e0`, `0x31e4`, `0x40a0`, `0x40b0`, `0x40c0`, `0x44a0`, `0x44b0`, `0x8040`,
`0x8044`, `0x805c`, `0x8060`, `0x8064`, `0x8098`, `0x80c4`, `0x80d8`, `0x80e8`, `0x80ec`, `0x8158`,
`0x815c`, and the board header `0x32a0`–`0x32ec` (twenty words). Tier 2 offsets are vendor-cited but
have never been read **by the reference driver's lifecycle capture**, and are opt-in behind
`lifecycle=2`. Several have since been read through guarded accessors by the in-place recovery's
snapshot and replay — the ICS9161 bytes, the clock-gating words and the memory-clock words — and
those reads are listed in [§2.15.2](02-register-map.md).
Each tier-2 read is announced on the console before it is issued:

```c
	for (i = 0; i < ARRAY_SIZE(tier2); i++) {
		drm_info(&wc->drm, "lifecycle tier2: about to read 0x%04x (%s)\n",
			 tier2[i].off, tier2[i].name);
		*slot[i] = readl(wc->regs + tier2[i].off);
	}
```

Two things are known-suspect and stay out of both tiers: the offset `0x44c0`, and any unnamed word
inside `0x8000`–`0x80ff`. Either could have been what panicked the machine during the sweep above,
and finding out which is not worth a second power cycle.

**Vet the argument text, not the parsed number.** A userspace peek tool with a range mode removed
still parsed a stray flag to `0`, sailed through a guard that checked only "in range and aligned",
and read the fatal offset **[HW]**. The rule is an enumerated allow-list resolved *before* the
device is opened, not a rule of thumb applied afterwards.

### 3.14.3 Capture twice and diff

A value that differs between two back-to-back reads is not state, and cannot be saved or restored
by writing the value back. The reference driver's lifecycle instrument captures the whole set
twice and flags every field that moved:

```c
		wc_lifecycle_save_tier1(wc, &a);
		...
		wc_lifecycle_save_tier1(wc, &b);
		...
		seq_printf(m, "  unstable fields: %d%s\n", diff,
			   diff ? "  (these cannot be restored by writing the saved word)"
				: "  -- every captured row is restorable state");
```

This closed two questions for free **[HW]**:

- **`0x40c0`, the PLL load strobe, is write-only.** Its read value differs between *readers* under
  identical device conditions — at least six distinct values are on record, including bits software
  never wrote — while six tight reads inside one reader return the same word every time. What decides
  the value a read returns is **unknown**; the obvious model, that it echoes the previously-read
  register, was tested against several predecessors and refuted.
- **The upper 24 bits of the `0x31c0`/`0x31d8`/`0x31dc`/`0x31e0`/`0x31e4` group are not state.**
  They differ between readers, low byte invariant. No producer copies a header word there; what
  does produce them is unknown.

Two consequences. Never turn the PLL load strobe into a read-modify-write — across all four vendor
binaries it has **38 stores and zero reads**, every one a literal load-enable value followed by a
literal zero, and feeding its readback back would OR hardware bits into a load-enable mask
**[VENDOR]**. And the vendor's byte-wide save of `0x31dc`/`0x31e0` is *adequate*, not lossy.

One read inside the safe window has a **side effect**: reading the request-FIFO port `0x804c`
(Cougar word `0x2013`) **pops the FIFO**, which is how the vendor's diagnostic dump inspects it
**[VENDOR]**. Do not poll it casually; the reference driver keeps it behind an off-by-default knob
that says so.

Finally: rule out your own writes before calling a difference silicon. The driver's own two-pass
mode-set writes different words to the two rasterizers by design, and produces exactly such a
per-rasterizer delta **[HW]**.

### 3.14.4 The one write that poisons the aperture

> **Do not CPU-store to the command FIFO port at BAR1 `0x6000 + 0` while the broadcast routing
> `0x010f01ff` is installed. Restore the resting routing first.**

That is the whole rule, and it is about the **aperture**, not the routing. A fast-clear packet
pushed word by word into `0x6000 + 0` under that routing produced a fatal bus error **[HW]**.

What is *not* forbidden: the mode-set path installs `0x010f01ff` and then writes ordinary registers
**outside** the FIFO window under it — BAR1 `0x31bc`, `0x3188` and `0x8138` — on every mode-set,
production-proven **[HW]**; and the vendor's own machine start writes only **displaced** offsets
*inside* the `0x6000` window (`+0x10`, `+0x40`) and never offset 0 **[VENDOR]**. A broader
prohibition on the routing itself would be contradicted by both drivers. Keep the two halves
distinct, though: the reference driver's production evidence is about registers *outside* the
`0x6000` window, and the evidence that a displaced store *inside* it is safe under the broadcast
routing is the vendor's machine start, not a measurement made here. The rule is stated as a register
property in [§2.7.3](02-register-map.md).

The display path restores the resting routing before it touches the FIFO and says so in place
(`drm-wildcat/wildcat_display.c`). A userspace register tool should carry the same guard; the
reference one refuses a FIFO submit unless the routing is at the fresh-boot value, polls the
engine-idle bit before and after, and reproduces the vendor's routing strobe on any routing change
(`drm-wildcat/tests/wcreg.c`):

```c
    if (!force && gsr != 0x010f0103) {
        printf("fifo: refusing — GSR=0x%08x != 0x010f0103 (use fifo! to override)\n", gsr);
        return 1;
    }
```

### 3.14.5 The breadcrumb guard

Whatever the recovery, the driver's first job is to stop **compounding** a wedge: a reload onto a
wedged board is a guaranteed panic unless the bind refuses.

A one-byte marker lives in the device's own configuration space at the interrupt-line register
(`drm-wildcat/wildcat_kms.h`):

```c
#define WC_MARK_CLEAR	0x00	/* clean shutdown; board believed sane */
#define WC_MARK_ACTIVE	0x5a	/* driving the engine right now */
#define WC_MARK_WEDGED	0x5b	/* engine wedged; refuse re-probe until reset */
```

- **Written** `ACTIVE` immediately before the first MMIO ([§3.8.4](#384-the-first-mmio-writes))
  and again after a successful in-place recovery; `WEDGED` by the wedge latch and at the start of a
  recovery attempt. **Cleared** only by a clean removal or shutdown of a board whose engine is not
  wedged (§3.12), or by a board reset.
- **Read** by the preflight, in configuration space only, before the device is enabled.
- Fail-safe by construction: the risky direction is to forget to *set* it, not to forget to clear
  it.

Why that register is free scratch here: the host bridge on this platform never assigns interrupt
lines (only one unrelated sub-architecture provides the mapping callback); the vendor driver writes
the same byte itself, which proves the device implements it read/write; and a board reset clears it
— a power cycle through PCI reset, and a warm reboot after a poisoned-aperture wedge in the one case
measured, when the mark read `WEDGED` before `reboot` and `00` after it with the engine idle — which
are exactly the recovery actions, so the marker's lifetime is correct **[VENDOR]** + **[HW]**.

The refusal message tells the operator what to do, and there is an explicit override for the case
where the board is known to be sane:

```
preflight: previous run wedged the graphics engine (breadcrumb 5b).
  Refusing MMIO until the board has been reset or verified healthy.
  Some wedges recovered after a warm reboot; automatic recovery of
  a poisoned aperture is not established. Refusing to load.
  If you are certain the board is sane:  setpci -s <bdf> INTERRUPT_LINE=00
  or load with wildcat_kms.ignore_wedge=1.
```

(`5a` prints "did not shut down cleanly" instead.)

The whole path is exercisable with **zero wedge risk** by writing the byte by hand **[HW]**:

| Breadcrumb | Result |
|---|---|
| `00` | binds; the DRM node appears; the 2D validator passes |
| `5b` | device **not bound**, explanatory error |
| `5a` | device **not bound** |
| `5b` with the override | binds, "proceeding into MMIO anyway" logged |
| while running | reads `5a`; after a clean unload, `00` |

⚠ A refused probe leaves the module **loaded** with the device **unbound** — a probe error does not
make the load fail. A test must assert on the device's driver link and the DRM node, never on the
module list.

### 3.14.6 Wedge symptoms

There are two distinguishable failure shapes and one instrument for each **[HW]**:

| Shape | What it looks like | What sees it |
|---|---|---|
| **FIFO wedge** | the engine stops accepting the stream; status and last-accepted-header can name the word if captured before the latch | `wildcat_engine` while still healthy; never read BAR1 after a latched wedge ([§15.2.3](15-testing-and-instruments.md)) |
| **DMA wedge** | the control-block pointers stand still: current == next == head, while the engine status register still reads **idle with no request error** — indistinguishable from health to the FIFO-oriented instrument | the `wildcat_recover` debugfs file ([§15.2.4](15-testing-and-instruments.md)), and a DMA timeout in the driver |

The reproducible trigger for the second is a **bare rasterizer register-load command word pushed
into the FIFO while geometry microcode is resident**. With no microcode loaded the identical word
does nothing at all, which is a clean negative control on the precondition **[HW]**.

Worse, a wedge poisoned by a resident-microcode FIFO write is **immediate**: there is no DMA
timeout first, so the software wedge latch never sets, and the framebuffer console's deferred-io
damage worker then walks into the poisoned aperture from a work queue with no user action and
panics the machine within a frame or two **[HW]**.

The wedge latch itself is correct and load-bearing: while it held, the driver stopped touching the
engine, 2D calls returned a clean error, and the machine stayed up. Everything that went wrong
happened after the latch was discarded **[HW]**.

### 3.14.7 What must never be done

1. **Never PCI-reset the card.** The function advertises no function-level reset; the only method
   is the power-management transition. Performed on a healthy card with no driver bound, it left
   configuration space **byte-identical** across all sixteen header dwords, all BARs decoding and
   the status clean — and the chip stopped answering MMIO. The next register read panicked
   **[HW]**. It is strictly *worse* than the wedge it was meant to cure, because nothing marks the
   engine wedged and the driver's own guards cannot fire.
2. **Never unload and reload a wedged card.** It is a guaranteed panic, not a retry: the wedge latch
   is cleared at DMA setup, so a fresh probe has no memory of the wedge and reaches the pipe-enable
   path through console initialisation, writing the FIFO on the way **[HW]**. The breadcrumb guard
   exists precisely to make this impossible by accident, and teardown must leave it set
   (§3.12). Recovery, where it is possible at all, happens with the driver still bound
   ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)) or after a reboot.
3. **Never range-sweep a register window** ([§3.14.2](#3142-read-only-from-an-allow-list)).
4. **Do not expect a graphics-engine reset bit to help.** `PY_CSR` bit 2 is vendor-named `GE_RST`
   in the diagnostic dump, but **no code in any of the four vendor binaries ever asserts it** —
   every `PY_CSR` write in all four was enumerated — and it reads 0 at rest with no driver loaded
   **[VENDOR]** + **[HW]**. Whether asserting it would do anything is unknown. The reset that is
   known to work is the vendor's full re-initialisation
   ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)).
5. **Never run the vendor re-initialisation with ordinary accessors on a board that might be
   poisoned.** Its first hardware access is an unprotected read-modify-write, which on a poisoned
   aperture is the panic of [§3.2.1](#321-an-mmio-bus-error-is-a-panic-configuration-space-is-not).
   Probe with guarded reads first, issue the whole replay through guarded accessors, and stop at the
   first fault ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)). The vendor has no
   watchdog anywhere: its DMA paths print "DMA not responding after N seconds" and give up
   **[VENDOR]**.
6. **Any deliberate wedge experiment runs with framebuffer-console emulation disabled**, which
   removes the console, the damage worker and the only asynchronous producer that can fault the
   machine unaided. Without that there is no window in which to attempt anything.

### 3.14.8 Recovery, and the evidence to capture first

Recovery depends on which wedge it is ([§1.10.1](01-hardware-overview.md)):

| Wedge | Recovery |
|---|---|
| registers still answer (DMA timeout, control stuck at `0x7`) | in place, by the vendor re-initialisation replay, once clients have released their resources ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)) — or a reboot |
| a guarded read faults (poisoned aperture) | a warm reboot — it reset the board in the one measured case — and a power cycle if the breadcrumb survives the reboot |
| no guarded accessors available | treat every wedge as poisoned: reboot |

The vendor had no recovery at all.

Before anything that might wedge or panic the machine — a register read batch included, not only a
module load or unload — **flush the filesystems**. If the machine panics, the recovery is a reset
with whatever was dirty still in memory. The reference build system encodes this in its own load and unload targets
(`sync && insmod ...`, `sync && rmmod ...`).

When it does happen:

- Capture the platform error lines **above** the panic, not just the panic. The fault address is
  the only thing that names the faulting offset, and
  `BAR1 offset = AFAR − 0x7f700100000` ([§3.3.3](#333-decoding-a-fault-address-back-to-a-bar1-offset)).
- Never pipe a hardware batch through a block-buffering pipe. A hang then leaves no record of which
  offset died — which is exactly how one incident became unattributable **[HW]**.
- Read the console before concluding the machine is silent: a post-panic console prints nothing
  further, so "no new output" is not evidence of anything. The firmware's own break sequence back
  to the boot prompt is printed by the panic itself and is faster than a power cycle, though a
  power cycle stays the conservative choice after a bus error.

### 3.14.9 A checklist for anyone touching this board

1. `sync` first. Always.
2. Read only from the allow-list. No sweeps, no symmetry arguments.
3. Announce an offset before its first read.
4. Capture twice and diff before believing a register is state.
5. Never CPU-store to the FIFO port under the broadcast routing.
6. Never PCI-reset; never reload a wedged card.
7. Rule out your own writes before calling a difference silicon.
8. Keep the breadcrumb honest: set it before the first MMIO, clear it only on a clean teardown.
9. For a deliberate wedge experiment: console emulation off, guarded accessors present, serial
   console captured, and expect to lose the machine.

---

## 3.15 Open questions and unverified items

**Open, and affecting what a port can rely on:**

1. **Suspend and resume.** The reference driver implements none. Both halves exist as measured
   pieces — the vendor clock program and machine start replay correctly on this board
   ([§3.7.6](#376-warm-re-initialisation-and-in-place-recovery)) — but a system-suspend cycle that
   powers the board down, and whether the control store, the DDR taps or `CG_BUSPLLCTRL` survive one,
   has never been tried. Model it on the warm re-init, not on the vendor's suspend pair
   ([§3.7.5](#375-the-suspendresume-pair-and-its-restore-holes)), and reload the microcode on
   resume.
   **Platform check, 2026-11-04:** this Blade's kernel has CONFIG_PM disabled
   and no `/sys/power/state`; SPARC also supplies no ARCH_SUSPEND_POSSIBLE
   backend for `rtcwake -m mem`. That acceptance is unavailable. No PM
   callbacks or boot changes were added; warm recovery is not suspend proof.
2. **Whether every poisoned-aperture wedge is cleared by a warm reboot.** One was. Keep the
   breadcrumb refusal, and power-cycle if the mark survives a reboot.
3. **A cold start on a host whose firmware did not initialise the board.** Everything in this
   chapter was run on a board the firmware had already brought up; the complete replay of §3.7.2
   and §3.7.3 has only ever run on a board that had been running. Its frequency words and header
   checks are this board's.
4. **Head 1's status under `dual_head=1` does not move the console.** Head 1's connector reports
   from bit 5, but its changes stay bare uevents
   ([§3.10.7](#3107-the-second-leaf-the-monitor-connect-latch)), so in dual-head mode the console
   does not follow a head-1 monitor.

**Unknown, and not needed** — each has a rule that makes the answer irrelevant:

| Question | Rule |
|---|---|
| Whether `PY_CSR` bits 19 and 23 are write-1-to-clear, level or latched; whether bit 19 ORs raw or enabled leaves | service the leaves, mask and defer the board-level group, write back only what was observed (§3.9) |
| Whether a live data-eye scan would agree with the factory DDR table | install the table (§3.7.4) |
| What reloads `CG_BUSPLLCTRL` after a rasterizer restart | never write it; the warm re-init does not touch it (§3.7.5) |
| `PY_SDRAMCSR` bits 27 and 14 | compare only the latched fields (§3.5.3) |
| Whether per-unit banks above bank 1 (`0x4800`, `0x4c00`) decode on larger boards | irrelevant to a one-head, two-rasterizer board; never read them |
| What `GE_RST` does | never assert it (§3.14.7) |
| Why a stalled geometry processor makes the bridge retry rather than abort | detect the result with guarded reads (§3.2.1) |
| What produces the upper 24 bits of the `0x31c0`–`0x31e4` group, and what a read of `0x40c0` returns | treat only the low byte as state; never read the strobe (§3.14.3) |
| Whether the aperture length and the header's framebuffer-size byte can disagree on another board revision | keep the two notions separate (§3.5.1) |
| Whether the discarded LM75 configuration read in the vendor's arm transaction is required | keep it; it costs one transaction (§3.10.2) |
