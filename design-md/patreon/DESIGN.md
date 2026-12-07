---
version: "1.0.0"
name: Patreon Design System
description: A gallery-editorial, photography-led identity rebuilt on pure black-and-white contrast, a single variable typeface (ABC Oracle Plus) run extra-light at monumental scale, and oversized pill geometry — with the product app translating the same DNA into quiet neutral UI.
colors:
  primary: "#5FC1F1"
  on-primary: "#000000"
  secondary: "#F15FF1"
  on-secondary: "#000000"
  surface: "#FFFFFF"
  surface-dim: "#F9F9F9"
  on-surface: "#1E1E1E"
  on-surface-variant: "#696969"
  inverse-surface: "#000000"
  inverse-on-surface: "#FFFFFF"
  surface-tint-glass: "#FFFFFF29"
  highlight: "#0E87EB"
  accent-coral: "#F4845F"
  error: "#DC362E"
typography:
  headline-display:
    fontFamily: ABC Oracle Plus
    fontSize: 250px
    fontWeight: 250
    lineHeight: 0.9
    letterSpacing: -0.06em
  headline-lg:
    fontFamily: ABC Oracle Plus
    fontSize: 170px
    fontWeight: 250
    lineHeight: 0.87
    letterSpacing: -0.06em
  headline-md:
    fontFamily: ABC Oracle Plus
    fontSize: 72px
    fontWeight: 250
    lineHeight: 1.2
    letterSpacing: -0.04em
  headline-sm:
    fontFamily: ABC Oracle Plus
    fontSize: 52px
    fontWeight: 300
    lineHeight: 0.87
    letterSpacing: -0.04em
  title-lg:
    fontFamily: ABC Oracle Plus
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.02em
  title-md:
    fontFamily: ABC Oracle Plus
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.02em
  body-lg:
    fontFamily: ABC Oracle Plus
    fontSize: 22px
    fontWeight: 350
    lineHeight: 1.2
    letterSpacing: -0.02em
  body-md:
    fontFamily: ABC Oracle Plus
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  body-sm:
    fontFamily: ABC Oracle Plus
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: ABC Oracle Plus
    fontSize: 18px
    fontWeight: 350
    lineHeight: 1.1
    letterSpacing: -0.015em
  label-sm:
    fontFamily: ABC Oracle Plus
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.2
  mono:
    fontFamily: Lucida Sans Typewriter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  pill: 40px
  pill-lg: 60px
  full: 9999px
spacing:
  base: 36px
  xs: 9px
  sm: 18px
  md: 36px
  lg: 48px
  xl: 72px
  gutter: 18px
  margin: 48px
components:
  button-primary:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm}"
    height: 62px
  button-primary-inverse:
    backgroundColor: "{colors.inverse-on-surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm}"
    height: 62px
  button-outline:
    backgroundColor: transparent
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm}"
    height: 62px
  button-ghost-glass:
    backgroundColor: "{colors.surface-tint-glass}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill-lg}"
    padding: "{spacing.sm}"
    height: 68px
  input-search:
    backgroundColor: transparent
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm}"
    height: 60px
  card-product:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  card-feed-post:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  chip-filter:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
    height: 34px
  link:
    backgroundColor: transparent
    textColor: "{colors.highlight}"
    typography: "{typography.body-md}"
  headline-flourish:
    backgroundColor: transparent
    textColor: "{colors.accent-coral}"
    typography: "{typography.headline-sm}"
  nav-pill-item:
    backgroundColor: transparent
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm}"
    height: 62px
  footer-bar:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.body-sm}"
    padding: "{spacing.md}"
---

## Overview

Patreon is the membership platform where creators turn fandom into income, and its current identity is a radical editorial statement: **art-gallery monochrome**. The marketing site runs almost entirely on pure black and pure white — no brand color on chrome at all — letting full-bleed, cinema-grade creator photography carry every emotional note. Type is the second voice: a single variable typeface, ABC Oracle Plus, set extra-light (weight 250) at sizes that routinely fill the viewport, kerned so tight letters nearly touch.

The mood is confident, cultural, and creator-first — closer to a fashion magazine or museum campaign than SaaS marketing. Layouts are deliberately anti-grid: headlines break across the page with staggered indents, photographs collage around and behind text, and everything interactive is a fat, tactile pill. The product app translates the same DNA quietly: white surfaces, near-black text at 60% opacity for metadata, 12px cards, and the same pill-shaped actions.

## Colors

Color on the marketing site is a strict duotone; brand hues exist but stay in the wings.

- **Black (`#000000`) / White (`#FFFFFF`):** The entire brand surface system. Dark hero sections pair black chrome with white type over photography; content sections flip to white or soft off-white with near-black type. Pure, unmodulated extremes — no charcoal, no warm gray masquerading as black.
- **Neutral ramp (`#1E1E1E` → `#E6E6E6`):** A 10-step neutral scale (`neutral-10` through `neutral-90`) drives all text-secondary and border work. Text primary is `neutral-10`, secondary `neutral-40`, captions `#959595`.
- **Action = Black:** Buttons default to the neutral extreme — a black pill on light surfaces, a white pill on dark. The system deliberately has no colored CTA.
- **Glass (`#FFFFFF29`):** 16%-white fills for floating controls (language selector) over photography.
- **Accent coral (`#F4845F`):** A warm salmon reserved for expressive strikes — rotated italic replacements and strikethrough marks on headline words.
- **Brand accents (`#5FC1F1` sky, `#F15FF1` magenta):** Registered as `primary`/`secondary` tokens but used sparingly — treats, not structure.
- **Semantic:** highlight/link `#0E87EB`, success `#00BDA5`, warning `#FFCA30`, error `#DC362E`, progress pink `#F6668B`.

## Typography

One variable family — **ABC Oracle Plus** (weight axis 1–999, oblique 0–20°) — does everything, swapped only by Noto Sans CJK for Asian scripts and Lucida Sans Typewriter for mono. The signature is enormous **extra-light (250)** display type with ~-6% letter spacing and sub-1.0 line heights, so headlines lock into dense, sculptural blocks.

- **Display (250px / 170px):** Hero and section headlines; weight 250, line-height 0.87–0.9. Sizes are defined against a 1920px design width and scale fluidly with the viewport (at 1440px they render ≈187px / 127px).
- **Headlines (72–52px):** Weight 250–300, still tightly tracked (-4%), for page-level sections.
- **Titles (30/22px):** Sentence-case card and post titles at weight 400–500.
- **Body (20/15px):** Marketing body copy at `max(12px, 2rem)` ≈ 20px; the product app runs 14–16px with 60%-black secondary text.
- **Labels & buttons (18px, weight 350):** Pill labels use an unusual 350 weight — lighter than body — which keeps the chunky pills feeling airy.
- **Flourish:** Occasional rotated italics (oblique axis ~-6° to -13°) in coral for handwritten-style word replacements inside headlines.

## Layout

- **Fluid scaling:** The whole page is engineered on a 1920px design width; `1rem = 10px` at 1920 and shrinks proportionally, so every token scales with the viewport rather than stepping at breakpoints.
- **Breakpoints:** 588 / 796 / 978 / 1280 / 1440px guard structural changes (nav collapse, column counts).
- **Spacing base:** `3.6rem` (36px) base unit; xs 9px, sm 18px, md 36px, lg ~48px, xl 72px.
- **Marketing structure:** Centered PATREON wordmark nav flanked by pill links and a pill search input → full-bleed photographic hero with overlaid display type → collage sections (scattered photos around headlines) → feature rows → black footer. Headlines align to a loose left axis but images break the grid intentionally.
- **Product structure:** Left icon rail (52px), center feed column, right contextual sidebar — quiet white surfaces with `#F9F9F9` tint cards.

## Elevation & Depth

The marketing site is **flat by doctrine** — hierarchy comes from scale, photography, and black/white inversion, never shadows. The token layer still ships a full `elevation-1`–`elevation-5` ramp (soft 24px blurs at 15–30% black, layered with ambient contacts), used only in the product app for popovers and floating cards. Depth over imagery is handled by 16%-white glass fills and black scrims, not drop shadows.

## Shapes

- **Pills everywhere:** Marketing buttons and nav items use 40px computed radii (≈60px on larger glass pills) — near-full-radius capsules that read as friendly and tactile against the sharp photography.
- **Product cards:** `clamp(4px, 15%, 12px)` — a responsive 12px on feed cards, 16px on larger modules, and `9999px` on chips and small pills.
- **Circles:** `50%` reserved for avatars and icon buttons.
- **Rule:** On marketing surfaces, if it isn't a pill it isn't a button — never ship a rectangular CTA.

## Motion & Micro-interaction

Motion is smooth and unhurried — the house curve is `ease-out-cubic` (`cubic-bezier(0.215, 0.61, 0.355, 1)`), with a full Robert Penner easing library registered as tokens (`--ease-out-quint`, `--ease-in-out-expo`, etc.).

- **Durations:** `--animation-duration` 500ms standard, 250ms fast (button color/transform, nav hovers), 1000ms slow (hero reveals, marquee drifts).
- **What moves:** Pill buttons animate `transform` and `background-color` on hover (invert black↔white); headline words slide in a continuous horizontal marquee; page elements fade in on scroll.
- **Restraint:** A `prefers-reduced-motion: reduce` media query is wired throughout — honor it.

## Voice & Content Strategy

- **Tone of voice:** Warm, declarative, and human — headlines are short complete thoughts ("Your most creative reality", "Turn passion into business"), never feature-speak. Emotional benefit first, mechanism second.
- **Capitalization:** Sentence case everywhere — even 250px display headlines. No all-caps, no title case; the lowercase-leaning sentence case is part of the softness.
- **Terminology:** "Creators" (never influencers/users), "fans" or "members", "membership", "community". Product surfaces are "your Patreon".
- **Button and action labels:** Short verb phrases — "Get started", "Join", "Create on Patreon". Nav actions stay single-word ("Log in", "Start").
- **Proof:** Creators are named and quoted like artists in an exhibition (name + one-line discipline tag), not as logos in a grid.

## Components

- **Primary pill button:** 62px-tall capsule, `#000` fill / white text on light sections and inverted on dark, 18px ABC Oracle Plus at weight 350, ~15px×21px padding (scaled). Hover swaps the polarity — black pills turn white, white pills turn black.
- **Outline pill:** Transparent fill with a 1px currentColor border — used for secondary nav actions ("更新", "登录").
- **Glass pill:** 16%-white fill, no border, for controls floating over photography (language picker, secondary hero actions).
- **Pill search input:** Transparent field inside a 1px-bordered 60px pill with a leading search glyph — the nav's signature element.
- **Nav:** Left pill-link cluster (Creators / Features / Pricing / Resources / What's New), centered PATREON wordmark, right search pill + login pill + black "Get started" pill; transparent over hero, inverting with the section behind it.
- **Product feed cards:** White 12px-radius cards on `#F9F9F9`, avatar + creator name + relative timestamp header, media body, and a row of pill action buttons (like / comment / share).
- **Chips:** Small 9999px outline pills for topic filters and interest tags.
- **Footer:** Full black band, white text, pill language selector in 16%-white glass.

## Do's and Don'ts

- Do keep chrome strictly monochrome — black pills, white pills, transparent with 1px borders; never a colored CTA.
- Do set display type at weight 250 with ≈-6% tracking and ≤0.9 line-height; the dense, airy look is the brand.
- Do let photography fill the viewport and run display type over it (with scrim where legibility needs help).
- Do use sentence case for every headline and button — caps break the softness.
- Do use coral `#F4845F` only for expressive headline flourishes (strikethroughs, rotated italic word swaps), never for UI.
- Do place glass pills (`#FFFFFF29`) only over photography or scrimmed dark surfaces — by design they carry no contrast of their own (the brand accepts this; keep text labels paired with the photographic context).
- Don't add drop shadows to marketing surfaces; flatness is doctrine. Product-app popovers may use the `elevation-1`–`5` ramp.
- Don't ship a rectangular button — primary actions are pills of ≥40px radius.
- Don't introduce brand color into text or fills on marketing pages; `#5FC1F1`/`#F15FF1` are reserved treats.
- Do scale tokens with the viewport (the system is authored at 1920px design width and shrinks fluidly).
- Don't use more than ~18px for UI text — contrast comes from weight and shape, not size.
