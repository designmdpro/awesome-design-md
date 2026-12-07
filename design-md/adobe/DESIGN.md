---
version: "1.0.0"
name: Adobe Design System
description: Editorial commerce system for Adobe — cinematic full-bleed photography, black-weight Adobe Clean Display headlines with aggressive negative tracking, pill CTAs, and frosted-glass navigation chips over imagery.
colors:
  primary: "#3B63FB"
  on-primary: "#FFFFFF"
  secondary: "#EB1000"
  on-secondary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  surface-dim: "#F3F3F3"
  surface-container: "#E9E9E9"
  on-surface-variant: "#292929"
  inverse-surface: "#000000"
  inverse-on-surface: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Adobe Clean Display
    fontSize: 80px
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Adobe Clean Display
    fontSize: 56px
    fontWeight: 900
    lineHeight: 1
    letterSpacing: -0.03em
  headline-sm:
    fontFamily: Adobe Clean Display
    fontSize: 24px
    fontWeight: 900
    lineHeight: 1
    letterSpacing: -0.04em
  body-lg:
    fontFamily: Adobe Clean
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.4
  body-md:
    fontFamily: Adobe Clean
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Adobe Clean
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.43
  nav-item:
    fontFamily: Adobe Clean
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.29
rounded:
  sm: 4px
  md: 8px
  lg: 16px
  xl: 26px
  full: 999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 64px
  gutter: 24px
  container-max: 1920px
components:
  button-primary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  button-primary-on-dark:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  button-accent:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  nav:
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.nav-item}"
    padding: "{spacing.md}"
  card-glass:
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  banner-promo:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    padding: "{spacing.sm}"
---

## Overview

Adobe.com is a gallery-grade commerce surface: the entire first viewport is a single cinematic photograph — a creator's desk with a laptop running Firefly — with the nav floating directly on the image. Typography is the star: Adobe Clean Display at Black weight (900) with brutal -4% tracking, set huge and confident ("Save up to 60% on Firefly."). Everything else defers to it — monochrome chrome, pill CTAs in pure black or white, and a dock of frosted-glass chips (white at 8% with an inset hairline) offering audience shortcuts. Adobe Red appears only as tiny product badges; the promo bar carries the one saturated CTA in a bright corporate blue.

## Colors

- **Primary / "Offer Blue" (#3B63FB):** Reserved for the promotional pill ("See offers") and focus rings — the single saturated action color.
- **Secondary / "Adobe Red" (#EB1000):** Brand-mark red used only inside product icons and tiny badges, never buttons or fills.
- **On Surface (#000000) / Surface (#FFFFFF):** True black and true white — Adobe runs a hard monochrome system: black text on white sections, white type on photography.
- **Surface Dim (#F3F3F3) / Container (#E9E9E9):** Cool light-gray content bands.
- **Glass:** Over imagery, controls use `white @ 8%` fills, `white @ 11–24%` hairline borders, and a 1px inset white ring (rgba(255,255,255,0.11)) — a frosted, not opaque, material.
- **Overlay:** `#000000 @ 44%` darkens heroes where needed for text legibility.

## Typography

- **Display:** **Adobe Clean Display Black** (900) — 80px/76px heroes and 56px section heads with extreme -3.2px to -1.68px tracking (≈ -3% to -4%); tight to the point of optical collision. Black ink on light, white on imagery.
- **Sub-heads:** Adobe Clean Display 24px/24px, still 900 with -0.96px tracking.
- **Body:** **Adobe Clean** 400 — 20px hero support copy, 16px running text; 700 for emphasis.
- **Buttons & nav:** Adobe Clean 700 at 14px — bold, compact, sentence case.

## Layout

- **Grid:** Expansive 1920px max container — edge-to-edge photographic heroes with content inset ~40px from the margins.
- **Hero:** Full-bleed image; nav overlays it transparently; headline block left-aligned at mid-height; a horizontal chip dock pinned to the bottom edge.
- **Promo bar:** Thin white strip above the hero carrying the offer sentence and the single blue pill.
- **Chips dock:** A row of frosted-glass audience cards ("Creativity and design", "PDF and document essentials") with icon, label, and chevron.

## Elevation & Depth

Nearly flat — the only shadow is a faint `0 4px 12px rgba(0,0,0,0.06)` ambient under floating panels. Depth on dark imagery comes from **glass materiality**: translucent fills + inset white 1px rings, plus backdrop blur. No colored or drop shadows on cards.

## Shapes

Pill-first for controls: buttons and inputs are **999px fully rounded**. Cards, chips, and panels use **16px** (sometimes 22–32px top-only rounding on sheet containers); small elements drop to 4–8px. Squared shapes are essentially absent below the card level.

## Motion & Micro-interaction

Material-flavored easing: `background-color`, `border-color`, and `color` transition over **300ms cubic-bezier(0.42,0,0,1)**; transforms run 150–300ms on the same curve; image reveals and parallax use slower **750ms ease** transforms; fades run **500ms**; link color flips are a quick 100ms. Keep animation on `transform`/`opacity`, never layout properties; the hero's autoplay video must respect `prefers-reduced-motion`.

## Voice & Content Strategy

Punchy, offer-led product marketing. Headlines are bold claims with full stops — "Save up to 60% on Firefly." — followed by one-line functional descriptions ("Quickly create images, video, and audio with top AI models from Adobe, Google, OpenAI, and more."). Offer details are compressed and linked ("Ends Dec 6. See terms."). CTAs are two-word imperatives: "Save now", "See offers", "Sign in".

## Components

- **Pill button (primary):** Black fill, white 14px/700 label, 999px radius (~6px 16px padding) on light sections; inverts to white fill + black label over imagery ("Sign in", "Save now").
- **Accent pill:** #3B63FB fill, white label — promo-bar offers only.
- **Glass chip:** 16px-radius frosted card — `white @ 8%` fill, inset white hairline ring, icon + Adobe Clean Display 24px label + chevron — used for the bottom navigation dock.
- **Nav:** Transparent bar over the hero — Adobe wordmark, 14px/700 dropdown items, grid icon, and a white "Sign in" pill.
- **Promo banner:** White strip with black offer copy and the blue accent pill.
- **Cards:** 16px-radius white cards on light bands; video play affordances are circular.

## Do's and Don'ts

- Do set every headline in Adobe Clean Display Black 900 with -3% to -4% tracking — the dense, inked look is the signature.
- Do keep controls pill-shaped; cards cap at 16px radius.
- Do float nav and chips over imagery as frosted glass — never solid bars.
- Do keep the palette monochrome; reserve blue for promo CTAs and red for brand marks only.
- Do use a black overlay (~44%) only where photography threatens headline legibility.
- Don't add drop shadows to cards or buttons — depth is translucency and hairline rings.
- Don't use uppercase or letter-spacing expansion on labels — buttons stay bold sentence case.
- Don't introduce additional accent colors; the product icons carry all the color.
