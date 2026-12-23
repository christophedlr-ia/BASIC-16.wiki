# Runtime

> **Status: v0 implemented** (step 1.14, `src/rt/`, built as `build/rt/B16RT.LIB`), being completed in step 1.16. Implemented:
> * the INTEGER, LONG and STRING subset: `PRINT`, strings and their functions, procedures and `DEF FN`, dynamic arrays, `DATA`/`READ`/`RESTORE`, `INPUT`/`LINE INPUT`, `COMMON`, `CLS`/`LOCATE`/`COLOR`/`BEEP`, fatal run-time errors;
> * SINGLE, DOUBLE and CURRENCY (1.16a): the emulator interrupts, conversions, comparisons, math functions, `PRINT`, `STR$`, `VAL`, `READ`/`INPUT`, `RND`/`RANDOMIZE`, `TIMER`;
> * error trapping (1.16c): `ON [LOCAL] ERROR`, `RESUME`, `ERROR`, `ERR`/`ERL`/`ERDEV`, and GOSUB/RETURN for modules compiled with `/E`, `/X`, `/V` or `/W`.
>
> Files and the other statements still need the QBX runtime (see [[Roadmap]]).

BASIC-16 has its own runtime library, compatible with QBX's (see [[QBX Reference]]): the same entry points (`B$...`), the same data layouts (string and array descriptors, module header, procedure frames) and the same calling convention. Objects compiled by BC16 **and by BC 7.1** link with it. Nothing in it comes from QBX: it is written from the behavior observed in BC's objects and programs (the observations are on this page and in [[Code Generation]]).

## Building and linking

The runtime is Open Watcom C (16-bit, medium model: far code, near data) with a start-up module in assembly (`crt0.asm`, wasm). `make rt` builds `build/rt/B16RT.LIB`.

- **Calling convention.** Every entry point is declared with `#pragma aux (bcproc) name "B$XXXX"`, where `bcproc` is `parm reverse routine []`: arguments pushed left to right, removed by the callee (`RETF n`), results in AX or DX:AX. A routine may change AX, BX, CX, DX and ES. SI, DI, BP and DS are kept.
- **Compiler switches.** `-mm -0 -s -zl -zls -of+ -nc=BC_CODE -nt=B16_TEXT`:
  - there is no Open Watcom C library: the long arithmetic helpers it calls (`__I4M`, `__U4M`, `__I4D`, `__U4D`) are in `crt0.asm`;
  - `-of+` makes traceable frames (an odd saved BP marks a far frame); `rt_caller()` follows them to find the BASIC code that called the runtime;
  - the code goes in segment `B16_TEXT`, class `BC_CODE`, with the BASIC modules' code.
- **Pragma pitfall.** The `aborts` attribute must not be added to a routine with stack parameters: Open Watcom then reads them at `[bp+2]`.
- **Linking.** Programs link with [[Linker|LINK16]], or with the QBX `LINK`, and this library instead of QBX's: `LINK16 /NOD prog,,,B16RT;` (`/NOD`: BC's objects name `bcl71enr` as their default library).

## Memory layout

`crt0.asm` holds a `DOSSEG` record, as QBX's start-up module does. LINK (and LINK16) then orders the segments as DOS programs expect, and it defines `_edata` (the start of class BSS) and `_end` (the start of class STACK). DGROUP holds, in this order:
1. BC's segments: `BR_DATA`, `BR_SKYS`, `COMMON`, `BC_DATA`, `NMALLOC`, `ENMALLOC`, `BC_FT`, `BC_CN`, `BC_DS`;
2. `BC_SAB`, the modules' `BC_SA` segments, then `BC_SAE`;
3. the runtime's data and BSS;
4. a 3 KB stack, as QBX's.

The string space follows the stack and goes up to the end of the 64 KB of DGROUP: about 61 KB, as `FRE("")` gives in QBX. A segment of class `BC_SEGS` that only the runtime defines (`BC_SAE`) comes after the BASIC modules' `BC_SA` segments. As a result, the far pointers to the module headers lie between the labels at `BC_SAB` and `BC_SAE`.

The runtime's BSS and the stack are cleared at start-up, from `_edata` to the top of the stack. LINK does not store them in the `.EXE` file, and DOS does not clear memory. A label in the runtime's own `_BSS` would not do, because LINK places the modules' parts of a segment in the order it loads the modules.

## Start-up and end

The start-up code does the following:
1. it sets DS = SS = DGROUP, clears the BSS, and keeps the PSP, the program and 64 KB of DGROUP, giving the rest of memory back to DOS for the far heap;
2. it installs an `INT 0` handler (*Division by zero*);
3. it runs the module level of the **first module linked**, whose header is the first far pointer of the `BC_SA` list, at header + 30h, in the same frame as a procedure (see below) with the temporaries of header offset 22h.

`B$CENP` (end of the module level), `B$CEND` (`END`, `SYSTEM`) and `B$CENC(n)` (`END n`) restore `INT 0` and end the program with exit code 0 or n.

## Procedure frames

This is the layout BC's code relies on. It was observed in what BC's procedures read, and the runtime implements it.

| | |
|---|---|
| `B$ENRA` (CX = size of the locals) | `push bp; mov bp, sp`, then below BP: `[bp-2]` the previous frame, `[bp-4]` SI, `[bp-6]` DI, `[bp-8]` CX, `[bp-0Ah]`…`[bp-12h]` zero (error and GOSUB state: BASIC-16 keeps the number of GOSUBs at `[bp-0Ah]` and the local error handler at `[bp-0Ch]`), then the locals, cleared |
| `B$ENSA` | the same, for a `STATIC` procedure: the locals are not cleared |
| `B$ENFA` | `DEF FN`: the same frame without locals |
| `B$EXSA` | restores DI, SI, the previous frame and BP, keeps AX and DX, and returns to the procedure (which ends with `RETF n`) |
| `B$EXFA` | leaves the frame and the `DEF FN` itself (a far return to its caller) |

A BASIC procedure therefore keeps SI and DI for its caller.

## Strings

- **Descriptors** are 4 bytes: the length, then the near offset of the characters.
- **The string space** is a list of blocks. Each block has a 4-byte header: its size, then the address of the descriptor that owns it (0 when the block is free). The characters follow, padded to an even size.
- **Compaction.** When the string space is full, the live blocks slide down and their owners are updated. A routine must therefore re-read a descriptor after any allocation.
- **Fixed blocks** (the descriptors of string arrays) are taken from the top of the same area, downward.
- **Temporaries** are 40 descriptors owned by the runtime. A string function returns one, and any routine that receives one consumes it. When the pool is exhausted, the error is *String formula too complex*.
- **`B$SASS(source, destination)`** takes a temporary's characters without copying them.
- **`B$SCPF(s)`** makes the result of a string `FUNCTION` (or `DEF FN`) a temporary. It **moves** the characters and leaves the result variable empty. BC's code does not free that variable, which lives in the frame being left. A copy would leave a block owned by a dead stack location, and the next compaction would write into the stack.
- **`B$SACT(a, x, y)`** is `a$ = x$ + y$` when neither operand needs a temporary. BC compiles that form so (see [[Code Generation]]). When `a` is `x` and its characters are the last block, `y` is appended in place.
- **Fixed-length strings and records**: `B$LDFS(far address, length)` returns a temporary. `B$ASSN(far source, length, far destination, length)` copies them, with a length of 0 meaning a descriptor, and pads with spaces.

## PRINT

Observed with BC 7.1's runtime, output redirected:

- An item that does not fit in the rest of the 80-column line starts a new line, unless it is at column 1. A longer item is written whole.
- A number is printed as its sign or a space, the digits and a space.
- `,` goes to the next 14-column zone. When that zone would be the last one (column 70), it goes to a new line instead.
- `TAB(n)` goes to column n (taken modulo 80, at least 1), on a new line if the cursor is past it. `SPC(n)` writes n modulo 80 spaces.
- A carriage return in the text is written as CR LF.
- Output goes to DOS handle 1. `CLS`, `LOCATE` and `COLOR` use the BIOS only when standard output is the console.

## Arrays

`B$DDIM`, `B$RDIM` and `B$RDMP` (`REDIM PRESERVE`) take a variable number of arguments: the bounds, the element size, the dimensions + flags word and the descriptor, as described in [[Code Generation]]. They fill the QBX descriptor:
- a numeric or record array is a DOS memory block (`INT 21h` 48h), at offset 0;
- a string array is a fixed block of descriptors in DGROUP.

`DIM` of an array already dimensioned gives *Duplicate definition*. Bounds out of order, or more than 64 KB, give *Subscript out of range*. `ERASE` frees a dynamic array and clears a static one. `LBOUND` and `UBOUND` check the dimension.

## DATA, READ and INPUT

- Each module has its own read position, found from the caller's code segment: a module's code segment starts with its header, whose offset 0Ch points to its `DATA` text. An entry whose code offset is `FFFFh` ends the list.
- `RESTORE label` goes on from the first `DATA` at or after the label's offset.
- Numbers are read as decimal (with a fraction and an exponent, rounded half to even) or as `&H`/`&O`. A quoted item read into a number gives *Syntax error*, a value out of range *Overflow*, and the end of the list *Out of DATA*.
- `B$INPP` prints the prompt and `? ` (unless the flags say otherwise), reads a line from standard input, and echoes it when the input is not the console.
- `B$INPP` then checks the number of items and their types. On a mismatch it prints `Redo from start` and asks again.
- The `B$RDxx` calls that follow take the line's items, until `B$PEOS`. `LINE INPUT` (`B$LNIN`) takes the whole line.

## Floating point and CURRENCY

`fpu.asm` (coprocessor code) and `fp.c` (formatting, parsing and the entry points). The C code never uses floating-point types: a SINGLE is handled as its 4 bytes, a DOUBLE or a CURRENCY as 8.

**Emulator interrupts.** BC writes the 8087 instructions as `INT 34h`–`3Dh` (see [[Code Generation]]). At start-up the runtime looks for a coprocessor and installs handlers for these vectors; it puts the old ones back at exit. A handler **rewrites the instruction in the caller's code** into the real one, then returns to it, so that it runs again, and every later time, on the coprocessor at full speed:
* `CD 34`…`CD 3B` becomes `9B D8`…`9B DF` (`FWAIT`, ESC);
* `CD 3C xx` becomes `9B` + a segment prefix + ESC. Bits 7–6 of xx give the segment (DS, SS, CS, ES), and its low 3 bits the low bits of the ESC opcode;
* `CD 3D` becomes `9B 90`.

A coprocessor is therefore needed. The runtime uses 387 instructions such as `FSIN`, `FCOS` and `FPTAN` on any argument. Without a coprocessor, the first floating-point instruction stops the program with "Advanced feature unavailable". A software emulator may come later. The coprocessor runs with its state after `FNINIT`: 64-bit precision, round to nearest, exceptions masked. The externals `FIDRQQ`… that BC's objects name are absolute symbols of value 0, and no fixup uses them.

**Number formatting** (as observed in BC 7.1's output):
* **Digits.** A SINGLE is written with 7 significant digits and a DOUBLE with **15**, rounded **half up** (12345665! prints `1.234567E+07`), with trailing zeros dropped.
* **Notation.** With value = 0.d₁…dₙ × 10^E and P the precision:
  * **fixed** notation when E ≤ P and, for E ≤ 0, when −E + n ≤ P;
  * otherwise `d₁.d₂…dₙE±xx` (`D` for a DOUBLE), with at least two exponent digits.

  For example, `.0000001` stays fixed but `1E-08` does not, and the DOUBLE `.00000000015` stays fixed.
* **Signs and STR$.** A blank or `-` comes first. `PRINT` adds a space after the number; `STR$` does not.
* **CURRENCY** is always written in fixed notation, with up to 4 decimals (`922337203685477.5807`).

The digits come from the coprocessor: |x| × 10^(P−1−e) in 80-bit precision (powers 10^(2^i) as exact-nearest 80-bit constants), + 0.5, truncated, then `FBSTP`. The estimate of e, from `log10`, is corrected when the result has P+1 or P−1 digits.

**Parsing** (`VAL`, `READ`, `INPUT`):
* **Digits.** Up to 40 significant digits are kept, and the first 18 are scaled by a power of ten in 80-bit precision.
* **READ and INPUT** are strict: blanks around the number and an optional type character at the end are allowed; anything else is "Syntax error" for `READ`, or "Redo from start" for `INPUT`.
* **`VAL`** ignores blanks anywhere (`VAL(" 1 2")` = 12, `VAL("- 3")` = −3) and stops at the first character that does not fit.
  * `&H`/`&O`: a value up to FFFFh is a signed INTEGER (`VAL("&HFFFF")` = −1), a larger one a LONG.
  * A sign before `&` is a "Type mismatch".
  * `VAL("1e400")` is an "Overflow", `VAL("1E-400")` is 0.
* **CURRENCY** values are parsed exactly from their digits and rounded half to even (`READ` of `12.34567` gives 12.3457).

**Infinities and NaNs.** QBX's runtime with a coprocessor (the oracle in DOSBox) does not trap the coprocessor's exceptions. BASIC-16 behaves the same way:
* **Inline code.** `1 / 0#`, the overflow of a product, or `SQR(-1)` give an infinity or a NaN without an error.
* **Printing.** These values print as `1.#INF`, `-1.#INF`, `-1.#IND` (the coprocessor's default NaN) and `1.#QNAN` (any other NaN), with `STR$` as well.
* **Conversions** to INTEGER, LONG and CURRENCY (`CINT`, `CLNG`, `CCUR`, assignments, CURRENCY products) give no Overflow. A value out of range becomes 8000h, 80000000h or 8000…0, the coprocessor's "integer indefinite". BC folds an out-of-range floating-point constant assigned to an INTEGER to −32768 as well.
* **Additions and subtractions** of CURRENCY values do report an Overflow.
* **Functions** check only some arguments:
  * `SIN`, `COS`, `TAN`: an "Illegal function call" for an infinity, a NaN, or |x| ≥ 2^31.
  * `ATN`: an "Illegal function call" for an infinity or a NaN.
  * `LOG`: an "Illegal function call" for an argument ≤ 0, an infinity or a NaN.
  * `EXP`: 0 for a NaN or −∞, "Overflow" for +∞, and +∞ (no error) for a result that is too large.
  * `SQR`, `ABS`, `INT`, `FIX` and `SGN` pass infinities and NaNs through (`SGN` of a NaN is that NaN).
* **`x ^ y`:**
  * **Integer exponent below 2^31** (repeated multiplications):
    * x ^ 0 is 1;
    * an infinite or NaN base gives "Overflow", except ∞ ^ −n, which is 0;
    * 0 ^ −n is an "Illegal function call";
    * a result that is too large is +∞.
  * **Larger integer exponents** follow the same rules, except that a result that is too large gives "Overflow".
  * **Other exponents:** `EXP(y × LOG(x))` with the rules of `EXP` and `LOG`. For example, 2 ^ ∞ gives "Overflow", 1 ^ ∞ gives 0, 0 ^ .5 gives 0, and 0 ^ −.5 and (−8) ^ (1/3) give "Illegal function call".

**CURRENCY arithmetic** is done on the CPU stack, as BC expects:
* `__aFcyadd` and `__aFcysub` check for signed overflow.
* `__aFcymul` multiplies exactly (128 bits), divides by 10000 and rounds **half to even** (.0003@ × .5@ = .0002; −.0003@ × 1.5@ = −.0004). Too large a product gives 8000…0, without an error.
* `CCUR`, `CINT` and `CLNG` of a CURRENCY round half to even as well.
* `INT`/`FIX` of a CURRENCY are computed on the coprocessor (exact for every CURRENCY value).

**RND** is BASIC's generator:
* the seed is 24 bits, 50000h at start; each step is seed = (seed × FD43FDh + C39EC3h) mod 2^24, and the value is seed / 2^24;
* `RND(0)` repeats the last value;
* `RND(n)` with n < 0 sets seed = (bits of the SINGLE n mod 2^24) + (bits >> 24), then steps;
* `RANDOMIZE x` sets bits 8–23 of the seed to the XOR of the two high words of the DOUBLE x;
* `RANDOMIZE` without an argument asks `Random-number seed (-32768 to 32767)? `, re-asking with `? ` after a blank line, "Overflow" if the number is out of range, and "Redo from start"; the integer becomes bits 8–23 of the seed.

All of this matches QBX's values. `TIMER` comes from DOS's time (hundredths of seconds).

## Error trapping

`err.c` and `crt0.asm` implement it. As observed with BC 7.1's runtime:

**Where an error goes.** At an error, the runtime looks for the handler:
1. **Local handlers.** It walks the procedure frames from the innermost one outward. The first frame with an active local handler (`ON LOCAL ERROR`) takes the error. The error then counts as having happened in the statement of that procedure that was running: the `CALL` of the inner procedure, whose line `ERL` gives.
2. **Module-level handler.** Without a local handler, the module-level handler (`ON ERROR GOTO`) of the module where the error happened runs, and the error stays where it happened. `RESUME NEXT` then continues inside the failing procedure, and `ERL` is the last line number before it in the source.
3. **Fatal error.** Without any handler, or for an error inside a handler, the error is fatal.

`ON ERROR RESUME NEXT` (`FFFEh`) goes on with the next statement at once, with `ERR` and `ERL` set.

**Running the handler.**
* **Frame.** A local handler runs in the frame of its procedure. A module-level handler runs in the frame of the module level.
* **Stack.** The stack is cut back to the start of the statement of the error: SP is the frame's base, below its locals and its GOSUB return addresses. Any temporaries of the failing statement and any frames of inner procedures are dropped.
* **Coprocessor.** It is reset (`FNINIT`).

**RESUME.** `RESUME`/`RESUME 0` goes back to the start of the statement of the error, and `RESUME NEXT` to the next statement, in its frame. `RESUME label` goes to the label in the handler's frame, leaving any procedures. All of them set `ERR` and `ERL` back to 0. "RESUME without error" is error 20.

**Statement table.** The statement of an error comes from the module's statement table (see [[Code Generation]]). The error's code address lies between the entry of its statement and the next entry. A module without a table, compiled without `/E` or `/X`, is skipped: the statement that called it is used instead.

**GOSUB.** With `/E`, `/X`, `/V` or `/W`, `GOSUB` calls `B$GOSA`. It pushes the return address on the stack, as a near `CALL` would, and counts it in the frame. `B$RETA` and `B$RELA` check that count: "RETURN without GOSUB" is error 3. `B$EXTS` (`EXIT SUB`/`FUNCTION`/`DEF`) clears it.

**Ending a handler.** `ON ERROR GOTO 0` inside a handler makes the pending error fatal at that point. Reaching the end of the module level inside a handler is "No RESUME" (error 19), while `END` there just ends the program.

**Other statements.** `ERROR n` raises n for 1–255, and "Illegal function call" otherwise. `ERDEV` is 0 and `ERDEV$` is empty for now.

## Fatal errors

As BC 7.1's runtime does: a new line, then the message, then the exit code **255**.

| Module compiled | Message |
|---|---|
| without `/E` or `/X` | `<message> in module <NAME> at address <segment>:<offset>` |
| with either switch | `<message> in line <n> of module <NAME> at address …`, with the line of the error |
| with `/E` only, line 0 | `<message> in line No line number in module <NAME> at address …` |

`/X` writes `line 0` instead. NAME is padded to 8 characters.

**The address** is that of the BASIC code. The runtime finds it on the stack: it is the first far return address into a module's code that follows a far `CALL` into the runtime. For `INT 0`, it is the address of the fault. It differs from QBX's only because the memory layout differs.

**Messages.** The runtime has QBX's message texts for every error number QBX names (2–89), kept in the code segment so that they take no room from the string space. Any other number gives "Unprintable error".

## Tests

`make rtcheck` (`tests/rt/rtcheck.sh`) builds the programs of `tests/rt/LIST` with BC16, links them with this runtime (with `LINK16.EXE` under DOS), and runs them in DOSBox. Their output must equal the `tests/cg/NAME.out` recorded with the real BC and its runtime. This includes `XMODA`/`XMODB`, whose BC-compiled module is linked with this runtime too, and `STRSPACE` (compaction, string arrays). `tests/cg/cgrun.sh -r FILE.BAS` runs any program with this runtime.

## Entry points of v0

`B$CENP` `B$CEND` `B$CENC` `B$ENRA` `B$ENSA` `B$ENFA` `B$EXSA` `B$EXFA` `B$OGTA` `B$OGSA` · `B$PSI2` `B$PCI2` `B$PEI2` `B$PSI4` `B$PCI4` `B$PEI4` `B$PSSD` `B$PCSD` `B$PESD` `B$PEOS` `B$FTAB` `B$FSPC` · `B$SASS` `B$SACT` `B$SCAT` `B$SCMP` `B$SWSD` `B$STDL` `B$SCPF` `B$FLEN` `B$LEFT` `B$RGHT` `B$FMID` `B$FCHR` `B$FASC` `B$SPAC` `B$STRS` `B$STRI` `B$INS2` `B$INS3` `B$UCAS` `B$LCAS` `B$LTRM` `B$RTRM` `B$STI2` `B$STI4` `B$FHEX` `B$FOCT` `B$LDFS` `B$ASSN` · `B$MUI4` `B$DVI4` `B$RMI4` `B$CPI4` · `B$DDIM` `B$RDIM` `B$RDMP` `B$ERAS` `B$LBND` `B$UBND` · `B$RDI2` `B$RDI4` `B$RDSD` `B$RSTA` `B$RSTB` `B$INPP` `B$LNIN` · `B$SCLS` `B$LOCT` `B$COLR` `B$BEEP` · 1.16a: `B$FCMP` `B$FIL2` `B$FILD` `B$FIS2` `B$FIST` `B$INT4/8` `B$FIX4/8` `B$SGN4/8` `B$SIN4/8` `B$COS4/8` `B$TAN4/8` `B$ATN4/8` `B$EXP4/8` `B$LOG4/8` `B$POW4/8` `B$PSR4` `B$PCR4` `B$PER4` `B$PSR8` `B$PCR8` `B$PER8` `B$PSCY` `B$PCCY` `B$PECY` `B$STR4` `B$STR8` `B$STCY` `B$FVAL` `B$RDR4` `B$RDR8` `B$RDCY` `B$RND0` `B$RND1` `B$RNZP` `B$RNZ0` `B$TIMR` `B$CPCY` `B$CYFP` `B$FPCY` `B$CYI2` `B$CYI4` `B$I2CY` `B$I4CY` `B$INTC` `B$FIXC` `B$SGCY` `__aFcyld(e)` `__aFcyst(e)` `__aFcyadd` `__aFcysub` `__aFcymul` `__aFcychs` `__aFcyabs` · 1.16c: `B$OEGA` `B$OEGP` `B$RES0` `B$RESN` `B$RESA` `B$SERR` `B$FERR` `B$FERL` `B$ERDV` `B$ERDS` `B$GOSA` `B$RETA` `B$RELA` `B$EXTS`, and the data `$AC`, `$DAC`, `b$seg`, `b$EVTFLG`, `B$mpsbps`.
