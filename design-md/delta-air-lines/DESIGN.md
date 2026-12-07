---
version: "1.0.0"
name: Delta Air Lines Design System
description: Premium utilitarian airline system — a deep navy masthead, signature Delta red reserved for primary actions, Whitney typography, small radii, and a dense booking-widget layout.
colors:
  primary: "#E01933"
  on-primary: "#FFFFFF"
  secondary: "#0066CC"
  on-secondary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#001E3C"
  surface-container: "#DFE0E6"
  inverse-surface: "#001E3C"
  inverse-on-surface: "#FFFFFF"
  neutral: "#3E414F"
  neutral-variant: "#9599AC"
  outline: "#DFE0E6"
  error: "#C01933"
typography:
  headline-lg:
    fontFamily: Whitney
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.25
  headline-md:
    fontFamily: Whitney
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
  title-md:
    fontFamily: Whitney
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.33
  body-lg:
    fontFamily: Whitney
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Whitney
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: Whitney
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.29
  label-sm:
    fontFamily: Whitney
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.5
  nav-link:
    fontFamily: Whitney
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
rounded:
  sm: 4px
  md: 6px
  lg: 8px
  xl: 14px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 32px
  xxl: 48px
  gutter: 16px
  margin: 24px
  container-max: 1152px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  button-primary-hover:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.sm}"
    padding: "{spacing.lg}"
  tab-booking:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  card-offer:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  nav:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.nav-link}"
    padding: "{spacing.lg}"
---

## Overview

Delta's homepage is a precision tool, not a brochure. A deep navy masthead carries the brand; beneath it, a white booking widget dominates the viewport with tabs for Flights, Stays, Cars, Vacations, and Cruises and a single red "Find Flights" button. Below the fold, full-width editorial photography sells the SkyMiles Amex offer. The personality is premium-utilitarian: tight Whitney typography, hairline-bordered form fields, small radii, and color used with extreme discipline — red means "act", blue means "link", navy means "brand".

## Colors

- **Delta Red (#E01933):** The signature action color — Log in, Find Flights, Learn More. A darker #C01933 covers hover/error-adjacent states.
- **Midnight Navy (#001E3C):** Masthead, footer, and headline text; the brand's institutional backbone.
- **Link Blue (#0066CC):** Inline links and secondary interactive text ("Advanced Search").
- **Slate (#3E414F) / Gray (#9599AC):** Primary and secondary body text neutrals.
- **Cool Hairline (#DFE0E6):** Borders on inputs, dividers, and disabled surfaces.
- **White (#FFFFFF):** All working surfaces — the booking card, nav tabs, inputs.

## Typography

Single-family system in **Whitney**, Delta's corporate sans.

- **Headlines (32/24px, 600):** Section and offer titles; semi-bold, never heavier.
- **Title (18px, 600):** Card titles and footer group headers.
- **Body (16/14px, 400):** Form labels, descriptions, and footer links.
- **Labels (14/12px, 600):** Button text and tab labels — semibold for clickability.
- **Nav (16px, 500):** Masthead links in medium-weight white.

## Layout

Dense but ordered. The masthead and booking widget form one continuous control surface; the booking form is a single row of airport, trip-type, date, and passenger fields ending in the red submit. Content maxes around **1152px**. Spacing uses a **4px base** with 12/16/32/48px as the working values; form fields carry generous 16px internal padding to stay touch-friendly.

## Elevation & Depth

Essentially flat with hairline definition. The booking widget separates from the hero image via a thin border and a barely-there navy-tinted ambient shadow (rgba(0,45,89,…) at 2–5% opacity, wide blur). Tonal contrast — navy chrome over white surfaces — does most of the layering work.

## Shapes

Engineered and compact. Inputs and buttons share a **4px** radius; booking tabs and tiles step up to **6–8px**; large offer cards reach **14px**; avatar and toggle elements go fully round. Nothing decorative — radii exist to soften touch targets.

## Motion & Micro-interaction

Fast and functional. Color/state feedback lands in **75–150ms**; small transforms use **200ms cubic-bezier(0, 0, 0.2, 1)**. Longer settles (up to 500ms ease) appear on menu or panel transitions. The philosophy is snappy utility — motion should confirm an action, never delay a booking.

## Voice & Content Strategy

Functional, reassuring travel copy. Labels are precise nouns and verbs — "Book", "Check-in", "My Trips", "Flight Status", "Round Trip", "Depart - Return". Marketing lines are brief and benefit-led: "As High As 80K Miles*", "Learn your offer…". Legal footnotes are ever-present ("*Minimum spend required. Terms apply."). Sentence case, no exclamation points — the tone is a competent concierge.

## Components

- **Primary Button:** Delta red fill, white semibold label, 4px radius — one per view ("Find Flights", "Log in", "Learn More").
- **Secondary/Text Button:** White or transparent with link-blue text for "Advanced Search" and utility actions.
- **Booking Tabs:** Icon + label pills (Flights, Stays, Cars, Vacations, Cruises) on the navy/white band.
- **Form Fields:** White inputs with hairline borders, 4px radius, large 16px padding; airport fields show big airport codes over city sublabels.
- **Offer Hero:** Full-bleed photography with a left-aligned white text block and red CTA.
- **Checkbox Row:** Booking modifiers ("Shop with Miles", "Include Basic") as hairline squares with small labels.

## Do's and Don'ts

- Do keep red exclusive to primary actions and the logo — never decorative red.
- Do use navy for chrome (header/footer) and white for working surfaces.
- Do keep form fields on the 4px-radius hairline-border system for a unified tool feel.
- Do write concise, noun-driven labels; this UI serves users in a hurry.
- Don't round corners aggressively — softness is not the brand language.
- Don't use shadows for hierarchy; rely on tonal bands and hairlines.
- Don't stack multiple red buttons in one view; there is exactly one primary action.
- Don't use display or serif typefaces — Whitney covers every level.
