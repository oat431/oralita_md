---
date: 2026-11-23
version: "1.0"
status: Locked
tags: [branding, data-viz, charts, diagrams, mermaid, panomete, locked]
---

# Data Visualization & Diagrams — Panomete

> Extends [[03_style-guide]] §3 (authoritative for the base palette). This file owns: which palette to use for which data, light-background chart colors, sequential/diverging ramps, chart anatomy, and diagram (Mermaid) styling. All values computed in OKLCH from the locked brand hues and checked for contrast + simulated deuteranopia (Machado 2009).

## 1. Pick the palette by data type

| Data type | Palette | Example |
| --- | --- | --- |
| One series | `chart-1` only | requests per day |
| One thing matters, rest is context | **Highlight**: focus = `chart-1`, rest = `chart-6` gray | "ledger" vs other services |
| 2–6 unrelated categories | **Categorical** `chart-1..6` in order | traffic by service |
| Ordered low → high | **Sequential** green ramp | heatmap, usage intensity |
| Above / below a midpoint | **Diverging** sky ↔ gray ↔ amber | change vs last month, budget over/under |
| Pass / warn / fail / info | **Status** tokens + icon/text | health checks |

**Default = highlight.** It is the most Understated option and needs no legend.

## 2. Categorical

### Dark backgrounds (`#1B1717`) — default

| Order | Token | HEX | On base-100 | Name |
| --- | --- | --- | --- | --- |
| 1 | `chart-1` | `#1FB854` | 6.81:1 | green (= primary) |
| 2 | `chart-2` | `#5AA9E6` | 6.98:1 | sky |
| 3 | `chart-3` | `#E0A23B` | 7.96:1 | amber |
| 4 | `chart-4` | `#8B7CF6` | 5.34:1 | violet |
| 5 | `chart-5` | `#F4A6C6` | 9.41:1 | pink |
| 6 | `chart-6` | `#8C8F8E` | 5.45:1 | gray (other / context) |

Min pairwise ΔE under simulated deuteranopia ≈ 19.

### Light backgrounds (white / `light-base-100` `#FDFBFB`)

| Order | Token | HEX | On white | Name |
| --- | --- | --- | --- | --- |
| 1 | `chart-light-1` | `#15803D` | 5.02:1 | green (= primary-ink) |
| 2 | `chart-light-2` | `#3B8BC6` | 3.69:1 | sky |
| 3 | `chart-light-3` | `#B37B03` | 3.65:1 | amber |
| 4 | `chart-light-4` | `#8576EF` | 3.60:1 | violet |
| 5 | `chart-light-5` | `#66305E` | 9.77:1 | plum (pink is too light on white) |
| 6 | `chart-light-6` | `#858786` | 3.62:1 | gray (other / context) |

All ≥ 3:1 (WCAG 1.4.11 graphics). Min pairwise ΔE under simulated deuteranopia ≈ 20.
⚠️ Series colors 2–4 and 6 are **graphics-only on light** (< 4.5:1) — data labels and text stay `base-content`, never series-colored.

## 3. Sequential (one hue, green)

Low values fade toward the background; high values carry the brand green.

| Step | 1 (low) | 2 | 3 | 4 | 5 (high) |
| --- | --- | --- | --- | --- | --- |
| Dark bg | `#25462B` | `#286737` | `#248E44` | `#20B854` | `#78DF8D` |
| Light bg | `#D2F2D6` | `#90D89D` | `#20B854` | `#228740` | `#1D552B` |

- Max 5 steps. Use for filled areas (heatmap cells, choropleth), not lines.
- Low steps are intentionally low-contrast (dark step 1 = 1.68:1) — always print the value or provide a scale.

## 4. Diverging (sky ↔ gray ↔ amber)

Blue–orange is the color-blind-safe diverging pair; green stays out so "green ≠ good" holds.

| Step | −2 | −1 | 0 (midpoint) | +1 | +2 |
| --- | --- | --- | --- | --- | --- |
| Dark bg | `#91CBFB` | `#4FA0DD` | `#555555` | `#D39837` | `#FAC77C` |
| Light bg | `#025A8D` | `#5696C8` | `#D1D1D1` | `#D39837` | `#936404` |

- State in the legend which side is which ("↓ under budget · over budget ↑"). Neither side means good/bad by color.
- Ends separate strongly under deuteranopia (ΔE ≥ 77).

## 5. Chart anatomy

| Element | Rule |
| --- | --- |
| Background | slide/page background — no chart boxes, no card behind a chart |
| Gridlines | horizontal only, 1px, `base-content` @ 12% opacity; none on bar charts with direct labels |
| Axes | no axis lines except the zero baseline (1px `base-content` @ 40%) |
| Axis labels | Sarabun 400, `base-content` @ 70%, ≥ 18 pt on slides |
| Data values | **JetBrains Mono 500** (tabular figures), `base-content`; key value may use `chart-1` |
| Legend | prefer direct labels at line ends / on bars; if a legend is needed, top-left, same order as data |
| Title | an assertion, not a topic: "Ledger now serves 42% of requests", not "Requests by service" |
| Source | always, bottom-left, caption style: "Source: …, YYYY-MM-DD" |

**Chart type defaults:** bar for comparison (sorted, horizontal when labels are long) · line for time · stacked bar for part-to-whole · table when values must be read exactly.
**Never:** 3D, pie with > 3 slices, donut charts as decoration, dual y-axes, gradients, shadows, rainbow palettes, chart junk icons.

## 6. Diagrams

### Mermaid (dark) — paste at the top of every Mermaid block

```
%%{init: {"theme":"base","themeVariables":{
  "darkMode":true,"background":"#1B1717","fontFamily":"Sarabun, sans-serif","fontSize":"16px",
  "primaryColor":"#19362D","primaryTextColor":"#CDD3D1","primaryBorderColor":"#8C8F8E",
  "secondaryColor":"#161212","secondaryTextColor":"#CAC9C9","secondaryBorderColor":"#8C8F8E",
  "tertiaryColor":"#110D0D","tertiaryTextColor":"#CAC9C9","tertiaryBorderColor":"#8C8F8E",
  "mainBkg":"#19362D","nodeBorder":"#8C8F8E","lineColor":"#8C8F8E","textColor":"#CAC9C9",
  "clusterBkg":"#161212","clusterBorder":"#3A3434","edgeLabelBackground":"#1B1717",
  "noteBkgColor":"#161212","noteTextColor":"#CAC9C9","noteBorderColor":"#8C8F8E"}}}%%
```

Highlight the one path/node that matters (green = focus, used once):

```
classDef hero fill:#19362D,stroke:#1FB854,stroke-width:2px,color:#CDD3D1
class api hero
linkStyle 0 stroke:#1FB854,stroke-width:2px
```

### Architecture / flow diagram rules

- Nodes: `neutral` fill, gray border, Sarabun label; tech names (ports, hosts, endpoints) in JetBrains Mono.
- Edges: gray 1.5px; arrowheads on every directed edge; label edges with the protocol/verb (`HTTPS`, `publishes`).
- Groups (network, host, cluster): `base-200` fill, 1px `#3A3434` border, label top-left.
- Green appears **once**: the main request path or the component the slide is about.
- Status on nodes: small status dot + text, never node fill color.
- Icons: Lucide outline 1.5px, inside or left of the label — never logos as decoration.
- Left → right for request flow, top → bottom for hierarchy. ≤ 9 nodes per diagram (Miller); split otherwise.

## 7. Checklist

- [ ] Palette matches data type (§1) and background (dark vs light)
- [ ] ≤ 6 series; highlight pattern considered first
- [ ] Direct labels; meaning never by color alone
- [ ] Title is an assertion; source line present
- [ ] Numbers in JetBrains Mono
- [ ] Green used for focus only, once

---

**Gate:** ✅ Locked 2026-11-23 as part of brand v1.2. Authority order: [[03_style-guide]] > this file for base tokens; this file is authoritative for chart/diagram usage.
