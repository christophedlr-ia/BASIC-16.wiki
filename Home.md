# BASIC-16

BASIC-16 is a compiler and linker that modernizes the BASIC available on MS-DOS.

* **Baseline language:** QBX (Microsoft BASIC Professional Development System 7.1 / QuickBASIC Extended).
* **Extensions:** VB6/VB7 language structures: classes, `Try`/`Catch`/`Finally`, typed function returns (`As <type>`), user-defined types as parameters and return values.
* **Target:** 16-bit real-mode MS-DOS executables.
* **Interoperability:** OMF object files (`.OBJ`) and libraries (`.LIB`), compatible with C/ASM code and with existing QBX `.BI`, `.LIB` and `.QLB` files.
* **Implementation:** C++, built with Open Watcom. The tools run natively on 16-bit DOS, and a Linux host build exists for development.

> **Status:** phase 0 (project skeleton) and steps 1.1 (lexer), 1.2 (parser), 1.3 (semantic analysis), 1.4 (OMF objects), 1.5 (code generation, first subset), 1.6 (procedures and `DEF FN`), 1.7 (arrays, `INPUT`, `DATA`, `COMMON`), 1.8 (floating point and currency), 1.9 (error handling), 1.10 (files), 1.11 (fixed-length strings, `PRINT USING`, the other statements and functions), 1.12 (graphics, sound, events), 1.13 (ISAM), 1.14 (runtime v0), 1.15 (LINK16 v0) and 1.16 (complete runtime) are done.
>
> BC16 parses and checks QBX sources, `$INCLUDE` files included, and reports BC's errors. For numbers of every type and strings, procedures, arrays, `INPUT`, `DATA`, `COMMON`, error handling, files, fixed-length strings, `PRINT USING`, graphics, sound, event trapping and ISAM included, it writes OMF objects that link with the QBX `LINK` and runtime and run like BC's, mixed with modules compiled by BC. BASIC-16's own runtime library has all these entry points, also for modules compiled by BC. LINK16 links them, with BASIC-16's runtime or with QBX's, so building a program needs no QBX tool.
>
> Each page says whether its content is *planned* or *implemented*.

## Pages

* [[Roadmap]]: delivery phases and their status
* [[Language Support]]: what is supported from QBX, VB6 and VB7
* [[Architecture]]: how the compiler and linker are organized
* [[File Formats]]: OMF `.OBJ`/`.LIB`, `.QLB`, `.BI`
* [[Lexical Rules]]: how BC16 splits QBX source into tokens
* [[Syntax]]: what the BC16 parser accepts
* [[Semantics]]: types, symbols, scopes and BC's semantic errors
* [[Code Generation]]: object layout, runtime calls and code patterns (BC-compatible)
* [[Runtime]]: BASIC-16's runtime library (QBX-compatible entry points, frames, string space)
* [[ISAM]]: what the ISAM statements do, BASIC-16's database format
* [[Linker]]: LINK16 (passes, segment order, libraries and their dictionary, fixups, `.EXE`)
* [[Command Line]]: BC16 and LINK16 command-line syntax
* [[QBX Reference]]: QBX oracle, observed BC output, runtime compatibility
* [[Building and Testing]]: toolchain, builds, tests, DOSBox
