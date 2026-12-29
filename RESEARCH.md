# Research log: nothing-design

Evidence behind every rule in `skills/nothing-design/`. This file sits outside the skill folder, so it is never installed with the skill.

## Scope

| Item | Value |
| --- | --- |
| Date | 27 November 2026, one session |
| Primary source | https://nothing.tech/ |
| Regional store | United Kingdom store (`nothing.tech`, prices in GBP). The site detected a visitor in Greece and offered the Greek store; I chose "Stay on United Kingdom". |
| Promotional layer live | Black Friday sale (announcement bar, "Black Friday" hero label, "Save £…" badges, strike-through prices) and a student-discount bar. All excluded. |
| Consent | Non-essential cookies declined ("Disagree and close"). |
| Transactions | One item added to the cart. No login, account, form submission, newsletter or checkout. |
| Viewports | 1440×900 and 390×844 for every sampled page; 768×1024 and 1920×1080 on the home page for breakpoints and maximum widths. |
| Tools | Claude desktop built-in browser (Chromium) for screenshots, keyboard focus, computed styles and DOM reads through JavaScript; the site's three CSS bundles downloaded with `curl` and read as text; headless Microsoft Edge driven by `puppeteer-core` for `prefers-reduced-motion` emulation (the built-in browser cannot emulate it); a Python script for WCAG contrast ratios. |
| Screenshots | `.research/` (git-ignored). File names are `NN-page-viewport-subject`. |
| Third-party analyses | None consulted. Every finding below comes from the live site. |

### Second session

| Item | Value |
| --- | --- |
| Date | 29 December 2026, one session |
| Purpose | Re-check every row below, close the November limitations, sample what is new. Results in [Re-check, December 2026](#re-check-december-2026). |
| Regional store | United Kingdom store again (GBP); the Greek store was offered and declined. |
| Promotional layer live | Free-delivery and student-discount ticker, "Save" tags on new products. Excluded. |
| Consent and transactions | Non-essential cookies declined. One item added to the cart, nothing else. |
| Pages | The 14 November pages, plus the new "Work" destination (Ear (note)) and Headphone (a). 1440×900 and 390×844 for all; the home page also at 768, 1024, 1280 and 1920. |
| Tools | Headless Microsoft Edge driven by `playwright-core` for screenshots, computed styles, keyboard, reduced motion and the accessibility tree; `curl` for the CSS; the Wayback Machine for the November CSS bundle and one November page. No screen reader. |
| Third-party skills | Read as leads only, after the site was measured; see [Gaps considered](#gaps-considered). Nothing copied. |

**Labels.** *Observed*: seen on screen. *Measured*: read from computed styles, CSS or the DOM. *Inferred*: my interpretation. Methods: `SS` screenshot, `DOM` computed style or DOM read, `CSS` stylesheet text, `KB` keyboard, `EMU` headless emulation, `CALC` computed from measured values.

## Differences from the brief

- **Fonts.** The brief reported NDot, NType 82 and Lettera Mono. `@font-face` confirms `NType82-Regular`, `NType82-Headline`, `Ndot-Regular`, `Ndot-Bold` and `LatteraMonoLL` (sic), and adds **Geist Variable** and **Geist Mono Variable** (Vercel, SIL OFL 1.1). Newer sections set body text in Geist and labels in Geist Mono; Lettera Mono survives in older components (buy card, footer rows, 404 button). See E01, E07.
- **Skills CLI docs.** The agent table now lives in `docs/agents.md` of vercel-labs/skills; the README still states Node.js 22.20 or later.
- **apple-design size.** 287 lines and 22,852 characters, matching the brief's "about 290 lines and 23,000 characters".

## What was left out of the design language

Black Friday and student-discount layers (announcement ticker, sale badges, strike-through prices, the "Black Friday" hero label); the region-selector modal (regional); the consent manager, the support page's chat widget, analytics and payment scripts, embedded video players (third-party); the Shopify checkout (commerce platform). The Support Centre (`/pages/support-centre`) runs on an older template with a different header and type set; it is used only as secondary confirmation and nothing is adopted from it alone.

## Evidence log

| ID | Finding | Label | URL · viewport · date · method |
| --- | --- | --- | --- |
| E01 | `@font-face` declares NType82-Regular, NType82-Headline, Ndot-Regular (weight 55), Ndot-Bold (57), LatteraMonoLL, Geist Variable and Geist Mono Variable (both 100–900, woff2-variations). | Measured | nothing.tech CSS bundle `CgHGY3iP.css` · n/a · 2026-11-27 · CSS |
| E02 | Display headlines use NType82 at 48px, line-height 1.0, weight 400 at ≥768px; 32px/1.0 at 390px; section h2 is 40px at 768px. | Measured | `/`, `/collections/audio`, `/headphone-1-pro-nyc-launch-event` · 1440, 768, 390 · 2026-11-27 · DOM |
| E03 | Type-scale utilities: display 40/48/60px (lh 1); heading 20/24/32px (lh 1.2/1.1/1); subheading 14/16/18px (lh 1.4); body 14/16/20px (lh 1.4/1.3/1.2); mono 11/12/14/16px (lh 1.25); dot-matrix display 30/40/60px and heading 14–20px (lh 1). | Measured | CSS bundle · n/a · 2026-11-27 · CSS |
| E04 | Utility text is Geist Mono, uppercase, letter-spacing normal: 12px for buttons and links ("Shop now", "Discover"), 14px for the nav and category labels, 11px for the announcement bar. | Measured | `/`, `/collections/audio`, `/products/headphone-1-pro` · 1440, 390 · 2026-11-27 · DOM |
| E05 | Body text is Geist: 16px/1.3 in #595A5A on light pages; 14px/1.4 in #9B9D9D and 16px in #D8D9D9 on dark pages. Body is never uppercase. | Measured | `/`, `/products/headphone-1-pro`, `/nothing-os` · 1440 · 2026-11-27 · DOM |
| E06 | The dot-matrix face (Ndot) names things and never sets sentences or primary buttons: collection title 40px, product names 20px (Ndot-Bold, 16px in lists), footer nav 40px, the "404" numeral 40px, mobile menu items 30px, date labels 16–20px. | Measured | `/`, `/collections/audio`, 404, mobile menu · 1440, 390 · 2026-11-27 · DOM |
| E07 | Two component generations coexist: older `type-callout` (Lettera Mono 11px uppercase) on the phone buy card, the 404 button and footer rows; newer `text-mono-*` (Geist Mono) elsewhere. | Measured; generations Inferred | `/products/phone-4a-pro`, 404, footer · 1440 · 2026-11-27 · CSS, DOM |
| E08 | Letter-spacing is `normal` on every measured text style, including uppercase mono labels and 48px display. | Measured | all sampled pages · 1440, 390 · 2026-11-27 · DOM |
| E09 | Editorial body measure is 576px at 16px (about 70 characters per line); the lead paragraph is NType 32px; pull quotes 32px. | Measured | `/headphone-1-pro-nyc-launch-event` · 1440 · 2026-11-27 · DOM |
| E10 | Parenthesised indices "( 1 )", "( 2 )" in the dot-matrix face (16px) mark sections and image callouts. | Observed, Measured | `/about`, `/nothing-os`, `/products/cmf-speaker-m` · 1440 · 2026-11-27 · SS, DOM |
| E11 | A place-and-date label (dot-matrix, 16–20px, uppercase) sits in column 1 while the headline it belongs to starts mid-grid. | Observed | `/` editorial strip, `/headphone-1-pro-nyc-launch-event` · 1440 · 2026-11-27 · SS (`08-…`, `33-…`) |
| E12 | Root colour tokens (RGB triplets): greyscale 100 #F4F4F4, 150 #EDEDED, 200 #D8D9D9, 300 #CBCCCC, 400 #BEC0C0, default #B1B3B3, 600 #9B9D9D, 700 #858787, 800 #6F7070, 900 #595A5A, 1000 #3C3C3C, black #040404, white #FFFFFF, dark-mode #040404 and #181818; accents yellow #FFC700, red #C8102E, blue #002F6C. | Measured | CSS bundle · n/a · 2026-11-27 · CSS |
| E13 | Light pages sit on #F4F4F4. Flagship audio and Nothing OS pages are fully dark (`html.dark`, #040404); the editorial page uses #181818. | Measured | `/`, `/products/headphone-1-pro`, `/nothing-os`, editorial · 1440 · 2026-11-27 · DOM |
| E14 | Yellow marks action and state only: checkout button fill, selected tab text (`aria-selected="true"`) on dark, selected thumbnail border on dark, keyboard focus outline, 8–12px dot markers on About images, the Playground primary button. | Measured, Observed | cart panel, `/products/headphone-1-pro`, `/about`, playground · 1440, 390 · 2026-11-27 · DOM, SS |
| E15 | Red appears in the interface once: a 16–24px square (#C6102E) pulsing before the About statement (opacity 1 → 0.5, 2s). Other red is in product photography. | Measured | `/about` · 1440, 390 · 2026-11-27 · DOM |
| E16 | Blue #002F6C appears only as the "( Read More )" link colour on the legacy Support Centre. | Measured | `/pages/support-centre` · 1440 · 2026-11-27 · DOM |
| E17 | On the CMF sub-brand pages the interface stays greyscale; colour arrives only through the saturated product photography. | Observed | `/collections/cmf`, `/products/cmf-speaker-m` · 1440 · 2026-11-27 · SS (`42-…`, `43-…`) |
| E18 | Contrast: #595A5A on #F4F4F4 6.29:1; #6F7070 4.52:1; #858787 3.28:1 (used for 14px spec text on the CMF product page, fails AA); #9B9D9D on #040404 7.52:1; yellow on #F4F4F4 1.42:1, on white 1.56:1, on black 13.10:1; red on #F4F4F4 5.35:1, on black 3.48:1; #EDEDED tile on #F4F4F4 1.06:1. | Measured | values from E12, E28 · n/a · 2026-11-27 · CALC |
| E19 | Grid: 6 columns below 768px, 12 at 768px and up; 8px column gap; 8px outer padding; no max-width wrapper (grid 1425px wide at 1440, 1905px at 1920). | Measured | `/` · 390, 768, 1440, 1920 · 2026-11-27 · DOM |
| E20 | Breakpoints in CSS: 400, 640, 768, 914, 1024, 1280, 1536, 1792px. Hover-only styles sit behind `@media (hover: hover)`. | Measured | CSS bundle · n/a · 2026-11-27 · CSS |
| E21 | Section rhythm: 96px (below 768) / 144px (768 and up) between home sections; 40, 64 and 96px row gaps inside sections; dark bands padded 96/144px at the top. | Measured | `/` · 1440, 390 · 2026-11-27 · DOM |
| E22 | Spans: section headers and the nav use the centre 6 columns (start 4); the category row spans 10 (start 2); the "Make it yours" gallery breaks the grid on purpose with spans 5@1, 5@8 and 3@7. | Measured | `/` · 1440 · 2026-11-27 · DOM, SS (`06-…`) |
| E23 | The home hero is 100% of the viewport height at 1440 (900px) and 82% at 390 (693 of 844px). | Measured | `/` · 1440, 390 · 2026-11-27 · DOM |
| E24 | Nav width: full width at 390, 8 columns (489px) at 768, 6 columns (701px) at 1440, capped at 45rem (720px) from 1280 (621px at 1280, 720px at 1920). Inline nav links replace the menu button at 1280px; at 1024 the menu button still shows. | Measured | `/` · 390, 768, 1024, 1280, 1440, 1920 · 2026-11-27 · DOM |
| E25 | Display type stops at 48px at 1920; extra width goes to margins and image size. | Measured | `/` · 1920 · 2026-11-27 · DOM, SS (`58-…`) |
| E26 | The About page uses its own grid: 12 columns, 16px gap, 16px padding, background #F5F5F5. | Measured | `/about` · 1440 · 2026-11-27 · DOM |
| E27 | Home sequence alternates density and tone every one or two sections: full-bleed hero → dense light category row → dark CTA band → asymmetric light gallery → dark product hero → text strip → full-bleed story → two-up cards → full-bleed story → text strip → grey value-props band → dark newsletter → black footer. | Measured, Observed | `/` · 1440 · 2026-11-27 · DOM, SS (`03-…` to `12-…`) |
| E28 | Product tiles: #EDEDED on #F4F4F4, radius 8px, no border or shadow, product cutout centred, dot-matrix name, price, swatches. The whole tile is the link via an `::after` overlay whose focus outline follows the 8px radius. | Measured | `/collections/audio`, `/collections/cmf` · 1440, 390 · 2026-11-27 · DOM |
| E29 | Frosted surfaces all use `backdrop-filter: blur(45px)` with tints: white 80% (nav, cart panel, buy card), grey-900 5% (selectors), grey-900 or grey-1000 60% (dark). | Measured | CSS bundle, `/products/phone-4a-pro`, cart panel · 1440 · 2026-11-27 · CSS, DOM |
| E30 | Radii: 4px (nav, cart panel, newer buttons), 6px (buy-card buttons and selectors), 8px (tiles, buy card), full pill only on Playground and the legacy support page. | Measured | `/`, `/products/phone-4a-pro`, `/collections/audio` · 1440 · 2026-11-27 · DOM, CSS |
| E31 | No box-shadow on the nav, tiles, cards, buy card or cart panel. | Measured | same pages · 1440 · 2026-11-27 · DOM |
| E32 | Footer: a stack of 40px dot-matrix links, then a narrow column of utility rows (11px mono uppercase, icon right) on dark tiles, then a row of small links. Same structure at 390, full width. | Observed, Measured | footer on all pages · 1440, 390 · 2026-11-27 · SS (`12-…`, `56-…`) |
| E33 | Hero text sits bottom-left over a gradient scrim: `linear-gradient(to top, rgba(4,4,4,.6), transparent)` covering 50% of the height at ≥768 and 75% below. | Measured | `/` · 1440, 390 · 2026-11-27 · DOM |
| E34 | Product imagery: cutouts centred on a flat grey tile or a black field, no props; colour variants lined up in a row with a floor reflection. | Observed | `/collections/audio`, `/products/headphone-1-pro`, `/products/phone-4a-pro` · 1440 · 2026-11-27 · SS (`22-…`, `29-…`, `20-…`) |
| E35 | Lifestyle imagery: person cutouts on the page tone (phone page), full-bleed scenes (home stories, Community), staggered and overlapping editorial images that bleed off the edge (editorial, About). | Observed | `/products/phone-4a-pro`, `/headphone-1-pro-nyc-launch-event`, `/about` · 1440, 390 · 2026-11-27 · SS |
| E36 | Hero art direction changes per breakpoint: three products at 1440, one product at 768, a tighter crop at 390. | Observed | `/` · 1440, 768, 390 · 2026-11-27 · SS (`03-…`, `57-…`, `15-…`) |
| E37 | Dot-grid texture: a fixed full-viewport layer of 1px white dots, pitch (viewport − 64px) / 12 (113px at 1440, 153px at 1920), opacity 0.3, `mix-blend-mode: difference`, `pointer-events: none`. | Measured | `/` · 1440, 1920 · 2026-11-27 · DOM |
| E38 | "+" registration marks in the page corners and a stack of small squares on the right edge as a section-progress indicator (active square red). | Observed | `/about` · 1440, 390 · 2026-11-27 · SS (`36-…`, `53-…`) |
| E39 | Floating nav: frosted white 80%, radius 4px, padding 16px, 14px mono uppercase links, 32×32px icon buttons. It slides up out of view on scroll down (`translateY(-95px)`, 0.476s `cubic-bezier(.4,0,.2,1)`) and returns on scroll up. | Measured, Observed | `/` · 1440 · 2026-11-27 · DOM, SS |
| E40 | Hovering one nav item dims its siblings to 60% opacity, only under `(hover: hover)`; nav links transition opacity over 150ms. | Measured | `/` · 1440 · 2026-11-27 · CSS, DOM |
| E41 | Small mono links are underlined on touch devices; under `(hover: hover)` the underline is transparent until hover or focus (300ms colour transition). | Measured | `/` announcement links · 1440 · 2026-11-27 · CSS |
| E42 | Buttons: newer set is a white or black fill, 12px mono uppercase plus a chevron, radius 4px, about 39px tall; the buy card's button is black, 11px mono uppercase, 48px tall, radius 6px, hover background black at 80%, 200ms. | Measured | `/`, `/products/phone-4a-pro` · 1440 · 2026-11-27 · DOM |
| E43 | Option selectors (colour, storage) are 48px-tall frosted grey buttons with a chevron, two per row. | Measured | `/products/phone-4a-pro` · 1440, 390 · 2026-11-27 · DOM, SS (`18-…`, `51-…`) |
| E44 | Sticky buy bar at the bottom: product name left, Overview/Specs tabs, price, colour select, "Add to bag". At 390 it becomes a card with a full-width "price · Buy" button. | Observed | `/products/headphone-1-pro`, `/products/cmf-speaker-m` · 1440, 390 · 2026-11-27 · SS (`22-…`, `49-…`) |
| E45 | Specs are accordion rows: 14–16px mono label, chevron right. | Observed | `/products/headphone-1-pro` · 1440 · 2026-11-27 · SS (`27-…`) |
| E46 | Cart panel opens under the nav at the nav's width (701px), frosted white 80%, radius 4px, over a scrim of #3C3C3C at 54%. Focus stays on the "Add to bag" trigger and the panel has no `role="dialog"` or `aria-modal`. | Measured | `/products/cmf-speaker-m` · 1440 · 2026-11-27 · DOM, SS (`44-…`) |
| E47 | Quantity steppers measure 23.2×24.5px (labelled "Decrease/Increase quantity"); nav icon buttons 32×32px; mobile menu items 21px tall on a ~27px pitch. | Measured | cart panel, `/` · 1440, 390 · 2026-11-27 · DOM |
| E48 | Empty cart: one 24px serif sentence, one black button ("Continue shopping"), a row of mono category links as ways out. | Observed, Measured | `/cart` · 1440 · 2026-11-27 · SS (`41-…`), DOM |
| E49 | 404: a 40px dot-matrix "404" above a white dialog-like card with a serif heading, a one-sentence explanation and a full-width black "Back to home" button. | Observed, Measured | 404 · 1440 · 2026-11-27 · SS (`46-…`), DOM |
| E50 | Mobile menu: a frosted panel under the nav bar with 30px dot-matrix uppercase items, chevrons on items with submenus; the menu button toggles `aria-expanded`. | Measured, Observed | `/` · 390 · 2026-11-27 · DOM, SS (`16-…`) |
| E51 | Collection filters: a row of mono uppercase links with the current one underlined at 1440; at 390 the row becomes a single dropdown plus "Filter & sort". | Observed | `/collections/audio` · 1440, 390 · 2026-11-27 · SS (`28-…`, `52-…`) |
| E52 | Phone product page opens as an "explore" field: small labelled thumbnails scattered around a central cutout, with a frosted buy card (max-width 576px) pinned bottom-centre. | Observed, Measured | `/products/phone-4a-pro` · 1440 · 2026-11-27 · SS (`17-…`), DOM |
| E53 | Transition durations in CSS: 100, 150, 200, 220, 300 and 500ms; default easing `cubic-bezier(.4,0,.2,1)`; one custom curve `cubic-bezier(.74,0,.19,.99)` at 220ms. | Measured | CSS bundle · n/a · 2026-11-27 · CSS |
| E54 | Category images scale to 1.05 over 500ms on hover, only at ≥1024px; the transition is removed under reduced motion (`transition-property: none`). | Measured | `/` · 1440 · 2026-11-27 · CSS, EMU |
| E55 | No load or scroll-reveal animations were running after load on home or the audio product page; sections are static until interacted with (header, carousels and the promo ticker aside). | Measured | `/`, `/products/headphone-1-pro` · 1440 · 2026-11-27 · EMU (`document.getAnimations()`) |
| E56 | Overflowing single-line labels scroll sideways (`scroll-overflow` keyframes) only under `prefers-reduced-motion: no-preference`; under `reduce` they wrap (`white-space: normal`). | Measured | CSS bundle · n/a · 2026-11-27 · CSS |
| E57 | Under `prefers-reduced-motion: reduce` the About page's red square keeps pulsing (it uses an unconditional `animate-pulse`) and the promo ticker keeps sliding. | Measured | `/about`, `/` · 1440 · 2026-11-27 · EMU (`.research/rm-about/`, `.research/rm-home/`) |
| E58 | A smooth-scroll script is active (`html.lenis`); its code reads `prefers-reduced-motion: reduce`. | Measured; effect Inferred | `/` · 1440 · 2026-11-27 · DOM, JS bundle text |
| E59 | Keyboard focus: 2px solid #FFC700 outline, offset 2–4px. On the white nav it measures 1.56:1 against the bar (fails the 3:1 focus-indicator minimum); on black it is 13.1:1. | Measured | `/` · 1440 · 2026-11-27 · KB, DOM, SS (`14-…`) |
| E60 | Headlines are sentence case, short, often a fragment ending in a full stop ("Make it yours."); nav and button labels are one or two words; product names carry parenthesised model numbers. | Observed | `/`, `/collections/audio` · 1440 · 2026-11-27 · SS |
| E61 | Empty and error states use one plain sentence plus one action ("Your cart is empty" + "Continue shopping"; 404 explanation + "Back to home"). | Observed | `/cart`, 404 · 1440 · 2026-11-27 · SS |
| E62 | Mobile recomposition of the cart: the line item turns from a vertical tile into a horizontal row (image left, details right); the order-total row disappears and the price moves into the checkout button ("£79 · Checkout"). | Observed | `/cart` · 390 vs 1440 · 2026-11-27 · SS (`55-…`, `45-…`) |
| E63 | Mobile recomposition of the home categories: a horizontal scroll-snap row (`snap-x snap-mandatory`, bleeding 8px past the margin) below 1024px, a 4-column grid above. | Measured | `/` · 390, 1440 · 2026-11-27 · DOM |
| E64 | The collection title is centred at 1440 and left-aligned at 390. | Observed | `/collections/audio` · 1440, 390 · 2026-11-27 · SS (`28-…`, `52-…`) |
| E65 | Audio product sequence: centred headline + link + product render, 3-up feature cards (24px serif title, 14px grey body), a frosted info bar, centred headline sections, app cards, specs accordion. Pacing comes from alternating one-object sections with three-up grids. | Observed | `/products/headphone-1-pro` · 1440 · 2026-11-27 · SS (`22-…` to `27-…`) |
| E66 | The interface is information-sparse on marketing pages (one headline and one action per viewport) and dense on product specs and the cart (14px rows, 8px gaps). | Observed, Measured | `/`, `/products/headphone-1-pro`, `/cart` · 1440 · 2026-11-27 · SS, DOM |
| E67 | Secondary: Playground uses the same three voices (dot-matrix, display serif, Geist Mono) on #F2F2F2 with a faint grid, scattered objects around a central serif headline, and a yellow primary button. | Observed, Measured | https://playground.nothing.tech/ · 1440 · 2026-11-27 · SS (`48-…`), DOM |
| E68 | Secondary: Community repeats the home hero pattern (full-bleed photo, serif headline bottom-left, dot-matrix label above, white button plus text link). | Observed | `/community` · 1440 · 2026-11-27 · SS (`47-…`) |
| E69 | Under reduced motion, hover zoom stops (E54) and overflow labels wrap (E56): the site removes decorative motion rather than replacing it. | Measured; pattern Inferred | `/` · 1440 · 2026-11-27 · EMU, CSS |
| E70 | Images carry an `lqip` class and appear as blurred low-resolution placeholders until loaded; no skeleton shimmer was seen. | Measured (class), Observed (blur) | `/`, `/headphone-1-pro-nyc-launch-event`, `/nothing-os` · 1440 · 2026-11-27 · DOM, SS (`33-…`, `30-…`) |

## Re-check, December 2026

Second session, 29 December 2026. *Holds*: same value. *Changed*: new value given. *Gone*: no longer on the site. *Not checked*: reason given. Every row is dated 2026-12-29; the label follows the original row unless stated. CSS rows compare the November bundle (`CgHGY3iP.css`, archived by the Wayback Machine on 2026-11-27 at 21:22 UTC) with today's three bundles: of 1,859 November rules, 1,831 are unchanged, 28 are gone and 181 are new, mostly page-level utilities and an unused shop template.

| ID | Status | Value now | URL · viewport · date · method |
| --- | --- | --- | --- |
| E01 | Holds | Same seven families; Geist and Geist Mono are now split into unicode-range subsets. | CSS bundles · n/a · 2026-12-29 · CSS |
| E02 | Holds | 48px/1.0 from 768px, 32px at 390px. Section h2 stays at 40px up to 1024px and reaches 48px at 1280px. | `/` · 390, 768, 1024, 1280, 1440, 1920 · 2026-12-29 · DOM |
| E03 | Holds | Every type utility is unchanged except the legacy `type-callout-cs`, which is gone. | CSS bundles · n/a · 2026-12-29 · CSS |
| E04 | Changed | Nav links are 13px below 1400px and 14px from 1400px. Buttons and links are still 12px, dense labels 11px, tracking normal. | `/`, CSS bundles · 1440 · 2026-12-29 · DOM, CSS |
| E05 | Holds | 16px/1.3 #595A5A on light; 16px #D8D9D9 and 14px #9B9D9D on dark. | `/`, `/products/headphone-1-pro`, `/nothing-os` · 1440 · 2026-12-29 · DOM |
| E06 | Changed | Collection title 40px, product names 16–20px, "404" 40px, mobile menu 30px and date labels 20px hold. The 40px dot-matrix footer links are gone (E32). | `/`, `/collections/audio`, 404, menu · 1440, 390 · 2026-12-29 · DOM |
| E07 | Changed | Still two generations. The footer moved to Geist Mono; Lettera Mono remains on the phone buy card, the 404 button and two About labels. | `/products/phone-4a-pro`, 404, `/about` · 1440 · 2026-12-29 · DOM |
| E08 | Holds | `normal` on every measured text style on 15 pages. | all sampled pages · 1440 · 2026-12-29 · DOM |
| E09 | Holds | 576px at 1440 and at 1920; lead and pull quotes 32px. | `/headphone-1-pro-nyc-launch-event` · 1440, 1920 · 2026-12-29 · DOM |
| E10 | Holds | "( 1 )" at 16px in the dot-matrix face. | `/about`, `/nothing-os` · 1440 · 2026-12-29 · DOM, SS |
| E11 | Changed | On the home page the 20px dot-matrix label now starts in column 2, its headline in column 6. On the editorial page the date is 16px Geist, centred under the headline. | `/`, `/headphone-1-pro-nyc-launch-event` · 1440 · 2026-12-29 · DOM, SS |
| E12 | Holds | All 16 greyscale and accent tokens are identical. | CSS bundles · n/a · 2026-12-29 · CSS |
| E13 | Changed | Flagship audio, Nothing OS and editorial pages all sit on #181818, with full-width #000000 bands inside. The November value was a misreading: an archived copy of 26 November already has `dark:bg-greyscale-dm-light` (#181818) on `body` and `main`. | `/products/headphone-1-pro`, `/products/ear-note`, `/nothing-os`, editorial · 1440 · 2026-12-29 · DOM; archive HTML |
| E14 | Holds | Checkout fill, selected tab, selected thumbnail, focus outline and About dots, plus "Sign up", "Download" and "Explore all audio" buttons. | cart, `/products/headphone-1-pro`, `/`, `/nothing-os` · 1440 · 2026-12-29 · DOM |
| E15 | Changed | The pulsing square holds (20px). Every store page now also has a static 10px red square in the footer. | `/about`, footer · 1440 · 2026-12-29 · DOM |
| E16 | Changed | Blue also fills a "New" tag on a collection tile. | `/pages/support-centre`, `/collections/audio` · 1440 · 2026-12-29 · DOM |
| E17 | Holds | Greyscale interface, saturated products. | `/collections/cmf`, `/products/cmf-speaker-m` · 1440, 390 · 2026-12-29 · SS |
| E18 | Holds | Ratios recomputed from unchanged tokens. On #181818: yellow 11.35:1, #D8D9D9 12.55:1, #9B9D9D 6.51:1. | n/a · n/a · 2026-12-29 · CALC |
| E19 | Holds | 6 and 12 columns, 8px gap and padding, no wrapper (1920px wide at 1920). | `/` · 390 to 1920 · 2026-12-29 · DOM |
| E20 | Changed | The same eight, plus 1400px (nav type and gaps). | CSS bundles · n/a · 2026-12-29 · CSS |
| E21 | Holds | 96px and 144px between sections; 40, 64 and 96px row gaps. The first gap after the hero is 50px (390) and 100px (768 up). | `/` · 390 to 1920 · 2026-12-29 · DOM |
| E22 | Holds | Nav 6 columns, category row 10, gallery 5@1, 5@8, 3@7. | `/` · 1440 · 2026-12-29 · DOM, SS |
| E23 | Holds | 900 of 900px and 693 of 844px. | `/` · 1440, 390 · 2026-12-29 · DOM |
| E24 | Holds | Full, 8 columns, 6 columns, 720px cap; inline links from 1280px. | `/` · 390 to 1920 · 2026-12-29 · DOM |
| E25 | Holds | 48px at 1920. | `/` · 1920 · 2026-12-29 · DOM |
| E26 | Not checked | The 12-column, 16px grid is still there at 390; the background of the inner wrapper was not read. No rule cites this row. | `/about` · 390 · 2026-12-29 · DOM |
| E27 | Changed | Full-bleed hero → light category row → full-bleed product → text strip → asymmetric gallery → full-bleed story → two-up cards → full-bleed story → text strip → grey value-props band → dark newsletter card → light footer. The dark CTA band is gone; density and tone still alternate every one or two sections. | `/` · 1440 · 2026-12-29 · DOM, SS |
| E28 | Holds | #EDEDED, 8px, no border or shadow, stretched `::after` link. | `/collections/audio` · 1440 · 2026-12-29 · DOM |
| E29 | Holds | `blur(45px)`; white 80%, #595A5A 5%, #3C3C3C 60%. | `/`, `/products/phone-4a-pro`, cart · 1440 · 2026-12-29 · DOM |
| E30 | Changed | 4, 6 and 8px hold. Full pills now also appear on store pages, for small status tags ("New", "Save"). | `/collections/audio`, `/products/ear-note` · 1440 · 2026-12-29 · DOM |
| E31 | Holds | No elevation shadow on 15 pages; the only `box-shadow` values are 1px rings on swatches and the billing toggle. | all sampled pages · 1440 · 2026-12-29 · DOM |
| E32 | Changed | Redesigned: four columns of 14px Geist links, sentence case, under 12px mono uppercase heads, on light grey. No dot-matrix, no tiles. | footer · 1440, 390 · 2026-12-29 · DOM, SS |
| E33 | Changed | 60% over 50% at 1440 holds. At 390 it is 75% black over 75% of the height. The November stylesheet already had this value, so the first study missed it. | `/` · 1440, 390 · 2026-12-29 · DOM, CSS |
| E34 | Holds | Cutouts on flat grey or black. Some feature tiles on new pages use a dark blue-grey gradient behind the object. | `/collections/audio`, `/products/ear-note` · 1440 · 2026-12-29 · SS |
| E35 | Holds | Cutouts on the page tone, full-bleed scenes, staggered editorial images. | `/products/phone-4a-pro`, editorial, `/about` · 1440, 390 · 2026-12-29 · SS |
| E36 | Changed | One product at every width now, but still a separate file and crop per breakpoint (three sources at 1440, 768 and 390). | `/` · 1440, 768, 390 · 2026-12-29 · DOM, SS |
| E37 | Holds | Fixed layer, opacity 0.3, `difference`, `pointer-events: none`, pitch (viewport − 64px) / 12. | `/` · 390 to 1920 · 2026-12-29 · DOM, SS |
| E38 | Holds | "+" marks and a stack of squares with the active one red. | `/about` · 1440, 390 · 2026-12-29 · SS |
| E39 | Holds | Same bar; slides up 91px in 0.476s and returns on scroll up. Tab moves focus to its links while it is hidden, and it stays hidden. | `/` · 1440 · 2026-12-29 · DOM, KB |
| E40 | Holds | Siblings at 60%, 150ms; now also seen on screen. | `/` · 1440 · 2026-12-29 · DOM, SS |
| E41 | Holds | The rule is unchanged in the stylesheet. | CSS bundles · n/a · 2026-12-29 · CSS |
| E42 | Holds | 39–40px and 48px tall; 4px and 6px radius; 200ms. | `/`, `/products/phone-4a-pro` · 1440 · 2026-12-29 · DOM |
| E43 | Holds | 48px tall, two per row; one full-width when there is one choice. | `/products/phone-4a-pro`, `/products/headphone-a` · 1440, 390 · 2026-12-29 · DOM, SS |
| E44 | Holds | Same bar and mobile card. It is on screen from the first viewport, not after a scroll. | `/products/headphone-1-pro`, `/products/ear-note` · 1440, 390 · 2026-12-29 · SS |
| E45 | Holds | 16px mono label, chevron right, 52px rows; a heading wraps a button with `aria-expanded` and `aria-controls`. | `/products/headphone-1-pro` · 1440 · 2026-12-29 · DOM |
| E46 | Holds | 708px, white 80%, 4px, scrim #3C3C3C at 54%; no dialog role, focus stays on the trigger. Escape does close it. | `/products/cmf-speaker-m` · 1440 · 2026-12-29 · DOM, KB |
| E47 | Changed | Steppers 23.2×24.5px and icon buttons 32×32px hold. Menu items are still 21px tall, on a 45px pitch (was about 27px). | cart, `/` · 1440, 390 · 2026-12-29 · DOM |
| E48 | Holds | One 24px serif sentence, one black button, a row of mono links. | `/cart` · 1440 · 2026-12-29 · DOM |
| E49 | Holds | 40px "404", white card, 24px serif heading, one sentence, full-width button. Same at 390. | 404 · 1440, 390 · 2026-12-29 · DOM, SS |
| E50 | Holds | 30px dot-matrix items on a frosted panel; `aria-expanded` toggles. | `/` · 390 · 2026-12-29 · DOM, SS |
| E51 | Holds | Link row with the current one underlined; dropdown plus "Filter & sort" at 390. | `/collections/audio` · 1440, 390 · 2026-12-29 · SS |
| E52 | Holds | Same explore field and 576px buy card, now also on a second product page. | `/products/phone-4a-pro`, `/products/headphone-a` · 1440 · 2026-12-29 · DOM, SS |
| E53 | Holds | Same durations and curves. | CSS bundles · n/a · 2026-12-29 · CSS |
| E54 | Changed | Category images scale to **1.02**, not 1.05, over the same 500ms at 1024px and up. `scale-105` is gone from the stylesheet. | `/`, CSS bundles · 1440 · 2026-12-29 · DOM, CSS |
| E55 | Changed | No CSS or script animation runs on load or as sections arrive, as before. Film does: background videos autoplay when they enter the viewport (E73). | 15 pages · 1440 · 2026-12-29 · EMU |
| E56 | Holds | Same keyframes and the same `white-space: normal` under `reduce`. | CSS bundles · n/a · 2026-12-29 · CSS |
| E57 | Changed | The red square still pulses under `reduce`. The promo ticker now stops. | `/about`, `/` · 1440 · 2026-12-29 · EMU |
| E58 | Holds | `html.lenis` on every store page. | `/` · 1440 · 2026-12-29 · DOM |
| E59 | Holds | 2px #FFC700, 2px offset, 1.56:1 on the white bar. | `/` · 1440 · 2026-12-29 · KB, DOM |
| E60 | Holds | "Work smarter", "Make it yours."; parenthesised model names. | `/`, `/collections/audio` · 1440 · 2026-12-29 · SS |
| E61 | Holds | Same sentence-plus-action pattern. | `/cart`, 404 · 1440 · 2026-12-29 · DOM |
| E62 | Holds | Horizontal line item; "£99 · Checkout" at 374×40px. | `/cart` · 390 · 2026-12-29 · DOM, SS |
| E63 | Holds | `x mandatory` snap rows bleeding to the screen edge, on two sections. | `/` · 390 · 2026-12-29 · DOM |
| E64 | Holds | Centred at 1440, left at 390. | `/collections/audio` · 1440, 390 · 2026-12-29 · SS |
| E65 | Changed | The page now opens on a gallery hero, then alternates 48px sections, tabbed features and black bands. Three-up rows of equals persist on Nothing OS (feature cards) and Ear (note) (plans). | `/products/headphone-1-pro`, `/nothing-os`, `/products/ear-note` · 1440 · 2026-12-29 · SS |
| E66 | Holds | One headline and one action per marketing viewport; 14px rows in specs and cart. | `/`, `/cart`, `/products/headphone-1-pro` · 1440 · 2026-12-29 · SS, DOM |
| E67 | Holds | Same three voices and yellow primary buttons. | https://playground.nothing.tech/ · 1440 · 2026-12-29 · SS, DOM |
| E68 | Holds | Same hero pattern. | `/community` · 1440, 390 · 2026-12-29 · SS |
| E69 | Holds | The site removes decorative motion under `reduce`; most films pause too (E73). | 15 pages · 1440 · 2026-12-29 · EMU |
| E70 | Holds | `lqip` on 13 home images; no shimmer. | `/` · 1440 · 2026-12-29 · DOM |

### New findings

| ID | Finding | Label | URL · viewport · date · method |
| --- | --- | --- | --- |
| E71 | Dark pages use two panel tints on #181818: #F4F4F4 at 10% (media tiles) and #3C3C3C at 60% (cards). Both land on #2E2E2E. Radius 8px, no border. | Measured | `/products/ear-note`, `/products/headphone-1-pro`, `/nothing-os` · 1440 · 2026-12-29 · DOM, CALC |
| E72 | "Work" in the navigation is not a section page: it opens the Ear (note) product page. | Measured | `/` → `/products/ear-note` · 1440 · 2026-12-29 · DOM |
| E73 | Background films autoplay as they enter the viewport on nine pages. No pause control was found, except a play button on `/nothing-os`. Under `reduce` they pause on six of the nine and keep playing on `/products/phone-4a-pro`, `/products/headphone-a` and `/about`. | Measured | 15 pages · 1440 · 2026-12-29 · EMU |
| E74 | Act titles on Ear (note) type themselves out as they enter the viewport. They are film, not text: the player has no accessible name and the words are not in the page. | Observed, Measured | `/products/ear-note` · 1440, 390 · 2026-12-29 · SS, DOM |
| E75 | A segmented control switches monthly and annual prices: `radiogroup` with a label, arrow keys work, #3C3C3C at 60%, 4px radius, 2px inset, white thumb with 2px radius, 12px mono, options 28px tall. It is the only one found. | Measured | `/products/ear-note` · 1440, 390 · 2026-12-29 · DOM, KB |
| E76 | Three plan cards share one row as equals, 8px apart, with no plan highlighted; at 390 they become a snap row. | Observed, Measured | `/products/ear-note` · 1440, 390 · 2026-12-29 · SS, DOM |
| E77 | No data table, chart or switch appears on any of the 15 store pages. Specs and plan features are lists and key–value rows. | Measured | 15 pages · 1440 · 2026-12-29 · DOM |
| E78 | The newsletter form: 448×48px field, #3C3C3C at 60%, radius 4px, no border, a placeholder but no label; an 18px checkbox. | Measured | `/` · 1440 · 2026-12-29 · DOM |
| E79 | Accessibility tree: no skip link and no live region on ten pages; three `h1` elements on both long audio product pages; product films have no name; after "Add to bag" the next Tab goes to the site logo, not into the open cart panel. | Measured | ten pages · 1440 · 2026-12-29 · DOM, KB (accessibility tree) |
| E80 | Support Centre and 404 at 390: the 404 keeps its card and full-width button; the Support Centre stacks outlined pills in 18px Lettera Mono, unlike the rest of the site. | Observed | 404, `/pages/support-centre` · 390 · 2026-12-29 · SS |

### New pages through the ten lenses

Home and Ear (note), which is both the "Work" page and its product page, at 1440×900 and 390×844.

| Lens | Rule | Home | Ear (note) |
| --- | --- | --- | --- |
| Focal point | C1 | Confirms: one product film per hero | Confirms; three equal plans share focus (E76), the exception C1 already allows |
| Grid and edges | C2 | Confirms (E19, E22) | Confirms: plan cards span 4 of 12 |
| Scale contrast | C5 | Confirms: 48/24/16 | Confirms: 48/24/16, 32/20/16 at 390 |
| Space and density | C8 | Confirms: 144 and 96px | Confirms: 144px between sections, 8px between cards |
| Grouping | C4 | Confirms | Confirms: tonal cards (E71); only the toggle has an outline |
| Sequence | Core Idea | Confirms (E27) | Confirms: #181818 and black alternate |
| Signal | C7 | Bends: a yellow promo bar competes with one yellow button | Bends: yellow marks the discount, the buy button is white. Both are promotional, so C7 stays |
| Type roles | C6 | Confirms | Confirms |
| Framing | C12 | Confirms | Bends: some tiles hold a gradient, not a flat tone (E34) |
| Recomposition | C11 | Confirms: snap rows, tighter crop | Confirms: plans become a snap row, the buy bar a card with the price in the button |

No composition rule is broken on two pages. One sentence outside them is: §7's "Nothing animates on load or on scroll" (E39, E44, E73).

### Gaps considered

A gap counts only if a fresh agent got a brief wrong because the skill was silent, or a pattern recurs on two nothing.tech pages with no rule for it, and sharpening an existing line would not close it.

| Need | Evidence | Verdict |
| --- | --- | --- |
| Colour in charts | A fresh agent with 1.0.0 put the brand colour on twelve chart bars and marked C7 as failed; the site has no charts (E77) | Rejected after testing. A clause in C7 was tried in two wordings; six of six blind judges preferred the 1.0.0 pages to the ones made with it (see [Tests](#tests)) |
| Data tables | None on the site (E77); the 1.0.0 agent built a correct table that becomes stacked rows at 390 unaided | Rejected |
| Segmented controls | One page only (E75); the 1.0.0 agent's filter was correct | Rejected |
| Switches | None on the site, and no brief went wrong without one | Rejected |
| Plan and pricing cards | One page (E76); C1's three-up exception and C11's snap rows cover it | Rejected |
| `prefers-contrast: more` | Not in the site's CSS, and no brief failed on it | Rejected |
| Background film | Nine pages (E73) | Already covered by COMPONENTS.md §10 |
| Light and dark as equal modes, platform mappings, a longer component list (other Nothing-inspired skills) | The site chooses dark per page (E13); native output is out of scope; no brief failed for lack of them | Rejected |
| Starting work instead of greeting | Agents load skills mid-task, and a greeting-only reply can end the turn; Emil Kowalski's skills changed this on 9 December 2026 | Accepted as a wording change |

## Tests

Run on 29 December 2026 with Claude Code 2.1.358 and `claude-sonnet-5-6` at medium effort. Every run was a fresh session in an empty project that held only the brief, its source files and one version of the skill. Raw runs stay in `.research/`, which is not published.

### Briefs

| Brief | Mode | Subject (all invented) |
| --- | --- | --- |
| Slipware Yard | Create | A booking page for a new ceramics studio with one colour and no typeface |
| Brackmere Rail | Refine | A train operator's delay dashboard with its own typeface, logo and plum |
| Larkwell Clinic | Review | An appointment form with ten faults planted, and listed, before any run |

### Old against new

*Checks* are eleven items of the quality checklist that a script can measure at 1440 and 390: type sizes, size ratio, shadows, accent use, contrast, sideways scroll, a primary action within thumb reach, target size, focus rings, loops, and values outside the tokens. *Blind* is what fresh judges chose when shown an old and a new page as A and B, without being told what either was. Each new page met two old ones, and the order was swapped between judges.

| Version | Create: checks | Create: blind | Refine: checks | Refine: blind | Review |
| --- | --- | --- | --- | --- | --- |
| No skill | 8 of 11 | Not judged | Not run | Not run | Not run |
| 1.0.0, two runs | 11, 11 | Baseline | 10, 10 | Baseline | 10 of 10 faults, 0 false |
| First draft of 1.1.0 | 11 | 1 of 2 | 11 | **0 of 2** | 10 of 10 faults, 0 false |
| Second draft | 11 | **0 of 4** | 9 | **0 of 4** | Not run again |
| 1.1.0, two runs | 11, 11 | 2 of 4 | 10, 10 | 4 of 4 | Not run again |

- **Refine is better than on 1.0.0; Create and Review are level.** One new Create page beat both old ones and the other lost to both.
- **The page without the skill** used the studio's name in dot-matrix type, four sizes above 16px, two border styles and no reachable button on a phone. Its prompt named the skill, as the others did, but no skill was installed.
- **The item Refine still misses** is accent use: agents draw a chart series in the brand colour, which C7 doesn't allow. The judges preferred the 1.0.0 pages that did this to the draft that passed all eleven checks, so the count is evidence, not a verdict.
- **Both reviews** also questioned the line "Choose a clinician and a time" on a page with no choice of clinician. The answer key lists the copy as sound, but the remark is true, so it is not counted as false.

### What changed because of the tests

| Result | Change |
| --- | --- |
| Both early drafts told agents to keep chart series grey. The pages gave the hourly chart the best space and pushed the trains below the fold | The clause is gone. C1 now says where a dashboard's working list and charts belong |
| A draft said the site shows its action bar from the first viewport. An agent then floated its only submit button over the form on desktop | The original line is back: the bar appears once the in-page action scrolls away |
| Two judges disliked cut-off text showing under a floating bar on a phone | COMPONENTS.md §5 runs the bar to the screen's edges over rows of text |

### Other tests

| Test | Result |
| --- | --- |
| Format | `agentskills validate` and `claude plugin validate . --strict` pass; budgets hold; every pointer resolves |
| Install | The `skills` CLI lists one skill and copies only its five files; the plugin installs into an empty home folder |
| Swap | With an invented ferry company's name and logo on the refined dashboard, a fresh agent took it for that company's own. Asked which design languages it recalled, it named GOV.UK, Adobe and IBM Carbon, all as weak likenesses, and not Nothing |
| Triggers | 10 of 10. The skill loaded for five prompts that name, review against or adapt the look, and stayed out of five others, including "Nothing shows up on this page", "The cart has nothing in it" and "Restyle this dashboard" |
| Fresh eyes | Given only `SKILL.md`, an agent named the right file for three of four tasks and hesitated over EXAMPLES.md. After its pointer was reworded: four of four |

### Limits

Two runs per version is a small sample, and pages from the same skill differ from run to run. The judges are the same model that made the pages, and saw only the opening state in screenshots. The final Refine runs used a text that differs from the released one only by the action-bar line and two phrases in C1 and C4.

## Coverage

Each coverage area and composition lens, with the pages that evidence it (at least two each).

| Area or lens | Evidence | Pages |
| --- | --- | --- |
| Design philosophy | E27, E55, E66, E17 | home, audio product, CMF, cart |
| Composition | E22, E27, E52, E65 | home, phone product, audio product |
| Typography | E01–E11 | home, collection, editorial, About, OS, 404 |
| Colour | E12–E18 | home, audio product, About, cart, CMF, support |
| Spacing and layout | E19–E26 | home, About, editorial |
| Imagery and art direction | E33–E37 | home, collections, phone and audio products, editorial, About |
| Components and interaction | E39–E52, E70 | home, products, collection, cart, 404, editorial |
| Motion | E39, E40, E53–E58 | home, About, audio product |
| Responsive behaviour | E19, E23, E24, E36, E44, E51, E62–E64 | home, collection, cart, audio product |
| Accessibility | E18, E46, E47, E57, E59 | home, About, cart, CMF product |
| Voice and naming | E60, E61 | home, collection, cart, 404 |
| Focal point | E23, E33, E34, E49 | home, audio product, 404 |
| Grid and edges | E19, E22, E24, E26 | home, About |
| Scale contrast | E02, E09, E25 | home, editorial, collection |
| Space and density | E21, E66, E09 | home, audio product, cart, editorial |
| Grouping | E28, E29, E31, E32 | collection, phone product, cart, footer |
| Sequence | E27, E65 | home, audio product |
| Signal | E14, E15, E40 | cart, audio product, About, home |
| Type roles | E02–E06 | home, collection, product pages, 404 |
| Framing | E33–E36 | home, collection, products, editorial |
| Recomposition | E36, E44, E51, E62–E64 | home, audio product, collection, cart |

## Decisions and trade-offs

| Pattern | Decision behind it (Inferred) | What it gives up |
| --- | --- | --- |
| Greyscale chrome, colour from product (E12, E17) | The product is the only saturated thing, so it is always the focal point. | Colour-coding and brand warmth in the interface itself. |
| Three fixed type voices (E02–E06) | A face that always does the same job becomes a cue the reader learns. | Expressive variety; long dot-matrix or mono text is hard to read, so their use stays short. |
| Edge-to-edge grid, 8px gutters (E19) | Imagery feels large and the layout technical, like a spec sheet. | Comfortable reading widths by default; spans must cap them (E09). |
| Tonal tiles, no borders or shadows (E28, E31) | Groups without adding outlines; the page stays flat. | Clear affordance: a tile reads as a container, not as a button. |
| Floating frosted chrome that hides on scroll (E29, E39) | Content gets the full viewport; chrome feels like a tool on top. | Persistent wayfinding; focus can land under a hidden bar if not handled. |
| One viewport per idea, 144px between sections (E21, E23) | Each section has a single focal point. | Density; long scroll to reach information. |
| Dense spec and cart areas (E45, E66) | Once the shopper is deciding, information beats atmosphere. | Visual consistency with the marketing sections. |

## Rule-to-evidence map

Each rule in `SKILL.md` and its strongest evidence. E71 and later come from the December re-check, which also gives the current value of every earlier row. Thresholds in the skill's *How* and *Check* lines, and values marked †, are design judgment.

| Skill rule | Evidence |
| --- | --- |
| Through-line and Core Idea | E12, E17, E02–E06, E28, E29, E55 |
| §1 Sensibility vs signature table | E01, E06, E10, E12, E14, E15, E37, E38, E60 |
| C1 One focal point per viewport | E23, E33, E34, E49, E27, E76; "the list people act on beside it and charts after" comes from a test, not the site (see [Tests](#tests)) |
| C2 Fluid 12-column grid, thin gutters | E19, E22, E24 |
| C3 Cap reading width with spans | E09, E22, E25 |
| C4 Group by tone, not by line | E28, E29, E31, E71 |
| C5 Steep, short type scale | E02, E03, E25; ≥ 2 in apps and docs: E48, E49 (the site's own task pages run 24–40px over 14–16px) |
| C6 One job per typeface | E02, E04, E05, E06 |
| C7 Spend the signal once per view | E14, E15, E17 |
| C8 Space by purpose | E21, E66 |
| C9 Annotate, don't decorate | E10, E11, E45 |
| C10 Float chrome, keep content clear | E39, E44, E46, E59, E79 |
| C11 Recompose for the thumb | E44, E51, E62, E63, E64, E36, E76 |
| C12 Isolate imagery | E33, E34, E35 |
| §3 Typography values and alternatives | E01–E08; font licences checked in google/fonts (`ofl/`) and vercel/geist-font |
| §4 Colour and surfaces | E12, E13, E14, E18, E28–E31, E71 |
| §5 Imagery and art direction | E33–E37 |
| §6 Components and copy | E39–E52, E60, E61, E70; full set in COMPONENTS.md |
| §7 Motion values | E39, E40, E41, E53–E58, E69, E73 |
| §8 Accessibility corrections | E18, E46, E47, E57, E59, E73, E79; dark focus ring: CALC (indigo #4338CA is 2.59:1 on #040404, green #0B6E4F 2.84:1 on #181818) |
| §9 Tokens | E03, E12, E19, E21, E29, E30, E53, E71 |
| Anti-patterns | E31, E14, E55, E57, E59, E06 |
| §1 dial for a new brand with no assets (Medium) | Design judgment added after dogfooding; no site evidence |
| C1 "a three-up row of equals may share focus" | E65 (three-up feature cards on the audio page) |
| C5 "≤ 3 sizes at 16px or more per viewport" | E02, E03; replaces an earlier "≤ 4 sizes per screen" that the site's own pages contradicted |
| C10 `scroll-padding` for chrome | Technique, not site evidence; the site's sticky buy bar has no equivalent (E44, E59) |
| C11 "drop the in-page duplicate" | E44 (on mobile the buy bar carries the only Buy button) |
| §4 status colours | Design judgment added after dogfooding; the site shows no error states beyond the 404 (E49) |
| §8 muted text on tiles | E18 plus CALC: #6F7070 on #EDEDED is 4.24:1 |

## Not adopted

| Item | Reason |
| --- | --- |
| Nothing's typefaces (NType 82, Ndot, Lettera Mono), the NOTHING wordmark, Glyph light patterns, product names and photography | Nothing's property or licensed to Nothing. The skill describes the role each plays and recommends OFL alternatives. |
| Yellow focus ring on light surfaces (E59) | 1.4–1.6:1 against light backgrounds, below the 3:1 minimum. The skill teaches a two-tone ring. |
| #858787 (greyscale-700) for small text on light (E18) | 3.28:1, below 4.5:1. The skill stops body grey at #595A5A (6.29:1) and caps muted text at #6F7070. |
| Cart panel without dialog semantics or focus management (E46) | Fails keyboard and screen-reader users. The skill specifies a modal dialog with focus moved in and returned. |
| Sub-24px steppers and 21px menu items (E47) | Below or at the edge of the 24×24px target minimum. The skill sets 44px controls on touch. |
| Pulsing indicator and promo ticker that ignore reduced motion (E57) | Both should stop under `reduce`. The skill gates every loop behind `prefers-reduced-motion: no-preference`. In December the ticker stops and the pulse still runs. |
| Films that autoplay without a pause control, some even under `reduce`; titles that exist only inside film (E73, E74) | Moving content needs a way to stop it, and words need to be text. COMPONENTS.md §10 asks for both. |
| Placeholder as the only label (E78) | The prompt disappears on typing. COMPONENTS.md §11 asks for a visible label. |
| Yellow on discounts and the promo bar (new pages, ten lenses) | Promotional layer; it spends the signal the skill saves for actions and states. |
| Underlines hidden until hover (E41) | Inline links would rely on colour or position alone. The skill keeps underlines on inline links and drops them only on standalone, clearly styled controls. |
| Smooth-scroll hijacking (E58) | Replaces native scrolling for no compositional gain; native scroll is faster and respects user settings. |
| Two mono faces at once (E07) | An inconsistency between component generations, not a decision. The skill uses one utility face. |
| Dot-grid overlay with `mix-blend-mode: difference` (E37) | Signature, not sensibility, and it lowers contrast where dots cross text. Offered only at the high dial, under text, never over it. |
| Blue link colour, dashed rules and outline pills from the Support Centre (E16) | Legacy template, inconsistent with the main system. |
| Black Friday and student-discount layers, region modal, consent manager, chat widget, video players, checkout | Promotional, regional or third-party; see "What was left out". |
| Framework, CSS utility library, smooth-scroll library | Implementation details visible in class names or code; not presented as Nothing's design. |

## Limitations

November's list, closed or restated on 29 December 2026:

| November limitation | Now |
| --- | --- |
| One session on one date, with a sale live | Two sessions a month apart. A lighter promotion was live in December. |
| UK store from a Greek IP | Same in December; other regions may still differ. |
| Downscaled screenshots | Closed: December captures are at full resolution, and measurements come from the DOM. |
| Reduced motion on three pages only | Closed: emulated on 15 pages (E57, E69, E73). |
| Nav hover not seen on screen | Closed: captured (E40). |
| Blank lazy-loaded images on Nothing OS and editorial | Closed: they loaded and were captured. |
| No screen-reader pass | Restated: ten pages were read through the accessibility tree (E79). No screen reader was run. |
| 404 and Support Centre not captured at 390 | Closed (E80). |

Still open:

- Captures come from one browser engine (Chromium); Safari and Firefox were not checked.
- The background of the About page's inner wrapper (E26) was not read again.
- Buy-bar height, tile crops and other values marked *Observed* are read from screenshots.
