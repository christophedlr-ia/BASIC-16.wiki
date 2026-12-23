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
| 00h | `bl` |
| 02h | module name, 8 characters, padded with spaces |
| 0Ah | 0 |
| 0Ch | offset of BC_DS + 2 |
| 0Eh | offset of BC_DATA |
| 10h | offset of BC_FT |
| 12h–17h | 0 |
| 18h | offset of COMMON |
| 1Ah–1Fh | 0 |
| 20h | offset of BC_CN |
| 22h | size of the temporaries of the module level (in its BP frame) |
| 24h–2Bh | 0 |
| 2Ch | `FFFF` |
| 2Eh | `1084` |

The code of the module level follows at 30h. It has no prologue: the runtime sets up its frame and calls it. It ends with a far call to `B$CENP`, which does not return.

## Data

- **Variables** of the module level are in BC_DATA, in the order they are first used, word-aligned. Sizes: INTEGER 2, LONG 4, SINGLE 4, DOUBLE 8, CURRENCY 8, STRING 4 (a descriptor), records their size.
- **A record element** `V.A.X` is addressed as the variable's offset plus the element's offset.
- **A string** is a 4-byte descriptor: its length, then the near offset of its characters (in DGROUP). A zero descriptor is the empty string.
- **A string constant** in BC_CN is its descriptor followed by its characters, padded to an even size. The descriptor's offset word gets a fixup.
- **Hidden variables** go to BC_DATA as well: the limit and step of a `FOR` loop unless they are constant, the value of a `SELECT CASE`, and arguments that must be copied (see [Procedures](#procedures)). Inside a (non-`STATIC`) `SUB` or `FUNCTION` they go to its frame instead, so recursion works.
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
| `TAB(n)`, `SPC(n)` in `PRINT` | `B$FTAB(n)` / `B$FSPC(n)`, then the empty string printed with the following separator |
| `LPRINT` | `B$LPRT` first, then the `PRINT` calls |
| `a$ = b$` | `B$SASS(source, destination)` |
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

- `B$ENRA` sets up BP and a frame of CX bytes, **cleared**; the first 12h bytes below BP are its own. Locals are at `[bp-(12h+size)]` downward, in the order of first use. The result of a `FUNCTION` is its first local. Since the frame size is known only at `END SUB`, the `mov cx` immediate is patched then.
- **Parameters:** the last one is at `[bp+6]`. A parameter is the near address of the variable passed: it is used through `mov si,[bp+n]` then `[si]` (`[si+offset]` for a record element). A `BYVAL` parameter is the value itself (2 bytes, 4 for a long).
- **Assigning to the function's name** inside it stores into the result local.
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

## Not supported yet

The generator reports these as *Not supported yet by the BASIC-16 code generator* and writes no object:

- SINGLE, DOUBLE and CURRENCY arithmetic and variables. Constants of these types can be printed and assigned to integers.
- arrays;
- array parameters, `SEG` parameters of procedures defined in the module, `BYVAL` of SINGLE/DOUBLE/CURRENCY;
- `INPUT`, files;
- `DATA`/`READ`/`RESTORE`;
- `COMMON`;
- fixed-length strings;
- every statement not listed above (graphics, sound, events, `ON ERROR`…).

See the [[Roadmap]] for when they come.

## Studying BC

To see how BC compiles something:

1. Compile with the real BC: `tests/qbx/qbxrun.sh -k FILE.BAS` keeps the `.OBJ`.
2. Extract the code segment: `build/host/omftool seg FILE.OBJ 1 code.bin`.
3. Disassemble it, skipping the 30h-byte header: `ndisasm -b16 -e0x30 -o0x30 code.bin`.

`dmpobj FILE.OBJ` lists the records with the external names that the `CALL FAR` fixups refer to. `wdis` names the externals in its listing, but decodes the header as code.
