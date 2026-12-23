# Building and Testing

> **Status: planned.** There is no build system yet. Commands will be added when one exists.

## Toolchain

* **Open Watcom** C/C++ (`WATCOM` environment variable set to the install directory).
  * `wpp`: 16-bit C++ compiler (DOS build of the tools, large memory model)
  * `wpp386` / `owcc`: host C++ compiler (Linux build)
  * `wlink`, `wlib`: Watcom linker and librarian (used to build BASIC-16 itself)

## Testing

* Unit and integration tests run with the Linux host build.
* The DOS builds of the tools, and the programs they produce, are run in **DOSBox** / **DOSBox-X** to check real 16-bit behavior.
