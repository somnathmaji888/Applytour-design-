---
name: "Applytour — Adventure & Tour Marketplace"
description: "Clean, high-trust mobile-first light design system for an Indian group adventure and verified tour marketplace."
---

## Overview

Applytour is a mobile-first group adventure and verified tour marketplace built for travelers in India. The interface prioritizes clarity, trust, and effortless onboarding. A crisp white canvas, deep slate typography, and a focused teal accent establish immediate reliability without visual noise.

The aesthetic follows a **Modern Minimalist** approach: generous negative space, restrained hairline borders, minimal ambient shadows, and rounded tactile controls optimized for one-handed smartphone use.

## Colors

The palette pairs a clean white ground with deep slate ink (`#0F172A`) for maximum legibility and a vibrant teal primary accent (`#0D9488`) for key calls to action and active states.

- **Teal Accent (`#0D9488`):** Reserved for primary action buttons, active tab indicators, and brand focal points.
- **Dark Slate (`#0F172A`):** Primary ink for headings, labels, and input values on light surfaces.
- **Tonal Neutrals & Surfaces:** Soft cool-neutral tints (`surface-container-low`, `surface-container`) separate segmented controls and secondary containers without heavy shadows.
- **Outline & Hairlines:** Subtle neutral borders (`outline-variant`) define input fields and secondary social buttons cleanly.

```yaml
colors:
  teal-accent: "#0D9488"
  teal-deep: "#006A61"
  teal-tint: "#F2FFFC"
  amber-tint: "#FEF3C7"
  amber-deep: "#92400E"
  dark-slate: "#0F172A"
  light:
    primary: "#006A61"
    on-primary: "#FFFFFF"
    primary-container: "#B3FFF3"
    on-primary-container: "#00201D"
    secondary: "#3F6560"
    on-secondary: "#FFFFFF"
    surface: "#FFFFFF"
    on-surface: "#0F172A"
    surface-container-low: "#F8FAFC"
    surface-container: "#F1F5F9"
    surface-container-high: "#E2E8F0"
    on-surface-variant: "#475569"
    outline: "#64748B"
    outline-variant: "#CBD5E1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
```

## Typography

**Red Hat Text** provides geometric clarity and approachable authority for headings and brand marks, paired with **Radio Canada Big** for crisp, legible form labels, inputs, and body copy on smartphone viewports. **Source Code Pro** is available for verification codes or tabular references.

```yaml
typography:
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Text"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Red Hat Text"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Red Hat Text"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
```

## Layout & Spacing

The layout follows a **Mobile-First Fluid Grid** (`390px` base viewport) with generous `24px` horizontal page margins and a strict `4px` / `8px` spacing rhythm. Form controls maintain a comfortable `48px` minimum touch target height, with `16px` vertical gaps between stacked fields and `24px` between major form groups.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **Low-Contrast Outlines and Tonal Layers** rather than heavy drop shadows. Primary surfaces sit on pure white (`#FFFFFF`), segmented tab tracks use `surface-container` (`#F1F5F9`), and active tab pills or elevated cards use subtle `1px` borders (`outline-variant`) with minimal shadow (`shadow-sm` or flat tonal separation).

## Shapes

Controls use friendly, modern rounded corners that feel approachable on mobile. Input fields, segmented controls, and primary action buttons share a consistent `12px` (`md`) radius, while inner segmented tab pills step down to `8px` (`DEFAULT`) for nested geometric harmony.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Focus rings, tab switches, and button presses respond within `150ms` using an ease-out curve. Nothing animates purely for decoration, and all transitions respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, trustworthy, and grounded. Avoids hype or travel clichés.
- **Capitalisation:** Sentence case for subtitles, helper text, and legal notes; Title Case for short button labels and tab titles (`Log In`, `Sign Up`, `Create Account`, `Continue with Google`).
- **Button and action labels:** Direct verb phrases (`Log In`, `Create Account`, `Continue with Google`).
- **Trust cues:** Concise, transparent microcopy ("Verified group tours & shared departures", "By continuing, you agree to our Terms of Service & Privacy Policy").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
