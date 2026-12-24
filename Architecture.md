# Architecture

> **Status:** the compiler pipeline is implemented, with code generation for the whole QBX language; the linker (v0) is implemented, see [[Linker]].

## Tools

* **Compiler:** turns BASIC source (`.BAS`, plus `.BI` includes) into OMF object files (`.OBJ`).
* **Linker:** combines `.OBJ` files and `.LIB` libraries (BASIC-16's own runtime, QBX libraries, C/ASM libraries) into a DOS `.EXE`. It runs in two passes over the modules, so the program is never held in memory (see [[Linker]]).

## Pipeline (compiler)

Lexer → parser → semantic analysis (symbols, types) → code generation (16-bit x86) → OMF emitter.

* **Lexer** (implemented): works one logical line at a time, in a fixed 1 KB buffer, so its memory use does not grow with the source size. Token text points into that buffer and stays valid until the next line is read. See [[Lexical Rules]].
* **Parser** (implemented): one-pass, one logical line at a time, with an arena reset per line. Block statements are separate statements, and a block stack checks their nesting. See [[Syntax]].
* **Semantic analysis** (implemented): runs on each line right after it is parsed. It types the expressions, resolves the names in a symbol table (module and local hash tables, symbols allocated one by one on the far heap) and folds constants. See [[Semantics]].
* **Code generation** (implemented for a first subset): the analysis passes each statement to the code generator right after checking it. The generator assembles 8086 code into a small buffer flushed to the OMF writer, and patches forward jumps when their label is placed. The module layout, the runtime entry points and the calling convention are BC 7.1's, so the objects link with the QBX runtime. See [[Code Generation]].
* **OMF writer** (implemented, shared with the linker): see [[File Formats]].
* **Diagnostics:** message texts are those of BC 7.1 (`Invalid character`, `Overflow in numeric constant`, …). They are reported with the physical line and column.

## Interpreter and IDE (planned)

The long-term goal is an IDE that runs and debugs programs directly, as QBX's does. Nothing is written yet. What the interpreter is meant to share with the compiler:

| Part | Shared? |
|---|---|
| Lexer, parser, syntax tree, semantic analysis, symbol tables, diagnostics | Yes. The analysis passes each checked statement to an interface (`StmtSink`); the x86 code generator is one implementation, the interpreter's code generator will be another |
| Runtime | Yes: the same routines do `PRINT`, strings, files, graphics, ISAM, so that the IDE and the `.EXE` behave the same. It must first learn to start and stop several times in one process and to give the screen back |
| x86 code generation, OMF writer, LINK16 | No: only to make an `.EXE` |
| Interpreter loop, breakpoints, watched variables, source kept in memory | New |

The tests can be shared too: the programs of `tests/cg` must print the same output when interpreted.

Main open question: memory. The editor, the front end, the runtime and the user's program must share 640 KB (the DOS build of BC16 alone is about 240 KB), so overlays or EMS/XMS will probably be needed.

## Design constraints

* The tools must run as **16-bit DOS programs** (Open Watcom `wpp`, large memory model) and fit in conventional memory (640 KB). The stack (16 KB) shares DGROUP (64 KB) with the static data, so large objects (lexer, parser, arena) are allocated on the far heap. An overflow of the 16-bit stack silently corrupts memory: one did, and was found only because the unit tests also run under DOS. The compiler should therefore work per procedure or per module, and avoid keeping everything in memory.
* The same sources also build for a **Linux host**, to make development and automated tests faster. DOS-specific code stays behind a small platform layer.
* Generated code and runtime must follow calling conventions that are compatible with QBX (BASIC/Pascal-style: far calls, arguments pushed left to right, callee pops, by-reference by default) so that QBX libraries can be called. C/ASM interop goes through `DECLARE ... CDECL` and `ALIAS`.
