# Sun XVR-1200 / 3DLabs Wildcat 4 — driver writer's reference

This is a hardware-protocol reference for the Sun XVR-1200 graphics board (3DLabs Wildcat 4,
PCI `3d3d:07a2`), written so that someone with the board and no vendor documentation can write a
driver for it on any operating system. It was reconstructed by reverse engineering the vendor
drivers — the Solaris `jfb` kernel driver, X server module and OpenGL library, and the RHEL3 Linux
kernel driver, XFree86 driver and DRI client — and by measuring the resulting behaviour on real
hardware. A complete Linux stack (DRM/KMS kernel driver, Mesa Gallium driver, Xorg driver) was built
from these findings and is used throughout as the worked example; every register value, command word
and sequence quoted here is one that stack actually emits.

The set documents the **hardware protocol**, not one implementation. Where a fact is specific to the
reference stack — a module parameter, an ioctl, an environment variable — it says so.

Report all XVR-1200 documentation issues in the [Sun issue tracker](https://github.com/bog-dan-ro/sun/issues).

## How to read it

Start with [chapter 1](01-hardware-overview.md). It is short, and everything else assumes it,
including the safety rules: on the reference host a stray MMIO read is a kernel panic, and a wedge
that poisons the register aperture can only be cleared by resetting the board. Read §1.10 before
you touch the board.

Then follow the path that matches what you are building:

| Goal | Path |
|---|---|
| A framebuffer console | 1 → 2 → 3 → 4 |
| 2D acceleration as well | + 5, with the DMA transport from 6 |
| A full 3D stack | + 6 → 7 → 8 → 9 → 10 → 11 → 12 |
| Porting to a new OS | [chapter 14](14-porting-guide.md) first — it is the ordered plan, and links into the others step by step |
| Understanding the reference implementation | [chapter 13](13-linux-reference-drivers.md) |
| Knowing whether a change is correct | [chapter 15](15-testing-and-instruments.md) |

## Evidence legend

Every non-obvious hardware statement carries a tag, because the strength of the evidence behind the
facts in this set varies enormously and a driver author needs to know which is which:

| Tag | Meaning |
|---|---|
| **[HW]** | Measured on an XVR-1200. The strongest claim made here. |
| **[VENDOR]** | Read out of a vendor driver's disassembly. The vendor function or table is named so the claim can be checked. Correct as a description of what the vendor does; not proof the hardware requires it. |
| **[INFERRED]** | Consistent with the evidence and used by working code, but not directly proven. Treat as a good guess. |

Anything genuinely unknown is called unknown, and each chapter ends with an
**Open questions and unverified items** section listing what it could not settle. A register offset
with no name in any vendor binary stays numeric rather than being given an invented name.

## Notation

- BAR1 **byte** offsets are written `0x8070`. Cougar registers are named `CG_*` and given with their
  dword index; the two are related by the addressing rule in §2.1.1, and mixing them up is a
  documented way to panic the host.
- 32-bit command words are written `0x1c019001`.
- The reference host is **big-endian sparc64** and the device is **little-endian**. Every word and
  buffer says which byte order it is in; the drivers byte-swap explicitly, and getting this wrong
  produces a stream the engine accepts and draws nothing from.
- Section references are written §N.k; the driver sources cite this set as
  `docs/<file> section N.k`.

## The chapters

| # | File | What it covers | Assumes |
|---|---|---|---|
| 1 | [hardware-overview](01-hardware-overview.md) | The board, its PCI identity, the Tomcat/Cougar block architecture, apertures and register windows, the endianness model, the safety rules, and the glossary the rest of the set uses. | — |
| 2 | [register-map](02-register-map.md) | The register dictionary: the Python control block, display block, PLL, I2C, interrupts, the command FIFO port, and the Cougar register map with its bank windows and load-word formula. Which offsets are safe to read, and which silicon is never driven. | 1 |
| 3 | [probe-init-and-safety](03-probe-init-and-safety.md) | Bring-up and teardown: PCI attach, identifying the board, sizing memory, the initialisation sequence, the in-place recovery that replays it and the PCI reset that must never be used, interrupts, the thermal guard, DDC. | 1, 2 |
| 4 | [display-and-modeset](04-display-and-modeset.md) | Scanout planes and pixel formats, the complete mode-set sequence with the arithmetic behind every value, the video PLL encoding, blanking, vertical retrace, the colour table and the hardware cursor. | 1, 2, 3 |
| 5 | [2d-engine](05-2d-engine.md) | The ROP/2D engine behind the FIFO port: flow control, the packet vocabulary for fill, copy and host-image upload, the PassThrough envelope, how 2D and 3D share the silicon, and a safe kernel-owned 2D interface. | 1, 2, 6 |
| 6 | [dma-and-memory](06-dma-and-memory.md) | The bus-master DMA engine: register file, control-block format, the chained ring, completion and interrupt semantics; host memory rules on a virtually-indexed-cache host; and the card's memory pools. | 1, 2 |
| 7 | [tomcat-microcode](07-tomcat-microcode.md) | The `TCAT` firmware container, how it is uploaded and verified, which segments stay resident, and the dispatch table the host patches to select a vertex routine. Not the instruction set — see below. | 1, 6, 8 |
| 8 | [command-stream](08-command-stream.md) | The 3D command stream: request-buffer layout, the two command-word grammars and how they are told apart, every state and primitive entry class, vertex formats, the privileged prefix, the validator rules, and what completion means. | 1, 2, 6, 7 |
| 9 | [geometry-engine](09-geometry-engine.md) | The fixed-function vertex stage: the routines, the register file that configures them, and the exact words to transform, cull, user-clip, light, fog and generate texture coordinates on the chip. | 7, 8 |
| 10 | [fragment-pipeline](10-fragment-pipeline.md) | Per-fragment Cougar state: depth, stencil, alpha, blend, logic op, write masks, stipple, scissor, multisampling, the accumulation buffer, and the tag-plane fast clear. | 2, 8 |
| 11 | [textures](11-textures.md) | Texture memory and its allocator, texel formats, upload and readback, the sampler register group, targets and mip chains, wrap and border, the fixed-function texture environment, both texture units, and the pixel-transfer paths. | 6, 8, 9, 10 |
| 12 | [buffers-and-presentation](12-buffers-and-presentation.md) | Render-target binding, the double-buffer control plane, swap and vertical-retrace synchronisation, windowed drawing, colour and depth readback, the X11 presentation paths, and render-node clients under a Wayland compositor. | 4, 6, 8 |
| 13 | [linux-reference-drivers](13-linux-reference-drivers.md) | The worked example: the kernel driver file by file with its parameters and complete user-space interface, the Mesa driver and its environment variables, the Xorg driver and its options, and how the three divide the work. | most |
| 14 | [porting-guide](14-porting-guide.md) | The ordered bring-up plan for a new operating system, from PCI attach to a first triangle and then the feature ladder, with the trap checklist and the minimum interface a 3D stack needs from a kernel driver. | all |
| 15 | [testing-and-instruments](15-testing-and-instruments.md) | How to know a change is correct on this hardware: the instruments a driver should expose, the scanout and readback oracles, the probe and conformance discipline, and benchmark hygiene. | 13 |
| 16 | [wildcat3-notes](16-wildcat3-notes.md) | What the vendor Linux driver reveals about the earlier Wildcat III (6110/6210) boards and how they differ from Wildcat 4. Entirely disassembly — no such board was available, and nothing in it was executed. | 1, 2 |

## Glossary

| Term | Meaning |
|---|---|
| **Tomcat** | The programmable geometry processor. Runs the vertex microcode; its only output is the vertex-request FIFO into Cougar. See §1.4, [chapter 7](07-tomcat-microcode.md). |
| **Cougar** | The rasterizer/fragment chip. Owns the 2D engine, sampling, and all per-fragment state. §1.4, [chapter 10](10-fragment-pipeline.md). |
| **Python registers** (`PY_*`) | The host-interface control block — DMA, interrupts, FIFO status, memory configuration. §2.3. |
| **RBUS** | The internal register bus connecting the host interface to the graphics subsystem; "token owner" and pass-through state gate access to it. §1.4. |
| **PassThrough** | The envelope a driver must wrap around Cougar register writes so they reach the register bus rather than the geometry pipe. §5.4, §8.5. |
| **Bank window / bank load** | The four register windows through which Cougar registers are written as command words; the load-word formula is `WC_CG_LOAD()`. §2.12, §8.4. |
| **GSR** | The graphics subsystem routing register: which Cougar(s) a write reaches, and the board's rasterizer topology. §2.9, §3.8.5. |
| **CMC** | The colour-mode descriptors: per-slot words that set a scanout plane's pixel format and whether it passes through the colour table. Which image is *displayed* is not among them — that is a control-plane fill (§12.3.2). §2.10.2, §4.5. |
| **IMAGE0 / IMAGE1** | The two scanout image planes, used as the front and back buffers. §4.1, §12.3. |
| **Tag plane** | The auxiliary plane backing the hardware "fast" clear; any draw invalidates the whole plane. §4.5.2, §10.17. |
| **Command FIFO port** | BAR1 `0x6000` — the write-only door into the engine. A CPU store here in the wrong state is fatal. §1.10, §5.2. |
| **Control block** | The 32-byte DMA descriptor; chained control blocks form the ring. §6.3. |
| **Ring / held ring** | The chained DMA submission mechanism, and the state where the engine is parked waiting for the next link. §6.7. |
| **TCAT** | The vendor firmware container format holding the Tomcat microcode segments. §7.3. |
| **Segment** | One loadable microcode program. Segment 0 is resident; the other twelve are overlays loaded on demand. §7.4.2. |
| **Execute address / routine id** | The patched dispatch slot selecting which vertex routine runs for a draw (e.g. `0x10` simple, `0x24` user-clipped, `0x25` n-gon, `0x1c`/`0x1d` lit). §7.9, §9.3. |
| **Entry table** | The per-submission index of command entries the kernel validates before the payload is sent. §8.2. |
| **Entry class** | The type of one command entry — a state block, a primitive, a texture bind. §8.3.1, §8.8. |
| **Vertex mode / VMODES** | The register word describing what a vertex carries and which engine features are on. §8.6.2, §8.8.5. |
| **IVA word** | The packed-vertex format word naming the attribute layout. §9.4. |
| **Vertex output selector** | The register choosing which vertex-output function runs, derived from textured/lit/fogged state. §8.7.2, §9.13.4. |
| **Light function** (register 50) | The register the complex vertex routines need in order to fog correctly. §9.13, §11.15. |
| **Geometry mode** | The Cougar register carrying depth/alpha/blend/texture/scissor enables for a draw. §10.4. |
| **Texture bank** | One half of the texture address space; mip levels alternate banks. §11.2. |
| **Texture environment** | The fixed-function combine equation per texture unit. §11.10. |
| **Hidden image** | The physical IMAGE that is not being displayed. A windowed GL client draws its band there, so the desktop never shows it. §12.3.5. |
| **MISR** | The hardware checksum of scanned-out pixels — the oracle for what the display is really showing. §2.11.5, §4.17.2, §15.3. |
| **DDX** | The X server's device-dependent driver (the Xorg driver). [chapter 13](13-linux-reference-drivers.md). |
| **DRI client** | The user-space OpenGL driver that builds command streams directly. §13.6. |
| **jfb** | Sun's Solaris driver family for this board — kernel module, X module and OpenGL library. A primary evidence source. |
| **RHEL3 driver** | The 2004 Linux driver set for Wildcat III/4 (kernel module, XFree86 driver, DRI client). The other primary evidence source. |

## What this set does not document

- **The Tomcat instruction set.** The 256-bit VLIW encoding has been partially re-derived from the
  shipped firmware images. Only its sequencer fields — branch target, action, condition select —
  have been validated on the hardware ([§7.10.3](07-tomcat-microcode.md#7103-the-sequencer-fields-measured-on-hardware)).
  No host-authored datapath field has ever executed, and a wrong instruction wedges the board until
  it is rebooted or power-cycled. Documenting the rest as fact would be presenting an unvalidated model as a
  specification. [Chapter 7](07-tomcat-microcode.md) covers the container, the upload protocol and
  the dispatch table — everything a driver actually needs — and says explicitly where the boundary
  is. `17-tomcat-isa.md` is reserved for the full instruction set, to be written only after the
  datapath has been validated on hardware; until then it does not exist and nothing links to it.
- **Wildcat III as a supported target.** [Chapter 16](16-wildcat3-notes.md) records what the vendor
  driver reveals about those boards, but none was available and nothing in that chapter was run.
- **Anything above OpenGL 1.3.** The silicon has no programmable fragment stage; the ceiling is a
  hardware property, not a driver limitation. §1.11 and §14.11.3 explain what that rules out.
