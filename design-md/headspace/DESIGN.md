---
version: "1.0.0"
name: Headspace Design System
description: Cheerful mental-health identity built on a signature orange dot, sunshine-yellow feature bands, sky-blue pill CTAs with sticker-drop shadows, and friendly blob illustrations.
colors:
  primary: "#FF7300"
  on-primary: "#FFFFFF"
  secondary: "#0061EF"
  on-secondary: "#FFFFFF"
  tertiary: "#FFCE00"
  on-tertiary: "#2D2C2B"
  surface: "#FFFFFF"
  surface-blush: "#F9F4F2"
  surface-inverse: "#2D2C2B"
  on-surface: "#2D2C2B"
  on-surface-variant: "#44423F"
  on-surface-muted: "#63605D"
  on-surface-inverse: "#FFFFFF"
  outline: "#E2DED9"
  accent-purple: "#5431A5"
  error: "#E2442F"
typography:
  headline-display:
    fontFamily: Headspace Apercu
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.03em
  headline-xl:
    fontFamily: Headspace Apercu
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Headspace Apercu
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.03em
  headline-md:
    fontFamily: Headspace Apercu
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.03em
  title-lg:
    fontFamily: Headspace Apercu
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: -0.025em
  body-lg:
    fontFamily: Headspace Apercu
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
  body-md:
    fontFamily: Headspace Apercu
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: Headspace Apercu
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.03em
  label-md:
    fontFamily: Headspace Apercu
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.15
  caption:
    fontFamily: Headspace Apercu
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
rounded:
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 112px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  4xl: 100px
  gutter: 24px
  margin: 48px
  container-max: 1280px
components:
  button-primary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: "{spacing.lg}"
    height: 56px
  button-dark:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-surface-inverse}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    height: 48px
  chip-filter:
    backgroundColor: "{colors.surface-blush}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    height: 48px
  chip-filter-active:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-surface-inverse}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    height: 48px
  card-outlined:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.lg}"
  card-plan-selected:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  card-plan:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  badge-offer:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  card-content:
    backgroundColor: "{colors.accent-purple}"
    textColor: "{colors.on-surface-inverse}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  banner-promo:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    padding: "{spacing.sm}"
    height: 40px
  nav:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    height: 88px
  meta-text:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.caption}"
  icon-button-circle:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.on-surface-inverse}"
    rounded: "{rounded.full}"
    size: 48px
---

## Overview

Headspace's design is **clinical warmth turned playful**. The brand's orange dot — literally the logo — reappears as a smiling blob mascot floating through cloud-and-sparkle illustrations. A sunshine palette (orange `#FF7300`, yellow `#FFCE00`, sky blue `#0061EF`) sits on warm blush-cream (`#F9F4F2`) and white surfaces, with chunky Apercu headlines that grin rather than shout. Everything interactive is pill-shaped and gets a tactile "sticker" drop — a hard 2px bottom shadow that makes buttons feel like die-cut decals. The system speaks to a stressed consumer: soft geometry, friendly faces, zero sharp edges, and one bright action per view.

## Colors

- **Primary / Orange (#FF7300):** The Headspace dot — logo mark, mascot blobs, icons, and brand moments. Rarely a text or button color; it is the *character* of the brand.
- **Secondary / Action Blue (#0061EF):** Every conversion CTA ("Get 50% off", "Get started") is a saturated blue pill with white text — the single loud action color.
- **Tertiary / Sunshine Yellow (#FFCE00):** Full-bleed promo bands, feature heroes, and the selected plan card — always with dark `#2D2C2B` text.
- **Surfaces:** White canvas plus `#F9F4F2` warm-blush panels; near-black `#2D2C2B` inverts for chips and dark sections.
- **Playful accents:** `#FFA1CC` pink, `#5431A5` purple, `#02873E` green, `#00A4FF` sky — used in library cover art, category tiles, and illustrations, not chrome.
- **Hairlines:** `#E2DED9` 2px borders on outlined cards and inputs.

## Typography

One family — **Headspace Apercu** — does everything, split between Bold display work and Regular body copy.

- **Display:** 64px Bold at ~1.0 line height with tight −0.03em tracking for hero claims ("50% off a year of Headspace"); 48px and 40px for section headlines, 32px for card group titles.
- **Titles:** 24px Bold for sub-sections and card headers.
- **Body:** 20px Regular (1.5) for lede paragraphs; 16px/1.5 for standard copy and lists.
- **Labels:** 18px Bold inside pills and chips; 16px Regular for nav links; 14px for legal microcopy.
- Headlines are short, sentence case, and often playful questions ("What kind of headspace are you looking for?").

## Layout

Centered, generous, and banded: full-width color blocks (white → blush → yellow → orange gradient) stack like a layer cake, each carrying a centered headline + supporting row. Content maxes around 1280px with ~48px side margins and 24px gutters. Feature sections use tab-like pill filters above a two/three-column card grid; the library section is a horizontal-scroll cover strip. FAQ is a single centered column of ruled rows. Vertical rhythm: ~64–100px between bands.

## Elevation & Depth

**The sticker system.** Buttons and chips cast a hard, un-blurred offset shadow (`0 2px 0 rgba(65,61,69,0.2)`) — like a die-cut sticker lifting off paper — instead of soft ambient shadows. Cards otherwise stay flat on their color fields; depth comes from the saturated band colors themselves and the mascot blobs overlapping section edges. Selected states (plan cards, active chips) fill with solid color rather than raising.

## Shapes

Roundness rules. CTAs, chips, tags, and icon buttons are full pills/circles (`9999px`/50%); cards use friendly 8–16px radii; big feature bands get mega-radii (up to ~112px/800px on top edges, making them "bubbled"). Illustrations are literally blobs and circles — the mascot is an orange circle with a smile. Sharp rectangles do not exist in the language.

## Motion & Micro-interaction

Springy and tactile. Interactive elements respond in **150ms** on a custom overshoot-ish ease `cubic-bezier(0.32, 0.94, 0.6, 1)` — buttons compress or pop like stickers; color/opacity fills take 300–400ms on the same curve. Illustrations bob gently; marquee text bands ("find some headspace") scroll continuously. Nothing abrupt — the ease curve gives everything a soft, reassuring bounce.

## Voice & Content Strategy

- **Tone:** Warm, encouraging, plain-language wellness speak — second person, short affirmations ("Feel your best for our best price", "Meditation made simple", "Live a healthier, happier, more well-rested life").
- **Capitalization:** Sentence case everywhere; "Headspace" capitalized mid-sentence; benefits phrased as verb phrases ("Stress less", "Sleep soundly", "Manage anxiety").
- **Buttons:** Outcome-led verbs — "Get 50% off", "Get started", "Try for free", "Chat with Ebb".
- **Reassurance microcopy:** Trust lines sit right under CTAs ("50% off your first year…", "Cancel anytime", "Terms & Conditions").
- **Terminology:** "headspace" doubles as product and benefit; "Ebb" is the AI companion; content grouped by moment ("Focus", "Sleep", "Meditation").

## Components

- **Primary pill:** `#0061EF` blue, white 18px Bold label, ~56px tall, full radius + 2px sticker shadow — the universal CTA.
- **Dark pill:** `#2D2C2B` fill for secondary emphasis inside light bands.
- **Filter chips:** `#F9F4F2` pills (24px radius) that fill black when active — the "Featured / Guided meditations / Sleep content" row.
- **Outlined card:** White card, 2px `#E2DED9` border, 8px radius — need-selector tiles ("Stress less", "Sleep soundly") with an icon chip.
- **Plan card:** Yellow `#FFCE00` selected state vs white 2px-bordered unselected state; blue pill tag ("Annual plan: 50% off") rides the top edge; check-circle confirmation.
- **Promo banner:** `#FFCE00` strip across the very top with a small dark link ("Feel your best for 50% off →").
- **Content cover:** Saturated accent tile (purple/pink/blue) with illustration + title — the library browsing unit.
- **Nav:** White 88px bar — orange-dot wordmark, center links, "Log in"/"Help" text links, and the blue CTA pill at right.
- **Marquee:** Repeating wordmark band scrolling between sections.

## Do's and Don'ts

- Do give every action the blue `#0061EF` pill + sticker shadow — one per viewport.
- Do keep corners soft: pills for controls, ≥8px on cards, mega-radius on hero bands.
- Do pair yellow fills with dark `#2D2C2B` text; pair blue with white.
- Don't use the orange `#FF7300` for body text or button fills — it is the mascot/logo accent.
- Don't add soft diffuse shadows; the only shadow is the hard 2px sticker offset.
- Do keep headlines Bold Apercu with tight tracking and sentence case.
- Don't use the playful accent colors (pink/purple/green/sky) for UI chrome — they belong to cover art.
- Do include reassurance microcopy directly beneath every purchase CTA.
- Don't introduce sharp corners, thin serif type, or photography of people meditating — illustration is blobs and characters.
