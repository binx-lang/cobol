# cobol

Mainframe data for [BinX](https://github.com/binx-lang/compiler): read and write the records COBOL programs keep on IBM mainframes, as they are. Text in EBCDIC (code page 037), packed decimals (`COMP-3`), big-endian binary numbers (`COMP`), zoned decimals (`DISPLAY` digits), and copybooks, the COBOL description of a record.

It's plain BinX on top of the standard library: no C code, the same overflow and bounds checks as your own code, and only the functions you call end up in your program.

```sh
binx add github.com/binx-packages/cobol
```

```
import cobol
import fs

fn main() {
  match report("customers.dat") {
    ok -> {}
    err(e) -> print("error: {e.message}")
  }
}

fn report(path: String) -> ! {
  let layout = cobol.copybook(fs.read("customer.cpy")?)?
  let name = layout.field("CUST-NAME")?
  let balance = layout.field("BALANCE")?
  let f = fs.open(path)?
  while true {
    let rec = match f.read_block(layout.size)? {
      some(r) -> r
      none -> break
    }
    print("{cobol.text(rec, name)}: {cobol.number(rec, balance)}")    // Émile Tremblay: -123.45
  }
  f.close()?
}
```

`bench/totals_cores.bx` is the same job on every CPU core: one process per core totals its own part of the file (`file.seek`, `os.cores()`), 0.10 s for the 2 GB file on 8 cores.

`examples/account.bx` reads a sample record (`testdata/account.bin`) with its copybook and prints every field: `cd examples && binx run account.bx`.

## Copybooks

`cobol.copybook(text)` reads a record layout and gives a `Layout`: its fields in order and its size in bytes. `layout.field(name)` finds a field (any case); its error lists the fields there are.

```
       01  CUSTOMER-RECORD.
           05  CUST-ID        PIC X(10).
           05  BALANCE        PIC S9(13)V99 COMP-3.
           05  TX-COUNT       PIC S9(9)   COMP.
           05  REC-TYPE       PIC X.
           05  FILLER         PIC X(77).
```

| Supported | |
|---|---|
| Level numbers | `01` to `49` and `77`. Groups (no `PIC`) just hold their fields; `88` condition names and `66` are skipped |
| Pictures | `X`, `A` (text), `9`, `S` (signed), `V` (the decimal point), with repeats: `X(10)`, `S9(13)V99`, `99V9` |
| Usages | `DISPLAY` (the default), `COMP-3` / `PACKED-DECIMAL`, `COMP` / `COMP-4` / `COMP-5` / `BINARY` |
| Layout | Fixed format (sequence numbers in columns 1-6, `*` or `/` comments in column 7, nothing after column 72) and free format (`*>` comments). `VALUE` clauses are ignored, `FILLER` takes its room but isn't listed |
| Not yet | `OCCURS`, `REDEFINES`, `SIGN SEPARATE`, `COMP-1`/`COMP-2` floats, edited pictures (`Z`, `.`, `$`): each gives an error that names it |

Reading a field from a record (`Bytes`):

| Function | Gives |
|---|---|
| `cobol.text(rec, f)` | `String`: EBCDIC to text, without the spaces that pad it |
| `cobol.number(rec, f)` | `Decimal`: the exact value, decimal point included (`PIC S9(5)V99` of `-123.45`) |
| `cobol.integer(rec, f)` | `Int`: the digits as a whole number, ignoring the decimal point (`-12345`) |

A `Field` has `name`, `offset`, `size`, `numeric`, `usage` (`Display`, `Packed` or `Binary`), `digits`, `scale` (digits after `V`) and `signed`.

## Field formats directly

For a known layout, or the fastest loops, read the bytes yourself: `at` is where the field starts, `size` its length in bytes.

| Function | |
|---|---|
| `cobol.packed(b, at, size) -> Int` | A packed decimal (`COMP-3`): two digits a byte, the last half-byte the sign (C or F positive, D negative) |
| `cobol.binary(b, at, size) -> Int` | A signed big-endian binary number (`COMP`), 1 to 8 bytes |
| `cobol.unsigned(b, at, size) -> Int` | An unsigned one (a `PIC 9(n) COMP` without `S`) |
| `cobol.zoned(b, at, size) -> Int` | A zoned decimal: EBCDIC digits, the sign in the last byte's zone |
| `cobol.packed_ok(...)`, `cobol.zoned_ok(...)` | `Bool`: whether the bytes hold a valid number, to check before reading |
| `cobol.amount(n, scale) -> Decimal` | Puts the decimal point back: `amount(1234567, 2)` is `12345.67` |
| `cobol.from_ebcdic(b) -> String` | EBCDIC bytes as text (every byte is a character) |
| `cobol.to_ebcdic(text) -> Bytes?` | Text as EBCDIC; `none` if a character isn't in code page 037 (`é` is, `€` isn't) |
| `cobol.ebcdic_char(byte)`, `cobol.ebcdic_byte(char)` | One byte to its character's Unicode number (0 to 255), and back |
| `cobol.to_packed(value, size) -> Bytes?` | A number as a packed decimal; `none` if it doesn't fit |
| `cobol.to_binary(value, size) -> Bytes?` | A number as a big-endian binary number; `none` if it doesn't fit |

**Bad data stops the program**, as on a mainframe (its "data exception", S0C7): a packed or zoned number with a digit that isn't 0-9, or without a sign, never turns into a wrong total. The message says where: `bad packed decimal: a digit isn't 0-9`, at the line that read it. Check a field first with `packed_ok` or `zoned_ok` to skip or report bad records instead.

## Speed

On a 2 GB file of 21.5 million records like the copybook above (EBCDIC text, `COMP-3` balances, big-endian counts), totalling every record takes 0.32 s in BinX with this package and every check on, and 10.84 s in GnuCOBOL (34 times longer), on an Apple M1, with the same totals. Hand-written C takes 0.25 s, Rust 0.24 s; BinX tuned like Rust (`bench/totals_tuned.bx`: field positions in the code and `@unchecked(overflow)` on one function, bounds still checked) takes 0.25 s. On all 8 cores (`bench/totals_cores.bx`) it takes 0.09 s. See `bench/` here and [bench/cobol](https://github.com/binx-lang/compiler/tree/main/bench/cobol) in the compiler.

## Tests

```sh
binx test --coverage
```

Every line of the package is run by its tests (100%).

## License

Apache License, Version 2.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE).
