# Runtime

> **Status: v0 implemented** (step 1.14, `src/rt/`, built as `build/rt/B16RT.LIB`), being completed in step 1.16. Implemented:
> * the INTEGER, LONG and STRING subset: `PRINT`, strings and their functions, procedures and `DEF FN`, dynamic arrays, `DATA`/`READ`/`RESTORE`, `INPUT`/`LINE INPUT`, `COMMON`, `CLS`/`LOCATE`/`COLOR`/`BEEP`, fatal run-time errors;
> * SINGLE, DOUBLE and CURRENCY (1.16a): the emulator interrupts, conversions, comparisons, math functions, `PRINT`, `STR$`, `VAL`, `READ`/`INPUT`, `RND`/`RANDOMIZE`, `TIMER`.
>
> Error trapping, files and the other statements still need the QBX runtime (see [[Roadmap]]).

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
| `B$ENRA` (CX = size of the locals) | `push bp; mov bp, sp`, then below BP: `[bp-2]` the previous frame, `[bp-4]` SI, `[bp-6]` DI, `[bp-8]` CX, `[bp-0Ah]`…`[bp-12h]` zero (error and GOSUB state), then the locals, cleared |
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

A coprocessor is therefore needed. The runtime uses 387 instructions such as `FSIN`, `FCOS` and `FPTAN` on any argument. Without a coprocessor, the first floating-point instruction stops the program with "Advanced feature unavailable". A software emulator may come later. The coprocessor runs with its state after `FNINIT`: 64-bit precision, round to nearest, exceptions masked. Overflow is checked where the runtime stores a result: `EXP`, `^`, the SINGLE functions, conversions to integers and to CURRENCY. The externals `FIDRQQ`… that BC's objects name are absolute symbols of value 0, and no fixup uses them.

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

**CURRENCY arithmetic** is done on the CPU stack, as BC expects:
* `__aFcyadd` and `__aFcysub` check for signed overflow.
* `__aFcymul` multiplies exactly (128 bits), divides by 10000 and rounds **half to even** (.0003@ × .5@ = .0002; −.0003@ × 1.5@ = −.0004).
* `CCUR`, `CINT` and `CLNG` of a CURRENCY round half to even as well.
* `INT`/`FIX` of a CURRENCY are computed on the coprocessor (exact for every CURRENCY value).

**RND** is BASIC's generator:
* the seed is 24 bits, 50000h at start; each step is seed = (seed × FD43FDh + C39EC3h) mod 2^24, and the value is seed / 2^24;
* `RND(0)` repeats the last value;
* `RND(n)` with n < 0 sets seed = (bits of the SINGLE n mod 2^24) + (bits >> 24), then steps;
* `RANDOMIZE x` sets bits 8–23 of the seed to the XOR of the two high words of the DOUBLE x;
* `RANDOMIZE` without an argument asks `Random-number seed (-32768 to 32767)? `, re-asking with `? ` after a blank line, "Overflow" if the number is out of range, and "Redo from start"; the integer becomes bits 8–23 of the seed.

All of this matches QBX's values. `TIMER` comes from DOS's time (hundredths of seconds).

## Fatal errors

As BC 7.1's runtime does: a new line, then `<message> in module <NAME> at address <segment>:<offset>`, where NAME is padded to 8 characters and the address is that of the BASIC code, then exit code **255**. The address follows the runtime's frames, or is that of the fault for `INT 0`. It differs from QBX's only because the memory layout differs.

## Tests

`make rtcheck` (`tests/rt/rtcheck.sh`) builds the programs of `tests/rt/LIST` with BC16, links them with this runtime (with `LINK16.EXE` under DOS), and runs them in DOSBox. Their output must equal the `tests/cg/NAME.out` recorded with the real BC and its runtime. This includes `XMODA`/`XMODB`, whose BC-compiled module is linked with this runtime too, and `STRSPACE` (compaction, string arrays). `tests/cg/cgrun.sh -r FILE.BAS` runs any program with this runtime.

## Entry points of v0

`B$CENP` `B$CEND` `B$CENC` `B$ENRA` `B$ENSA` `B$ENFA` `B$EXSA` `B$EXFA` `B$OGTA` `B$OGSA` · `B$PSI2` `B$PCI2` `B$PEI2` `B$PSI4` `B$PCI4` `B$PEI4` `B$PSSD` `B$PCSD` `B$PESD` `B$PEOS` `B$FTAB` `B$FSPC` · `B$SASS` `B$SACT` `B$SCAT` `B$SCMP` `B$SWSD` `B$STDL` `B$SCPF` `B$FLEN` `B$LEFT` `B$RGHT` `B$FMID` `B$FCHR` `B$FASC` `B$SPAC` `B$STRS` `B$STRI` `B$INS2` `B$INS3` `B$UCAS` `B$LCAS` `B$LTRM` `B$RTRM` `B$STI2` `B$STI4` `B$FHEX` `B$FOCT` `B$LDFS` `B$ASSN` · `B$MUI4` `B$DVI4` `B$RMI4` `B$CPI4` · `B$DDIM` `B$RDIM` `B$RDMP` `B$ERAS` `B$LBND` `B$UBND` · `B$RDI2` `B$RDI4` `B$RDSD` `B$RSTA` `B$RSTB` `B$INPP` `B$LNIN` · `B$SCLS` `B$LOCT` `B$COLR` `B$BEEP` · 1.16a: `B$FCMP` `B$FIL2` `B$FILD` `B$FIS2` `B$FIST` `B$INT4/8` `B$FIX4/8` `B$SGN4/8` `B$SIN4/8` `B$COS4/8` `B$TAN4/8` `B$ATN4/8` `B$EXP4/8` `B$LOG4/8` `B$POW4/8` `B$PSR4` `B$PCR4` `B$PER4` `B$PSR8` `B$PCR8` `B$PER8` `B$PSCY` `B$PCCY` `B$PECY` `B$STR4` `B$STR8` `B$STCY` `B$FVAL` `B$RDR4` `B$RDR8` `B$RDCY` `B$RND0` `B$RND1` `B$RNZP` `B$RNZ0` `B$TIMR` `B$CPCY` `B$CYFP` `B$FPCY` `B$CYI2` `B$CYI4` `B$I2CY` `B$I4CY` `B$INTC` `B$FIXC` `B$SGCY` `__aFcyld(e)` `__aFcyst(e)` `__aFcyadd` `__aFcysub` `__aFcymul` `__aFcychs` `__aFcyabs`, and the data `$AC`, `$DAC`, `b$seg`, `b$EVTFLG`, `B$mpsbps`.
