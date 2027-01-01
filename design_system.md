---
name: "Elena Rostova — Editorial Tech Portfolio"
description: "A tactile, shadowless light-mode design system pairing geometric grotesk typography, soft plum-tinted surfaces, and pill-capsule controls for a creative technologist portfolio."
---

## Overview

This design system powers the personal portfolio of Elena Rostova, a Product Designer and Creative Technologist based in Amsterdam. Designed for creative directors and agency partners evaluating interactive front-end craft, the system balances editorial authority with engineering precision. It avoids dark-mode clichés and heavy drop shadows, relying instead on crisp tonal surface stepping, generous negative space, and structured metadata rows.

## Colors

The palette pairs a deep, authoritative **Royal Plum** primary with a mineral **Emerald** secondary accent for availability and technical status, set against soft **Lavender-Paper** surfaces. Surfaces step outward in lightness rather than using shadows, keeping the canvas airy and focused on project visuals.

- **Primary:** Deep plum for primary actions, active navigation states, and key emphasis.
- **Secondary:** Mineral emerald for live availability indicators, active status badges, and technical highlights.
- **Surfaces:** Soft plum-tinted off-whites (`#FEF7FF` to `#E8E0EE`) that separate sections cleanly without heavy borders.

```yaml
colors:
  light:
    primary: "#5300B7"
    on-primary: "#FFFFFF"
    primary-container: "#6D28D9"
    on-primary-container: "#DAC5FF"
    secondary: "#006C4A"
    on-secondary: "#FFFFFF"
    secondary-container: "#82F5C1"
    on-secondary-container: "#00714E"
    tertiary: "#6B3000"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#8F4200"
    on-tertiary-container: "#FFC19E"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FEF7FF"
    on-background: "#1D1A24"
    surface: "#FEF7FF"
    surface-dim: "#DFD7E5"
    surface-bright: "#FEF7FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F9F1FF"
    surface-container: "#F3EBF9"
    surface-container-high: "#EDE5F3"
    surface-container-highest: "#E8E0EE"
    on-surface: "#1D1A24"
    surface-variant: "#E9DFF4"
    on-surface-variant: "#4A4455"
    outline: "#7B7486"
    outline-variant: "#CCC3D7"
    inverse-surface: "#332F39"
    inverse-on-surface: "#F6EEFC"
    inverse-primary: "#D3BBFF"
  dark:
    primary: "#D3BBFF"
    on-primary: "#3F008D"
    primary-container: "#6D28D9"
    on-primary-container: "#DAC5FF"
    secondary: "#68DBA9"
    on-secondary: "#003825"
    secondary-container: "#25A475"
    on-secondary-container: "#002114"
    tertiary: "#FFB68B"
    on-tertiary: "#522300"
    tertiary-container: "#8F4200"
    on-tertiary-container: "#FFC19E"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#15121B"
    on-background: "#E8E0EE"
    surface: "#15121B"
    surface-dim: "#15121B"
    surface-bright: "#3C3742"
    surface-container-lowest: "#100D16"
    surface-container-low: "#1D1A24"
    surface-container: "#221E28"
    surface-container-high: "#2C2833"
    surface-container-highest: "#37333E"
    on-surface: "#E8E0EE"
    surface-variant: "#4A4455"
    on-surface-variant: "#CCC3D7"
    outline: "#958DA1"
    outline-variant: "#4A4455"
    inverse-surface: "#E8E0EE"
    inverse-on-surface: "#332F39"
    inverse-primary: "#7331DF"
```

## Typography

A three-role typographic hierarchy pairs **Space Grotesk** for tight, architectural headlines, **Instrument Sans** for clean, legible body copy, and **Space Mono** for project years, technical tags, and tabular metadata.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.75px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.75px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.35px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

The desktop layout uses a **12-column fixed-max-width grid** (`1280px` max width) with a split-screen editorial structure: a sticky left identity column (5 columns) paired with a scrolling right column of project case-study cards (7 columns). On mobile (`<768px`), the split collapses to a single-column vertical flow. All spacing adheres to a strict `8px` base rhythm (`4px` micro-step).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 40px
```

## Elevation & Depth

Hierarchy is communicated strictly through **tonal surface stepping** (`surface` → `surface-container-low` → `surface-container-lowest`) and crisp `1px` `outline-variant` hairline dividers. Drop shadows are omitted to preserve a flat, tactile print-editorial feel.

## Shapes

The system uses a **Pill & Capsule** shape language: major content containers and project cards use generous `24px` corners, nested media thumbnails step down to `16px`, and all interactive buttons, filter chips, and status badges use full `9999px` pill radii.

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 16px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, tactile, and restrained. Interactive controls respond within `120ms` via color and subtle `translateY(-1px)` shifts, while card media reveals use smooth `240ms` deceleration curves. Nothing loops continuously except subtle hover transitions, and all motion respects `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, thoughtful, and craft-focused. Avoids generic buzzwords ("passionate", "pixel-perfect", "elevate") in favor of concrete outcomes, technical stack details, and clear roles.
- **Capitalisation:** Sentence case for headings, buttons, and metadata labels.
- **Button and action labels:** Clear verb-noun or destination phrases ("Explore case study", "Start a project", "Read about my process").
- **Numbers & dates:** Monospace tabular figures (`2024—2025`, `01`, `02`, `03`) for project years and index markers.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
