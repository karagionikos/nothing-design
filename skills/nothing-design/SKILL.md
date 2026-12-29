---
name: nothing-design
description: Nothing's web design language (nothing.tech), distilled into portable rules for creating, refining and reviewing interfaces. Use when building or restyling a UI in a Nothing-inspired direction — a greyscale field, a display serif with small uppercase mono labels, a dot-matrix naming face, one signal colour, frosted floating chrome, product-as-object imagery; when reviewing a UI against that sensibility; when adapting it to another brand without cloning Nothing; or when a request names the look — "Nothing-style", "like nothing.tech", "Nothing OS aesthetic", "dot-matrix type", "monochrome with one yellow or red accent", "industrial minimal", "transparent tech".
---

# Nothing Design

## Initial Response

If the user runs this skill on its own, with no request, reply only with:

> I'm ready to help you design calm, exact, Nothing-inspired interfaces, my knowledge comes from a study of nothing.tech on desktop and mobile, translated into rules that work for any brand.

Otherwise, start on the request.

How Nothing builds its website, and how to carry that judgment into any product. It comes from a study of nothing.tech at 390 to 1920 px wide (November 2026, re-checked December 2026): screenshots, computed styles and CSS. It is an independent interpretation, not affiliated with Nothing, and ships none of its fonts, marks or images. Values given for the site were measured there. Thresholds (≥, ≤), *Elsewhere* lines, §8's fixes and values marked † are this skill's judgment.

The through-line: **quiet the interface into a greyscale field where every typeface has one job, so that one thing per view — a product, a headline, a single point of colour — carries all the signal.** Every rule below removes noise or decides what may be the signal.

## The Core Idea

The site reads like an instrument laid over photography. The page is a flat field, #F4F4F4 or #181818. A display serif says what matters, a grey sans carries reading, small uppercase mono labels name and operate things, a dot-matrix face names products. Colour arrives in the product photograph, or as one yellow button. Containers are a 3% tonal step or a frosted bar, so the one thing that breaks the system is impossible to miss.

The trade-off is warmth and density. The design gives up decoration, colour-coding and at-a-glance richness to buy focus. Use it where focus is the job.

## Workflow

Work in one of three modes. **Create** builds a new interface. **Refine** improves an existing one inside its own brand: audit first, change composition before decoration, keep the project's assets. **Review** changes no code: run steps 1, 2 and 5, skip 3, 4 and 6, and return findings ordered by severity, each with evidence and a fix; load [REVIEW.md](REVIEW.md) for the rubric and output format before you write a finding.

1. **Understand the task and the project:** goal, audience, constraints, mode, stack, existing tokens and components. *Done when* each is stated in one line.
2. **Select the principles** that apply and the ones you leave out (no dot-matrix face for a bank, say). *Done when* both lists exist with a reason per item.
3. **Set direction and composition:** three to five lines of direction including the dial level (§1), then for each key screen its focal point, grid, type scale and where the signal colour goes. *Done when* it is written down, before any code.
4. **Implement** in the project's stack, tokens first (§9). *Done when* it renders and the code you touched has no hard-coded design values outside the token layer.
5. **Evaluate:** screenshots at 390 and 1440, the Quality checklist, measured contrast, a keyboard pass, reduced motion, and every interactive state. If you can't render, read the code and state what went unverified. *Done when* every checklist item is marked pass or fail with evidence.
6. **Refine:** fix each failure, recapture, recheck. *Done when* every item passes or has a stated reason it can't.

## 1. Sensibility versus signature

Keep what transfers; map what is Nothing's own to the client's equivalent.

| Sensibility: transfers to any brand | Signature: Nothing's, map or drop it |
| --- | --- |
| Greyscale field, colour from content | Yellow #FFC700 and red #C8102E → the client's brand colour as the signal |
| One job per typeface | NType 82 display serif → the client's display face |
| Uppercase mono labels as annotation | Ndot dot-matrix → a client naming face, or nothing |
| Tonal grouping, frosted floating chrome | Dot-grid texture, "+" registration marks, pulsing red square |
| Edge-to-edge grid, 8px gutters | Parenthesised model numbers, the wordmark, Glyph lights |

Dial the flavour to the brief:

- **Low, for any brand with its own assets unless the brief names another dial:** sensibility only, in its fonts and colour. Nobody should think of Nothing.
- **Medium, for a new brand with no assets:** add one signature-like device in the brand's terms, such as parenthesised indices or one dark band.
- **High, only when the brief asks for a Nothing-like look:** dot-matrix labels, a dot-grid texture, fully dark product pages, with the licensed faces in §3.

Hold back on dense data, regulated flows or brands with colour-coding: there the sensibility does the work and the signature is noise. When you adapt the look to a brand, load [EXAMPLES.md](EXAMPLES.md) for four worked cases, low to high dial.

## 2. Composition rules

These hold for any interface. Run each *Check* on a screenshot or in code.

**C1. Give each viewport one focal point.** Competing heroes cancel out. *How:* make one element ≥ 2× the size of the next text, or isolate it with ≥ 96px of space or a full-bleed field; one secondary action at most. A three-up row of equals may share focus, with nothing else competing. *Check:* blur a screenshot 8px at 390 and 1440; exactly one shape reads first. *On nothing.tech:* each home section is about one viewport: a headline on a photo, or one product. *Elsewhere:* a dashboard opens on one KPI at 2–3× the size of the rest, not six equal cards, with the list people act on beside it and charts after.

**C2. Run a fluid 12-column grid with thin gutters.** A visible grid makes every alignment look intended. *How:* 12 columns from 768px, 6 below; 8px gutter and outer margin (16–24px† in dense apps); size blocks with column spans, not a max-width wrapper; break the grid only in galleries, with offset spans. *Check:* every block's left edge sits on a column line within 1px. *On nothing.tech:* no wrapper; the grid is 1905px wide at 1920. *Elsewhere:* a settings screen puts labels in columns 1–4 and controls in 5–12, on every row.

**C3. Cap reading width with spans.** Edge-to-edge grids invite lines too long to read. *How:* body ≤ 75 characters per line (576px at 16px); headers span the centre 6 of 12 columns. *Check:* the longest body line at 1920 is ≤ 75 characters. *On nothing.tech:* editorial body stays 576px at every desktop width. *Elsewhere:* help text wraps at its field's width, not the panel's.

**C4. Group by tone, not by line.** Borders and shadows outline every group; a tonal step groups quietly. *How:* containers 2–5% off the page tone (#EDEDED on #F4F4F4), 8px radius, no border, no shadow; rules only between rows of a list. *Check:* at most one border style and no elevation shadows (focus halos are fine), while any control's own edge still reaches 3:1. *On nothing.tech:* product tiles, the cart line item. *Elsewhere:* white dashboard panels on #F4F4F4, no shadows.

**C5. Keep the type scale steep and short.** Few, far-apart sizes make hierarchy obvious. *How:* display ÷ body ≥ 3 on marketing pages at 1440 (48/16), ≥ 2 in apps, docs and at 390 (32/16); at 16px and up, only display, one heading size and body; labels 11–14px. *Check:* per viewport, ≤ 3 distinct computed sizes ≥ 16px, ratios met. *On nothing.tech:* 48/16/12 on desktop, 32/16/12 on mobile. *Elsewhere:* a settings page at 32/16/12, with nothing at 18, 20 or 22.

**C6. Give each typeface one job.** A face that always means one thing becomes a cue. *How:* display face for headlines, sans for reading, mono for labels and controls, an optional naming face on ≤ 1 element per view. *Check:* map font-family to role; any family in two roles fails. *On nothing.tech:* serif headlines, sans body, mono buttons, dot-matrix product names. *Elsewhere:* a bank uses its serif for page titles, a sans for rows, tabular mono for amounts.

**C7. Spend the signal colour once per view.** Colour only signals if it is rare. *How:* the accent marks the primary action, the current state or a live status, never decoration, and covers ≤ 5% of the viewport. *Check:* per viewport screenshot, accent elements (logo excepted) = one primary action plus state markers. *On nothing.tech:* yellow fills the checkout button and marks the selected tab. *Elsewhere:* a bank's blue lands on "Send money" and the current nav item; balances stay ink.

**C8. Space by purpose, in big steps.** Distance is the cheapest grouping signal. *How:* in-group gaps 8–16px, between groups 40–64px, between sections 96px (mobile) / 144px (desktop) on marketing pages or 32–48px† in apps. *Check:* section gap ÷ largest in-group gap ≥ 6 on marketing pages, ≥ 3 in apps. *On nothing.tech:* 40/64/96px row gaps, 144px between home sections. *Elsewhere:* settings groups 48px apart, rows 8px apart, no dividers.

**C9. Annotate; don't decorate.** Facts read as precise; ornament reads as styled. *How:* 11–12px uppercase mono for metadata, indices, units and states, set on an alignment edge beside what they describe. *Check:* every label names adjacent data; delete any that doesn't. *On nothing.tech:* "( 1 )" section indices; a place-and-date label left of its headline. *Elsewhere:* "LAST 30 DAYS · GBP" above a chart; "REF 48-213" beside a payment.

**C10. Float chrome over content and keep it out of the way.** Navigation is a tool, not a frame. *How:* a frosted bar inset 8px from the edges, ≤ 56px tall, that hides on scroll down and returns on scroll up or when anything inside it takes focus; action bars stick to the bottom. Set `scroll-padding-top` and `-bottom` to the chrome's heights so focused elements scroll clear. *Check:* at 390 chrome covers ≤ 15%† of the viewport height; a Tab pass never lands under it. *On nothing.tech:* a 50px nav over the centre 6 columns; a 56px buy bar. *Elsewhere:* a table's bulk-action bar floats at the bottom while rows are selected.

**C11. Recompose for the thumb; don't just stack.** A phone is a different instrument. *How:* move the primary action into a full-width bottom bar, with its key value in the label when it has one, and drop the in-page duplicate; turn side-by-side lists into horizontal snap rows; crop imagery to one subject; left-align titles that were centred. *Check:* at 390 the primary action sits in the bottom third without scrolling, and nothing scrolls sideways except intended snap rows. *On nothing.tech:* the cart's price moves into "£79 · Checkout"; categories become a snap row. *Elsewhere:* a transfer form ends in a sticky "Send £120" button.

**C12. Isolate imagery: a flat field or full bleed, nothing in between.** A half-framed photo competes with the layout. *How:* cutouts centred on a flat tone; scenes full-bleed, with a black scrim wherever text overlays them: 60% → 0 over the bottom 50%, or 75% → 0 over 75% on mobile. *Check:* text on imagery measures ≥ 4.5:1 at its worst pixel. *On nothing.tech:* product tiles; the hero headline bottom-left on a scrim. *Elsewhere:* an empty state shows one illustration on the page tone, without a card.

## 3. Typography: three voices and a name

- **Display: a characterful face, large and tight.** 48px from 768px, 32px below; line-height 1; weight 400; sentence case; `text-wrap: balance`. Above 1440px add space, not size.
- **Body: a neutral sans, grey, never uppercase.** 16px/1.3, or 14px/1.4 for dense specs; #595A5A on light, #D8D9D9 on dark.
- **Utility: mono, uppercase, small.** 12px for buttons and links, 13–14px for nav, 11px for dense labels; line-height 1.25; letter-spacing 0 at every size.
- **Name: an optional dot-matrix or pixel face for names only.** Category titles 40px, product names 16–20px, a 404 numeral. Never sentences, never buttons.
- **Use licensed faces only.** Geist for body and Geist Mono for utility, both OFL; Instrument Serif or Young Serif for display, OFL; Doto for dot-matrix, OFL. In client work, use the client's fonts in these roles; for a role it lacks, use its family's mono or an OFL face.

## 4. Colour and surfaces

- **Build the chrome from one greyscale ramp** (the §9 tokens); dark pages use #181818 with #2E2E2E panels and black bands.
- **Let content carry colour.** Saturation lives in photography; even the colourful sub-brand pages keep greyscale chrome.
- **Check the signal before using it as text, border or ring.** Yellow is 13.1:1 on black but 1.4:1 on #F4F4F4: on light surfaces it works only as a fill under black text.
- **Status colours are state, not decoration:** error and success may appear beside the signal, always with text or an icon.
- **Choose dark per page, not per section.** Flagship product pages are fully dark; on a light page, one dark band sets pace.
- **Float chrome on frost:** white at 80% with `backdrop-filter: blur(45px)`, radius 4px; on dark, #3C3C3C at 60%.

## 5. Imagery and art direction

- **Re-art-direct per breakpoint with `<picture>`:** the home hero is a separate crop at 1440, 768 and 390.
- **Let editorial images break the grid on purpose** (staggered, overlapping, bleeding off one edge) while body text stays on it.

## 6. Components and interface copy

- **Buttons:** one filled button per view (12px mono uppercase, radius 4px, ≥ 44px tall on touch); the rest are underlined mono links.
- **Empty and error states:** one plain sentence, one action, then ways out: "Your cart is empty" + "Continue shopping".
- **Copy:** sentence-case headlines, short, fragments allowed; labels of one or two words that name what things are.

Load [COMPONENTS.md](COMPONENTS.md) before building or reviewing the nav, buttons, a sticky buy or add-to-cart bar, a cart panel or drawer, dialogs, tabs, accordions, tiles, menus or forms: it holds every state and motion value.

## 7. Motion: functional, short, removable

Motion answers the user. Content never animates on load or as it scrolls into view; only floating chrome reacts to scroll.

- **Colour and opacity changes: 150–300ms, `cubic-bezier(.4,0,.2,1)`:** hovered nav siblings fade to 60%, buttons darken to 80%.
- **Spatial moves: 200–500ms.** The nav slides away in about 480ms; image hover zoom is `scale(1.02)` over 500ms, only on hover-capable screens ≥1024px.
- **Gate hover effects behind `(hover: hover)`** so touch screens don't get stuck states.
- **Under `prefers-reduced-motion: reduce`, remove decorative motion and stop every loop.** The site leaves a pulse running; stop it too.

```css
@media (hover: hover) and (min-width: 1024px) and (prefers-reduced-motion: no-preference) {
  .tile img { transition: transform 500ms var(--ease); }
  .tile:hover img { transform: scale(1.02); }
}
```

## 8. Accessibility outranks fidelity

- **Focus: a two-tone ring that clears 3:1 on any surface.** The site's yellow ring fails on white. Use `outline: 2px solid var(--ink)` with a `box-shadow: 0 0 0 4px var(--paper)` halo; on dark it inverts. Use the signal alone only where it clears 3:1: yellow on dark does, a dark brand colour won't.
- **Muted text: #6F7070 only on #F4F4F4 (4.52:1); on #EDEDED tiles use #595A5A.** The site's #858787 at 14px fails.
- **Panels that block the page are dialogs:** `role="dialog"`, `aria-modal="true"`, focus moved in on open and returned on close, Escape closes.
- **Targets: at least 24×24 CSS px everywhere and 44×44 on touch**.
- **Keep inline links underlined;** drop underlines only on standalone, clearly styled controls.
- Hold WCAG 2.2 AA: 4.5:1 text; 3:1 large text, UI components and focus; full keyboard operation.

## 9. Implementation in the host project

Use the project's stack and conventions. Define tokens once as CSS custom properties, then map them to whatever the project uses (Tailwind, CSS-in-JS, a token file). Reuse existing components; add a dependency only when CSS can't do the job. Core tokens:

```css
:root {
  --paper: #f4f4f4; --tile: #ededed; --rule: #d8d9d9; --muted: #6f7070;
  --text: #595a5a;  --ink: #040404;  --signal: #ffc700; /* Nothing's yellow: use the brand's colour */
  --font-display: "Instrument Serif", serif; --font-body: "Geist", sans-serif;
  --font-mono: "Geist Mono", monospace;
  --text-display: 3rem; --text-body: 1rem; --text-label: 0.75rem;
  --gutter: 8px; --radius-tile: 8px; --radius-control: 4px;
  --space-group: 40px; --space-section: 144px; --ease: cubic-bezier(.4,0,.2,1);
}
@media (max-width: 767px) { :root { --text-display: 2rem; --space-section: 96px; } }
```

For the full set (dark theme, frost, the type scale, breakpoints, motion) with each value marked measured or suggested, and the Tailwind v3/v4 and CSS-in-JS mappings, load [TOKENS.md](TOKENS.md) when you set up or extend the token layer.

## Anti-patterns

- Copying signatures into client work (dot-matrix headlines, a yellow-and-red palette, "Name (1)" product names, the dot grid), or using Nothing's fonts, wordmark or imagery at all.
- Long text in mono or dot-matrix faces; uppercase body copy.
- Colour as decoration: accent-coloured headings, icons, borders or section backgrounds.
- Cards with borders and shadows, or several divider styles on one screen.
- Load and scroll-reveal animations, parallax, or loops that ignore reduced motion.
- Stacking the desktop layout on mobile instead of recomposing it.

## Quality checklist

Mark each pass or fail with evidence (a screenshot, a measured value, a line of code).

- [ ] One focal point per viewport at 390 and 1440 (C1).
- [ ] Every block on a column line; body ≤ 75 characters per line (C2, C3).
- [ ] No elevation shadows; at most one border style; groups made by tone and space (C4, C8).
- [ ] Per viewport ≤ 3 sizes at 16px or more; display ÷ body ≥ 3 on desktop marketing pages, ≥ 2 elsewhere (C5).
- [ ] Each typeface has one role; no long mono or dot-matrix text (C6).
- [ ] Signal colour only on the primary action, current state or live status (C7).
- [ ] Mobile recomposed: primary action in the bottom third, no stray horizontal scroll (C11).
- [ ] Text contrast ≥ 4.5:1 (3:1 large); controls and focus ≥ 3:1, measured.
- [ ] Full keyboard pass: visible focus on every control, logical order, nothing hidden under chrome, dialogs trap and return focus.
- [ ] Targets ≥ 24×24px, ≥ 44×44px on touch.
- [ ] Reduced motion: no loops, no zoom, no decorative slides; functional moves fade or are instant.
- [ ] Hover, focus, active, disabled, loading, empty and error states exist and work.
- [ ] No hard-coded design values outside the token layer; no Nothing fonts or assets.

## Quick Reference

| Need | Technique | Concrete value |
| --- | --- | --- |
| Grid and rhythm | Fluid, big steps | 12 cols ≥768px, 6 below; 8px gutters; sections 144px (96px mobile) |
| Display type | Characterful, tight | 48px / 32px mobile, line-height 1, tracking 0 |
| Body type | Neutral sans, grey | 16px/1.3, `#595A5A` |
| Labels and buttons | Mono, uppercase | 11–14px, line-height 1.25, tracking 0 |
| Grouping | Tonal step | `#EDEDED` on `#F4F4F4`, radius 8px, no shadow |
| Floating chrome | Frost | white 80% + `blur(45px)`, radius 4px, inset 8px |
| Signal | One per view | action, state or live status only |
| Text on photos | Bottom gradient | black 60% → 0 over 50% (mobile: 75% over 75%) |
| Motion | Short ease, hover screens only | 150–300ms, `cubic-bezier(.4,0,.2,1)`; off under reduced motion |
| Focus | Two-tone ring | 2px ink outline + 4px paper halo |
| Mobile primary action | Bottom bar | full width, key value in the label, ≥44px tall |
