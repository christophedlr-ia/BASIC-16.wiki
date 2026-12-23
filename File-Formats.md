# File Formats

| Extension | Meaning | Use in BASIC-16 |
|---|---|---|
| `.BAS` | BASIC source | Compiler input |
| `.BI` | BASIC include file (declarations, `TYPE`, `CONST`) | Read through `$INCLUDE`. QBX's `.BI` files must parse unchanged |
| `.OBJ` | OMF object module | Compiler output, linker input. Also produced by Open Watcom C, MASM/TASM and QBX `BC` |
| `.LIB` | OMF library (a collection of `.OBJ` modules with a dictionary) | Linker input: BASIC-16 runtime, QBX libraries, C/ASM libraries |
| `.QLB` | QuickBASIC/QBX Quick Library | Used by the QBX IDE. It is a pre-linked image, not a plain OMF library. How to support it is still being studied ([[Roadmap]] phase 3) |
| `.EXE` | DOS MZ executable | Linker output |

## OMF

OMF (Relocatable Object Module Format, Intel/Microsoft) was chosen because it is the native object format of 16-bit DOS toolchains. This keeps BASIC-16 interoperable with C (Open Watcom), assembler and QBX objects.

The implementation is `src/common/omf.*`, shared by BC16 and LINK16:
* `OmfWriter` writes one module.
* `OmfReader` reads records and decodes fixups, threads included.

Step 1.4 checks it against real tools (`make omfcheck`, see [[Building and Testing]]). A program written with `OmfWriter` in two modules (an `EXTDEF`/`PUBDEF` far call, a `DGROUP` group, data over two `LEDATA` records, a stack segment, a start address) is:
* read without complaint by Open Watcom `dmpobj`;
* linked by **wlink** and by the **QBX `LINK.EXE`**, and both programs run correctly in DOSBox.

`OmfReader` also reads, without error, the objects of the Open Watcom C compiler and of BC 7.1. LINK16 reads objects and libraries with it; the library format and its dictionary are described in [[Linker]].

### Record layout

Every record is a type byte, a 16-bit little-endian length (the bytes that follow, checksum included), the contents, and a checksum byte. All the bytes of a record add up to 0 modulo 256. A checksum of 0 means "not computed" and is accepted by the reader. An odd record type is the 32-bit variant of the record (`0x99` for `SEGDEF`, …), with 32-bit offsets. The writer only emits the 16-bit forms.

* **Index:** one byte below 0x80, otherwise two bytes `0x80|high, low` (up to 0x7FFF). Indices start at 1.
* **Name:** a length byte followed by the characters.

### Records written by BASIC-16

| Record | Type | Contents |
|---|---|---|
| `THEADR` | 80 | module name |
| `COMENT` | 88 | attribute byte, class byte, data. Class 00 = translator, 9F = default library (the name, without a length byte), A1 = "new OMF" (CodeView) |
| `LNAMES` | 96 | names, used by `SEGDEF` and `GRPDEF` (segment, class and group names) |
| `SEGDEF` | 98 | ACBP byte, 16-bit length, segment name, class name and overlay name indices. ACBP: alignment ×32 (1 byte, 2 word, 3 paragraph, 4 page) + combination ×4 (0 private, 2 public, 5 stack, 6 common) + 2 if the segment is exactly 64 KB (B bit) |
| `GRPDEF` | 9A | group name index, then `FF` + segment index for each member |
| `EXTDEF` | 8C | names of the external symbols, each followed by a type index (0) |
| `PUBDEF` | 90 | base group and segment indices, then name, 16-bit offset, type index (0) |
| `LEDATA` | A0 | segment index, 16-bit offset, at most **1024 bytes** of data (the limit of Microsoft LINK) |
| `FIXUPP` | 9C | the fixups of the `LEDATA` just before it (see below) |
| `MODEND` | 8A | module type: 80 = main module, +41 = start address present, followed by its fix data |

The writer batches names, externals and publics into as few records as possible. A segment's length is only known at the end of the module, so `OmfWriter::finish()` **rewrites the `SEGDEF` records in place**. Every index has the same size in both versions of the record, so the record keeps its size.

A field that receives a fixup is never split across two `LEDATA` records.

### Fixups

A `FIXUP` subrecord is:
* a `locat` word: `1`, `M` (1 = segment-relative, 0 = self-relative), the location (4 bits), and the offset of the field in the `LEDATA` (10 bits);
* a fix data byte: `F` (frame from a thread), the frame method (3 bits), `T` (target from a thread), `P` (no displacement), the target method (2 bits);
* the frame datum, then the target datum (indices);
* a 16-bit displacement, unless `P` is set.

| Location | Field |
|---|---|
| 0 | low byte |
| 1 | 16-bit offset |
| 2 | 16-bit segment base (paragraph) |
| 3 | 32-bit far pointer (offset, segment) |
| 4 | high byte |
| 5 | loader-resolved offset (same as 1) |

| Method | Frame | Target |
|---|---|---|
| 0 | segment index (SI) | segment index |
| 1 | group index (GI) | group index |
| 2 | external index (EI) | external index |
| 3 | frame number | frame number |
| 4 | the location's segment | — |
| 5 | the target's frame | — |

A `THREAD` subrecord (first bit 0: `0 D 0 method thread`) stores a frame (`D` = 1) or target method and datum in one of 4 threads. Later fixups refer to it with the `F` or `T` bit. BC 7.1 uses threads heavily: frame thread 0 = `DGROUP`, and target threads for its data segments. BASIC-16 always writes explicit fixups, but the reader resolves threads, which persist until the end of the module.

### What BC 7.1 emits

Observed with `dmpobj` on BC's output for a 3-line program (`X% = 5: PRINT "HI"; X%: END`):

* **Comments.**
  * `COMENT` translator: `Microsoft BASIC Compiler 7.1`.
  * `COMENT` default library: `bcl71enr`, the runtime library chosen by the compiler switches (here near strings, real-mode, the emulator math package).
  * `COMENT` A1: "new OMF" (CodeView information).
* **Code segment.** It is named after the module: `HELLO_CODE`, class `BC_CODE`, PARA PUBLIC.
* **Data segments**, members of **`DGROUP`**, in this order:

  | Segment | Class | Alignment and combination |
  |---|---|---|
  | `BR_DATA`, `BR_SKYS` | `BLANK` | PARA PUBLIC |
  | `COMMON` | `BLANK` | PARA COMMON |
  | `BC_DATA` | `BC_VARS` | WORD PUBLIC: the variables (`X%`) |
  | `NMALLOC`, `ENMALLOC` | `BC_VARS` | WORD COMMON |
  | `BC_FT` | `BC_SEGS` | WORD PUBLIC |
  | `BC_CN` | `BC_SEGS` | PARA PUBLIC: string constants, as a 4-byte descriptor (length, offset) followed by the characters |
  | `BC_DS` | `BC_SEGS` | PARA PUBLIC |
  | `BC_SAB`, `BC_SA` | `BC_SEGS` | WORD PUBLIC |

  CodeView adds two more segments, outside `DGROUP`: `$$SYMBOLS` (class `DEBSYM`) and `$$TYPES` (class `DEBTYP`), BYTE PRIVATE.
* **Runtime calls.** The externals are runtime entry points, called far: `B$PSSD` (print a string), `B$PEI2` (print an INTEGER), `B$CENP` / `B$CEND` (end of the program), plus data such as `$AC`, `$DAC`, `b$seg`, `b$EVTFLG`, `B$mpsbps`.
* **Module header.** The code segment starts with a header: the bytes `bl`, then the module name padded with spaces to 8 characters, with fixups to the data segments.
* **Program start.** The module is written as a **non-main** module: the start address comes from the runtime library.

The BASIC-16 code generator (step 1.5) will reproduce these names and classes, so that its objects link with QBX libraries (see [[QBX Reference]]).
