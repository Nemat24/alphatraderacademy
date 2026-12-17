---
name: "Alpha Trader Academy"
description: "Obsidian & Gold institutional RTL design system for Alpha Trader Academy, built for high-trust Persian crypto education and VIP mentorship."
---

## Overview

Alpha Trader Academy is a high-trust Persian-language (`dir="rtl"`) cryptocurrency and trading education platform led by Nematullah Razavi. The aesthetic is **Obsidian & Gold — Sharp Institutional**: deep charcoal surfaces (`#111316`) paired with warm burnished gold (`#F2C35B` / `#D4A843`) for primary calls to action and slate-teal (`#6FD8C8` / `#2A9D8F`) for secondary educational clarity and growth indicators.

The interface avoids generic neon-purple crypto clichés in favor of crisp `1px` structural borders, `4px–6px` sharp institutional corners, high-contrast typography, and disciplined whitespace.

## Colors

The palette is dark-first, anchored on deep obsidian neutrals (`#111316` to `#333538`) so light text never halates against pure black. Burnished gold (`primary`) drives conversion actions (enrollment, VIP guarantee), while slate-teal (`secondary`) highlights learning paths, verification badges, and WhatsApp/community touchpoints.

```yaml
colors:
  primary: "#F2C35B"
  on-primary: "#402D00"
  primary-container: "#D4A843"
  on-primary-container: "#261A00"
  secondary: "#6FD8C8"
  on-secondary: "#003731"
  secondary-container: "#30A193"
  on-secondary-container: "#000E0C"
  tertiary: "#B3CAFF"
  on-tertiary: "#002E6A"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#111316"
  on-background: "#E2E2E6"
  surface: "#111316"
  surface-dim: "#111316"
  surface-bright: "#37393D"
  surface-container-lowest: "#0C0E11"
  surface-container-low: "#1A1C1F"
  surface-container: "#1E2023"
  surface-container-high: "#282A2D"
  surface-container-highest: "#333538"
  on-surface: "#E2E2E6"
  surface-variant: "#4E4636"
  on-surface-variant: "#D2C5B1"
  outline: "#9A8F7D"
  outline-variant: "#37393D"
  inverse-surface: "#E2E2E6"
  inverse-on-surface: "#2F3034"
  inverse-primary: "#795900"
  shadow: "#000000"
  scrim: "#000000"
```

## Typography

**Noto Sans Arabic** provides crisp, authoritative Persian/Dari legibility across both bold headlines (`700–800`) and clean body copy (`400–500`). **IBM Plex Mono** handles pricing figures, percentages, and chapter counts with `tabular-nums`. All screens set `dir="rtl"` and `lang="fa"`.

```yaml
typography:
  display-lg:
    fontFamily: "Noto Sans Arabic"
    fontSize: 44px
    fontWeight: 800
    lineHeight: 58px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Noto Sans Arabic"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Noto Sans Arabic"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Noto Sans Arabic"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Noto Sans Arabic"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Noto Sans Arabic"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Noto Sans Arabic"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Noto Sans Arabic"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0px
  body-md:
    fontFamily: "Noto Sans Arabic"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Noto Sans Arabic"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Noto Sans Arabic"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-lg:
    fontFamily: "IBM Plex Mono"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: 0px
  mono-md:
    fontFamily: "IBM Plex Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width 12-Column Grid** (`max-w-[1280px] mx-auto`) with `24px` page gutters and generous `48px–64px` vertical section spacing. Mobile collapses multi-column grids to a single column with `16px` gutters.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  section-lg: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is conveyed through **Tonal Layers and Low-Contrast 1px Outlines** (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) with `1px solid outline-variant` borders. Heavy drop shadows and `backdrop-blur` glassmorphism are avoided to preserve crisp readability.

## Shapes

Sharp Institutional geometry: tight `4px` to `6px` corners on cards, buttons, and inputs, with `9999px` reserved strictly for small status pills.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and understated. Interactive buttons and links respond within `120ms` via color and subtle `transform` shifts; disclosure panels (such as the 3-path reveal and FAQ accordion) transition smoothly over `220ms`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, confident, mentoring, and persuasive in natural Persian/Dari (matching Nematullah Razavi's speaking style: «رفیق»، «تضمین»، «قدم به قدم»).
- **Button and action labels:** Action-oriented Persian verb phrases naming the outcome («اولین قدم را بردار»، «ثبت نام همین حالا»، «با ما در ارتباط شو»، «اینجا را باز کن تا بفهمی»، «قدم بعدی را نشان بده»).
- **Numbers & pricing:** Always use `tabular-nums` (`$100` -> `$70` with `30%` discount badge).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
