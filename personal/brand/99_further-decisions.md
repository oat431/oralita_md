---
date: 2026-11-23
status: Open
tags: [branding, backlog, decisions, panomete]
---

# Further Decisions & Backlog — Panomete

> Parked after v1.2 (2026-11-23). Nothing here blocks current work — the brand is usable as-is. When an item is decided/done: tick it, note the date, and log it in [[03_style-guide]] §Versioning + [[01_brand-strategy]] decision log.

## A. Decisions to make

Current default is what's in force today. Change only if you disagree.

| # | Question | Current default | Options | Recommend |
| --- | --- | --- | --- | --- |
| A1 | Date format | CE, ISO `2026-11-23`; พ.ศ. only for Thai formal audiences | keep · BE by default | keep (engineering audience) |
| A2 | Default theme for decks shared as PDF (not presented) | dark | dark · light | light for read-only PDFs, dark for presenting |
| A3 | Animal submarks before SVGs exist | emoji placeholders (rule says no emoji as icons) | allow emoji on cover/footer only until SVGs · draw SVGs now · drop submarks from decks | allow on cover/footer only, temporary |
| A4 | Motion / animation in decks & web | not defined | none · 150–200 ms fade only | 150–200 ms fade, no slide transitions |
| A5 | daisyUI forest updates | pinned to v5.7.22 values | pin forever · re-diff each major release | pin; diff only on daisyUI major |
| A6 | Keep `DESIGN.md`? | kept as derived export | keep (sync rule) · drop (less drift risk) | keep while you use coding agents |
| A7 | Project tokens file `F:\projects\design\panomete_design_system\panomete.tokens.css` | still unitless, no light theme | hand-fix · fix the FigCraft exporter · add light/chart variables to the FigCraft collection | fix exporter + add variables |
| A8 | Logo on light backgrounds | "mete" = `#15803D` | keep · single-color black on light | keep |

- [ ] A1 · [ ] A2 · [ ] A3 · [ ] A4 · [ ] A5 · [ ] A6 · [ ] A7 · [ ] A8

## B. Backlog (build when needed)

**Assets**
- [ ] PowerPoint theme `.potx` — colors, Sarabun/JetBrains Mono, 9 slide layouts from [[06_deck-infographic]] Part A
- [ ] Golden samples: cover, big-number, compare, code slide
- [ ] Golden sample: A4 light print infographic
- [ ] "Bad" counter-example images (the AI look) next to the good ones
- [ ] 6 animal submark SVGs in Penpot (🦉🐑🐜🐷🐿️🦌), 24×24 grid, single color
- [ ] Wordmark SVG (dark / light / black) + favicon set (16/32/180/512)

**Tooling / sync**
- [ ] Update `panomete-palette-preview.html` with chart, sequential, diverging and light palettes
- [ ] Add chart + light tokens to the FigCraft `panomete` variable collection (see A7)
- [ ] Excalidraw style preset (stroke, fill, font) matching [[05_data-viz]] §6
- [ ] Optional: one tokens JSON as single source → generate CSS, DESIGN.md, .potx colors

**Spec gaps (small)**
- [ ] Table styling rules for decks/infographics (header, zebra, number alignment)
- [ ] Light-mode status colors on white (info `#00B5FF` / warning `#FFBE00` are graphics-only on light)
- [ ] Image/screenshot rule — screenshots of real UI allowed? frame style?

---

Related: [[00_README]] · [[04_design-process]] (checklist) · [[03_style-guide]] §Versioning
