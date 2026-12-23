# Language Support

Legend: ✅ implemented · 🚧 in progress · ⏳ planned · ❓ under study

## QBX baseline (phase 1–2)

| Feature | Status | Notes |
|---|---|---|
| Core syntax (variables, type suffixes `% & ! # $ @`, `DIM`, `CONST`, labels/line numbers) | 🚧 | Parsed and checked ([[Syntax]], [[Semantics]]). Code for INTEGER, LONG, SINGLE, DOUBLE, CURRENCY (`@`, PDS 7.1), STRING and `STRING * n` ([[Code Generation]]) |
| Integer and long arithmetic, logical and relational operators, string concatenation and comparison | ✅ | |
| SINGLE, DOUBLE and CURRENCY arithmetic, math functions (`SQR`, `SIN`, `COS`, `TAN`, `ATN`, `EXP`, `LOG`, `ABS`, `SGN`, `INT`, `FIX`, `RND`, `RANDOMIZE`, `TIMER`, `VAL`, `CINT`, `CLNG`, `CSNG`, `CDBL`, `CCUR`, `STR$`) | ✅ | BC's 8087 emulator conventions ([[Code Generation]]) |
| Control flow (`IF`, `SELECT CASE`, `FOR`, `DO/LOOP`, `WHILE/WEND`, `GOTO`, `GOSUB`, `ON`…`GOTO`/`GOSUB`, `EXIT FOR`/`DO`) | ✅ | `FOR` on any numeric variable |
| `PRINT`, `LPRINT`, `WRITE` (with `;`, `,`, `TAB`, `SPC`), `PRINT [#n,] USING`, `LPRINT USING` | ✅ | |
| `END`, `STOP`, `SYSTEM`, `CLS`, `LOCATE`, `COLOR`, `BEEP`, `SWAP` | ✅ | |
| `SUB` / `FUNCTION`, `CALL`, `DECLARE` (`CDECL`, `ALIAS`), `BYVAL`, `SEG`, `STATIC`, `SHARED`, recursion | ✅ | BC's calling convention ([[Code Generation]]); not yet: `SEG` parameters in procedures of the module |
| `DEF FN` (single-line and block, `EXIT DEF`) | ✅ | |
| `TYPE ... END TYPE` (user-defined types) | ✅ | Elements of every type, record assignment, arrays of records |
| Fixed-length strings (`STRING * n`): variables, record elements, arrays, local and `STATIC`, as arguments | ✅ | |
| Arrays (static/dynamic, `$STATIC`/`$DYNAMIC`, `OPTION BASE`, `REDIM [PRESERVE]`, `ERASE`, `LBOUND`/`UBOUND`, array parameters) | ✅ | QBX descriptor layout ([[Code Generation]]); up to 8 dimensions, no huge arrays |
| `INPUT`, `LINE INPUT` (keyboard), `DATA`/`READ`/`RESTORE` | ✅ | |
| `COMMON [SHARED] [/block/]` | ✅ | Shared with modules compiled by BC |
| Files: `OPEN` (both forms, `ACCESS`, `LOCK`, `SHARED`, `LEN`), `CLOSE`, `RESET`, `PRINT #`, `WRITE #`, `INPUT #`, `LINE INPUT #`, `GET`/`PUT` (records, variables), `SEEK`, `LOCK`/`UNLOCK`, `WIDTH`, `IOCTL`, `BLOAD`/`BSAVE`, `EOF`, `LOF`, `LOC`, `SEEK()`, `FREEFILE`, `FILEATTR`, `INPUT$`, `IOCTL$`, `LPOS` | ✅ | `FIELD` too; not yet: `OPEN ... FOR ISAM` |
| Files and directories: `KILL`, `NAME`, `MKDIR`, `RMDIR`, `CHDIR`, `CHDRIVE`, `FILES`, `DIR$`, `CURDIR$` | ✅ | |
| Error handling (`ON [LOCAL] ERROR GOTO`, `ON ERROR RESUME NEXT`, `RESUME [0 \| NEXT \| label]`, `ERROR`, `ERR`, `ERL`, `ERDEV`, `ERDEV$`) | ✅ | Switches `/E` and `/X` as in BC ([[Command Line]], [[Code Generation]]) |
| String functions `LEN`, `LEFT$`, `RIGHT$`, `MID$`, `CHR$`, `ASC`, `STR$`, `HEX$`, `OCT$`, `INSTR`, `UCASE$`, `LCASE$`, `LTRIM$`, `RTRIM$`, `SPACE$`, `STRING$`, `INKEY$` | ✅ | |
| Numeric functions `ABS`, `SGN`, `CINT`, `CLNG` | ✅ | On INTEGER and LONG |
| Strings of bytes: `MKI$`, `MKL$`, `MKS$`, `MKD$`, `MKC$`, `MKSMBF$`, `MKDMBF$`, `CVI`, `CVL`, `CVS`, `CVD`, `CVC`, `CVSMBF`, `CVDMBF`; `MID$` statement, `LSET`, `RSET` | ✅ | |
| System: `DATE$`, `TIME$` (functions and statements), `COMMAND$`, `CSRLIN`, `POS`, `ENVIRON$`, `ENVIRON`, `FRE`, `SETMEM`, `STACK`, `DEF SEG`, `PEEK`, `POKE`, `INP`, `OUT`, `WAIT`, `VARPTR`, `VARSEG`, `VARPTR$`, `SADD`, `SSEG`, `SSEGADD`, `ERR =`, `CLEAR`, `RUN`, `CHAIN`, `SHELL`, `SLEEP`, `TRON`/`TROFF` (ignored, as BC) | ✅ | `CHAIN`, `RUN`, `SHELL`, `INP`/`OUT`/`WAIT` and `SLEEP` checked against BC's code, not run by the tests |
| Graphics, sound, events (`SCREEN`, `PSET`, `LINE`, `PLAY`, `SOUND`, `ON KEY`…) | ⏳ | Step 1.12 |
| Metacommands (`$INCLUDE`, `$DYNAMIC`, `$STATIC`) | ✅ | `$INCLUDE` reads QBX `.BI` files |
| ISAM | ❓ | |

## VB6/VB7 extensions (phase 4)

| Feature | Status | Notes |
|---|---|---|
| Typed function returns: `FUNCTION F(...) AS INTEGER` | ⏳ | |
| UDTs as function return values | ⏳ | |
| UDTs as parameters (already partly in QBX, by reference) | ⏳ | |
| `Try` / `Catch` / `Finally` | ⏳ | Must coexist with `ON ERROR` |
| Classes | ⏳ | Top priority of phase 4 |
