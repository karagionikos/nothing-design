# Worked examples

Four adaptations at different dial levels, each following the workflow in SKILL.md. All brands and products are invented. Values marked † are suggestions; the rest come from the site's measured system. Use these as patterns for the decisions, not as layouts to copy.

## Contents

1. Bank dashboard, Refine, low dial
2. SaaS settings screen, Create, low dial
3. Audio product launch page, Create, high dial
4. Developer documentation, Create, medium dial
5. What changes with the dial

## 1. Bank dashboard, Refine, low dial

**Brief.** Northfold Bank's account dashboard: balance, recent transactions, a spending chart, quick actions. Brand: forest green #0B6E4F, a humanist sans (the client's), a serif wordmark. Stack: React with Tailwind v3.

**Audit first.** Eight equal cards with borders and shadows; green on headings, icons, chart bars and buttons; five font sizes between 14 and 20px; actions in a toolbar at the top on mobile.

**Principles kept:** C1 one focal point (the balance), C4 tonal grouping, C5 short scale, C7 one signal, C8 spacing, C9 annotation labels, C11 thumb recomposition. **Left out:** dark bands (a dashboard is used for minutes, not scrolled), full-bleed imagery (none exists), the naming face (the bank has no equivalent and doesn't need one), sideways-scrolling labels.

**Map the signatures.** Display serif → the bank's own serif from its wordmark, used for the balance and page title only. Signal yellow → forest green, used only on "Send money" and the current nav item. Mono labels → a monospaced face with tabular figures for amounts, dates and references (Geist Mono, OFL).

**Composition.**

- Focal point: the balance at 48px (32px on mobile) in the serif, top left of the content area, with a 12px mono label above it: `AVAILABLE · GBP`.
- Grid: 12 columns, 8px gutters; balance and quick actions in columns 1–4, transactions beside them in 5–12; the chart spans 1–12 below.
- Type: 48 / 16 / 12, three sizes. Transaction rows in the sans at 16px; amounts in mono with `tabular-nums`, right-aligned.
- Grouping: white panels on #F4F4F4, no borders or shadows; a 1px rule only between transaction rows; 40px between panels, 8px between rows.
- Signal: green fills one button. Positive and negative amounts use ink and a minus sign, not green and red.
- Mobile: quick actions become a sticky bottom bar with "Send money" full width; the chart becomes a horizontal snap row of month cards.

**Tokens.**

```css
:root {
  --signal: #0b6e4f;           /* client brand: white text on it 6.25:1; 5.69:1 on #f4f4f4 */
  --font-display: "Northfold Serif", Georgia, serif;
  --font-body: "Northfold Sans", system-ui, sans-serif;
  --font-mono: "Geist Mono", ui-monospace, monospace;
  --space-section: 48px;       /* † app value, not the marketing 144px */
}
```

**Swap test.** Replace the logo with another bank's: it reads as a calm banking dashboard, not as Nothing. No dot-matrix, yellow or red, no parenthesised names.

## 2. SaaS settings screen, Create, low dial

**Brief.** Account settings for a project-management tool: profile, notifications, billing, danger zone. Brand: indigo #4338CA, Inter. Stack: Vue with plain CSS modules.

**Principles kept:** C2 grid with a label column, C4, C5, C6, C8, C9. **Left out:** floating chrome (an app sidebar already exists), imagery rules, dark bands.

**Composition.**

- Focal point: the page title at 32px, the only text above 16px.
- Grid: on ≥1024px every row puts its label and help text in columns 1–4 and the control in 5–10; columns 11–12 stay empty so lines stay short (C3).
- Labels: section headings as 12px mono uppercase above each group (`NOTIFICATIONS`); help text in 14px grey under the label.
- Grouping: 48px† between sections, 16px between rows, no cards at all: the tone of the page and the spacing do the grouping.
- Signal: indigo only on "Save changes", which appears in a bottom action bar once a field changes. The destructive action is an ink-outlined button with a confirmation dialog, not a red block.
- States: every field has focus (two-tone ring), error (message under the field with `aria-describedby`), disabled, and saving (`aria-busy` on the bar's button).
- Mobile: the label column stacks above each control; the action bar becomes full width at the bottom.

**Swap test.** Reads as a quiet, well-spaced settings page. The only Nothing trace is the mono section labels, which any brand can carry.

## 3. Audio product launch page, Create, high dial

**Brief.** A launch page for "Fold", a pocket speaker by the invented brand Halcyon Audio, asked for "in the spirit of nothing.tech". Halcyon has no typeface or colour system yet.

**Principles kept:** all twelve composition rules, dark product page (§4), the naming face, annotation indices. **Left out:** Nothing's fonts and wordmark, yellow plus red together, the dot-grid overlay at full strength.

**Map the signatures.** Display → Instrument Serif (OFL). Naming face → Doto (OFL) for the product name only. Signal → one colour chosen for Halcyon, a warm orange #FF5B1F†, used for the "Pre-order" button and the live "In stock" dot. Indices → "( 01 )" in the mono face, not the dot face, to keep the dot face rare.

**Sequence** (a dark page: #181818 and black bands alternate, as on the site's product pages):

1. Hero, full viewport: the speaker centred on black, the product name in Doto at 20px above a one-line serif claim at 48px, "Pre-order" as the one signal button.
2. Three-up feature tiles, #2E2E2E on #181818: 24px serif titles, 14px grey body.
3. Full-bleed scene with the headline bottom-left over the 60% → 0 scrim.
4. Colourways side by side on a black band, labels in mono.
5. Specs: an accordion of mono labels, two-column key–value rows.
6. Sticky buy bar from the moment the hero button scrolls away; on mobile, a full-width "£129 · Pre-order" button.

**Checks that matter here:** the orange button must clear 3:1 against its surface (#FF5B1F† is 6.77:1 on black, 5.72:1 on #181818) and its text 4.5:1 (#040404 on it, 6.61:1); the claim stays the focal point, at more than twice the size of the name.

## 4. Developer documentation, Create, medium dial

**Brief.** Docs for an API product. Brand: new, with nothing decided but a lime, #B6F23D. Long reading, code samples, a sidebar.

**Principles kept:** C3 measure (critical for docs), C5, C6, C9, C10. **Medium-dial device:** parenthesised section indices in mono, "( 2.3 )", beside each heading in the left margin.

**Composition.**

- Grid: sidebar in columns 1–3, article in 4–9 capped at 36rem, an on-page table of contents in 10–12.
- Type: 32px serif title, 16px/1.5† body (docs need more leading than the site's 1.3), 14px mono for code and labels.
- Signal: lime only as the current item in the sidebar and table of contents, as a fill under ink text (15.38:1) with a 2px ink underline, because lime on white is 1.33:1 and can't show a state by itself.
- Chrome: the top bar hides on scroll down and returns on focus; the sidebar is sticky, not floating.
- Code blocks: `--tile` background, no border, 8px radius, a mono label above each (`REQUEST · CURL`).

## 5. What changes with the dial

| Decision | Low | Medium | High |
| --- | --- | --- | --- |
| Typefaces | Client's, in the three roles | Client's, or licensed ones where it has none | Licensed display serif, mono, dot-matrix for names |
| Signal | Client brand colour, one per view | Same | One chosen colour; never yellow and red together |
| Dark | None, or a dark mode toggle | One dark band | Dark product pages |
| Texture | None | None | Optional faint dot grid behind imagery, never behind text |
| Indices and labels | Mono labels | Parenthesised indices | Indices in the mono or naming face |
| Swap test | Must read as the client | Must read as the client | May evoke the genre, must not read as Nothing |
