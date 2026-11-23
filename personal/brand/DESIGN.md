---
version: alpha
name: Panomete
description: Dark, flat, green-signal personal design system for dashboards, decks and infographics — technical, confident, understated.
colors:
  primary: "#1FB854"
  on-primary: "#000000"
  primary-ink: "#15803D"
  secondary: "#1EB88E"
  on-secondary: "#000C07"
  accent: "#1FB8AB"
  on-accent: "#010C0B"
  neutral: "#19362D"
  on-neutral: "#CDD3D1"
  base-100: "#1B1717"
  base-200: "#161212"
  base-300: "#110D0D"
  on-base: "#CAC9C9"
  light-base-100: "#FDFBFB"
  light-base-200: "#F5F3F3"
  light-base-300: "#E7E3E3"
  on-light-base: "#1B1717"
  info: "#00B5FF"
  success: "#00A96E"
  warning: "#FFBE00"
  error: "#FF5861"
  on-status: "#000000"
  chart-1: "#1FB854"
  chart-2: "#5AA9E6"
  chart-3: "#E0A23B"
  chart-4: "#8B7CF6"
  chart-5: "#F4A6C6"
  chart-6: "#8C8F8E"
  chart-light-1: "#15803D"
  chart-light-2: "#3B8BC6"
  chart-light-3: "#B37B03"
  chart-light-4: "#8576EF"
  chart-light-5: "#66305E"
  chart-light-6: "#858786"
typography:
  h1:
    fontFamily: Sarabun
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  h2:
    fontFamily: Sarabun
    fontSize: 21px
    fontWeight: 600
    lineHeight: 1.3
  h3:
    fontFamily: Sarabun
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: Sarabun
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
  body-thai:
    fontFamily: Sarabun
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.7
  caption:
    fontFamily: Sarabun
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
  slide-title:
    fontFamily: Sarabun
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.2
  slide-body:
    fontFamily: Sarabun
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.4
  slide-kpi:
    fontFamily: JetBrains Mono
    fontSize: 192px
    fontWeight: 700
    lineHeight: 1.0
rounded:
  selector: 16px
  field: 32px
  box: 16px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
components:
  page:
    backgroundColor: "{colors.base-100}"
    textColor: "{colors.on-base}"
    typography: "{typography.body}"
  page-light:
    backgroundColor: "{colors.light-base-100}"
    textColor: "{colors.on-light-base}"
  surface:
    backgroundColor: "{colors.base-200}"
    textColor: "{colors.on-base}"
    rounded: "{rounded.box}"
    padding: 24px
  surface-light:
    backgroundColor: "{colors.light-base-200}"
    textColor: "{colors.on-light-base}"
    rounded: "{rounded.box}"
    padding: 24px
  border:
    backgroundColor: "{colors.base-300}"
    textColor: "{colors.on-base}"
  border-light:
    backgroundColor: "{colors.light-base-300}"
    textColor: "{colors.on-light-base}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.field}"
    padding: 12px
  button-primary-light:
    backgroundColor: "{colors.primary-ink}"
    textColor: "{colors.light-base-100}"
    rounded: "{rounded.field}"
    padding: 12px
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    rounded: "{rounded.field}"
    padding: 12px
  button-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.field}"
    padding: 12px
  panel-neutral:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-neutral}"
    rounded: "{rounded.box}"
    padding: 24px
  badge-info:
    backgroundColor: "{colors.info}"
    textColor: "{colors.on-status}"
    rounded: "{rounded.selector}"
  badge-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.on-status}"
    rounded: "{rounded.selector}"
  badge-warning:
    backgroundColor: "{colors.warning}"
    textColor: "{colors.on-status}"
    rounded: "{rounded.selector}"
  badge-error:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-status}"
    rounded: "{rounded.selector}"
  code-block:
    backgroundColor: "{colors.base-200}"
    textColor: "{colors.secondary}"
    typography: "{typography.mono}"
    rounded: "{rounded.box}"
    padding: 32px
  slide:
    backgroundColor: "{colors.base-100}"
    textColor: "{colors.on-base}"
    typography: "{typography.slide-body}"
    padding: 96px
  slide-title:
    backgroundColor: "{colors.base-100}"
    textColor: "{colors.primary}"
    typography: "{typography.slide-title}"
  chart-series-1:
    backgroundColor: "{colors.chart-1}"
    textColor: "{colors.on-primary}"
  chart-series-2:
    backgroundColor: "{colors.chart-2}"
    textColor: "{colors.on-status}"
  chart-series-3:
    backgroundColor: "{colors.chart-3}"
    textColor: "{colors.on-status}"
  chart-series-4:
    backgroundColor: "{colors.chart-4}"
    textColor: "{colors.on-status}"
  chart-series-5:
    backgroundColor: "{colors.chart-5}"
    textColor: "{colors.on-status}"
  chart-series-6:
    backgroundColor: "{colors.chart-6}"
    textColor: "{colors.on-status}"
  chart-light-series-1:
    backgroundColor: "{colors.chart-light-1}"
    textColor: "{colors.light-base-100}"
  chart-light-series-2:
    backgroundColor: "{colors.chart-light-2}"
    textColor: "{colors.on-status}"
  chart-light-series-3:
    backgroundColor: "{colors.chart-light-3}"
    textColor: "{colors.on-status}"
  chart-light-series-4:
    backgroundColor: "{colors.chart-light-4}"
    textColor: "{colors.on-status}"
  chart-light-series-5:
    backgroundColor: "{colors.chart-light-5}"
    textColor: "{colors.light-base-100}"
  chart-light-series-6:
    backgroundColor: "{colors.chart-light-6}"
    textColor: "{colors.on-status}"
---

## Overview

Panomete is a personal design system for a software engineer's dashboards, API docs, knowledge decks and infographics. Personality: **Technical / Confident / Understated**. It speaks like a senior engineer — short, direct, no hype — and looks dark, flat and functional. Colors come from the daisyUI v5.7.22 `forest` theme; the theme name in code is `data-theme="panomete"` (light variant `panomete-light`).

This file is a **derived export** for coding agents. The authority is `03_style-guide.md`; read `00_README.md` first for read order and hard rules.

## Colors

- **Base (#1B1717 / #161212 / #110D0D):** warm near-black backgrounds — about 60% of any surface.
- **Primary (#1FB854):** the signal. Titles, primary actions, the one focus item. **≤ 10% of area.** Black text on it, never white.
- **Primary-ink (#15803D):** brand green on light backgrounds (4.54–5.02:1). Never put #1FB854 on white (2.61:1).
- **Secondary (#1EB88E) / Accent (#1FB8AB):** UI accents. Same lightness as primary (1.02–1.03:1) → never use them to separate data.
- **Status (info/success/warning/error):** black text on them; always pair with an icon or word. Success is not brand green — green does not mean "good".
- **Chart palette:** `chart-1..6` on dark, `chart-light-1..6` on light, in order. Default: highlight one series in chart-1, rest chart-6 gray.

## Typography

Sarabun for all text (Latin + Thai), JetBrains Mono for code, data values, ports, IDs and page numbers. No third family. The h1–caption scale is for UI; slides use `slide-title` (72px), `slide-body` (48px min) at 1920×1080. Thai: line-height ≥ 1.5 headings / 1.7 body (`body-thai`), no negative letter-spacing, emphasis by weight.

## Layout

8px spacing system (4/8/16/24/32/48/64). Web: 12 columns, 24px gutter, max 1200px. Slides: 1920×1080, 96px safe margin, 12 columns. Left-align text; center only cover titles and hero numbers.

## Elevation & Depth

Flat. `depth: 0` — no shadows, no glow, no blur. Separate layers with base-100 → base-200 surfaces and 1px base-300 borders, or with spacing alone.

## Shapes

Radius 1rem on boxes and selectors, 2rem on fields/buttons, 1px borders. Icons: Lucide outline, 1.5px stroke, 24×24 grid.

## Components

`button-primary` is the only high-emphasis action per view. `code-block` uses JetBrains Mono in secondary on base-200. `panel-neutral` for tinted info panels. Status badges carry icon + text. Full daisyUI component mapping: `COMPONENT-INVENTORY.md`.

## Do's and Don'ts

- **Do** keep green to the focus item; use spacing before boxes.
- **Do** write assertion titles and add a source line to every number.
- **Don't** use gradients, shadows, glassmorphism, emoji icons, stock photos or 3D.
- **Don't** use primary/secondary/accent as chart series or color-only status.
- **Don't** introduce colors outside this palette — extend `03_style-guide.md` first.
