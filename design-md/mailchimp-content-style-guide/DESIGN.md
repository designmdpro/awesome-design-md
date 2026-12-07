---
version: "1.0.0"
name: Mailchimp Content Style Guide Design System
description: "Mailchimp's writing reference: a Cavendish-yellow header bar over a white nav rail and a pale blue-grey article panel, set in Helvetica Neue headings, Verdana body and an Inconsolata wordmark."
colors:
  primary: "#3e81ed"
  secondary: "#f9ed32"
  on-secondary: "#231f20"
  tertiary: "#52bad5"
  surface: "#ffffff"
  on-surface: "#231f20"
  on-surface-variant: "#939598"
  surface-container: "#eff3f7"
  outline: "#dcdcdc"
typography:
  display-title:
    fontFamily: Helvetica Neue
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Helvetica Neue
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.38
  headline-md:
    fontFamily: Helvetica Neue
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.5
  body-lead:
    fontFamily: Verdana
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.69
  body-md:
    fontFamily: Verdana
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.69
  label-nav:
    fontFamily: Helvetica Neue
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.35
  label-overline:
    fontFamily: Helvetica Neue
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.08em
  wordmark-mono:
    fontFamily: Inconsolata
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.35
rounded:
  none: 0px
  sm: 2px
  full: 9999px
spacing:
  base: 18px
  xs: 10px
  sm: 12px
  md: 16px
  lg: 18px
  xl: 36px
  2xl: 48px
  3xl: 72px
  4xl: 120px
  gutter: 18px
  margin: 18px
  container-max: 1008px
motion:
  state-change:
    duration: 250ms
    timingFunction: ease
  icon-hover:
    duration: 150ms
    timingFunction: ease
components:
  header-bar:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    padding: "{spacing.2xl}"
    height: 87px
  wordmark:
    textColor: "{colors.on-secondary}"
    typography: "{typography.wordmark-mono}"
  nav-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    padding: "{spacing.2xl}"
  nav-overline:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-overline}"
  nav-link:
    textColor: "{colors.primary}"
    typography: "{typography.label-nav}"
  article-panel:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    padding: "{spacing.md}"
  page-title:
    textColor: "{colors.on-surface}"
    typography: "{typography.display-title}"
  section-heading:
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-lg}"
  subheading:
    textColor: "{colors.on-surface}"
    typography: "{typography.headline-md}"
  lead-text:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-lead}"
  body-text:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
  link-inline:
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  link-hover:
    textColor: "{colors.tertiary}"
    typography: "{typography.body-md}"
  table-cell:
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    padding: "{spacing.lg}"
  hairline:
    backgroundColor: "{colors.outline}"
    height: 1px
---

## Overview

This is Mailchimp's **Content Style Guide** — the company's internal writing reference, published openly. It is not a marketing site and does not try to be one. It is a long, plain, searchable document with a table of contents down the left side, and its design exists to make several thousand words of grammar advice feel navigable rather than daunting.

The visual identity is **Mailchimp's brand reduced to three moves**. A full-bleed **Cavendish yellow** header bar carries the Freddie chimp logo and the title in monospace. Below it, the page splits into a **white nav rail** on the left and a **pale blue-grey article panel** on the right. That split is the entire layout: navigation on one side, prose on the other, no cards, no hero image, no illustration.

The mood is **confident and plain-spoken**, which is the point — a style guide that looked decorative would undermine its own advice about clarity. The one piece of personality is the yellow: a single saturated band at the top of an otherwise quiet document, doing all the branding work in 87 pixels.

Note on scope: a cookie-consent banner (dark `#241c15` buttons, `#555555` labels, `#abaeb2` borders) loads over the page. It is third-party chrome and is excluded from the tokens below.

## Colors

Four colours and a hairline, and every one of them is doing a specific job.

- **Cavendish Yellow (#f9ed32) — secondary.** The header bar, full-bleed, 87px tall, and nothing else. It is the loudest thing on the site and the only large saturated field. Near-black text sits on it at 13.3:1, so the bar reads as confident rather than cheerful. The same yellow reappears at 40% alpha as the text-selection colour (`::selection { background: rgba(249,237,50,0.4) }`) — a small, delightful brand touch that appears the moment you select any text on the page.
- **Peppercorn (#231f20) — on-surface.** All body copy and headings. A warm near-black, one step off pure `#000`, and the reason the page feels soft rather than stark.
- **Link Blue (#3e81ed) — primary.** Every link: the nav rail's eighteen section links, and inline links in the prose. It is the second most-repeated colour in the text survey and the only hue in the reading experience.
- **Pale Blue-Grey (#eff3f7) — surface-container.** The article panel. A cold, very light tint that separates the reading column from the white nav rail without a border or a shadow.
- **White (#ffffff) — surface.** The nav rail and the page body.
- **Grey (#939598) — on-surface-variant.** The uppercase "GO TO SECTION" overline at the top of the nav. Used exactly once, and all the more effective for it.
- **Hairline (#dcdcdc) — outline.** Table row dividers and the legacy header bottom border. Bootstrap's default grey, unchanged.
- **Teal (#52bad5) — tertiary.** Not visible on the homepage, but load-bearing in the system: the 3px left rule on blockquotes and the hover colour of `.more` links. Mailchimp's secondary brand hue, kept for emphasis rather than decoration.

Two contrast realities worth naming: the link blue on the article panel reaches only **3.4:1**, and on white **3.8:1** — both below AA for body text. The grey overline reaches **3.0:1**. These are the site's real values; see Do's and Don'ts.

## Typography

Three families, divided by role with unusual discipline.

**Helvetica Neue** carries everything structural — headings, nav links, overlines. The scale:

- **40px / 700 / 1.2, tracked at −0.02em** — the page title. Negative tracking at display sizes is the only optical adjustment in the system.
- **26px / 700 / 1.38** — section h2s ("If you work at Mailchimp").
- **18px / 700 / 1.5** — subheadings, with `margin-top: 2em`.
- **16px / 400 / 1.35** — nav links.
- **12px / 400, uppercase, 1px tracking** — the "GO TO SECTION" overline. Small, wide-tracked and grey: the quietest possible way to label a table of contents.

**Verdana** carries all reading copy, which is a deliberately unfashionable choice that pays off: at 16px/1.69 (a 27px line height) it is unusually legible, and the loose leading is what makes a wall of grammar advice readable.

- **20px / 400 / 1.69** — the lead paragraph, enlarged by `#page-home .sg-article .normalize>p:first-child`.
- **16px / 400 / 1.69** — every other paragraph.

**Inconsolata** is self-hosted and used in exactly one place: the **20px wordmark** in the yellow header. A monospace title in a marketing bar is the site's single typographic joke, and it works because it appears once and never again.

So the rule is: **Helvetica Neue for structure, Verdana for reading, Inconsolata for the wordmark.** Nothing mixes, and nothing is used for emphasis that size and weight cannot do.

## Layout

A **1008px container, centred** (216px of white margin at a 1440px viewport), split into a **270px nav rail** and an article panel that is `calc(100% − 270px)` wide and bleeds to the right edge of the viewport via an `:after` pseudo-element — so the pale blue-grey runs off-screen while the white rail stops at the container edge. That asymmetry is the layout's cleverest trick: the reading surface feels infinite, the navigation feels bounded.

Vertically: an 87px yellow header, then the nav rail (`.sg-nav_scroll`, `padding: 48px 18px`, scrollable) beside the article (`padding: 18px`, `padding-left: 120px` at ≥990px). The article's text column therefore starts ~120px inside the panel, which is what gives the prose its generous left margin.

The spacing histogram is dominated by **18px (44 occurrences)** — the `.col` gutter, the nav item margins, table cell padding and the article's own padding all share it — followed by 16px, 10px, 48px, 12px and 36px. There is no 8px rhythm; the base unit is 18px, and the system is coherent because everything is a multiple of it.

Typography margins are em-based and consistent: `0.5em` below headings, `1em` below paragraphs, `2em` above subheadings, `36px` left indent on lists. The result is an even, unhurried vertical rhythm that survives a document of any length.

## Elevation & Depth

**None.** No shadow is cast anywhere on the marketing surface; the only `box-shadow` declarations in the stylesheet are 1px and 2px teal underlines on message-box links, which are a text-decoration substitute rather than depth.

Separation is achieved with three flat devices:

1. **The yellow header bar** — a full-bleed band that ends the branding in one stroke.
2. **The two-panel split** — white rail beside pale blue-grey article, distinguished by colour alone with no divider line between them.
3. **1px hairlines** in `#dcdcdc` on table rows.

The page is a document, not an interface, and it is styled as one.

## Shapes

**Entirely square.** The interface contains no rounded corners: no radius on the header, the nav, the article, links, tables or buttons. The single 2px radius in the stylesheet belongs to the third-party consent checkbox.

The only curve anywhere is the Mailchimp logo itself — Freddie's outline inside the yellow bar. So the shape rule is absolute: **rectangles only, and let the logo be the only organic form.**

## Motion & Micro-interaction

Motion is minimal and functional. The nav panels (`.sg-nav_main`, `.sg-subnav`) transition `all 0.25s ease` as they slide in and out on narrow viewports; the header's icon nav transitions `background 0.15s ease`. Nothing else moves — no scroll reveals, no parallax, no hover colour shifts on links beyond the underline.

Links underline on hover (`.more:hover` switches colour to teal `#52bad5`), and the anchor links beside headings (`#231f20`, turning `#3e81ed` on hover) reveal a `:before` marker on hover. Both are instant state changes, not animations.

Honour `prefers-reduced-motion` by removing the 250ms nav transitions; nothing else on the page depends on motion.

## Voice & Content Strategy

- **Tone of voice:** Direct, second-person and slightly wry. The guide addresses the reader as a colleague ("This is our company style guide"), states rules as rules, and breaks its own rules deliberately and says so ("We break a number of grammar rules for clarity, practicality, or preference"). It sounds like a very good editor, not a brand.
- **Capitalization:** Title Case for headings and nav items ("Writing Goals and Principles", "Writing About People"); sentence case for all body copy. The nav overline is uppercase via `text-transform`. The wordmark keeps its own casing: "Mailchimp Content Style Guide".
- **Terminology:** The product is "Mailchimp"; the document is a "style guide" or "guide", never a "handbook". Content is "content"; the reader is "you". The guide is explicit that it "goes beyond basic grammar and style points".
- **Button and action labels:** There are no buttons on the reading surface. Every action is a link, and links are named for their destination ("Writing for Accessibility", "Word List", "TL;DR").
- **Structure as voice:** The page is organised "by topic based on the types of content we publish", and the copy says so. The nav is the argument: eighteen sections, each a noun phrase, in a deliberate reading order that ends with "TL;DR".
- **Empty, loading, and error states:** None exist. The document is fully static and its completeness is part of the claim.
- **Numbers, dates, and units:** None on the captured page. The guide is deliberately unquantified.

## Components

**Header bar.** A full-bleed `#f9ed32` band, 87px tall, `padding: 9px 54px`, centred content. Left-of-centre: the Freddie chimp logo (42px, `margin-right: 12px`) followed by the wordmark in **Inconsolata 20px** in `#231f20`. Below it a matching 87px shim keeps the fixed header from covering content. There is no nav, no search and no CTA in the bar — it is a title plate, not a navigation.

**Nav rail.** A white 270px panel, `.sg-nav_scroll` with `padding: 48px 18px`. At the top, the overline "GO TO SECTION" in 12px uppercase grey with 1px tracking. Below it, eighteen links in Helvetica Neue 16px/1.35 link blue, each with `margin: 18px 0`. The current section is `font-weight: bold` rather than coloured — the active state is weight, not hue. The rail scrolls independently of the article.

**Article panel.** A `#eff3f7` surface, `calc(100% − 270px)` wide, bleeding to the right viewport edge, with `padding: 18px` and `padding-left: 120px` at ≥990px. Everything readable lives here.

**Page title.** `.normalize h1` — Helvetica Neue 40px/700/1.2, `#231f20`, `letter-spacing: −0.02em`, `margin-bottom: 0.5em`. Two lines at this width.

**Lead paragraph.** The first paragraph in the article is enlarged to 20px Verdana by `#page-home .sg-article .normalize>p:first-child`. It is the only size bump on the page and it lands on the sentence that explains who the guide is for.

**Section heading.** `.normalize h2` — Helvetica Neue 26px/700/1.38, `margin-bottom: 0.5em`.

**Subheading.** `.subheading` — Helvetica Neue 18px/700/1.5, with `margin-top: 2em`, so subsections breathe twice as much above as below.

**Body paragraph.** Verdana 16px/1.69, `#231f20`, `margin-bottom: 1em`.

**Inline link.** `#3e81ed`, no underline by default, underlining on hover. The default link colour in the reset is a legacy teal `#2c9ab7`, overridden everywhere by the blue.

**Data table.** `16px` Verdana, `td { padding: 18px }`, rows divided by `1px #dcdcdc`, first two columns at 30% and the third at 40%. Plain, unstriped, unshaded.

**Blockquote.** A 3px `#52bad5` left rule, `padding: 0 18px`, `margin: 3em 0`. The only coloured rule in the document.

**Copyright footer.** Centred text on the article panel, `padding: 18px` top and bottom, carrying the Creative Commons Attribution-NonCommercial 4.0 licence link.

## Do's and Don'ts

- Do keep the yellow to the header bar and the 40%-alpha text selection. Nowhere else.
- Do keep the two-panel split — white rail, pale blue-grey article — and let the panel bleed off the right edge.
- Do set headings in Helvetica Neue and body copy in Verdana. Never swap them.
- Do keep near-black `#231f20` for all text; don't reach for pure `#000`.
- Do use the grey `#939598` overline exactly once per nav, uppercase and wide-tracked.
- Do mark the active nav item with weight (bold), not with colour.
- Do keep everything square. The logo is the only curve on the site.
- Do preserve the 18px base unit; nav margins, gutters, table padding and article padding all share it.
- Don't treat the 3.4:1 link blue or the 3.0:1 grey overline as AA-compliant. If you restyle them, darken the link to roughly `#2563d9` and the overline to `#6f7276`, and say so rather than silently changing the brand.
- Don't restyle the cookie-consent banner's dark buttons or grey borders into the brand palette — it is third-party chrome.
- Don't add a hero image, illustration or card to the article panel. The document is the design.
