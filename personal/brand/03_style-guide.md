---
date: 2026-08-25
updated: 2026-11-23
version: "1.2"
status: Locked
tags: [branding, style-guide, ci-manual, panomete, locked]
---

# Panomete Style Guide (CI Manual)

> Phase 3 of [[00_brand-roadmap]]. **Status: LOCKED 2026-08-25 · v1.1 fixes + v1.2 additions 2026-11-23.** Start at [[00_README]]. Turns strategy ([[01_brand-strategy]]) + identity ([[02_visual-identity]]) into ONE reference anyone can follow without asking a designer. This is the document you open before starting any Panomete surface.

---

## 0. Cover & Intro

| Field | Value |
| --- | --- |
| **Brand** | Panomete |
| **Version** | 1.2 |
| **Date** | 2026-08-25 (v1.1 + v1.2: 2026-11-23) |
| **Owner** | Panomete (`flowero`) |
| **Mission** | Build a personal design system so every project ships with zero visual deliberation. |
| **Scope** | All surfaces under `*.panomete.com`, all knowledge-base decks, all project documentation. |
| **Who must follow** | Myself, and any tool/agent building Panomete surfaces. |

---

## 1. Brand Foundation

**Positioning:** For a software engineer who builds personal projects and knowledge decks, Panomete is the personal design system that eliminates visual second-guessing. Unlike ad-hoc per-project styling, every surface uses one locked token system.

**Personality:** Technical / Confident / Understated

**Emotion:** Confidence — "this person knows what they're doing"

**Voice:** Short, direct, no hype. Technical terms where precise. "Deploy", "configure", "verify" — never "unleash", "empower", "transform".

---

## 2. Logo Usage

### Primary Wordmark

```
"Panomete" in Sarabun 700, letter-spacing -0.02em
"Pano" = base-content (#CAC9C9)  |  "mete" = primary (#1FB854)
```

**Rules:**
- Clearspace = height of "P" on all sides
- Minimum size: 120px digital / 30mm print
- Approved backgrounds: base-100 (dark) or white/light
- Variants: full color · reversed · single black
- Reversed (on light): "Pano" `#1B1717` + "mete" `#15803D` (`primary-ink`). Never `#1FB854` on white (2.61:1).

**Don'ts:** ✗ no stretch · ✗ no rotate · ✗ no drop shadow · ✗ no recolor outside palette · ✗ no outline/stroke · ✗ no rebuilding the two-tone split

### Animal Submarks (per-project)

| Service | Code Name | Animal |
| --- | --- | --- |
| Blog | Cute Gufo | 🦉 |
| URL Shortener | Fluffy Mouton | 🐑 |
| Todo List | Tiny Mchwa | 🐜 |
| Ledger | Big Schwein | 🐷 |
| Cookbook | Shy Ardilla | 🐿️ |
| Hora | White Jelen | 🦌 |

Format: vector SVG on 24×24 grid, single-color, on neutral (#19362D) tile. Draw in Penpot.

---

## 3. Color

### Brand Colors (3 tiers)

| Tier | Token | HEX | RGB | CMYK | Usage |
| --- | --- | --- | --- | --- | --- |
| Primary | `primary` | `#1FB854` | 31, 184, 84 | 83, 0, 54, 28 | Brand carrier, CTAs, active states |
| Secondary | `secondary` | `#1EB88E` | 30, 184, 142 | 84, 0, 23, 28 | Accents, highlights |
| Accent | `accent` | `#1FB8AB` | 31, 184, 171 | 83, 0, 7, 28 | Secondary accent |
| Primary-ink | `primary-ink` | `#15803D` | 21, 128, 61 | 84, 0, 52, 50 | Brand green on **light** backgrounds only (5.02:1 on white) |

> ⚠️ Primary / secondary / accent have the same lightness (1.02–1.03:1 between them). They are UI accents — **never use them to tell data apart.** Use the chart palette.

### Neutral / Surface

| Token | HEX | RGB | CMYK | Usage |
| --- | --- | --- | --- | --- |
| `base-100` | `#1B1717` | 27, 23, 23 | 0, 15, 15, 89 | Page background |
| `base-200` | `#161212` | 22, 18, 18 | 0, 18, 18, 91 | Elevated surface |
| `base-300` | `#110D0D` | 17, 13, 13 | 0, 24, 24, 93 | Borders / depth |
| `base-content` | `#CAC9C9` | 202, 201, 201 | 0, 0, 0, 21 | Body text on base |
| `neutral` | `#19362D` | 25, 54, 45 | 54, 0, 17, 79 | Unsaturated UI panels |
| `neutral-content` | `#CDD3D1` | 205, 211, 209 | 3, 0, 1, 17 | Text on neutral |

### Light Surfaces (print, handouts, light decks)

Same warm hue as the dark bases (OKLCH h ≈ 18). Use only where [[06_deck-infographic]] calls for light (print is always light).

| Token | HEX | Role | Contrast with `#1B1717` text |
| --- | --- | --- | --- |
| `light-base-100` | `#FDFBFB` | page background | 17.24:1 |
| `light-base-200` | `#F5F3F3` | elevated surface / code box | 16.08:1 |
| `light-base-300` | `#E7E3E3` | borders / dividers | 13.96:1 |
| `light-base-content` | `#1B1717` | text (= dark base-100) | — |
| `light-neutral` | `#DBECE6` | tinted panel (text `#19362D`, 10.67:1) | — |

On light surfaces: brand green = `primary-ink` `#15803D` (4.54–5.02:1) · caption = text @ 70% (6.5:1) · charts = `chart-light-1..6` ([[05_data-viz]]).

### Status Colors

| Token | HEX | Content | Contrast | WCAG |
| --- | --- | --- | --- | --- |
| `info` | `#00B5FF` | black | 9.05:1 | AAA ✓ |
| `success` | `#00A96E` | black | 6.90:1 | AA ✓ |
| `warning` | `#FFBE00` | black | 12.62:1 | AAA ✓ |
| `error` | `#FF5861` | black | 6.82:1 | AA ✓ |

### Usage Ratio

```
60% base backgrounds  ·  30% surfaces + text  ·  ≤10% brand green + secondary/accent
```

### Green ≠ "good"

`primary` and `success` are close (1.17:1). Success always carries a ✓ icon or text label. Never use `primary` to mean "positive" in charts or infographics — primary = brand / focus.

### Chart Palette (data-viz, categorical — dark backgrounds)

| Order | Token | HEX | Contrast on base-100 | Name |
| --- | --- | --- | --- | --- |
| 1 | `chart-1` | `#1FB854` | 6.81:1 | green (= primary) |
| 2 | `chart-2` | `#5AA9E6` | 6.98:1 | sky |
| 3 | `chart-3` | `#E0A23B` | 7.96:1 | amber |
| 4 | `chart-4` | `#8B7CF6` | 5.34:1 | violet |
| 5 | `chart-5` | `#F4A6C6` | 9.41:1 | pink |
| 6 | `chart-6` | `#8C8F8E` | 5.45:1 | gray (= "other" / de-emphasis) |

- **Always assign in this order.** One series = `chart-1` only.
- **Highlight pattern (default for Understated):** the one series that matters = `chart-1`, every other series = `chart-6` gray.
- **Max 6 series.** More than 6 → merge the tail into "Other" (`chart-6`).
- **Never use `secondary` / `accent` as data series** — they share luminance with primary (1.02–1.03:1) and read as one green.
- **Never use status colors as series** unless the data literally *is* status (pass/warn/fail).
- **Label directly** (end-of-line / on-bar labels) instead of a legend where possible. Never encode meaning by color alone.
- **Grayscale / print:** the categorical colors are hue-separated, not lightness-separated (L* 59–71). For single-color print, use direct labels or patterns.
- Verified: all ≥ 5.3:1 on `#1B1717`; minimum pairwise ΔE ≈ 19 under simulated deuteranopia (Machado 2009) — distinguishable, but direct labels still required.
- Tuned for **dark backgrounds**. Light backgrounds use `chart-light-1..6`: `#15803D` · `#3B8BC6` · `#B37B03` · `#8576EF` · `#66305E` · `#858786` — sequential/diverging ramps and chart anatomy in [[05_data-viz]].

### CSS Variables (daisyUI v5)

**Theme name is `panomete`** — always `data-theme="panomete"` with the block below. `data-theme="forest"` is only an acceptable fallback when you cannot add custom CSS (same colors/radii, but no `primary-ink` or chart tokens).

```css
[data-theme="panomete"] {
  --color-primary: #1FB854;
  --color-primary-content: #000000;
  --color-secondary: #1EB88E;
  --color-secondary-content: #000C07;
  --color-accent: #1FB8AB;
  --color-accent-content: #010C0B;
  --color-neutral: #19362D;
  --color-neutral-content: #CDD3D1;
  --color-base-100: #1B1717;
  --color-base-200: #161212;
  --color-base-300: #110D0D;
  --color-base-content: #CAC9C9;
  --color-info: #00B5FF;
  --color-info-content: #000000;
  --color-success: #00A96E;
  --color-success-content: #000000;
  --color-warning: #FFBE00;
  --color-warning-content: #000000;
  --color-error: #FF5861;
  --color-error-content: #000000;
  --radius-selector: 1rem;
  --radius-field: 2rem;
  --radius-box: 1rem;
  --border: 1px;
  --depth: 0;

  /* Panomete extensions (not daisyUI tokens) */
  --color-primary-ink: #15803D;   /* brand green on light backgrounds */
  --chart-1: #1FB854;
  --chart-2: #5AA9E6;
  --chart-3: #E0A23B;
  --chart-4: #8B7CF6;
  --chart-5: #F4A6C6;
  --chart-6: #8C8F8E;
  /* light surfaces + light charts: see panomete.tokens.css [data-theme="panomete-light"] */
}
```

---

## 4. Typography

**UI / web scale** (dashboards, docs). Decks use the larger scale in §9.

| Use | Font | Weight | Size | LH Latin | LH Thai | Tracking (Latin only) | Color |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H1 | Sarabun | 700 | 28px | 1.2 | 1.5 | -0.02em | primary |
| H2 | Sarabun | 600 | 21px | 1.3 | 1.5 | 0 | base-content |
| H3 | Sarabun | 600 | 17px | 1.4 | 1.6 | 0 | base-content |
| Body | Sarabun | 400 | 14px | 1.6 | 1.7 | 0 | base-content |
| Caption | Sarabun | 400 | 12px | 1.5 | 1.7 | 0 | base-content @ 70% |
| Mono | JetBrains Mono | 500 | 14px | 1.5 | — | 0 | secondary |

**Thai rules:** use the Thai LH whenever a block contains Thai (mixed counts as Thai) · never negative tracking on Thai (`-0.02em` = Latin headings + wordmark only) · emphasis = weight, not italic.

**Fallback stacks:**
```css
font-family: 'Sarabun', system-ui, -apple-system, sans-serif;
font-family: 'JetBrains Mono', 'SF Mono', monospace;
```

**Loading:**
```html
<link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
```

**Licenses:** Both OFL (Sila Open Font License) — web/desktop/app/print.

**Do:** ✓ use real weights (400/600/700) · ✓ use mono for code, ports, endpoints, status IDs
**Don't:** ✗ fake bold (browser-synthesized) · ✗ use decorative fonts · ✗ mix more than 2 families

---

## 5. Voice & Tone

| Do say | Don't say |
| --- | --- |
| short, direct sentences | corporate filler |
| active verbs | hype without proof |
| technical terms where precise | decorative adjectives |
| "deploy", "configure", "verify" | "unleash", "empower", "transform" |

**Tone by context:** Status page = terse, data-first · Presentation = slightly more narrative, still technical · Error message = clear cause + action, no blame.

### Writing in Thai / bilingual

| Topic | Rule |
| --- | --- |
| Language mix | Thai sentences may keep English tech terms in Latin script (`deploy`, `API`, `Docker`) — don't transliterate (ไม่เขียน "ดีพลอย"). Product/code names never translated. |
| Spacing | One space between Thai and Latin/number runs: "ใช้ Docker 3 ตัว". Thai has no full stops; use a space between clauses. |
| Dates | **Default CE, ISO in data:** `2026-11-23`. Prose: "23 Nov 2026" / "23 พ.ย. 2026". Use BE (พ.ศ. 2569) only for Thai formal/official audiences — and then label it "พ.ศ.". Never mix CE and BE in one document. |
| Numbers | Arabic digits only (no Thai digits ๑๒๓). Thousands separator comma: `12,450`. Units with a space: `42 ms`, `3.2 GB`, `120 บาท` or `฿120`. |
| Emphasis | Weight (600/700), never italic (Thai italics are synthesized and ugly). No underline except links. |
| Line breaks | Thai has no word spaces — check every heading/label for words broken mid-word; insert manual breaks (`<wbr>` / soft return) at word boundaries. |
| Tone | Same voice in both languages: short, direct, no hype. Thai: polite-neutral, no ครับ/ค่ะ on slides; avoid ภาษาวัยรุ่น and marketing words ("สุดปัง", "ปฏิวัติ"). |

---

## 6. Imagery & Photography

**Rule: None.** No stock photography. No decorative imagery. Visual content is:
- Data visualization (charts use the chart palette in §3 — never primary/secondary/accent as series)
- Architecture diagrams (mermaid or hand-drawn)
- Code blocks (JetBrains Mono)

---

## 7. Iconography & Graphic Elements

| Element | Spec |
| --- | --- |
| Icon style | Outline, 1.5px stroke, 24×24 grid, 2px corner radius |
| Source | Lucide or Phosphor (open-source, consistent) |
| Pattern | Dot grid on base-100, 4% opacity, 8px spacing — section separation only |
| Radii | selector 1rem · field 2rem · box 1rem · border 1px |
| Depth | 0 (flat, no shadows) |

---

## 8. Layout & Grid

- **Spacing:** 8pt system (4 / 8 / 16 / 24 / 32 / 48 / 64 px)
- **Desktop:** 12-column grid, 24px gutter, max-width 1200px
- **Mobile:** 4-column grid, 16px gutter
- **Breakpoints:** sm 640px · md 768px · lg 1024px · xl 1200px (Tailwind standard)

---

## 9. Digital Applications

> **Authority split:** Design decisions (colors, type, spacing, personality) live in this document. Implementation (HTML/CSS class names, component structure, theme config) lives in the **daisyUI skill** (`skill_view name='daisyui'`). When building any Panomete web surface, load the daisyUI skill first — it contains the exact component syntax and rules for all 68 components. The skill version (5.7.x) matches the forest theme source (daisyUI v5.7.22).

| Touchpoint         | Spec                                                                                                                       |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **Web/product UI** | daisyUI components with forest theme tokens. Buttons = primary/secondary/accent. States use status colors.                 |
| **Social**         | Animal submark as avatar. Forest palette.                                                                                  |
| **Email**          | Dark background (#1B1717) not recommended for email — use reversed wordmark on white.                                      |
| **Presentations**  | Dark slides (#1B1717), Sarabun headings, JetBrains Mono for code/diagrams. Deck type scale below; layouts + slide types in [[06_deck-infographic]]. |
| **Infographics**   | Canvases, structure and modules in [[06_deck-infographic]] Part B. Print = light surfaces. |
| **API docs**       | daisyUI forest theme. Code blocks in JetBrains Mono. Status indicators use info/success/warning/error tokens.              |

### Presentation (Deck) Spec

**Canvas:** 16:9. PowerPoint "Widescreen" = 13.333 × 7.5 in (960 × 540 pt). HTML / image slides = **1920 × 1080 px** → **1 pt = 2 px**.
Safe margin 48 pt / 96 px on all sides. Dark slides by default.

| Element | Font / weight | PowerPoint | HTML 1920×1080 | LH Latin / Thai | Color |
| --- | --- | --- | --- | --- | --- |
| Cover title | Sarabun 700 | 54 pt | 108 px | 1.1 / 1.4 | primary `#1FB854` |
| Section divider title | Sarabun 700 | 44 pt | 88 px | 1.15 / 1.4 | primary |
| Slide title | Sarabun 700 | 36 pt | 72 px | 1.2 / 1.5 | primary |
| Subtitle / H2 | Sarabun 600 | 28 pt | 56 px | 1.3 / 1.5 | base-content `#CAC9C9` |
| Body / bullets (**minimum**) | Sarabun 400 | 24 pt | 48 px | 1.4 / 1.7 | base-content |
| Big number / KPI | JetBrains Mono 700 | 96 pt | 192 px | 1.0 | primary (one per slide) |
| Code block | JetBrains Mono 500 | 20 pt | 40 px | 1.5 | secondary `#1EB88E` on base-200 `#161212` · max ~12 lines |
| Chart / diagram labels | Sarabun 400 | 18 pt min | 36 px min | 1.3 / 1.5 | base-content |
| Footer · source · page no. | Sarabun 400 | 12 pt | 24 px | 1.3 / 1.5 | base-content @ 70% · non-essential text only |

- Body text never below 24 pt — accessibility guidance for projected slides (ARL, NYC.gov) sets 24 pt as the floor.
- One slide title per slide, ≤ 6 bullets.
- Chart series = chart palette in order (§3): `chart-1` #1FB854 · `chart-2` #5AA9E6 · `chart-3` #E0A23B · `chart-4` #8B7CF6 · `chart-5` #F4A6C6 · `chart-6` #8C8F8E. Default = highlight one series in `chart-1`, rest `chart-6`.
- Status indicators: success `#00A96E` · warning `#FFBE00` · error `#FF5861` · info `#00B5FF` — always with icon or text, never color alone.
- Green stays ≤ 10% of the slide area (title + one highlight).

---

## 10. Assets & Downloads

| Asset | Location | Format |
| --- | --- | --- |
| Color tokens (CSS) | This document §3 · `panomete.tokens.css` (same values, with units; `panomete` + `panomete-light`) | CSS variables |
| Agent token file | `DESIGN.md` (Google DESIGN.md format, derived from this doc) | YAML + MD |
| Golden samples | `assets/samples/` (HTML source + PNG) | HTML / PNG |
| daisyUI theme CSS | `https://cdn.jsdelivr.net/npm/daisyui@5/themes.css` | CDN |
| Font (Sarabun) | `https://fonts.google.com/specimen/Sarabun` | TTF/WOFF2 |
| Font (JetBrains Mono) | `https://fonts.google.com/specimen/JetBrains+Mono` | TTF/WOFF2 |
| Animal submarks | TBD — draw in Penpot (`design.panomete.com`) | SVG |
| Wordmark | This document §2 (Sarabun 700 typeset) | typeset |

**Naming convention:** `panomete-<asset>-<variant>.<ext>` (e.g. `panomete-wordmark-fullcolor.svg`)

**Exception approval:** Panomete (`flowero`)

---

## Versioning

```markdown
Version: 1.0   Date: 2026-08-25
Changed by: UX (designer agent) + Panomete
Sections touched: ALL (initial lock)
Changelog: Initial locked version. Strategy compressed, visual identity built from daisyUI forest theme v5.7.22 source values, all WCAG-verified.
```

```markdown
Version: 1.1   Date: 2026-11-23
Changed by: UX (designer agent) + Panomete
Sections touched: §2 Logo, §3 Color, §4 Typography, §6 Imagery, §9 Presentations, §10 Assets (+ 02, 04, tokens.css, palette preview)
Changelog (fixes only — no locked brand value changed):
 1. Chart series no longer use primary/secondary/accent (1.02–1.03:1 apart = indistinguishable). Added 6-color chart palette (chart-1..6).
 2. Added "Green ≠ good" rule: success always icon/text, primary never means "positive".
 3. Added primary-ink #15803D for green on light backgrounds; reversed wordmark "mete" now #15803D (was #1FB854 = 2.61:1 on white).
 4. Deck spec rewritten with a real presentation scale (body ≥ 24 pt / 48 px). Old spec used UI sizes (14px body).
 5. Added Thai line-heights + no negative tracking on Thai.
 6. Theme name fixed to data-theme="panomete" everywhere (04 said "forest").
 7. panomete.tokens.css: values now carry units (unitless values were ignored by browsers).
 8. Usage ratio corrected to ≤10% brand green (30% contradicted "Understated / Quiet").
 9. Corrected false grayscale quality gate in 02.
```

```markdown
Version: 1.2   Date: 2026-11-23
Changed by: UX (designer agent) + Panomete
Sections touched: §3 Color (light surfaces), §5 Voice (Thai/bilingual), §9, §10 · new files 00_README, 05_data-viz, 06_deck-infographic, DESIGN.md, assets/samples/
Changelog (additions — no locked value changed):
 1. 00_README.md: AI entry point — read order, precedence, hard rules, anti-pattern list.
 2. 05_data-viz.md: palette-by-data-type, light chart palette, sequential + diverging ramps, chart anatomy, Mermaid theme.
 3. 06_deck-infographic.md: deck canvas/grid/footer, 9 slide types, light deck variant; infographic canvases, type scale, structure, modules.
 4. Light surface tokens (light-base-100/200/300, light-neutral) + data-theme="panomete-light".
 5. Thai/bilingual writing rules (dates CE/ISO default, numbers, spacing, emphasis).
 6. DESIGN.md (derived, linted) + golden sample slide and infographic.
Sync rule: when a value changes here, update tokens.css, DESIGN.md and 04 quick card in the same commit.
```

---

## Quality Gates

- [x] Version/status/date set
- [x] All 🔴 items complete (strategy + visual identity)
- [x] Style Guide includes all design tokens (color, type, spacing)
- [x] Accessibility baseline met (WCAG AA: all content-on-color pairs verified)
- [x] v1.1: chart palette ≥ 5.3:1 on base-100, CVD-checked · primary-ink 5.02:1 on white · deck body ≥ 24 pt · Thai line-heights defined
- [x] Heuristic check: consistency (#4), recognition over recall (#6), aesthetic minimalism (#8) — all satisfied
- [x] Handoff specs complete (CSS variables, font loading, PowerPoint spec)

> **Template standard:** Based on [[00_brand-roadmap]] · **Color source:** daisyUI v5.7.22 `[data-theme=forest]` · **Fonts:** Google Fonts (OFL)
