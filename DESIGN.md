---
name: "Mootion 3.0 Design System"
description: "Mootion 3.0 overall product design system extracted from Figma tokens (Poppins 400/500/600, #3021D9 brand purple, #F7F7F7 neutral canvas, 999px pill actions) plus Agentic UI patterns used in AutoFlow."
---

## Overview

Mootion 3.0 AutoFlow is a desktop web application for end-to-end multi-agent AI video creation. Every visual parameter strictly matches the production Mootion 3.0 Figma design tokens: **Poppins** is the sole brand typeface (using strictly weights `400 Regular`, `500 Medium`, and `600 SemiBold` — never `700 Bold`, never Mulish or Instrument Sans), paired with a `#F7F7F7` neutral canvas, pure `#FFFFFF` cards (`16px` radius, `1px solid #0000001F`), `#3021D9` brand purple, `#EDEAFF` soft purple highlights, and `999px` full-pill buttons (`h-[40px]`).

## Colors

Strict alignment with Mootion 3.0 Figma variables:

```yaml
colors:
  brand:
    bg-brand: "#3021D9"
    text-brand: "#3021D9"
    border-selected: "#3021D9"
    purple-30: "#EDEAFF"          # Prompt bubble & countdown progress fill
  neutral:
    bg-secondary: "#F7F7F7"       # Page canvas background
    bg-default: "#FFFFFF"         # Primary cards & containers
    bg-loading: "#E6E6E6"         # Loading / skeleton slots
    bg-cover-blur: "#F7F7F7D9"    # Sticky glass top bar (with 60px backdrop blur)
    bg-cover-light: "#0000001F"   # Subtle pill/badge overlay (e.g. credit pill on primary button)
    bg-cover-dark: "#00000099"    # Dark media scrim
    text-primary: "#000000E5"     # 90% black primary copy
    text-secondary: "#00000099"   # 60% black secondary copy
    text-tertiary: "#0000005C"    # 36% black hints / captions
    text-white-primary: "#FFFFFF"
    border-default: "#0000003D"   # 24% black active/default border
    border-disable: "#0000001F"   # 12% black card hairline border
  semantic:
    success: "#1F6B4B"            # Notion/Gemini muted sage-emerald ink
    success-container: "#EDF6F1"  # Whisper-soft sage wash
    on-success-container: "#1F6B4B"
    warning: "#8F5B14"            # Notion/Perplexity muted warm ochre ink
    warning-container: "#FBF4E9"  # Warm parchment wash
    on-warning-container: "#8F5B14"
    error: "#A63A32"              # Notion muted terracotta-crimson ink
    error-container: "#FBF0EF"    # Whisper-soft rose wash
    on-error-container: "#A63A32"
```

## Typography

**Poppins** (`font/brand`) is used exclusively across all UI headings, body copy, agent logs, buttons, and metadata. **Only weights 400 (Regular), 500 (Medium), and 600 (SemiBold) are permitted** (never 700 Bold). Use `font-variant-numeric: tabular-nums` on Poppins for credits, durations, and countdowns.

```yaml
typography:
  strong-small-headline:          # Figma: Strong headline/Strong small headline
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  small-headline:                 # Figma: Headline/Small headline
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  strong-large-body:              # Figma: Strong body/Strong large body
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  large-body:                     # Figma: Body/Large body
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  strong-medium-body:             # Figma: Strong body/Strong medium body
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  medium-body:                    # Figma: Body/Medium body
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  caption-medium:                 # Minimum 12px legibility floor for micro-badges/meta
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  caption-regular:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop workspace (`1440×960`) with a centered single-flow column (`max-w-[1000px]`) beneath a full-width sticky top navigation bar (`80px` height, `bg-[#F7F7F7D9]` + `backdrop-blur-[60px]`). Inside the flow, a fixed `90px` left timeline rail houses the `64px` circular agent avatars and vertical connector line, paired with an `898px` fluid content column (`gap-12px`).

```yaml
spacing:
  spacer-2: 2px
  spacer-4: 4px
  spacer-6: 6px
  spacer-8: 8px
  spacer-10: 10px
  spacer-12: 12px
  spacer-16: 16px
  spacer-24: 24px
  spacer-40: 40px
```

## Shapes, Elevation & Blur

- **Card radius**: `16px` (`rounded-[16px]`) with `1px solid #0000001F` (`border/disable`).
- **Highlighted decision / handoff card** (e.g., `What do you prefer next?`): `2px solid #3021D9` (`border/selected`) + `Shadow 3`.
- **Buttons**: ALL primary and secondary action buttons are **full pills** (`rounded-[999px]`, `h-[40px]`, `px-[24px]`, `py-[10px]`, `Poppins Medium 14px/20px`).
  - Primary filled button: `bg-[#3021D9] text-white` (with optional credit badge `bg-[#0000001F] rounded-[4px] px-[4px] h-[20px]`).
  - Secondary outlined button: `border border-[#3021D9] text-[#3021D9] bg-white` (countdown state uses `#EDEAFF` progress fill inside the pill).
- **Small / Medium radii**: `radius/small: 4px`, `radius/medium: 8px`, `radius/full: 999px`.
- **Shadow 3**: `0px 6px 12px 0px rgba(3, 4, 71, 0.10), 0px 0.8px 4px 0px rgba(3, 4, 71, 0.08)` (used on floating cards, Steer Bar, Async Toast, and highlighted Handoff Card).
- **Blur**: `backdrop-filter: blur(60px)` on `#F7F7F7D9` sticky surfaces.

## Motion & Micro-interaction

```yaml
motion:
  state-change:
    duration: 120ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- Calm, transparent, collaborative tone; Sentence case for headings and buttons.
- Action labels are verb-led and outcome-specific (`Animate all`, `Skip animation (5s)`, `Retry failed (0 credits)`, `Edit project`).
- High-cost or failure states always pair exact numbers with non-destructive safety assurances (`Failed scenes are never charged`, `Never auto-charges`).
