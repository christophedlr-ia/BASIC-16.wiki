# Semantics

> **Status: implemented** (step 1.3, `src/bc16/sema.*`, `symtab.*`, `types.*`). Every rule below was checked against the real BC 7.1 (see [[QBX Reference]]). The tests are in `tests/unit/t_sema.cpp`. The QBX sample sources (`make samples`) produce **no error and no warning** besides the statements not supported yet.

## How the analysis works

* Like the parser (see [[Syntax]]), the analysis is **one-pass and line by line**. `Sema::analyze()` takes the statements of a line right after they are parsed. It sets the type (`Expr::type`) and the symbol (`Expr::sym`) of every expression and reports BC's errors. Then the line is freed.
* **A name means what the lines before it made of it,** as in BC. A `FUNCTION` that is neither declared nor defined yet is an array (`PRINT F(2)` before `FUNCTION F` gives `Array not dimensioned`, then `Name of subprogram illegal`). A `DEF FN` must be defined before its first use (`Function not defined`).
* **Symbols:**
  * Module-level symbols live for the whole module: variables, constants, procedures, `TYPE`s.
  * Local symbols live until the end of their procedure (`END SUB`, `END FUNCTION`, `END DEF`).
  * Each symbol is allocated with the exact size of its name, on the far heap in the DOS build.
  * **Labels** are kept for the whole module. A reference is kept until its label is defined.
* Like BC, the analysis reports one severe error per statement. After a `SUB` or `FUNCTION` line in error, it still enters the procedure, so its local names do not leak into the module.

## Types

| Type | Suffix | Size | Notes |
|---|---|---|---|
| INTEGER | `%` | 2 | |
| LONG | `&` | 4 | |
| SINGLE | `!` | 4 | the default (`DEFSNG A-Z`) |
| DOUBLE | `#` | 8 | |
| CURRENCY | `@` | 8 | integer scaled by 10000 (PDS 7.1). `CURRENCY` is not a reserved word: `AS CURRENCY` is written as a type name |
| STRING | `$` | 4 (descriptor) | |
| STRING * n | `$` | n | 1 ≤ n ≤ 32767, else `Integer between 1 and 32767 required` |
| TYPE record | | sum of its elements | no alignment: `INTEGER, LONG, STRING * 3, DOUBLE` gives `LEN` = 17 |

**DEFINT, DEFLNG, DEFSNG, DEFDBL, DEFSTR and DEFCUR** act **textually**: they apply from where they are written to the end of the file. That includes the procedures that follow, and lines after a `DEFINT` written *inside* a SUB.

The default type of a `DEF FNname` comes from the **letter after `FN`**: after `DEFINT A`, `FNA` is an INTEGER.

### Result types of the operators

Checked by storing the results into a DOUBLE variable. For example, `Y& = 16777217: X# = Y& * 1!` keeps 16777217, so `LONG * SINGLE` is a DOUBLE.

| Operators | Result |
|---|---|
| `+` `-` `*` | the wider type: INTEGER < LONG < SINGLE < DOUBLE. **LONG with SINGLE gives DOUBLE.** For `*`, CURRENCY with INTEGER or LONG gives CURRENCY, and CURRENCY with SINGLE or DOUBLE gives DOUBLE. **For `+` and `-`, CURRENCY wins over everything**: the floating-point operand is converted to CURRENCY first (`Y@ = 1 / 3: A! = 1 / 3: PRINT Y@ + A!` prints .6666, `Y@ * A!` prints .111100003311038). `+` also joins two strings |
| `/` `^` | SINGLE if both operands are INTEGER or SINGLE, otherwise DOUBLE (`10 / 3` = 3.333333, `10& / 3` = 3.33333333333333) |
| `\` `MOD` `AND` `OR` `XOR` `EQV` `IMP` `NOT` | INTEGER if both operands are INTEGER, otherwise LONG. Floating-point operands are rounded to LONG, with halves going to even: `70000.5 \ 2` = 35000, `7.5 \ 1` = 8, `NOT 1.6` = -3 |
| `=` `<>` `<` `<=` `>` `>=` | INTEGER (-1 or 0), between two numbers or two strings. Numbers are compared in the type `+` would give: `Y@ = A!` above is true (both .3333 as CURRENCY), `A! = D#` compares as DOUBLE |

The math functions follow the `/` rule: `SQR(2)` is a SINGLE, while `SQR(2&)` and `SIN(1@)` are DOUBLEs. `ABS`, `INT` and `FIX` keep the type of their argument, and `VAL` returns a DOUBLE. `CSNG` does not round inside an expression: `CDBL(CSNG(D#))` is `D#` (the value is only rounded when it is stored).

`SELECT CASE` converts each `CASE` value to the type of the tested expression: with `SELECT CASE I%`, `CASE 2.4` matches `I% = 2`, and so does `CASE L&` with `L& = 65538` (the low word).

### Type errors

* A string mixed with a number gives `Type mismatch`. That covers assignments, operators, `-"a"`, conditions (`IF "a"`), `CASE` items against the `SELECT` expression, `FOR` bounds and the arguments of builtin functions (`LEFT$(1, 2)`, `STR$("a")`).
* A record in an expression gives `Typed variable not allowed in expression` (`PRINT V`, `IF A = B`). Records are only assigned whole (`B = A`) or passed to procedures. In `INPUT V`, a record gives `Only simple variables allowed`.
* `LINE INPUT X` gives `String variable required`. `PRINT USING 5` gives `String expression required`. A wrong number of arguments to a builtin gives `Argument-count mismatch`.

## Variables

* **A name with a suffix is a different variable for each type.** `A% = 1: A! = 2: A = 3: PRINT A%; A!; A` prints `1 3 3`, because `A` is `A!` under the default DEFSNG.
* **A scalar and an array of the same name are two variables.** `A = 1: A(1) = 2` is valid.
* **`DIM X AS INTEGER`** gives `X` a single type. After it, `X%` is the same variable and `X!` is a `Duplicate definition`, even if `X!` was used before the `DIM`. `DIM A% AS INTEGER` (a suffix together with `AS`) is a `Syntax error`. A second `DIM X` gives `Duplicate definition`. An unknown type gives `TYPE not defined`.
* **Dots are part of names.** `V.X = 5` is an ordinary variable unless `V` is a record variable. In that case it is the element `X` of `V`, and `Env.MainTitle.Title` walks nested records.

## Arrays

* **Implicit arrays.** An array used without `DIM` gets the number of dimensions it is used with, each with bounds 0 to 10, and the **warning** `Array not dimensioned`. A warning does not stop the compilation.
* **Dimensions.** Using a different number of dimensions afterwards gives `Wrong number of dimensions`.
* **A second DIM.** Dimensioning an array twice gives `Array already dimensioned`, also when the array was used implicitly before.
* **REDIM** only works on **dynamic** arrays: after `$DYNAMIC`, with non-constant bounds, when the array was created by `REDIM`, or for any array of a non-STATIC procedure. `DIM A(5): REDIM A(10)` at module level gives `Array already dimensioned`.
* **Array names in arguments.** `UBOUND(X)` and `ERASE X` on something that is not an array give `Array not defined`.

## Constants (CONST)

* **What is allowed.** The value may only use literals, other constants and operators. Anything else is a `Syntax error`: a variable, a function (`LEN("abc")`), or joining strings (`"a" + "b"`).
* **Type.** The suffix gives the type and the value is converted: `CONST K% = 5.6` is 6. Without a suffix, the constant takes the type of its value: `CONST K = 40000` is a LONG and `CONST J = 1.5` is a SINGLE. A string value with a numeric suffix (or the reverse) gives `Type mismatch`.
* **Evaluation.** The value is computed at compile time, with 16/32-bit wrap-around: `CONST K% = 32767 + 1` is accepted. `1 / 0` gives `Division by zero`. SINGLE values are rounded to single precision as they are computed: `1 / 3` is .3333333432674408 (`D# = 1 / 3` then prints .333333343267441).
* **No relational operators**: `CONST V = 1 = 1` and `CONST V = (1.5 < 2)` give `Syntax error`.
* Outside the domain of `^` (a negative number to a non-integral power, 0 to a negative power), an expression is not folded: the program reports `Illegal function call` when it runs, as with BC.
* **Using the name afterwards.** A constant name covers every suffix. `K = 2` and `K% = 2` give `Statement unrecognizable`, and a second `CONST K` gives `Syntax error`.
* **Scope.** A `CONST` in a procedure is local to it.

## Numeric overflow

* An integer constant assigned to an INTEGER must fit, otherwise `Math overflow`: `X% = 40000` and `X% = -32769` fail, `X% = -32768` is fine. Floating-point values (`X% = 1.5E10`) are only checked at run time.
* A SINGLE literal beyond about 3.4E38 gives `Math overflow` (`1E40`). A DOUBLE literal that is too large gives `Overflow in numeric constant` (`1D400`).
* Integer arithmetic wraps without an error: `PRINT 32767 + 1` prints -32768, like the code BC generates without `/D`.

## TYPE ... END TYPE

* An element needs `AS type`. A `STRING` element needs a length: without one, BC reports `Asterisk missing`, then `Skipping forward to END TYPE statement`. A type that is not defined yet gives `TYPE not defined` and also skips to `END TYPE`.
* An unknown element gives `Element not defined`. `A(1).X` reaches an element of an array of records.

## SUB, FUNCTION, DECLARE, DEF FN

* **Defining twice.** A second definition gives `Function already defined`, also for a SUB or a DEF FN.
* **Name conflicts.** A procedure name already used as an array or a variable gives `Name of subprogram illegal`.
* **DECLARE against the definition.** The definition must agree with its DECLARE: a different number of parameters gives `Argument-count mismatch`, a different parameter type gives `Parameter type mismatch`, and a different return type gives `Duplicate definition`. A parameter declared `AS ANY` matches every type.
* **Arguments.** Calls are checked against the parameter list (`Argument-count mismatch`).
  * **A variable** is passed by reference and must have exactly the parameter's type, otherwise `Parameter type mismatch`. This applies to an element too: `V.X` (INTEGER) passed to a LONG parameter fails. A fixed-length string may go to a `STRING` parameter.
  * **An expression** is converted: `CALL S(X! + 1)` to an INTEGER parameter is fine, but `CALL S("x")` gives `Type mismatch`.
  * **Arrays.** A whole array is passed as `A()`. Passing a scalar for an array parameter, or the reverse, gives `Parameter type mismatch`.
* **Undeclared calls.** `CALL X` to a SUB that is not declared is an external call, and its arguments are not checked, even against a definition later in the file.
* **FUNCTION calls.** A FUNCTION is called without parentheses when it has no parameter: `F()` is a `Syntax error`. Inside `FUNCTION F`, `F = value` sets the result. Elsewhere, `F = 1` gives `Variable required`. A SUB name in an expression is a `Syntax error`.
* **Scopes.** The variables of a procedure are local. A module variable is visible in a procedure if it was declared with `DIM SHARED` or `COMMON SHARED`, or if the procedure lists it in `SHARED`. `DIM SHARED` inside a procedure gives `Simple or array variable expected`.

## Labels

* **One namespace for the module.** The same line number in the module and in a SUB gives `Duplicate label`. Line numbers are compared by value: `GOTO 010` goes to line `10`.
* **Jumps stay in their procedure.** `GOTO` and `GOSUB` must not leave their procedure (a DEF FN block counts as one), otherwise `Subprogram error`. If the label comes later in the file, BC reports `Subprogram error` at the label, then `Label not defined` at the end.
* **RESTORE** may name a module-level label from inside a procedure, since `DATA` lives at module level.
* **ON ERROR GOTO** names a label of the module level, even inside a procedure. **ON LOCAL ERROR GOTO** and **RESUME label** name a label of their own procedure. Otherwise: `Subprogram error`.
* **Undefined labels** are reported at the end of the file. BC prints `Label not defined: 20` without a position. BC16 prints the position of the reference.

## Error handling

As BC 7.1 does:

* `ON ERROR GOTO label` needs `/E` or `/X`, otherwise `ON ERROR without /E on command line`.
* `RESUME`, `RESUME 0`, `RESUME NEXT` and `ON ERROR RESUME NEXT` need `/X`, otherwise `RESUME without /X on command line`. `RESUME label` is accepted without either switch.
* `ON LOCAL ERROR` outside a procedure gives `Illegal outside of SUB or FUNCTION`. A `DEF FN` accepts it.
* `ERROR n` takes a number (`ERROR "a"` gives `Type mismatch`), which is rounded to an INTEGER. `ERR` and `ERDEV` are INTEGERs, `ERL` is a LONG, `ERDEV$` a string.

## Files

As BC 7.1 does: file names, `OPEN` modes (old form), `KILL`, `NAME`, `MKDIR`, `RMDIR`, `CHDIR`, `CHDRIVE`, `FILES` and `BLOAD`/`BSAVE` take strings, otherwise `String expression required`. File numbers, `LEN =`, record numbers and positions are numbers (`AS #"x"`, `CLOSE "a"`, `PUT #1, "a"` give `Type mismatch`). `SEEK #1` without a position gives `Comma missing`. `GET`/`PUT` take a variable (`GET #1, , 5` gives `Variable required`): any type, a record or an array element. `EOF`, `LPOS` and `FREEFILE` are INTEGERs; `LOF`, `LOC`, `SEEK` and `FILEATTR` are LONGs.

## Graphics and events

As BC 7.1 does: coordinates, colors and the other graphics arguments are numbers (`Type mismatch`). The array of `GET`, `PUT` and `PALETTE USING` is a whole array or an element (`Array not defined` otherwise). `PAINT`'s paint may be a string (a tile), which alone allows the background argument (else `Syntax error`); the border is a number. `DRAW` and `PLAY` take a string (`String expression required`). `POINT(x, y)` is an INTEGER, `POINT(n)` and `PMAP` are SINGLEs.

`ON event GOSUB` and the `KEY(n)`, `COM(n)` and `STRIG(n)` statements need `/V` or `/W` (`ON event without /V or /W on command line`), and so does `EVENT ON` (`EVENT ON without /v or /w on command line`, in lower case as BC writes it); `TIMER`, `PEN`, `PLAY`, `UEVENT ON`/`OFF`/`STOP` and `EVENT OFF` do not. The label of `ON event GOSUB` is one of the module level, also from a procedure.

## ISAM

As BC 7.1 does:

- **`OPEN ... FOR ISAM`:** the database and table names are strings (`String expression required`). The type must be a TYPE (`TYPE not defined`, also for a variable's name). BC rejects a TYPE with a SINGLE element, or with an element name longer than 30 characters: `Type not valid for ISAM open`, placed at the end of the statement. The elements of a nested TYPE are not checked.
- **`INSERT`, `UPDATE`, `RETRIEVE`:** they take a record variable, element or array element (`Record variable required`). `INSERT "a", x` reports both errors: `Type mismatch`, then `Record variable required`.
- **`SEEKxx`:** a key is a number or a string. A record gives `Typed variable not allowed in expression`.
- **Index, column and table names** are strings.
- **Function types:** `BOF`, `SAVEPOINT` and `TEXTCOMP` are INTEGERs, `GETINDEX$` is a string.

## Strings

As BC 7.1 does: `MID$(v, …) =` needs a string variable (`String variable required`), and its position and length are numbers. `LSET`/`RSET` assign a string to a string variable (fixed-length or not), or any record to a record; anything else gives `Record/String assignment required`, and a number assigned gives `String expression required`. `FIELD` variables must be variable-length strings (`Variable-length string required`). `SWAP` accepts any two strings: fixed-length ones of different lengths, or a fixed-length and a variable-length one. It also accepts two records of the same TYPE (else `Type mismatch`). `DATE$ = x` and `TIME$ = x` take a string, `ERR = n` a number. `TRON` and `TROFF` give the warning `Statement Ignored`. `RUN line` needs a defined line number.

## Plain statements

The statements with a plain argument list are checked as BC 7.1 does. `CLEAR`, `CLS`, `COLOR`, `LOCATE`, `RANDOMIZE` take numbers (`Type mismatch`), `DRAW`, `PLAY`, `CHDIR`, `IOCTL`... strings (`String expression required`). Too many arguments give `Syntax error` at the comma before the extra one (`CLS 1, 2`, `BEEP 1` at the `1`). For `COLOR` (3), `LOCATE` (5) and `SCREEN` (4), whose arguments are all optional, the error is at the comma after the last allowed one when that one is empty, else at the token after the comma. A missing required argument gives `Comma missing` after the last one given (`WIDTH "a"`).

## Known differences from BC

* **Message positions.** As BC does, a `Type mismatch`, `String expression required` or `Typed variable not allowed` is reported at the token after the faulty expression (`X% = "a"` at the end of the line, `LEFT$("a", "b")` at the `)`), and `Wrong number of dimensions` / `Argument-count mismatch` at the `)`. BC is not uniform (`SWAP x, n%` is at `n%`), and it sometimes reports an error twice where BC16 reports it once (`PRINT (1 + "a") * 2`). Some errors that BC reports at the end of the file (`Math overflow`, `Subprogram error` for a backward jump) are reported by BC16 at their line.
* **Not checked yet:**
  * static array bounds against the 64 KB limit;
  * arrays inside TYPE (a PDS 7.1 extension).
