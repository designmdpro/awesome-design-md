---
version: "1.0.0"
name: Zoho Design System
description: "The marketing design system behind Zoho's cloud software suite: a bright red call-to-action color, the self-hosted Zoho Puvi typeface, generous 1140px containers, and hard-edged offset shadows instead of blurred elevation."
colors:
  primary: "#EE0014"
  on-primary: "#FFFFFF"
  secondary: "#056CB8"
  on-secondary: "#FFFFFF"
  tertiary: "#0067FF"
  on-tertiary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#010101"
  surface-container: "#F8F9FB"
  on-surface-variant: "#333333"
  hairline: "#E7EBF0"
typography:
  headline-display:
    fontFamily: "Zoho_Puvi_SemiBold"
    fontSize: "100px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "44px"
    fontWeight: 400
    lineHeight: 1.26
    letterSpacing: "-0.05em"
  headline-md:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "50px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.03em"
  headline-sm:
    fontFamily: "Zoho_Puvi_Medium"
    fontSize: "36px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.04em"
  title-lg:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "30px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title-md:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  title-sm:
    fontFamily: "Zoho_Puvi_Medium"
    fontSize: "26px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0em"
  body-md:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0em"
  body-sm:
    fontFamily: "Zoho_Puvi_Regular"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "0em"
  label-md:
    fontFamily: "Zoho_Puvi_Medium"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "0.04em"
  label-sm:
    fontFamily: "Zoho_Puvi_Bold"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.04em"
rounded:
  none: "0px"
  sm: "2px"
  md: "5px"
  lg: "10px"
  xl: "12px"
  full: "9999px"
spacing:
  base: "5px"
  "3xs": "5px"
  "2xs": "10px"
  xs: "15px"
  sm: "20px"
  md: "30px"
  lg: "40px"
  xl: "50px"
  "2xl": "80px"
  gutter: "20px"
  margin: "40px"
  container-max: "1140px"
motion:
  state-change:
    duration: "300ms"
    delay: "0ms"
    timingFunction: "ease"
  surface-enter:
    duration: "500ms"
    delay: "0ms"
    timingFunction: "ease"
  content-reveal:
    duration: "700ms"
    delay: "0ms"
    timingFunction: "cubic-bezier(0.25, 0.46, 0.45, 0.94)"
  stagger-enter:
    duration: "1000ms"
    delay: "500ms"
    timingFunction: "ease-in-out"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xs}"
    height: "50px"
  button-primary-hover:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xs}"
    height: "50px"
  button-outline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xs}"
    height: "50px"
  input-default:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs}"
    height: "45px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm}"
  card-outlined:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
  card-accent:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  nav:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.body-md}"
    height: "75px"
  divider:
    textColor: "{colors.hairline}"
---

## Overview

Zoho's marketing surface is confident, corporate, and unapologetically product-led. The audience is business buyers evaluating a sprawling suite of apps, so the tone is plain-spoken and benefit-first rather than aspirational — the homepage headline is literally "Your life's work, powered by our life's work." Density is moderate to high: the homepage stacks a hero, a featured-apps grid, and two large promotional cards above the fold, and the all-products page runs to more than 24,000 CSS pixels of category listings. Imagery is a mix of flat line-art product icons, soft gradient washes, and polished 3D-isometric illustration on the enterprise page. Everything is anchored by the four-overlapping-rounded-squares Zoho mark in red, blue, green, and yellow, which is the single most recognizable element on every page.

## Colors

- **Primary — Zoho Red (`#EE0014`):** the action color. It fills the "GET STARTED FOR FREE" and "Sign Up" buttons, the "TRY ZOHO ONE" CTA, and the CRM page's "GET STARTED" pill. It is deliberately the only saturated warm color in the interface, so it always wins the eye. Product pages use a close variant (`#E42527`) for the same role.
- **Secondary — Brand Blue (`#056CB8`):** the supporting action color, used for secondary CTAs like "EXPLORE MARKETPLACE" and the darker hero band on the all-products page. A deeper sibling, `#0060B4`, carries the same role on wide promotional panels.
- **Tertiary — Electric Blue (`#0067FF`):** reserved for oversized display type on the CRM product page, where the 100px headline and 60px sub-heads are set in blue rather than black.
- **Surface — White (`#FFFFFF`):** the default page canvas, and also the fill of most cards.
- **Surface Container — Cool Grey (`#F8F9FB`):** the raised band behind alternating sections and behind search inputs; a very slightly blue-tinted off-white that keeps the page from feeling sterile.
- **On-surface — Near Black (`#010101`):** the primary text color, defined site-wide as `--primary-color`. Not pure black, but imperceptibly off it.
- **On-surface Variant — Charcoal (`#333333`):** the `--secondary-color` used for body copy, captions, and nav labels — the workhorse secondary text tone.
- **Hairline (`#E7EBF0`):** the 1px border color on cards and list dividers, with `#DCE4F0` and `#DFDFDF` appearing as local variants. Depth is built from these hairlines, not from heavy borders.

White on Zoho Red measures 4.5:1 — exactly at the AA threshold for normal text — which is why button labels are set uppercase at 14px with generous padding: they read as large, high-contrast objects. White on Brand Blue is a more comfortable 5.5:1.

## Typography

The entire site is set in **Zoho Puvi**, a self-hosted proprietary family exposed through a large ladder of CSS variables (`--zf-primary-regular`, `--zf-secondary-medium`, and so on). In practice only five faces load: Regular (body and most headings), Medium (section headings and CTA labels), SemiBold (oversized display type), Bold (small uppercase labels), and Thin (occasional large light statements on the enterprise page). `RobotoSlabLight` shows up in a couple of legacy slots and is best ignored. Headlines are consistently tight-tracked — negative 2px at 100px, negative 1.7px at 50px, negative 0.5px at 26px — which is what gives the type its dense, engineered feel. Body copy sits at 17px/25.5px on the marketing pages and 16px/24px inside lists, with no letter-spacing adjustment. Action labels are the one place that breaks the sentence-case habit: 14px Puvi Medium, uppercase, +0.5px tracking, line-height clamped to 1.

## Layout

A centered fixed-max-width container of **1140px** (1100px on the all-products page, 1280px on the enterprise page) carries almost everything, with a 1170px inner cap on the cookie bar. Section rhythm is generous and irregular rather than strictly gridded: 60px above and 80px below the first section, 80px above and 90px below card blocks, 50px on feature rows. The spacing histogram is built on a **5px base unit** that clusters into 10, 15, 20, 30, 40, 50, and 80px steps. The homepage hero is a 650px-wide text column on the left against a card grid on the right; the all-products page pairs a 240px sidebar category list with a multi-column card grid; the enterprise page is a full-bleed 1280px layout with an illustration that bleeds to the right edge. Responsive collapse is handled at 991px, 767px, 600px, and 480px.

## Elevation & Depth

Zoho's signature depth cue is the **hard offset shadow**: `box-shadow: 0 10px 0 #00000005` — a 10px vertical offset with zero blur and 2% black. It appears on the values card and on search inputs (`0 4px 0 rgba(0,0,0,0.03)`), and it reads as a subtle printed drop rather than a soft glow. Combined with the 1px `#E7EBF0` hairline that frames most cards, this keeps the pages feeling crisp and printed instead of floaty. Some cards take a `-240px` negative top margin to overlap the section above them, with `z-index: 2` and `position: relative` to sit on top. There are no large blurred shadows anywhere in the system.

## Shapes

Corner radii are deliberately small and consistent at the button level: **2px** on every primary and secondary CTA, which reads as barely-softened and engineered. Cards step up to 5px on the product grid, 10px on the large overlapping values panel, and 12px on the enterprise page's feature cards. The CRM product page is the outlier and leans fully pill-shaped — 25px to 40px radii, and 100% on its circular form fields — so pill geometry should be treated as product-page-specific rather than suite-wide. Nothing is fully circular except avatars and toggles.

## Motion & Micro-interaction

Motion is functional and understated. The dominant transition across the all-products grid is `all 0.5s ease` — a single, medium-paced curve applied to hover states on 170+ card elements, which is what gives the grid its synchronized feel. Color-only changes (links, anchors) use a faster `color 0.3s ease`, and a generic `all 0.4s ease-in-out` covers occasional component swaps. The CRM page introduces scroll-reveal choreography with `opacity, transform 0.7s / 1s cubic-bezier(0.25, 0.46, 0.45, 0.94)` — a slow, heavily decelerating ease-out — and the enterprise page staggers its reveals with 1s `ease-in-out` transitions delayed by 0.5s, 0.8s, 1s, and 1.5s. The rule of thumb that falls out of this: local state changes land in 300ms, surfaces in 500ms, and scroll-linked entrances take 700ms to 1s with a decelerating curve. Honor `prefers-reduced-motion`.

## Voice & Content Strategy

- **Tone of voice:** plain, confident, and benefit-first. Zoho writes in short declarative sentences about outcomes, not features: "The easiest AI CRM for growth." "Intelligent automation meets intuitive design."
- **Capitalization:** Title Case for page headlines and section headings ("Your life's work, powered by our life's work"), sentence case for body copy, and strict UPPERCASE for button labels ("GET STARTED FOR FREE", "TRY ZOHO ONE", "SEE PRICING", "DOWNLOAD GUIDE").
- **Terminology:** "apps" and "suites" for the product catalog, "Products / Solutions / Customers / Partners / Resources" for the top-level nav. Never "modules", "plans", or "tools" as a substitute for "apps".
- **Button and action labels:** verb-first and outcome-naming, always uppercase — "GET STARTED FOR FREE", "EXPLORE ALL PRODUCTS", "REQUEST A DEMO", "DOWNLOAD GUIDE". Avoid generic "Submit" or "Learn More".
- **Empty, loading, and error states:** the search field on all-products carries the placeholder "I'm looking for…", which doubles as the empty state. The privacy bar is the only persistent system message and it states the policy in one sentence with a single "CLOSE" action.
- **Numbers, dates, and units:** none appear in marketing copy; the enterprise illustration uses compact chart labels ("8k", "6k", "4k").

## Components

**button-primary.** A 50px-tall inline-block CTA filled with Zoho Red, labeled in 14px Puvi Medium uppercase white with +0.5px tracking, line-height 1, and a 2px radius. Padding is asymmetric — 18px vertical, 25px left, 40px right — because an arrow glyph is absolutely positioned inside the right padding. The CRM variant is a 44px pill with 12px/40px padding.

**button-secondary.** Identical construction to the primary but filled with Brand Blue (`#056CB8`); used whenever a page needs two competing actions and the red one must stay dominant.

**button-outline.** A transparent-fill, 1px-bordered CTA used on dark hero bands — "DOWNLOAD GUIDE" on the enterprise page renders as white text on a white 1px border over the blue panel. It never carries a background fill.

**input-default.** A 45px field with a 5px radius, a 1px `#DCE4F0` border, and a `#F8F9FB` fill, holding 16px Puvi Regular placeholder text at 15px with 12–20px horizontal padding. The all-products search input is the 57px, 4px-radius, 18px-padded large sibling and carries the same `0 4px 0 rgba(0,0,0,0.03)` hard shadow.

**card.** The base card is a white surface with a 1px `#E7EBF0` hairline and a 5px radius, holding a line-art product icon, a 24–30px heading, a 17px description, and a "TRY NOW" link. The large overlapping variant (`.zwc-section-values .content-wrap`) is white with a 10px radius, 80px/90px vertical padding, a 1px border, and the signature `0 10px 0 #00000005` hard shadow, pulled up 240px over the preceding section.

**nav.** A 75px transparent header over white, holding the Zoho mark, five dropdown-triggered nav items in 16px near-black Puvi Regular, then a search icon, a globe-plus-language picker, a red "Sign In" text link, and a red-outlined "Sign Up" button. Sub-navigation bars (CRM, enterprise) repeat the pattern at 54px with white text over colored panels.

## Do's and Don'ts

- Do keep Zoho Red as the single primary action color per view; if two actions compete, the secondary one takes Brand Blue, never a second red.
- Do set every button label in uppercase Puvi Medium at 14px with +0.5px tracking and a 2px radius — the uppercase-plus-tight-radius pairing is what makes a Zoho CTA recognizable.
- Do use the hard offset shadow (`0 10px 0 #00000005`, zero blur) for raised panels, and reach for blurred shadows only when a third-party embed demands it.
- Don't blur the elevation. A soft `0 10px 20px rgba(0,0,0,0.1)` reads as a different brand.
- Do keep headline tracking negative and proportional to size — roughly -0.02em to -0.05em across the scale.
- Don't set body copy below 16px, and don't add letter-spacing to it; body copy is always 0em.
- Do cap marketing containers at 1140px and center them; full-bleed sections are reserved for hero bands and the enterprise illustration.
- Don't introduce new corner radii at the button level; 2px is the only button radius outside the CRM product pages, where pills are allowed.
- Don't use the bright `#03A9F5` link blue for small text on white — it measures only 2.6:1. Use Brand Blue `#056CB8` (5.5:1) instead.
- Do respect the 300ms / 500ms / 700ms motion ladder and honor `prefers-reduced-motion`; don't add looping or decorative animation.
