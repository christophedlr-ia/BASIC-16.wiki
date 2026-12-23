# Architecture

> **Status: planned.** This page describes the intended design and will be updated as the code is written.

## Tools

* **Compiler:** turns BASIC source (`.BAS`, plus `.BI` includes) into OMF object files (`.OBJ`).
* **Linker:** combines `.OBJ` files and `.LIB` libraries (BASIC-16's own runtime, QBX libraries, C/ASM libraries) into a DOS `.EXE`.

## Pipeline (compiler)

Lexer → parser → semantic analysis (symbols, types) → code generation (16-bit x86) → OMF emitter.

## Design constraints

* The tools must run as **16-bit DOS programs** (Open Watcom `wpp`, large memory model) and fit in conventional memory (640 KB). The compiler should therefore work per procedure or per module, and avoid keeping everything in memory.
* The same sources also build for a **Linux host**, to make development and automated tests faster. DOS-specific code stays behind a small platform layer.
* Generated code and runtime must follow calling conventions that are compatible with QBX (BASIC/Pascal-style: far calls, arguments pushed left to right, callee pops, by-reference by default) so that QBX libraries can be called. C/ASM interop goes through `DECLARE ... CDECL` and `ALIAS`.
