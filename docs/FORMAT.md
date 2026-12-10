# The program image and the tokenizer

What `bastok` reads and writes: the layout of a tokenized program, the keyword tables of BIOS 1.x and 2.x, and
exactly how text is crunched into tokens. The [README](../README.md) says how to install and use the tool.

## File Format

A tokenized program is a raw memory image of the program area starting at
`$0800` (`PROGRAM_START`). There is **no load-address header** — `SAVE` writes
`$0800` through `VARTAB` verbatim. Each line is:

```
[next-lo][next-hi][num-lo][num-hi][tokens...][$00]
```

and the program ends with a next-pointer of `$0000`, which is included in the
file. Next-pointers are absolute addresses, so they depend on the load address;
use `-a` if you are linking for somewhere other than `$0800`. `LOAD` relinks the
chain via `BasFixChain` anyway, so a stale pointer is harmless — `bastok` warns
about mismatches rather than refusing to read the file.

`-H` prepends (or consumes) a two-byte little-endian load address, the
Commodore `.prg` convention. The BIOS does not use it; it is there for
interoperating with other tools. When detokenizing with `-H`, the address in the
header wins over `-a`.

## Tokens

Transcribed from `KeywordTbl` in `BASIC.asm`. Run `bastok --tokens` (or
`bastok -T -b 2`) for the full list.

### BIOS 1.x

85 keywords, `$80`–`$D4`:

| | | | | |
|---|---|---|---|---|
| `$80` END | `$81` FOR | `$82` NEXT | `$83` DATA | `$84` INPUT |
| `$85` DIM | `$86` READ | `$87` LET | `$88` GOTO | `$89` RUN |
| `$8A` IF | `$8B` RESTORE | `$8C` GOSUB | `$8D` RETURN | `$8E` REM |
| `$8F` STOP | `$90` ON | `$91` WAIT | `$92` LOAD | `$93` SAVE |
| `$94` DEF | `$95` POKE | `$96` PRINT | `$97` CONT | `$98` LIST |
| `$99` CLR | `$9A` NEW | `$9B` TAB | `$9C` TO | `$9D` FN |
| `$9E` SPC | `$9F` THEN | `$A0` NOT | `$A1` STEP | `$A2` AND |
| `$A3` OR | `$A4` ELSE | `$A5` SYS | `$A6` DIR | `$A7` DEL |
| `$A8` CLS | `$A9` LOCATE | `$AA` COLOR | `$AB` SOUND | `$AC` VOL |
| `$AD` TIME | `$AE` DATE | `$AF` SETTIME | `$B0` SETDATE | `$B1` NVRAM |
| `$B2` PAUSE | `$B3` BANK | `$B4` BRK | `$B5` MEM | `$B6` SGN |
| `$B7` INT | `$B8` ABS | `$B9` FRE | `$BA` POS | `$BB` SQR |
| `$BC` RND | `$BD` LOG | `$BE` EXP | `$BF` COS | `$C0` SIN |
| `$C1` TAN | `$C2` ATN | `$C3` PEEK | `$C4` LEN | `$C5` STR$ |
| `$C6` VAL | `$C7` ASC | `$C8` CHR$ | `$C9` LEFT$ | `$CA` RIGHT$ |
| `$CB` MID$ | `$CC` JOY | `$CD` INKEY | `$CE` HEX | `$CF` MIN |
| `$D0` MAX | `$D1` DISK | `$D2` BLOAD | `$D3` BSAVE | `$D4` FORMAT |

### BIOS 2.x

100 keywords, `$80`–`$E3`: the 1.x table, except that `$B4` is `SCREEN` instead of
`BRK`, plus fifteen more:

| | | | | |
|---|---|---|---|---|
| `$D5` VPOKE | `$D6` VREG | `$D7` PALETTE | `$D8` VSYNC | `$D9` VLOAD |
| `$DA` SPRITE | `$DB` SCROLL | `$DC` LAYER | `$DD` NVSAVE | `$DE` NVLOAD |
| `$DF` NVERASE | `$E0` VPEEK | `$E1` VSTAT | `$E2` NVSTAT | `$E3` NVFIND |

## Tokenizer Behavior

`bastok` is a port of `BasCrunch` / `BasMatchKeyword` / `BasStoreLine` from
`BASIC.asm`, and reproduces what the interpreter does rather than improving on
it. Typing your source in by hand gives the same bytes; the tests check that
against both ROMs (see [Checking against the ROMs](DEVELOPMENT.md#checking-against-the-roms)).

- **Case is folded** to uppercase outside of quoted strings. Text inside quotes,
  and everything after `REM`, is kept exactly as written.
- **Keywords match longest, not first.** The interpreter walks the whole keyword
  table and takes the longest hit, so `FORMAT` tokenizes as `FORMAT` (`$D4`), not
  as `FOR` (`$81`) followed by the letters `MAT`. BIOS 1.0–1.3 took the first
  match (so `FORMAT` couldn't be typed there); `bastok` follows 1.4 and later.
- **Keywords inside identifiers are tokenized.** `TOTAL=1` becomes `TO` (`$9C`)
  plus `TAL=1`, the classic MS BASIC hazard, even with longest match. Avoid
  variable names that contain keywords.
- **Spaces are preserved** as typed — this BASIC does not squeeze them out.
- **Lines are stored in numeric order** regardless of their order in the file.
  A repeated line number replaces the earlier line, and a bare line number with
  no statement deletes it, exactly as retyping would.
- **Blank lines are skipped.** Lines without a line number are an error; a
  program file cannot hold immediate-mode statements.

### Limits and errors

- Source lines are capped at 200 characters (`BAS_LINBUF_MAX`) and tokenized
  payloads at 250 bytes (`BAS_TOKBUF_MAX`).
- ``@ & [ ] { } | \ ` ~`` are rejected — `BasValidPunct` does not accept them.
- Only printable ASCII `$20`–`$7E` may appear in source; tabs are an error,
  since the machine's line editor cannot accept one.
- A program that would run past the top of program RAM (`$8000`) is written,
  but warned about.

Detokenizing a byte in `$80`–`$FF` that is not a valid token emits `{$xx}` and a
warning. Such a file will not tokenize back — `{` and `}` are illegal input.
