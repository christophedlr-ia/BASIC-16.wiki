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
make omfcheck   # OMF objects against dmpobj, wlink and the QBX LINK, run in DOSBox
make check      # test + dostest + omfcheck
```

* Run a single unit test: `build/host/unittest cmdline_switches`.
* Run a single DOS case: `tests/dos/run.sh build/dos bchelp`.
* Keep the DOSBox work directory for inspection: `B16_KEEP=1 tests/dos/run.sh build/dos`.

### OMF checks

`make omfcheck` runs `tests/omf/omfcheck.sh`:
1. `build/host/omftool gen` writes a two-module DOS program with `OmfWriter`.
2. Open Watcom `dmpobj` must read both modules.
3. The program is linked with `wlink` and, when `ref/QBX` is present, with the QBX `LINK.EXE`. Both executables must print `Hello from BASIC-16 OMF!` in DOSBox.
4. `omftool dump`, which uses `OmfReader`, must read an Open Watcom C object and a BC 7.1 object.

`omftool dump FILE` is also handy on its own: it lists the records as BASIC-16's reader sees them.

### QBX samples

`make samples` runs BC16 on every sample source of the QBX installation (`ref/QBX/SRC`, see [[QBX Reference]]). They are valid BC code, so BC16 must report **no unexpected error**. Only statements not supported yet are tolerated, and they are counted.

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
