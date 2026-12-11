AC6502-BASTOK
=============

`bastok` turns a BASIC program written in a text file into the tokenized program image that the AC6502 computers'
BASIC loads, and turns an image back into text. Write your BASIC in any editor, then load it on the machine from a
CompactFlash card or over XMODEM.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/crossdev/tools)** · **[Install](#install)**

It knows both BASIC keyword tables: BIOS 1.x (1.6 and earlier) and BIOS 2.x. The docs'
[BASIC in a cross-dev workflow](https://docs.ac6502.org/crossdev/basic) shows where it fits.

## Install

```
npm install -g bastok
```

It needs [Node.js](https://nodejs.org/) 18 or later. To build it from source instead:

```
git clone https://github.com/AC6502/AC6502-BASTOK.git
cd AC6502-BASTOK
npm install
npm run build
npm link        # optional: puts bastok on your PATH
```

## Usage

```
bastok [options] <path>
```

The conversion direction is chosen from the file extension: `.txt`, `.asc` and
`.bs` are tokenized; `.prg` and `.bas` are detokenized. Anything else is
sniffed — a file of printable ASCII is treated as source, otherwise as a
program image. Use `-t` / `-d` to decide for yourself.

### Tokenize

```
bastok game.txt
```

Writes `game.prg`. To pick the name and extension yourself:

```
bastok -o GAME.BAS game.txt
```

### Detokenize

```
bastok game.prg
```

Writes `game.txt`. To list to the terminal instead:

```
bastok -o - game.prg
```

### Choosing the BIOS

BIOS 2.x added keywords to BASIC, so the same text can crunch to different bytes
on 1.x and 2.x. `-b` / `--bios` says which BIOS the program is for:

- `--bios 1` (the default) — BIOS 1.x, such as 1.6 on the COB, DEV, KIM, VCS,
  PicoCalc and an ACE with the TMS9918A. It's also what the emulator runs by
  default (`6502 run`, `--vdp tms9918a`).
- `--bios 2` — BIOS 2.x, on an ACE with the AC6502-PICOVDP
  (`6502 run --vdp picovdp`).

```
bastok -b 2 game.txt              # tokenize for BIOS 2.x
bastok -b 2 -o - game.prg         # list a BIOS 2.x program
bastok -T -b 2                    # show the BIOS 2.x token table
```

The option picks the keyword table in both directions and for `--tokens`. bastok
doesn't guess the BIOS from the file, but it does warn (on stderr; `-q` silences
it) when a choice looks wrong:

- tokenizing with `--bios 1`, a line that would crunch to 2.x keywords (`VPOKE`,
  `SCREEN`, ...) on BIOS 2.x;
- tokenizing with `--bios 2`, a line that says `BRK`, which isn't a keyword on 2.x;
- listing with `--bios 1`, token bytes `$D5`–`$E3`, which only 2.x has;
- listing with `--bios 2`, a bare `SCREEN`, which was `BRK` if the program came from 1.x.

### Moving a program between 1.x and 2.x

- **A 1.x image loads on 2.x unchanged, except for `$B4`**: `BRK` lists as `SCREEN`,
  and a bare `SCREEN` is `?SYNTAX ERROR` on 2.x.
- **`BRK` in 2.x source is just letters** (a variable name), not a keyword.
- **Names that start with a 2.x keyword crunch differently.** `XVLOAD=1` is
  `X` `V` `LOAD` `=1` on 1.x but `X` `VLOAD` `=1` on 2.x, and `ONSCREEN` is `ON`
  `SCREEN` on 2.x. Watch for names containing `SCREEN`, `SCROLL`, `SPRITE`,
  `LAYER`, `PALETTE`, `VPOKE`, `VPEEK`, `VREG`, `VSYNC`, `VLOAD`, `VSTAT`, or
  `NV` followed by `SAVE`, `LOAD`, `ERASE`, `STAT` or `FIND`.
- **A 2.x image listed as 1.x** shows `{$D5}` and so on for the new keywords, and
  won't tokenize back. List it with `--bios 2`.

### Command Line Options

- `-v, --version` — Output the current version
- `-h, --help` — Display help information
- `-t, --tokenize` — Force text → tokenized binary
- `-d, --detokenize` — Force tokenized binary → text
- `-o, --output <path>` — Output file, or `-` for stdout
- `-a, --address <address>` — Program load address in hex (default: `0x0800`)
- `-H, --header` — Read / write a 2-byte load address header
- `-c, --crlf` — Emit CRLF line endings when detokenizing
- `-q, --quiet` — Suppress warnings and the summary line
- `-b, --bios <1|2>` — BIOS the image is for: `1` (1.x, e.g. 1.6) or `2` (2.x) (default: `1`)
- `-T, --tokens` — Print the token table (for `--bios`) and exit

Warnings and the "wrote N bytes" summary go to stderr, so `-o -` stays pipe-safe.

### Getting the program onto the machine

The image `bastok` produces is byte-for-byte what BASIC's `SAVE` writes, so it
can be used directly:

```
bastok game.txt -o GAME.BAS       # copy GAME.BAS to a CF card, then LOAD "GAME.BAS"
bastok game.txt -o game.prg       # send game.prg with XMODEM after a bare LOAD
```

**Load it with BASIC's `LOAD`, not by writing it straight into RAM.** The image
is only half the story: BASIC also keeps `VARTAB` (`$035F`), the pointer to the
end of the program, in its workspace. `LOAD` walks the line chain and updates it
via `BasFixChain`; a debugger, monitor or emulator that just pokes the bytes
into `$0800` does not.

If `VARTAB` is left at its post-`NEW` value of `$0802`, the program appears to
list and run correctly right up until it assigns its first variable — which is
written as a 7-byte record *on top of line 10*. The failure looks like this:

```
?UNDEF'D STATEMENT ERROR IN 90     GOTO can no longer find its target
LIST
78 FOR                             the variable table, listed as if it were a line
```

`78` is the two name bytes of the variable `N` (`$4E $00`) read as a line
number, and `FOR` is `$81`, the exponent byte of its floating-point value. If
you must inject the image directly, set `VARTAB`, `ARYTAB` (`$0361`) and
`STREND` (`$0363`) to the load address plus the file size afterwards.

## Example

`examples/guess.txt` round-trips exactly:

```
bastok examples/guess.txt        # -> examples/guess.prg
bastok -o - examples/guess.prg   # lists it back, identical to the source
```

## Library Use

```ts
import { Bastok } from 'bastok'

const bastok = new Bastok()
bastok.bios = 2                 // BIOS 2.x; the default is 1
const { buffer, warnings } = bastok.tokenize('10 VPOKE 0,65\n')
const { text } = bastok.detokenize(buffer)
```

`Tokenizer` and `Detokenizer` take the same `bios` property, and `Tokens`
exports `KEYWORDS_1`, `KEYWORDS_2`, `keywordsFor(bios)`, `tokenMax(bios)` and
`keywordForToken(token, bios)`.

## More in this repository

- **[docs/FORMAT.md](docs/FORMAT.md):** the program image's layout, the token tables of BIOS 1.x and 2.x, and
  exactly how the tokenizer crunches a line, with its limits and errors.
- **[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md):** the project's layout, keeping its keyword tables in step with the
  BIOS, releasing it, running the tests and checking `bastok` against the ROMs themselves.

To put a program on a card image, use [cffs](https://github.com/AC6502/AC6502-CFFS); to run one without hardware,
the [AC6502 Emulator](https://github.com/AC6502/AC6502-EMULATOR). [AC6502-BAS](https://github.com/AC6502/AC6502-BAS)
has BASIC listings built with this tool.

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT: see [LICENSE](https://github.com/AC6502/AC6502-BASTOK/blob/main/LICENSE).

## Credits

Inspired by `petcat` from [VICE](https://vice-emu.sourceforge.io).
