---
version: "1.0.0"
name: Visa Design System
description: Visa's consumer site pairs a saturated Visa Blue hero with a proprietary VisaSans typeface, oversized editorial headlines, pill-shaped CTAs, and generous whitespace to make digital payments feel aspirational yet trustworthy.
colors:
  primary: "#1434CB"
  on-primary: "#FFFFFF"
  primary-container: "#1A1F72"
  on-primary-container: "#D9DFFB"
  secondary: "#02115A"
  on-secondary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1A1A1A"
  surface-container: "#F7F7F7"
  on-surface-variant: "#5C5C5C"
typography:
  headline-display:
    fontFamily: VisaSans
    fontSize: 58px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.022em
  headline-lg:
    fontFamily: VisaSans
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.03em
  title-md:
    fontFamily: VisaSans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.1
  body-md:
    fontFamily: VisaSans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: VisaSans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: VisaSans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.1
  label-sm:
    fontFamily: VisaSans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.1
rounded:
  sm: 4px
  md: 8px
  lg: 16px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  gutter: 24px
  container-max: 1440px
components:
  button-primary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
    height: 48px
  button-primary-inverse:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
    height: 48px
  nav-link:
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
  card-story:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  footer:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xl}"
---

## Overview

Visa's consumer homepage is a premium lifestyle editorial wrapped in the brand's signature blue. Full-bleed photography of travel and everyday moments sits under a saturated Visa Blue hero, while oversized white headlines promise "extraordinary experiences." The mood is aspirational and warm rather than transactional — payments infrastructure sold through emotion. Density is low: wide hero bands, icon-led feature rows, and card-based story tiles breathe on white space. The audience is mainstream cardholders, so everything feels approachable: pill buttons, plain-language CTAs, soft iconography.

## Colors

- **Primary — Visa Blue (#1434CB):** The electric blue used for hero backgrounds, the logotype, and primary actions on light surfaces. It carries the whole brand; never dilute it with gradients against the pure field.
- **Primary Container — Deep Navy (#1A1F72):** Visa's classic dark navy, used for footer bands and the darkest overlays where the brand needs gravity.
- **Secondary — Midnight (#02115A):** The near-black navy behind the darkest sections and legal/footer areas.
- **On Primary Container — Periwinkle Mist (#D9DFFB):** A pale blue-lavender tint used for secondary text and icons sitting on brand-blue surfaces.
- **Surface (#FFFFFF) / Surface Container (#F7F7F7):** Content rests on pure white cards and feature rows; the faintest gray separates bands without visible borders.
- **On Surface (#1A1A1A) / On Surface Variant (#5C5C5C):** Near-black headline ink and a mid-gray for supporting copy and captions.

## Typography

Everything is set in **VisaSans**, the proprietary grotesque, in Regular (400) and Semibold (600).

- **Display headlines:** Semibold at 58px with tight 1.1 line-height and −0.022em tracking — confident, compact, slightly condensed in feel.
- **Section headlines:** 44px Semibold keeps the same tightened rhythm.
- **Titles:** 20px Semibold labels story cards and feature rows.
- **Body:** 16px and 14px Regular with restrained line-heights (≈1.3–1.4); copy blocks stay short.
- **Labels:** 14px Semibold inside pill buttons and nav items; never uppercase-shouted.

## Layout

A centered container up to ~1440px wide organizes full-bleed heroes, then alternating white/light-gray bands. Spacing runs on a 4/8px grid: 16px in-component rhythm, 24–32px between elements, and 48px+ between major sections. Feature rows use icon + headline + one-line description in four-up grids.

## Elevation & Depth

Depth is almost flat. Separation comes from the saturated color fields and tonal bands, not shadows — the only observed shadow is a faint `0 2px 8px rgba(0,0,0,0.1)` on floating circular controls. Use hairline-free white surfaces and let the blue carry hierarchy.

## Shapes

- **Pills (9999px):** Primary CTAs and carousel controls are fully rounded — the signature interactive shape.
- **Small radii (4–8px):** Inputs, menus, and media tiles get minimal rounding.
- **Circles (50%):** Icon buttons and carousel arrows.

## Motion & Micro-interaction

Motion is restrained and functional: color transitions run ~200ms on a standard cubic-bezier(0.4, 0, 0.2, 1) curve for hovers and state changes. Carousel slides and reveal animations use longer 300–600ms ease-out transforms. Honor `prefers-reduced-motion` for the hero carousel's autoplay and slide transitions; never animate layout properties.

## Voice & Content Strategy

Copy is short, warm, and benefit-led. Headlines are sentence-case promises ("Turn everyday spending into extraordinary experiences," "Your security is our priority"). CTAs are verb-first and concrete: "Explore card benefits," "Set up purchase alerts," "Get support." Legal footnotes stay compact and unobtrusive.

## Components

- **Primary CTA (light hero):** White pill, near-black text, 48px tall with ~24px horizontal padding — inverts on dark sections to a Visa Blue pill with white text.
- **Nav:** White bar, logo left, blue or dark text links, pill hover states; a locale selector sits at the far right.
- **Feature rows:** Blue-tinted circular icon + 14–16px semibold title + one-line gray description.
- **Story cards:** White tile, image top, 20px title, short excerpt — used in "What's new at Visa."
- **Footer:** Deep navy field with white text, multi-column link groups, and periwinkle secondary text.

## Do's and Don'ts

- Do use full-bleed photography under solid Visa Blue overlays — not gradients of competing hues.
- Do keep CTAs as pills; rectangular buttons read as off-brand.
- Do set display type in VisaSans Semibold with negative tracking.
- Don't introduce drop shadows deeper than the faint floating-control shadow.
- Don't use uppercase for buttons or eyebrows; Visa stays sentence case.
- Don't crowd the hero — headline, one line of copy, one CTA.
- Do keep iconography circular and blue-tinted on feature rows.
