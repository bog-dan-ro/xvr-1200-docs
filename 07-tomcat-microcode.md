# 7. Tomcat microcode: container format, upload and dispatch

This chapter documents the firmware that runs on Tomcat, the board's programmable command
processor: the `TCAT` container the vendors ship it in, how a driver uploads it, which segments end
up resident, and how the host patches five live instruction slots to select a vertex routine per
draw. It assumes the block model and the two ways into the command FIFO from
[chapter 1](01-hardware-overview.md), the DMA transport from [chapter 6](06-dma-and-memory.md), and
the command-word vocabulary (packet header, PassThrough envelope, bank loads) from
[chapter 8](08-command-stream.md). What the resident program *does* with a vertex is
[chapter 9](09-geometry-engine.md); this chapter is only about getting it into the machine and
choosing which of its routines runs.

Evidence tags: **[HW]** measured on an XVR-1200, **[VENDOR]** what a vendor driver does (the vendor function or table is named), **[INFERRED]** consistent with evidence but not
proven. An offset with no vendor name stays numeric.

---

## 7.1 Scope: the container and the protocol, not the instruction set

Everything in this chapter is about the *container* and the *host protocol*: parsing, uploading,
residency, and the six-bit routine ids the host selects. The instruction set itself is deliberately
**not** documented here.

The 256-bit VLIW instruction word has been partially reverse engineered from the shipped images and
grounded on a published patent. Three fields reproduce independently across all three vendor
containers: the instruction is 32 bytes, the sequencer action occupies the low three bits of the
first 32-bit word, and bits 16..27 of that same word are a 12-bit absolute branch target into the
control store (verified by pairing instructions between two builds on their host-invariant words
and then testing every candidate bit position, [§7.10.2](#7102-host-relocation-is-confined-to-the-first-instruction-word),
and by the producer/consumer pair in [§7.9](#79-the-vertex-routine-dispatch-table)). The sequencer
half is measured on the hardware: vendor instructions with host-rewritten control fields
(branch target, sequencer action, condition select) executed from dispatch lines and from the free
control store, and behaved as [§7.10.3](#7103-the-sequencer-fields-measured-on-hardware) records
**[HW]**. Everything else — arithmetic opcodes, what each condition tests, scratch addressing, the
datapath field placement — is undecoded, and **no host-authored datapath field has ever executed on
this hardware**. Every instruction a driver places in the control store is a vendor instruction —
uploaded verbatim from a shipped image, or copied unchanged from one control-store line to another
by the dispatch patch of [§7.9.3](#793-the-five-reserved-slots-and-the-live-instruction-patch).
Documenting a half-decoded encoding would invite exactly the experiment that cannot be run safely: a
wrong instruction stalls the sequencer, and a stalled sequencer on this platform is unrecoverable in
software and poisons the register aperture ([§7.13](#713-failure-modes-and-safety-rules)). A driver
author needs none of it — the vendor blob is loaded verbatim, and the only firmware bytes a driver
ever synthesises are copies of vendor instructions moved from one control-store line to another.

For the same reason, custom microcode is not a route to a higher GL version — and the reason is
stronger than Tomcat's reach: the two features that gate GL 1.4 and 1.5 are absent from the
rasterizer altogether. The fully enumerated sampler words carry no depth format and no compare
field, and the vendor's texture validator accepts only the base formats `0x1906`..`0x190a` and
`0x8049` (`__C3ValidateTexturing`); no Cougar register accumulates a passed-sample count — the only
occlusion readback in any vendor stack is the boolean depth-visibility flag in `CG_ADTSTCTRL`
(`0x20b7`), which the Solaris kernel reads back a screen at a time
(`jfb_save_depthvis_one_screen`) **[VENDOR]**. Tomcat's only egress is the vertex-request path to
the rasterizer ([chapter 9](09-geometry-engine.md)) **[INFERRED]**.

---

## 7.2 What the microcode is, and what it is not

Tomcat is the programmable control processor in front of the hardwired Cougar rasterizers
([§1.4.2](01-hardware-overview.md)). It consumes the host command stream delivered over DMA, decodes
state and vertex packets, transforms and clips vertices, and issues vertex requests to the Cougar
setup units **[VENDOR]**. The microcode is that processor's *program*. It is not a shader: there is
no per-fragment invocation, and the program is the same for every primitive in flight.

Three consequences shape everything below:

- **One control store, one resident program.** There is a single writable instruction memory; the
  pass-through image and the geometry container overlap in it, so exactly one of the two is ever
  live ([§7.5.3](#753-one-control-store-one-resident-program-there-is-no-personality-register)).
- **DMA'd commands pass through it, CPU stores do not.** A command stream DMA'd to TBus target
  `0x6000` is parsed by Tomcat, so with no microcode resident the packets are consumed and nothing
  is drawn; programmed-I/O stores to the BAR1 `0x6000` window bypass the stage entirely, which is
  why a microcode-less 2D console still works **[HW]**
  ([§1.8.4](01-hardware-overview.md), `drm-wildcat/wildcat_ucode.c` file comment).
  Bypassing is not the same as safe: a CPU store to the FIFO command port at BAR1 `0x6000` + 0
  (`WC_JFB_ENGINE`) while the `0x010f01ff` subsystem routing is installed takes a fatal deferred bus
  error. The vendor only ever CPU-stores *displaced* offsets in this window (`0x6010`, `0x6040`) and
  feeds the FIFO itself by DMA **[HW]** ([chapter 3](03-probe-init-and-safety.md)).
- **Ordinary drawing needs segment 0.** Of the container's thirteen segments, segment 0 — the main
  dispatcher — is the one ordinary geometry demonstrably executes: the reference driver renders the
  full fixed-function feature set with no overlay ever swapped **[HW]**. Segments 1..11 are the
  imaging and pixel-transfer overlays
  ([§7.4.3](#743-what-the-overlays-are-for-and-the-two-host-selector-tables)). Segment 12 is
  selected by no host table yet is made resident by one vendor before it declares readiness;
  whether anything ever executes it is unresolved **[INFERRED]**
  ([§7.14](#714-open-questions-and-unverified-items)).

---

## 7.3 The TCAT container format

### 7.3.1 The two wrappers

Every shipped image begins with the four bytes `TCAT`, read as `0x54414354` little-endian
**[VENDOR]**. Two wrapper forms exist:

| Wrapper | Layout | Shipped in |
|---|---|---|
| Solaris form | `TCAT`, a 32-bit init-word count *n*, *n* init words, then the 16-byte code header (magic again), then the segment table | the Solaris `jfb.ucode` images |
| 3Dlabs form | the 16-byte code header directly at offset 0; no init block | the 3Dlabs Linux `wcgga3.img` |

With *n* = 29 (the value in both Solaris images) the inner code header lies at file offset `0x7c`
and the first segment header at `0x8c` **[VENDOR]**.

The 3Dlabs form is distinguished by its header fields: both the hardware-id and software-version
words hold the placeholder `0xBAADF00D`. That is also why the reference driver cannot load it — it
reads the word at +4 as the init-word count and rejects anything above `0x400`, and `0xBAADF00D`
fails that bound (`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load_geometry()`). The 29 init
words the Solaris file carries in-file live inside the 3Dlabs driver instead, as a driver-resident
constant block ([§7.6.6](#766-driver-resident-constant-blocks-that-are-not-container-segments)).

### 7.3.2 Header and segment-header records

The 3Dlabs Linux driver package ships its DRM-glue headers in source form; the `tcmgmt.h` inside
that package — not part of the three reference driver trees — defines the ABI verbatim **[VENDOR]**:

```c
struct  TCCodeHeaderRec {
	ULONG           magicNumber;
	ULONG           hardwareID;
	ULONG           softwareVersion;
	UCHAR           segmentCount;
	UCHAR           typeCount;
	USHORT          reserved;
};

struct  TCSegmentHeaderRec {
	ULONG           id;
	ULONG           type;
	ULONG           address;
	ULONG           size;
};

struct  TCSegmentEntryRec {
	TCSegmentHeader segmentHeader;
	UCHAR          *pSegmentCode;
};
```

`TCCodeHeaderRec` and `TCSegmentHeaderRec` are `0x10` bytes each; `TCSegmentEntryRec` — the
host-side record, header plus a pointer to the cached code — is `0x14` **[VENDOR]**.

Field by field:

| Field | Meaning | Values observed |
|---|---|---|
| `magicNumber` | `TCAT`, `0x54414354` little-endian | identical in all images |
| `hardwareID` | treated by the reference driver as a **container format version** | 2 (Solaris 9 image), 3 (later Solaris build), `0xBAADF00D` (3Dlabs) |
| `softwareVersion` | firmware build stamp, reported to userspace | `0x00010100` in both Solaris images |
| `segmentCount` | low byte of the fourth word | 13 |
| `typeCount` | next byte | 3 |
| `reserved` | upper 16 bits | zero in every shipped image |
| `id` | segment id, used as the demand-load selector | 0..12 |
| `type` | overlay group: 0 = main, 1 = group A, 2 = group B | 0, 1, 2 |
| `address` | **destination line in the control store — an instruction index, not a byte address** | `0x000`, `0xf80`, `0xf00` |
| `size` | number of 32-byte instructions; the byte length is `size << 5` | 34..3729 |

The counts word packs both counts, so `0x0000030d` means 13 segments and 3 types. The reference
driver decodes it exactly that way and refuses anything in the upper half
(`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load_geometry()`):

```c
	counts = get_unaligned_le32(d + off + 12);
	segment_count = counts & 0xff;
	type_count = (counts >> 8) & 0xff;
	if ((format_version != 2 && format_version != 3) ||
	    segment_count != WC_UCODE_SEGMENT_COUNT ||
	    type_count != WC_UCODE_TYPE_COUNT || (counts & 0xffff0000))
		goto bad;
```

An independent host-side parser used as a build-time oracle reads the same geometry
(`drm-wildcat/tests/check_wc3d_bootstrap.py`, `parse_tcat_segment0()`), and so does the Solaris GL
library routine `ifb_get_ucode_word`, which opens the container, skips the init block, walks the
`0x10`-byte segment headers past `size << 5` code bytes each, and returns one 32-byte instruction
from segment 0 by index **[VENDOR]**.

### 7.3.3 The measured segment table of the shipped images

All three shipped containers hold exactly 13 segments in the same file order, and the walk ends
precisely at end of file **[VENDOR]**:

| File order | id | type | control-store line | instructions (Solaris 9 / 3Dlabs) | code bytes |
|---:|---:|---:|---|---:|---:|
| 0 | 0 | 0 | `0x000` | 3724 | 119168 |
| 1 | 1 | 1 | `0xf80` | 85 | 2720 |
| 2 | 5 | 1 | `0xf80` | 34 | 1088 |
| 3 | 2 | 1 | `0xf80` | 102 | 3264 |
| 4 | 6 | 1 | `0xf80` | 54 | 1728 |
| 5 | 3 | 1 | `0xf80` | 124 | 3968 |
| 6 | 7 | 1 | `0xf80` | 55 | 1760 |
| 7 | 4 | 1 | `0xf80` | 82 | 2624 |
| 8 | 8 | 1 | `0xf80` | 87 | 2784 |
| 9 | 9 | 2 | `0xf00` | 118 | 3776 |
| 10 | 10 | 2 | `0xf00` | 125 | 4000 |
| 11 | 11 | 2 | `0xf00` | 122 | 3904 |
| 12 | 12 | 2 | `0xf00` | 127 | 4064 |

The later Solaris build differs only in segment 0, which has 3729 instructions
([§7.10](#710-differences-between-the-shipped-firmware-images)).

The file order is *not* ascending by id — ids 1, 5, 2, 6, 3, 7, 4, 8 interleave — and the reference
driver treats that order as part of the format, together with the per-id type/address pairs
(`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load_geometry()` and
`wc_ucode_segment_layout_valid()`):

```c
	static const u8 expected_order[WC_UCODE_SEGMENT_COUNT] = {
		0, 1, 5, 2, 6, 3, 7, 4, 8, 9, 10, 11, 12,
	};
```

```c
static bool wc_ucode_segment_layout_valid(u32 id, u32 type, u32 addr)
{
	if (id == 0)
		return type == 0 && addr == 0;
	if (id <= 8)
		return type == 1 && addr == 0xf80;
	return id < WC_UCODE_SEGMENT_COUNT && type == 2 && addr == 0xf00;
}
```

Being that strict is a deliberate choice, not a requirement of the format: it means an unexpected
image is rejected before a single word reaches instruction RAM.

### 7.3.4 Integrity: there is no checksum

Neither header record carries a checksum, CRC, length-of-file or signature field, and none of the
three shipped images has trailing bytes after the last segment **[VENDOR]**. There is nothing to
verify a container against.

What a driver can check instead, all of it structural, is what the reference loader does before
uploading anything:

1. outer magic present, and the init-word count within `0x400`;
2. inner magic present at `8 + n_init * 4`;
3. format version 2 or 3, `segmentCount == 13`, `typeCount == 3`, upper counts bits clear;
4. every segment id in range, seen exactly once, and in the expected file order;
5. every segment's type/address pair matching its id;
6. `size` non-zero, at most `0xfff` instructions, and fitting inside the remaining file;
7. the walk finishing exactly at end of file with all thirteen ids seen.

Raw 2D DMA is blocked from the moment firmware loading begins — `raw_dma_blocked`, the flag every
raw-DMA producer checks ([chapter 3](03-probe-init-and-safety.md)), is the first thing
`wc_ucode_load()` sets — and it stays blocked through validation and upload; only a complete success
re-enables it. A container that fails any of the seven checks, and any upload that fails part-way,
leaves raw DMA disabled for the life of the module, and the driver falls back to CPU scanout
(`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load()` and `wc_ucode_load_geometry()`).

---

## 7.4 The writable control store and the overlay windows

### 7.4.1 Addressing is an instruction index

A segment's `address` field is an index of 32-byte instructions into the writable control store, not
a byte offset. Three producers agree **[VENDOR]**:

- the code-upload frame word is `0xa0000000 | instruction_count | (line << 12)`, so the count and
  the destination live in the same 12-bit-wide units;
- the vendor's per-draw instruction patch builds `0xa0000001 | ((0x28 + slot) << 12)` — one
  instruction at line `0x28 + slot`;
- the pass-through blob's own frame word is `0xa0001011`, i.e. 17 instructions at line 1, and the
  blob is exactly 17 × 32 bytes.

The resulting map of the store:

| Region | Lines | Occupant |
|---|---|---|
| main program | `0x000`..`0xe8b` | segment 0 (3724 instructions from line 0) |
| free | `0xe8c`..`0xeff` | 116 lines, unused by every shipped image |
| group-B window | `0xf00`..`0xf7e` | one type-2 segment (largest is 127 instructions) |
| group-A window | `0xf80`..`0xffb` | one type-1 segment (largest is 124 instructions) |

Those two boundaries follow segment 0's length. The figures above are the format-2 container's
3724 instructions, which end at line `0xe8b`; the format-3 container's 3729 run to `0xe90` and
leave 111 free lines instead of 116 ([§7.10.1](#7101-three-containers-one-program)).

Everything fits inside a 4096-line store addressed by a 12-bit program counter **[INFERRED]** — the
12-bit branch-target field and the 12-bit address field of the frame word are the evidence; no
register reports the store's true size.

### 7.4.2 Segment 0 is resident; the other twelve are overlays

All eight type-1 segments declare the same address `0xf80`, and all four type-2 segments declare
`0xf00`. Only one of each can be in the store at a time. They are overlays — mutually exclusive
alternatives for one window — not thirteen simultaneously resident pipeline stages **[VENDOR]**.

Both vendor hosts track residency as one id per type, and the reference driver mirrors that with
`u32 ucode_resident[WC_UCODE_TYPE_COUNT]` in `drm-wildcat/wildcat_kms.h`. Indices 1 and 2 are the
two overlay windows, and the value 0 in either means "no overlay resident in that window". Index 0
exists only to keep the array indexable by segment type: neither vendor nor the reference driver
ever writes it, and segment-0 residency is reported through the firmware mode instead
([§7.7.2](#772-reporting-resident-state-to-userspace)).

### 7.4.3 What the overlays are for, and the two host selector tables

The overlays are the imaging and pixel-transfer paths. In the 3Dlabs GL client, the only function
that ever writes an overlay id is `__TCRequestOverlaySegment`, and it implements two selectors
**[VENDOR]**:

```text
pseudo-C for __TCRequestOverlaySegment(gc, slot, pixelRequestCommand):

slot 1: index = (pixelRequestCommand & 0x0003c000) >> 14;  /* 4-bit field */
        if (index > 7) return;                             /* table has 8 entries */
        id = convolution_table[index];

slot 2: index = (pixelRequestCommand & 0x0000f800) >> 11;  /* 5-bit field */
        if (index > 0x17) return;                          /* table has 24 entries */
        id = image_conversion_table[index];

if (id == 0) return;                                       /* no overlay requested */
```

Both fields are wider than their tables — four bits indexing eight entries, five bits indexing
twenty-four — and the vendor discards an out-of-range index without recording a request. A port must
do the same, or it reads past the end of both tables for half the encodings.

The two tables read **[VENDOR]**:

| Table | Contents |
|---|---|
| `__TCConvolutionSegmentIDTable` | `{1, 2, 3, 4, 5, 6, 7, 8}` |
| `__TCImageConversionSegmentIDTable` (24 entries) | `{9,9,9,9,9,9, 0,0,0, 10,10,10,10,10,10,10, 0, 11,11,11,11, 0,0,0}` |

A zero entry means "request no overlay for this encoded format/type". Note that **no entry ever
selects segment 12**, even though the Solaris cold load makes segment 12 resident
([§7.7.1](#771-cold-load-policies-and-the-parameter-that-selects-them)).

What each individual segment computes is **unknown**. The tables map an index to a segment id, but
the encoding of the `pixelRequestCommand` fields the indices come from — which convolution mode,
which pixel format and type — is not decoded in any material available here, and the reference stack
never enters an overlay. A port that wants these paths must recover that encoding from the vendor
client first.

There are exactly six call sites, in five functions, and every one is an imaging or pixel-transfer
operation **[VENDOR]**: `__TCImageProcessCougarPass` (two sites — slot 1 for one pass flag, slot 2
for another), `__TCDrawPixelsColor`, `__TCDrawPixelsDepth`, `__TCDrawPixelsStencil` and
`__TCDrawTexelsColor`. No vertex, Begin/End, draw-array or draw-element path calls the selector.
Ordinary geometry therefore never requests an overlay, and the kernel skips the overlay loop for
every normal draw. Resident segment 0 is the drawing firmware.

---

## 7.5 The two microcode images

### 7.5.1 The pass-through program

"Pass-through" names three unrelated things on this board — this microcode image, the
`PassThrough`/`PassToken` envelope words of the command stream, and the 3Dlabs stream-level machine
state ([§1.8.5](01-hardware-overview.md)). Only the first is a firmware image.

The pass-through image is a 17-instruction program loaded at control-store line 1 whose job is to
forward Cougar command words so that DMA'd 2D works without the geometry container **[VENDOR]**.

| Property | Value |
|---|---|
| Code | 17 instructions = 544 bytes |
| Upload frame | `0xa0001011` (line 1, count `0x11`) |
| Shipped file | 556 bytes: a three-word prologue `{0x13c00001, 0x00000000, 0xa0001011}` followed by 136 code words |
| Container | **not** a `TCAT` container — it is the raw upload stream |

The 136 code words are byte-identical between the 3Dlabs X server driver's embedded
`WC3PassThroughMicrocode` array and the Solaris kernel driver's copy of the same symbol, and
byte-identical between Solaris 9 and Solaris 10 **[VENDOR]**.

Both vendors send it *without* the two leading prefix words on their normal paths. The Solaris
kernel routine `jfb_load_pt_ucode` takes a flag and computes `skip = flag ? 0 : 2`; every caller
(attach, pipe reconfiguration, power-management resume, checkpoint resume, reset, graphics/texture
state restore, fast-clear restore) passes zero, so 137 of the 139 words are sent, to destination
`0x6000`, followed by the nine-word tail **[VENDOR]**. The reference driver detects the prefix and
does the same (`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load_pt()`):

```c
	if (get_unaligned_le32(fw->data) == WC_TC_LOAD_WCS_SYNC) {
		memcpy(b, fw->data + 8, fw->size - 8);
		ret = wc_dma_submit_sync(wc, wc->dmabuf_bus, fw->size - 8,
					 WC_TBUS_FIFO, 0);
	} else {
		memcpy(b, fw->data, fw->size);	/* LE file bytes, raw */
		ret = wc_dma_submit_sync(wc, wc->dmabuf_bus, fw->size,
					 WC_TBUS_FIFO, 0);
	}
```

This program is also the only golden baseline that exists for any future instruction-level work: it
is small, its control flow is known, and it can be re-uploaded from a known-good file.

### 7.5.2 The full geometry container

The geometry image is the 13-segment `TCAT` container of [§7.3](#73-the-tcat-container-format). Its
segment 0 is the dispatcher that parses the command stream, so loading it replaces the pass-through
program's function entirely — including 2D forwarding, which continues to work
([§7.11](#711-2d-and-3d-under-one-resident-program)).

### 7.5.3 One control store, one resident program: there is no personality register

Nothing selects a firmware "personality". The personality is simply whichever program occupies
instruction address 0 **[INFERRED]**. The pass-through program loads 17 instructions at line 1;
segment 0 loads 3724 instructions at line 0, overwriting that range. There is no start command, no
entry-point write and no mode bit anywhere in either upload sequence — in particular the word
`0x63010000` in the post-upload tail is a fragment-register load, not a "start the processor"
command ([§7.6.5](#765-the-nine-word-tail-word-by-word)).

The corollary is that the two images cannot be merged. There is one instruction store, one resident
program, and the two images' address ranges collide **[INFERRED]**.

The collision is not symmetric in its damage. The pass-through image lands on lines 1..17 — inside
dispatch bank A ([§7.9.1](#791-segment-0-lines-0127-are-two-dispatch-banks)), over the entries for
routine ids 1..17 including the default `0x10`. Uploading it while the geometry container is
resident therefore does not merely overwrite 17 instructions: it corrupts the dispatch table of a
program that is still nominally loaded, with no error reported and nothing to read back
([§7.6.8](#768-what-verification-is-possible)). Any path that loads the pass-through image on a
geometry-resident device must re-upload the whole container afterwards **[INFERRED]**.

---

## 7.6 The upload procedure

### 7.6.1 Transport and endianness

Microcode is uploaded by an ordinary DMA transfer whose destination is TBus target `0x6000` — the
graphics command FIFO ([§6.3.3](06-dma-and-memory.md), [§1.8.4](01-hardware-overview.md)), the same
path that later carries command streams **[HW]**. There is no
separate firmware port and no special DMA mode; the reference driver calls the same
`wc_dma_submit_sync()` it uses for a 2D image write ([chapter 6](06-dma-and-memory.md)).

Every uploaded word is **little-endian on the wire**. Container code bytes and init words are
already little-endian in the file and are copied raw; only the words the driver generates itself —
the prefix, the frame word and the tail — are byte-swapped (`drm-wildcat/wildcat_ucode.c`,
`wc_ucode_send_segment()`):

```c
		b[i++] = cpu_to_le32(0xa0000000 | n | (addr << 12));
		memcpy(&b[i], code, n * 32);	/* LE file bytes, raw */
```

The Solaris daemon reaches the same wire bytes by a different route (it byte-swaps on read and again
through a byte-swapped DMA mapping); the two implementations are fixed-width equivalents at the
command stream **[VENDOR]**.

### 7.6.2 Frame words: the sync prefix and the code frame

Two command words frame an upload **[VENDOR]**:

| Word | Vendor mnemonic | Role |
|---|---|---|
| `0x13c00001` followed by `0x00000000` | `Load WCS Sync` (Tomcat class `0x1`, sub-opcode `0x13c`) | emitted **once**, before the first code frame of a segment whose id is non-zero |
| `0xa0000000 \| count \| (line << 12)` | `LoadWCS` (Tomcat class `0xA`) | introduces `count` instructions destined for control-store line `line`; `count * 32` bytes of code follow immediately |

Both mnemonics are literal strings in the Solaris user-space loader and GL library. Their expansion
is **unknown** — "WCS" is not spelled out anywhere in the vendor material, and the only use these
two words have in any vendor binary is carrying microcode, so treat the letters as opaque.

Frame-word field layout, as every producer builds it:

```
 31   28 27                12 11            0
+-------+--------------------+--------------+
| 1010  |  destination line  | instruction  |
|  (A)  |   (12 bits used)   |    count     |
+-------+--------------------+--------------+
```

The reference driver names the sync prefix in `drm-wildcat/wildcat_cougar_regs.h`:

```c
#define WC_TC_LOAD_WCS_SYNC			0x13c00001u	/* sub-opcode 0x13c */
```

Segment 0 is sent **without** the prefix; every other segment is sent with it. The vendor's
demand-load path emits the same three words together as `{0x13c00001, 0, 0xa0000000 | (address <<
12) | size}` **[VENDOR]**.

### 7.6.3 Chunking and address accumulation

A segment larger than the sending buffer is split, with the destination line accumulating across
chunks. The Solaris loader splits "according to current mapped-buffer capacity"; the reference
driver uses a fixed 384 instructions (12 KiB of code) per DMA
(`drm-wildcat/wildcat_ucode.c`, `wc_ucode_send_segment()`):

```c
#define WC_UCODE_CHUNK_UNITS	0x180		/* 12KB of code per DMA */
```

```c
	while (units) {
		n = min_t(u32, units, WC_UCODE_CHUNK_UNITS);
		i = 0;
		if (prefix) {		/* once, before the first frame */
			b[i++] = cpu_to_le32(WC_TC_LOAD_WCS_SYNC);
			b[i++] = 0;
			prefix = false;
		}
		b[i++] = cpu_to_le32(0xa0000000 | n | (addr << 12));
		memcpy(&b[i], code, n * 32);	/* LE file bytes, raw */
		len = i * 4 + n * 32;
		ret = wc_dma_submit_sync(wc, wc->dmabuf_bus, len,
					 WC_TBUS_FIFO, 0);
		if (ret)
			return ret;
		code += n * 32;
		addr += n;
		units -= n;
	}
```

Segment 0 at 3724 instructions therefore goes out as ten chunks: nine of 384 and one of 268 — or
one of 273 for the 3729-instruction segment 0 of the format-3 container.

### 7.6.4 The container init block

After the code chunks of a segment, the loader sends the container's init words. In the Solaris
wrapper these are the 29 words that precede the inner header. Read from the Solaris 9 image, as
32-bit words decoded little-endian from the file **[VENDOR]**:

```
[ 0] 0x1140001c 0x00000000 0x00000000 0x00000027
[ 4] 0x00000000 0x000000c4 0x00000000 0x42000000
[ 8] 0xf0000000 0x42000000 0x60000000 0x40000000
[12] 0x60000000 0xffffffff 0xffffffff 0x00000016
[16] 0x00000000 0x80009800 0x7f000000 0x00000013
[20] 0x00000000 0x00003f00 0x00000000 0x000000d9
[24] 0x00000000 0x00000f80 0x00000000 0xffc00000
[28] 0xc4000000
```

The block is self-framing: word 0's low count field is `0x1c` = 28, and exactly 28 payload words
follow. Those 29 words are **byte-identical** to the 3Dlabs kernel's driver-resident `TC3Constants`
array, which `TCLoadConstants` submits as `0x1d` immediate words: the two vendors send the same
init sequence, packaged in-file on Solaris and in-driver on Linux **[VENDOR]**. Beyond the
self-framing, the block is **not decoded**; the one recognisable value inside it is `0x00000f80` at
index 25, which is the group-A window address, and even that is recorded rather than interpreted.

The Solaris loader — and the reference driver, which copies it — sends the init block **after every
segment**, so a Solaris cold load sends it twice. The 3Dlabs kernel does not: `TCLoadCode` uploads
segment 0 with the frame word alone, and `TCInit` then calls `TCLoadConstants`, which submits the
same 29 words once from the driver-resident `TC3Constants` array, followed by the 25-word point
table ([§7.6.6](#766-driver-resident-constant-blocks-that-are-not-container-segments)). The
demand-load path sends no init block at all **[VENDOR]**.

### 7.6.5 The nine-word tail, word by word

On the **Solaris** path every segment upload and the pass-through upload is closed by the same
fixed nine words **[VENDOR]** — `jfbdaemon`'s `tomcat_load_ucode` emits them after each segment's
init block, `jfb_load_pt_ucode` after the pass-through blob — and the reference driver follows suit
after both images (`drm-wildcat/wildcat_ucode.c`, `wc_ucode_send_segment()` and
`wc_ucode_load_pt()`). The 3Dlabs stack emits **no tail at all**: the X server driver's
`WCDownloadPassThruMicrocode` submits one immediate frame word plus `0x220` bytes of code and
returns, and the kernel's `TCLoadCode` and `TCProcessRequestBuffer` submit only their frame words and
the code **[VENDOR]**.

```
00400008 5b000002 5a000000 54ff01ff 5c0000ff 63010000 00000000 5a000001 5b000001
```

| Word | Decode |
|---|---|
| `0x00400008` | `PacketHeader`, 8-word body |
| `0x5b000002` | `PassToken(2)` — open the envelope |
| `0x5a000000` | `PassThrough(0)` |
| `0x54ff01ff` | `SetPipelineRouting(0xff01ff)` — transcribed, not decoded; it is neither of the two draw-time routing words of [§8.5.2](08-command-stream.md) |
| `0x5c0000ff` | `SetPipeLineLoadRouting(0xff)` — all Cougars are the destination of the loads that follow ([§8.5.3](08-command-stream.md)) |
| `0x63010000` | fragment-register load whose 24-bit mask selects exactly one register: `CG_MSCTRL`, dword index `0x20c0`, the multisample-mode register. `CG_MSCTRL` is bit 16 of the fragment bank whose base is dword `0x20b0`, so the word is `0x63 << 24 \| 1 << 16` |
| `0x00000000` | that register's payload |
| `0x5a000001` | `PassThrough(1)` — close the envelope |
| `0x5b000001` | `PassToken(1)` |

The reference driver builds it from the same macros the rest of the command stream uses, so the
decode is checked at compile time (`drm-wildcat/wildcat_ucode.c` and
`drm-wildcat/wildcat_cougar_regs.h`):

```c
static const u32 wc_ucode_tail[9] = {
	WC_CG_PACKET_HEADER(8), WC_CG_ENVELOPE_OPEN_TOKEN, WC_CG_ENVELOPE_OPEN, WC_CG_SET_PIPELINE_ROUTING(0xff01ffu), WC_CG_LOAD_ROUTING_ALL,
	WC_CG_LOAD(0x63, CG_MSCTRL), 0x00000000, WC_CG_ENVELOPE_CLOSE, WC_CG_ENVELOPE_CLOSE_TOKEN,
};
```

```c
static_assert(WC_CG_LOAD(0x63, CG_MSCTRL) == 0x63010000u,
	      "0x63010000 = multisample control");
```

**The tail contains no start command and no personality selection.** It ends the upload, restores
load routing, and zeroes one fragment register. A driver that reads `0x63010000` as an entry-point
write will build the wrong mental model of the whole sequence.

### 7.6.6 Driver-resident constant blocks that are not container segments

The 3Dlabs Linux driver's initialisation submits **two** immediate command blocks after the
container load: the 29 init words (which the Solaris container carries in-file instead), and a
second 25-word block that no container carries at all **[VENDOR]**. The reference driver sends the
second block once, after the segment uploads (`drm-wildcat/wildcat_ucode.c`,
`wc_ucode_send_point_table()`):

```c
static const u32 wc_tc3_ms_point_table[25] = {
	0x109e8018, 0x00000000, 0x3f800000, 0x3e05a8a8,
	0x3f7dcf55, 0x3e8483ee, 0x3f7746ea, 0x3ec3ef15,
	0x3f6c835e, 0x3f000000, 0x3f5db3d7, 0x3f1bd7ca,
	0x3f4b1934, 0x3f3504f3, 0x3f3504f3, 0x3f4b1934,
	0x3f1bd7ca, 0x3f5db3d7, 0x3f000000, 0x3f6c835e,
	0x3ec3ef15, 0x3f7746ea, 0x3e8483ee, 0x3f7dcf55,
	0x3e05a8a8,
};
```

Word 0 is self-framing in the same way as the init block (low count field `0x18` = 24 payload
words). The 24 payload words decode as IEEE-754 floats forming twelve (sine, cosine) pairs at 7.5°
steps from 0° to 82.5° — `0.0, 1.0`, `0.1305, 0.9914`, … `0.7071, 0.7071`, … `0.9914, 0.1305`. That
is consistent with sample or point positions on a circle, which is why both this text and the driver
call it a point table, but the reading is **[INFERRED]**: nothing in either vendor binary names the
values, and the block has never been A/B'd against a configuration that omits it.

### 7.6.7 The idle handshake before writing instruction RAM

Before overwriting instruction RAM the 3Dlabs kernel driver drains four rungs **[VENDOR]**:

1. all outstanding DMA transfers complete;
2. the graphics input FIFO empty — `(PY_GRFSTAT & 0x3ff) == 0x100` at BAR1 `0x3014`, where `0x100`
   is the empty baseline, not zero ([chapter 2](02-register-map.md));
3. the **same** `PY_GRFSTAT` word again, spun until bit `0x8000` is set — a second status bit in the
   register of rung 2, which the vendor's own register dump does not name, so what it reports is
   unknown;
4. the Tomcat status register idle bit — `TC_CSR & 0x4` at BAR1 `0x4010`
   ([chapter 2](02-register-map.md)).

It runs the same ladder around every demand-loaded overlay swap and every live instruction patch.

The reference driver does **not** run that ladder specifically around the upload. Instead each
upload is one synchronous control block: `wc_dma_submit_sync()` drains the command ring, issues a
single control block, and waits for its completion interrupt before the next is issued
(`drm-wildcat/wildcat_dma.c`). The driver does implement the vendor's quiescence test —
DMA not busy, `(WC_PY_GRFSTAT & WC_GRFSTAT_IN_MASK) == WC_GRFSTAT_IN_EMPTY`, and
`WC_TC_STAT & WC_TC_STAT_IDLE` — but uses it on the ring-hold path, not on the loader path. Whether
the extra rungs are required for a safe instruction-RAM write, or a drained DMA queue suffices, has
never been compared deliberately; the shorter sequence has not failed in practice.

### 7.6.8 What verification is possible

**There is no path that reads instruction RAM back.** Neither vendor driver reads uploaded microcode
from the device, and the Solaris library routine that inspects instruction words reads them out of
the container *file*, not the chip **[VENDOR]**. A driver cannot confirm what is in the store.

Verification is therefore structural plus behavioural, in three layers:

1. **Parse checks** before any upload ([§7.3.4](#734-integrity-there-is-no-checksum)).
2. **DMA completion** for every chunk, every init block and every tail — each is a synchronous
   transfer whose failure aborts the load and leaves raw DMA disabled.
3. **The engine still consumes packets** afterwards. The reference driver's probe self-tests and its
   scanout path are the practical evidence; see [chapter 15](15-testing-and-instruments.md).

There is one quirk to plan for. **Immediately after a geometry-microcode load the first few raw 2D
packets are consumed without landing** **[HW]**. The observed pattern is not a clean prefix: a
first write landed, a later one did not, and one after that landed again — so "one write landed"
does *not* prove the window is closed. The reference driver absorbs it with six blind
image-writes before trusting the path (`drm-wildcat/wildcat_dma.c`, `wc_dma_warmup()`):

```c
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

Whether the window is a packet count or a time interval is unknown.

---

## 7.7 Cold-load policies and residency tracking

### 7.7.1 Cold-load policies, and the parameter that selects them

There are two distinct cold-load policies — segment 0 alone, and segment 0 followed by group-B
segment 12 — one per vendor; the reference driver implements both and defaults to the second.
Neither vendor cold-loads segment 8 **[VENDOR]**:

| Host | Loader location | Segments cold-loaded | Group A | Group B |
|---|---|---|---|---|
| 3Dlabs Linux | kernel (`TCInit` → `TCLoadCode`, reading the container from a file) | segment 0 only | empty | empty |
| Solaris | user-space daemon (`jfbdaemon`), signalled by the kernel | segment 0, then segment 12 | empty | 12 |
| Reference Linux driver, default | kernel (`wc_ucode_load_geometry`) | segment 0, then segment 12 | empty | 12 |
| Reference Linux driver, `overlays=0` | kernel | segment 0 only | empty | empty |

The 3Dlabs kernel path, step by step **[VENDOR]**: read the `0x10`-byte code header and reject
`typeCount >= 4`; allocate `segmentCount * 0x14` bytes of host entry records; read segment 0 and
retain a host copy; copy the first `0x1000` bytes of segment 0 into a separate host buffer and clear
a five-entry indirect-execution address table (that copy is what later per-draw instruction patches
are cut from, [§7.9](#79-the-vertex-routine-dispatch-table)); drain DMA and wait for the idle
handshake; upload **only segment 0** with the immediate word `0xa0000000 | size` and byte count
`size << 5` — no init block, no tail; read segments 1..12 into host memory without uploading them.
`TCInit` then calls `TCLoadConstants`, which submits the two driver-resident constant blocks, the 29
init words and the 25-word point table
([§7.6.4](#764-the-container-init-block),
[§7.6.6](#766-driver-resident-constant-blocks-that-are-not-container-segments)). `TCInit` clears all
three resident-id words before loading, so the cache starts `{0, 0, 0}`.

The Solaris path **[VENDOR]**: the kernel's microcode ioctl registers a loader daemon and signals
it; the daemon opens the container, issues a "start load" ioctl, calls its loader twice —
`(segment 0, prefix off)` then `(segment 12, prefix on)`, each followed by the init block and the
tail — and only then issues the "loaded" ioctl that publishes the firmware version and wakes
everything waiting on readiness. Readiness therefore *means* segment 0 plus segment 12. It does not
prove that an ordinary triangle executes code from segment 12, and no selector table ever requests
segment 12. **For this stack the answer is no [HW]:** with `overlays=0`, so that segment 12 is never
loaded, every arm of the reference gate that does not need a depth write passed — the regression
tier, every pixel probe including fast clear, accumulation, MSAA and lighting, the compositor
arms, and Quake II and Quake III at their usual frame rates — with no wedge and no refused draw.
The depth write therefore leaves its overlay resident
([§10.5.4](10-fragment-pipeline.md)).

The reference driver follows the Solaris policy by default and keeps the 3Dlabs policy as a
diagnostic (`drm-wildcat/wildcat_ucode.c`, `wc_ucode_load_geometry()`):

```c
static int param_overlays = 1;
module_param_named(overlays, param_overlays, int, 0444);
MODULE_PARM_DESC(overlays,
	"1=Solaris cold-load seg0+12 (default), 0=RHEL3 seg0-only");
```

```c
	if (param_overlays) {
		struct wc_ucode_segment *s = &wc->ucode_segments[12];

		ret = wc_ucode_send_segment(wc, s->code, s->units, s->addr,
					    true, wc->ucode_init,
					    wc->ucode_n_init);
		if (ret)
			goto upload_failed;
		wc->ucode_resident[s->type] = s->id;
	}
```

Which image is loaded at all is selected by a second parameter (`drm-wildcat/wildcat_main.c`):

```c
int param_ucode = 2;
module_param_named(ucode, param_ucode, int, 0444);
MODULE_PARM_DESC(ucode, "Tomcat microcode at probe: 0=none, 1=pass-through wildcat/jfb_pt.ucode (enables 2D-over-DMA), 2=full geometry wildcat/jfb.ucode (default; GL segment streams; PassThrough-framed raw 2D still passes). Soft-fails if firmware absent");
```

Mode 2 is a superset of mode 1 on this hardware, because raw 2D still passes under resident geometry
microcode ([§7.11](#711-2d-and-3d-under-one-resident-program)) **[HW]**. Every mode soft-fails if
its blob is absent: the driver logs and continues with CPU scanout rather than failing to probe.

Native 3D submission is gated on the geometry mode being active — every submit path in
`drm-wildcat/wildcat_dma.c` refuses when `wc->ucode_mode != DRM_WILDCAT_UCODE_GEOMETRY`.

### 7.7.2 Reporting resident state to userspace

The reference driver exposes firmware state through its info ioctl
(`drm-wildcat/wildcat_drm.h`, `drm-wildcat/wildcat_main.c`):

```c
#define DRM_WILDCAT_UCODE_NONE		0
#define DRM_WILDCAT_UCODE_PASSTHROUGH	1
#define DRM_WILDCAT_UCODE_GEOMETRY	2
```

```c
	info->firmware_mode = wc->ucode_mode;
	info->firmware_version = wc->ucode_version;
	info->resident_group_a = wc->ucode_resident[1];
	info->resident_group_b = wc->ucode_resident[2];
	/* ... */
	if (wc->geometry_fw)
		info->features |= DRM_WILDCAT_FEATURE_GEOMETRY_UCODE;
```

A default load on a Solaris container reports mode 2, version `0x10100`, group A 0 and group B 12.
`drm-wildcat/tests/wildcat_info.c` prints exactly those fields.

### 7.7.3 Cleanup, suspend and reset

The 3Dlabs kernel driver frees every cached segment copy and the entry array on close, and also on
reload or partial allocation failure **[VENDOR]**. It has **no** firmware-specific suspend/resume
reload function. The vendor ABI does define a record intended to hand the microcode back to the
kernel "so it can re-initialize tomcat when coming out of power saving state"
(`CGPowerManagementSupportRec` in `tcmgmt.h`), but that binary contains no consumer for it
**[VENDOR]**.

The Solaris kernel, by contrast, re-loads the **pass-through** program on resume, checkpoint resume,
reset, pipe reconfiguration and several state-restore paths **[VENDOR]**. A driver that suspends
must therefore assume the control store is not preserved and plan to re-establish residency itself —
and must not copy that policy onto a geometry-resident device without re-uploading the container
afterwards, because the pass-through image lands inside dispatch bank A
([§7.5.3](#753-one-control-store-one-resident-program-there-is-no-personality-register)).

The reference driver releases the container and clears all residency at DMA shutdown, and has no
resume reload path (`drm-wildcat/wildcat_ucode.c`, `wc_ucode_clear_geometry()`):

```c
void wc_ucode_clear_geometry(struct wildcat_device *wc)
{
	if (wc->geometry_fw)
		release_firmware(wc->geometry_fw);
	wc->geometry_fw = NULL;
	wc->ucode_init = NULL;
	wc->ucode_n_init = 0;
	wc->ucode_version = 0;
	memset(wc->ucode_segments, 0, sizeof(wc->ucode_segments));
	memset(wc->ucode_order, 0, sizeof(wc->ucode_order));
	memset(wc->ucode_resident, 0, sizeof(wc->ucode_resident));
	wc->indirect_exec_enabled = false;
	if (wc->ucode_mode == DRM_WILDCAT_UCODE_GEOMETRY)
		wc->ucode_mode = DRM_WILDCAT_UCODE_NONE;
}
```

---

## 7.8 Demand-loading an overlay

### 7.8.1 The vendor protocol end to end

Overlay selection is driven from the GL client and executed by the kernel **[VENDOR]**:

1. The client's imaging path calls `__TCRequestOverlaySegment(gc, slot, pixelRequestCommand)`. It
   resolves the id through the slot's table; an out-of-range index, or a table entry of zero,
   returns immediately and leaves the request state untouched — a zero cannot cancel a request
   already recorded. Otherwise, on the first request of a submission it sets a validity flag and
   zeroes a three-entry id array (index 0 unused, index 1 = group A, index 2 = group B). If that
   slot already holds a different non-zero id it flushes pending work first — so an overlay is never
   replaced while commands that use it are still queued — then re-arms the flag and re-zeroes **all
   three** entries before recording the new id, discarding any request the other window had
   accumulated in this submission.
2. `__TCFlushBuffer` fills the submit record: its segment-id pointer is the array pointer if the flag is set,
   otherwise `NULL`. A null pointer means "change neither window".
3. `__TCResetRequestBuffer` clears the flag after submission. It does not erase instruction RAM; the
   kernel separately remembers what it last loaded.
4. In `TCProcessRequestBuffer`, for each of slots 1 and 2 whose requested id is non-zero and differs
   from the recorded resident id, the kernel checks `id < segmentCount`, builds
   `{0x13c00001, 0, 0xa0000000 | (address << 12) | size}`, points the DMA at the cached host copy
   with byte count `size << 5`, runs the drain/idle ladder, uploads, and records the new resident
   id.

The same kernel entry point also serves clear, accumulation and every pixel/texel operation, so all
of them run on the same firmware and DMA machinery; only the five client functions of
[§7.4.3](#743-what-the-overlays-are-for-and-the-two-host-selector-tables) ever change an overlay.

### 7.8.2 What the reference driver deliberately does not implement

The reference driver parses and retains all thirteen segments but implements **no demand loader**.
The only indices ever used are 0 (as the source of instruction-patch words) and 12 (for the cold
load). It renders the full fixed-function feature set that way, which is the practical
confirmation that ordinary geometry needs no overlay. A driver that wants the vendor's imaging
overlay paths must add both the client-side selector and the kernel-side swap, with the drain
sequence around it.

---

## 7.9 The vertex-routine dispatch table

### 7.9.1 Segment-0 lines 0..127 are two dispatch banks

The 3Dlabs kernel caches the first `0x1000` bytes of segment 0 — 128 instructions — and cuts every
live instruction patch from that window, with the second half at `+0x800` (64 instructions). That
window is a dispatch table **[VENDOR]**:

- lines **0..63** are dispatch **bank A**;
- lines **64..127** are dispatch **bank B**;
- routine *id* selects line *id* in bank A and line *id + 64* in bank B.

Direct draws execute **both** banks. Retargeting routine `0x10`'s bank-B line (line 80) changes what
a one-triangle draw under id `0x10` puts on the screen, and restoring the line restores the picture
**[HW]** ([§7.10.3](#7103-the-sequencer-fields-measured-on-hardware)). Because each of those draws
held one triangle, bank B runs *within* a primitive. Which vertices run which bank is not proven;
bank A for a primitive's first vertex and bank B for the vertices after it is the reading that fits
the measurements **[INFERRED]**.

### 7.9.2 The six-bit routine id and the vertex execution word

A vertex routine is named by a **six-bit id, 0..63** — exactly the bank size. In the 3Dlabs client
`__TC3ValidateFunctions` extracts it from a primitive's execution address as
`(execAddress & 0x0fc00000) >> 22`, and `__TC3FillVertexExecAddressTable` builds that address as
`functionId << 22 | 0x70000401` **[VENDOR]**.
The reference driver encodes the same formula, checked at compile time
(`drm-wildcat/wildcat_cougar_regs.h`):

```c
#define WC_TC_VERTEX_EXEC_TEMPLATE		0x70000401u
#define WC_TC_VERTEX_EXEC_WORD(exec_function) \
	(((unsigned int)(exec_function) << 22) | WC_TC_VERTEX_EXEC_TEMPLATE)
```

```c
static_assert(WC_TC_VERTEX_EXEC_WORD(WC_TC_EXEC_CLIP) == 0x79000401u,
	      "0x79000401 = the user-clip routine's execution word");
```

So `0x79000401` is id `0x24` and the literal `0x79400401` the vendor stores for a non-FILL polygon
face is id `0x25`.

Two words in the stream carry routine selection, and both matter:

- **the primitive's own execution word**, which holds the routine id in bits [27:22] as above; and
- **the register load** `{0x1c01d001, selector}` (`WC_TC_LOAD_EXEC_FUNCTION`), which carries the
  *packed-vertex selector* — `__TC3VertexFunctionTable[mask | 0x40]`, a **different** value from the
  routine id for the same state: for the plain state the routine is `0x10` while the selector is
  `0x1a` (`__TC3FillVertexExecAddressTable`, `__TC3ValidateFunctions`) **[VENDOR]**. The Mesa client
  emits it (`mesa/src/gallium/drivers/wildcat/wildcat_3d_client.h`) and the kernel validator accepts
  only the five selector values `0x1a`, `0x1b`, `0x1c`, `0x1d` and `0x21` there
  (`drm-wildcat/wildcat_main.c`, the `WC_TC_LOAD_EXEC_FUNCTION` arm). Writing a routine id into this
  register is rejected.

The live instruction patch of the next sections is a *third*, separate mechanism.

### 7.9.3 The five reserved slots and the live instruction patch

Five instruction lines in each bank are reserved holes: **40..44 in bank A** and **104..108 in bank
B**. In the shipped images every one of those ten lines holds the same filler instruction, and the
only other occurrence of that filler in segment 0 is line 0 **[VENDOR]**. The coincidence between
the filler positions and the kernel's ten patch destinations is a producer/consumer proof: the
filler is a **reserved-slot initialiser**, not padding, and the ten lines are pre-initialised holes.

The 3Dlabs kernel's patch, on a request carrying up to five ids, copies for each changed slot *i*:

- the selected routine's first eight 32-bit words (`id * 0x20`) to line `0x28 + i`;
- the eight words at source offset `id * 0x20 + 0x800` to line `0x68 + i`;

with destination frames `0xa0000001 | ((0x28 + i) << 12)` and `0xa0000001 | ((0x68 + i) << 12)`
**[VENDOR]**. In other words the host copies one instruction from each bank into that bank's reserved
hole, so the fixed dispatch entry at line `0x28 + i` now jumps wherever routine *id* jumps.

### 7.9.4 The 92-word transaction, and when to emit it

The whole transaction is `2 + 5 * (2 + 2 * 8)` = **92 words**: the sync prefix, then five slot pairs
of (frame + 8 instruction words) twice each. The reference driver's portable builder is the exact
expansion, and is shared by the kernel and by a host-side oracle
(`drm-wildcat/wildcat_3d_bootstrap.h`; the oracle is `drm-wildcat/tests/wc3d_bootstrap_dump.c`):

```c
#define WC3D_EXEC_FUNCTION_COUNT	5u
#define WC3D_EXEC_INSN_WORDS		8u
#define WC3D_EXEC_SECOND_HALF_BYTES	0x800u
#define WC3D_EXEC_ADDRESS_WORDS		(2u + WC3D_EXEC_FUNCTION_COUNT * \
					 (2u + 2u * WC3D_EXEC_INSN_WORDS))
```

```c
	for (function = 0; function < WC3D_EXEC_FUNCTION_COUNT; function++) {
		wc3d_u64 first =
			(wc3d_u64)function_ids[function] *
			WC3D_EXEC_INSN_WORDS * sizeof(wc3d_u32);
		wc3d_u64 second = first + WC3D_EXEC_SECOND_HALF_BYTES;
		wc3d_u32 word;

		if (second + WC3D_EXEC_INSN_WORDS * sizeof(wc3d_u32) >
		    segment0_bytes ||
		    wc3d_put(writer, 0xa0000001 |
			      ((0x28u + function) << 12)))
			return -1;
		for (word = 0; word < WC3D_EXEC_INSN_WORDS; word++)
			if (wc3d_put(writer,
				     wc3d_load_le32(segment0 + first +
						     word * sizeof(wc3d_u32))))
				return -1;

		if (wc3d_put(writer, 0xa0000001 |
			      ((0x68u + function) << 12)))
			return -1;
		for (word = 0; word < WC3D_EXEC_INSN_WORDS; word++)
			if (wc3d_put(writer,
				     wc3d_load_le32(segment0 + second +
						     word * sizeof(wc3d_u32))))
				return -1;
	}
```

**Ordering matters.** The patch must be emitted after the context state is resident and immediately
before the primitive commands — the 3Dlabs kernel processes it after the begin-state packet, and
Solaris appends it to its context/command sequence. A large vertex-context load emitted afterwards
can otherwise supersede a live instruction patch. The reference driver places it exactly there, at
the end of the draw prefix (`drm-wildcat/wildcat_3d.c`, `wc_3d_build_stream_locked()`):

```c
	if (execute_table &&
	    wc3d_build_execute_address_table(
		    &writer, wc->ucode_segments[0].code,
		    wc->ucode_segments[0].units * 32, function_ids))
		return -E2BIG;
```

The two hosts differ in how much they patch, on the *same* firmware **[VENDOR]**:

| Host | Patch | Per-class ids |
|---|---|---|
| 3Dlabs | all five slots (`0x28`..`0x2c` and `0x68`..`0x6c`), each with the id computed for its primitive class | carried by the patch itself; while any user clip plane is enabled, the five ids the `0x24` override displaces additionally go out as `{0x1c014801, points \| lines<<6 \| triangles<<12 \| quads<<18 \| polygon<<24}` (`__TC3ValidateFunctions`) |
| Solaris | slot 0 only (`0x28` and `0x68`), with source offsets biased so bank lines 16..39 and 80..103 are the copy source | sent as `{0x1c014801, five 6-bit fields}` from its own user-clip path (`ogl_ifb_eval_user_clip_path`) |

Both are valid; a new driver may pick either, but must be consistent.

**Installing the table is not what makes a primitive rasterise.** Uploading the 92-word transaction
completes cleanly and leaves visibility and readback unchanged **[HW]**: correct dispatch is
necessary, not sufficient. In the reference driver the patch is in fact optional and off by default
(`drm-wildcat/wildcat_ucode.c`):

```c
static bool param_indirect_exec;
module_param_named(indirect_exec, param_indirect_exec, bool, 0444);
MODULE_PARM_DESC(indirect_exec,
	"1=install the default five-entry Tomcat primitive execute table (experimental)");
```

Ordinary GL renders with it off, because the id also travels in the primitive's execution word and
the packed selector travels in the `0x1c01d001` register load. What *does* require it is the
multisample path: both `wildcat_msaa_capable()` and `wildcat_msaa_supported()` return false unless
`wc->indirect_exec_enabled` is set, so a device loaded without the parameter never advertises the
multisample capability. The module default is off, but the reference stack's validated configuration
loads with `indirect_exec=1`, and its conformance and benchmark results are obtained in that
configuration **[HW]**; the "experimental" wording of the parameter description is historical.

### 7.9.5 Routine ids the vendors select, and the ids this stack drives

The 3Dlabs client selects **17 distinct ids**: sixteen from its 256-byte
`__TC3VertexFunctionTable` — `0x10`, `0x12`..`0x16`, `0x18`, `0x1a`..`0x1f`, `0x20`, `0x21`, `0x22`
— plus `0x24`, which `__TC3ValidateFunctions` forces into all five slots whenever any user clip
plane is enabled. `__TC3FillVertexExecAddressTable` additionally stores `0x25` as a literal
execution word (`0x79400401`) for a non-FILL polygon face, which a scan of the table alone cannot
see. All of them index a direct-flow instruction in bank A with an in-range target, in the
containers checked **[VENDOR]**.

The reference stack names the ids it drives, plus the neighbours it recognises, in
`drm-wildcat/wildcat_cougar_regs.h`:

```c
#define WC_TC_EXEC_TRI				0x10u	/* no culling */
#define WC_TC_EXEC_LIT				0x12u	/* lit, untextured */
#define WC_TC_EXEC_LIT_TEX			0x13u
#define WC_TC_EXEC_LIT_NORMALIZE		0x14u
#define WC_TC_EXEC_LIT_TEX_NORMALIZE		0x15u
#define WC_TC_EXEC_LIT_CULL			0x18u
#define WC_TC_EXEC_CULL				0x1au	/* culling, untextured; also the packed selector for untextured */
#define WC_TC_EXEC_CULL_TEX			0x1bu	/* culling, 2D textured; also the packed selector for 2D */
#define WC_TC_EXEC_LIT_PACKED			0x1cu	/* packed selector, lit */
#define WC_TC_EXEC_LIT_CULL_TEX			0x1du	/* cull row lit+tex; also the packed selector for lit+tex */
#define WC_TC_EXEC_LIT_CULL_NORMALIZE		0x1eu
#define WC_TC_EXEC_LIT_CULL_TEX_NORMALIZE	0x1fu
#define WC_TC_EXEC_STR				0x20u	/* three texture coordinates (3D/cube) */
#define WC_TC_EXEC_STR_PACKED			0x21u	/* the packed selector for 3D/cube */
#define WC_TC_EXEC_STR_CULL			0x22u
#define WC_TC_EXEC_CLIP				0x24u	/* user clip planes */
#define WC_TC_EXEC_POLYGON			0x25u	/* GL_POLYGON / quads */
```

Two vendor-selected ids have no name there because this stack never emits them: `0x16`, selected by
the 3Dlabs table, and `0x17`, selected only by the Solaris client
([§7.9.6](#796-slots-that-no-known-host-enters)). The `ABI n.n` comments are the reference kernel
driver's own uapi version at which each id was enabled (`DRM_WILDCAT_ABI_MAJOR` /
`DRM_WILDCAT_ABI_MINOR` in `drm-wildcat/wildcat_drm.h`); they are not hardware revisions.

The whitelist in `wc_3d_build_stream_locked()` is `0x10`, `0x12`, `0x13`, `0x18`, `0x1a`, `0x1b`,
`0x1d`, `0x20`, `0x21`, `0x22`, `0x24`, `0x25` — transform-only, lit, culled, textured,
three-coordinate, user-clip and non-FILL polygon variants.

Two id values are anchored against the vendor tables and worth memorising: for the plain state
(unlit, untextured, unfogged, unculled, filled, unclipped) the routine is **`0x10`**, and the
packed-vertex selector for that same state is **`0x1a`** **[VENDOR]**.

**The kernel does not trust the client's choice.** The routine id a primitive declares in bits
[27:22] of its begin word is re-derived from the validated stream and pinned per primitive class —
points, lines, the user-clip routine `0x24`, the lit rows and the non-FILL polygon `0x25`
(`drm-wildcat/wildcat_main.c`, `exec_fn = (begin >> 22) & 0x3f`). On the multisample path the packed
selector is additionally pinned against an id derived from texture unit count, texture target and
fog (`wc_cmd_msaa_execute_function()`). The table image the kernel installs is its own derivation
and not the client's — `0x10` unless a user clip plane, a lit draw, a non-FILL polygon or
multisampling changes it — and a submission whose primitives demand two different images is refused
(`wc_cmd_validate_msaa_primitive()`):

```c
	if (validation->required_execute_function &&
	    validation->required_execute_function != function)
		return -EINVAL;
	validation->required_execute_function = function;
```

Which state selects which id is the subject of [chapter 9](09-geometry-engine.md).

### 7.9.6 Slots that no known host enters

Twenty-six of the sixty-four bank-A slots are live jumps that the 3Dlabs table never selects. They
resolve to 23 distinct targets, **none shared with any vendor-selected routine**, and are present
identically in all three containers **[VENDOR]**:

| Slot | Target | Slot | Target | Slot | Target |
|---:|---|---:|---|---:|---|
| 1 | `0x102` | 10 | `0x18a` | 48 | `0x142` |
| 2 | `0x125` | 11 | `0x192` | 49 | `0x145` |
| 3 | `0x15d` | 12 | `0x1a1` | 50 | `0x148` |
| 4 | `0x19c` | 15 | `0x19e` | 51 | `0x14c` |
| 5 | `0xdc5` | 23 | `0x2a9` | 52 | `0x151` |
| 6 | `0x172` | 37 | `0x435` | 60 | `0xd9e` |
| 7 | `0x192` | 45 | `0x528` | 61 | `0xdac` |
| 8 | `0x172` | 46 | `0x534` | 62 | `0xd6a` |
| 9 | `0x192` | | | 63 | `0xd78` |

(Targets are control-store lines in the 3Dlabs and Solaris 9 images. In the later Solaris build each
target moves up by the number of that build's five inserted instructions that precede it — a shift of
`+0` to `+6`: slot 23's `0x2a9` becomes `0x2ac`, slot 37's `0x435` becomes `0x438`.)

Two of the twenty-six are reachable after all: **slot 23 (id `0x17`)** is selected by the Solaris
client, and **slot 37 (id `0x25`)** by the Solaris client and, via its literal execution word, by the
3Dlabs client too. That leaves **24 slots / 21 distinct routine entry points that no known host
enters**. What they do is **unknown**: a static reachability pass over segment 0 can rank their code
shape (slots 48..52 point at five short blocks 3-5 lines apart; slot 4's target is two lines before
slot 15's) but names none of them, and naming any would need either a host that selects it or the
undecoded arithmetic half of the instruction set.

Separately, 21 bank-A lines are **not** direct-flow instructions and are never used as an id:
0, 13, 14, 17, 25, 35, 38, 39, 40..44, 47, 53..59 — line 0 and the five patch holes among them.
That the vendor ids and the non-direct-flow lines partition cleanly is the second independent
confirmation that lines 0..63 really are a jump table **[VENDOR]**.

### 7.9.7 Bounds, container-specificity and dirty tracking

Three hazards attach to the patch mechanism, and a new driver should handle all three.

**Bounds.** The hardware contract bounds an id to 0..63, because `id * 0x20 + 0x800 + 0x20` must stay
inside the cached `0x1000`-byte window. The reference builder validates only against the whole of
segment 0, which is far looser — an out-of-range id would upload unrelated firmware words into live
instruction RAM. Clamp to `id < 64`, and reject `id == 0`: the vendor treats a zero id as
end-of-list, and line 0 holds the filler.

**Container-specificity.** A routine id is meaningful only relative to the image actually loaded.
Between the 3Dlabs image and the later Solaris build **all seventeen** vendor-selected ids resolve to
different template bytes, because the patch copies raw instruction words: for most of them only the
relocated 12-bit branch target differs
([§7.10.2](#7102-host-relocation-is-confined-to-the-first-instruction-word)) — which is precisely the
field that decides where the dispatch entry jumps — and six (`0x18`, `0x1e`, `0x1f`, `0x20`, `0x21`,
`0x22`) differ in the instruction itself, beyond the relocated field: their bank-A line 24 and
bank-B lines 94..98 are genuine program differences inside the cached window. Against the Solaris 9
(format 2) image the hazard does not arise: its segment 0 differs from the 3Dlabs one by a single
instruction at line `0x194`, outside both banks, so all 128 dispatch lines are identical
**[VENDOR]**. The rule to
implement is simple and covers every case: **cut the patch words from the container you actually
loaded**, as the reference builder does by passing `wc->ucode_segments[0].code`. Copying an id table
from one vendor's host onto another vendor's image is what breaks.

**Dirty tracking.** The vendor re-issues the patch whenever the computed ids change — lighting,
texture, fog, cull, polygon mode, multisample, and any user clip plane, which forces all five slots
to `0x24`. Its address table is **device-global**, not per-context, so a multi-context driver must
re-patch on context switch as well. The reference driver re-emits on change
(`drm-wildcat/wildcat_3d.c`, `wc_3d_build_stream_locked()`):

```c
	execute_table = wc->indirect_exec_enabled &&
		(!wc->context3d.execute_table_emitted ||
		 wc->context3d.execute_table_function != execute_function);
```

Finally, the whole transaction can be checked outside the kernel: an independent parser reads
segment 0 from the container and an independent producer regenerates all 92 words
(`drm-wildcat/tests/check_wc3d_bootstrap.py`, `parse_tcat_segment0()` and
`execute_address_words()`), and the two agree with the kernel builder word for word.

---

## 7.10 Differences between the shipped firmware images

### 7.10.1 Three containers, one program

| Container | Size | MD5 | `hardwareID` | segment-0 instructions |
|---|---:|---|---:|---:|
| 3Dlabs Linux `wcgga3.img` | 155072 | `1685d5ffce7a14386877359505f093a4` | `0xBAADF00D` | 3724 |
| Solaris 9 `jfb.ucode` | 155196 | `3a6b756ca02bcffad518f26da44714b8` | 2 | 3724 |
| later Solaris `jfb.ucode` | 155356 | `b585b6d4caab3a56d997ff86103df722` | 3 | 3729 |

Segments 1..12 are **byte-identical in all three** **[VENDOR]**. Only segment 0 differs, and even
there:

- against the Solaris 9 image, the 3Dlabs segment 0 differs in **exactly one instruction out of
  3724**, at control-store line `0x194`. Both words are the same sequencer action branching to the
  same target `0x196`; the differing bits lie in the undecoded part of the instruction. Each
  instruction is shown as its eight 32-bit words, decoded little-endian from the file **[VENDOR]**:

  ```text
  3Dlabs  : 01960005 00000000 4cc00000 00000000 88883c80 0f048888 0000000e 00000000
  Solaris9: 0196b8f5 00000000 8cc00000 0000000b 88883c83 0f048888 0000000e 00000000
  xor     : 0000b8f0 00000000 c0000000 0000000b 00000003 00000000 00000000 00000000
  ```

- the later Solaris build is the same program with five extra instructions; the large apparent diff
  is entirely branch targets relocated by the insertions **[VENDOR]**.

The practical consequence is worth stating plainly: **the same firmware serves three different
vendor GL stacks**, including one whose string table advertises extensions well above the others.
Whatever those extensions do, they were implemented without new microcode **[INFERRED]**.

### 7.10.2 Host relocation is confined to the first instruction word

Comparing the 3Dlabs image with the later Solaris build — the only pair of shipped containers that
carries a host relocation — the host-dependent difference is confined to the **first 32-bit word of
an instruction, from bit 16 upward**. Words 1..7 never relocate: aligning on them, 3702 of the 3724
3Dlabs instructions have byte-identical words 1..7 in the other build, and only four pairs differ
anywhere in `w0[15:0]` **[VENDOR]**. The whole 32 bytes are *not* identical — word 0's target field
is exactly what moves — and whatever still differs after that alignment is a genuine program
difference, not relocation.

That field is the 12-bit absolute branch target. It was checked by pairing instructions between the
two builds on their invariant words 1..7 and then testing every candidate bit position for the one
whose extracted value maps to the paired line: a masked alignment yields 3,699 comparable pairs and
1,401 of 1,401 targets map exactly, while the stricter anchor set scores 229 of 229 anchored pairs —
229 of 504 if every unanchored target is charged as a miss, still about 2.5x the next-best bit slice,
and the only slice with no misses among the pairs it can be scored on **[VENDOR]**. Nothing else in
the instruction relocates.

This is the one ISA fact a driver author may actually need: it is why two builds of the same program
can differ in hundreds of instructions and still be the same program, and why a diff of two
containers must mask that field before it means anything.

### 7.10.3 The sequencer fields, measured on hardware

Below, `V[i:j]` is a bit range of the instruction read as one 256-bit little-endian integer, with
word 0 lowest (`V[0:31]` is word 0). The measurements uploaded single control-store lines between
draws with the geometry program resident and compared the pictures of fixed one-triangle draws.
Routine `0x1b` culls the clockwise triangle, and routine `0x10` entered through `0x1b`'s dispatch
line draws nothing. Each written line was vendor instruction bytes with only the field under test
changed. The upload facility is a lab tool outside the reference driver.
[Evidence](../findings/isa_rediscovery/E2_isa_lab_2026-11-14.md), §7.4–7.7.

| Field | Measured behaviour |
|---|---|
| `V[16:27]` | **The absolute branch target.** Changing this field alone — at a dispatch line, and at free-store lines nothing had executed before — switches which routine runs, reversibly. A jump to a free line that jumps again chains **[HW]**. |
| free store `0xe8c`..`0xe8e` | Instructions written there execute **[HW]**. |
| the vendor pure jump | `w0 = target << 16 \| 0x0001` with the canonical filler in words 1..7 (`00000000 4cc00000 00000000 88883c80 0f048888 0000000e 00000000`) is taken at dispatch entry **[HW]**. |
| `V[0:2]` = 1 | Branches whatever `V[3:6]` and `V[7]` say: all 32 combinations **[HW]**. |
| `V[0:2]` = 4 | Does not branch: execution continues at the next line **[HW]**. |
| `V[0:2]` = 5 | **Conditional**; `V[3:6]` selects the predicate. With one fixed word in one context, condition 10 was always taken; 0, 1, 2, 6, 9, 11 and 12 never; 3, 4, 5, 7, 8, 13, 14 and 15 on some vertices only. Condition 1 was mixed in one run and never taken in another, so the predicates read dynamic state. Condition 0 does not mean "always" under action 5 **[HW]**. |
| `V[7]` | **Not** a plain invert under action 5: condition 0 with `V[7]` set was still not taken, and condition 1 with `V[7]` set hung the engine **[HW]**. Meaning unknown. |
| bank B | Executed by direct draws ([§7.9.1](#791-segment-0-lines-0127-are-two-dispatch-banks)) **[HW]**. |

Control-field edits are as dangerous as any other instruction write. Two of the measured changes hung
the engine, and each was cleared by a reboot. One was action 5 with condition 1 and `V[7]` set.
The other was routine `0x10` entered through `0x1b`'s dispatch line for a **two**-triangle packet;
one-triangle draws stayed healthy, which is consistent with the bank-B reading of §7.9.1
**[INFERRED]**.

Still undecoded: the predicate each condition value tests, `V[7]`, and the whole datapath (words
1..7 and the rest of word 0). Every use of the instruction set beyond moving control flow needs
arithmetic, so no GL feature and no custom vertex function can come from it yet.

---

## 7.11 2D and 3D under one resident program

There is no second, 2D microcode. The geometry program is the command-stream arbiter, and raw 2D
packets pass through it.

**Measured** **[HW]**: raw 2D image-write DMA packets land byte-exact in the framebuffer under
resident geometry microcode — a full 1920x1080 frame plus 300 glyph-sized updates, read back over
the aperture, 0 bad samples out of 1260 on three consecutive runs.

**The condition** is framing. Every raw block must be wrapped in the PassThrough envelope; a Cougar
bank load sent naked while geometry microcode is resident is parsed by Tomcat as its own command and
stalls the FIFO. The reference driver emits the envelope per sub-packet
(`drm-wildcat/wildcat_dma.c`, `wc_image_write_hdr()`):

```c
	b[i++] = cpu_to_le32(WC_CG_PACKET_HEADER(6));
	b[i++] = cpu_to_le32(WC_CG_ENVELOPE_OPEN_TOKEN);
	b[i++] = cpu_to_le32(WC_CG_ENVELOPE_OPEN);
	b[i++] = cpu_to_le32(WC_CG_LOAD(0x63, CG_DLCTRL));
	b[i++] = cpu_to_le32(WC_ROP_COPY);
	b[i++] = cpu_to_le32(WC_CG_ENVELOPE_CLOSE);
	b[i++] = cpu_to_le32(WC_CG_ENVELOPE_CLOSE_TOKEN);
```

The vendor side confirms the same fact from the other direction: the 3Dlabs X server driver emits an
identical envelope-wrapped image-write sequence unconditionally, with no branch on which microcode is
resident — it has no way to know, since the container is loaded by the kernel **[VENDOR]**.

The 3Dlabs stack additionally maintains a stream-level machine state (`CGSetMachineState`): entering
pass-through emits `{0x400002, 0x5b000002, 0x5a000000}` and leaving it emits
`{0x400002, 0x5a000001, 0x5b000001}`, while switching to the geometry-DMA state closes and drains any
open raw section first **[VENDOR]**. A driver that mixes programmed-I/O raw writes with DMA'd
geometry needs the same discipline.

**Cost.** Passing raw 2D through the geometry parser costs roughly 9%: about 70.8 ms versus 64.9 ms
per 1920x1080 frame under the pass-through program. Both are 11–12x faster than CPU aperture writes
(about 781 ms) **[HW]**.

Which loader owns which image is vendor-dependent and worth knowing when reading vendor traces
**[VENDOR]**:

| Stack | Pass-through loaded by | Geometry container loaded by |
|---|---|---|
| 3Dlabs | the X server driver, at chip start-up | the kernel, at DRM initialisation |
| Solaris | the kernel (attach, resume, reset, state restore) | a user-space daemon |
| Reference Linux stack | the kernel | the kernel |

In the reference stack `xorg-video-wildcat` contains no microcode code at all; the kernel owns both
blobs and declares them with `MODULE_FIRMWARE` ([chapter 13](13-linux-reference-drivers.md)).

---

## 7.12 Obtaining the blobs: provenance, licensing and packaging

The two runtime files a driver needs are **[VENDOR]**:

| Runtime name | Size | MD5 | Origin |
|---|---:|---|---|
| `wildcat/jfb.ucode` | 155196 | `3a6b756ca02bcffad518f26da44714b8` | the Solaris 9 graphics package `SUNWjfb 9.0.0,REV=2003.01.14`, file `/usr/lib/jfb.ucode`; `TCAT` container, format 2. The later Solaris build (155356 bytes, `b585b6d4caab3a56d997ff86103df722`, format 3) installs under the same name and is equally accepted — the loader takes format 2 or 3 ([§7.10.1](#7101-three-containers-one-program)) |
| `wildcat/jfb_pt.ucode` | 556 | `3c0b320db976d358c5662e7812e70ca0` | the 556-byte pre-framed upload stream held in the Solaris `jfb` kernel driver's data section: the three-word prologue `{0x13c00001, 0x00000000, 0xa0001011}` immediately followed by the 544-byte (`0x220`) pass-through program — the same bytes the 3Dlabs X server driver embeds as `WC3PassThroughMicrocode`. Locate it by searching the module's data for the little-endian byte sequence of that prologue and taking 556 bytes, then verify the MD5. Byte-identical in Solaris 9 and Solaris 10 |

Both are Sun Microsystems binaries. Their licence — the agreement shipped with the `SUNWjfb`
packages and the corresponding patch — **grants no right of redistribution**. A distribution can
package them only for local installation from media the user already owns: a non-free package built
on the user's machine, with mirroring and binary redistribution restricted. That is the only lawful
route; there is no free replacement, because writing one would require the instruction set
([§7.1](#71-scope-the-container-and-the-protocol-not-the-instruction-set)).

The 3Dlabs Linux driver package carries its own container (installed as `/etc/X11/wcgga3.img`) under
an equally restrictive proprietary notice, so it is an alternative source of the same segments 1..12
but is not redistributable either. It also **cannot be fed to the reference driver as-is**: its
header's second word is the placeholder `0xBAADF00D`, which fails the init-word-count bound, so only
the Solaris-form container is accepted.

Practical requirements for a port:

- install path `/lib/firmware/wildcat/`, names exactly `jfb.ucode` and `jfb_pt.ucode`;
- both files optional — absence must reduce capability, not fail the driver load;
- declare them so an initramfs builder can find them (`MODULE_FIRMWARE` on Linux);
- never embed either blob in a source tree or a binary package you redistribute.

---

## 7.13 Failure modes and safety rules

Anything that writes instruction RAM is the most dangerous class of operation on this board.

- **A wrong instruction can hang the sequencer.** Neither vendor driver has an engine watchdog or
  any **fault-triggered** reset; both log and give up **[VENDOR]**. The Solaris kernel does expose a
  warm re-initialisation ioctl (`ifb_ioctl_reset`, dispatched from `ifb_ioctl` on command `0x4a07`:
  no PCI reset, no D-state change, and it reloads the pass-through program at the end), but it never
  drains and it refuses to reload microcode while any context is live, so it is a quiescent-system
  operation **[VENDOR]**. The reference driver's in-place recovery replays the same initialisation
  after a wedge, but only if the register aperture still answers
  ([§3.7.6](03-probe-init-and-safety.md)); a sequencer hang that poisons the aperture needs a
  reboot, because on this platform an MMIO bus error is a kernel panic and there is no usable PCI
  reset ([chapter 3](03-probe-init-and-safety.md)) **[HW]**.
- **The poisoning is specific to resident geometry microcode.** A malformed bank-load word with no
  microcode present does nothing at all; the same word under resident geometry microcode wedges the
  aperture immediately — proven by that negative control **[HW]**. Worse, on a system with a
  framebuffer console the deferred-damage worker ([chapter 3](03-probe-init-and-safety.md)) keeps
  drawing on its own and walks into the poisoned aperture with no user action, so any experiment near
  instruction RAM must run with the console disabled — in the reference driver `nofbdev=1`, which
  removes fbcon, the damage worker and the console.
- **Restore the resting subsystem routing before any CPU store to `0x6000` + 0.** A programmed-I/O
  store to the FIFO command port while the `0x010f01ff` routing is installed is a fatal deferred bus
  error; the vendor CPU-stores only displaced offsets in that window and feeds the FIFO by DMA
  **[HW]** ([chapter 3](03-probe-init-and-safety.md)).
- **Never send a raw Cougar word unframed** while geometry microcode is resident
  ([§7.11](#711-2d-and-3d-under-one-resident-program)).
- **Sync the filesystem before any upload experiment.** The failure mode is a machine that stops
  answering, not an error code.
- **Keep uploads synchronous and ordered.** Each chunk must complete before the next is issued; a
  partially applied instruction-RAM write has no defined state and no way to be read back.
- **Do not author instructions in a driver** — not even control fields, two of which hung the engine
  when measured ([§7.10.3](#7103-the-sequencer-fields-measured-on-hardware)). The free control store **above** segment 0 is about 116
  lines (`0xe8c`..`0xeff` for the format-2 container, 111 lines for the format-3 one,
  [§7.4.1](#741-addressing-is-an-instruction-index)), or up to 256 more only by evicting the overlay
  windows — which is a
  compatibility loss, since one vendor makes an overlay resident before declaring readiness. Space
  is not the blocker; the undecoded datapath and the absence of any recovery path are
  ([§7.1](#71-scope-the-container-and-the-protocol-not-the-instruction-set)).

---

## 7.14 Open questions and unverified items

**Settled.** Nothing this stack sends executes segment 12: with it never loaded (`overlays=0`) every
gated arm that does not need a depth write passes
([§7.7.1](#771-cold-load-policies-and-the-parameter-that-selects-them)), and the depth write swaps
group-B segment 9 into the same window for itself ([§10.5.4](10-fragment-pipeline.md)) **[HW]**.
The Solaris cold load of segment 12 is kept only for fidelity with the vendor's readiness sequence.

**Open, and affecting a driver:**

1. **Whether a suspend/resume cycle preserves the control store.** The 3Dlabs binary never consumes
   its own re-upload record, the Solaris kernel reloads the pass-through program on resume — which
   suggests the store is lost — and the reference driver has no resume path. Assume it is lost and
   reload the container ([§7.7.3](#773-cleanup-suspend-and-reset)).
2. **Whether the 25-word point table is needed in a single-sample configuration.** Both vendors
   send it and no container carries it. A load without it
   survives reload and vendor recovery; native POINT, smooth POINT and quad-POINT
   oracles pass (0/147 differing smooth-reference pixels). Neither boundary proves
   the constant store was empty. Keep sending it until an empty-store trial is possible.
3. **Whether the vendor's four-rung idle handshake is required before writing instruction RAM**, or
   a drained DMA queue suffices; and what `PY_GRFSTAT` bit `0x8000` reports. The reference loader's
   shorter sequence has never failed ([§7.6.7](#767-the-idle-handshake-before-writing-instruction-ram)).
   A trial of the vendor ladder returned 0 before both bootstrap
   segments, and its twelve fresh-row RGB checks pass, as with the shorter
   default. That is one idle control for each form; it does not answer a live overwrite
   or name bit 0x8000.
4. **Why the first few raw 2D packets after a geometry load are dropped**, in a land–drop–land
   pattern; prime past it with blind writes ([§7.6.8](#768-what-verification-is-possible)).
   A fresh-row, per-load-pattern probe matches all twelve initial
   RGB values in every fence/delay control and after recovery's display restore.
   Count versus time remains unclassified; see §5.15.3.
5. **The imaging overlays.** What each of segments 1..11 computes, and how the
   `pixelRequestCommand` fields that select one are encoded
   ([§7.4.3](#743-what-the-overlays-are-for-and-the-two-host-selector-tables)). Needed only by a
   driver that wants the vendor's imaging and pixel-transfer paths; the reference stack never
   enters an overlay.

**Instruction-level questions, deliberately out of scope until the datapath has been validated on
hardware** (the sequencer fields are, [§7.10.3](#7103-the-sequencer-fields-measured-on-hardware);
[§7.1](#71-scope-the-container-and-the-protocol-not-the-instruction-set)):
what the 24 unentered dispatch slots (21 distinct routines) do; what the one differing instruction
at control-store line `0x194` encodes; what the bank-B instruction does for each routine id (that
direct draws execute bank B is proven, [§7.9.1](#791-segment-0-lines-0127-are-two-dispatch-banks));
whether a microcode routine can write a rasterizer register per primitive; whether the five reserved
dispatch holes per bank could be widened; the semantics of the 29 container init words beyond word
0's self-framing and the group-A address; the expansion of the `LoadWCS` / `Load WCS Sync`
mnemonics; and the true size of the control store (4096 lines follows from the 12-bit fields; nothing
has been written above line `0xffb`).

**Not reachable with any shipped image**: a container `typeCount` above 3 or a segment id above 12
(both are rejected), an overlay swap mid-stream (the reference driver swaps no overlay), and whether
`0x63010000` behaves the same on boards with a different multisample configuration.
