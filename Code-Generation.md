# Code Generation

BC16 writes one OMF object module per source file. The module is laid out like the ones BC 7.1 writes with `/O` (stand-alone program). Its code calls the runtime entry points BC calls, with the same conventions. Our objects therefore link with the QBX `LINK.EXE` and the QBX runtime library (`BCL71ENR.LIB`), and with objects compiled by BC. Until our own runtime (see [[Roadmap]]) is ready, this is how generated programs are linked and run.

Everything on this page was observed in the objects BC 7.1 writes (`dmpobj`, and `ndisasm` on the code segment; see "Studying BC" below), then checked by running programs (see [[Building and Testing]]).

## Pipeline

Code is generated one statement at a time, like the rest of the compiler (one pass, line by line):

- The semantic analysis (`Sema`) passes each top-level statement to a `StmtSink`, the code generator (`CodeGen`), right after analyzing it. The locals of a procedure are freed only after `END SUB` / `END FUNCTION` has been passed on, so the generator always sees live symbols.
- The generator stops at the first error, whether it comes from the analysis or is an unsupported construct. The analysis goes on and reports its errors, but no object file is kept.
- Instructions are assembled by `CodeBuf` (`src/bc16/x86.*`) into a 1 KB buffer, which is handed to the `OmfWriter` as LEDATA and FIXUPP records.
- Only 8086 instructions are emitted, as BC does (no `PUSH imm`).
- A jump to a label that is not placed yet gets a placeholder and is recorded as pending. Placing the label patches each pending use:
  - in the buffer if the bytes are still there;
  - otherwise with a small LEDATA record that overwrites them. BC does the same: linkers apply LEDATA records in file order.
- A conditional jump forward, or backward beyond 128 bytes, is written as the opposite condition jumping over a near `JMP`.
- Variables get their offset in BC_DATA (`Symbol::addr`) when they are first used.
- String constants are written to BC_CN as they are met.

Nothing of the program is kept in memory besides the symbols, the labels and the open blocks.

## Module layout

| # | Segment | Class | Align, combine | Group | Contents |
|---|---|---|---|---|---|
| 1 | *NAME*`_CODE` | BC_CODE | para, public | | 30h-byte module header, then the code |
| 2 | BR_DATA | BLANK | para, public | DGROUP | |
| 3 | BR_SKYS | BLANK | para, public | DGROUP | |
| 4 | COMMON | BLANK | para, common | DGROUP | blank `COMMON` |
| 5 | BC_DATA | BC_DATA | word, public | DGROUP | 6 reserved bytes, then the variables (uninitialized: zero) |
| 6 | NMALLOC | BC_VARS | word, common | DGROUP | |
| 7 | ENMALLOC | BC_VARS | word, common | DGROUP | |
| 8 | BC_FT | BC_SEGS | word, public | DGROUP | |
| 9 | BC_CN | BC_SEGS | para, public | DGROUP | string constants |
| 10 | BC_DS | BC_SEGS | para, public | DGROUP | `DATA` items; `FF FF 01` when there are none |
| 11 | BC_SAB | BC_SEGS | word, public | DGROUP | |
| 12 | BC_SA | BC_SEGS | word, public | DGROUP | far pointer to the module header |

- *NAME* is the source file name without extension. The THEADR record holds the file name (`HELLO.BAS`).
- A COMENT record names the default library `bcl71enr`, the stand-alone runtime.
- The module is never a "main" module in the OMF sense: the runtime holds the program entry point. It presumably finds the BASIC modules through the far pointers that their BC_SA segments put after BC_SAB in the BC_SEGS class.
- Every module declares the externals `$AC`, `$DAC`, `b$seg`, `b$EVTFLG` and `B$mpsbps`, which pull runtime parts into the link.
- BC also writes the empty CodeView segments `$$TYPES` and `$$SYMBOLS` (classes DEBTYP, DEBSYM). BC16 does not need them.

### Module header

The first 30h bytes of the code segment. Offsets are DGROUP offsets, written with fixups (frame DGROUP, target the segment).

| Offset | Contents |
|---|---|
| 00h | `bl`; `bm` when compiled with `/E`, `/X`, `/V` or `/W` |
| 02h | module name, 8 characters, padded with spaces |
| 0Ah | 0 |
| 0Ch | offset of BC_DS + 2 |
| 0Eh | offset of BC_DATA |
| 10h | offset of BC_FT |
| 12h–17h | 0 |
| 18h | offset of COMMON |
| 1Ah | size of blank COMMON |
| 1Ch–1Fh | 0 |
| 20h | offset of BC_CN |
| 22h | size of the temporaries of the module level (in its BP frame) |
| 24h–2Bh | 0 |
| 2Ch | `FFFF` |
| 2Eh | flags: `84h`, plus `1000h` without any of `/E`, `/X`, `/V`, `/W`; `800h` for `/V` or `/W`, `400h` for `/V`; `40h` for `/E`, `20h` for `/X` (so `1084h` plain, `00C4h` with `/E`, `0C84h` with `/V`) |

The code of the module level follows at 30h. It has no prologue: the runtime sets up its frame and calls it. It ends with a far call to `B$CENP`, which does not return.

## Data

- **Variables** of the module level are in BC_DATA, in the order they are first used, word-aligned. Sizes: INTEGER 2, LONG 4, SINGLE 4, DOUBLE 8, CURRENCY 8, STRING 4 (a descriptor), records their size.
- **A record element** `V.A.X` is addressed as the variable's offset plus the element's offset.
- **A string** is a 4-byte descriptor: its length, then the near offset of its characters (in DGROUP). A zero descriptor is the empty string.
- **A string constant** in BC_CN is its descriptor followed by its characters, padded to an even size. The descriptor's offset word gets a fixup.
- **Hidden variables** go to BC_DATA as well (BC keeps some in a frame of the module level, see header offset 22h; BC16 does not need it): the limit and step of a `FOR` loop unless they are constant, the value of a `SELECT CASE`, and arguments that must be copied (see [Procedures](#procedures)). Inside a (non-`STATIC`) `SUB` or `FUNCTION` they go to its frame instead, so recursion works.
- **Locals of a procedure** are in its stack frame (below), unless the procedure is `STATIC` or the variable was declared with `STATIC`: those are in BC_DATA, like module-level variables.

## Calling convention

Calls to the runtime are far calls (`9A` with a POINTER fixup to the external), with BC's conventions:

- Arguments are pushed **left to right**, and the callee removes them (`RETF n`).
- A **string** is passed as the near address of its descriptor.
- **Results:** integers in AX, longs in DX:AX.
- **String functions** return in AX the address of a temporary descriptor. The runtime frees a temporary when it consumes one: assignment, concatenation, comparison, `PRINT`, any string argument. The generated code therefore never frees strings itself.
- A **long** argument is pushed high word first, so the low word is at the lower address.
- **SINGLE** values are pushed as 2 words and DOUBLE / CURRENCY values as 4 words, high word first.
- A few routines take **arguments in registers**: `B$OGTA` / `B$OGSA` take the selector in BX; `B$SWSD` takes the two descriptor addresses in DI and SI.

### Runtime entry points used

| Use | Entry point |
|---|---|
| `PRINT` item | `B$P`*xyy*. *x*: `S` if followed by `;`, `C` if followed by `,`, `E` at the end of the statement (new line). *yy*: `I2` integer, `I4` long, `R4` single, `R8` double, `CY` currency, `SD` string |
| `PRINT` alone, `PRINT ;` | `B$PESD` / `B$PSSD` with the empty string |
| `TAB(n)`, `SPC(n)` in `PRINT` | `B$FTAB(n)` / `B$FSPC(n)`, then the empty string printed with the following separator. As the last item, `TAB`/`SPC` acts as if followed by `;`: no new line, no empty string |
| `LPRINT` | `B$LPRT` first, then the `PRINT` calls; a statement that ends without a new line (final `;`, `,`, `TAB` or `SPC`) then calls `B$PEOS` |
| `a$ = b$` | `B$SASS(source, destination)` |
| `a$ = x$ + y$`, neither operand needing a temporary (a constant, a variable, a constant element of a static array, in parentheses or not) | `B$SACT(a, x, y)`, as BC does; otherwise `B$SCAT` then `B$SASS` |
| `a$ + b$` | `B$SCAT(a, b)` → temporary |
| `a$` compared with `b$` | `B$SCMP(a, b)` sets the flags as an unsigned compare (`JB`, `JA`…) |
| `LEN(a$)` | first word of the descriptor for a variable; `B$FLEN(s)` otherwise |
| `LEFT$`, `RIGHT$`, `MID$` | `B$LEFT(s, n)`, `B$RGHT(s, n)`, `B$FMID(s, start, length)` (length 7FFFh when omitted) |
| `CHR$`, `ASC`, `SPACE$` | `B$FCHR(n)`, `B$FASC(s)`, `B$SPAC(n)` |
| `STR$` | `B$STI2(n)` integer, `B$STI4(n)` long |
| `HEX$`, `OCT$` | `B$FHEX(n)`, `B$FOCT(n)` with a long argument (an integer is zero-extended: `HEX$(-1)` = `FFFF`) |
| `INSTR` | `B$INS2(s, t)`, `B$INS3(start, s, t)` |
| `UCASE$`, `LCASE$`, `LTRIM$`, `RTRIM$` | `B$UCAS`, `B$LCAS`, `B$LTRM`, `B$RTRM` |
| `STRING$` | `B$STRS(n, s)`, `B$STRI(n, code)` |
| `INKEY$` | `B$INKY` |
| long `*` | `B$MUI4(a, b)` |
| long `\`, `MOD` | `B$DVI4(b, a)`, `B$RMI4(b, a)`: **the divisor is pushed first** |
| long comparison | `B$CPI4(a, b)` sets the flags as a signed compare |
| `END`, `SYSTEM` | `B$CEND`; `END n` is `B$CENC(n)` |
| end of the module level | `B$CENP` |
| `STOP`, `BEEP` | `B$STOP`, `B$BEEP` |
| `CLS [n]` | `B$SCLS(n)`, −1 when omitted |
| `LOCATE`, `COLOR` | `B$LOCT`, `B$COLR`. For each argument: one word 0 if it is omitted, else 1 then its value. The number of words pushed comes last |
| `SWAP a$, b$` | `B$SWSD`, with DI = a, SI = b |
| `ON n GOTO`, `ON n GOSUB` | `B$OGTA`, `B$OGSA` with BX = n, followed in the code by a table: the number of labels (a byte), then their offsets (words). When n is out of range, execution goes on after the table |
| `DIM`, `REDIM`, `REDIM PRESERVE` of a dynamic array | `B$DDIM`, `B$RDIM`, `B$RDMP` (see [Arrays](#arrays)) |
| `ERASE a` | `B$ERAS(descriptor)` |
| `LBOUND`, `UBOUND` | `B$LBND(descriptor, dimension)`, `B$UBND(...)`; constants for a static array |
| `READ v` | `B$RDI2`, `B$RDI4`, `B$RDR4`, `B$RDR8`, `B$RDCY` (far address of v), `B$RDSD(far address, 0)` for a string |
| `RESTORE`, `RESTORE label` | `B$RSTA`, `B$RSTB(code offset of the label)` |
| `INPUT` | `B$INPP(prompt, far address of a table)`, then `B$RDxx` for each variable, then `B$PEOS` (see [DATA, READ and INPUT](#data-read-and-input)) |
| `LINE INPUT` | `B$LNIN(prompt, far address of v$, 0, flags)`: flags 1, + 2 for `LINE INPUT ;` |

## Procedures

As observed in BC 7.1 /O output.

### SUB and FUNCTION

Each procedure is a public far routine, named in upper case (`FUNCTION Fact&` is `FACT`). The module-level code jumps over its body:

```
        jmp   after
NAME:   mov   cx, frame          ; bytes of locals
        call  far B$ENRA         ; B$ENSA for a STATIC procedure
        ...body...
exit:   lea   ax, [bp-n]         ; for each local string:
        push  ax
        call  far B$STDL         ;   free it
        mov   ax, [result]       ; FUNCTION: the result (DX:AX for a long;
                                 ;   a string: push its address, B$SCPF)
        call  far B$EXSA         ; keeps AX and DX
        retf  params             ; bytes of parameters
after:
```

- `B$ENRA` sets up BP and a frame of CX bytes, **cleared**; the first 12h bytes below BP are its own (the previous frame, the caller's SI and DI, which `B$EXSA` restores, CX, and error/GOSUB state: see [[Runtime]]). Locals are at `[bp-(12h+size)]` downward, in the order of first use. The result of a `FUNCTION` is its first local. Since the frame size is known only at `END SUB`, the `mov cx` immediate is patched then.
- **Parameters:** the last one is at `[bp+6]`. A parameter is the near address of the variable passed: it is used through `mov si,[bp+n]` then `[si]` (`[si+offset]` for a record element). A `BYVAL` parameter is the value itself (2 bytes, 4 for a long).
- **Assigning to the function's name** inside it stores into the result local. A string result is returned through `B$SCPF`, which moves its characters to a temporary: the result local is not freed with `B$STDL`.
- `EXIT SUB` / `EXIT FUNCTION` jump to the exit, so local strings are always freed. `STATIC` procedures have no frame locals and free nothing.

### Calls

Arguments are pushed left to right, then `call far NAME` (an EXTDEF, even for a procedure of the same module: LINK resolves it to the PUBDEF):

| Argument | Pushed |
|---|---|
| a variable of the parameter's type (or a record variable) | its address: `mov ax, offset v`, `lea ax,[bp-n]` for a local, or the parameter's own pointer `[bp+n]` |
| `BYVAL` parameter | the value (a long: high word first) |
| `SEG` parameter | DS, then the address |
| anything else: an expression, a constant, a variable of another type, a variable in parentheses `(v)` | the address of a hidden variable the value is copied into. A string copy (`B$SASS`) is freed with `B$STDL` after the call, AX/DX being saved around it |

- An undeclared `CALL` (no `DECLARE`, no procedure defined before) passes every argument by address with its own type.
- `DECLARE ... CDECL`: the name is `_name` in lower case, arguments are pushed **right to left** and the caller removes them (`add sp, n`).
- `DECLARE ... ALIAS "name"`: that exact external name.
- A `FUNCTION` returns in AX (integer, string temporary) or DX:AX (long).
- **`SEG` in a definition** (`SUB S (SEG X AS INTEGER)`) is ignored by BC 7.1: the procedure reads a near pointer and its `RETF` counts 2 bytes for it. A caller that declared the parameter `SEG` still pushes DS and the address, so only the last parameter is read right, and only for data in DGROUP. BASIC-16 reproduces this exactly (BC's own behaviour, also seen with BC alone).
- **`CALLS name(args)`** is `CALL` with every argument passed by far address (DS, then the address of the variable or of a hidden copy). A non-string element of a dynamic array (with `CALLS` or for a `SEG` parameter) is passed by its real far address, as BC does, with no copy. `CALLS` to a procedure whose parameter is not `SEG` (also `BYVAL`) gives `Parameter type mismatch`.

### DEF FN

A `DEF FN` is a **near** routine that returns far, entered with `call far B$ENFA` and left with `call far B$EXFA` (which returns to the caller). Its parameters and its result are static hidden variables in BC_DATA: the caller assigns the arguments to the parameters (`B$SASS` for a string), then `push cs` / `call near FNx`. The result is in AX / DX:AX, or a string temporary (`B$SCPF` of the result variable). `STATIC` names inside a `DEF FN` are local to it, in BC_DATA.

BC 7.1 itself fails with *Internal error near 851C* on `DEF FNSq (Q) = Q * Q` under `DEFINT` (an integer `DEF FN` multiplying its parameter by itself); BC16 accepts it.

### Code patterns

- **Integer arithmetic** is inline: `ADD`/`SUB`/`AND`/`OR`/`XOR`, `IMUL`, `CWD` + `IDIV` for `\` and `MOD`, `NEG`, `NOT`. No overflow checks, as BC without `/D`.
- **Long `+`, `-` and logical operators** are inline on DX:AX.
- **Conversions:** INTEGER to LONG is `CWD`; LONG to INTEGER keeps AX.
- **A relational operator used as a value** gives −1 or 0: `MOV AX,0` (which keeps the flags), a short jump on the opposite condition, then `DEC AX`.
- **In `IF`, `WHILE`, `DO` and `LOOP` conditions**, relational operators jump directly. Any other value is tested against zero, and `AND`/`OR` stay bitwise as in BASIC.
- **Constants** are folded by the analysis and used as immediates.
- **`FOR`** follows BC's layout:
  - start: `AX = start; JMP test`;
  - `top:` the body;
  - at `NEXT`: `AX = v + step`, then `test: v = AX; CMP AX, limit; JLE top` (`JGE` when the step is negative);
  - when the step is a variable, its sign is tested at run time;
  - long loops compare with `B$CPI4`.
- **`SELECT CASE`** copies the value to a hidden variable. Each `CASE` compares it with its items (`x`, `x TO y`, `IS op x`) and jumps to its body or on to the next `CASE`.
- **`GOSUB`** is a near `CALL` and `RETURN` a near `RET`.
- **`RETURN label`** drops the return address (`POP AX`) and jumps.

## Arrays

As observed in BC 7.1 /O output. Elements are in **column-major** order (the first subscript varies fastest), with no bounds check (BC without `/D`).

- **A static array** (constant bounds, `$STATIC`, module level or `STATIC` procedure, or used without `DIM`: bounds `OPTION BASE` to 10) is in BC_DATA, or in COMMON. Its elements are addressed inline: `[A + offset]` for constant subscripts, else `[bx + A - lower bounds * size]` with BX = linear index × size. It gets a **descriptor in BC_CN** only when the runtime needs one (`ERASE`, passed as `A()`); the code then also stores DS into its segment word (`mov bx, offset desc; mov [bx+2], ds`).
- **A dynamic array** (`$DYNAMIC`, variable bounds, `REDIM`, local to a non-`STATIC` procedure, declared in `COMMON` before its `DIM`) has a descriptor in BC_DATA (in the frame for a local, in COMMON for a COMMON array) that the runtime fills: `B$DDIM` at `DIM`, `B$RDIM` at `REDIM`, `B$RDMP` at `REDIM PRESERVE`. Arguments: for each dimension its lower then its upper bound, the element size, then a word with the number of dimensions in the low byte and `01h` (far, numeric and records) or `80h` (string) in the high byte, then the address of the descriptor.
- **Numeric dynamic arrays are far**: BX = linear index × size, then `mov si, offset desc; add bx, [si+0Ah]; mov es, [si+2]` and the element is `es:[bx]`. String arrays are near (DGROUP): no ES.
- A multi-dimension index is computed as `s1 + n1 × (s2 + n2 × ...)`, with the counts read from the descriptor for a dynamic array.
- Local dynamic arrays are freed with `B$ERAS` when the procedure exits.
- An **array parameter** is the address of the caller's descriptor; `A()` passes it. Its elements are accessed as for a far dynamic array. An array parameter may be dimensioned again by `DIM` or `REDIM`.
- **An element passed by reference**: a static array element is passed by its address. An element of a dynamic array (which may move during the call) is copied to a hidden variable whose address is passed, and copied back after the call (BC saves the element's offset and reads the descriptor again).

### Array descriptor

The QBX layout, used by the runtime and by code compiled by BC:

| Offset | Contents |
|---|---|
| 00h | far pointer to the data (offset, segment) |
| 04h, 06h | 0 (in a static descriptor) |
| 08h | byte: number of dimensions |
| 09h | byte: flags: `01h` far, `40h` static, `80h` string array |
| 0Ah | offset of element (0, 0, …): data offset − (lower bounds as a linear index) × element size, modulo 64 KB |
| 0Ch | element size |
| 0Eh | for each dimension, **from the last one to the first**: element count (word), lower bound (word) |

Its size is 14 + 4 × dimensions bytes. In COMMON, an array whose dimensions are not known yet (`COMMON A()`) gets a 46-byte descriptor (8 dimensions).

## DATA, READ and INPUT

- **`DATA`**: each statement emits a `NOP` in the code. BC_DS gets, for each one, the code offset of that `NOP` (a word), the text of the statement after `DATA` as written in the source, and a 0 byte. The list ends with `FF FF 01`; the module header points to BC_DS + 2. `RESTORE label` passes the code offset of the label: reading goes on from the first `DATA` at or after it.
- **`READ` / `INPUT` targets** are passed as far addresses: `push ds; push bx` (`push es; push bx` for an element of a far array).
- **`INPUT [;] ["prompt" {;|,}] vars`**: `B$INPP` receives the prompt (the empty string if none) and the far address of a table that follows in the code, after a short jump. BC computes its address with `call $+3; pop ax; add ax, 0Dh; push cs; push ax`. The table is: number of variables + 1 (byte), 0, flags (`1`: comma after the prompt, no `? `; `2`: `INPUT ;`, no new line), then one type code per variable: INTEGER `02h`, LONG `14h`, STRING `03h`, SINGLE `04h`, DOUBLE `08h`, CURRENCY `18h`. `B$INPP` reads and checks the whole line (and asks again on a bad one); each variable is then assigned with the `B$RDxx` routines of `READ`, and `B$PEOS` ends the statement.

## COMMON

- **Blank COMMON** is the COMMON segment (class BLANK, combine COMMON). Its size is also stored at offset 1Ah of the module header.
- **`COMMON /name/`** is a segment named *NAME* (upper case), class BC_VARS, word-aligned, combine COMMON, added to DGROUP by a second GRPDEF record. BC writes its LNAMES, SEGDEF and GRPDEF records in the middle of the module, when it meets the statement.
- Variables follow each other in declaration order, word-aligned; a string takes its 4-byte descriptor. A static array already dimensioned has its data placed there; any other array is dynamic and its descriptor is placed there (see above).
- `tests/cg/XMODA.BAS` and `XMODB.BAS` link BC16 and BC modules that share COMMON and pass arrays to each other.

## Floating point and currency

As observed in BC 7.1 /O output, with the default emulator library (`BCL71ENR.LIB`).

- **8087 instructions as emulator interrupts.** BC writes `INT 34h` to `INT 3Bh` in place of the ESC opcodes D8h to DFh (followed by the usual ModR/M byte), `INT 3Ch` for an ESC with an `ES:` override (the opcode byte follows: `CD 3C DD 07` is `fld qword es:[bx]`), and `INT 3Dh` for `FWAIT`. The runtime handles these interrupts. There are no fixups on them: the module only declares the external `FIDRQQ`, which pulls the emulator into the link.
- **SINGLE and DOUBLE values are in ST0.** The left operand is loaded (`FLD`, `FILD` for an INTEGER or LONG variable). A constant or variable right operand is used from memory (`FADD dword [x]`, `FIMUL word [i]`…), anything else is computed and then combined with `FADDP`/`FSUBP`/`FMULP`/`FDIVP st(1)`. When only the left operand is simple, the right one is computed first and the left one applied from memory with `FSUBR`/`FDIVR`, so long chains fit in the 8 registers. Constants go to BC_CN as 4- or 8-byte values. An `FWAIT` follows each store to memory and precedes runtime calls.
- **Stores:** `FSTP` to a SINGLE or DOUBLE variable, `FISTP` (rounded to even) to an INTEGER or LONG one. A constant is stored with `mov word` immediates.
- **CURRENCY** (a 64-bit integer, 10000 times the value) is computed **on the CPU stack** by runtime helpers: `__aFcyld` pushes the 8 bytes at DS:BX (`__aFcylde`: ES:BX), `__aFcyst` pops them into DS:BX (`__aFcyste`), `__aFcyadd`, `__aFcysub`, `__aFcymul`, `__aFcychs`, `__aFcyabs` combine the top values. `B$CYFP` turns ST0 into a CURRENCY on the stack, `B$FPCY` the reverse. `/` and `^` work on DOUBLEs.
- **Comparisons:** `B$FCMP` compares ST0 (the left operand, loaded last) with ST1, pops both and sets the flags of an unsigned comparison (`JB`, `JA`…). `B$CPCY` compares two CURRENCY values on the stack, with signed flags.
- **Conversions:** `B$FIL2` (AX to ST0), `B$FILD` (DX:AX), `B$FIS2` (ST0 to AX, rounded), `B$FIST` (to DX:AX); `B$CYI2`, `B$CYI4` (AX, DX:AX to CURRENCY), `B$I2CY`, `B$I4CY` (the reverse).
- **Functions:** `ABS` is `FABS`, `SQR` is `FSQRT`. `SIN`, `COS`, `TAN`, `ATN`, `EXP`, `LOG`, `SGN`, `INT`, `FIX` and `^` call `B$xxx4` or `B$xxx8` on ST0 (`B$POW4`: ST0 = base, ST1 = exponent); CURRENCY ones are `B$SGCY`, `B$INTC`, `B$FIXC`. `SGN` keeps the type of its argument, as in BC (`SGN(x#) / 3` is a DOUBLE). `RND` (`B$RND0`, `B$RND1(single)`), `TIMER` (`B$TIMR`) and `VAL` (`B$FVAL(string)`, a DOUBLE) return the address of their result in AX. `STR$` is `B$STR4`, `B$STR8`, `B$STCY`, and `RANDOMIZE x` is `B$RNZP(x as a DOUBLE)` (`B$RNZ0` asks for the seed).
- **PRINT** pushes the value (2 or 4 words, high word first) and calls `B$PxR4`, `B$PxR8` or `B$PxCY`; `READ` and `INPUT` use `B$RDR4`, `B$RDR8`, `B$RDCY`.
- **Arguments:** by reference as usual. `BYVAL` pushes the 4 or 8 bytes of the value (`sub sp, n; mov bx, sp; fstp [bx]` for an expression).
- **A SINGLE, DOUBLE or CURRENCY FUNCTION** receives the address of its result as a hidden last argument (at `[bp+6]`, the parameters start at `[bp+8]`). Assigning to the function's name writes there, and the function returns that address in AX. A DEF FN returns a SINGLE or DOUBLE in ST0, and a CURRENCY one in its static result variable.
- **Calls are made before the expression that uses them.** BC calls every FUNCTION and DEF FN of an expression first, and keeps their results in hidden variables. The FPU stack is therefore empty during a call, and BASIC-16 does the same.
- **`FOR` with a SINGLE, DOUBLE or CURRENCY variable** follows the integer layout. The start value stays in ST0 (or on the CPU stack) until the test, which stores it. A non-constant step is tested against 0 at run time.

## Files

As observed in BC 7.1 output. A file number is an integer argument (`#` changes nothing); a record number or position is a LONG.

| Statement | Code |
|---|---|
| `OPEN f$ [FOR mode] [ACCESS a] [lock] AS n [LEN = r]` | `B$OPEN(f$, n, r or FFFFh, mode word)`. Mode word: the low byte is the mode (`INPUT` 1, `OUTPUT` 2, `RANDOM` 4 — also when `FOR` is omitted —, `APPEND` 8, `BINARY` 20h), bits 8–11 the access (`READ` 1, `WRITE` 2, `READ WRITE` 3), bits 12–15 the lock (`LOCK READ WRITE` 1, `LOCK WRITE` 2, `LOCK READ` 3, `SHARED` 4): the DOS sharing modes |
| `OPEN m$, n, f$ [, r]` | `B$OOPN(m$, n, f$, r or FFFFh)` |
| `CLOSE [n1, n2…]` | `B$CLOS(n1, n2…, count)`; `CLOSE` alone is `B$CLOS(0)` |
| `RESET` | `B$REST` |
| `PRINT #n, …`, `WRITE #n, …` | `B$CHOU(n)`, then the `PRINT` / `WRITE` calls. A statement that ends without a new line then calls `B$PEOS` |
| `WRITE items` | `B$WRIT`, then each item with `B$PSxx` and the last one with `B$PExx` (the runtime adds the commas and the quotes); `WRITE` alone is `B$PESD("")` |
| `INPUT #n, v…` | `B$DSKI(n)`, then `B$RDxx` for each variable (as `READ`), then `B$PEOS` |
| `LINE INPUT #n, v$` | `B$DSKI(n)`, then `B$LNIN("", far address of v$, 0, 1)` |
| `GET` / `PUT [#]n [, [r] [, v]]` | `B$GET1(n)`, `B$GET2(n, r)`, `B$GET3(n, far v, size)`, `B$GET4(n, r, far v, size)` (`B$PUTx` the same); the size of a variable-length string is 0: `BINARY` files read or write its current length |
| `SEEK [#]n, p` | `B$SSEK(n, p)` |
| `LOCK` / `UNLOCK [#]n [, [a] [TO b]]` | `B$LOCK(n, a, b, flags)`: flags 1 for `UNLOCK`, + 2 if records are given (`n, r` is `r TO r`; `n, TO b` is `1 TO b`); without records a and b are 0 |
| `WIDTH [c] [, r]`, `WIDTH #n, w`, `WIDTH d$, w`, `WIDTH LPRINT w` | `B$WIDT(c, r)` (FFFFh when omitted), `B$FWID(n, w)`, `B$DWID(d$, w)`, `B$LWID(w)` |
| `IOCTL #n, s$`, `BSAVE f$, o, l`, `BLOAD f$ [, o]` | `B$SICT(n, s$)`, `B$BSAV(f$, o, l)`, `B$BLOD(f$, o or 0, 1 if o is given)` |
| `KILL`, `MKDIR`, `RMDIR`, `CHDIR`, `CHDRIVE`, `FILES [s$]` | `B$KILL`, `B$MDIR`, `B$RDIR`, `B$CDIR`, `B$CHDR`, `B$FILS` (the empty string when omitted) |
| `NAME a$ AS b$` | `B$NAME(a$, b$)` |

| Function | Code |
|---|---|
| `EOF(n)`, `LPOS(n)`, `FREEFILE` | `B$FEOF(n)`, `B$LPOS(n)`, `B$FREF` (AX) |
| `LOF(n)`, `LOC(n)`, `SEEK(n)`, `FILEATTR(n, a)` | `B$FLOF`, `B$FLOC`, `B$FSEK`, `B$FATR(n, a)` (DX:AX) |
| `INPUT$(c [, [#]n])` | `B$FINP(c, n)`, n = 7FFFh for the keyboard |
| `DIR$ [(s$)]`, `CURDIR$ [(d$)]`, `IOCTL$(n)` | `B$FDR0` / `B$FDR1(s$)`, `B$FCD0` / `B$FCD1(d$)`, `B$FICT(n)` |

## Fixed-length strings

A `STRING * n` variable is its n bytes (an even number of bytes for a variable, as BC places it; packed in arrays and records), zero-filled at the start. As observed in BC 7.1 output:

| Use | Code |
|---|---|
| as a value (`PRINT`, operands, functions) | `B$LDFS(far address, n)` returns a temporary string |
| `f = x`, `v$ = f` | `B$ASSN(far source, length, far target, length)`; a variable-length string is given as DS:its descriptor and length 0 |
| a whole record `r = q`, `LSET r = q` | `B$ASSN(far q, size, far r, size)` |
| argument (any parameter type, `AS ANY`, undeclared `CALL`) | copied to a temporary string with `B$ASSN`, its address is passed; after the call it is copied back with `B$ASSN` and freed with `B$STDL`. The address of an element is kept for the copy back (relative to the data of a dynamic array) |
| `INPUT`, `READ`, `INPUT #` | `B$RDSD(far address, n)`; type code 3 in the `INPUT` table |
| `LINE INPUT` | `B$LNIN(prompt, far address, n, flags)` |
| `GET`/`PUT` | the length is n |
| `SWAP` | `B$SWPN(far a, length a, far b, length b)` (0 for a variable-length string) |
| `LEN(f)` | the constant n |

A dynamic array of fixed-length strings is far, like a numeric one (`B$DDIM` flags 01h); a static one has the static descriptor flags 40h.

## Strings of bytes, MID$, LSET, PRINT USING

| Use | Code |
|---|---|
| `MKI$`, `MKL$`, `MKS$`, `MKD$`, `MKC$`, `MKSMBF$`, `MKDMBF$` | `B$FMKI(n)`, `B$FMKL`, `B$FMKS`, `B$FMKD`, `B$FMKC`, `B$FMSF`, `B$FMDF` with the value pushed (2, 4 or 8 bytes, high word first) |
| `CVI`, `CVL` | `B$FCVI(s$)` (AX), `B$FCVL(s$)` (DX:AX) |
| `CVS`, `CVD`, `CVC`, `CVSMBF`, `CVDMBF` | `B$FCVS`, `B$FCVD`, `B$FCVC`, `B$MCVS`, `B$MCVD`: AX = address of the result, loaded from there |
| `MID$(v, s [, n]) = x$` | `B$SMID(far v, length or 0, x$, n or 7FFFh, s)` |
| `LSET v = x$`, `RSET v = x$` | `B$LSET(x$, far v, length or 0)`, `B$RSET(...)` |
| `FIELD #n, w AS v$, …` | `B$FLDP(n)`, then `B$FIEL(w, descriptor of v$)` for each field |
| `PRINT [#n,] USING f$; items` | `B$USNG(f$)` after `B$CHOU` / `B$LPRT`, then the items, each followed by `;` (`B$PSxx`, also after a `,`), the last one by `B$PExx`; after a final separator, `B$PEOS` (also on the screen) |

## System

| Use | Code |
|---|---|
| `DATE$`, `TIME$`, `COMMAND$`, `CSRLIN` | `B$FDAT`, `B$FTIM`, `B$FCMD`, `B$CSRL` |
| `DATE$ = d$`, `TIME$ = t$`, `ERR = n` | `B$SDAT(d$)`, `B$STIM(t$)`, `B$ERRS(n)` |
| `POS(n)`, `ENVIRON$(s$)`, `ENVIRON$(n)`, `ENVIRON s$` | `B$FPOS(n)`, `B$FEVS(s$)`, `B$FEVI(n)`, `B$SENV(s$)` |
| `FRE(s$)`, `FRE(n)`, `SETMEM(n)`, `STACK` | `B$FRSD(s$)`, `B$FRI2(n)`, `B$SETM(long)`, `B$FSTK` (DX:AX) |
| `STACK n`, `CLEAR [, [, s]]` | `B$SSTK(long n, 1)`, `B$SCLR(s or 0, 1 if s is given)` |
| `DEF SEG = s`, `DEF SEG` | `B$DSEG(s)`, `B$DSG0` |
| `PEEK(a)`, `POKE a, v` | inline: `mov es, b$seg` (an external variable of the runtime) and a byte access at `es:[a]` |
| `INP(p)`, `OUT p, v`, `WAIT p, a [, x]` | inline `in al, dx` / `out dx, al`; `WAIT` loops on `in al, dx / xor al, bl / and al, cl / jz` |
| `VARPTR(v)`, `VARSEG(v)` | the offset of v, DS (or ES for an element of a dynamic far array) |
| `VARPTR$(v)` | `B$VARP(offset, type code)` |
| `SADD(s$)`, `SSEG(s$)`, `SSEGADD(s$)` | `B$SADD(s$)` (AX offset, DX segment), `B$SSEG(s$)` |
| `CHAIN f$`, `RUN`, `RUN f$`, `RUN line` | `B$SCHN(f$)`, `B$RUN1`, `B$SRUN(f$)`, `call B$RUNL` then `jmp line` |
| `SHELL [s$]`, `SLEEP [n]` | `B$SSHL(s$ or "")`, `B$SLEP(long n or 0)` |
| `TRON`, `TROFF` | nothing: BC warns `Statement Ignored` |

## Graphics and sound

As observed in BC 7.1 output. A point is set first: `B$N1I2(x, y)` for the first point, `B$N2I2` for the second one (`LINE`, `GET`), `B$S1I2`/`B$S2I2` with `STEP`; with two INTEGER coordinates, else `...R4` with two SINGLEs. A color, style or border is a word, FFFFh when omitted (the low word of a LONG).

| Use | Code |
|---|---|
| `SCREEN a, b, c, d` | `B$CSCN` with, for each argument, 1 and the value, or 0 when it is omitted, then the number of words (like `COLOR`, `LOCATE`). A literal mode also declares an external that makes LINK take the screen driver: `B$CGAUSED` (1, 2), `B$HRCUSED` (3), `B$EGAUSED` (7–10), `B$VGAUSED` (11, 12), `B$GRPUSED` (any other mode or an expression: every driver); none for mode 0 |
| `PSET p`, `PRESET p`, `PSET p, c` | point, then `B$PSET`, `B$PRST`, `B$PSTC(c)` |
| `LINE [p1]-p2, c, B/BF, style` | points, then `B$LINE(c, style, 0 / 1 = B / 2 = BF)` |
| `CIRCLE p, r, c, start, end, aspect` | point, `B$CSTT(start)`, `B$CSTO(end)`, `B$CASP(aspect)` for those given (SINGLEs), then `B$CIRC(r as SINGLE, c)` |
| `PAINT p, c, border` / `PAINT p, tile$, border, bg$` | `B$PAIN(c, border)` / `B$PNTC(tile$, border, bg$ or FFFFh)` |
| `VIEW`, `VIEW [SCREEN] (x1, y1)-(x2, y2), c, border` | `B$VEW0`; `B$VIEW(x1, y1, x2, y2, c, border, FFFFh for SCREEN else 0)` (INTEGERs) |
| `VIEW PRINT [a TO b]` | `B$VWPT(a, b)` (FFFFh, FFFFh without them) |
| `WINDOW`, `WINDOW [SCREEN] (x1, y1)-(x2, y2)` | `B$WIN0`; `B$WIND(x1, y1, x2, y2 as SINGLEs, FFFFh or 0)` |
| `PALETTE`, `PALETTE a, c`, `PALETTE USING arr` | `B$PAL0`; `B$PAL2(a, c as LONG)`; `B$PALU(far address, descriptor)` |
| `GET p1-p2, arr`, `PUT p, arr, action` | points, then `B$GGET(far address, descriptor)`, `B$GPUT(far address, descriptor, action)`: action 0 `OR`, 1 `AND`, 2 `PRESET`, 3 `PSET`, 4 `XOR` (the default). The far address is the data of the whole array or the element; the descriptor's near address follows |
| `DRAW s$`, `PCOPY a, b` | `B$DRAW(s$)`, `B$PCPY(a, b)` |
| `POINT(x, y)`, `POINT(n)`, `PMAP(x, n)` | `B$PNI2` / `B$PNR4` (AX, an INTEGER); `B$PNT1(n)`, `B$PMAP(x as SINGLE, n)`: AX = address of a SINGLE |
| `SCREEN(r, c [, z])` | `B$FSCN(r, c, z or 0)` |
| `SOUND f, d`, `PLAY s$`, `PLAY(n)` | `B$SOND(f, d as SINGLE)`, `B$SPLY(s$)`, `B$FPLY(n)` |
| `STICK(n)`, `STRIG(n)`, `PEN(n)` | `B$STIK(n)`, `B$FSTG(n)`, `B$FPEN(n)` |

## Event trapping

`ON event GOSUB` needs `/V` or `/W`. Both put an **event check routine** right after the module header:

```
        jmp  over
check:  cmp  word [b$EVTFLG], 0
        jnz  event
        ret
event:  pop  ax              ; the near return address becomes a far one
        push cs
        push ax
        jmp  far B$EVK1      ; runs the handlers, returns after the call
over:
```

and call it (near) where events may be handled:

- **`/W`**: after each line number or label definition, except at the very start of the program.
- **`/V`**: after each executable statement, emitted at the start of the next one (so not after the last one): also after `DO`, `CASE`, `END IF`, `ELSE`, the condition of a single-line `IF` and its `THEN` part. Not after `END`, `RETURN`, `GOTO`, `ON ... GOTO`, `RESUME`, `EXIT`, the end of a procedure, declarations. A `GOTO` calls it right before its jump.
- **`EVENT OFF`** and **`EVENT ON`** generate no code: they stop and restart the calls. A check due in `EVENT OFF` is made after `EVENT ON`.

With `/V` or `/W`, `GOSUB` and `RETURN` go through the runtime (`B$GOSA`, `B$RETA`), as with `/E`, since the runtime calls the handlers.

| Use | Code |
|---|---|
| `ON KEY(n)`, `TIMER(n)`, `COM(n)`, `PEN`, `PLAY(n)`, `STRIG(n)`, `UEVENT GOSUB label` | `B$ONKA`, `B$ONTA` (n is a LONG), `B$ONCA`, `B$ONPA`, `B$ONLA`, `B$ONSA`, `B$ONUE` with `[n,] far label` (`push cs`; FFFFh for `GOSUB 0`) |
| `KEY(n)`, `TIMER`, `COM(n)`, `PEN`, `PLAY`, `STRIG(n)`, `UEVENT` + `ON`/`OFF`/`STOP` | `B$ETK0`/`1`/`2`, `B$ETT…`, `B$ETC…`, `B$EPE…`, `B$ETL…`, `B$ETS…`, `B$EUE…` with `[n]` |
| `KEY ON`, `KEY OFF`, `KEY LIST`, `KEY n, s$` | `B$KFUN(1 / 0 / 2)`, `B$KMAP(n, s$)` |
| `STRIG ON`, `STRIG OFF` | nothing (the old form) |

## ISAM

As observed in BC 7.1 output. The ISAM calls take file numbers as INTEGERs, strings as descriptors and records as a far address followed by the record size.

`OPEN db$ FOR ISAM type table$ AS n` is `B$IOPN(db$, table$, n, 0, far address of a TYPE description)`. The runtime does not read the 0. BC writes the description in BC_CN, once per `OPEN`, so two `OPEN`s of the same TYPE write two descriptions. Its layout:

- a word: the number of elements;
- for each element:
  - a code byte: 3 INTEGER, 4 LONG, 5 DOUBLE, 7 CURRENCY, 0Ch `STRING * n`, 0Dh nested TYPE; the last two are 8 and 9 when the element is longer than 255 bytes;
  - for a `STRING * n` or a nested TYPE, a word: `n`, or the size of the TYPE;
  - the element name, in upper case, ended by a NUL;
- a pad byte, if needed, to make the size even.

The elements of a nested TYPE are not described. BC places all the descriptions at the start of BC_CN, before the string constants of earlier statements. BASIC-16 writes each one when it compiles its `OPEN`. The bytes are the same.

| Use | Code |
|---|---|
| `INSERT n, r`, `UPDATE n, r`, `RETRIEVE n, r` | `B$SINS`, `B$SUPD`, `B$SRET` (n, far address of r, size of r) |
| `DELETE n` | `B$SDEL(n)` |
| `MOVEFIRST`, `MOVELAST`, `MOVENEXT`, `MOVEPREVIOUS n` | `B$SMOV(n, 0 / 4 / 8 / 0Ch)` |
| `SEEKEQ`, `SEEKGE`, `SEEKGT n, key, ...` | `B$ISEK(n, keys, byte count of the keys, 0 / 4 / 8)` (see below) |
| `CREATEINDEX n, i$, unique, col$, ...` | `B$SIND(n, i$, unique, col$..., number of columns)` |
| `DELETEINDEX n, i$`, `SETINDEX n [, i$]` | `B$SDIN(n, i$)`, `B$SSIN(n, i$ or 0)` |
| `DELETETABLE db$, table$` | `B$SDTB(db$, table$)` |
| `BEGINTRANS`, `COMMITTRANS`, `CHECKPOINT` | `B$SBTR`, `B$SCTR`, `B$SCHK` |
| `ROLLBACK [sp]`, `ROLLBACK ALL` | `B$SROL(sp or 0)`, `B$SRLA` |
| `BOF(n)`, `GETINDEX$(n)`, `SAVEPOINT`, `TEXTCOMP(a$, b$)` | `B$FBOF(n)` (INTEGER), `B$FIND(n)` (string descriptor), `B$FSAV` (INTEGER), `B$TCMP(a$, b$)` (INTEGER) |

`EOF`, `LOF`, `FILEATTR` and `CLOSE` are the file routines (`B$FEOF`, `B$FLOF`, ...). In `B$ISEK`, each key is pushed as a type code followed by its value:

- FFFFh, then the string descriptor; a `STRING * n` goes through `B$LDFS`;
- 3, then an INTEGER;
- 4, then a LONG;
- 5, then a DOUBLE (a SINGLE key is converted to DOUBLE);
- 7, then a CURRENCY.

The byte count covers these codes and values: 4 for a string or an INTEGER, 6 for a LONG, 10 for a DOUBLE or a CURRENCY.

With QBX's runtime, ISAM is not linked into the program ([[ISAM]] tells what BASIC-16's runtime does). The program needs the `PROISAMD` TSR, which the test scripts load ([[Building and Testing]]). `PROISAM`, the reduced TSR, cannot create tables: an `OPEN` then gives `Feature unavailable`.

`SWAP` of two records is `B$SWPN(far a, size, far b, size)`, the routine also used for fixed-length strings.

## Error handling

As observed in BC 7.1 output with `/E` and `/X`:

| Statement | Code |
|---|---|
| `ON ERROR GOTO label` | `mov ax, label; push cs; push ax; call B$OEGA` (a far address) |
| `ON LOCAL ERROR GOTO label` | `mov ax, label; push ax; call B$OEGP` (a near address: the handler of the procedure) |
| `... GOTO 0`, `... RESUME NEXT` | the same calls with `FFFFh` (no handler) or `FFFEh` (resume at the next statement) |
| `RESUME`, `RESUME 0` / `RESUME NEXT` / `RESUME label` | `B$RES0` / `B$RESN` / `mov ax, label; B$RESA` |
| `ERROR n` | `B$SERR(n)` |
| `ERR`, `ERL`, `ERDEV`, `ERDEV$` | `B$FERR` (AX), `B$FERL` (DX:AX), `B$ERDV` (AX), `B$ERDS` (string in AX) |

With either switch, the code changes in three places, so that the runtime can unwind after an error:

- `GOSUB label` is `mov ax, label; call B$GOSA` (the runtime keeps the return addresses), `RETURN` is `B$RETA`, and `RETURN label` is `call B$RELA; jmp label`;
- `EXIT SUB`, `EXIT FUNCTION` and `EXIT DEF` call `B$EXTS` before their jump;
- the module header gets `bm` and the flags `40h` (`/E`) and `20h` (`/X`) in the word at 2Eh (see the module header), and the word at 0Ah gives the offset of the **statement table**.

The statement table follows the code of the module (after `B$CENP`). It is a list of word pairs: a code offset and a line number, ended by a 0 word. With `/E`, it only lists the line numbers of the program (where each one starts), which `ERL` needs. With `/X`, every statement has an entry, with the last line number seen before it in the source (also across procedures), so that the runtime finds the statement of an error (`RESUME`) and the next one (`RESUME NEXT`). In a single-line `IF ... ELSE`, the jump over the `ELSE` part is a statement of its own, so that `RESUME NEXT` after an error in the `THEN` part does not run the `ELSE` part. BC lists the line numbers in the order of their first use (a `GOTO 20` before line 20 makes its entry there); BASIC-16 writes the entries in code order, one per offset. BC also adds a `nop` at the top of some loops in `/X` mode. Neither difference changes what the runtime finds.

## Not supported yet

The generator reports these as *Not supported yet by the BASIC-16 code generator* and writes no object:

- `CDECL` functions returning SINGLE, DOUBLE or CURRENCY;
- arrays of more than 8 dimensions, huge arrays (over 64 KB), an element of a dynamic array of records passed as a whole record.

`ON SIGNAL` and `SIGNAL(n) ON/OFF/STOP` (OS/2) give BC's own `Feature unavailable` at `SIGNAL`, even without `/V`.

See the [[Roadmap]] for when they come.

## Studying BC

To see how BC compiles something:

1. Compile with the real BC: `tests/qbx/qbxrun.sh -k FILE.BAS` keeps the `.OBJ`.
2. Extract the code segment: `build/host/omftool seg FILE.OBJ 1 code.bin`.
3. Disassemble it, skipping the 30h-byte header: `ndisasm -b16 -e0x30 -o0x30 code.bin`.

`dmpobj FILE.OBJ` lists the records with the external names that the `CALL FAR` fixups refer to. `wdis` names the externals in its listing, but decodes the header as code.
