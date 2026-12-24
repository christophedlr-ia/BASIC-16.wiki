# Building and Testing

## Requirements

* **Open Watcom 2.0** (`WATCOM` environment variable; the Makefile defaults to `/opt/owatcom`)
  * `wpp`: 16-bit C++ compiler (DOS build of the tools, large memory model `-ml`)
  * `wpp386`: 32-bit C++ compiler (Linux host build, `-bt=linux`)
  * `wlink`: links both builds (`system dos` and `system linux`)
* **GNU make**
* **DOSBox** (or DOSBox-X) for the DOS tests

## Build

```sh
make            # both targets
make dos        # build/dos/BC16.EXE, LINK16.EXE, UNITTEST.EXE
make host       # build/host/bc16, link16, unittest
make clean
```

Code is compiled with `-w4 -we`: every warning is an error, on both targets.

## Tests

```sh
make test       # unit tests, Linux host build
make dostest    # unit tests + tool tests, DOS build, inside DOSBox
make omfcheck   # OMF objects against dmpobj, wlink, LINK16 and the QBX LINK, run in DOSBox
make cgcheck    # compile tests/cg programs, link them with the QBX runtime, run them
make rt         # build the runtime library build/rt/B16RT.LIB
make rtcheck    # the programs of tests/rt/LIST, linked by LINK16 with the BASIC-16 runtime
make linkcheck  # cgcheck, linked by LINK16 (QBX runtime) instead of the QBX LINK
make check      # test + dostest + omfcheck + cgcheck + rtcheck + linkcheck
```

* Run a single unit test: `build/host/unittest cmdline_switches`.
* Run a single DOS case: `tests/dos/run.sh build/dos bchelp`.
* Keep the DOSBox work directory for inspection: `B16_KEEP=1 tests/dos/run.sh build/dos`.

### OMF checks

`make omfcheck` runs `tests/omf/omfcheck.sh`:
1. `build/host/omftool gen` writes a two-module DOS program with `OmfWriter`.
2. Open Watcom `dmpobj` must read both modules.
3. The program is linked with `wlink`, with LINK16 and, when `ref/QBX` is present, with the QBX `LINK.EXE`. Every executable must print `Hello from BASIC-16 OMF!` in DOSBox.
4. `omftool dump`, which uses `OmfReader`, must read an Open Watcom C object and a BC 7.1 object.

`omftool dump FILE` is also handy on its own: it lists the records as BASIC-16's reader sees them.

### Code generation checks

`make cgcheck` runs `tests/cg/cgcheck.sh`. For every `tests/cg/NAME.BAS`:
1. BC16 (host build) compiles it, and `dmpobj` must read the object.
2. In DOSBox, the QBX `LINK.EXE` links the object with the QBX runtime (`ref/QBX/LIB`), and the program runs.
3. Its output must be `tests/cg/NAME.out`, recorded once from the real BC 7.1 with `tests/qbx/qbxrun.sh NAME.BAS > NAME.out`.
4. `BC16.EXE`, the DOS build run in DOSBox, must write an object identical byte for byte to the host build's.

Optional companions of `NAME.BAS`:

| File | Use |
|---|---|
| `NAME.in` | standard input of the program (for `INPUT`; `qbxrun.sh` and `cgrun.sh` use it too) |
| `NAME.opt` | BC16 switches, written with `-` (`-X`), since the host build reads `/X` as a path; record `NAME.out` with the same switches given to `qbxrun.sh` with `/` (`qbxrun.sh NAME.BAS /X`). `cgrun.sh` uses it too |
| `NAME.QBM` | a module compiled by the real BC and linked **after** `NAME` |
| `NAME.QBP` | a main module compiled by the real BC and linked **before** `NAME` |
| `NAME.con` | the program runs on the console, without redirection, and writes its results to the file `RES` |

With a `.QBM` or `.QBP`, `NAME.out` comes from the same program built with BC alone. They check that BC16 and BC objects work together: calls, COMMON, arrays (`XMODA`, `XMODB`).

Each new code generation feature comes with such a program.

`cgcheck.sh` and `rtcheck.sh` run the programs in parts at the same time, each in its own DOSBox (`tests/shards.sh`): `B16_JOBS=n` sets the number of parts (2), and `B16_ONLY="NAME ..."` runs only these programs. Build first (`make host dos rt`), then `make -j3 rtcheck cgcheck linkcheck` runs the three suites together in about 30 seconds.

The programs of a part share a directory, so each test uses its own file names. DOSBox runs with `output=overlay`: with `surface`, it crashes in the 480-line modes when SDL has no display.

A program that opens a file `FOR ISAM` runs with the `PROISAMD` TSR loaded before it and removed after it (`PROISAMD /D`). The same applies in `qbxrun.sh` and `cgrun.sh`: ISAM is not linked into the program.

`tests/cg/cgrun.sh [-k] [-r] [-l] FILE.BAS...` compiles, links and runs any programs the same way and prints their output; with `-r`, they are linked with the BASIC-16 runtime (`LINK /NOD ...,B16RT`) instead of QBX's, and with `-l` by LINK16 (`build/dos/LINK16.EXE`) instead of the QBX LINK.

`B16_LINK16=1 tests/cg/cgcheck.sh` (`make linkcheck`) runs the code generation checks with `LINK16.EXE` as the linker, under DOS. The host `link16` must then write byte-identical executables, as `BC16.EXE` must write the same objects as `bc16`.

`make rtcheck` runs `tests/rt/rtcheck.sh` with `B16_LINK16=1`: the programs named in `tests/rt/LIST` (from `tests/cg`, with their `.in`, `.opt`, `.QBM`, `.QBP`) are linked by `LINK16.EXE` with `build/rt/B16RT.LIB` and must print the same `NAME.out` as with BC's runtime. Add a program there once the [[Runtime]] has every entry point it needs. See [[Code Generation]] for how to disassemble what BC or BC16 wrote.

### QBX samples

`make samples` runs BC16 on every sample source of the QBX installation (`ref/QBX/SRC`, see [[QBX Reference]]). They are valid BC code, so BC16 must report **no unexpected error**. Only statements not supported yet are tolerated, and they are counted. These include the first construct of each sample that the code generator cannot handle yet. The objects go to a temporary directory.

### Unit tests

`tests/unit/test.h` is a tiny framework without heap or STL, so the same tests also run as `UNITTEST.EXE` under DOS. That is how 16-bit behaviour gets checked (`int` is 16 bits there). Tests register themselves:

```cpp
TEST(my_test) { CHECK(x); CHECK_INT(a, 3); CHECK_STR(s, "ABC"); }
```

Any `tests/unit/t_*.cpp` file is built automatically.

### DOS tests

Each case in `tests/dos/cases/` has the following files (8.3 names):

| File | Content |
|---|---|
| `NAME.cmd` | One DOS command line, run from `C:` where the built `.EXE` files are copied |
| `NAME.out` | Expected standard output (line endings are normalized) |
| `NAME.rc` | Optional expected exit code, `0`–`9` (`9` means 9 or more) |
| `*.bas`, `*.bi` | Input files, copied (upper-cased) next to the `.EXE` files |

`tests/dos/run.sh` generates `RUN.BAT`, runs DOSBox without a window (`SDL_VIDEODRIVER=dummy`) with `tests/dos/dosbox.conf`, and compares the results.

DOSBox behaviours the runner works around:

* DOSBox does not return the program's exit code. The batch file captures it with `IF ERRORLEVEL n GOTO ...`. A redirection on an `IF` line truncates the target file even when the condition is false, so each exit code has its own label.
* `ECHO 0>FILE` is read as a redirection of handle 0, so a space is needed before `>`.
* DOSBox upper-cases file names and command-line arguments.
* Batch labels are significant up to 8 characters only.
