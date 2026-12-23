# File Formats

| Extension | Meaning | Use in BASIC-16 |
|---|---|---|
| `.BAS` | BASIC source | Compiler input |
| `.BI` | BASIC include file (declarations, `TYPE`, `CONST`) | Read through `$INCLUDE`. QBX's `.BI` files must parse unchanged |
| `.OBJ` | OMF object module | Compiler output, linker input. Also produced by Open Watcom C, MASM/TASM and QBX `BC` |
| `.LIB` | OMF library (a collection of `.OBJ` modules with a dictionary) | Linker input: BASIC-16 runtime, QBX libraries, C/ASM libraries |
| `.QLB` | QuickBASIC/QBX Quick Library | Used by the QBX IDE. It is a pre-linked image, not a plain OMF library. How to support it is still being studied ([[Roadmap]] phase 3) |
| `.EXE` | DOS MZ executable | Linker output |

## OMF

OMF (Relocatable Object Module Format, Intel/Microsoft) was chosen because it is the native object format of 16-bit DOS toolchains. This keeps BASIC-16 interoperable with C (Open Watcom), assembler and QBX objects. The supported record types will be documented here as the emitter and the linker are implemented.
