# Type

Feno serves its own fonts (`decisions.md`, 7 November 2026): two variable files in `public/fonts`, both under the SIL Open Font License, precached with the app so they are there without signal. Google Fonts is no longer used anywhere.

## The faces

| Role | Family | Weights served | File | Token |
| --- | --- | --- | --- | --- |
| Display: headings, the wordmark, the hero number, numbers on tiles | **Bricolage Grotesque** | 500 to 700, optical size 96 | `public/fonts/bricolage-grotesque-latin.woff2` (77 KB) | `--font-display` |
| Body: everything else | **Source Sans 3** | 400 to 700 | `public/fonts/source-sans-3-latin.woff2` (29 KB) | `--font-body` |

Both are latin subsets, which cover every letter Afrikaans uses (ê, ë, ô, û, ’) and the degree sign. Fallbacks are the phone's own sans. `@font-face` is written into `src/tokens.css` from `tokens.json` → `$extensions.feno.fonts`, with `font-display: swap`, so text shows at once in the fallback and swaps when the file is read.

## The scale

The sizes and weights are tokens since 16 November 2026 (`decisions.md`): `font.size` in `tokens.json`, in rem of the 16 px body, written to `src/tokens.css` as `--text-<name>`, and `font.weight` as `--weight-regular` (400), `--weight-semibold` (600) and `--weight-bold` (700). A size is named for where it is used, not for how big it is. Nothing on a screen a grower taps is smaller than `--text-bar` (the pill bar's labels).

| Element | Token | Size | Weight | Face | Notes |
| --- | --- | --- | --- | --- | --- |
| Hero number | `--text-hero` | 2.6 rem | bold | display | Letter-spacing −0.01 em, tabular figures; its unit at `--text-body` beside it |
| Weather temperature | `--text-temperature` | 2.4 rem | bold | display | |
| h1 | `--text-h1` | 1.7 rem | bold | display | Balanced wrapping, letter-spacing −0.01 em |
| Tile and stat numbers | `--text-tile` | 1.5 rem | bold | display | Tabular figures |
| h2 | `--text-h2` | 1.15 rem | bold | display | |
| Wordmark in the header | | 22 px tall | 800 | display (as an SVG) | `logo.md` |
| h3, buttons | `--text-body` | 1 rem | bold | body | Field labels are bold at 0.95 rem |
| Body | `--text-body` | 1 rem / 1.5 | regular | body | Inputs 17 px, so iOS does not zoom |
| Meta | `--text-meta` | 0.9 rem | regular | body | In `muted` |
| Hints | `--text-hint` | 0.88 rem | regular | body | In `muted` |
| Eyebrow | `--text-eyebrow` | 0.78 rem | bold | body | Upper case, letter-spacing 0.06 em |
| Pill bar labels | `--text-bar` | 0.72 rem | bold | body | |

## Rules

- Headings are `--weight-bold` in the display face; nothing else is. Weight carries the hierarchy, not colour.
- Numbers that line up (tables, stat rows, the hero) use tabular figures.
- Afrikaans runs about 30 percent longer: a label is checked at 360 px in Afrikaans before it ships (`e2e/brand.spec.ts` does this for the pill bar).
- No italics in the interface. Emphasis is 600 or 700 weight.
- No text smaller than `--text-bar` (0.72 rem), and that only on the bar. Legal text (the privacy policy) is body size.

## Changing a size or a weight

Change the value in `tokens.json` → `font.size` or `font.weight` and run `npm run tokens`. A new size is a new token named for its use, and a rule in `src/styles.css` must read it: the token test fails when a size or weight is defined and never used, or used and never defined.

## Changing a face

Pick an OFL face, add its latin woff2 and licence to `public/fonts`, list it under `$extensions.feno.fonts` and change `font.display` or `font.body` in `tokens.json`, run `npm run tokens`. `scripts/fonts.test.mjs` checks the files exist and are precached. The privacy policy does not change (Feno serves the file; no third party learns anything).
