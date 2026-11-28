# 15. Testing, instruments and measurement discipline

This chapter answers one question: how do you know a change to an XVR-1200 driver is correct, on
this hardware, before you quote it? It covers the instruments a kernel driver should expose
(state dump, scanout signature, engine/FIFO trace, wedge report), the oracles that turn a pixel
into a verdict (the frame signature, aperture readback, ordered engine readback), the two-tier
on-target test suite, the host-side gates that need no board, a curated OpenGL 1.3 conformance
profile and how to run and triage it, benchmarks used as regression instruments, and the
measurement hygiene without which every number above is noise. It assumes the register map of
[chapter 2](02-register-map.md), the safety rules of [chapter 3](03-probe-init-and-safety.md), the
DMA ring of [chapter 6](06-dma-and-memory.md), the command stream of
[chapter 8](08-command-stream.md) and the presentation model of
[chapter 12](12-buffers-and-presentation.md); the trees it quotes are described in
[chapter 13](13-linux-reference-drivers.md).

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** derived from the vendor drivers'
disassembly (the vendor function is named), **[INFERRED]** consistent with the evidence but not
proven. An offset or bit with no vendor name stays numeric, and "unknown" is written where it is
unknown.

---

## 15.1 What "correct" has to mean on this board

Three properties of the XVR-1200 make ordinary testing habits unsafe, and they shape everything
below.

1. **The display cannot be observed from memory.** Which of the two image planes is being scanned
   out is selected by a control-plane FILL through the command stream, not by a register, so no
   register read and no aperture grab can say which plane the CRTC is sourcing
   (`drm-wildcat/wildcat_main.c`, the comment above `wildcat_debugfs_state`) **[HW]**. Only the
   hardware's own frame signature sees the composed output ([§15.3](#153-the-frame-signature-as-a-scanout-oracle)).
2. **A wrong access is a kernel panic, not an error.** On sparc64 an MMIO bus error is a deferred
   error trap whose recovery arm requires the faulting address to be main memory; there is no
   exception-table fixup outside that arm and no PCI error-handler path in the architecture code,
   so the first bad `readl()` ends the machine. Reads are not the safe direction: a plain 32-bit
   read of an offset never read before has panicked this board, and BAR1 offset `0x00000` is
   proven fatal (`drm-wildcat/wildcat_kms.h`, the wedge-breadcrumb comment;
   [chapter 3](03-probe-init-and-safety.md)) **[HW]**. Every instrument is therefore restricted to an
   allow-list of offsets with a prior successful read.
3. **A wedge can take the machine with it.** Only a wedge that leaves the registers answering can
   be recovered in software, and only with accessors that can test the aperture first; a poisoned
   aperture needs a reboot ([§15.13](#1513-wedge-panic-and-recovery)) **[HW]**.

Two working rules follow from those and are assumed throughout: **`sync` before anything that can
wedge the machine** — not only module load and unload but a register-read batch, a routing change,
a mode-set or a first run of a new test binary, because a panic ends in a reset with whatever was
dirty (`drm-wildcat/tests/run-suite.sh` calls `sync` before every hardware test and
again at the end) **[HW]**; and **read registers twice and diff**, because a field that differs
between two back-to-back reads is not state and cannot be restored by writing the saved value
([§15.2.4](#1524-the-wedge-report-and-the-read-twice-lifecycle-capture)) **[HW]**.

---

## 15.2 The instrument set a kernel driver should expose

The reference kernel driver registers six read-only files through the DRM debugfs helper
(`drm-wildcat/wildcat_main.c`):

```c
static const struct drm_debugfs_info wildcat_debugfs_list[] = {
	{ "wildcat_state", wildcat_debugfs_state, 0 },
	{ "wildcat_misr", wildcat_debugfs_misr, 0 },
	{ "wildcat_msaa_probe", wildcat_debugfs_msaa_probe, 0 },
	{ "wildcat_engine", wildcat_debugfs_engine, 0 },
	{ "wildcat_thermal_probe", wildcat_debugfs_thermal_probe, 0 },
	{ "wildcat_recover", wildcat_debugfs_recover, 0 },
};
```

On Linux they appear as `/sys/kernel/debug/dri/<minor>/<name>`; every harness script in the tree
uses `/sys/kernel/debug/dri/0/…`. A port to another OS needs the same six answers, whatever the
file system it exposes them through.

| File | Answers | Writes anything? |
|---|---|---|
| `wildcat_state` | ownership, buffering, image indices, swap/interrupt/thermal/texture counters, nanosecond timers | no |
| `wildcat_misr` | four consecutive hardware signatures of what is being scanned out | arms the signature register (`0x80c8`) |
| `wildcat_engine` | routing, engine status decoded, the last command header the engine accepted, decoded | no, unless a knob is set |
| `wildcat_recover` | the wedge latch, the DMA chain pointers, ring and rejection counters, the PCI command bits | no, unless a knob is set |
| `wildcat_msaa_probe` | a bounded multisample silicon experiment | yes, behind a module parameter |
| `wildcat_thermal_probe` | a forced trip of the thermal interrupt | yes, behind a module parameter |

### 15.2.1 The state dump, and why its counters are deltas

`wildcat_state` is the driver's whole bookkeeping in one read: fast-clear arm/retire counts and the
owning file, the buffering mode with `display_image` / `draw_image`, the multisample and
accumulation owners and their layout words, per-image draw and swap counts, swaps skipped because
nothing was drawn, asynchronous swap releases with the average hold, worker runs, producers that
slept behind a held swap, interrupt-service latency and its worst case, vertical-retrace hits and
misses, interrupt counts by source, thermal and thermal-interrupt state, wait counts,
accumulation operation counts by type, the nanosecond timers, scanout writes, and the texture pool
(`drm-wildcat/wildcat_main.c`, `wildcat_debugfs_state()`) **[HW]**.

Two of those lines exist because nothing else can answer their question.

*Which plane is displayed.* Display selection is a FILL, so the driver's own `display_image` is the
only account of it. A userspace grab of "the front buffer" that does not read this first is
guessing, and the back buffer is legitimately half-drawn at any instant — grabbing the wrong plane
looks exactly like missing content **[HW]**.

*Where the wall time went.* The `*_ns` fields are process-lifetime totals and are meaningful only as
a delta across a bounded interval. The driver's own comment records why they exist:

```c
	/*
	 * wait_ns and the swap_*_ns counters were accumulated but never
	 * printed, which made them useless: a per-draw blocking WAIT is the
	 * suspected frame cost and nothing could measure it.  Snapshot these
	 * either side of a timed interval to get the delta.
	 */
	seq_printf(m, "wait_ns           %llu total (%llu us avg per wait)\n", …);
	seq_printf(m, "swap_ns           drain %llu, finish %llu, packet %llu "
		      "(of which vblank wait %llu), ioctl %llu, lock %llu\n", …);
```

This matters more than it looks. **A sleeping wait is invisible to a sampling profiler** and books
itself into the caller's wall-time bucket; the largest single per-frame cost ever found in a game
on this board was a first clear sleeping until the blanking edge, and it appeared in no CPU
profile at all **[HW]**. The kernel counters and the `hold_waiters` line are the wall-time
instrument; a cycles profile only ranks CPU work. `drm-wildcat/tests/probe/swapdelta.sh` is the
minimal pattern — bracket any command with the same snapshot and print the per-swap delta:

```sh
snap() {
	awk '/^swap_count/{c=$2}
	     /^swap_ns/{drain=$3; fin=$5; pkt=$7; vbl=$12; io=$14; lock=$16}
	     /^swap_vblank/{hit=$2; miss=$4}
	     END{print c, drain, fin, pkt, vbl, io, lock, hit, miss}' $STATE
}
before=$(snap); "$@"; after=$(snap)
```

### 15.2.2 The frame-signature file

`wildcat_misr` reports four consecutive signatures of what the display is actually sourcing. Each
is armed, then polled up to 400 times at 200–400 µs until the valid bit appears, and the line says
so if it never went valid (`wildcat_debugfs_misr()`). The register protocol is
[§15.3](#153-the-frame-signature-as-a-scanout-oracle).

### 15.2.3 The engine file: naming the header that wedged the engine

`wildcat_engine` exists because every FIFO wedge chased on this board cost a bisect and a power
cycle to attribute — nothing reported *which* command word the engine had last accepted. Two
registers give that answer while the engine still responds. The default read writes
nothing, but it does read BAR1 (`wc_dump_cougar_status()`):

| Read | BAR1 | Engine word | Decoded as |
|---|---|---|---|
| `WC_CG_GSR` | `0x8040` | `0x2010` | subsystem routing; low byte = the engine mask, `[15:8]` a second field |
| `WC_STATUS` (`CG_CSR`) | `0x8044` | `0x2011` | bit `0x4` idle, `0x10` request data present, `0x100` request error, plus the retrace-enable/pending and paused-DMA bits |
| `WC_CG_LAST_VALID_HDR` | `0x8048` | `0x2012` | the last header the engine accepted, decoded to an opcode name |
| `WC_CG_DRAW_STAT` | `0x8164` | `0x2059` | line/frame, and a "missed" bit |
| `WC_CG_FRAME_LINE` | `0x8050` | `0x2014` | beam position in half-lines, frame counter, one bit of unknown meaning |

The bit names are the vendor's own status decoder, and the opcode names are transcribed verbatim
from the Solaris user-space stream validator `jfbdaemon::process_cougar` **[VENDOR]**. An opcode
that no vendor binary names stays numeric, and the decoder says so explicitly instead of inventing
a name (`wc_cougar_opcode_name()`).

Header decoding follows the command grammar of [§8.4](08-command-stream.md). For the four
register-bank loads the opcode is the top byte and the low 24 bits are a mask selecting registers
inside that bank's 24-register window; the word count is `popcount(mask) + 1` and the payload is
in ascending register order:

| Opcode | Bank window base (engine word index) |
|---|---|
| `0x61` `LoadRasterizationRegisters` | `0x2080` |
| `0x62` `LoadTextureRegisters` | `0x2098` |
| `0x63` `LoadFragmentRegisters` | `0x20b0` |
| `0x64` `LoadFragmentSystemRegisters` | `0x20c8` |

`0x6d` `LoadTexStageRegisters` is deliberately **not** decoded through that formula: the vendor DDX
validator masks its register set with `0xffff`, so bits `[23:16]` are the texture stage index and
`0xff` broadcasts to every stage **[VENDOR]**.

Two knobs are not read-only, are off by default, and say so in their parameter descriptions:

- `reqfifo_peek=1` drains up to ten words from the request-FIFO port. **A read of `WC_CG_REQ_FIFO`
  (`0x804c`, engine word `0x2013`) pops the FIFO** — that is how the vendor's request-status
  routine sees what the engine is choking *on* rather than only that it choked, but it consumes the
  evidence and anything behind it **[VENDOR]**.
- `cougar_probe=1` walks the engines by writing the routing register. On a multi-engine board a
  register read follows the current routing, so the default dump is **not attributable to one
  engine**; the walk fixes that but changes scanout composition while it runs, so it is only for
  an engine that still responds **[HW]**. The walk takes the producer lock with `mutex_trylock`, not
  `mutex_lock`, because the case the instrument exists for is a producer wedged while holding it
  **[INFERRED]**.

Two blind spots are worth stating in any port:

- **Every CPU-side idle ladder sees one engine.** Three of the four vendor drain rungs — DMA
  parked, graphics input FIFO empty (`WC_PY_GRFSTAT` `0x3014`, `(v & 0x3ff) != 0x100`), and
  `WC_STATUS` bit `0x4` — can all read idle while a rasterizer sweep is still in flight; the fourth
  rung is `WC_TC_STAT` (`0x4010`) bit 2 (`drm-wildcat/wildcat_regs.h`) **[HW]**.
- **This instrument cannot see a DMA-class wedge.** During a real DMA wedge it read *idle, no
  request error, request FIFO empty, last valid header `PassToken`* — indistinguishable from
  health. A DMA wedge shows up instead as `cur == next` in the DMA control block, which is what the
  recovery file reports **[HW]**.

### 15.2.4 The wedge report, and the read-twice lifecycle capture

`wildcat_recover` is read-only by default and reports what a wedge looks like from the registers:

```c
	seq_printf(m, "wedged            %s\n", wc_engine_is_wedged(wc) ? "YES" : "no");
	seq_printf(m, "cg_csr            0x%08x  (a DMA wedge leaves this reading IDLE)\n", csr);
	seq_printf(m, "dma ctrl/cur/next 0x%08x / 0x%08x / 0x%08x%s\n", ctrl, cur, next,
		   cur == next ? "   <-- cur == next: the chain is not advancing" : "");
	seq_printf(m, "ring_full         %u waits, %u timeouts (%u slots)\n", …);
	seq_printf(m, "draw_rejects      entry %u, tail %u, build %u; last: index %u "
		      "type %#x hdr %#08x ret %d\n", …);
	seq_printf(m, "pci command       0x%04x  (mem %s, bus-master %s)\n", …);
```

The rejection counters are not a duplicate of the log. The kernel's per-draw rejection message is
emitted **once per boot**, and a conformance run's deliberately bad streams consume it; the
per-site counters are the instrument that survives that **[HW]**.

Behind `lifecycle=1` the same file captures the whole restorable register set **twice and diffs
it**, flagging every field that differs between the back-to-back reads:

```c
		/*
		 * Capture twice and diff.  A field that differs between two
		 * back-to-back reads is either genuinely live … or is not
		 * state at all -- and either way it cannot be "restored" by
		 * writing the saved value.
		 */
		wc_lifecycle_save_tier1(wc, &a);
		wc_lifecycle_save_tier1(wc, &b);
#define WC_LC(f, nm) do { seq_printf(m, "  %-20s 0x%08x%s\n", nm, a.f,		\
			   a.f != b.f ? "   <-- NOT STABLE" : "");		\
		if (a.f != b.f) diff++; } while (0)
```

That one extra read retired two long-open questions on this board: one register returned four
different plausible-looking values under identical conditions and is write-only — the value a
whole work item had been built around was an artefact of the read path — and a group of
sensor-adjacent registers had an invariant low byte with upper bits that differed between a kernel
reader and a userspace one, so those upper bits are not restorable state **[HW]**. A value that
*looks* like a tidy bitfield is more dangerous than an obviously odd one, because it invites a
story.

The capture is **tiered by evidence, deliberately**. Tier 1 is every offset with a prior successful
read on this board. Tier 2 is opt-in (`lifecycle=2`) and logs each offset *before* touching it, so
a fault names its own cause:

```c
	for (i = 0; i < ARRAY_SIZE(tier2); i++) {
		drm_info(&wc->drm, "lifecycle tier2: about to read 0x%04x (%s)\n",
			 tier2[i].off, tier2[i].name);
		*slot[i] = readl(wc->regs + tier2[i].off);
	}
```

Two kernel panics came from reading offsets never read on this board — one from a blind sweep, one
from an offset justified "by symmetry". "The vendor reads it" is not sufficient warrant **[HW]**.

### 15.2.5 Bounded silicon experiments

Two files run experiments rather than reporting. Both are gated by *a module parameter and* a named
read, and both are written so a failure is legible.

The multisample probe snapshots the registers it will touch, runs named stages, restores them and
re-reads to verify the restore matched — and skips the restore when the engine wedged, because a
wedged board can fault on the very first recovery access
(`drm-wildcat/wildcat_dma.c`, `wc_msaa_probe_run()`). Its header states the discipline plainly:
*"This is deliberately a lab instrument, not production … state. Keep the experiment behind
`msaa_probe=1` and a named debugfs read until that question and cleanup are both answered."*
**[HW]**

The thermal probe answers a different problem: **a guard that cannot be shown to fire is not
evidence.** It provokes the interrupt it is testing by lowering the sensor's over-temperature trip
below the current temperature, waits for the handler and the worker, restores the trip point and
waits for the re-arm, reporting every step (`drm-wildcat/wildcat_i2c.c`, `wc_thermal_probe_run()`)
**[HW]**.

### 15.2.6 Rules for adding an instrument

1. Read-only by default. If a knob cannot be read-only, default it off and say *why* in its
   description — the reference driver's two engine knobs each name the exact damage they do.
2. Never read an offset that has no prior successful read on this board. Announce a first read
   before performing it.
3. Print the raw word beside any decoded value. The frame-signature reader prints the whole word
   next to the masked signature precisely because the one bit the vendor discards
   ([§15.3.1](#1531-the-register-protocol)) is the only bit that could explain a mismatch.
4. Prefer a counter to a log line for anything a test can consume: a once-per-boot warning is gone
   the moment a conformance run trips it.
5. Poison buffers the engine is expected to overwrite. The reference driver fills them with
   `WC_POISON_BYTE 0xa5` / `WC_POISON_WORD 0xa5a5a5a5` (`drm-wildcat/wildcat_kms.h`) so that "the
   engine wrote nothing" is distinguishable from "the engine wrote zeros" **[INFERRED]**.

---

## 15.3 The frame signature as a scanout oracle

### 15.3.1 The register protocol

| Step | Access | Meaning |
|---|---|---|
| arm | write `0` to BAR1 `0x80c8` (`WC_MISR`) | start a new frame signature |
| flush | read BAR1 `0x3040` (`WC_DMA_CTRL`) + memory barrier | the vendor's ordering flush |
| read | read `0x80c8` | bit 31 = valid; signature = value `& 0x3fffffff` |

The mask and the valid gate are the vendor's: the Solaris `jfb` driver's `jfb_get_misr` tests bit
31, masks with `0x3fffffff`, and copies exactly that to userland **[VENDOR]**. **Bit 30 is
discarded by the vendor without comment and its meaning is unknown**, which is why the reference
driver prints the raw word as well as the masked signature. The flush read is also the vendor's,
reproduced explicitly rather than left to fall out of code shape:

```c
static void wc_misr_access(struct wildcat_device *wc, bool arm, u32 *out)
{
	if (arm) {
		writel(0, wc->regs + WC_MISR);
		readl(wc->regs + WC_DMA_CTRL);	/* the vendor's flush */
	} else {
		*out = readl(wc->regs + WC_MISR);
	}
}
```

### 15.3.2 Measure a vendor sequence; do not replay it

The vendor's routine does three more things, and the reference driver adopts exactly one of them.
Both rejections were measured on this board **[HW]**:

| Vendor element | Verdict |
|---|---|
| mask `0x3fffffff` gated on bit 31 | **adopted** |
| flush read of `0x3040` + barrier | **adopted** |
| re-route the subsystem before arm and before read | **rejected**: the routed read never returned valid, so every sample fell through to the poll and reported the unrouted value anyway — and it broke frame atomicity, taking a cold swap-atomicity test from two distinct signatures to three. The producer lock serialises engine producers, but the display-select that completes a swap runs in the retrace interrupt handler, which does not take it; no available lock closes that window |
| bracket arm and read between two retrace edges | **rejected**: still never valid (the driver's precise poll returns as soon as the status bit appears, which is earlier in the blanking interval than the vendor's condition-variable wake, and the signature has not latched yet), and the bracket masked the subsystem interrupt long enough to delay the first swap, so a cold run sampled the pre-swap console frame as a third signature |

The general lesson is the one worth porting: a vendor sequence is evidence about the vendor's
context, not a specification. Measure each element separately, and record what a future re-attempt
must settle first.

### 15.3.3 Sampling discipline

Three rules, each of which has produced a false PASS when broken.

**Two signatures, not "looks right".** The swap-atomicity gate fills the two buffers with two very
different solid colours and swaps continuously while sampling. With an atomic switch every frame
is wholly one colour or wholly the other, so exactly **two** distinct signatures appear; a third is
a frame composed of both — a switch that landed mid-scanout. The test asserts this itself and fails
on more than two (`drm-wildcat/tests/wcswapmisr.c`; the suite runs it as
`./wcswapmisr 15 100`) **[HW]**.

**Do not sample in lockstep with swapping.** Arming waits for the next blanking interval, so a
sample taken immediately after a swap measures the *following* clean frame. Two single-threaded
orderings both passed with the bug present, which is why the gate swaps on its own thread **[HW]**.

**Take the positive control first.** A signature-based conclusion is admissible only after showing
the instrument can see the effect at all: with the feature under test disabled, two different clear
colours must produce two different signatures. Without that control an instrument can report PASS
while performing zero swaps — which had already happened here
(`drm-wildcat/tests/wcfcscanout.c`) **[HW]**.

A memory grab is the wrong tool for every question in this section, and the converse is also true:
a grab through the aperture issues no engine operation, so it is safe from a second shell while a
client draws, its worst case being a torn sample (`drm-wildcat/tests/probe/wcfbgrab.c`). Page flips
caught mid-read appear as horizontal bands; that is a sampling artefact, not a rendering fault
**[HW]**. Note also that a client's *own* pixel readback can return black for a frame demonstrably
on screen, when the API path routes through a staging copy that never reaches the driver's
readback hook **[HW]**.

---

## 15.4 Readback oracles

### 15.4.1 The aperture, with guard patterns and an explicit cache eviction

The 2D validator verifies engine results by reading the image plane back through the BAR0 aperture
with guard patterns rather than by looking at the screen. The aperture mapping is cacheable and the
engine writes video memory behind the CPU's back, so stale lines must be evicted between the engine
operation and the read (`drm-wildcat/tests/wc2dtest.c`):

```c
/* BAR0 is a cacheable (prefetchable) mapping; the engine writes VRAM behind the
 * CPU's back. Evict stale lines by reading a buffer larger than L2 (1 MB on
 * UltraSPARC IIIi) so each subsequent BAR0 read reloads current VRAM. */
#define THRASH_BYTES (4u << 20)
```

The same file hands out non-overlapping tiles so no cache line is ever read twice, which keeps the
eviction argument honest. Beyond the positive cases it covers every copy direction, overlap,
boundary, negative inputs and ordering — 33 subtests in all **[HW]**.

Two properties of the aperture are worth knowing before building a benchmark on it: read bandwidth
depends on the aperture *offset* (three quantised rates) while write bandwidth does not — found by
varying mapping protection, chunk size and offset one at a time
(`drm-wildcat/tests/probe/wcapread.c`) **[HW]**.

### 15.4.2 A drained ring is not a finished frame

The aperture cannot see everything. A retired DMA means the command was *consumed*, not that the
rasterizer's pixel writes are visible to a host read: one conformance test read back the previous
quad's colour for the fourth quad **[HW]**. Colour readback is therefore an **ordered engine
operation** ([chapter 12](12-buffers-and-presentation.md)), with the CPU aperture read kept only as the
arm that issues no command stream and so cannot wedge (`drm-wildcat/wildcat_main.c`,
`param_readback_engine`).

### 15.4.3 Cross-check two independent paths

The readback gate proves the ioctl by comparing it against a second, independent path for the same
rectangle, and then rules out a stale answer:

```
 * CLEAR to a known colour through the engine, read the result back, and require
 * every pixel to match -- then cross-check the same rectangle against the BAR0
 * aperture the other probes read, so a readback that silently returned a
 * constant or read the wrong place cannot pass.  A second clear to a different
 * colour rules out a stale first answer.
```

(`drm-wildcat/tests/wcreadback.c`.) That shape — *two paths plus a second value* — is the cheapest
general defence against an oracle that is merely self-consistent.

---

## 15.5 Raw engine probes before the API half

### 15.5.1 The pattern

For every feature, build the **direct-ioctl probe first** and the GL probe second. The raw probe
goes straight to the submission ABI — no GL library, no display server, no game — so it pins the
hardware rule at the layer no API test can isolate. The GL probe then pins the layers above it,
where the risk is a state-tracker mapping rather than silicon.

The reference tree states this per test. The polygon-stipple pair is the clearest example: the GL
tests check GL's rule, *which is the hardware's rule composed with the state tracker's row
inversion and the framebuffer's placement in the target — three transforms, one verdict*; the raw
test pins the bottom one on its own, reading the aperture directly, and it is the only cover for
the kernel validator's arm for that command (`drm-wildcat/tests/run-suite.sh`, `group_drm`)
**[HW]**. The logic-op and stencil pair carries the same note, with the specific hazards named:
the Gallium logic-op enumeration is not in X11 GX order, the Gallium stencil-op enumeration has
more values than the hardware has codes, and stencil readback must come from the hardware planes
rather than a stale software shadow.

Two consequences for a port:

- A userspace command stream must be built **little-endian with explicit conversion**, so the same
  source is correct on a big-endian host: *"The command stream is stored LITTLE-ENDIAN (the DMA
  device word order), built with `htole32()` so it is correct on the big-endian … host — this is
  the userspace side of the one documented endian boundary"* (`drm-wildcat/tests/wc3dtest.c`).
- **A successful ioctl is not acceptance.** An engine operation can retire its DMA and still leave
  the engine's DONE state unreachable, wedging the next 3D-to-2D transition. Follow any new engine
  operation with a known-good 2D operation before believing it **[HW]**. The suite encodes exactly
  that: `wc2dtest` runs twice, once alone and once after 3D work, because a fragment clear once
  left shared raster state selected and turned 33 passes into 11 passes and 22 failures.

### 15.5.2 What the direct-ioctl family pins

| Probe | Pins |
|---|---|
| `tests/wc2dtest.c` | 2D fills, every copy direction, overlap, boundary, negative and ordering cases, verified by aperture guard patterns ([chapter 5](05-2d-engine.md)) |
| `tests/wc2dupload.c` | the typed host-image upload, including a payload past the vendor command threshold, padded pitch, fail-closed inputs and plane preservation |
| `tests/wc3dtest.c` | the native submit ABI end to end: validate, ring queue, DMA-consumed fence, and the negative cases |
| `tests/wc3dtex.c` | texture upload/sampling across sizes, several resident at once, pool overflow refusal, coalescing on free, chunked uploads, and filling the whole pool high-address-first so an ignored address bit shows as a mismatch |
| `tests/wc3dstipple.c`, `wc3dlogicop.c`, `wc3dstencil.c`, `wc3dfog.c`, `wc3dngon.c`, `wc3dspec.c`, `wc3dlights.c` | one fragment- or geometry-pipeline rule each, at the layer GL cannot isolate ([chapter 9](09-geometry-engine.md), [chapter 10](10-fragment-pipeline.md)) |
| `tests/wcreadback.c` | the readback ioctl against the aperture ([§15.4.3](#1543-cross-check-two-independent-paths)) |
| `tests/wcswapmisr.c` | swap atomicity against the frame signature ([§15.3.3](#1533-sampling-discipline)) |
| `tests/wcvblank.c` | retrace interrupt delivery, media-stream-counter accounting, event-driven page flips, and restoration of the framebuffer that was active before the test |
| `tests/wcauth.c` | that submission stays reachable from an authenticated non-master client and stays refused on a render node |
| `tests/wc3dscene.c -F N -C` | that the rasterizer actually **covers** the viewport: N viewport-filling quads of distinct colours, then every sampled pixel and all four exact corners must be the last quad's colour, read out of the aperture |
| `tests/wc3dbatch.c` | cross-draw batching: one submission carrying three complete state blocks, and that the malformed variant is still refused |

The coverage arm of the scene probe deserves its own note: **a fill-rate figure means nothing if
the pixels were never written**, and a viewport or scissor one pixel short shows up at the corners
**[HW]**.

### 15.5.3 Adversarial ordering, and the blindness of a full-screen probe

A probe that clears, draws and reads in the obvious order cannot see a whole class of defect.

- In a full-screen window the framebuffer's placement is zero, so a write at the wrong end is
  hidden; and a probe that clears before reading hides it again **[HW]**.
- Deferred device state is invisible to a clear-then-read probe. The fast-clear tag is device-wide
  state that any draw can retire, so a probe that never puts a *different* engine operation between
  the state it sets and the read it takes cannot see a defect in that interaction
  ([chapter 10](10-fragment-pipeline.md)) **[HW]**.

The rule: **test in adversarial order.** Leave device-global state non-uniform with one client and
check it with another; put a different engine operation between the state you set and the read.
The conformance suite has caught two device-state defects here precisely because a test read
another process's leftovers **[HW]**.

### 15.5.4 Boundary probes: derive the coordinate map from the hardware

When a probe measures *where* something happens — a wrap boundary, a clamp edge, a threshold — two
rules apply, and the texture-border probe implements both
(`drm-wildcat/tests/probe/glnativetexborder.c`):

1. **Derive the coordinate map from the hardware, not from your own arithmetic.** Sweep the same
   geometry twice: once in a mode whose transitions can be trusted, and use *those* interior
   transitions to build the pixel-to-coordinate map; then read the mode under test through it.

   > *"Each axis is swept TWICE over the same geometry: a `CLAMP_TO_EDGE` control, which never
   > shows the border colour, and whose visible texel-index transitions give the affine map from
   > window pixel to texture coordinate … as the hardware computes it; [and] a `CLAMP_TO_BORDER`
   > run, whose outermost non-border pixel is converted to u through that same measured map."*

2. **Prove the boundary was inside the measurement.** The first version of that probe reported the
   border starting 0.4 texels early. It was not: the quad had run off the edge of the framebuffer
   and the sweep stopped before the boundary. **A truncated sweep looks exactly like the bug being
   hunted** **[HW]**.

Two supporting tricks: make the payload self-identifying — the probe's texel `(x, y)` carries
`red = 16x + 8`, `green = 16y + 8` so one sample names where it came from — and pick a probe colour
the data cannot produce (its border is `ff/00/ff`; red maxes at `0x78`).

A related failure is worth stating separately, because the probe in question passed every check it
was able to make: a stipple probe measuring the 1024×768 scanout **could not distinguish the real
row rule from two wrong ones, because 768 is a multiple of the 32-row pattern period**. A test with
an 80×80 drawable found the offset immediately — and, crucially, it *reports the map*, lighting one
row and one column at a time and saying which came back, so a wrong mapping is named rather than
merely detected (`drm-wildcat/tests/piglit/README.md`) **[HW]**.

---

## 15.6 GL probes: what makes a result quotable

### 15.6.1 Run inside the driver's own library environment

**A GL probe run outside the driver's library environment tests nothing.** It silently falls back to
the software bootstrap and every hardware assertion reads zero; one probe looked like a six-failure
driver bug for two debugging rounds for exactly this reason (`drm-wildcat/tests/run-suite.sh`, `group_mesa`)
**[HW]**. The suite's wrapper carries one further trap:

```sh
# mesa_run <tier> <name> <timeout> <native> <relative-binary> [VAR=val ...]
# Extra env assignments go through `env`, NOT as a shell prefix: a prefix
# assignment before a FUNCTION call is not reliably exported, so the variant
# would silently run in the default mode and pass for the wrong reason.
mesa_run() {
	tier=$1; name=$2; tmo=$3; native=$4; bin=$5; shift 5
	…
	"$tier" "$name" "$tmo" env -C "$MESA_DIR" meson devenv -C "$MESA_BUILD" \
		env "WILDCAT_NATIVE=$native" "$@" "$DIR/${bin#./}"
}
```

### 15.6.2 The renderer string is not enough — assert the counters

`GL_RENDERER` is fixed when the driver screen is created and keeps naming the native path even when
every draw diverted. The four strings the reference GL driver can report are
(`mesa/src/gallium/drivers/wildcat/wildcat_screen.c`, `wildcat_get_name()`):

```c
	return "Wildcat 4 / XVR-1200 (native draw submission)";
	return "Wildcat 4 / XVR-1200 (geometry firmware; softpipe bootstrap)";
	return "Wildcat 4 / XVR-1200 (DRM ABI; softpipe bootstrap)";
	return "Wildcat 4 / XVR-1200 (softpipe bootstrap)";
```

The failure this permits is concrete: a blanked display disables the CRTC, the driver's scanout
query finds nothing, every native batch is dropped with *no CRTC is scanning out* — and because the
driver replaced the software rasterizer's vertex-buffer backend, nothing is drawn at all. One pixel
probe reported 17 passes while measuring the software path **[HW]**.

So the client's exit statistics are the witness. The GL driver prints, at process exit, a block
covering frames and texture uploads, the wall-time split (pack, draw, swap, finish, texture),
between-flush time attributed to the application versus the driver, texture residency and
evictions, state-block full/partial/skipped counts, the swap ioctl split, hardware-transform draws
and triangles with a per-reason fallback census, submissions per frame with batch-cut reasons,
command-arena stalls, submitted batches with per-reason drop counts, and the software-divert line
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wildcat_report_drops()`). Its early return
carries the lesson:

```c
   /*
    * The divert counters are the instrument, so a run that diverted
    * EVERYTHING has to report -- that is precisely when the counters matter, and
    * bailing on frames/draws alone hid them.  [One fog test]
    * diverts every draw and printed nothing at all.
    */
```

The lines a gate greps are these:

```
wildcat: hardware T&L: %u draws (%u triangles, …) on the geometry engine, %u fell
         back to the draw module, %u dropped for an undecodable vertex format; …
wildcat: %u batches submitted; DROPPED prim=%u framebuffer=%u depth=%u
         fragment=%u scissor=%u; drawn-untextured: format=%u OVERSIZE=%u; hw-copies=%u
wildcat: diverted to softpipe: logicop=%u stencil=%u poly-stipple=%u second-color=%u
         fog=%u blend-equation=%u texture-program=%u cube-mipmap=%u two-unit-mipmap=%u
         3d-mipmap=%u cube-mirror=%u lod-bias=%u shader-depth=%u depth-sampler=%u stencil-depth-equal=%u hidden-unavailable=%u
         sw-owned-color=%u sw-owned-depth=%u; fog dropped on the draw module=%u
```

Three things about that block generalise to any driver with a fallback path:

- **The two software-ownership counters are sticky and latch each other.** One unnecessary divert
  can move a whole application onto the CPU permanently and invisibly while the renderer string
  still says native. A counter that *rises* is a hard failure, not a warning **[HW]**.
- **Correct pixels alone prove nothing.** One stencil probe passed all 78 of its pixel checks while
  68 of 69 draws ran on the software rasterizer **[HW]**.
- **Counters can be silent while a class of tests fails.** An ownership flag named for depth but
  used for the whole depth/stencil resource caused the driver to overwrite correct software
  stencil, costing 14 conformance tests with both ownership counters at zero throughout. Neither
  the suite nor the probes saw it; only the conformance profile did, because it is the only thing
  that maps those surfaces **[HW]**.

### 15.6.3 Reference arms: the same build with the feature switched off

Every feature has an environment switch that turns the hardware path off and restores the software
one, so an A/B needs no rebuild and the causality is unambiguous
(`mesa/src/gallium/drivers/wildcat/wildcat_vbuf.c`, `wildcat_cs.c`):

| Switch | Default | Reference arm it provides |
|---|---|---|
| `WILDCAT_NATIVE` | `1` (`2` renders to the screen even when the framebuffer is not scanout-sized; `0` = software bootstrap) | the whole native path |
| `WILDCAT_HWTL`, `WILDCAT_HWTL_READ`, `WILDCAT_HWTL_READ_LIT`, `WILDCAT_PACK_FAST`, `WILDCAT_FFL` | on | hardware transform, the token reader and its lit form, the fast packer, the C transform executor |
| `WILDCAT_NATIVE_QUADS` | on | filled quads under their own begin headers; 0 = triangle lists (`glwcquads` compares the two) |
| `WILDCAT_COLOR_CLAMP` | 2 | 1 = host clamp everywhere, 0 = never (`glwcclamp`'s mode) |
| `WILDCAT_HW_FLAT`, `WILDCAT_HW_FLAT_CORNER` | 1, 2 | `GL_FLAT` by the Cougar bit for position-dependent lighting; 0 = never, 2 = every filled flat draw (`glwcflat`'s second gate run). The corner is the one the packer rotates the provoking vertex to; anything but 2 is wrong on purpose |
| `WILDCAT_FOG`, `WILDCAT_LIT_FOG`, `WILDCAT_TWO_SIDED_LIGHTS`, `WILDCAT_PSTIPPLE`, `WILDCAT_LOGICOP`, `WILDCAT_STENCIL`, `WILDCAT_TEXENV`, `WILDCAT_USER_CLIP`, `WILDCAT_POLYGON_MODE`, `WILDCAT_LIGHTING`, `WILDCAT_TEXGEN`, `WILDCAT_NGON`, `WILDCAT_MIPMAP`, `WILDCAT_LINE_STIPPLE_HW`, `WILDCAT_TEXGEN_LINEAR`, `WILDCAT_TEX_MATRIX` | on | one pipeline feature each |
| `WILDCAT_TRACE`, `WILDCAT_TRACE_FRAME`, `WILDCAT_TRACE_NFRAMES`, `WILDCAT_DUMP_VS`, `WILDCAT_DUMP_FS`, `WILDCAT_TEX_DUMP` | off | tracing and shader/texture dumps |
| `WILDCAT_DRAW_TIMING` | off | the atexit report's per-draw pack and texture-sync times (a clock read is a system call under `vdso=0`) |
| `WILDCAT_DUMP_STREAM`, `WILDCAT_NO_SUBMIT` | off | dump the command stream and refuse to submit it — no engine, no display master needed |
| `WILDCAT_CLEAR_WAIT`, `WILDCAT_STATE_DELTA`, `WILDCAT_BATCH`, `WILDCAT_CS_ARENA_KB` | — | submission-path A/Bs |

Retiring a fallback by turning its condition into a switch, rather than deleting it, is the stated
pattern: the fallback stays as the reference arm and the two can be A/B'd on one build **[HW]**.

The kernel has the same pattern in run-time-writable module parameters. Overrides for a new engine
operation's frame words (`copy_gcr`, `copy_anchor`, `copy_pos_scale`, documented as debug with `0`
meaning the built-in value) turned a rebuild-and-reload bisect into a sysfs sweep **[HW]**.

### 15.6.4 Probe vocabulary, and the only way into the gate

Probes live apart from the regression tier and are **expected to fail**
(`drm-wildcat/tests/probe/README.md`): *"These are diagnostics: they are expected to fail, they are
deliberately not wired into `make test`, and a failure here means nothing about whether the driver
regressed."*

The promotion rule is explicit and is the only route in: *the day a probe passes on hardware, move
its source back to the regression directory, add it to the built-test list and to a regression
group, and say so in the commit message.*

One build trap is worth copying: a probe that includes the ABI header by relative path from the
probe directory can silently resolve to a **stale copy**, after which every probe there dies at the
discovery ioctl with a bare "Invalid argument". The reference build target therefore refreshes the
headers and compiles in a mirror directory so the include resolves to the fresh copy, installing
the binary elsewhere (`drm-wildcat/Makefile`, `probe-deploy`) **[HW]**.

---

## 15.7 Host oracles: gates that need no hardware

`make -C drm-wildcat test-host` runs a set of oracles on the development machine. They are the
cheapest gate in the project and they catch the class of error that is most expensive on the board.

### 15.7.1 Literal reference, and independent transcription

Two complementary shapes:

**A literal hardware-proved reference.** `tests/check_wc3d_client.c` stores the exact 101-word,
17-entry stream that passed on hardware, verbatim:

```c
/*
 * The reference vector is not recomputed from the emitter: it is the literal
 * 101-word, 17-entry stream that passed on [the] hardware … Any drift in the
 * emitter, in the viewport arithmetic or in the producer ordering therefore
 * fails here rather than on [the board].
 */
static const uint32_t proved[] = {
	0x1d000010, 0x3f800000, 0x00000000, …
```

**An independent transcription.** `tests/check_wc3d_fastclear.c` transcribes the frames *by hand
from the vendor evidence, not from the header under test*, so a change to the builder that alters a
single word fails; and where an operation word can be computed, it computes it from the vendor's
own arithmetic and then asserts the vendor's literals fall out of it — *"that equivalence is the
whole reason we are allowed to compute the word instead of hard-coding it."* **[VENDOR]**

The clock oracle (`tests/check_wc_pll.c`) shows the third useful shape — comparing a shipping
solver against a branch-faithful transcription of the vendor's solver **over the entire request
range**, which is what proves a deliberate simplification sound, plus the encoder against words
read off live silicon and the documented bounds ([chapter 4](04-display-and-modeset.md)) **[HW]**.

### 15.7.2 Rules-composed oracles, and why frozen word lists rot

`tests/check_mesa_draw_stream.py` gates the streams the GL driver emits, reading the output of a
dump-without-submitting run. The transform, the baseline state and the trailer are literal
hardware-proved words; everything whose shape depends on driver state is **composed** by the checker
from the rules the vendor's validators were traced to. A frozen list of expected words cannot tell
"composed wrongly" from "composes one more thing", and that is the only question a gate is for: as
the driver grows, a frozen list reports failures against a correct driver **[HW]**.

The same file checks **payload byte order rather than working around it**: the dump prints words as
the host sees them and the packer has already written the primitive payload little-endian, so on a
big-endian host those words print byte-reversed while the surrounding command words do not — which
means a packer that stopped writing little-endian floats fails the gate on a little-endian
development host, with no hardware round trip **[HW]**.

The gate captures both arms itself, in one command (`drm-wildcat/Makefile`, `mesa-stream-gate`): a
capture step done by hand is a step nobody takes, and the checker then drifts behind the driver
**[HW]**.

### 15.7.3 The static register-coverage audit, and the refactor oracle

`tests/regaudit.py` turns *"what silicon do we still never touch?"* from archaeology into a query.
It **parses the register header** for the map, the four bank windows and the load formula rather
than duplicating them, decodes both raw literals and macro forms across the kernel and GL driver
trees, strips comments and string literals first (a word quoted in prose is documentation, not a
register write), and classifies each register by the role of the file that drives it. It also keeps
an explicit list of words in the bank-opcode range that are **not** bank loads — geometry begin
words and one ASCII pattern in a benchmark — so the decoder cannot invent register writes.

Two forms matter:

- `make regaudit-check` fails if any word in the `0x61`–`0x64` range does not decode, which catches
  a mistyped register name or a bank/offset pair outside its window.
- `regaudit.py --sites` prints one line per decoded site; that is how a refactor proves it changed
  no command word.

### 15.7.4 Vendored-header drift

The GL driver carries byte-identical copies of the kernel's client emitter, the register map and
**two** copies of the ABI header. The host oracle target compares all four with `cmp`. That check
exists because one of the ABI copies had already sat a revision behind the kernel, with nothing
checking it (`drm-wildcat/Makefile`) **[HW]**. The display driver does the same from its own build:
a test registered in `meson.build` compares its vendored ABI header against the canonical kernel
one (`xorg-video-wildcat/tests/meson.build`, `wildcat-uapi-sync`).

---

## 15.8 The on-target suite: two tiers, one result vocabulary

`drm-wildcat/tests/run-suite.sh` runs on the board and is driven from the development host by
`make test` / `make test-<group>`.

### 15.8.1 Regression versus probe

```
#   REGRESSION  Proven on hardware and expected to keep passing.  A FAIL here
#               means something broke; `make test` gates on it. …
#   PROBE       Bring-up diagnostics for functionality that is not implemented
#               or not yet proven. … They are EXPECTED to fail and never gate
#               anything.  Promote a probe to REGRESSION the day it passes …
#
# Every test prints one line: RESULT <name> <status> <detail>, with status in
# PASS FAIL XFAIL XPASS SKIP.  SKIP is only ever for a missing prerequisite
# (module not loaded, no DISPLAY, no Mesa) -- never for a test that ran.
```

The current groups are: `drm` (25 device tests) and `fb` (one framebuffer test) as the regression
tier; `mesa` (13 entries, several of them promoted probes run as gates), `multitex` (7 probes),
`depth` (a slower depth gate plus a 2D validator after it), `texdraw` and `xorg` as probe groups.

### 15.8.2 Expected-failure bookkeeping that cannot rot

A known-broken regression test is **listed, not deleted**:

```sh
# Regression tests that are currently broken.  Each needs a reason and the
# commit the failure was last reproduced at, so it cannot become a dumping
# ground.
XFAIL=""
```

The entry reports `XFAIL` when it fails as expected and `XPASS` — **which fails the run** — when it
starts working, so the list cannot silently accumulate. It is empty in the current tree.

### 15.8.3 Preconditions, timeouts, skip discipline

Every group checks its prerequisite and skips cleanly (`have_module()` tests for the device node,
the framebuffer group for `/dev/fb0`, the display groups for a display connection), so the same
script runs on a machine with no hardware. Every test has its own timeout, and a timeout is
reported as a failure with the elapsed bound. The runner calls `sync` before each hardware test:

```sh
	# A kernel fault can require a hard reset of this development target.
	# Start every hardware test with no unrelated filesystem writes pending.
	sync
	out=$(cd "$DIR" && timeout "$tmo" "$@" 2>&1); rc=$?
```

One diagnostic shape is worth memorising: **failing roughly two thirds of the 2D validator's
subtests (21 of 33) is the signature of "no display-device master", not of a rendering bug.** A
display server that has not finished releasing the device produces exactly that pattern, and it
cost a gate cycle and a misattribution before the harness waited on the condition instead of
sleeping **[HW]**.

---

## 15.9 Conformance: a curated OpenGL 1.3 profile

The hardware ceiling is OpenGL 1.3 ([chapter 11](11-textures.md), [chapter 9](09-geometry-engine.md)), so the
conformance criterion is a curated profile of exactly that, run on the native path at the shipped
defaults (`drm-wildcat/tests/piglit/wildcat_gl13.py`).

### 15.9.1 Choosing the profile

The four core groups plus the four extension groups promoted into GL 1.3, because *"the
`!opengl 1.3` group is only four tests … [the conformance suite] files most GL 1.3 coverage under
the extension that was promoted into 1.3, not under the core version"*:

| Kept | Why |
|---|---|
| `spec@!opengl 1.0` … `spec@!opengl 1.3` | the core versions |
| `spec@arb_multisample` | promoted in GL 1.3 |
| `spec@arb_texture_cube_map` | promoted in GL 1.3 |
| `spec@arb_texture_compression` | promoted in GL 1.3 |
| `spec@ext_texture_env_combine` | the same combiner state machine as the promoted ARB extension, which has no dedicated group — *the difference is recorded rather than hidden* |

The profile then **names the promoted extensions that have no dedicated group at all** — vertex
arrays, texture objects, copy/subtexture, polygon offset, blend logic op, 3D textures, packed
pixels, rescale normal, separate specular colour, texture edge clamp and LOD, draw range elements,
multitexture, texture env add/dot3, border clamp, transpose matrix — *"so the gap is explicit
rather than implied"*, and lists the core tests that do reach each of them. That is coverage, not a
substitute for a dedicated group.

Everything first required by GL 1.4 or later is **deliberately excluded even where the driver
advertises the extension string**, on the ground that advertising above the hardware ceiling
invites silent CPU fallbacks.

One consequence for counting: **a skip for an extension or configuration the hardware does not
have is a correct result, not a work item.** The only skips that are work are the ones caused by
the harness or a missing guard. Turning a hardware skip into a software fallback to move a count
is forbidden **[HW]**.

One test is replaced by its sampled form, and the reason is a general warning
([§15.9.5](#1595-counting-tests-subtests-and-abort-at-first-failure)):

```python
# TestDict refuses to overwrite an existing name with a different command
# ("Two tests have the same name!"), so replace, don't assign over.
del profile.test_list[_combine]
profile.test_list[_combine] = \
    PiglitGLTest(['ext_texture_env_combine-combine', '--quick'])
```

### 15.9.2 Running it

`drm-wildcat/tests/piglit/piglitrun.sh` enforces four flags, each for a stated reason:

```
#   -1        no concurrency.  The driver serves one GL client at a time and
#             parallel clients render to the same screen and hold pool blocks.
#   -p glx    the window-system path the games and the DDX actually use.
#   -s        sync results after every test, so a wedge does not lose the run.
#   --dmesg   record a per-test kernel-log difference.  It filters to
#             notice-and-above, so [the driver's] informational lines do
#             not trip it, but a driver warning or error turns pass into
#             dmesg-warn / fail into dmesg-fail.
```

with a per-test timeout (900 s by default). It refuses to start without the bench lock
([§15.11](#1511-benchmarks-as-regression-instruments)), without a display connection, or with any
game client alive.

**The scanout gate runs at both ends.** Screen blanking disables the CRTC; with no valid mode the
driver finds no render target, drops every batch, and — because it replaced the software
rasterizer's backend — *nothing* is drawn, in hardware or in software, so every test reads back
black. The runner unblanks, disables the screensaver, and refuses to run if a standalone probe that
reproduces the client's own controller walk (`tests/probe/wccrtcprobe.c`) finds no scanning-out
controller. It re-checks afterwards, because a display that blanked mid-run makes every later test
a measurement of a blank screen.

**Every result set carries a manifest** (`environment.txt`): date, profile, extra arguments,
native/control mode, the conformance tree's commit *and its full local diff*, the GL driver's
commit, the build identifiers of both shared libraries and of the kernel module, the kernel version
and command line, the console log level, the screensaver state, the screen dimensions and every
module parameter. **A result whose recorded local diff is missing a hunk is not quotable** **[HW]**.

**The run's failure must be the wrapper's failure.** A profile that crashed at load produced no
results, the summary step then died on the empty directory, and the pipeline's masked exit let a
detached chain print a success sentinel over a run that never happened — so the inner script
propagates the run's exit code explicitly.

### 15.9.3 The software control arm — a filter, not a verdict

`NATIVE=0` runs the same driver screen on the software bootstrap:

```
# NATIVE=1 the native draw path (the thing under test), 2 to render to the
# screen even when the framebuffer is not scanout-sized, 0 for the softpipe
# bootstrap.  0 is the control arm: a test that fails there too is not ours.
```

That is a valid first filter and it has a named limitation: **the control arm shares the state
tracker and API core with the native arm**, so shared-code bugs and test bugs hide behind it. An
audit of four failures the arm had disqualified found three test bugs and one real upstream core
bug — the class was empty **[HW]**. Treat that disqualification as a root-cause lead, not an
endpoint.

### 15.9.4 Triage from the driver's own words

`tests/piglit/piglit_triage.py` reads the raw results and prints totals by result **for tests and
for subtests separately**, per-group counts, the most informative output lines per failure, and the
recorded kernel-log difference. Its centrepiece is a table keyed on the driver's own log strings:

```python
# What the driver itself says it did … A test whose output carries one of these
# did not fail "at GL": the driver reported, in its own words, that it did not
# render what GL asked for.  Order matters -- first match wins, most
# destructive first.
DRIVER_CAUSES = [
    ('no-scanout',       'no CRTC is scanning out',   'nothing drawn: … no render target'),
    ('fb-not-scanout',   'refusing native draw into a', 'nothing drawn: … not the scanout size'),
    ('submit-failed',    'SUBMIT/',                   'a submission ioctl failed'),
    ('non-triangle-prim','only triangle lists are',   'geometry dropped …'),
    ('native-batch-drop','dropping a native batch',   'geometry dropped for another stated reason'),
    ('texture-unsupported','sampler view target',     'drawn untextured …'),
    …
]
```

Any driver worth testing should emit sentences specific enough for such a table to exist.

### 15.9.5 Counting: tests, subtests, and abort-at-first-failure

The suite's summary tool and the raw results count **different things**, and both numbers are
legitimate: the curated profile is a few hundred *tests*, while the summary's pass column counts
*subtests* and is an order of magnitude larger. Always say which one a figure is, and **never
compare a subtest total against a test total**. The triage tool prints both, which is the safe
habit; the automated chain greps the summary's status lines, so figures quoted from it are
summary-level.

**A test whose historical run time looks suspiciously fast may have been aborting at its first
failing probe.** The exhaustive texture-combiner test never completed on this host: for a long
period it aborted in about 0.8 s, and once the silent wrong rendering behind that was fixed, the
full matrix exceeded the 900 s timeout *even on the pure software arm* — so the timeout is the
test's size, not the driver. Its own sampled mode (every 67th combination, a prime stride, so every
structural family is hit) passes in about 5 s and is strictly more coverage than any earlier run
**[HW]**.

### 15.9.6 The per-test diff rule

**A "zero regressions" claim is a per-test diff of the sorted result lines against the last result
set accepted as the reference**, not a headline count and not the suite's own regressions line —
which, in a single-result run, compares against nothing. Diffing against the run that *introduced*
a bug hides it, which is how one regression shipped **[HW]**.

```sh
diff <(grep -E ': (pass|fail|crash|skip)$' old/summary.txt | sort) \
     <(grep -E ': (pass|fail|crash|skip)$' new/summary.txt | sort)
```

The only acceptable diff is the change's own tests moving.

**A green gate is necessary and never sufficient.** A windowed-alpha shortcut passed the full gate
and regressed 72 conformance tests in one profile; the per-test diff was the only instrument that
saw it **[HW]**.

Because a full profile takes about 13.5 minutes and the gate 6–20, iteration uses test-name regexes
or named subset files, and the full run is spent at a category exit. Named subsets are committed
beside the profile (`drm-wildcat/tests/piglit/*.txt`: a smoke set, a texture-format set, a
point/line set, a compressed-format regression set).

### 15.9.7 Test bugs on a big-endian, NPOT-less GL 1.3 host

The conformance suite is written against hosts this board is not, and the fixes belong in the
suite's local patch set with a documented reason — **never in the driver**
(`drm-wildcat/tests/piglit/README.md`). Five recurring classes:

| Class | Symptom | Example |
|---|---|---|
| Big-endian texel fill | a texture filled by storing a host word and uploaded as bytes samples the wrong channel | a "green" texel reads as blue on a big-endian host; the driver sampled exactly what it was handed |
| Big-endian colour constants | colour words passed through a byte-pointer cast | green renders magenta with zero alpha, blue renders yellow, red survives |
| NPOT default window | the default 160×160 window is not a power of two, and this hardware has no non-power-of-two textures (the sampler's configuration word carries only the log2 of each extent), so a test sizing a texture from the window dies on an API error before exercising anything | re-run at a power-of-two size to tell an API rejection from a driver fault |
| NPOT without requiring NPOT | a test uses a fractional size such as `64/3` and calls the specification-mandated rejection a failure | fixed while preserving the test's actual subject |
| GL-3-era framebuffer assumptions | a depth-only framebuffer object is reported *incomplete draw buffer* on a GL 1.3 host until the draw and read buffers are set to none | measured across nine attachment shapes, identically on both arms; depth-plus-colour is complete in every case |

A sixth is not an endianness or extension problem but a probe-point problem: a check that reads a
point lying exactly on a colour-interpolation diagonal, where a channel legitimately reaches zero,
fails a conformant rasterizer that hits the diagonal dead on — while a software rasterizer's
rounding happens to give one 255th there, so the control arm never trips.

After any rebase of the conformance tree, re-apply the patch set, copy the profile back, rebuild,
and **take a fresh baseline**: upstream adds and removes tests inside the kept groups, so totals do
not carry across a rebase.

Three local instruments are kept deliberately **out** of the profile — an anti-aliased-line
coverage profiler, the stipple pattern test, and a flat-colour readback bisect — because *adding a
test to the profile makes every earlier pass/fail count incomparable*. Two notes about them
generalise: an instrument sometimes has to live inside the conformance harness because that harness
already owns the framebuffer, projection and visual the failing tests use (an ad-hoc probe drawing
into a full-screen window measured something else entirely); and a pattern instrument must be run
**both ways** — the arm with the hardware feature off must also pass, because that is what says the
test is right rather than the driver being self-consistent.

---

## 15.10 The gate: gate first, measure second

`drm-wildcat/tests/probe/gaterun.sh` welds correctness and performance together and refuses to
print a number if any gate fails:

The dual-head arm is opt-in: `DUAL_HEAD=1 gaterun.sh <tag>` runs it before the
single-head suites. Both displays must be connected and awake; the TV drops HPD
in standby. The default gate covers one display. Record a separate dual-head
result when validating both display pipelines.

```
# gaterun.sh -- gate FIRST, measure second.  Never quote an fps without this.
#
# A performance number from a build whose correctness has not been re-checked is
# worse than no number: it is the number you act on.  [A] change [once] made
# Quake III 60% faster by having the kernel reject most of its
# submissions, and the counters looked plausible.
```

### 15.10.1 The arms, and the arm-count check

| Order | Display server | Arm | Kind |
|---|---|---|---|
| 1 | down | `run-suite.sh regression` | gate |
| 2 | down | `WILDCAT_MESA=1 run-suite.sh mesa` | gate |
| 3 | down | `run-suite.sh multitex` | gate |
| 4 | down | `wc3dscene $SCENE_ARGS` | measure — direct ioctl, needs display-device master |
| 4b | up | the pixel-probe loop | gate — one hardware pixel probe per feature |
| 4c | up | `run_glwchidden.sh` in both `table` and `accum` modes | gate — hidden-image resource failure and lease lifetime ([§12.5.8](12-buffers-and-presentation.md)) |
| 5 | up | `glwcscene -n $SCENE_ARGS` | measure — the same scene through GL |
| 6 | up | `matrix_square_rotating` | measure — full-screen textured quads |
| 7 | up | `planet_asteroid_belt_bench --no-fog` | measure — lighting and display lists |
| 8 | up | `q3vogons.sh` | measure — game 1 |
| 9 | up | `q2baseline.sh` | measure — game 2 |

Arm 4c is the newest and shows why the table is worth keeping honest: it drives a windowed GL
client while eight other files hold every hidden-image slot, and again while a separate file owns
the accumulation buffer, and requires the client to deliver correct pixels through software
without disturbing IMAGE0 outside its own window — then checks that releasing the holders lets it
recover.

**Count the arms mechanically, in the script that will actually run**, and never quote a number
from memory. The current file is itself an example of why: its header comment lists nine pixel
probes on arm 4b while the executable loop iterates seventeen. The loop wins — it is what runs —
and the stale comment is a live instance of the harness rot the same file warns about.

The gate is anchored on the suite's **final** summary line, because per-test result lines carry
their own "N failed" text and an unanchored search once passed a run whose summary said otherwise:

```sh
	if ! grep -q "^== .* 0 failed" "$log"; then
		echo "### $name GATE FAILED -- refusing to measure; see $log"
		exit 1
	fi
```

Four environment rules are enforced by the script itself:

- **Load the module the way production does.** A plain load leaves the indirect-execute parameter
  off, drops the multisample feature bit and fails that pixel arm; a stale
  no-framebuffer-console parameter fails the retrace, readback and scene-fill arms **[HW]**.
- **Wait on the condition, not an interval.** `x_down()` polls for the display server to exit with
  a bounded timeout and an explicit failure, because three seconds is not always enough after a GL
  session and the failure mode reads as a rendering regression
  ([§15.8.3](#1583-preconditions-timeouts-skip-discipline)).
- **Start the display server with the lock descriptors closed.** The benchmark wrapper holds its
  host-wide lock as an open descriptor, and a session-leader child inherits it: a display server
  started inside a locked run keeps that lock alive for its entire life, and every later benchmark
  is then refused for no visible reason. `x_up()` starts it with `3>&- 4>&- 5>&-` **[HW]**.
- **Disable screen blanking after every server start.** The server-up half runs well past the
  default screensaver timeout, and a blanked controller does not fail loudly
  ([§15.6.2](#1562-the-renderer-string-is-not-enough--assert-the-counters)).

### 15.10.2 Per-arm acceptance predicates beyond pass/fail

Nearly every pixel arm carries its own predicate on the client's exit statistics, and they are not
all of the same shape. Four kinds:

**Native statistics must be clean** — positive submitted batches, positive hardware-transform
draws, zero relevant diverts, zero fallbacks to the software geometry stage:

```sh
			if ! grep -aqE 'wildcat: [1-9][0-9]* batches submitted' "$log" ||
			   ! grep -aqE 'wildcat: hardware T.L: [1-9][0-9]* draws' "$log" ||
			   ! grep -aqE 'geometry engine, 0 fell back to the draw module' "$log"; then
				echo "### GATE FAILED: $probe pixels passed without clean native statistics"
```

**A divert must be present, not absent.** The texture-environment arm requires both native batches
*and* a non-zero texture-program divert, because the silent fall-through it replaced rendered three
environments wrong with zero counters; the cube arm requires native faces *and* a non-zero
mipmapped-cube divert, because correct mipmapped pixels can only come from software on this
hardware and a driver that quietly samples level 0 natively would pass pixels while rendering real
applications wrong **[HW]**.

**An exact counter delta.** The accumulation arm requires the literal line
`counter delta  : clear 5, load 2, accum 1, return 7, mult 1, add 3; failures 0` plus two lifetime
assertions, because the software shadow for that feature is deliberately authoritative and correct
pixels alone prove nothing about hardware execution.

**A pinned module parameter for the duration.** The fast-clear witness must run with the tag armed
unconditionally; under the module's auto default (a context whose tag a draw had to materialise
stops arming) its later cases would run ordinary clears and pass without testing the arm. The gate
saves the parameter, pins it, and restores it afterwards.

The two measured full-screen arms assert the renderer string before reporting — running outside the
driver's library environment silently measures the software rasterizer — and both force the
swap-interval override off, because the display driver invents a 60 Hz media-stream counter and
caps any client that does not turn it off itself ([chapter 12](12-buffers-and-presentation.md)) **[HW]**.

A missing probe binary reports `GATE SKIPPED` with the command that fixes it, rather than passing
silently.

### 15.10.3 Ship the harness from one source

Hand-placed copies of harness scripts on the target rot, and a gate that runs fewer arms than it
should can still exit zero **[HW]**. So a deploy target ships `tests/probe/*.sh` **from the one
repository copy to both directories the gate uses** — the gate is invoked from one and calls its
helpers by absolute paths in the other — and the two copies cannot drift apart
(`drm-wildcat/Makefile`, `gate-deploy`). *A gate that silently covers less than it claims
is worse than no gate: it converts "untested" into "passed".*

For an unattended category exit, `tests/probe/gl13chain.sh` runs the gate and then one full
conformance profile, detached, ending with an explicit `=== DONE rc=N` sentinel. It prints the
module checksum, the loaded module's source version and the GL library's build identifier before
anything runs, so the result can be attributed later; it refuses to start if anything but the
display server holds the device or if a gate, game or scene probe is running; and it excludes
itself with a lock rather than a process query, because a command substitution's own subshell
inherits the script's name and refused the very first run **[HW]**.

---

## 15.11 Benchmarks as regression instruments

### 15.11.1 One workload at a time

`drm-wildcat/tests/probe/benchlock.sh` is mandatory for any timed run: an exclusive host-wide
`flock`, a refusal if any game, profiler, conformance run or memory-bench client is alive, a full
environment manifest (kernel command line, log level, module build identifier, every module
parameter, compiler, CPU, and the explicit note that this platform exposes no frequency governor to
pin), and kernel-log snapshots either side of the run so *any* line emitted during it invalidates
the measurement.

Two details of that wrapper are load-bearing:

- **A non-blocking lock says nothing when it loses.** A stopped chain that still holds the lock
  makes every later run refuse silently; the wrapper and the profiler print an explicit refusal
  line **[HW]**.
- **Hide the console cursor for the duration.** The framebuffer console's blinking cursor is a
  continuous engine producer competing with 3D submission for the same engine and lock. Measured
  with a 32-deep full-screen fill, cursor visible / hidden / visible again:
  **396.1 → 417.2 → 397.0 Mpixel/s, i.e. it costs 5.1 %** **[HW]**. Disabling the blink alone is
  not enough once the terminal has been told to hide the cursor; restore it on the way out.

### 15.11.2 Probes before games; extend the probe rather than reason about a game

Benchmark a driver change with the raw and GL scene probes first. When a batching change measured
as a 13 % game regression, adding one knob to the probe reproduced the effect in 30 seconds and
isolated it to a kernel sleep with a floor at the configured timer rate; the same change then
became a 71 % win **[HW]**. If the probe cannot express the workload, extend the probe.

### 15.11.3 The matched scene pair

`tests/wc3dscene.c` and `tests/probe/glwcscene.c` render the identical scene — same generator,
seed, camera, per-frame rotation, triangle count and size — one straight down the ioctl and one
through the GL stack, so **their difference is the GL stack's overhead** and localises a regression
to the submission path or above it. Both report the median of three repetitions with the spread and
a stage breakdown, so a regression in one stage is visible instead of averaged away. The gate
passes one shared argument string to both, so they cannot drift apart:

```sh
SCENE_ARGS="-t 4000 -s 0.05 -r 3 -T 10"
```

**Their presentation defaults are opposite on purpose**, and getting it wrong makes the two numbers
incomparable:

```
 *     glwcscene   swaps by default;  -n turns it OFF
 *     wc3dscene   does NOT swap;     -S turns it ON
 *
 * So the matched pairs are  `glwcscene -n` == `wc3dscene` (draw+drain only)
 * and  `glwcscene` == `wc3dscene -S` (present every frame).  Presenting locks
 * the loop to the … retrace, so a presented run measures the swap path and
 * a non-presented one measures the draw path -- never compare across that line.
```

The direct-ioctl probe links no GL stack, which makes it a useful *"is this even possible"*
control: no change above the kernel can move it. The three-rung ladder is `wc3dscene` (kernel
only), `glwcscene` (kernel plus GL plus display driver), and a game (everything).

**Two games are not redundant.** On one occasion the second refused a draw on 2 runs out of 2 where
the first refused one on 3 of 12, and it was the second that made the failure impossible to dismiss
as noise; the two also stress different state, one driving depth, alpha and texturing together
through a combined fragment block the other never emits **[HW]**.

### 15.11.4 Drift, and why arms must be interleaved

Numbers move without code changes **[HW]**:

| Observation | Figure |
|---|---|
| Ten consecutive runs of one game arm in a single boot, nothing changed | 33.9 → 32.5 fps, at a steady 48–49 °C, well below the thermal trip |
| Absolute numbers across one afternoon, identical code | drifted 10–15 % |
| The direct-ioctl scene probe: spread *inside* one run | 0.4–1.9 % (that is what it prints) |
| The same probe: spread *between* runs on the same boot | ~13 % — one gate read 0.892 Mtri/s, two re-runs minutes later read 1.009 and 0.978 |

So: **anything below about 1 fps must be measured with the arms interleaved in one sitting**, not
back to back, with both passes reported rather than a mean. `tests/probe/ablib.sh` does this for
two library builds — it runs each arm `A B`, `B A`, `A B` … across rounds, swaps by rename with a
hash check (never an in-place overwrite of a mapped file), restores the original file on exit
whatever happens, and reports per-side medians to a CSV. Its signal handling carries one general
lesson: *a signal must END the run — a trap handler that merely restores would let the script
continue into its next swap.*

When an arm moves, triage in four steps before attributing it: (1) can the change even reach that
arm — the direct-ioctl probe and the three suite tiers link no GL stack; (2) do the *other* arms
through the same code move; (3) is it reproducible on one boot; and only then (4) rebuild the
previous commit and A/B on that boot. The first three take minutes, the fourth about twenty
**[HW]**.

Finally, know what each arm *can* move. An arm whose draws divert to software measures the software
path — zero batches submitted, one diverted feature and sticky ownership taking the rest with it —
and its number is then no regression signal for anything else. Read the counters before the number
**[HW]**.

### 15.11.5 Pinning the environment

**The refresh rate is part of every frame-rate number**, because the frame clock is quantised to
blanking edges and a full-screen client can inherit the current desktop refresh. One game's chosen
resolution exists only at the lower rate on this monitor, and a killed client never restores the
mode, so every client started afterwards sat on a two-edge ladder — one benchmark sat there
unnoticed for an entire profiling run **[HW]**. Every timed arm therefore starts from, and every
stop returns to, a pinned mode and rate:

```sh
MODE=${1:-1024x768}
RATE=${2:-75.03}
…
	# The RandR 1.1 form (-s/-r) cannot select the rate on this server
	# ("Rate 75.03 Hz not available for this size"); the 1.2 form can.
	xrandr --output "${out:-DVI-I-1}" --mode "$MODE" --rate "$RATE" …
…
	[ "$new" = "$MODE@$RATE" ] || { echo "### WARNING: screen mode is NOT the pinned one"; exit 1; }
```

(`drm-wildcat/tests/probe/screenmode.sh`.) The gate also restores the mode after the second game
arm, because that client mode-sets to its own resolution regardless of the command line and
rewrites its configuration on exit.

**Any client variable an A/B sets must be pinned in the harness afterwards.** A game that archives
its configuration keeps a one-off texture-filtering setting for every later run — a silent +15 %,
because the fill is texel-fetch bound **[HW]**. Pin the full quality set on every run, the filtering
mode included.

**Quiet the console before any timing.** See [§15.12](#1512-measurement-hygiene-the-traps-and-their-symptoms).

### 15.11.6 CPU milliseconds per frame, and the swap split

**Do not launch a client under a profiler** — that records loading, initialisation and map setup.
`drm-wildcat/tests/probe/benchprofile.sh` starts the client exactly as the gate does, waits until
it is *actually rendering* (the kernel swap counter advancing by a real frame's worth over a
two-second window, since loading and menus do not swap), warms it, then attaches to the running
process for a delimited interval with the driver's state file snapshotted at exactly the same
boundaries:

```sh
cp $STATE $OUT.state0 2>/dev/null || true
S0=$(swaps); T0=$(date +%s)
case "$MODE" in
task) perf stat -e task-clock,context-switches -p "$PID" -o $OUT.stat -- sleep "$DUR" … ;;
cg)   perf record -e cycles -F 499 --call-graph fp -p "$PID" … ;;
flat) perf record -e cycles -F 997 -p "$PID" … ;;
stat) perf stat -e cycles,instructions -p "$PID" … ;;
esac
T1=$(date +%s); S1=$(swaps)
cp $STATE $OUT.state1 2>/dev/null || true
```

The self-timed benchmarks are told to run past the sampled interval so they **exit on their own**
afterwards and their exit-time driver report lands in the log; a force-killed client prints
nothing.

Two closing computations make the run quotable:

- **CPU milliseconds per frame against wall milliseconds per frame** — how far a frame is from a
  blanking edge, and what an un-quantised present would buy — from the task-clock count over the
  interval and the swap-count delta. The script also prints it in blanking periods (13.333 ms at
  the pinned rate).
- **The per-frame swap split** from the kernel counters: drain, finish, the whole swap ioctl, and
  the time clients spent in wait ioctls, plus the change in the number of producers that slept
  behind a held swap.

Two constraints on the profiler itself: this processor exposes only about two hardware performance
counters, so a mode must never request more than two or the result is multiplexed and scaled; and
the kernel is built without debug information while the module is deliberately never installed in
the module directory — the only place the profiler looks for module files — so a profile shows raw
offsets. Building the module with `-g` and registering it in the profiler's build-identifier cache
after every deploy fixes the naming without installing anything, and reports must additionally be
given the live symbol table explicitly, or the kernel proper collapses into one bogus bucket on
this architecture (`drm-wildcat/Makefile`, `perf-symbols`) **[HW]**.

### 15.11.7 Reading a benchmark on a quantised frame clock

`tests/glwcpace.c` is the instrument for pacing questions. It has two dials — microseconds of pure
CPU per frame, and triangles per frame — plus batch and full-screen-quad modes, and it reports the
**distribution of frame periods in units of the blanking period** taken from the display
configuration:

```
 * and it reports the distribution of its frame PERIODS in units of the vblank
 * period (from XRandR).  On a quantized frame clock the histogram has peaks at
 * 1.0, 2.0, 3.0 ...; an un-quantized one puts the mass where the work is.
 * Sweeping -c across the vblank period maps the pacing law directly
```

Because it pins at the refresh rate for any frame shorter than one blanking period, small loads
must be read from its **minimum** frame rather than its average **[HW]**.

An intermittent fault needs a **rate**, not a run: measure the failure rate of the cheapest
reproducer over tens of runs (`tests/probe/dcacherate.sh` runs 40), and judge a fix by the rate it
leaves and by its cost.

---

## 15.12 Measurement hygiene: the traps and their symptoms

Each row below produced a wrong conclusion on this machine.

| Trap | Symptom | Rule |
|---|---|---|
| Serial console at 9600 baud with an unconditional log level | a timing-sensitive test fails *only inside the suite* (where earlier tests emit messages) and passes standalone — which reads exactly like a code regression | every message is written a character at a time with local interrupts disabled, ~1.04 ms per character, so one 80-column line stalls the kernel ~80 ms. Turn the level knob off for the run; the durable fix is removing it from the boot command line, since the runtime knob does not survive a reboot |
| Retrace-wait timeouts in the log | looks like a driver defect | the same console mechanism: the port lock is held with interrupts off and the device's interrupt is delivered to one CPU, so a single ~96-character line consumes the whole budget. Serviced retrace edges over a fixed interval were **60.0/s quiet and 15.5/s while 200 lines went to the console — 74 % lost**. Never guard it in the driver |
| Console-noise attribution | "more damage commits" looks like the cause | the control mode rules it out: 893 damage commits with no serial traffic produced zero occurrences where 24 commits with serial traffic produced two (`tests/probe/dmesgnoise.sh`; keep a deliberately loud reproducer to a few dozen lines, since thousands make the machine unreachable for many minutes) |
| Unverified client count | several clients render to the same screen, leftovers hold pool blocks, unrelated tests fail | verify the count before *and* after every measurement, and blame the harness before the driver |
| A blanked display | a pixel probe reports PASS while measuring the software rasterizer | disable blanking after every server start and gate on a scanning-out controller |
| A single register read | a plausible-looking bitfield invites a story about state that is not state | read twice and diff |
| A truncated sweep in a boundary probe | looks exactly like the boundary bug being hunted | prove both sides of the boundary were inside the measurement |
| A fragmented texture pool | an allocation-placement A/B alternates by accident | take the arms on a fresh pool; after one game run the free list is fragmented across both banks |
| Profiling against a stripped library | the profile resolves nothing inside the driver: one unnamed address range where the gallium driver should be, and a symbol listing of the shipped library that reports **zero** driver symbols | the driver is linked into the gallium megadriver as *local* symbols — hidden visibility plus a static archive — so stripping deletes every one. Detached debug symbols are not optional here, they are the only way the driver is nameable. Install them for the driver, the DDX, the X server and whichever client is being profiled; the profiler resolves them by build id, so confirm the build id of the debug file matches the library before believing an unresolved profile |
| A GL client run on a display manager's greeter display | it renders on the software rasterizer, nothing appears on the screen, and the renderer string still names the hardware. The profile is dominated by tile-cache flushes and format-conversion helpers rather than driver frames | the renderer string is not a measurement (§15.6.2). Take the display server down and use the direct-DRM scene probe, so that **what is being measured is what lands on the screen** — a profile you cannot see is a profile of something else |
| Quieting the console on a machine under investigation for panics | the panic banner still reaches the console but the register dump and backtrace above it do not, and neither reaches the journal — so the one artefact that identifies the fault is destroyed by the act of preparing to measure | the banner is emitted at emergency level and survives any level; the body is not. The sparc64 deferred-error report (`afsr`, `afar`, `TPC`) is printed at *warning* level whenever the error itself looks recoverable, so even a console at level 4 hides the fault address: use level 5 or higher for any experiment that can bus-error. Quiet the console only for the duration of a timing run and restore it immediately afterwards |
| A reload script that has drifted from the gate's own X invocation | the reload prints "done" and every display-server arm after it fails with *cannot open display* — the server had already exited with *no screens found*, because the module path was still the one the previous distribution used | a process existing is not a service working: after starting it, **ask the display server a question** and fail on the answer. `pgrep` sees the process before it is usable and long after it has died |
| An incremental external-module build after the kernel tree's release string has changed | modules keep loading for weeks and then one does not, with a version-magic mismatch naming a string the tree no longer produces | the stamp lives in a hidden `.module-common.o` *in the module directory*, and incremental builds reuse it. It is a build artefact pretending to be a property of the tree; a clean build is what exposes the mismatch, and the only trustworthy recipe is to build against the headers of the kernel that will load it |

---

## 15.13 Wedge, panic and recovery

### 15.13.1 What a wedge is, and how it is latched

`wc_engine_wedge()` (`drm-wildcat/wildcat_dma.c`) latches once with a compare-and-swap and then
does four things: persists a breadcrumb into the device's own PCI configuration space, clears any
held ring chain (*"never leave a held chain parked: its waiters would sleep out their full timeouts
before seeing the wedge"*), fails every in-flight geometry job with `-EIO`, and wakes every sleeper
so they observe the terminal error. It is reached from a ring-space timeout, a ring-drain timeout,
the 2D pre-submit and completion timeouts, the 3D-to-2D transition timeouts, and a failed
multisample teardown restore.

### 15.13.2 The breadcrumb and the refused rebind

| Value | Meaning |
|---|---|
| `0x00` `WC_MARK_CLEAR` | clean shutdown; board believed sane |
| `0x5a` `WC_MARK_ACTIVE` | driving the engine right now (armed immediately before the first register write) |
| `0x5b` `WC_MARK_WEDGED` | the engine wedged; refuse to bind until the board is reset or recovered |

The byte lives at the PCI interrupt-line configuration byte, and a preflight check reads it
**through configuration space only, before the device is enabled**, returning an error on `ACTIVE`
or `WEDGED` unless `ignore_wedge=1`. Three facts justify that choice **[VENDOR]/[HW]**:

- the byte is free scratch on this host family, because the generic interrupt assignment returns
  early unless the host bridge provides a mapping callback and this family does not;
- the vendor driver writes the same byte itself, which proves the device implements it read/write;
- a board reset clears it — a warm reboot did in the one measured case — so the breadcrumb lives
  exactly as long as the wedge.

Configuration space stays safe on a dead device because the read path pre-sets the caller's variable
and only writes it back when the access did not fault — **but only for dword reads**: the byte and
word paths launder the value through an uninitialised local and return stack garbage on a fault
(`drm-wildcat/wildcat_kms.h`) **[HW]**.

### 15.13.3 Exercising the refusal with zero wedge risk

The whole refusal path is testable by writing the breadcrumb by hand:

```sh
setpci -s <bdf> INTERRUPT_LINE=5b   # simulate "previous run wedged"
insmod wildcat_kms.ko indirect_exec=1   # -> device NOT bound, no device node
setpci -s <bdf> INTERRUPT_LINE=00   # clear it again
```

| Breadcrumb | Result **[HW]** |
|---|---|
| `00` | binds; device node present; the 2D validator passes 33/0 |
| `5b` | device **not bound**, no device node, explanatory error |
| `5a` | device **not bound**, no device node |
| `5b` with `ignore_wedge=1` | binds, and logs that it is proceeding into MMIO anyway |
| while running | reads `5a`; after a clean unload, `00` |

**A refused probe leaves the module loaded but the device unbound**, because a probe error does not
make the load fail. Assert on the device's driver link and on the device node, never on the module
list — testing the module list reports a false failure against working code **[HW]**.

### 15.13.4 Recovery, and the procedure after a wedge

A wedge is one of two kinds ([§3.14.8](03-probe-init-and-safety.md#3148-recovery-and-the-evidence-to-capture-first)):
the registers still answer (a DMA timeout, the control register stuck at `0x7`), or the aperture
is poisoned and the next ordinary access is a bus error. The reference driver recovers the first
kind in place when loaded with `auto_recover=1` on a kernel with guarded MMIO accessors. It
captures a healthy-state snapshot at probe, and every new wedge queues a worker
(`drm-wildcat/wildcat_recovery.c`) that:

1. waits until every client has released its device resources — textures, render targets, a
   scanout lease, buffering, multisample and accumulation ownership — and is re-queued as the last
   of them is released;
2. gives up unless two guarded reads (BAR1 `0x3004` and `0x8044`) succeed, so it never writes a
   poisoned aperture;
3. clears bus mastering on both functions, marks the breadcrumb wedged, and replays the vendor's
   clock program and machine start
   ([§3.7.6](03-probe-init-and-safety.md#376-warm-re-initialisation-and-in-place-recovery));
4. resets the ring, fails every outstanding fence, and drops the 3D context;
5. reloads the microcode, restores the display and re-primes the 3D context;
6. only then marks the breadcrumb active again. Any failure leaves it wedged.

A tool that maps a BAR must stop reading it as soon as the driver reports a wedge (`-EIO` or
`-ETIMEDOUT`): the worker resets the clocks and SDRAM without knowing about the mapping, and a
framebuffer read during that window panics the host
([§3.7.6](03-probe-init-and-safety.md#376-warm-re-initialisation-and-in-place-recovery)) **[HW]**.
The reference `wc2dupload` was changed for exactly this.

`unwedge=1` makes a read of `wildcat_recover` queue the same worker by hand; that file also reports
the attempts, successes and last result. There is no engine-reset bit to use instead: the one a
vendor status dump names is asserted by no vendor binary **[VENDOR]**. A bus reset is not an
alternative either: configuration space survives it byte-identical while the chip stops answering
register accesses, and the next register read is a panic
([chapter 3](03-probe-init-and-safety.md)) **[HW]**.

The procedure after a wedge:

1. Do **not** unload and reload the module onto a wedged board. The breadcrumb makes the reload
   refuse, and an override (`ignore_wedge=1`) walks into the FIFO through the framebuffer console
   initialisation and panics.
2. After the wedge latch, collect `dmesg` and serial output only. Do not read `wildcat_engine`
   or any BAR-backed debugfs file: the GSR read in `wildcat_engine` panicked the Blade during a
   post-wedge capture on 2026-11-01. The guarded reader now suppresses register reads after a
   latched wedge; it cannot recover the last header then.
3. With recovery enabled, stop the clients (the display server or compositor) so the worker can run,
   and read its result. Otherwise, or if it fails: `sync`, then reboot; power-cycle if the
   breadcrumb survives the reboot.
4. If a panic occurred, **capture the fault-address lines above it** — they are the only thing that
   names the offending offset, and the BAR1 offset is the fault address minus the aperture base.
5. Run any deliberate wedge experiment with the framebuffer console disabled (`nofbdev=1`), or the
   console's damage worker panics the machine unaided.

---

## 15.14 A minimal instrument and test set for a new port

Ordered so that each step is testable with what the previous ones built.

1. **A register peek/dump tool** with the byte swap the host needs, and an **allow-list** of
   offsets with a prior successful read (`drm-wildcat/tests/wcreg.c` is the model; the device is
   little-endian, the reference host big-endian).
2. **A state dump** with the ownership and buffering fields, plus counters — including
   nanosecond timers meant to be read as deltas ([§15.2.1](#1521-the-state-dump-and-why-its-counters-are-deltas)).
3. **A frame-signature reader** ([§15.3](#153-the-frame-signature-as-a-scanout-oracle)) and a
   non-destructive aperture grab that names which plane it grabbed.
4. **A mode/scanout precondition probe** reproducing the client's own controller walk, used as a
   gate at both ends of any long run.
5. **An aperture guard-pattern 2D validator** with explicit cache eviction, negative, boundary and
   ordering cases ([§15.4.1](#1541-the-aperture-with-guard-patterns-and-an-explicit-cache-eviction)).
6. **An engine/FIFO dump** decoding the last accepted header
   ([§15.2.3](#1523-the-engine-file-naming-the-header-that-wedged-the-engine)) and **a wedge
   report** with the DMA chain pointers and the rejection counters.
7. **Host oracles**: a literal hardware-proved stream, an independently transcribed frame builder,
   a rules-composed stream gate, a register-coverage audit, and a byte-for-byte comparison of every
   vendored header copy ([§15.7](#157-host-oracles-gates-that-need-no-hardware)).
8. **A two-tier suite** with one result vocabulary, per-test timeouts, `sync` before each hardware
   test, an expected-failure list that fails when an entry starts passing, and clean skips on a
   machine without the hardware.
9. **A direct-ioctl scene probe** that measures fill and triangle rate *and* has a pass/fail
   coverage arm read from the aperture.
10. **GL pixel probes** that refuse to report unless the renderer names the native path, and whose
    gate predicate is the client's exit counters, not the pixels
    ([§15.6.2](#1562-the-renderer-string-is-not-enough--assert-the-counters)).
11. **A single-lock benchmark wrapper** with an environment manifest and kernel-log brackets, a
    mode/refresh pinning script, and an interleaved A/B driver.
12. **A gate** that runs the suite tiers and the pixel probes before it prints any number, with a
    mechanical arm count and a deploy target that ships the harness from one source.
13. **A conformance profile** for the version actually claimed, a control arm, a triage tool keyed
    on the driver's own log strings, and the per-test diff rule
    ([§15.9.6](#1596-the-per-test-diff-rule)).

The acceptance rule the reference stack uses after every change — a conversion, a refactor or a
feature — is: host oracles, then the change's own probe, then the **full gate**, then **one full
conformance profile diffed per test** against the last reference result set, with no regressions
and with every measured arm at least equal to the previous numbers, before the next piece of work
starts. A conformance gain paid for with frame rate is not accepted; it is redesigned so the
correct path is the cheap one, or taken only on the shape that needs it. A change that only affects
a refused or diverted shape should show **identical** numbers, and that identity is worth stating.

The display driver has the same shape at its own scale: unit tests and parser tests plus the ABI
header sync test registered in its build; protocol oracles for pattern comparison, buffer
import/export, presentation copies, the cursor and mode resize; four microbenchmarks; a
deterministic toolkit workload; and a repeat gate that starts and tears the server down five times,
comparing per-cycle hashes and taking a kernel-log delta, refusing to run if a server is already up
(`xorg-video-wildcat/tests/meson.build`, `tests/xorg/run_gate1_cycles.sh`). Its acceleration hooks
stay opt-in for a reason that is itself a measurement result: all are pixel-correct, and none
passed the application performance gate against the plain damage-flush path
([chapter 13](13-linux-reference-drivers.md)) **[HW]**.

---

## 15.15 Open questions and unverified items

**Measured 2026-10-22:** ordered `READBACK` from an offscreen target took 0.55 ms for 64 KiB,
7.19 ms for 1 MiB, and 23.16 ms for 3 MiB of colour. Depth took 0.54, 7.51 and 23.19 ms at
the same sizes. These are warm ioctl timings, five calls per size, including host copy overhead;
the 3 MiB reads delivered about 129 MiB/s. The full windowed frame also has other work, so its
isolated stage cost remains unmeasured, but the readback bound is now quantified
([§12.14](12-buffers-and-presentation.md#1214-open-questions-and-unverified-items),
`findings/final_push/07_pixel_paths_hardware_2026-10-22.log`).

**Unknown, and not needed** — with what to do instead:

| Question | Instead |
|---|---|
| what bit 30 of the frame-signature word means (the vendor discards it) | print the raw word beside the masked signature |
| why the vendor's *routed* frame-signature read never goes valid on this board | read under the running routing, unbracketed ([§15.3.2](#1532-measure-a-vendor-sequence-do-not-replay-it)) |
| whether a broadcast request-processor read exists | every CPU poll follows the routing; use the vendor's ordered engine read as the completion primitive |
| what causes the 10–15 % drift in frame rate across an afternoon at a steady temperature | interleave the arms of every comparison ([§15.11.4](#15114-drift-and-why-arms-must-be-interleaved)) |
| why a stalled geometry processor produces excessive bus retries rather than a target abort | treat any DMA timeout as a wedge and stop issuing engine work |
