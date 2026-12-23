# QBX Reference

A real QBX / PDS 7.1 installation is the **oracle** for BASIC-16. Expected program output, error messages and object file layout are checked against it.

> The QBX files are proprietary. They are **not** part of the repository: they live in `ref/QBX`, which git ignores. This page describes their observed behavior only.

## Setup

Copy a full QBX installation (directories `BIN`, `BINB`, `LIB`, `SRC`, `HELP`) to `ref/QBX` at the root of the repository.

## Oracle script

```sh
tests/qbx/qbxrun.sh [-k] FILE.BAS [BC switches]
```

The script compiles `FILE.BAS` with QBX's `BC` (default switch `/O`) and links it with `LINK` inside DOSBox. It runs the program and prints its standard output. If compiling or linking fails, it prints the BC/LINK logs and exits with code 1. With `-k`, the work directory, which holds the `.OBJ` and `.EXE` produced by QBX, is kept so they can be studied. A program that opens a file `FOR ISAM` runs with the `PROISAMD` TSR loaded. The runtime finds the TSR through `INT 2Fh`, AX=4700h. `PROISAM`, the reduced TSR, cannot create tables (`Feature unavailable`).

Example of a BC diagnostic, which BASIC-16 should match:

```
 0030   0006    FOO BAR(
                    ^ Equal sign missing
```

## What BC 7.1 emits (observed)

Compiling `HELLO.BAS` with `BC /O` produces an OMF object with the following records:

* `THEADR` with the source name. A `COMENT` record names the translator ("Microsoft BASIC Compiler 7.1").
* A **default library** `COMENT` (class `9Fh`) naming the runtime: `bcl71enr` here (BCL71 + `E`/`N`/`R`, see below).
* The code segment is named `<MODULE>_CODE` (class `BC_CODE`).
* Data segments are in `DGROUP`. Their names and classes include `BR_DATA`, `BR_SKYS`, `COMMON`, `BC_DATA`, `NMALLOC`, `ENMALLOC`, `BC_FT`, `BC_CN`, `BC_DS`, `BC_SAB`, `BC_SA` (classes `BLANK`, `BC_VARS`, `BC_SEGS`).
* External references to runtime **entry points**, for example:
  * `B$SASS`: string assignment
  * `B$PSSD`: `PRINT` of a string followed by `;`
  * `B$PEI2`: `PRINT` of an integer at the end of the statement
  * `B$CENP`, `B$CEND`: program start and end
  * data symbols `$AC`, `$DAC`, `b$seg`, `b$EVTFLG`, `B$mpsbps`

The names above are what dmpobj shows for `PRINT A$; 1 + 2`. A complete map of entry points will be built step by step on a page for the runtime ABI.

## Runtime library naming

`LIB/BCL71xyz.LIB` (stand-alone runtime) and `BRT71xyz.LIB` (run-time module, `BRT71xyz.EXE`). In the default library `bcl71enr`, `e` and `n` select the math package and `r` the target (real mode, as opposed to `p` for OS/2 protected mode). The meaning of each letter will be confirmed against the documentation.

## Decision: an own runtime, compatible with QBX

BASIC-16 ships **its own runtime library**. It exposes the same entry points, data layout (string descriptors, segments and groups) and calling convention as QBX's runtime. As a result:

* the objects produced by BASIC-16 follow QBX's conventions;
* `.OBJ` and `.LIB` files compiled by QBX (and their `.BI` declarations) can be linked with the BASIC-16 runtime;
* no proprietary runtime is needed to build BASIC-16 programs.
