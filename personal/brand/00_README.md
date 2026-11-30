---
date: 2026-11-23
version: "1.2"
status: Locked
tags: [branding, readme, ai-instructions, panomete, locked]
---

# Panomete Brand — READ ME FIRST

> **For AI agents and for me.** Read this file before making any Panomete deck, infographic, chart, diagram, page or document. It tells you which files to read, which one wins on conflict, and the rules that must never break.

## 1. Which files to read

| You are making… | Read (in order) |
| --- | --- |
| **Deck / slides** | this file → [[06_deck-infographic]] Part A → [[03_style-guide]] §3–4, §9 → [[05_data-viz]] if charts/diagrams |
| **Infographic / social image / OG image** | this file → [[06_deck-infographic]] Part B → [[03_style-guide]] §3–5 → [[05_data-viz]] |
| **Chart or diagram only** | this file → [[05_data-viz]] |
| **Web page / dashboard (code)** | this file → `DESIGN.md` + `panomete.tokens.css` → [[03_style-guide]] §9 → daisyUI skill |
| **Copy / text only** | this file → [[03_style-guide]] §5 (voice + Thai/bilingual) |
| Quick lookup | [[04_design-process]] "No Second-Guessing" card |

Background only (don't need for production): [[01_brand-strategy]] (why), [[02_visual-identity]] (full color specs incl. RGB/CMYK/OKLCH), `COMPONENT-INVENTORY.md` (FigCraft library), `panomete-palette-preview.html`, [[99_further-decisions]] (open questions + backlog — not rules).

## 2. Precedence (when files disagree)

1. **This file's hard rules** (§3)
2. [[03_style-guide]] — authority for every token value (color, type, spacing, radii)
3. [[05_data-viz]] — authority for chart/diagram usage · [[06_deck-infographic]] — authority for layouts
4. `panomete.tokens.css`, `DESIGN.md`, the 04 card — derived copies; if they differ from 03, **03 is right** (flag the drift)
5. [[02_visual-identity]], [[01_brand-strategy]] — rationale

## 3. Hard rules (never break)

**Color**
1. Dark by default: background `#1B1717`, text `#CAC9C9`. Print and A4 handouts are light (`#FDFBFB` bg, `#1B1717` text).
2. Brand green `#1FB854` covers **≤ 10%** of any slide/screen — titles, one highlight, the focus item.
3. On light backgrounds brand green is **`#15803D`** (primary-ink). Never `#1FB854` on white (2.61:1).
4. Never white text on `#1FB854` — use black.
5. Charts use `chart-1..6` (`#1FB854 #5AA9E6 #E0A23B #8B7CF6 #F4A6C6 #8C8F8E`) in order — **never** primary/secondary/accent as separate series. Light bg → `chart-light-1..6`.
6. Green ≠ good. Success/warning/error always carry an icon or word, never color alone.
7. No colors outside the palette. Need a new state? Use a status token.

**Type**
8. Two fonts only: **Sarabun** (everything) + **JetBrains Mono** (code, numbers in data, ports, IDs, page numbers).
9. Decks: body **≥ 24 pt / 48 px**, titles 36 pt / 72 px. Never use the UI scale (14 px) on slides.
10. Thai text: line-height ≥ 1.5 headings / 1.7 body, **no negative letter-spacing**, emphasis by weight not italic.

**Layout & content**
11. One idea per slide; one message per infographic. Titles are assertions, not topics.
12. Every number needs a source line ("Source: …, YYYY-MM-DD").
13. Flat: radius 1rem boxes, 1px borders, **no shadows, no gradients**.
14. Voice: short, direct, technical. No "unleash / empower / transform / revolutionize", no "สุดปัง".

## 4. Anti-patterns — reject these on sight

These are the default "AI look". If the output has any of them, it is not Panomete.

| ✗ Don't | ✓ Do instead |
| --- | --- |
| Gradients (backgrounds, text, buttons) | flat `base-100` / `base-200` |
| Glow, neon, glassmorphism, blur panels, drop shadows | 1px `base-300` border or just spacing |
| Emoji used as icons (🚀 ✅ 💡) | Lucide outline icons, 1.5 px stroke |
| Stock photos, 3D renders, AI illustrations, isometric people | data viz, diagrams, code, type |
| Every element in its own rounded card | group by spacing; boxes only for code and real containers |
| Rainbow charts, pie with many slices, 3D charts, dual axes | highlight one series green, rest gray |
| Centered paragraphs and bullet lists | left-aligned text; center only cover title / hero number |
| Big all-caps headings with wide tracking | Sarabun 700, sentence case |
| Hype titles ("Unlocking the Power of…") | assertion titles ("Caching cut p95 by 40%") |
| Green everywhere as "brand feel" | green ≤ 10%, for focus |
| "Thank you! Questions?" slide | closing slide with takeaways + next step |
| Thai text squeezed at 1.2 line-height | Thai LH 1.5 / 1.7 |

## 5. Golden samples

Match these before inventing anything. HTML source is reusable as a template.

| Sample | Files |
| --- | --- |
| Deck chart slide (dark, 1920 × 1080) | `assets/samples/deck-chart-slide.html` · `.png` |
| Social infographic (dark, 1080 × 1350) | `assets/samples/infographic-social.html` · `.png` |

## 6. Self-check before delivering

- [ ] Right files read for this surface (§1)
- [ ] All 14 hard rules hold; none of the §4 anti-patterns present
- [ ] Contrast: text ≥ 4.5:1, large text/graphics ≥ 3:1 (token pairs in 03 are pre-verified — don't invent pairs)
- [ ] Thai rendered and checked (no clipped tone marks, no mid-word breaks)
- [ ] Compared against the golden sample for the surface

---

Owner: Panomete (`flowero`) · Version 1.2 · 2026-11-23 · changelog in [[03_style-guide]] §Versioning
