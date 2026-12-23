# Lexical Rules

> **Status: implemented** (step 1.1, `src/bc16/lexer.*`). Every rule below was checked against the real BC 7.1 with the oracle (see [[QBX Reference]]). The unit tests in `tests/unit/t_lexer.cpp` cover them.

## Lines

* A **physical line** holds at most **253 characters**, not counting CR LF. Longer lines give `Line too long`, and the whole line is ignored.
* Lines end with CR LF, LF or CR. Ctrl-Z (`1Ah`) ends the file.
* **Line continuation:** an underscore `_` outside a string or comment joins the next physical line to the current one, and **the rest of its own physical line is ignored**. So `PRINT 1 _ GARBAGE` followed by ` + 2` prints `3`, and `A_B = 1` reads as `A` continued on the next line (BC reports `Equal sign missing`). Underscores are never part of identifiers.
* `:` separates statements. Empty statements (`::`) are allowed.
* A line may start with a **line number** (`10 PRINT`, `20: PRINT`) or a **label** (`LBL: PRINT`). The lexer marks the first token of each logical line, and the parser decides which case applies.

## Blanks and invalid characters

* Spaces, tabs and **every control character** (codes below 32) are blanks: BC accepts `X = 1 <Ctrl-A>`.
* Characters with no meaning outside strings (`?`, `!`, `@`, `$`, `%`, `&` not followed by a radix, characters 128 and above, …) give `Invalid character` and are skipped. `? "Q"` is **not** accepted as `PRINT` by BC 7.1. Only the QBX editor does that.

## Identifiers

* A letter, followed by letters, digits and periods (`X.Y`, `PRINT.X`, `A1.B2`), **at most 40 characters**. A 41st character starts a new token (`…JK = 2` gives `Equal sign missing`).
* An optional **type suffix** may follow: `%` INTEGER, `&` LONG, `!` SINGLE, `#` DOUBLE, `@` CURRENCY, `$` STRING.
* Names starting with `FN` are reserved for `DEF FN` functions (`FNX = 1` gives `Statement unrecognizable`). The parser checks this.
* Whether `A.B` is a record field access or a dotted name is decided during semantic analysis, not by the lexer.

## Reserved words

* Case-insensitive. BC 7.1 has **257 reserved words**, listed in `src/bc16/kwlist.h`. Each one was verified by compiling `WORD = 1` (or `WORD$ = "A"`), which fails for a reserved word.
* Some reserved words include `$`: `LEFT$`, `MID$`, `CHR$`, `DATE$`, `INKEY$`… The forms **without `$` are not reserved**: `LEFT = 1` and `DATE = 4` are valid.
* **A reserved word followed by `$` is an ordinary identifier:** `PRINT$`, `TYPE$`, `COLOR$`, `IF$` and `InP$` are valid variable names. This was checked on 28 reserved words, and the QBX samples use `type$`, `color$` and `InP$`. The exception is when the word with its `$` is itself reserved (`LEFT$`).
* After a reserved word, `%` and `!` are an `Invalid character` (`PRINT% = 1`). `#` reads as a file number sign: `PRINT#1`, `AS#1`, `CLOSE#1` and `LINE INPUT#1` are accepted. `&` starts an octal constant (see below). `@` is ignored.
* Notable findings:
  * `ENDIF` is reserved, and BC treats it as `END IF`.
  * `LIST`, `LOCAL`, `STACK`, `SIGNAL`, `ISAM`, `DELETE`, `CALLS`, `ANY`, `DEFCUR`, `CVC`, `MKC$` are reserved.
  * `CURRENCY` is **not** reserved (it only has a meaning after `AS`).
  * `ABSOLUTE`, `INTERRUPT` and `INTERRUPTX` are not reserved: they are library routines.
  * `DATA`, `REM`, `DATE$`, `TIME$`, `ERR`, `TRON` and `TROFF` are reserved. The test method first missed them because `DATA = 1`, `DATE$ = "A"` and `ERR = 5` are valid statements.

## Comments and metacommands

* `'` and `REM` start a comment that runs to the end of the logical line. A `_` inside a comment does **not** continue the line. `REM` must be a whole word: `REMARK` is an identifier, while `REM:` is a comment.
* The lexer returns the comment text so that the parser can read **metacommands** in it: `$INCLUDE: 'file'`, `$DYNAMIC`, `$STATIC`.

## Strings

* `"..."`, with no escape sequences. A string **may be left unterminated** at the end of the line (`PRINT "ABC` prints `ABC`).

## Numbers

### Decimal

| Form | Type |
|---|---|
| no point, no exponent, ≤ 32767 | INTEGER |
| no point, no exponent, ≤ 2147483647 | LONG |
| larger, or with a point or exponent `E` | SINGLE if it has at most 7 significant digits, otherwise DOUBLE |
| exponent `D` (`1D3`) | DOUBLE |
| suffix `%` / `&` / `!` / `#` / `@` | the suffix's type |

* `1.2345678` (8 digits) and `0.000000012345678` are DOUBLE. `1.234567` is SINGLE.
* The exponent letter counts **only if digits follow**: `1E` is the number `1` followed by the variable `E` (`PRINT 1E` prints `1  0`).
* `%` on a value above 32767 or on a non-integer, and `&` on a non-integer, give `Illegal type character in numeric constant`.
* Range checks on floating-point values (`1E40` gives `Math overflow`, `1D400` gives `Overflow in numeric constant`) happen when the value is converted, after the lexer.

### Blanks inside numbers

**BC ignores blanks (spaces, tabs) inside a decimal number**, the way GW-BASIC did:

| Source | Value |
|---|---|
| `PRINT 1 2 3` | 123 |
| `1 .5`, `1. 5` | 1.5 |
| `1.5 2` | 1.52 |
| `1 E 2`, `1E 2` | 100 |
| `1 2E1` | 120 |
| `12 34!` | 1234 (SINGLE) |
| `32767 1` | 327671 (LONG) |
| `LOCATE 1 2` | `LOCATE 12` |

Exceptions: a **line number** (`10 20 PRINT` gives `Syntax error`) and hexadecimal or octal constants. A number never extends over an identifier (`PRINT X 1` prints `5  1`).

### Hexadecimal and octal

* `&H` hex, `&O` or `&` octal (`&17` = 15).
* Up to `&HFFFF`: INTEGER, with two's complement wrap (`&HFFFF` = -1, `&O177777` = -1). Above that: LONG (`&H10000` = 65536, `&HFFFFFFFF` = -1).
* Suffix `&` forces LONG (`&HFFFF&` = 65535). Suffix `%` keeps INTEGER (`&HFFFF%` = -1).
* More than 32 bits, or no digit at all (`&HG`, or a lone `&`), gives `Overflow in numeric constant`.

## Operators and punctuation

`+ - * / \ ^ = <> < <= > >= ( ) , ; : # .` plus the keyword operators `AND OR XOR EQV IMP NOT MOD`. BC also accepts the reversed forms **`=<` `=>` `><`**.
