# Developing bastok

Building and testing `bastok`, checking it against the ROMs, releasing it, and keeping its keyword tables in step
with the BIOS. The [README](../README.md) says how to install and use the tool.

## Run in Development Mode

```
npm run build
node ./dist/index.js examples/guess.txt
```

## Tests

```
npm test
```

The tests need only Node. They include `src/test/rom.test.ts`, which compares
bastok with what the ROMs themselves crunched (next section).

## Checking against the ROMs

`src/test/fixtures/rom-crunch.json` records what BIOS 1.6 and 2.0.2 do with each
program in `src/test/corpus/`: the bytes from `$0800` to `VARTAB` (what `SAVE`
writes) and the output of `LIST`. It is captured by typing the programs into the
emulator:

```
npm run capture:rom              # re-capture and write the file
npm run capture:rom -- --check   # re-capture and fail on any difference
```

This needs [AC6502 Emulator](https://github.com/AC6502/AC6502-EMULATOR) 3.1.1
installed (the `6502` command). The script boots its bundled `BIOS.bin` (1.6, on the
TMS9918A) and `BIOS2.bin` (2.0.2, on the PICOVDP) headless, refuses any other
emulator version or ROM hash, and also checks that `KeywordTbl` in each running
ROM equals `tokens-1.6.json` / `tokens-2.0.json`. `--rom1`, `--rom2` and `--port`
override the ROM files and the debug port — use them to point at ROMs built from
the AC6502-BIOS tags when the installed app still bundles older ones.

## Release Build

The version lives only in `package.json` (and `package-lock.json`); the CLI reads it
from there.

```
npm version X.Y.Z --no-git-tag-version
git commit -am "Release vX.Y.Z"
git tag vX.Y.Z
git push origin main --tags
npm publish
```

## Project Structure

```
bastok/
├── src/
│   ├── index.ts                # CLI entry point
│   ├── Bastok/
│   │   ├── Bastok.ts           # File-level facade, direction detection
│   │   ├── Tokenizer.ts        # Text -> program image (port of BasCrunch)
│   │   ├── Detokenizer.ts      # Program image -> text (port of BasCmdList)
│   │   ├── Tokens.ts           # Keyword tables (1.x and 2.x), from BASIC.asm
│   │   └── Errors.ts           # BastokError
│   └── test/                   # Behavior, table, CLI and ROM tests
│       ├── corpus/             # Programs typed into the ROMs
│       └── fixtures/           # Pinned token tables, ROM captures
├── scripts/
│   └── capture-rom.mjs         # npm run capture:rom
├── examples/                   # Sample BASIC programs
├── dist/                       # Compiled JavaScript
├── package.json
├── tsconfig.json
├── docs/                       # The image format, the tokenizer, and this page
└── README.md
```

## Keeping in sync with the BIOS

`src/Bastok/Tokens.ts` mirrors `KeywordTbl` in `AC6502-BIOS/BASIC.asm`, twice:

- `KEYWORDS_1` is the table on AC6502-BIOS branch `v1.x`, final at tag `v1.6` (the
  last 1.x release). `src/test/fixtures/tokens-1.6.json` pins it; it was decoded
  once from `v1.6`'s `BIOS.bin`. (`KEYWORDS` and `TOK_MAX` are the 1.x values,
  as in bastok 1.0.)
- `KEYWORDS_2` is the table on `main`, at tag `v2.0.2`.
  `src/test/fixtures/tokens-2.0.json` is a copy of the BIOS's own
  `tests/fixtures/tokens.json` at `v2.0.2`, which is byte for byte what `v2.0`
  held: the 2.0.x point releases fix `Kernal.asm` and `BasCmdColor`, leaving
  `KeywordTbl` where it was.

Order determines the token values. If a later 2.x BIOS adds keywords: copy its
`tests/fixtures/tokens.json` over `tokens-2.0.json` (and update the hash in
`src/test/tokens.test.ts`), update `KEYWORDS_2`, add the new keywords to the
corpus, and run `npm run capture:rom` against that ROM.
