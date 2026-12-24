# Roadmap

| Phase | Content | Status |
|---|---|---|
| 0 | Project skeleton: Open Watcom build (DOS 16-bit + Linux host), test harness running in DOSBox | ✅ Done |
| 1 | **QBX baseline:** lexer and parser for the QBX syntax, core statements and built-in functions, code generation to OMF `.OBJ`, linking to a DOS `.EXE` | Planned |
| 2 | **QBX ecosystem:** `$INCLUDE` of QBX `.BI` files, linking against QBX `.LIB` libraries, calling conventions compatible with C/ASM/QBX | Planned |
| 3 | **`.QLB` support:** investigate the Quick Library format and how to use it | Planned / research |
| 4 | **VB6/VB7 extensions:** typed returns (`As`), UDTs as parameters and return values, `Try`/`Catch`/`Finally`, classes | Planned |
| 5 | **Interpreter:** compiles to a compact code in memory, with BC16's front end and the same runtime; breakpoints, single step, variables | Planned (design to be decided) |
| 6 | **IDE:** like QBX's, but more complete: editor, running and debugging the program directly, making `.EXE` files with BC16 and LINK16 | Planned |

Within phase 4, classes are the top priority.

## Phase 1 steps

| Step | Content | Status |
|---|---|---|
| 1.1 | Lexer: QBX tokens, keywords, type suffixes, line numbers and labels, comments and metacommands ([[Lexical Rules]]) | ✅ Done |
| 1.2 | Parser and syntax tree: one line at a time, block checks, `$INCLUDE` ([[Syntax]]) | ✅ Done |
| 1.3 | Semantic analysis: types, `DEF`*type*, symbols and scopes, `SUB`/`FUNCTION`/`DEF FN`, records, labels, constant folding ([[Semantics]]) | ✅ Done |
| 1.4 | OMF writer and reader, shared with the linker, checked with wlink and the QBX LINK ([[File Formats]]) | ✅ Done |
| 1.5 | 16-bit x86 code generation, first subset: INTEGER/LONG/STRING expressions and variables, records, `PRINT`, `IF`, `FOR`, `DO`, `WHILE`, `SELECT CASE`, `GOTO`/`GOSUB`/`ON`…`GOTO`, string functions. Objects laid out like BC's, linked and run with the QBX LINK and runtime ([[Code Generation]]) | ✅ Done |
| 1.6 | Code generation: `SUB`/`FUNCTION` (parameters, locals, recursion, `DECLARE` of externals, `CALL`), `DEF FN` | ✅ Done |
| 1.7 | Code generation: arrays (static and dynamic, `REDIM`, `ERASE`), `INPUT`, `DATA`/`READ`/`RESTORE`, `COMMON` | ✅ Done |
| 1.8 | Code generation: SINGLE, DOUBLE and CURRENCY (BC's floating-point conventions), math functions | ✅ Done |
| 1.9 | Error handling: `ON [LOCAL] ERROR`, `RESUME`, `ERROR`, `ERR`, `ERL`, `ERDEV`, switches `/E` and `/X` | ✅ Done |
| 1.10 | Files: `OPEN`, `CLOSE`, `PRINT #`, `WRITE #`, `INPUT #`, `LINE INPUT #`, `GET`/`PUT`, `SEEK`, `EOF`, `LOF`, `LOC`, `FREEFILE`, `KILL`, `NAME`, directories | ✅ Done |
| 1.11 | Fixed-length strings, `FIELD`/`LSET`/`RSET`, `MID$` statement, `MKI$`/`CVI` and the other conversions, `PRINT USING`, the remaining functions | ✅ Done |
| 1.12 | Graphics, sound and events: `SCREEN`, `PSET`, `LINE`, `CIRCLE`, `PAINT`, `VIEW`, `WINDOW`, `PALETTE`, `PLAY`, `SOUND`, `ON KEY`/`TIMER`/… | ✅ Done |
| 1.13 | ISAM (PDS 7.1 databases): `OPEN ... FOR ISAM`, records, indexes, seeks, transactions | ✅ Done |
| 1.13b | QBX gaps: `CALLS`, `SEG` parameters in definitions, `SIGNAL`, BC's error positions, plain-statement argument checks | ✅ Done |
| 1.14 | Runtime v0 (Open Watcom C + ASM, OMF `.LIB`), QBX-compatible entry points: INTEGER/LONG/STRING subset, procedures, arrays, `DATA`, `INPUT`, fatal errors ([[Runtime]]) | ✅ Done |
| 1.15 | LINK16 v0: objects and libraries (dictionary, default libraries, weak externals), segments and groups (DOSSEG order, `_edata`/`_end`), fixups, MZ `.EXE` and map file; links with BASIC-16's and QBX's runtimes ([[Linker]]) | ✅ Done |
| 1.16 | Runtime: the other entry points. 1.16a floating point (BC's 8087 emulator interrupts) and currency; 1.16b files, strings of bytes, `PRINT USING`, screen, system; 1.16c error trapping; 1.16d events and sound; 1.16e graphics; 1.16f [[ISAM]] with our own engine and file format | ✅ Done |

Each step is tested against the real QBX with differential tests (see [[QBX Reference]]).

Since 1.15, programs are linked by LINK16 (`make rtcheck`, `make linkcheck`), and since 1.16 every supported program builds with BASIC-16's tools only. Steps 1.5 to 1.13 link with the QBX runtime; since 1.14, the programs that need only the subset of [[Runtime]] v0 also run with BASIC-16's own runtime (`make rtcheck`): it already exists, so the generated code can be checked by running it before BASIC-16 has its own runtime (1.14). The language is completed first, so that the runtime is written against a compiler that already produces every entry point it must provide.
