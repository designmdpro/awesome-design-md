---
version: "1.0.0"
name: Booking.com Design System
description: A dense, trust-first travel commerce system built around Booking.com's deep blue chrome, bright action blue, and yellow deal accents. Bold proprietary display type, compact system-sans body copy, hairline-bordered cards, and a prominent yellow-framed search bar make the interface feel utilitarian, energetic, and conversion-focused.
colors:
  primary: "#006CE4"
  on-primary: "#FFFFFF"
  primary-hover: "#0057B8"
  primary-container: "#F0F6FF"
  on-primary-container: "#003B95"
  secondary: "#003B95"
  on-secondary: "#FFFFFF"
  tertiary: "#FFB700"
  on-tertiary: "#242424"
  tertiary-container: "#FFFAEC"
  on-tertiary-container: "#946800"
  surface: "#FFFFFF"
  on-surface: "#1A1A1A"
  surface-container: "#F5F5F5"
  on-surface-variant: "#595959"
  inverse-surface: "#1A1A1A"
  inverse-on-surface: "#F5F5F5"
  outline: "#868686"
  outline-variant: "#E7E7E7"
  error: "#D4111E"
  on-error: "#FFFFFF"
  error-container: "#FFF5F5"
  on-error-container: "#420A0E"
  success: "#008234"
  on-success: "#FFFFFF"
  success-container: "#F1FEF6"
  on-success-container: "#083019"
  callout: "#F56700"
  on-callout: "#242424"
typography:
  headline-display:
    fontFamily: Blue Sans
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1.29
  headline-xl:
    fontFamily: Blue Sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
  headline-lg:
    fontFamily: Blue Sans
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.33
  headline-md:
    fontFamily: Blue Sans
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
  featured-lg:
    fontFamily: Blue Sans
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.33
  body-lg:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-lg:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  strong-md:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.43
  label-sm:
    fontFamily: system-ui
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.5
  caption:
    fontFamily: system-ui
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  full: 9999px
spacing:
  base: 4px
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px
  huge: 64px
  massive: 96px
  gutter: 16px
  margin: 24px
  container-max: 1140px
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0.4, 0.8)
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0, 0, 0.4, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 1, 0.8)
  page-transition:
    duration: 480ms
    delay: 0ms
    timingFunction: cubic-bezier(0, 0, 0.4, 1)
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    height: 36px
  button-secondary-hover:
    backgroundColor: "{colors.primary-container}"
    textColor: "{colors.primary-hover}"
  button-nav:
    backgroundColor: transparent
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    height: 48px
  input-default:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    height: 48px
  search-submit:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
    height: 56px
  search-submit-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  card-subtle:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  chip-filter:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
    height: 44px
  nav:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    padding: "{spacing.sm}"
    height: 116px
  badge-accent:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  badge-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.on-success}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  badge-callout:
    backgroundColor: "{colors.callout}"
    textColor: "{colors.on-callout}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
---

## Overview

Booking.com is a high-density travel marketplace designed for fast comparison and confident action. The experience feels practical rather than aspirational: large campaign imagery supplies the emotion, while the interface itself stays direct, rectangular, and search-led. The dominant first impression is the deep Booking blue header, followed immediately by a hero and a yellow-framed search form that visually pulls the user into the booking funnel.

The audience is broad and global, so the system favors familiar patterns over experimentation. Navigation is explicit, forms are large, prices and review scores are emphasized, and reassurance copy is never far from a transaction. Photography and illustration do most of the brand warmth; the core UI remains crisp, compact, and engineered for conversion.

## Colors

The palette is anchored by two blues and one deal yellow.

- **Action Blue (`primary`, #006CE4):** The main interactive color for Search, Explore, links, selected filters, and other forward-moving actions. Use it sparingly enough that the primary action remains obvious.
- **Action Blue Hover (`primary-hover`, #0057B8):** The darker hover/pressed state for filled blue actions.
- **Booking Blue (`secondary`, #003B95):** The deep brand navy used for the global header, important badges, and occasional brand panels. It is a navigational/brand surface, not the default button color.
- **Deal Yellow (`tertiary`, #FFB700):** The signature accent for the search frame, Genius/loyalty moments, deadlines, and promotional emphasis. Yellow is attentional punctuation, not a general background wash.
- **Surface (`surface`, #FFFFFF) and Subtle Surface (`surface-container`, #F5F5F5):** Most content sits on white; dense feature cards and footer-adjacent groupings use the light gray surface.
- **Ink (`on-surface`, #1A1A1A) and Secondary Ink (`on-surface-variant`, #595959):** Text is almost black, with metadata and supporting copy in a mid gray.
- **Hairline (`outline-variant`, #E7E7E7) and Field Border (`outline`, #868686):** Borders are functional separators. Use the lighter value for cards and the stronger value for form controls that need affordance.
- **Error (`error`, #D4111E), Success (`success`, #008234), and Callout (`callout`, #F56700):** Semantic colors are reserved for validation, availability/positive scoring, and urgent commercial notices.

Campaign heroes may use very dark navy or photographic near-black backgrounds. Treat those as media surfaces rather than a separate product theme.

## Typography

The type system pairs **Blue Sans**, Booking.com's proprietary display face, with a system sans-serif for product copy. Blue Sans is heavy, compact, and slightly rounded; it gives promotions and page titles their unmistakable marketplace energy. Body and form text use the platform system stack for performance and legibility.

- **Display:** Use `headline-display` for large hero titles. It is commonly 48px/62px at desktop, weight 800.
- **Headlines:** Section headings use Blue Sans Bold at 32/40, 24/32, or 20/28 depending on hierarchy. Keep sentence case.
- **Featured copy:** Hero subheadlines can use regular Blue Sans at 24/32 when the message is promotional rather than purely functional.
- **Body:** 14px/20 is the dominant product text size; 16px/24 is used for larger explanatory copy and important form text.
- **Labels:** Buttons and selected controls use medium weight (500), while compact emphasis and card titles often use 700.
- **Metadata:** Captions, terms, review counts, and small badges use 12px/18.

Some legacy home and flight surfaces still compute headlines in **Avenir Next**; treat that as a legacy implementation detail. New work should follow Blue Sans for display and headline roles.

## Layout

The layout is a centered, fixed-max-width desktop system with a dense modular grid.

- **Container:** The standard content container is 1140px wide. Keep it centered with fluid side margins.
- **Spacing rhythm:** The system is built on a strict 4px base unit. Common increments are 4, 8, 12, 16, 24, 32, 48, 64, and 96px.
- **Grid density:** Cards commonly form four-across grids on desktop with 16px gutters. Travel inventory is information-dense; avoid oversized empty gaps inside listing cards.
- **Search placement:** The search form is the primary horizontal assembly. It sits at the hero/content boundary, spans most of the container, and uses its yellow outer frame as one continuous visual object.
- **Breakpoints:** Stylesheets use 576px, 1024px, and 1280px breakpoints. Desktop navigation is fully expanded; smaller screens collapse destination categories and horizontal lists into stacked or scrollable patterns.
- **Sections:** Separate major page sections with large vertical whitespace, usually 32–64px, but keep internal card structure compact.

## Elevation & Depth

Depth is restrained. Most hierarchy comes from surface color, hairline borders, typography, and placement rather than heavy shadows.

- Use white cards over white pages with a 1px `#E7E7E7` border when separation is needed.
- Use `#F5F5F5` for quiet feature cards such as the “Why Booking.com?” benefits row.
- Reserve the standard shadow, approximately `0 2px 8px rgba(26,26,26,0.16)`, for floating controls, carousel arrows, popovers, and elevated panels.
- Do not use large diffuse shadows as a decorative card treatment.
- Dialogs use a dimmed page overlay, but routine content should remain flat and immediately readable.

## Shapes

The shape language is compact and rectangular with controlled rounding.

- **4px (`sm`)** is the default radius for buttons, inputs, badges, and small search segments.
- **8px (`md`)** is the standard radius for cards and larger content containers.
- **16px (`lg`)** is rare and reserved for large, soft surfaces when needed.
- **9999px (`full`)** is used for filter chips and selected category pills.
- Circles are used only for icon buttons, avatars, and carousel controls.

The yellow search frame is visually continuous even though individual fields inside it have smaller radii. Preserve that grouped, segmented construction rather than turning the whole search bar into a pill.

## Motion & Micro-interaction

Motion is quick, functional, and almost invisible. Interactive feedback should feel immediate rather than playful.

- Hover, focus, and pressed states use a 120ms cubic-bezier curve.
- Pressed buttons scale very slightly (about 0.98) rather than bouncing.
- Popovers, overlays, and small surfaces appear in roughly 240ms with a decelerating curve and exit more quickly.
- Page-level transitions may take up to 480ms but should still be simple fades or gentle positional movement.
- Do not animate layout-heavy properties when transform or opacity can do the job. Respect reduced-motion preferences.

## Voice & Content Strategy

The copy is direct, concrete, and reassurance-led. It sells through inventory, savings, flexibility, and trust rather than brand poetry.

- **Tone:** Practical, confident, and deal-oriented. Copy is friendly but never whimsical.
- **Capitalization:** Sentence case is the default for headings, buttons, labels, and menu items.
- **Actions:** Use compact outcome-led labels such as “Search”, “Explore”, “Learn more”, “Register”, and “Sign in”.
- **Proof and reassurance:** Pair product claims with numbers or concrete benefits: “300M+ reviews from fellow travelers”, “2+ million properties worldwide”, and “FREE cancellation on most rooms”.
- **Promotions:** Be explicit about value and deadlines: “Up to 40% off your next stay” and “Book before December 2, 2026.”
- **Forms:** Labels describe the decision (“Select dates”, “Select occupancy”), while placeholders use natural travel language (“Where are you going?”, “Airport, city, or station”).
- **Terms:** Keep conditions short and visible (“Terms apply”) rather than hiding uncertainty behind enthusiasm.

## Components

### Buttons

`button-primary` is a filled Action Blue rectangle with white medium-weight text, a 4px radius, and a typical 48px height. Hover darkens to `#0057B8`; active press compresses slightly. Use one dominant filled action per form or card cluster.

`button-secondary` is a compact white button with blue text, used for account actions such as Register and Sign in. It may have a light border in dense chrome. Hover moves toward the pale blue action container rather than inventing a new color.

`button-nav` is transparent white-on-blue chrome for the global header. The active travel vertical is not a filled button; it is outlined as a pill-like rounded capsule inside the navigation row.

Large marketing CTAs and search submit controls may use slightly more horizontal padding than the tokenized single-value padding implies. Keep the same color, typography, radius, and height logic.

### Search and input fields

`input-default` is a 48px-high white field with a 4px radius and compact 14px text. Inputs rarely float alone: destination, dates, occupancy, and submit are grouped into a single horizontal search assembly. On the homepage the outer assembly receives the yellow `#FFB700` frame; individual segments stay white and rectangular.

Use leading icons for field type (search, calendar, person), placeholder copy for examples, and clear labels above or inside the control. Validation should use Error Red without turning the entire form red.

### Cards

`card` is a white 8px-radius content container with hairline separation. `card-subtle` uses the light gray surface for benefit tiles and low-emphasis grouped content. Travel inventory cards combine photography, bold property titles, review scores, badges, and prices in tight vertical stacks. Do not over-pad inventory cards; scanability matters more than luxury spacing.

Offer cards may include small promotional illustrations. Keep text left-aligned and CTAs clearly subordinate to the primary page search action.

### Navigation

`nav` is the deep Booking Blue global header. It combines the wordmark, currency/locale controls, help, property-owner link, and account actions in the top row, with travel verticals in a second row. Icons are simple line/solid hybrids in white. The active vertical uses a thin light outline; do not turn it into a filled white tab.

### Chips, badges, and scores

`chip-filter` is a 44px-high pill with medium 14px text. Selected or interactive chips use Action Blue text and border; inactive chips stay neutral. `badge-accent` is for yellow commercial emphasis, while `badge-success` maps to positive availability and score-related reinforcement. Small square blue or green score badges are part of the travel inventory language and should remain compact.

### Dialogs and floating controls

Dialogs are white, compact, and centered over a dimmed page. Floating carousel controls are circular white buttons with the standard small shadow. Close controls should be explicit and keyboard-focusable.

## Do's and Don'ts

- Do make the search form the most visually important object on travel landing pages.
- Do use Action Blue for the primary forward action; don't use deep Booking Blue as the default filled button color.
- Do use yellow as a frame or small commercial accent; don't fill large content sections with yellow.
- Do keep corners small and consistent; don't mix sharp enterprise rectangles with large consumer-style radii in the same flow.
- Do write sentence-case headings and compact action labels.
- Do surface trust data — reviews, property counts, cancellation, customer service — close to booking decisions.
- Do keep inventory cards dense and scanable; don't add decorative shadows or excessive padding.
- Don't use the browser-default link blue (`#0000EE`) as a design token; links and actions use `#006CE4`.
- Don't invent a dark-mode palette from campaign hero imagery; the observed product UI is light with a blue header.
- Don't let promotional illustration overpower form usability or push the search assembly below the first screen.
