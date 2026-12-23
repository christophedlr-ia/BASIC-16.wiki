# Command Line

> **Status:** implemented. BC16 compiles (see [[Code Generation]] for what), and LINK16 links (see [[Linker]], which also lists its switches).

BC16 and LINK16 accept the same command-line syntax as Microsoft's `BC` and `LINK` (QBX / PDS 7.1).

```
BC16   [switches] source [,[object] [,[listing]]] [;]
LINK16 [switches] objs [,[exe] [,[map] [,[libs]]]] [;]
```

| Element | Meaning |
|---|---|
| `,` | Separates fields. A field may be empty (`PROG,,LIST`) |
| space or `+` | Separates items inside a field (`LINK16 A+B C`) |
| `/X` or `-X` | Switch. On the Linux host build only `-` works, because `/` starts absolute paths. `/ST:4096` gives the name `ST` and the value `4096`. Names are case-insensitive. Under DOS, `/O/E` holds two switches |
| `;` | Ends the command line. Missing fields take their default values, and the rest of the line is ignored |

## BC16 switches

| Switch | Meaning |
|---|---|
| `/?` | Show the usage |
| `/E` | Error handling: allows `ON ERROR GOTO` and `RESUME label` (BC's `/E`) |
| `/V` | Event trapping (`ON event GOSUB`): an event check after every statement (BC's `/V`) |
| `/W` | Event trapping: an event check at every line number and label (BC's `/W`) |
| `/X` | Error handling with `RESUME`, `RESUME 0`, `RESUME NEXT` and `ON ERROR RESUME NEXT` too (BC's `/X`, implies `/E`) |
| `/ZA` | Print the syntax tree of each line (debugging) |
| `/ZS` | Check the syntax and the semantics only: no object file |

Other switches are accepted and ignored for now. BC16 always generates code like BC's `/O` (stand-alone program, default library `bcl71enr`).

## Defaults

| Tool | Field | Default |
|---|---|---|
| BC16 | source | extension `.BAS` added if none |
| BC16 | object | source name with `.OBJ` |
| LINK16 | objs | extension `.OBJ` added if none |
| LINK16 | exe | first object name with `.EXE` |
| LINK16 | map | none (`NUL`); with `/MAP`, the `.EXE` name with `.MAP` |
| LINK16 | libs | extension `.LIB` added if none; also searched in the `LIB` directories |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success (or `/?`) |
| 1 | Errors in the source (no object file is written), or no input given (usage is printed) |
| 2 | Fatal error (file not found, cannot write the object); for LINK16, any link error |

QBX's `BC` and `LINK` prompt for missing fields interactively, and LINK for a library it cannot find. BC16 and LINK16 do not do this yet.

The parser (`src/common/cmdline.*`) uses fixed-size buffers only: 512 characters, 8 fields, 32 items per field and 32 switches.
