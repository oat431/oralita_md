---
date: 2026-11-23
version: "1.0"
status: Locked
tags: [branding, deck, presentation, infographic, layout, panomete, locked]
---

# Decks & Infographics — Panomete

> Layout rules for the two surfaces the brand is used for most. Type sizes and colors come from [[03_style-guide]] (§3 color, §4 type, §9 deck scale — authoritative). Charts and diagrams: [[05_data-viz]]. This file owns canvases, grids, slide types, infographic structure and the light/dark choice.

---

# Part A — Decks

## A1. Canvas & grid

| Item | Value |
| --- | --- |
| Canvas | 16:9 · PowerPoint Widescreen 13.333 × 7.5 in (960 × 540 pt) · HTML/image 1920 × 1080 px · **1 pt = 2 px** |
| Safe margin | 48 pt / 96 px all sides → content area 1728 × 888 px |
| Columns | 12 columns · 24 px gutter · column ≈ 122 px |
| Spacing | 8 px base: 16 / 24 / 32 / 48 / 64 / 96 |
| Alignment | left-aligned text everywhere except the cover title block and big-number slides |
| Background | `#1B1717` (dark, default). Light variant → A6 |

## A2. Type (summary — full table in 03 §9)

Cover 54 pt · section 44 pt · **slide title 36 pt** (primary green) · subtitle 28 pt · **body ≥ 24 pt** · KPI 96 pt JetBrains Mono · code 20 pt · chart labels ≥ 18 pt · footer 12 pt.
Thai in the block → Thai line-heights (03 §4); no negative tracking on Thai.

## A3. Footer (every slide except cover and section dividers)

```
| Panomete wordmark (24px high) · project submark   ...   section name   ...   07 / 18 |
```

- y = 1080 − 48 px baseline, inside the 96 px side margins; 12 pt / 24 px, `base-content` @ 70%.
- Page number in JetBrains Mono, `NN / NN`.

## A4. Slide types (use these 9 — don't invent new layouts)

```
1 COVER                         2 SECTION DIVIDER               3 ONE IDEA (title + support)
┌──────────────────────────┐    ┌──────────────────────────┐    ┌──────────────────────────┐
│                          │    │ 02                       │    │ Assertion title (≤ 2 ln) │
│ Title (54pt, ≤ 2 lines)  │    │ Section title (44pt)     │    │                          │
│ Subtitle (28pt)          │    │ one-line purpose         │    │ ≤ 6 bullets · ≤ 40 words │
│                          │    │                          │    │ or one visual            │
│ Name · date   🦉 submark │    │                          │    │ footer                   │
└──────────────────────────┘    └──────────────────────────┘    └──────────────────────────┘
4 BIG NUMBER                    5 COMPARE (2 columns)           6 CHART
┌──────────────────────────┐    ┌──────────────────────────┐    ┌──────────────────────────┐
│ Title                    │    │ Title                    │    │ Assertion title          │
│   99.95%  (96pt mono)    │    │ Before   │  After        │    │ [chart: cols 1–9]  note  │
│   what it means (28pt)   │    │ cols 1–6 │  cols 7–12    │    │                   cols   │
│   source                 │    │ same rows on both sides  │    │ source            10–12  │
└──────────────────────────┘    └──────────────────────────┘    └──────────────────────────┘
7 CODE                          8 DIAGRAM                       9 CLOSING
┌──────────────────────────┐    ┌──────────────────────────┐    ┌──────────────────────────┐
│ Title                    │    │ Title                    │    │ Takeaway (≤ 3 points)    │
│ ┌ code ≤ 12 lines ──┐    │    │  [diagram ≤ 9 nodes]     │    │ Next step / ask          │
│ └ base-200 box ─────┘    │    │  green = main path only  │    │ links (mono)             │
│ one-line explanation     │    │                          │    │ wordmark                 │
└──────────────────────────┘    └──────────────────────────┘    └──────────────────────────┘
```

| # | Type | Rules |
| --- | --- | --- |
| 1 | Cover | Title + subtitle bottom-left third; author, date (ISO), project submark. No background image. |
| 2 | Section divider | Section number in JetBrains Mono (`02`), primary title. Max 1 line of purpose. |
| 3 | One idea | Title is a full-sentence **assertion**. Body supports it: ≤ 6 bullets or ≤ 40 words, or one visual. |
| 4 | Big number | One KPI only, in `primary`, centered left block. Context line + source required. |
| 5 | Compare | Two equal columns, same row structure both sides, labels on top. Differences highlighted with `chart-1`, never red/green good/bad. |
| 6 | Chart | Chart spans cols 1–9, takeaway note cols 10–12. Follow [[05_data-viz]]. |
| 7 | Code | `base-200` box, 1px `base-300` border, radius 1rem, padding 32 px. Highlight 1–3 lines with a 4 px `primary` left bar, not background color. |
| 8 | Diagram | Mermaid theme from 05 §6. ≤ 9 nodes. |
| 9 | Closing | Takeaways (≤ 3), one next step, links in mono. No "Thank you / Q&A?" slide on its own. |

## A5. Density & writing

- **One idea per slide.** If the title needs "and", split the slide.
- Titles are assertions ("Caching cut p95 latency by 40%"), not topics ("Performance").
- ≤ 6 bullets, no sub-bullets deeper than 1 level, no full stops on bullets.
- Bold max 1 phrase per slide (weight 600–700, not color).
- Green ≤ 10% of the slide: title + one highlight.
- Speaker detail goes in notes, not on the slide.

## A6. Light deck variant

Use only when the deck will be printed, handed out as PDF for reading, or shown in a bright room.

| Role | Dark (default) | Light |
| --- | --- | --- |
| Background | `#1B1717` | `light-base-100` `#FDFBFB` |
| Surface / code box | `#161212` | `light-base-200` `#F5F3F3` |
| Border | `#110D0D` | `light-base-300` `#E7E3E3` |
| Text | `#CAC9C9` | `#1B1717` (17.24:1) |
| Title / brand green | `#1FB854` | `primary-ink` `#15803D` |
| Code text | `#1EB88E` | `#1B1717` (syntax accents with `primary-ink`) |
| Chart series | `chart-1..6` | `chart-light-1..6` ([[05_data-viz]]) |

## A7. Deck checklist

- [ ] Only the 9 slide types; every slide except cover/section has a footer
- [ ] Every title is an assertion; body ≥ 24 pt; ≤ 6 bullets
- [ ] Charts follow 05; source line on every data slide
- [ ] Thai text checked for line-height and broken words at line ends
- [ ] Green ≤ 10%; no gradients, shadows, emoji icons, stock images

---

# Part B — Infographics

## B1. Canvases

| Use | Size (px) | Ratio | Default theme | Safe margin |
| --- | --- | --- | --- | --- |
| Social feed (FB, LinkedIn, IG, LINE) | 1080 × 1350 | 4:5 | dark | 64 px |
| Story / vertical | 1080 × 1920 | 9:16 | dark | 64 px sides · keep text out of top 270 px and bottom 400 px (UI overlays) |
| Link preview (OG image) | 1200 × 630 | 1.91:1 | dark | 64 px; one title + one number only |
| Print / PDF handout | A4 210 × 297 mm = 2480 × 3508 @ 300 dpi | 1:1.414 | **light** | 15 mm (≈ 177 px) |

- **Print is always light.** Full-bleed dark backgrounds print muddy and use heavy ink.
- Grids: 1080-wide → 6 columns, 24 px gutter. A4 → 12 columns, 5 mm gutter.

## B2. Type scale

| Role | 1080-wide (social/story) | 1200 × 630 (OG) | A4 print |
| --- | --- | --- | --- |
| Headline | Sarabun 700 · 72 px | 64–72 px | 32–40 pt |
| Subhead / module title | Sarabun 600 · 40 px | — | 16–18 pt |
| Body | Sarabun 400 · 30 px (min 28) | — | 10–11 pt |
| Hero number | JetBrains Mono 700 · 120–160 px | 96 px | 48–72 pt |
| Labels | 24 px min | 32 px min | 8 pt min |
| Source / footer | 22 px · @ 70% | — | 7 pt · @ 70% |

Line-heights per 03 §4 (Thai: headings 1.5, body 1.7). Social sizes assume viewing on a phone at roughly ⅓ scale — never go below the minimums.

## B3. Structure (top → bottom, one message)

```
┌─────────────────────────────┐
│ HEADER  assertion headline  │  ← the one message, ≤ 2 lines
│         subhead (context)   │
├─────────────────────────────┤
│ HERO    one number or       │  ← the proof
│         one visual          │
├─────────────────────────────┤
│ MODULES 3–5 blocks          │  ← supporting points (Miller: ≤ 5)
├─────────────────────────────┤
│ TAKEAWAY one line           │
├─────────────────────────────┤
│ FOOTER  source · date ·     │
│         wordmark · submark  │
└─────────────────────────────┘
```

## B4. Modules (pick 3–5)

| Module | Rule |
| --- | --- |
| Hero stat | 1 number (mono, primary) + 1 line of meaning + unit. Never two hero stats. |
| Step flow | 3–6 numbered steps, mono step numbers `01`…, connector lines gray, current/key step in green. |
| Comparison | 2 columns, same rows both sides. |
| Timeline | horizontal on OG/A4 landscape, vertical on social/story; dates ISO or "Nov 2026". |
| Ranked bars | sorted, direct labels, highlight one in `chart-1`, rest `chart-6` gray. |
| Fact row | Lucide outline icon (1.5 px, 48–64 px) + number + short label. ≤ 4 per row. |

## B5. Rules

- **One message.** If you can't state it in one headline, make two infographics.
- **Source line is mandatory** when there are numbers: "Source: …, YYYY-MM-DD".
- Left-align text; center only the hero number block.
- Icons: Lucide outline only, one size per infographic, `base-content` color (green only for the focus item).
- No photos, no illustrations, no 3D, no gradients, no drop shadows, no emoji as icons.
- Modules separated by space (48–64 px) or a 1px `base-300` divider — not by boxes around everything.
- Export: social = PNG at native size (sRGB). Print = PDF with fonts embedded, light theme.

## B6. Infographic checklist

- [ ] Correct canvas + theme (print = light)
- [ ] Headline is the one message; ≤ 5 modules
- [ ] Hero number in JetBrains Mono, one only
- [ ] Text ≥ minimum sizes in B2; Thai line-heights applied
- [ ] Source + date + wordmark in footer
- [ ] Green ≤ 10%, used for the focus item only

---

**Gate:** ✅ Locked 2026-11-23 as part of brand v1.2. Golden samples: `assets/samples/` (see [[00_README]]).
