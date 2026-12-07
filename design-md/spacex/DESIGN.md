---
version: "1.0.0"
name: SpaceX Design System
description: A monochrome launch-console identity — full-bleed rocket and launch-pad photography under pure black, off-white D-DIN condensed uppercase headlines, hairline-bordered ghost buttons, Roboto Mono mission clocks, and split-flap odometer stat counters. Zero color, zero ornament; authority comes from scale, density, and the imagery.
colors:
  primary: "#F0F0FA"
  on-primary: "#000000"
  secondary: "#252628"
  on-secondary: "#F0F0FA"
  surface: "#000000"
  surface-container: "#252628"
  on-surface: "#F0F0FA"
  on-surface-variant: "#F0F0FACC"
  inverse-surface: "#F0F0FA"
  inverse-on-surface: "#000000"
  outline: "#F0F0FA59"
  outline-variant: "#F0F0FA1A"
  error: "#BA1A1A"
  on-error: "#F0F0FA"
typography:
  headline-display:
    fontFamily: D-DIN-Bold
    fontSize: 100px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: D-DIN-Bold
    fontSize: 60px
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: -0.017em
  headline-md:
    fontFamily: D-DIN-Bold
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0.02em
  headline-sm:
    fontFamily: D-DIN-Bold
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.02em
  title-md:
    fontFamily: D-DIN
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.083em
  body-lg:
    fontFamily: D-DIN
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: D-DIN
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.0
  label-lg:
    fontFamily: D-DIN
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.0
  label-md:
    fontFamily: D-DIN
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.09em
  label-mono:
    fontFamily: Roboto Mono
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.023em
rounded:
  none: 0px
  sm: 4px
  full: 999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 18px
  lg: 20px
  xl: 30px
  2xl: 40px
  gutter: 30px
  container-max: 1700px
components:
  button-ghost:
    backgroundColor: "#00000080"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.xl}"
  button-ghost-hover:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-lg}"
  nav-bar:
    backgroundColor: transparent
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: "{spacing.md} {spacing.xl}"
  stat-odometer:
    backgroundColor: "#00000080"
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  table-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-md}"
    padding: "{spacing.md} 0"
  input-search:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  footer:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: "{spacing.xl}"
---

## Overview

SpaceX designs, manufactures, and launches rockets and spacecraft, and the
site is built like mission control: pure black chrome, enormous condensed
uppercase headlines, and photography that does all the emotional work —
Starship catching on the tower, Falcon 9 vertical at dusk, engines firing
through steam. The personality is absolute confidence: no color, no
decoration, no rounded friendliness. Just type, hairlines, and hardware.

The palette is the strictest monochrome of the set — a single off-white
(`#F0F0FA`, white with a barely-perceptible blue) at stepped opacities on
pure `#000000`, plus a near-black slate `#252628` for the rare filled
surface. Typography is **D-DIN**, a proprietary DIN-condensed face used
for everything from 100px hero titles to 13px nav links; **D-DIN-Bold**
carries display and headings, while **Roboto Mono** appears only for
machine data — countdown clocks and tabular time codes. Signature details:
split-flap odometer digit boxes for mission counts, hairline-outlined
ghost buttons with arrow glyphs, and hairline-ruled mission tables.

## Colors

Deliberately colorless. SpaceX never uses an accent — interaction is
signaled by opacity steps and black/white inversion alone.

- **Primary — Ice White (#F0F0FA):** All text, icons, and hairline
  borders. Used at full strength for headlines and buttons, ~90%
  (`@0.90`) for nav links, ~80% (`@0.80`, `on-surface-variant`) for table
  cell text, ~35% for border strokes, ~10% for faint tints.
- **Surface — Black (#000000):** The page background everywhere. Content
  sections, the footer, and media scrims are all pure black; photography
  supplies every other tone.
- **Surface Container — Slate (#252628):** Search inputs, table row
  hovers, and dropdown panels — the only lighter surface, usually at 60%
  opacity over black.
- **Scrim — Black @50% (#00000080):** Behind ghost buttons and stat
  boxes so controls stay legible over imagery.
- **Inverse — Off-white/Black:** Button hover state only — fill flips to
  `#F0F0FA`, text flips to `#000000`. There is no light theme; the whole
  site is dark.

## Typography

Two families, three voices:

- **Display — D-DIN-Bold (uppercase):** Condensed, squared, industrial.
  Vehicle hero titles hit 100px at −1px tracking (`headline-display`);
  page/section headlines run 48–60px with tracking from −0.017em up to
  +0.02em; feature titles 32px. Weight is nominally 400 — the Bold
  family supplies the density. Always uppercase.
- **Text — D-DIN:** Body copy, nav links, and button labels all sit at
  16px. Paragraphs run line-height 1.5 (`body-lg`); nav links use 13px
  at weight 700 with 0.09em tracking, uppercase (`label-md`). Buttons
  are 16px D-DIN uppercase with a thin arrow glyph appended.
- **Data — Roboto Mono:** Reserved for countdown clocks ("T-1D
  01:02:39"), mission elapsed times, and tabular date columns —
  uppercase, 16px, slight tracking. Anything the computer would print.

## Layout

A ~1700px max container inside edge-to-edge media panels; heroes are
full-viewport with text blocks anchored to the lower-left or centered.

- **Rhythm:** 8px base; component spacing clusters at 12/18/20/30/40px.
  Heroes occupy the full viewport; interior sections stack photo panels
  with alternating left/right text placement.
- **Hero anatomy:** Eyebrow (date range or countdown, `label-md` or
  `label-mono`) → display headline → ghost button — all bottom-left
  anchored, ~65px from the edges.
- **Feature rows:** On vehicle pages, half-width imagery pairs with a
  text column (title `headline-sm`, one short paragraph, ghost button)
  on black.
- **Carousels:** Full-bleed capability slides ("STARSHIP CAPABILITIES")
  use edge-anchored ‹ › arrows and small dot indicators bottom-center.

## Elevation & Depth

Flat by doctrine; layering comes from translucency, not shadows.

- **Hairlines:** 1px `outline` (`#F0F0FA59`, 35% ice-white) rules edge
  every ghost button, stat box, table header, and dropdown. Row
  separators in mission tables are even fainter (`outline-variant`,
  ~10%).
- **Scrims:** `rgba(0,0,0,0.5)` behind any control that must sit on
  photography. There are no box-shadows anywhere in the system.

## Shapes

Nearly square. Buttons, stat digit boxes, search inputs, and dropdowns
share a single 4px radius (`sm`); the only fully round element is the
occasional icon circle (50%). Cards and panels are sharp-cornered
rectangles. The grid is invisible — no visible borders except hairline
rules on functional elements.

## Motion & Micro-interaction

Motion is slow, cinematic, and confidence-coded:

- **Hover fills:** Ghost buttons invert over `0.5s` with SpaceX's
  signature ease `cubic-bezier(0.19, 1, 0.22, 1)` — background fills
  ice-white, text turns black. Nav links and table rows use the same
  0.5s easing on color/background-color.
- **Reveal animations:** Hero buttons animate in on load —
  `translateY(300%) → 0` over 0.75s ease-in-out after a 1s delay
  (`reveal-button` keyframes), creating the staged launch-sequence feel.
- **Odometer stats:** The completed-missions/landings/reflights counters
  are split-flap digit boxes that count up — mechanical, not flashy.
- **Video heroes:** Launch footage loops behind headlines; motion is in
  the media, not the chrome.

## Voice & Content Strategy

Terse, technical, absolute. Headlines are mission designations
("STARSHIP FLIGHT 15", "NROL-136 MISSION") or capability nouns in all
caps. Body copy is one or two declarative sentences, never marketing
fluff: "SpaceX engineers are working to solve one of the most difficult
engineering challenges in history: developing a fully, rapidly reusable
rocket." Labels are engineering-register: "COMPLETED MISSIONS",
"RETURN DATE AND TIME", "TIME ON-ORBIT". CTAs are verbs — "WATCH",
"STARMIND", "LEARN MORE" — always followed by the → glyph.

## Components

- **Ghost Button (`button-ghost`):** 1px `outline` border, 50%-black
  scrim fill, `label-lg` uppercase D-DIN text, `sm` radius, ~12px×30px
  padding, → glyph appended. Hover: `button-ghost-hover` inversion.
- **Top Nav (`nav-bar`):** Transparent over the hero, SPACEX logotype
  left, uppercase `label-md` links (VEHICLES, HUMAN SPACEFLIGHT,
  STARLINK, STARSHIELD, SPACEXSI, TERAFAB, COMPANY, SHOP), bordered
  "UPCOMING LAUNCHES ⌄" selector right.
- **Stat Odometer (`stat-odometer`):** Each digit in its own
  hairline-bordered box at `headline-sm` size; small uppercase caption
  below each group.
- **Mission Table (`table-row`):** Column headers `label-md` at 80%
  opacity with sort carets; rows separated by `outline-variant`
  hairlines; cells uppercase `label-md` at `on-surface-variant`; dates
  right-aligned; mission thumbnails on ongoing rows.
- **Search Input (`input-search`):** Slate fill, `sm` radius,
  placeholder "Search Mission Name", magnifier icon — the only filled
  field in the system.
- **Carousel:** Edge-anchored ‹ › chevrons, dot indicators
  bottom-center, hairline-free.
- **Footer (`footer`):** Pure black strip — centered `label-md`
  uppercase links (CAREERS / UPDATES / PRIVACY POLICY / SUPPLIERS /
  INVESTORS), "© 2026 SPACEX" right-aligned.

## Do's and Don'ts

**Do:**
- Set every headline in D-DIN-Bold, uppercase, large, and tight.
- Put all text in `#F0F0FA` — never pure `#FFFFFF` (except rare accents)
  and never a colored tint.
- Use hairline `outline` borders for interactive elements; keep fills
  transparent or 50% black.
- Anchor hero text bottom-left with the eyebrow → headline → button
  stack.
- Use Roboto Mono for countdowns and tabular time data only.

**Don't:**
- Introduce any accent color — SpaceX has none; blue links, colored
  badges, and gradients are off-brand.
- Use rounded corners beyond the 4px `sm` radius, pill buttons, or soft
  shadows.
- Set long paragraphs in the condensed display face — body copy stays
  D-DIN regular at 16px in a ~450px measure.
- Decorate tables or stats with fills; hairlines and translucency only.
- Add a light theme — the identity assumes dark photographic surfaces.
