# Syntax

> **Status: implemented** (step 1.2, `src/bc16/parser.*`, `src/bc16/ast.*`). Each rule was checked against the real BC 7.1 (see [[QBX Reference]]). The tests are in `tests/unit/t_parser.cpp`. As a regression check, **all 100 QBX sample sources** (`SRC/*.BAS`, `*.BI`) go through the parser without any unexpected error (`make samples`).

## How the parser works

* Like BC, it is **one-pass** and works **one logical line at a time**. The statements of a line live in a 16 KB arena that is reset for the next line, so memory use does not grow with the program size.
* A block statement does not contain its body. `FOR` and `NEXT`, `IF ... THEN` and `END IF`, `SUB` and `END SUB` are separate statements. A block stack checks the nesting and reports BC's messages.
* After an error, the rest of the line is skipped and parsing continues on the next line. As a result there is one error per line, like BC.
* `BC16 /ZA` prints the syntax tree of each line (S-expressions).

## Expressions

Precedence, from lowest to highest. **All of them were checked with BC:**

| Level | Operators |
|---|---|
| 1 | `IMP` |
| 2 | `EQV` |
| 3 | `XOR` |
| 4 | `OR` |
| 5 | `AND` |
| 6 | `NOT` (prefix) |
| 7 | `=` `<>` `<` `<=` `>` `>=` |
| 8 | `+` `-` |
| 9 | `MOD` |
| 10 | `\` |
| 11 | `*` `/` |
| 12 | unary `-` |
| 13 | `^` |

* Every binary operator is **left-associative**, `^` included: `2 ^ 3 ^ 2` = 64.
* `*` binds tighter than `\`, which binds tighter than `MOD`: `7 MOD 3 * 2` = 1, `7 \ 2 * 2` = 1.
* `-2 ^ 2` = -4. A negation may follow any operator: `2 * -3`, `2 ^ -1`.
* `NOT` may also **start an operand**: `1 + NOT 0` = 0. Its operand extends over relational operators: `NOT 1 = 2` is `NOT (1 = 2)` = -1.
* Comparisons chain: `1 < 2 < 3` is `(1 < 2) < 3`.
* `name(...)` may be an array element or a function call. Semantic analysis decides which. `a(1).field` accesses a field of an array element.

## Statements and lines

* A line may start with a line number (`10`, `20:`) or a label (`HERE:`). `PRINT: PRINT` holds two statements, not a label.
* **Implicit SUB call:** `Show 1, "x"` (without `CALL`) is only a call if the SUB was **declared (`DECLARE SUB`) or defined earlier**, possibly in an `$INCLUDE` file. Otherwise BC reads an assignment and reports `Equal sign missing`, and so does BC16. `S (1), 2` passes `(1)` as a parenthesized expression.
* **Single-line IF:** `IF c THEN stmts [ELSE stmts]`, `IF c THEN 20 [ELSE 30]`, `IF c GOTO 10`. The THEN part may be empty (`IF 1 THEN ELSE PRINT 2`). An `ELSE` belongs to the nearest IF (`IF 1 THEN IF 0 THEN PRINT 1 ELSE PRINT 2` prints 2). `ELSEIF` is not allowed on a single line (`Syntax error`).
* **Block IF:** `THEN` followed by the end of the line (a comment may follow). In a block, `ELSE` may be followed by a statement on the same line (`ELSE PRINT 2`). `ENDIF` is accepted as `END IF`.
* **SELECT CASE:** items are `expr`, `expr TO expr` or `IS relop expr`. **`IS` is required** (`CASE < 3` gives `Syntax error`). Nothing may stand between `SELECT CASE` and the first `CASE`.
* **DATA:** the items are raw text up to a `:` outside quotes. Unquoted items are trimmed (`DATA hello world, 1` gives `hello world` and `1`). Quoted items keep commas (`"a,b"`).
* **PRINT:** juxtaposed items are accepted (`PRINT "A" "B"` prints `AB`). `PRINT #n,`, `USING fmt;`, `SPC()` and `TAB()` are supported, and so is `PRINT#1` without a space.
* **TYPE:** element names **may be reserved words** (`PRINT AS INTEGER`, used as `V.PRINT`). The type name may not (`TYPE Point` gives `Identifier expected`, then `Skipping forward to END TYPE statement`).
* **Parameters:** `[BYVAL] [SEG] name[()] [AS type]`, with `AS ANY` in `DECLARE`. The old form `inarray(1)`, where the number is the count of dimensions, is used by `QBX.BI` and is accepted.
* **Files:** `OPEN file [FOR INPUT|OUTPUT|APPEND|RANDOM|BINARY] [ACCESS READ|WRITE|READ WRITE] [SHARED|LOCK READ|LOCK WRITE|LOCK READ WRITE] AS [#]n [LEN = r]`, in this order (`LOCK` before `ACCESS` gives `AS missing`), and the old form `OPEN mode$, [#]n, file [, r]`. `GET`/`PUT [#]n [, [record] [, variable]]` (the graphics forms `GET (x, y)-…` are for a later step), `LOCK`/`UNLOCK [#]n [, [first] [TO last]]`, `NAME old AS new`, `WIDTH LPRINT n`. `WRITE [#n,] items` may not end with a separator (`WRITE 1,` is a `Syntax error`). In a function call, `#` is only accepted before the file number of `INPUT$(n, #f)` (`EOF(#1)` is a `Syntax error`).
* **Graphics:** a point is `[STEP] (x, y)`; a missing `(` gives `Left parenthesis missing`, a missing `-` between two points `Minus sign missing`. Omitted arguments are empty between commas but the statement may not end with a comma. `LINE` takes the box option as the names `B` or `BF`. `PUT (x, y), array, action` takes `PSET`, `PRESET`, `AND`, `OR` or `XOR`. `VIEW PRINT a TO b`.
* **Events:** `ON KEY(n) | TIMER(n) | COM(n) | PEN | PLAY(n) | STRIG(n) | UEVENT GOSUB label`; `KEY(n) | TIMER | COM(n) | PEN | PLAY | STRIG(n) | UEVENT  ON | OFF | STOP`; `KEY ON | OFF | LIST`, `KEY n, s$`; `EVENT ON | OFF`. `PLAY` followed by `ON`, `OFF` or `STOP` is the event statement, else it plays a string.
* **Strings:** `MID$(variable, start [, length]) = expr`, `LSET`/`RSET variable = expr`, `FIELD [#]n, width AS variable {, width AS variable}`. `PRINT USING fmt; items` needs at least one item and one separator between items (`PRINT USING "x";` and `PRINT USING "x"; 1; , 2` are `Syntax error`s); it may end with a separator. `RUN line` takes a line number; `STACK` is also a function.
* `ERR = n`, `DATE$ = d$` and `TIME$ = t$` are assignments. `END n` takes an exit code. `DEF SEG [= seg]`, `STACK n` (PDS 7.1) and `OPTION BASE n` are supported.

## Supported statements (parsing)

Assignment and `LET`, `PRINT`, `LPRINT`, `INPUT`, `LINE INPUT`, `DATA`, `READ`, `RESTORE`, `IF`/`ELSEIF`/`ELSE`/`END IF`, `FOR`/`NEXT`, `DO`/`LOOP` (`WHILE`/`UNTIL` at either end), `WHILE`/`WEND`, `SELECT CASE`/`CASE`/`END SELECT`, `GOTO`, `GOSUB`, `RETURN [label]`, `ON n GOTO|GOSUB`, `EXIT FOR|DO|SUB|FUNCTION|DEF`, `ON [LOCAL] ERROR GOTO label|0`, `ON [LOCAL] ERROR RESUME NEXT`, `RESUME [0|NEXT|label]`, `END`, `DIM`/`REDIM` (`SHARED`, `PRESERVE`, bounds `a TO b`, `AS type`, `STRING * n`), `CONST`, `DEFINT`/`DEFLNG`/`DEFSNG`/`DEFDBL`/`DEFSTR`/`DEFCUR`, `SHARED`, `STATIC`, `COMMON [SHARED] [/block/]`, `TYPE`/`END TYPE`, `SUB`, `FUNCTION`, `DECLARE` (`CDECL`, `ALIAS`), `CALL`, `DEF FN` (single-line and block), `DEF SEG`, `OPTION BASE`, `OPEN`, `GET`, `PUT`, `LOCK`, `UNLOCK`, `NAME`, `WRITE`, `MID$`, `LSET`, `RSET`, `FIELD`, `OPEN ... FOR ISAM`, the ISAM statements (`INSERT`, `UPDATE`, `RETRIEVE`, `DELETE`, `MOVEFIRST`/`MOVELAST`/`MOVENEXT`/`MOVEPREVIOUS`, `SEEKEQ`/`SEEKGE`/`SEEKGT`, `CREATEINDEX`, `DELETEINDEX`, `SETINDEX`, `DELETETABLE`, `BEGINTRANS`, `COMMITTRANS`, `ROLLBACK [ALL]`, `CHECKPOINT`), metacommands `$INCLUDE`, `$DYNAMIC`, `$STATIC`.

Statements with a plain argument list: `BEEP`, `BLOAD`, `BSAVE`, `CHAIN`, `CHDIR`, `CHDRIVE`, `CLEAR`, `CLOSE`, `CLS`, `COLOR`, `DRAW`, `ENVIRON`, `ERASE`, `ERROR`, `FILES`, `KILL`, `LOCATE`, `MKDIR`, `OUT`, `PCOPY`, `POKE`, `RANDOMIZE`, `RESET`, `RMDIR`, `RUN`, `SCREEN`, `SEEK`, `SHELL`, `SLEEP`, `SOUND`, `STACK`, `STOP`, `SWAP`, `SYSTEM`, `TROFF`, `TRON`, `WAIT`, `WIDTH`, `IOCTL`. Omitted arguments are kept (`COLOR , 2`).

**ISAM syntax** (as BC 7.1):

- `OPEN db$ FOR ISAM type table$ AS [#]n` takes no `ACCESS`, lock or `LEN` clause (`Syntax error`).
- `INSERT`, `UPDATE` and `RETRIEVE [#]n, record` take one variable.
- `SEEKxx [#]n, key {, key}` takes at least one key.
- `CREATEINDEX [#]n, name$, unique, column$ {, column$}` takes at least one column.
- A missing argument gives `Comma missing`.
- `ALL` in `ROLLBACK ALL` is not a reserved word: it is an identifier spelled `ALL`.
- A function without arguments (`FREEFILE`, `SAVEPOINT`, `TIMER`, `INKEY$`, `ERR`, …) takes no parentheses. `FREEFILE()` gives `Syntax error` at the `(`.

`CALLS name(args)` has the syntax of `CALL`, but `CALLS X()` and a whole array (`CALLS X(a())`) give `Syntax error` at the `)`. `ON SIGNAL` and `SIGNAL(n)` (OS/2) give `Feature unavailable` at `SIGNAL`, as BC for DOS does. Every QBX statement is parsed.

## $INCLUDE

`REM $INCLUDE: 'file'` or `' $INCLUDE: 'file'`. The file is read starting **from the next line**, and includes may be nested up to 8 levels deep. Search order: the name as given, then each directory of the `INCLUDE` environment variable. On a Unix host, the file name is also tried in upper case and in lower case. A missing file gives `$INCLUDE-file access error`.

## Error messages

The texts are those of BC 7.1, among them `Syntax error`, `Equal sign missing`, `THEN missing`, `TO missing`, `NEXT without FOR`, `FOR without NEXT`, `Block IF without END IF`, `SELECT without END SELECT`, `Statements/labels illegal between SELECT CASE and CASE`, `EXIT FOR not within FOR...NEXT`, `Illegal outside of SUB, FUNCTION or DEF FN`, `Nested function definition`, `SUB/FUNCTION without END SUB/FUNCTION`, `End of file unexpected in TYPE declaration`.

Blocks left open are reported at the end of the file, as BC does. A block left open inside a SUB is reported at `END SUB`.

Known differences from BC:

* **Message format.** BC16 prints `FILE(line,col) : error : text`. BC prints the source line with a caret and internal offsets.
* **`NEXT` variable check.** `NEXT` compares variable names, and compares suffixes only when both are written. Whether `I` and `I%` are the same variable depends on `DEFxxx`, which semantic analysis (step 1.3) will know.
* **Labels.** Duplicate labels (`Duplicate label`) and undefined labels (`Label not defined`) will be checked in step 1.3.
