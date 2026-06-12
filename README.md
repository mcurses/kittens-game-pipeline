# kittens-game-pipeline

Asset-generation and design-system tooling for the [kittens-game](https://github.com/mcurses/kittens-game) modern TypeScript rewrite.

This repo holds the bits that produce art and design tokens for the rewrite, but that don't ship with the runtime:

- `assets/higgsfield/` — Higgsfield prompt templates (`prompts/`), reference raws (`raw/`), the locked style stack (`LOCKED-STACK.md`), and the style DNA (`STYLE-DNA.md`).
- `kittens-game-design-system/` — the design-system project (color tokens, fonts, UI kits, preview).
- `scripts/generate-asset-gemini.ts` — calls the Google Gemini 2.5 Flash Image API ("Nano Banana") to generate a single asset PNG.
- `scripts/generate-kitten-prompts.ts` — composes per-kitten Higgsfield prompts from a running rewrite game state.
- `scripts/check-css-coverage.mjs` — scans `className=` usages in the rewrite's web client and reports orphan classes.

## Relationship to the rewrite

Two of the scripts read or import from the rewrite repo:

- `scripts/check-css-coverage.mjs` expects `packages/client-web/src/` under its working directory — i.e. you run it from inside [`kittens-game`](https://github.com/mcurses/kittens-game), not from this repo.
- `scripts/generate-kitten-prompts.ts` imports `@kittens/engine/src/kittens/portraitPrompt.js`. It is designed to be run **inside the rewrite checkout** (after copying or symlinking) so the workspace import resolves.

The intended workflow:

```
~/code/
├── kittens-game/             # the rewrite (running server, web client, engine)
└── kittens-game-pipeline/    # this repo (raws, prompts, design system, generators)
```

Generated WEBP outputs land under `kittens-game/assets/exports/` (committed to the rewrite) — the raws and prompt drafts stay here.

## Usage

### Generate one asset with Gemini ("Nano Banana")

```bash
export GEMINI_API_KEY=...
bun scripts/generate-asset-gemini.ts \
  --prompt-file assets/higgsfield/prompts/building-hut.md \
  --reference ../kittens-game/assets/exports/buildings/field-m.webp \
  --out assets/higgsfield/raw/building-hut-v1.png
```

Free API key: <https://aistudio.google.com/apikey>.

### Compose Higgsfield prompts for every kitten without a unique portrait

```bash
bun scripts/generate-kitten-prompts.ts \
  --server http://localhost:3100 \
  --slot default \
  --out assets/higgsfield/queue
```

### CSS coverage check (run from the rewrite checkout)

```bash
cd ../kittens-game
node ../kittens-game-pipeline/scripts/check-css-coverage.mjs
```

## Why this is a separate repo

The pipeline is gitignored on the rewrite's `main` branch — the rewrite ships only the optimized WEBP exports, never the raws or the generator scripts. Keeping the raws + prompts in their own repo makes the rewrite's history clean while preserving the pipeline as a versioned artifact in its own right.

See the [`kittens-game-rewrite` GitHub topic](https://github.com/topics/kittens-game-rewrite) for the rest of the project group.
