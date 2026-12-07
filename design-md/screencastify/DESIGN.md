---
version: "1.0.0"
name: Screencastify Design System
description: A bold, flat edtech identity built on Webflow — vivid purple (#BA00FE) pill CTAs against white, electric blue (#0043FE) bands, oversized Fellix display type with tight negative tracking, and pill-shaped buttons with no shadows anywhere.
colors:
  primary: "#BA00FE"
  on-primary: "#FFFFFF"
  secondary: "#0043FE"
  on-secondary: "#FFFFFF"
  tertiary: "#FF59B7"
  surface: "#FFFFFF"
  on-surface: "#000000"
  surface-variant: "#F2F3F8"
  on-surface-variant: "#222222"
  outline: "#BDBDBD"
  outline-variant: "#DDDDDD"
typography:
  headline-display:
    fontFamily: Fellix
    fontSize: 88px
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: Fellix
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: Fellix
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.02em"
  headline-sm:
    fontFamily: Fellix
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.03em"
  body-lg:
    fontFamily: Fellix
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "-0.01em"
  body-md:
    fontFamily: Fellix
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: Fellix
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
  label-lg:
    fontFamily: Fellix
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.01em"
  label-md:
    fontFamily: Fellix
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
  button-lg:
    fontFamily: Fellix
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1
rounded:
  sm: 4px
  md: 24px
  lg: 32px
  full: 100px
spacing:
  xxs: 8px
  xs: 16px
  sm: 24px
  md: 32px
  lg: 48px
  xl: 72px
  section: 128px
  gutter: 24px
  container-max: 1280px
motion:
  state-change: 300ms
  border-highlight: 250ms
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm}"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm}"
  button-outline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  nav-link:
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
  nav-link-hover:
    textColor: "{colors.secondary}"
    typography: "{typography.label-lg}"
  section-label:
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
  banner:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.headline-lg}"
    padding: "{spacing.xl}"
  announcement-bar:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs}"
---

## Overview

Screencastify is a browser-based screen recorder built for educators, and the site shouts it: a near-black wordmark, an electric purple primary, and display type the size of a billboard. The personality is confident, energetic and school-friendly — bold without being corporate, playful without being childish. Everything is flat: no shadows, no gradients on chrome, no glass. Color does the work of depth, with full-bleed blue bands and soft lavender-grey section panels alternating down the page. The hero pairs a gigantic left-aligned headline with a floating product mockup (a video player card with a transcript panel), which is the page's only imagery besides small decorative doodles. Density is generous — big type, wide pill buttons, and lots of air between sections.

## Colors

- **primary `#BA00FE`** — a vivid purple-magenta, the brand's signature. It fills the "Start creating free" CTAs, the chat bubble, the hero eyebrow label and hover accents. Always paired with white text.
- **on-primary `#FFFFFF`** — CTA label color.
- **secondary `#0043FE`** — electric blue: the announcement bar, the "Get a Quote" outline, blue button variants, nav-link hover, and the full-bleed CTA band with its dot pattern.
- **on-secondary `#FFFFFF`** — text on blue surfaces.
- **tertiary `#FF59B7`** — hot pink, used for small decorative glyphs (the hamburger menu lines) and illustration accents.
- **surface `#FFFFFF`** — the default page and header background.
- **on-surface `#000000`** — near-black ink for headlines, nav links and body copy; the site uses pure black rather than gray for primary text.
- **surface-variant `#F2F3F8`** — a faint lavender-grey used for alternating section panels and card backgrounds.
- **on-surface-variant `#222222`** — soft black for secondary links and quieter text.
- **outline `#BDBDBD`** — the 1px rule above the footer.
- **outline-variant `#DDDDDD`** — light grey for subtle dividers and input borders.

## Typography

One family carries the whole site: **Fellix**, a geometric sans loaded in 400/500/600/700 plus italic, with `sans-serif` as fallback. Its rounded geometry is what makes the oversized type feel friendly rather than corporate. The scale is dramatic — an 88px hero headline at 0.9 line height with -0.03em tracking sits above 20px medium body copy, a 6:1 ratio that gives the page its poster-like confidence. Section headings run 48–64px bold with -0.02/-0.03em tracking; card titles drop to 24px bold. Eyebrow labels ("RECORD, EDIT, TRANSLATE") are 14px semibold, uppercased, in brand purple. Nav links are 16px medium with a slight +0.01em opening; button labels are 20px bold on the primary CTA and 16px semibold on secondary ones.

## Layout

A 1280px max-width container with 24px gutters anchors a stacked sequence of full-width sections: announcement bar, white header, hero, feature grids, testimonial rails, and a blue CTA band. The hero is a two-column grid — headline block left, product mockup right — that collapses to one column on mobile with the media below the text. Webflow utility classes drive the spacing rhythm (8px base unit: 8/16/24/32/40/48/72px), with 128px section gaps. Navigation is a single horizontal row of dropdown-triggered menus with the two CTAs pinned right. The footer is a simple multi-column link grid closed by a 1px top rule.

## Elevation & Depth

There are no box-shadows anywhere on the page — depth is created purely by surface color and borders. White cards float on the `#F2F3F8` lavender panels; the blue CTA band and announcement bar are flat fills (the CTA band carries a subtle dot-pattern SVG at 90% position); the footer is separated by a 1px `#BDBDBD` rule. The hero mockup's soft rounded rectangle is the only "elevated" object, and it is drawn as part of the product image, not with CSS shadow.

## Shapes

Buttons are full pills — 32px radius on `.button`, up to 100px on smaller controls — with generous horizontal padding (24px primary, 32–40px secondary/outline). Cards and media frames use 24px radii; small controls use 4px. The hamburger menu glyph is a pink circle with three white lines. Nothing on the page is square; even inputs and tags keep at least a 4px corner.

## Motion & Micro-interaction

Motion is minimal and functional: opacity fades over 300ms ease (marquee items, hover states), border-color transitions over 250ms ease-in, and a catch-all 300ms `all` ease on interactive controls. Nav links shift from black to electric blue on hover with no transform; buttons do not scale or lift. The announcement bar is dismissible (× at right). There is no scroll-triggered animation in the chrome itself — the page's energy comes from type and color, not movement.

## Voice & Content Strategy

The copy is direct, benefit-first and educator-fluent. The hero promises in three words — "Create Interactive Video" — then explains: "Easily create and share interactive video content that makes communication and learning more engaging, accessible, and personalized." Social proof is specific and numeric: "Millions of teachers & students use Screencastify to create amazing videos" and the announcement bar's "1,000+ standards-aligned videos & lesson resources are here!". CTAs are short imperatives — "Start creating free", "Get a Quote", "Browse the library" — and navigation is organized by audience (Education → Teachers / Schools & Districts / Principals; Business → Sales / Engineering / Support / Design). Section headings state the product category plainly: "Video tools designed for educators", "Loved by educators everywhere".

## Components

- **Primary button** — purple `#BA00FE` fill, white 20px/700 Fellix label, 32px pill radius, ~14px × 24px padding, centered flex; used for "Start creating free".
- **Secondary button** — electric blue fill, white 16px/600 label, same pill radius with wider 40px horizontal padding.
- **Outline button** — white fill with a 1px blue border and blue 16px/600 label ("Get a Quote"); 32px horizontal padding.
- **Nav link** — black 16px/500 with +0.01em tracking, 8px padding, chevron-triggered dropdowns; hover turns the label electric blue.
- **Announcement bar** — full-width blue strip, small white text, dismissible ×.
- **Hero headline** — 88px Fellix bold, 0.9 line height, -0.03em tracking, black, capitalized.
- **Eyebrow / section label** — 14px semibold uppercase in brand purple above headings.
- **Card** — white surface, 24px radius, 16px regular text; testimonial cards pair a bold 16px name with a muted handle.
- **Blue CTA band** — full-bleed `#0043FE` section with white 64px bold heading and a dot-pattern SVG anchored right.
- **Footer** — white ground, multi-column link grid, 1px `#BDBDBD` top rule, 30px bottom padding.

## Do's and Don'ts

- Do keep the primary CTA a purple pill with white 20px bold Fellix text — it is the single most recognizable element.
- Don't add box-shadows; separate surfaces with the lavender `#F2F3F8` panels and 1px `#BDBDBD` rules instead.
- Do set display type at 48–88px with -0.02/-0.03em tracking and 0.9–1.0 line height.
- Don't use gray for body ink — primary text is pure black, with `#222222` reserved for quieter copy.
- Do reserve electric blue for secondary actions, hover states and full-bleed bands; never mix it into the purple CTA.
- Don't square off controls — buttons stay 32px-radius pills and cards stay 24px.
- Do keep the eyebrow label purple, 14px semibold, uppercase, directly above its heading.
- Don't animate more than a 300ms opacity or border-color fade; no transforms, lifts or parallax on chrome.
- Do organize navigation by audience (Education / Business) with chevron dropdowns, not mega-menu panels.
- Don't shrink the hero below a two-column layout on desktop — the product mockup is half the pitch.
