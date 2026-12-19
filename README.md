# Identity Studies — Brand & Logo Showcase

Interactive showcase consolidating **6 brand directions** and **24 concepts** for an AI/ML olympiad platform:

- **ML Medal** *(New)* — Olympic medal emblem & interlocked `ml.` monogram (`M01`–`M03`), typographic wordmarks (`Gold Podium`, `Cobalt Mark`, `Ring Link`), `Podium Champ` wildcard (`X00`), and studio application mockup
- **MLTrials** *(PK)* — Timed qualifiers & head-to-head trial concepts (`10`–`12`, `X04`) + studio mockup
- **FoldRank** — Cross-validation & podium rankings (`01`–`03`, `X01`) + event pass mockup
- **HiddenSet** — Blind private test evaluation (`04`–`06`, `X02`) + studio mockup
- **BlindSplit** — Public/private holdout split (`07`–`09`, `X03`) + studio mockup
- **MLJudge** — Automated ML online judge (`13`–`15`, `X05`) + studio mockup

## Features

- **Views:** `All`, `Symbol`, `Wordmark`, `Pair`, `Sizes` (`16 · 32 · 48 px`), and `Wildcards`
- **Color Modes:** `Color`, `Night`, `Black`, and `Reverse` + `System / Light / Dark` UI theme
- **Shortlist & Share:** Pick favorites and copy a shareable `#picks=...` URL
- **Inspect & Export:** Open any card to inspect parts, switch color palettes, and download SVG/image assets

## Structure

```text
.
├── .gitignore
├── .nojekyll
├── index.html
├── README.md
└── assets/
    ├── studies-data.js
    ├── medal/
    │   ├── m01-{color,night,black,reverse,wordmark}.svg
    │   ├── m02-{color,night,wordmark}.svg
    │   └── m03-{color,night,black,reverse,wordmark}.svg
    ├── {X00..X05}-*.{jpg,png}
    └── *-concept.{jpg,png}
```
