# Components

Patterns from nothing.tech with every state and its motion. Each value or pattern is **M** (from nothing.tech, November 2026, re-checked December 2026: a measured value or an observed pattern) or **S** (suggested, often where the site falls short of WCAG 2.2 AA). Token names refer to the core set in SKILL.md §9. Build these in the project's own component library; this is the spec, not a dependency.

## Contents

1. Floating nav and mobile menu
2. Buttons and links
3. Option pickers
4. Tiles
5. Sticky action bar
6. Panels and dialogs
7. Tabs
8. Accordion
9. Labels, indices and the live dot
10. Media with text
11. Form fields
12. Empty, loading and error states

Every interactive component has: default, hover (only under `(hover: hover)`), focus-visible, active, disabled, and where relevant selected, loading and error. All motion below stops or becomes instant under `prefers-reduced-motion: reduce`.

## 1. Floating nav and mobile menu

- **Bar:** frosted white 80% + `blur(45px)`, radius 4px, padding 16px, inset 8px from the top and sides; brand left, 13px mono uppercase links (14px from 1400), 32px icon buttons right (M). Width: full on mobile, 8 of 12 columns at 768, 6 columns from 1024, capped at 45rem from 1280 (M).
- **Scroll:** slides up by its own height on scroll down and returns on scroll up; `transform` 480ms `cubic-bezier(.4,0,.2,1)` (M). It must also return whenever focus enters it (S; the site doesn't).
- **Hover:** the hovered link stays at full opacity, siblings drop to 60%, 150ms (M).
- **Focus-visible:** two-tone ring (S; the site's yellow ring is 1.56:1 on the white bar).
- **Current page:** `aria-current="page"` plus a 1px underline (S).
- **Mobile menu (below 1280px):** a frosted panel directly under the bar; items in the naming face at 30px uppercase with a chevron for submenus (M); the button toggles `aria-expanded` and `aria-controls` (M, S). Give each item ≥ 44px height (S; the site's are 21px).

```css
.nav { position: fixed; inset: 8px 8px auto; transition: transform var(--dur-chrome) var(--ease); }
.nav[data-hidden]:not(:focus-within) { transform: translateY(calc(-100% - 8px)); }
@media (hover: hover) { .nav-links:has(a:hover) a:not(:hover) { opacity: .6; } }
.nav-links a { transition: opacity 150ms var(--ease); }
```

## 2. Buttons and links

| Variant | Default | Hover | Active | Disabled |
| --- | --- | --- | --- | --- |
| Primary | ink fill, paper text, 12px mono uppercase, radius 4px (M) | fill at 80% opacity, 200ms (M) | `scale(.98)`, 100ms (S) | `--tile` fill, `--muted` text, `cursor: default` (S) |
| Signal (one per view) | `--signal` fill, text chosen by contrast (M: black on yellow) | fill darkened 8% (S) | `scale(.98)` (S) | same as primary disabled (S) |
| Inverse on imagery | white fill, ink text, trailing chevron (M) | 80% (S) | `scale(.98)` (S) | hidden rather than disabled (S) |
| Link | 12px mono uppercase, underlined, trailing chevron (M) | underline colour to `currentColor`, 300ms (M) | none | `--muted`, no underline (S) |

- **Size:** the site's buttons are 39px (inline) and 48px (buy card) tall (M). Use 44px minimum on touch, 36px minimum in dense desktop apps (S).
- **Loading:** keep the width, replace the label with three 4px dots that step in opacity, `aria-busy="true"`, and keep the button focusable (S).
- **Underlines:** keep them on inline links. The site hides small-link underlines until hover on hover devices (M); do that only for standalone links that are already marked by mono caps and a chevron (S).

```css
.btn { min-height: 44px; padding: 0 16px; border-radius: var(--radius-control);
  font: 400 var(--text-label)/1.25 var(--font-mono); text-transform: uppercase;
  background: var(--ink); color: var(--paper);
  transition: background-color 200ms var(--ease), transform 100ms var(--ease); }
@media (hover: hover) { .btn:hover { background: color-mix(in srgb, var(--ink) 80%, transparent); } }
.btn:active { transform: scale(.98); }
```

## 3. Option pickers

- Two per row, 48px tall, frosted grey at 5%, radius 6px, 11–12px mono uppercase label centred, chevron when it opens a list (M).
- **Selected:** a 2px `--ink` inset ring, or `--signal` where it clears 3:1 (S; the site shows the choice only in the label).
- Swatches: 16–20px circles inside a ≥ 24px hit area; selected gets a 2px ring with a 2px gap (S).
- Use native `<select>` or a listbox with `aria-activedescendant`; radio groups for ≤ 5 options (S).

## 4. Tiles

- `--tile` on `--paper`, radius 8px, no border or shadow (M). Content centred: image, name in the naming face (16–20px), price, swatches (M).
- **Whole tile is the link:** a stretched `::after` on the title link, so the accessible name is just the title (M).
- **Hover (≥1024px, hover screens):** image `scale(1.02)`, 500ms (M). **Focus-visible:** the ring sits on the `::after`, following the 8px radius (M).
- **Loading:** the tile at final size with a blurred low-resolution image (the site uses blurred placeholders) (M); no shimmer (S).

```css
.tile { position: relative; background: var(--tile); border-radius: var(--radius-tile); }
.tile a::after { content: ""; position: absolute; inset: 0; border-radius: inherit; }
.tile a:focus-visible { outline: none; }
.tile a:focus-visible::after { outline: 2px solid var(--focus-color, var(--ink)); outline-offset: 4px; }
```

## 5. Sticky action bar

- **Desktop:** pinned to the bottom, 56px, spans the content width: name in the naming face left; section tabs; price; a selector; the primary button right (M).
- **Mobile:** a card pinned 8px from the bottom: name and status on the first row, then a full-width button that carries the key value ("£249 · Buy"), then secondary links (M). Over rows of text, run it to the screen's edges instead, so no cut-off line shows below it (S).
- Reserve its height at the end of the page (`padding-bottom`) and set `scroll-padding-bottom` to it, so it never covers the footer or a focused control (S).
- On mobile it replaces the in-page primary button; hide the duplicate below 768px so one signal shows per view (S).
- Appear with a 200ms fade and 8px rise once the in-page primary action scrolls out of view (S); instant under reduced motion.

## 6. Panels and dialogs

- **Cart-style panel:** opens under the nav at the nav's width, frosted white 80%, radius 4px, over a scrim of `#3C3C3C` at 54% (M). Content: a "Cart (1)" label and close button, line items as tiles, a summary column with the signal-filled checkout button and a "Continue shopping" link (M).
- **Semantics (S; the site lacks them):** `<dialog>` opened with `showModal()`, or `role="dialog" aria-modal="true" aria-labelledby`; move focus to the panel's heading or first control; trap Tab; Escape and the scrim close it; return focus to the trigger.
- **Motion (S):** panel fades in and drops 8px over 200ms `var(--ease)`; scrim fades over 200ms; closing runs 150ms. Under reduced motion, fade only.
- **Error dialog (404):** a white card with a serif heading, one sentence, a full-width primary button and a close icon (M).

## 7. Tabs

- Labels in 14–16px uppercase; the selected tab in `--signal` where it clears 4.5:1 (M: yellow on dark, `aria-selected="true"`), else in `--ink` with a 2px underline (S).
- `role="tablist"`, arrow keys move between tabs, Tab moves into the panel (S).
- Colour change 150ms (M: `transition-colors`). No sliding indicator (S, keeps it quiet).

## 8. Accordion

- Rows with a 14–16px mono uppercase label left and a chevron right (M), separated by 1px `--rule` (S).
- `<button aria-expanded>` inside a heading; panel `hidden` when closed (S). Chevron rotates 180°, 200ms (S).
- Open content uses body text at 14px/1.4 (M), in a two-column key–value grid for specs (S).
- Animate height with `interpolate-size: allow-keywords` where supported, otherwise open instantly (S).

## 9. Labels, indices and the live dot

- **Annotation label:** 11–12px mono uppercase, `--muted` or `--text`, line-height 1.25, tracking 0 (M), placed on an alignment edge next to its subject.
- **Index:** "( 1 )" with spaces inside the parentheses, in the naming face at 16px (M). In client work, use the mono face (S).
- **Place and date:** naming face at 20px uppercase, starting left of the headline it belongs to (M).
- **Live dot:** one 8–12px circle or 16–24px square in the signal or status colour; pulse opacity 1 → 0.5 over 2s only under `prefers-reduced-motion: no-preference` (M for the pulse, S for the gate). Pair it with text ("Live"); colour alone is not a label.

## 10. Media with text

- Full-bleed image or video; headline 48px (32px mobile) bottom-left on the grid's first column, an annotation label above, one inverse button below (M).
- Scrim, bottom to top: black 60% → 0 over 50% of the height on desktop, 75% → 0 over 75% on mobile (M). Measure the headline against the lightest pixel behind it: ≥ 4.5:1 (S).
- Video: no autoplay with sound, a visible pause control, a poster frame, and no autoplay under reduced motion (S).
- Art-direct with `<picture>` sources per breakpoint, each a separate file and crop: 1440, 768 and 390 (M).

## 11. Form fields

- Field: 48px tall, `--tile` fill (or white 8% on dark), radius 4px, no border at rest; label above in 12px mono uppercase (S, following the site's 48px controls and label style).
- Placeholder in `--muted` is not a label (S).
- **Focus:** two-tone ring. **Error:** a 1px border and message text in a red that reaches 4.5:1 on the surface, plus an icon or the word "Error"; `aria-invalid` and `aria-describedby` (S).
- Checkbox and radio: 20px box in a 24px hit area; checked fill `--ink` (S).
- Validate on blur and on submit, not on every keystroke (S).

## 12. Empty, loading and error states

- **Empty:** one serif sentence at 24px, one primary button, then a row of mono links as ways out (M: empty cart).
- **Loading:** reserve final sizes; blurred low-resolution images (M); for data, a 1px progress line or "Loading…" in a mono label rather than skeleton shimmer (S). Announce with `aria-live="polite"`.
- **Error:** say what happened and what to do in one sentence, offer one action (M: 404 "Back to home"). Keep the user's input.
- **Not found:** the naming face for the code ("404") at 40px above the error card (M).
