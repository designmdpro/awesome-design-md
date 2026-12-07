---
version: "1.0.0"
name: IKEA Design System
description: Democratic-design retail system built on IKEA's Skapa foundations — iconic blue and yellow brand accents over a warm off-white canvas, Noto IKEA typography with tight-tracked bold headlines, pill-shaped buttons and category chips, flat surfaces with hairline borders, and photography-led room-scene cards.
colors:
  primary: "#111111"
  on-primary: "#FFFFFF"
  primary-hover: "#333333"
  secondary: "#0058A3"
  on-secondary: "#FFFFFF"
  tertiary: "#FFDB00"
  on-tertiary: "#111111"
  tertiary-container: "#FFF094"
  error: "#E00751"
  on-error: "#FFFFFF"
  surface: "#FFFEFB"
  on-surface: "#111111"
  surface-container: "#FFFFFF"
  surface-container-low: "#F5F5F5"
  surface-variant: "#DFDFDF"
  inverse-surface: "#111111"
  inverse-on-surface: "#FFFFFF"
  neutral: "#484848"
  outline: "#DFDFDF"
  outline-variant: "#F0EDE8"
  family: "#007CC1"
  positive: "#0A8A00"
  caution: "#CA5008"
  footer: "#806E6E"
typography:
  headline-display:
    fontFamily: Noto IKEA
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Noto IKEA
    fontSize: 51px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.03em
  headline-md:
    fontFamily: Noto IKEA
    fontSize: 46px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.035em
  headline-sm:
    fontFamily: Noto IKEA
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.035em
  title-lg:
    fontFamily: Noto IKEA
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.02em
  title-md:
    fontFamily: Noto IKEA
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.5
  title-sm:
    fontFamily: Noto IKEA
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.022em
  body-lg:
    fontFamily: Noto IKEA
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.62
  body-md:
    fontFamily: Noto IKEA
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.63
  body-sm:
    fontFamily: Noto IKEA
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.57
  caption:
    fontFamily: Noto IKEA
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.25
  label-lg:
    fontFamily: Noto IKEA
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
  label-md:
    fontFamily: Noto IKEA
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.43
  label-sm:
    fontFamily: Noto IKEA
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.32
rounded:
  sm: 4px
  md: 8px
  lg: 28px
  xl: 64px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 60px
  section: 168px
  gutter: 24px
  margin: 24px
  container-max: 1440px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  button-secondary-hover:
    backgroundColor: "{colors.surface-variant}"
    textColor: "{colors.on-surface}"
  button-outline:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  chip-category:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  card:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  tag-family:
    backgroundColor: "{colors.family}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  price-lowered:
    textColor: "{colors.caution}"
    typography: "{typography.label-md}"
  stock-indicator:
    backgroundColor: "{colors.positive}"
  nav-utility:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.body-sm}"
    padding: "{spacing.sm}"
  nav-footer:
    backgroundColor: "{colors.footer}"
  input-search:
    backgroundColor: "{colors.surface-container-low}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  link-inline:
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
  text-secondary:
    textColor: "{colors.neutral}"
    typography: "{typography.body-sm}"
---

## Overview

IKEA's digital identity is "democratic design" made interface: approachable, flat-pack simple, and optimistic. The global site and storefronts share the Skapa design language — a warm off-white canvas, bold tight-tracked headlines, big lifestyle photography in rounded frames, and the two most recognizable brand colors in retail used with discipline: blue for information and identity, yellow for action and delight.

The mood is friendly egalitarianism — "Hej!" greetings, playful copy ("Full-on flower power!"), and prices for small budgets — while the grid stays ruthlessly tidy. Everything is flat: no drop shadows, hierarchy built from tint, border, and type scale. Photography does the emotional work; the UI is a clean frame around warm, lived-in room scenes.

## Colors

- **Primary (#111111):** Skapa "text-and-icon 1" — the near-black behind all primary buttons, body text, the store utility bar, and outline rings. Hover lifts to #333333.
- **Secondary (#0058A3):** IKEA blue. Brand identity, informative messages, consent CTAs, and inline links. Used sparingly so it always reads as *the* IKEA color.
- **Tertiary (#FFDB00):** IKEA yellow. Reserved for high-energy brand moments — the "Go shopping" panel and store selector, campaign fields — always with #111 text, never for body backgrounds.
- **Tertiary Container (#FFF094):** Light yellow tint for softer brand fills and hover-adjacent states (hover yellow proper is #FFE53A).
- **Surface (#FFFEFB):** The signature warm off-white page background — never pure white; cards and wells then use pure #FFFFFF and #F5F5F5.
- **Neutral (#484848):** Secondary text, metadata, footer links.
- **Outline (#DFDFDF / #F0EDE8):** Hairline separators; borders are warm-toned, never cold grey.
- **Family (#007CC1):** IKEA Family blue — member-price tags and loyalty messaging.
- **Positive (#0A8A00):** Stock/availability dots and success states.
- **Caution (#CA5008):** "New" and lower-price commercial flags — a burnt orange-red distinct from error.
- **Error (#E00751):** Skapa "negative" — a deep pink-red for errors and time-restricted-offer highlights.
- **Footer (#806E6E):** Warm taupe footer surface on the global site.

## Typography

Everything sets in **Noto IKEA** — IKEA's custom Noto Sans derivative with pan-script fallbacks (Noto Sans JP/KR/SC/TC) then Roboto/system-ui. Two voices: bold tracked-in headlines at 700, and airy 400 body text at a generous 1.6 line-height.

- **Display/headlines (72–40px):** Weight 700 with signature negative tracking (-0.03em to -0.035em). Page titles hit 72px; photo-overlay headlines run 46px white on imagery.
- **Titles (36–24px):** Section and card titles at 700; the 24px level carries grid-tile headlines ("20% off select dining tables ends 11/24").
- **Body (20–14px):** Leads at 20px, interface standard is 14px/400 at 1.57 — commerce-dense but readable.
- **Labels (16–12px):** Buttons and tags set 700 weight; the documented button spec is 14px/800 at 143% line-height.
- Emphasis is weight + tracking, never italics or uppercase transforms.

## Layout

A **fixed-max-width fluid grid**: container caps at **1440px** (90rem) with 24px side gutters and 24px grid gaps; vertical sections breathe at 168px on desktop (80px tablet, 64px mobile).

- **Global site:** Editorial collage — large photo cards (2:3) beside solid brand-color panels (the yellow "Go shopping" tile), story grids alternating image/text.
- **Store:** Masonry-style campaign grid below the header — tall room-scene tiles with bottom-left white headline overlays and circular arrow buttons.
- **Commerce rails:** Category chips scroll horizontally under the nav; utility rows (zip/store picker) live in a slim black top bar.
- The base unit is 8px; 24px is the workhorse (81 uses on the homepage).

## Elevation & Depth

**Completely flat — zero drop shadows.** The shadows channel returns only inset rings: a 1px #111 "border" painted as `inset 0 0 0 1px` on outline buttons (2px on hover/focus), and the occasional full-bleed #F5F5F5 inset wash. Depth is conveyed by:

- **Tonal layering:** off-white #FFFEFB page → white cards → #F5F5F5 wells and chips.
- **Hairlines:** warm #F0EDE8 borders separating header, footer, and list rows.
- **Overlay scrims:** bottom-fade gradients on photo tiles for headline legibility.

## Shapes

A friendly two-register shape language:

- **Small objects stay square-ish:** media cards, tags, and tiles use 4–8px corners (`--radius: .5rem`).
- **Interactive objects go full pill:** buttons measure 28px radius on 56px height (1.75rem/3.5rem spec), store chips and the search field run 64px–full; icon buttons are true circles (50%).
- **Nothing sharp-edged except** the black utility bar and full-bleed photo bands.

## Motion & Micro-interaction

Scroll-reveal choreography: grid items translate up into place on `transform 0.5s ease` (staggered to 0.8s ease-out on the collage), gated behind `prefers-reduced-motion: no-preference`. Hover and focus are near-instant state swaps — outline buttons thicken their inset ring in 200ms, fills shift tint without moving. Carousels translate horizontally; nothing loops or animates decoratively.

## Voice & Content Strategy

- **Tone of voice:** Warm, playful, and unpretentious — Swedish-inflected friendliness without jokes that age. Greets with "Hej!" ("Hej! Log in or sign up," "Hej! You are in control of your cookies."). Headlines are short and pun-forward: "Full-on flower power!", "Back at it!".
- **Capitalization:** Sentence case on headlines, buttons, and nav ("Go shopping," "Our business," "Winter holiday shop"). Product names keep IKEA's uppercase convention (BILLY, KALLAX) only when naming catalog items.
- **Button and action labels:** Short imperative phrases — "Go shopping," "Accept," "Reject," "Cookie settings." Store actions name the outcome ("Find online store").
- **Terminology:** "IKEA Family" for the loyalty program, "Rooms" for room-based browsing, "Deals" for offers; prices lead with the benefit ("IKEA Family price").
- **Numbers, dates, and units:** Offers state the deadline inline ("ends 11/24"); delivery copy leads with price ("Standard delivery starting at $19 for IKEA Family members*").

## Components

### Buttons

Pill CTAs: primary is #111 on white text at 14px/700-800 inside a 56px-tall, 28px-radius capsule with 32px side padding; hover lifts to #333, pressed drops to #000. Secondary is a #F5F5F5 capsule (hover #DFDFDF). Outline buttons are transparent with a 1px inset ring that thickens to 2px on hover/focus. Icon-only actions are 56px black or white circles (play/store arrows).

### Chips & Tags

Category chips are #F5F5F5 full pills pairing a small product thumbnail with a 14–16px label ("Storage & organization"). "IKEA Family price" tags are small #007CC1 rectangles (4px radius) with white 12px/700 text, pinned top-left on photo tiles. New/lower-price flags set #CA5008 text.

### Cards & Tiles

Media cards frame room-scene photography at 8px radius with bottom-left white 24px/700 headlines and a circular arrow affordance; editorial panels use solid tertiary yellow with #111 text. Content cards are white on the off-white field, separated by hairlines rather than shadows.

### Navigation

Global header: white bar, IKEA logo left, Stories/Jobs/Newsroom/Our business links, yellow "Go shopping" pill + store selector right. Store header adds the black utility bar (delivery message, zip code, store), a full-width pill search ("What are you looking for?"), and icon cluster for account/favorites/cart — all 14px links in #484848 or #111.

### Inputs

The search field is a full-pill #F5F5F5 well with leading icon; form inputs are white with hairline borders at 46–56px height. Consent choices render as black pill buttons inside a white bordered modal.

## Do's and Don'ts

- Do keep the page background warm off-white (#FFFEFB); never use stark white as the canvas.
- Do reserve IKEA yellow for brand moments (panels, store selection) — always with #111 text, never white.
- Do make every button and chip a pill; reserve small 4–8px radii for cards, tags, and media.
- Don't add drop shadows — depth comes from tint stacking, hairlines, and inset rings only.
- Do track headlines in (-0.02em to -0.035em) at 700 weight; don't use uppercase or italics for emphasis.
- Don't use IKEA blue for primary CTAs — buttons are near-black; blue is informational (links, Family tags, consent).
- Do keep "Hej!" greetings and sentence-case labels consistent across surfaces.
- Don't set body text in blue or yellow — those colors are for tags, links, and panels only.
