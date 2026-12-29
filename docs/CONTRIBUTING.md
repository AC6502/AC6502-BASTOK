# Contributing

For anyone changing this repository's files. To install and use `bastok`, the [README](../README.md) is all you need.

## What you need

- [Node.js](https://nodejs.org/) 18 or newer. `npm install` sets up the rest.
- To check `bastok` against the ROMs: [AC6502 Emulator](https://github.com/AC6502/AC6502-EMULATOR) 3.1.1 installed
  (the `6502` command). See [Checks](#checks).

To build it and run it from the source:

```sh
npm run build
node ./dist/index.js examples/guess.txt
```

The project is laid out like this:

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
├── dist/                       # Compiled JavaScript (not committed)
├── package.json
├── tsconfig.json
├── docs/                       # The image format and the tokenizer, and this page
└── README.md
```

## Keeping in step with the BIOS

`src/Bastok/Tokens.ts` mirrors `KeywordTbl` in `AC6502-BIOS/BASIC.asm`, twice:

- `KEYWORDS_1` is the table on AC6502-BIOS branch `v1.x`, unchanged since tag `v1.6`.
  `src/test/fixtures/tokens-1.6.json` pins it; it was decoded once from `v1.6`'s `BIOS.bin`. (`KEYWORDS` and
  `TOK_MAX` are the 1.x values, as in bastok 1.0.)
- `KEYWORDS_2` is the table on `main`, unchanged since tag `v2.0`. `src/test/fixtures/tokens-2.0.json` is a copy of
  the BIOS's own `tests/fixtures/tokens.json` at `v2.0.2`, which is byte for byte what `v2.0` held and what `main`
  holds now.

Order determines the token values. If a later 2.x BIOS adds keywords:

1. **Copy the table.** Copy its `tests/fixtures/tokens.json` over `tokens-2.0.json`, and update the hash in
   `src/test/tokens.test.ts`.
2. **Update `KEYWORDS_2`** in `src/Bastok/Tokens.ts`.
3. **Add the new keywords to the corpus**, in `src/test/corpus/`.
4. **Re-capture** with `npm run capture:rom` against that ROM (see [Checks](#checks)).

## Releasing

The version lives only in `package.json` (and `package-lock.json`); the CLI reads it from there.

```sh
npm version X.Y.Z --no-git-tag-version
git commit -am "Release vX.Y.Z"
git tag vX.Y.Z
git push origin main --tags
npm publish
```

## Files you don't edit by hand

| File | Made by |
|---|---|
| `src/test/fixtures/rom-crunch.json` | `npm run capture:rom` |
| `src/test/fixtures/tokens-2.0.json` | copied from AC6502-BIOS's `tests/fixtures/tokens.json` |
| `src/test/fixtures/tokens-1.6.json` | decoded once from AC6502-BIOS `v1.6`'s `BIOS.bin`; pinned by its hash |
| `dist/` | `npm run build` |

## Checks

```sh
npm test
```

The tests need only Node. They include `src/test/rom.test.ts`, which compares `bastok` with what the ROMs themselves
crunched.

`src/test/fixtures/rom-crunch.json` records what BIOS 1.6 and 2.0.2 do with each program in `src/test/corpus/`: the
bytes from `$0800` to `VARTAB` (what `SAVE` writes) and the output of `LIST`. It is captured by typing the programs
into the emulator:

```sh
npm run capture:rom              # re-capture and write the file
npm run capture:rom -- --check   # re-capture and fail on any difference
```

The script boots BIOS 1.6 (on the TMS9918A) and 2.0.2 (on the PICOVDP) headless in the emulator it was captured on, 3.1.1,
which bundled both. It refuses any other emulator version or ROM hash, and also checks that `KeywordTbl` in each running ROM equals
`tokens-1.6.json` / `tokens-2.0.json`. `--rom1`, `--rom2` and `--port` override the ROM files and the debug port:
use them to point at ROMs built from the AC6502-BIOS tags when the installed app bundles other ones.

## Conventions

- **`bastok` reproduces the interpreter, not an improvement on it.** Typing the source in by hand gives the same
  bytes. [FORMAT.md](FORMAT.md#tokenizer-behavior) says exactly how the tokenizer crunches a line.
- US English, and the names: AC6502 (the family), A.C. Wright (the author), A.C. Wright Design (the copyright holder).

## Sending a change

Open a pull request, one change to a pull request. Say what changed and how you checked it.
