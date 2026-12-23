# Roadmap

| Phase | Content | Status |
|---|---|---|
| 0 | Project skeleton: Open Watcom build (DOS 16-bit + Linux host), test harness running in DOSBox | ✅ Done |
| 1 | **QBX baseline:** lexer and parser for the QBX syntax, core statements and built-in functions, code generation to OMF `.OBJ`, linking to a DOS `.EXE` | Planned |
| 2 | **QBX ecosystem:** `$INCLUDE` of QBX `.BI` files, linking against QBX `.LIB` libraries, calling conventions compatible with C/ASM/QBX | Planned |
| 3 | **`.QLB` support:** investigate the Quick Library format and how to use it | Planned / research |
| 4 | **VB6/VB7 extensions:** typed returns (`As`), UDTs as parameters and return values, `Try`/`Catch`/`Finally`, classes | Planned |

Within phase 4, classes are the top priority.

## Phase 1 steps

| Step | Content | Status |
|---|---|---|
| 1.1 | Lexer: QBX tokens, keywords, type suffixes, line numbers and labels, comments and metacommands ([[Lexical Rules]]) | ✅ Done |
| 1.2 | Parser and syntax tree: one line at a time, block checks, `$INCLUDE` ([[Syntax]]) | ✅ Done |
| 1.3 | Semantic analysis: types, `DEF`*type*, symbols and scopes, `SUB`/`FUNCTION`/`DEF FN`, records, labels, constant folding ([[Semantics]]) | ✅ Done |
| 1.4 | OMF writer and reader, shared with the linker, checked with wlink and the QBX LINK ([[File Formats]]) | ✅ Done |
| 1.5 | 16-bit x86 code generation for a first subset (`PRINT`, assignment, integer and string expressions, `IF`, `FOR`, `GOTO`) | Planned |
| 1.6 | Runtime v0 (Open Watcom C + ASM, OMF `.LIB`), QBX-compatible entry points (see [[QBX Reference]]) | Planned |
| 1.7 | LINK16 v0: OMF reading, segments and groups, fixups, MZ `.EXE` writing | Planned |
| 1.8 | The rest of the QBX statements: `ON ERROR`/`RESUME`, `OPEN`, graphics, events, ISAM, `MID$` statement… (see [[Syntax]]) | Planned |

Each step is tested against the real QBX with differential tests (see [[QBX Reference]]).
