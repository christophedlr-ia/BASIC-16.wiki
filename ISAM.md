# ISAM

> **Status: implemented** (step 1.16f): `isdb.c`, `isam.c`, `textcomp.c` and `isentry.asm` in `src/rt/`.

With BC 7.1, ISAM lives in a TSR (`PROISAMD`). In BASIC-16 it is in the [[Runtime]] and is linked only into the programs that use it.

**The file format is BASIC-16's own.** Microsoft's `.MDB` format and the TSR's interface are not documented, and BASIC-16 does not copy QBX's code. A program linked with our runtime therefore cannot read a database written by a QBX program, and the reverse: `OPEN` gives error 54 (*Bad file mode*). To move data, export it to a text file with a program linked with QBX's runtime.

## Behavior (observed with BC 7.1)

**Tables and columns**
- A table is opened once at a time (else error 55). At most 4 databases are open.
- Names: a letter, then letters, digits and `_`, 30 characters at most (error 81). Capitals and small letters are the same.
- The program's TYPE may have fewer columns than the table, in any order. A missing column is error 84, another type or size is error 13. `INSERT` puts spaces in the text columns that the TYPE lacks.
- A record of another size than the TYPE of `OPEN` is error 13.

**Position**
- A table opens on its first record. `SETINDEX` always goes to the first one.
- `INSERT` keeps the position. `DELETE` goes to the next record.
- After an `UPDATE` that changes the key of the current index, `RETRIEVE` still gives the record, but `MOVENEXT` and `MOVEPREVIOUS` start from where it **was**. A `DELETE` then leaves no current record (error 85) until the next move.
- Without an index, records are in the order they were inserted. Equal keys are also in that order.

**Seeks**
- Keys must have the column's type (error 13). INTEGER and LONG keys are accepted for each other, or error 6 if the value does not fit.
- An INTEGER or LONG key on a DOUBLE, CURRENCY or text column finds nothing, without an error. Write `2#` or `2@`.
- A text key is cut to the column's length. Too many keys: error 2.
- With fewer keys than columns, `SEEKEQ` finds nothing; `SEEKGE` and `SEEKGT` go to the first record with these keys or more.
- Without an index: error 87.

**Order of texts** (`TEXTCOMP` and indexes)
- Capitals and small letters are equal, trailing spaces do not count.
- Accented letters (code page 850) come with their letter: the accents only decide, from the left, when all the letters are equal.
- æ equals `ae` and ß equals `ss`. ð, ø and þ are letters of their own.
- `TEXTCOMP` compares the first 255 characters.

**Transactions**
- `OPEN FOR ISAM`, `CLOSE`, `CREATEINDEX`, `DELETEINDEX` and `DELETETABLE` commit the current transaction.
- `ROLLBACK` goes back to the last savepoint, which it removes, or to the start if there is none. The transaction goes on, also after `ROLLBACK ALL`.
- If the current record is gone after a `ROLLBACK`, the next one becomes current, or else the last one.

## File format

The file is made of 2,048-byte pages, numbered with 16 bits (128 MB at most).

| Page | Contents |
|---|---|
| 0 | `B16ISAM` and 01h; at 8 the number of pages, at 10 the first free page (each one starts with the number of the next), at 12 the number of tables, then their pages |
| table | the name (31 bytes); at 32 the size of a slot, at 34 the number of slots (LONG), at 38 the number of records (LONG), then the map, columns and indexes pages, and the number of indexes |
| columns | the TYPE description of `OPEN` ([[Code Generation]]) |
| map | page numbers of pages of page numbers: the table's data pages |
| data | the slots one after the other, across pages: a byte (1 record, 0 deleted), then the columns |
| indexes | up to 26 entries: name, number of columns, unique, directory page, columns (type, size, offset) |
| directory | the number of leaves (up to 1,023), then their pages in order |
| leaf | the number of entries (up to 511), 0, then slot numbers (LONG) in the order of the keys |

An index holds only slot numbers: keys are read from the records. Pages go through 8 to 32 buffers in DOS memory (error 89 if there is no room for 8). In a transaction, each page is copied to a temporary file of the current directory before its first change after a savepoint.

Limits and differences with QBX:
- The space of deleted records is not used again until the table is empty.
- 26 indexes per table (28 with QBX), 10 columns per index.
- There is no repair utility. A program stopped in the middle of its changes can leave a damaged file.

## Tests

`ISAM` and `ISAMxxxx` in `tests/cg` compare every rule above with BC 7.1; `ISAMBIG` checks 600 records of 724 bytes under random changes. `TEXTCOMP` checks the order of all characters.
