# Architecture

> **Status: planned.** This page describes the intended design and will be updated as the code is written.

## Tools

* **Compiler:** turns BASIC source (`.BAS`, plus `.BI` includes) into OMF object files (`.OBJ`).
* **Linker:** combines `.OBJ` files and `.LIB` libraries (BASIC-16's own runtime, QBX libraries, C/ASM libraries) into a DOS `.EXE`.

## Pipeline (compiler)

Lexer → parser → semantic analysis (symbols, types) → code generation (16-bit x86) → OMF emitter.

* **Lexer** (implemented): works one logical line at a time, in a fixed 1 KB buffer, so its memory use does not grow with the source size. Token text points into that buffer and stays valid until the next line is read. See [[Lexical Rules]].
* **Parser** (implemented): one-pass, one logical line at a time, with an arena reset per line. Block statements are separate statements, and a block stack checks their nesting. See [[Syntax]].
* **Semantic analysis** (implemented): runs on each line right after it is parsed. It types the expressions, resolves the names in a symbol table (module and local hash tables, symbols allocated one by one on the far heap) and folds constants. See [[Semantics]].
* **Diagnostics:** message texts are those of BC 7.1 (`Invalid character`, `Overflow in numeric constant`, …). They are reported with the physical line and column.

## Design constraints

* The tools must run as **16-bit DOS programs** (Open Watcom `wpp`, large memory model) and fit in conventional memory (640 KB). The stack (16 KB) shares DGROUP (64 KB) with the static data, so large objects (lexer, parser, arena) are allocated on the far heap. An overflow of the 16-bit stack silently corrupts memory: one did, and was found only because the unit tests also run under DOS. The compiler should therefore work per procedure or per module, and avoid keeping everything in memory.
* The same sources also build for a **Linux host**, to make development and automated tests faster. DOS-specific code stays behind a small platform layer.
* Generated code and runtime must follow calling conventions that are compatible with QBX (BASIC/Pascal-style: far calls, arguments pushed left to right, callee pops, by-reference by default) so that QBX libraries can be called. C/ASM interop goes through `DECLARE ... CDECL` and `ALIAS`.
