---
version: "1.0.0"
name: The New York Times Design System
description: A digital front page built on ink-on-white editorial restraint — Cheltenham serif headlines, Imperial body text, Franklin UI sans, hairline rules instead of cards or shadows, and a single steel-blue accent for commerce actions.
colors:
  primary: "#567B95"
  on-primary: "#FFFFFF"
  primary-hover: "#326891"
  link: "#346EB7"
  error: "#A90111"
  tertiary: "#D0021B"
  light:
    surface: "#FFFFFF"
    on-surface: "#121212"
    surface-container: "#F8F8F8"
    surface-container-high: "#EBEBEB"
    on-surface-variant: "#5A5A5A"
typography:
  headline-display:
    fontFamily: nyt-cheltenham
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: nyt-cheltenham
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.14
  headline-md:
    fontFamily: nyt-cheltenham
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.2
  headline-sm:
    fontFamily: nyt-cheltenham
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.25
  body-md:
    fontFamily: nyt-imperial
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: nyt-imperial
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: nyt-franklin
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.23
  label-sm:
    fontFamily: nyt-franklin
    fontSize: 11px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.13em
  label-xs:
    fontFamily: nyt-franklin
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.13em
  caption:
    fontFamily: nyt-imperial
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
rounded:
  sm: 3px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  gutter: 32px
  margin: 20px
  container-max: 1200px
components:
  button-subscribe:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    height: 33px
    padding: "{spacing.sm}"
  button-subscribe-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    height: 33px
    padding: "{spacing.sm}"
  nav-link-section:
    textColor: "{colors.light.on-surface}"
    typography: "{typography.label-md}"
    height: 46px
  link-story:
    textColor: "{colors.light.on-surface}"
    typography: "{typography.headline-sm}"
  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
  card-story:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
    padding: "{spacing.md}"
  kicker:
    textColor: "{colors.light.on-surface-variant}"
    typography: "{typography.label-xs}"
  label-breaking:
    textColor: "{colors.tertiary}"
    typography: "{typography.label-xs}"
  icon-button:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
    rounded: "{rounded.full}"
    size: 26px
---

## Overview

NYTimes.com translates a printed broadsheet into a responsive front page: the blackletter masthead, hairline column rules, and dense Cheltenham serif headlines carry nearly all the personality. Color is deliberately scarce — a near-monochrome page where photography provides the hue and a single muted steel blue marks commerce. The mood is authoritative, quiet, and information-dense; hierarchy comes from type scale and white space, not from chrome.

The homepage is a three-column grid of story modules separated by 1px rules. There are no cards, no rounded containers, no shadows — the newspaper metaphor is held absolutely.

## Colors

- **Steel Blue (#567B95):** The only chromatic UI element — the "SUBSCRIBE" button and selected emphasis elements. `#326891` is its hover/link-deep variant; `#346EB7` serves inline text links.
- **Ink (#121212):** Headlines and primary content (token `content-primary`).
- **Charcoal (#363636):** Deck text and story summaries (`content-primary-dim`).
- **Graphite (#5A5A5A) & Slate (#727272):** Secondary metadata — bylines, timestamps, "6 MIN READ", section footers.
- **Paper (#FFFFFF) / #F8F8F8 / #EBEBEB:** Background primary/secondary/tertiary — used flat, never tinted.
- **Highlight (#FEFAD1):** Pale-yellow highlight band for marked items.
- **Breaking Red (#D0021B):** Live/breaking labels and alert bars; `#A90111` for error states, `#267C30` for positive confirmation.
- **Hairlines:** `#121212` for masthead rules, `#959595` mid-weight, `#DFDFDF` for story separators.

A full dark scheme ships in the theme tokens: page `#121212`, containers `#2A2A2A`/`#424242`, text `#F8F8F8`/`#DFDFDF`, accent `#6BA1DD`.

## Typography

Three proprietary faces divide the labor with zero overlap.

- **nyt-cheltenham (serif):** All headlines, 16–40px at weight 700 (300 for sub-decks, 400 italic for captions-on-image). Tight 1.1–1.25 leading; never set in all caps.
- **nyt-imperial (serif):** Article body text, summaries, photo captions — 14–16px regular on ~1.5 leading.
- **nyt-franklin (sans):** Everything functional — section nav, kickers, timestamps, buttons, comment counts. 11–16px; the signature label is 11px/500–700 uppercase with +13% tracking.

The pairing rule is rigid: Cheltenham tells the story, Franklin runs the site.

## Layout

A 1200px-centered front page: masthead band → section nav bar → 3-column story grid with ~32px column gutters. Columns are separated by `1px #DFDFDF` rules, not whitespace alone. The lead package combines a large photo (~2/3 width) with a headline stack; right rail stories run image-over-text. Section pages (`/section/us`) reuse the same grid at narrower column counts. Ad slots are unstyled white rectangles labeled "Advertisement".

## Elevation & Depth

None — depth via 1px hairlines and tonal shifts only. The page is flat white; emphasis comes from heavier rule weights (`#121212` vs `#DFDFDF`), the `#FEFAD1` highlight wash, and typographic scale. Menus/overlays use a `#12121299` scrim when they appear.

## Shapes

Nearly sharp: the only radius in the system is **3px** on subscribe/login buttons and small UI controls, plus fully circular icon buttons. Story modules, images, nav, and ads are all `0px` rectangles — the squareness is the newspaper discipline.

## Motion & Micro-interaction

Motion is almost absent: 100ms outline fades on focus, 300ms opacity for overlays, and a slow 600ms color ease on theme/nav transitions. Headlines don't animate; content doesn't slide. The restraint is intentional — movement would cheapen the print posture.

## Voice & Content Strategy

- **Tone of voice:** Institutional, precise, unhurried. Headlines are declarative and often wry but never clickbait-phrased ("Threats, Insults, Settlements: How Jensen Huang Made Humiliation Routine").
- **Capitalization:** Title case headlines; ALL-CAPS only for Franklin UI labels (SUBSCRIBE FOR $1/WEEK, section headers, edition switchers).
- **Terminology:** "The New York Times" in the blackletter masthead; sections are proper nouns (U.S., World, The Athletic, Wirecutter). Dates written out — "Friday, November 20, 2026".
- **Metadata grammar:** Reading-time labels ("6 MIN READ"), comment counts, and "free to read" markers ride under headlines in gray Franklin.
- **Buttons:** terse verbs/values — "Subscribe", "Log In", "Search". No exclamation points, no emoji.

## Components

### Buttons

`button-subscribe` is the sole filled CTA — steel blue `#567B95`, 3px radius, uppercase Franklin 11px/700, ~33px tall ("SUBSCRIBE FOR $1/WEEK"). `button-secondary` is its outline twin used for "LOG IN". Circular `icon-button`s (search, account) are 26px ink-on-white glyphs.

### Navigation

`nav-link-section` items are 16px Franklin in the 46px section bar with a chevron for dropdowns; edition links sit above the masthead at 11px uppercase. `kicker` labels ("OPINION", "These top stories are free to read") use the 11px uppercase gray Franklin treatment; `label-breaking` recolors the same style in `#D0021B`.

### Story modules

`card-story` is a rule-delimited block — no card chrome — pairing `link-story` (16–28px Cheltenham 700) with an Imperial summary, Franklin metadata, and a rectangular photo. Lists enumerate top-10 headlines with thin `#DFDFDF` separators and gray numerals.

## Do's and Don'ts

- Do keep the page monochrome; let photography carry color. The only functional hues are steel blue, breaking red, and the pale-yellow highlight.
- Don't wrap stories in cards, shadows, or rounded containers — 1px hairlines are the container.
- Do set every headline in nyt-cheltenham 700; Franklin in a headline position is always wrong.
- Don't use title-case UI labels below uppercase Franklin — kickers and buttons are always caps at 11px.
- Do hold the 1200px/3-column grid with ~32px gutters; wider reads like a generic blog.
- Don't introduce gradients, glass, or elevation — hierarchy is typographic.
- Do keep ads visually quarantined: white space + a small gray "Advertisement" label.
- Don't substitute the steel blue for the brand accent elsewhere — links use `#346EB7`, commerce uses `#567B95`, never the reverse.
