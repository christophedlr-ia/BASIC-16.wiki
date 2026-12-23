# Linker

> **Status:** LINK16 v0 is implemented (step 1.15). It links BC16 and BC 7.1 objects with BASIC-16's runtime (`B16RT.LIB`) or with QBX's (`BCL71ENR.LIB`, `BRT71ENR.LIB` and its run-time module), C and assembler objects, into DOS MZ executables. The DOS and Linux builds write identical files.

```
LINK16 [switches] objs [,[exe] [,[map] [,[libs]]]] [;]
```

The syntax is MS LINK's (see [[Command Line]]). For example:

```
LINK16 /NOD PROG+MOD,,NUL,B16RT;     (BASIC-16 runtime)
LINK16 PROG;                         (QBX runtime: the object names bcl71enr)
```

## Passes

LINK16 runs under DOS, so it never holds the program in memory. It reads every module twice.

1. **Pass 1.** It reads the objects given, in order, then the library modules that define symbols still undefined. For each module it records:
   * its segments, combined by name and class;
   * its groups;
   * its public and external symbols;
   * the end of the initialized data of each segment;
   * an upper bound of its relocations.

   A library module is only pulled for an external referenced by a non-weak `EXTDEF`.
2. **Layout.** It puts the segments in order, gives them addresses, and fixes the group frames, `_edata`/`_end`, the entry point and the stack.
3. **Pass 2.** It reads each module again. Every `LEDATA`, with its fixups applied, and every `LIDATA` (expanded) goes to its place in the `.EXE`, in record order: a later record overwrites an earlier one, as BC 7.1 relies on (see [[Code Generation]]).

The symbol table is a hash table (1024 chains) of symbols allocated from 4 KB pools. A module's names, segments, groups and externals are fixed-size tables that are reused for each module. Up to 512 names and 1024 externals fit per module, and 16,000 relocations per program.

## Segments

* **Combining.** Segments with the same name and class are combined unless one of them is private:
  * public and stack segments are concatenated, each part aligned as its `SEGDEF` says;
  * common segments overlap, and the combined segment takes the size of the largest part.

  The combined segment takes the strictest alignment of its parts.
* **Order.** By default, classes come in the order they first appear, and within a class segments come in the order they first appear. LINK16 uses **DOSSEG order** when an object holds a `COMENT` of class 9Eh, as QBX's and BASIC-16's start-up modules do, or with `/DOSSEG`:
  1. segments of a class ending in `CODE`;
  2. the other segments outside `DGROUP`;
  3. `DGROUP`, with class `BEGDATA` first, then the other classes, then `BSS`, then `STACK`.
* **`_edata` and `_end`.** In DOSSEG order, these two symbols are defined when they are referenced and not defined. `_edata` is the start of the first `BSS` or `STACK` segment of `DGROUP`, and `_end` the start of its `STACK`. They are relative to `DGROUP`. BASIC-16's start-up module uses them to clear the BSS and the stack (see [[Runtime]]).
* **Groups.** A group's frame is the paragraph of its lowest segment. A group may not span more than 64 KB.
* **Stack.** The first segment with combine type *stack* gives SS:SP: SS is its paragraph, SP its size (`/STACK:n` replaces that size).

## Symbols

* Names are **case-insensitive** by default, as in MS LINK; `/NOI` makes them case-sensitive.
* `LPUBDEF`/`LEXTDEF` (Open Watcom's static symbols) are local to their module.
* **Weak externals** (`COMENT` A8h, written by MS C): a weak external does not pull a library module. If it is still undefined at the end, it takes the value of its default external.
* An absolute public (a `PUBDEF` without a segment, such as the 8087 emulator's `FIxRQQ` constants) is a constant. Its value is used as such by an offset fixup, whatever the fixup's frame.
* An external left undefined is an error: `X.obj(X.BAS) : error L2029: 'NAME' : unresolved external`. It is reported once, for the first module that refers to it.

## Libraries

Libraries come from the command line, in order, then from the default libraries named by the objects (`COMENT` 9Fh), unless `/NOD` is given. A library name without a path is also searched in the directories of the `LIB` environment variable, as MS LINK does. On the Linux host, the name is tried as given, then in upper case. A library that is not found gives `warning L4051: NAME.lib : cannot find library`. MS LINK then prompts for a path; LINK16 goes on, and the symbols it should have defined are reported as unresolved.

The libraries are searched in turn until a whole pass over them pulls no new module, so a module may refer to a library named before its own.

### Dictionary

An OMF library (`F0h` header, as written by MS LIB and wlib) gives its page size, which is the header record's length + 3, and the position and number of its dictionary blocks. Each 512-byte block holds:
* 37 buckets, each the word offset (/2) of an entry, or 0;
* a free-space byte (offset 37);
* entries made of the name (a length byte, then the text), then the page number of the module that defines it (16-bit).

A module starts at page × page size.

Four hashes of the name give a starting block and its step (modulo the number of blocks), and a starting bucket and its step (modulo 37). LINK16 uses the usual algorithm: each character is OR'ed with 20h, and 16-bit rotations by 2 run from both ends of the name, starting from the length. The search tries buckets in a block until it finds an empty bucket or has tried all 37. It then goes on to the next block, **keeping the current bucket** and not restarting from the first one: restarting misses 19 of the 2016 names of `BCL71ENR.LIB`. With this rule, all of them are found, as are all the names of `BRT71ENR.LIB` and of a wlib library.

## Fixups

`FIXUPP` records apply to the `LEDATA` just before them. THREAD subrecords are decoded by the shared `OmfReader` (see [[File Formats]]).

* **Target.** A segment (the module's part of it), a group, an external, or a frame number. The displacement is added. In a 16-bit record the displacement is **signed**: MASM writes `_end-2` as `FFFEh`.
* **Frame.** Segment (its paragraph), group, external (its group if the symbol was defined with one, else its segment), frame number, location (the segment of the bytes fixed), or target (the segment's own frame for a segment target, the symbol's frame for an external, the group for a group).
* **Locations.** Low byte, high byte, 16-bit offset (and loader-resolved offset), 16-bit base, and 32-bit pointer. The value is **added** to the bytes already there.
  * A segment-relative offset must fall within 64 KB of its frame, otherwise `error L2002: fixup overflow at SSSS:OOOO`.
  * A self-relative fixup is relative to the end of the location.
* **Relocations.** A base or pointer fixup whose frame is not a constant (a frame number or an absolute symbol) adds a relocation to the `.EXE` header, as segment:offset of the word, the segment being that of the fixed bytes.

## The .EXE

The MZ header has:
* the image size;
* the relocations;
* the header size, padded to 512 bytes as MS LINK does, with room for pass 1's upper bound of relocations;
* minimum extra paragraphs: from the end of the initialized data to the end of the last segment, so a BSS or stack at the end is not stored in the file;
* maximum `FFFFh`;
* SS:SP, and CS:IP from the `MODEND` of the module that has a start address. A second start address gives a warning.

The image is cleared first, so the gaps between segments are zeros.

The `.EXE` is not byte-identical to MS LINK's. MS LINK pulls library modules in another order, so the runtime's parts of a segment are placed differently (for example `CONST` before `_DATA`), but the program behaves the same.

## Map file

The map file is written when a map field is given (not `NUL`) or with `/MAP`. It holds:
* the segments (start, stop, length, name, class), as in MS LINK's map;
* the group origins;
* the publics sorted by address, with absolute ones marked `Abs`;
* the entry point.

It is written before the `.EXE`, so it is there to help when a fixup error stops the link.

## Switches

| Switch | Meaning |
|---|---|
| `/MAP` (`/M`) | Write a map file (named after the `.EXE`) |
| `/NOD` | Ignore the default libraries named in the objects |
| `/NOI` | Case-sensitive names |
| `/DOSSEG` (`/DO`) | DOSSEG segment order |
| `/STACK:n` (`/ST:n`) | Stack size in bytes |
| `/NOLOGO` | No banner |
| `/?` | Usage |

Switches may be abbreviated as in MS LINK. `/NOE`, `/E`, `/F`, `/PACKC`, `/CO`, `/LI`, `/BATCH` and `/INFO` are accepted and have no effect. Other switches give `warning L4017`.

## Messages and exit codes

Messages use MS LINK's numbers and texts where they exist:
* `fatal error L1093: A.obj : object not found`;
* `L2029` unresolved external;
* `L2025` symbol defined more than once;
* `L2002` fixup overflow;
* `L4051` library not found.

They are followed, as in MS LINK, by `There was 1 error detected` or `There were N errors detected`. The exit code is 0 on success and 2 on error.

## Not supported yet

* `COMDEF`/`LCOMDEF` (communal variables, used by C), `COMDAT`, `BAKPAT`/`NBKPAT`, absolute segments (`SEGDEF` with alignment 0): each gives an error naming the record;
* fixups after an `LIDATA`;
* overlays, `/EXEPACK`, `.COM` output, CodeView information;
* the interactive prompts for missing fields.

## Tests

* `make test`: unit tests (`tests/unit/t_link.cpp`) check the dictionary hashes, `LIDATA` sizes, and a program of two objects written with `OmfWriter`. The program has a group, a base fixup, a far pointer to an external, an offset in a group, and a stack. The test checks its MZ header, relocations and image. These tests run under DOS too.
* `make omfcheck`: the OMF test program is also linked by LINK16 and run in DOSBox.
* `make rtcheck`: the programs of `tests/rt/LIST` are linked by `LINK16.EXE` under DOS with `B16RT.LIB`; the host `link16` must write the same `.EXE`.
* `make linkcheck`: every `tests/cg` program, with its BC-compiled modules, is linked by `LINK16.EXE` with QBX's runtime instead of the QBX LINK. This covers floating point, `PRINT USING`, files, graphics, events and ISAM. Each must print its recorded output, and the host build must write the same `.EXE`.
* `tests/cg/cgrun.sh -l FILE.BAS` links a program with LINK16 (with `-r`: and BASIC-16's runtime).

The current subset (INTEGER/LONG/STRING programs) therefore builds with BASIC-16's tools only: BC16, LINK16 and `B16RT.LIB`.
