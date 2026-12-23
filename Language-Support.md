# Language Support

Legend: ✅ implemented · 🚧 in progress · ⏳ planned · ❓ under study

## QBX baseline (phase 1–2)

| Feature | Status | Notes |
|---|---|---|
| Core syntax (variables, type suffixes `% & ! # $ @`, `DIM`, `CONST`, labels/line numbers) | ⏳ | `@` = CURRENCY (PDS 7.1) |
| Control flow (`IF`, `SELECT CASE`, `FOR`, `DO/LOOP`, `WHILE/WEND`, `GOTO`, `GOSUB`) | ⏳ | |
| `SUB` / `FUNCTION`, `DECLARE`, `BYVAL`, `SEG` | ⏳ | |
| `TYPE ... END TYPE` (user-defined types) | ⏳ | |
| Arrays (static/dynamic, `$STATIC`/`$DYNAMIC`, `REDIM`, `ERASE`) | ⏳ | |
| Error handling (`ON ERROR`, `RESUME`, `ERR`, `ERL`) | ⏳ | |
| Built-in string/math/IO functions | ⏳ | A detailed list will be added as functions are implemented |
| Metacommands (`$INCLUDE`, `$DYNAMIC`, `$STATIC`) | ⏳ | `$INCLUDE` is needed to use QBX `.BI` files |
| ISAM | ❓ | |

## VB6/VB7 extensions (phase 4)

| Feature | Status | Notes |
|---|---|---|
| Typed function returns: `FUNCTION F(...) AS INTEGER` | ⏳ | |
| UDTs as function return values | ⏳ | |
| UDTs as parameters (already partly in QBX, by reference) | ⏳ | |
| `Try` / `Catch` / `Finally` | ⏳ | Must coexist with `ON ERROR` |
| Classes | ⏳ | Top priority of phase 4 |
