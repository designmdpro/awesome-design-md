---
version: "1.0.0"
name: Ferrari Design System
description: A cinematic motorsport-luxury identity where full-bleed film-grade photography sits under a thin black nav bar and razor-sharp white uppercase headlines in the LF Maranello typeface. The interface is almost entirely monochrome — layered graphite surfaces (#181818 to #303030) with hairline grey borders — so that Rosso Corsa (#DA291C), the brand's racing red, reads as pure adrenaline wherever it appears: CTA buttons, carousel dots, link accents, and the SUBSCRIBE action. Corners are 0px throughout; only circular icon buttons break the grid.
colors:
  primary: "#DA291C"
  on-primary: "#FFFFFF"
  primary-hover: "#B01E0A"
  surface: "#FFFFFF"
  surface-container-low: "#F7F7F7"
  surface-container: "#EBEBEB"
  on-surface: "#181818"
  inverse-surface: "#181818"
  inverse-surface-high: "#303030"
  inverse-surface-highest: "#242424"
  inverse-on-surface: "#FFFFFF"
  on-surface-variant: "#646464"
  inverse-on-surface-variant: "#969696"
  outline: "#D2D2D2"
  outline-variant: "#969696"
  scrim: "#0000004D"
typography:
  headline-display:
    fontFamily: LF Maranello Title
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: LF Maranello Title
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.23
    letterSpacing: 0.02em
  headline-md:
    fontFamily: LF Maranello Title
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0.02em
  eyebrow:
    fontFamily: LF Maranello Body
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.06em
  body-lg:
    fontFamily: LF Maranello Body
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: LF Maranello Body
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: LF Maranello Body
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.27
    letterSpacing: 0.08em
  label-sm:
    fontFamily: LF Maranello Caption
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.05em
  caption:
    fontFamily: LF Maranello Caption
    fontSize: 9px
    fontWeight: 400
    lineHeight: 1.78
rounded:
  none: 0px
  full: 9999px
spacing:
  base: 8px
  xxxs: 4px
  xxs: 8px
  xs: 16px
  s: 24px
  m: 32px
  l: 48px
  xl: 64px
  xxl: 96px
  super: 128px
  gutter: 24px
  margin: 48px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.xs}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
  button-hero-outline:
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.xs}"
  button-light-outline:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.xs}"
  nav-bar:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
    padding: "{spacing.xxs}"
  card-editorial:
    backgroundColor: "{colors.inverse-surface-high}"
    textColor: "{colors.inverse-on-surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.xxs}"
  card-light:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.xs}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.xxs}"
  footer:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.inverse-on-surface-variant}"
    typography: "{typography.label-sm}"
    padding: "{spacing.l}"
  nav-bar-raised:
    backgroundColor: "{colors.inverse-surface-highest}"
    textColor: "{colors.inverse-on-surface}"
    typography: "{typography.label-md}"
  hero-scrim:
    backgroundColor: "{colors.scrim}"
---

## Overview

Ferrari.com is a cinematic brand universe — part motorsport broadcast, part couture lookbook. Every section opens with a full-viewport film or photograph (F1 cars under street lights, studio-lit sports cars, holiday storytelling vignettes) under a slim black navigation bar marked by the prancing-horse silhouette. The UI recedes to let the imagery roar: text is confined to small capitalized labels, ghost-outlined buttons, and short uppercase headlines.

The palette is ruthlessly restrained — graphite and white with a single red. Dark editorial bands alternate with white configurator-style content sections; on dark surfaces the typography is white with grey secondary tones, separated by hairline #969696 rules. Personality is aspirational and precise: Italian passion expressed with Swiss-like typographic discipline. This is a site designed like a launch film — quiet UI, loud imagery.

## Colors

Ferrari exposes a formal token scale (`--f-color-global-*`). The observed set:

- **Primary / Rosso Corsa (#DA291C):** The racing red, token `--f-color-accent-100` (red-600). Used for the SUBSCRIBE button, active carousel dots, link hover states, tab indicators, and focus rings. Appears once per view at most — scarcity keeps it electric. The CTA gradient runs `#A00C01 → #DA291C`.
- **Primary Hover (#B01E0A):** red-700 — darker red for pressed states.
- **Inverse Surface (#181818):** The signature near-black — header, footer, dark editorial bands, and the auto line-up stage. Deepened by #242424 and #303030 raised layers, #121212 for the darkest wells.
- **Surface / Surface Container (#FFFFFF / #F7F7F7 / #EBEBEB):** Light content sections (personalization, configurators, spec tables) get white and warm-grey panels.
- **On Surface (#181818) / Inverse On Surface (#FFFFFF):** Near-black text on light, pure white text on dark.
- **On Surface Variant (#646464) / Inverse (#969696):** Muted greys for metadata, timestamps, secondary links, and dark-surface borders.
- **Outline (#D2D2D2 light / #969616 dark):** Hairlines — dark surfaces use grey hairlines, light surfaces use near-white ones.
- **Scrim (#0000004D):** A gradient scrim darkens image bottoms so hero text stays legible; modals sit on a 30–80% black overlay.

## Typography

All text is set in **LF Maranello**, Ferrari's bespoke variable typeface (delivered as `Title-Font`, `Body-Font`, `Caption` families — Maranello Title for display, Body for text, Caption for micro-copy). The hero also loads `FerrariSans` for select lockups. Headlines are always uppercase at normal weight — confidence through case, not heaviness.

- **headline-display (36px/400):** Hero and section titles — "START YOUR ENGINE", "CREATE YOUR OWN FERRARI", "FERRARI LINE-UP" — uppercase, white on dark or ink on white, ~+0.02em.
- **headline-lg/md (28/22px):** Card titles and content headers ("EVERY FERRARI IS UNIQUE"), also uppercase.
- **eyebrow (13px/400, +0.06em):** Small caps kickers over heroes — "Collections", "PERSONALIZATION PROGRAM", "Las Vegas Grand Prix".
- **body (13–16px/400):** Body-Font at 13px with relaxed 1.6 line-height for editorial copy; 16px for UI.
- **labels (12px, +0.08em):** Nav links, buttons, and CTA text — uppercase, widely tracked ("DISCOVER", "BUILD YOUR OWN").
- **captions (9–10px):** Footer legal, timestamps ("5 HOURS"), fine print — tiny but still uppercase-friendly.

## Layout

Full-viewport staging: heroes and car line-ups occupy the entire screen, with content pinned to center-bottom — eyebrow, headline, one CTA, pagination dots. Light content sections switch to a centered column grid.

- **Nav:** Fixed thin black bar; prancing-horse mark + uppercase 12px category links (RACING / SPORTS CARS / COLLECTIONS / EXPERIENCES / ABOUT US / SEARCH). Section underlines indicate the active tab.
- **Line-up pages:** Vertical sequence of full-bleed car stages with left-edge numbered pagination (1 / 2 / 3) and stacked text CTAs ("DISCOVER THE FERRARI F80", "BUILD YOUR OWN", "REQUEST INFORMATION").
- **Editorial grids:** 2-up magazine cards mixing photography with eyebrow + uppercase title + "DISCOVER →" circle-arrow link.
- **Spacing:** The `--f-space` scale runs 4 / 8 / 16 / 24 / 32 / 48 / 64 / 96 / 128px — section separation at `l`/`xl`, component padding at `xs`/`s`.

## Elevation & Depth

Depth is photographic, not geometric. The system ships **one** small shadow (`0 4px 8px rgba(0,0,0,0.1)`) used sparingly; real layering comes from the dark-to-light band alternation and the signature bottom-fade scrim (`transparent → rgba(0,0,0,0.54)`) that grounds hero text. Borders are 1px hairlines in grey — #D2D2D2 on light, #969696 on dark. Nothing floats: buttons, cards, and menus sit flush on their surfaces.

## Shapes

**Zero radius.** Buttons, inputs, cards, tabs, and menu panels are all rectilinear — matching the car-design obsession with taut, engineered surfaces. The only round elements are `9999px` circles used for arrow-icon CTA buttons, share buttons, and carousel dots. Do not introduce rounded chips or soft cards; the geometry is deliberately hard-edged.

## Motion & Micro-interaction

Motion is smooth and automotive — quick opacity/transform transitions that feel like a well-damped chassis. Observed timings: **200–300ms ease** for opacity and transform hovers, **500ms ease-out** for accordion max-height reveals, and a signature `cubic-bezier(0.455, 0.03, 0.515, 0.955)` (ease-in-out quint) for ~400ms transitions on sliders and page transitions. Carousels cross-fade; the chevron scroll indicator bounces gently; the circular DISCOVER arrow nudges on hover. Motion always suggests mechanical precision, never playfulness.

## Voice & Content Strategy

- **Tone of voice:** Mythic, imperative, and economical — Ferrari speaks in imperatives and dream-language. "START YOUR ENGINE", "FOR THOSE WHO DREAM", "EVERY FERRARI IS UNIQUE. MAKE YOUR MODEL UNIQUELY YOURS". Heritage copy stays factual and proud ("In the early days, Ferrari clients had huge freedom of choice…").
- **Capitalization:** Headlines, nav, eyebrows, and buttons are ALL CAPS — the site's most consistent typographic law. Body prose is sentence case.
- **Terminology:** Model names are proper nouns in full ("Ferrari 12Cilindri", "849 Testarossa", "Ferrari Purosangue", "Scuderia Ferrari HP"); programs are "Tailor Made", "Corse Clienti", "Personalization Program".
- **Button labels:** Verbs of aspiration and craft — "DISCOVER", "BUILD YOUR OWN", "CONFIGURE", "REQUEST INFORMATION", "SUBSCRIBE", "VIEW ALL", "EXPLORE TAILOR MADE".
- **News voice:** Race reporting is terse and factual — "QUALI RECAP: CHARLES 11TH, LEWIS 12TH", timestamps like "5 HOURS", section tag "LAS VEGAS GP".

## Components

- **button-primary:** Solid Rosso Corsa (#DA291C) rectangle, white uppercase 12px label (+0.08em), sharp corners, ~16px/32px padding — seen as "SUBSCRIBE". Hover deepens to #B01E0A.
- **button-hero-outline:** On imagery, transparent fill with 1px white border and white uppercase label ("HOLIDAY GIFTS"); inverts to white fill on hover.
- **button-light-outline:** On white sections, same geometry in near-black ("SCUDERIA COLLECTION" also appears as red-text outline; inactive sibling tabs grey out).
- **discover-link:** Text "DISCOVER" in small uppercase + a `9999px` circle-button containing a right chevron — the system's signature micro-CTA.
- **nav-bar:** Thin black fixed bar; white uppercase links; active tab underlined; right-aligned "SEARCH" label. Language/locale in the footer, not the header.
- **card-editorial:** Full-bleed image card with eyebrow (Collections / Magazine / Sports Cars), uppercase title, "DISCOVER" link — no visible card chrome; content sits on the photo or on #303030 bands.
- **card-model (line-up):** Full-viewport car stage with left numbered pagination, headline, and stacked text CTAs.
- **footer:** Deep #181818 band, five uppercase link columns in #969696, social icon row, red SUBSCRIBE button in a centered newsletter block above.
- **input-field:** Sharp-cornered white field with hairline border; newsletter signup sits in the footer's dark band.
- **share-button:** `9999px` circle with thin white ring, top-right of heroes.

## Do's and Don'ts

- Do keep every corner at 0px — rectilinear geometry is the brand's engineering signature; round only `full` circle icon buttons and dots.
- Do use Rosso Corsa for one element per view — a button, active dot, or hover state; never as a background wash.
- Do set all headlines, nav items, eyebrows, and buttons in uppercase LF Maranello — case, not weight, carries the emphasis.
- Don't use drop shadows or soft cards; depth comes from dark bands, hairlines, and the image scrim.
- Do pin hero copy low and centered: eyebrow → headline → CTA → pagination dots.
- Don't use pure #000000 for surfaces — the system's dark is #181818 layered to #303030.
- Do separate dark editorial bands from white content sections with full-bleed transitions, not borders.
- Don't shrink CTAs into pills or add icons to text buttons — the outlined rectangle is the canonical button.
- Do keep racing/typographic terminology exact: "Scuderia Ferrari HP", "Ferrari 12Cilindri", race tags like "LAS VEGAS GP".
- Don't animate beyond fades and nudges — no bounces, parallax gimmicks, or looping decoration.
