---
name: "Smart ERP — ElectroMart Design System"
description: "Calm, dense, data-first light-mode ERP design system for ElectroMart's internal multi-branch retail operations."
---

## Overview

Smart ERP is an internal enterprise resource planning interface for **ElectroMart**, an electronics retail company operating across four Egyptian branches (Cairo, Giza, Beni Suef, Minya). The visual language draws from Stripe Dashboard, Linear, Odoo 17, SAP Fiori 3, and Notion: calm, high-density, data-first, and strictly light-mode. Hierarchy is established through crisp typography, tabular numbers, deliberate spacing, and 1px hairline borders—never gradients, illustrations, emoji, or decorative cards.

## Colors

The palette pairs a deep **Navy** (`#0B2545`) navigation shell with a crisp **Teal** (`#0E8FA3`) primary action accent over cool neutral surfaces (`#F6F8FA` canvas, `#FFFFFF` cards). Semantic hues are reserved strictly for status, approvals, and AI-assisted workflows (`#4A58A8` indigo for the built-in AI assistant).

- **Canvas & Surfaces:** `bg` (`#F6F8FA`) grounds the workspace; `surface` (`#FFFFFF`) elevates cards and tables; `surface-2` (`#F1F4F7`) marks hover rows and secondary containers.
- **Navigation Shell:** `navy` (`#0B2545`) and `navy-2` (`#13315C`) anchor the 248px left sidebar with `sidebar-text` (`#A9C3D8`).
- **Role Badges:** Super Admin uses `navy` on `super-admin-soft` (`#E4EAF3`); Super Manager uses `ai` on `ai-soft`; Admin uses `primary` on `primary-soft`; Manager uses `info` on `info-soft`; Employee uses `ink-2` on `surface-2`.

```yaml
colors:
  bg: "#F6F8FA"
  surface: "#FFFFFF"
  surface-2: "#F1F4F7"
  border: "#DDE3EA"
  border-strong: "#C5CED8"
  ink: "#1B2430"
  ink-2: "#3A4756"
  muted: "#657383"
  faint: "#8A97A6"
  primary: "#0E8FA3"
  primary-hover: "#0B788A"
  primary-soft: "#E3F4F7"
  navy: "#0B2545"
  navy-2: "#13315C"
  sidebar-text: "#A9C3D8"
  super-admin-soft: "#E4EAF3"
  ai: "#4A58A8"
  ai-soft: "#F1F2FB"
  success: "#1A7C53"
  success-soft: "#E6F5EE"
  warning: "#B4531A"
  warning-soft: "#FDF1E7"
  danger: "#B42318"
  danger-soft: "#FEECEA"
  info: "#1F5FBF"
  info-soft: "#E8F0FC"
```

## Typography

All UI copy uses **Inter** for clean legibility at high table densities, paired with **JetBrains Mono** for order IDs, SKUs, tracking numbers, and validated JSON previews. Numeric columns, currency values (`EGP 41,999`), KPI metrics, and timestamps always apply `tabular-nums`.

```yaml
typography:
  page-title:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  section-title:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
  card-title:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
  body:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-strong:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  table:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
  table-header:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  caption:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  kpi-value:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  mono:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  chip:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
```

## Layout & Spacing

Desktop-first fluid grid at `1440px` viewport width. A persistent `248px` left sidebar (`64px` collapsed variant) pairs with a `56px` sticky top bar and a fluid content canvas with `24px` page padding and `16px` card gaps. Table density uses `36px` sticky headers, `44px` rows, `36px` inputs/buttons (`28px` small), and right-aligned numeric columns.

```yaml
spacing:
  space-1: 4px
  space-2: 8px
  space-3: 12px
  space-4: 16px
  space-5: 20px
  space-6: 24px
  space-8: 32px
  space-10: 40px
```

## Elevation & Depth

Flat, border-driven hierarchy. Cards, tables, and panels use zero drop shadow and rely on `1px solid border` (`#DDE3EA`) or `border-strong` (`#C5CED8`) against the `#F6F8FA` background. Only floating overlays—popovers, right-hand drawers (`480px` / `560px`), and confirmation modals—carry elevation (`0 8px 24px rgba(16, 24, 40, 0.12)`).

## Shapes

Sharp, utilitarian radii keep dense data tables and forms structured while pills clearly distinguish status chips and user avatars.

```yaml
rounded:
  control: 6px
  DEFAULT: 6px
  card: 10px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and functional: `100ms` ease-out for hover/focus state changes on table rows and buttons, and `200ms` deceleration for right-hand drawers and modals. No decorative loops or layout-shifting animations.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, factual, operational. No marketing buzzwords, no exclamation marks, no emoji.
- **Capitalization:** Sentence case for headings, buttons, form labels, and banners; uppercase `11px` tracking `+0.4px` for table headers and sidebar group labels.
- **Formatting:** Currency always formatted as `EGP 41,999` (or `EGP 7.49M` in summary KPIs); dates as `30 Nov 2026`; times in 24-hour format (`14:35`).
- **Guardrails & Empty States:** Always state the exact permission or branch scope reason when an action is restricted (e.g., *"You are viewing Beni Suef data only"*, *"You cannot approve your own page"*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
