# Tokens

The token layer beyond the core set in SKILL.md §9. Every value is marked **M** (measured on nothing.tech, November 2026, re-checked December 2026) or **S** (suggested: derived, or needed for accessibility). Define these once as CSS custom properties, then map them to the project's system.

## Contents

1. Layering
2. Greyscale ramp and dark theme
3. Signal colours and client mapping
4. Type scale and font stacks
5. Grid, breakpoints and spacing
6. Radii and surfaces
7. Motion
8. Focus and accessibility
9. Mapping to Tailwind and CSS-in-JS

## 1. Layering

Three layers, each referencing only the one below it:

- **Primitives**: raw values (`--grey-100`). Never used in components.
- **Semantic**: roles (`--paper`, `--ink`, `--signal`). Components use these. The core set in SKILL.md is this layer.
- **Component**: only when a component needs a value no role covers (`--buybar-height`).

In client work, replace the primitives and keep the semantic names; components then restyle without edits.

## 2. Greyscale ramp and dark theme

```css
:root {
  /* Primitives: the site's full ramp. M */
  --grey-100: #f4f4f4;  --grey-150: #ededed;  --grey-200: #d8d9d9;
  --grey-300: #cbcccc;  --grey-400: #bec0c0;  --grey-500: #b1b3b3;
  --grey-600: #9b9d9d;  --grey-700: #858787;  --grey-800: #6f7070;
  --grey-900: #595a5a;  --grey-1000: #3c3c3c; --grey-black: #040404;
  --grey-dm: #181818;   --white: #ffffff;

  /* Semantic additions beyond the core set */
  --surface-raised: var(--white);      /* S: dialogs and the 404 card */
  --text-on-signal: var(--grey-black); /* M: black on the yellow checkout */
  --scrim: rgb(60 60 60 / 0.54);       /* M: cart scrim */
  --media-scrim: linear-gradient(to top, rgb(4 4 4 / 0.6), transparent 50%); /* M; mobile: 0.75, 75% */
}

/* Dark pages: a page-level class, not a per-section toggle. M */
.theme-dark {
  --paper: var(--grey-dm);   /* full-width bands inside the page are #000 */
  --tile: #2e2e2e;           /* the site's two panel tints both land here */
  --rule: var(--grey-1000);
  --text: var(--grey-200);   /* 12.55:1 on paper */
  --muted: var(--grey-600);  /* 6.51:1 on paper, 4.98:1 on tile */
  --ink: var(--white);
  --surface-raised: var(--tile);
  --focus-color: var(--ink); --focus-halo: var(--paper); /* S: redeclare, or a dark band keeps the light ring */
  --scrim: rgb(4 4 4 / 0.5);
}
```

Contrast of the ramp on `--grey-100` (computed): 900 is 6.29:1, 800 is 4.52:1, 700 is 3.28:1, 600 is 2.48:1. On `--grey-150` tiles, 800 drops to 4.24:1, so small text on tiles uses 900 (S). Text stops at 800 on the page tone; 700 and lighter are for disabled states, rules and placeholders only (S).

A dark band inside a light page sets `.theme-dark` on that section only; keep it to one per page (M: the home page has one dark card, the newsletter).

## 3. Signal colours and client mapping

```css
:root {
  --yellow: #ffc700;  /* M: primary commerce action, selected state, focus on dark */
  --red: #c8102e;     /* M: one live or recording marker (#c6102e on About) */
  --blue: #002f6c;    /* M: legacy support links only, not adopted */
}
```

| Signal job | On the site | Client mapping |
| --- | --- | --- |
| Primary action fill | yellow, black text (13.1:1) | brand colour; pick white or black text by measured contrast |
| Selected state | yellow text or border on dark | brand colour if ≥ 4.5:1 as text or 3:1 as a border, else ink with a 2px underline (S) |
| Live status | pulsing red square, 16–24px | one status colour, used for live or recording only |
| Focus ring | yellow 2px | see §8; brand colour only where it clears 3:1 on that surface |

If the client colour fails 3:1 on the page tone, use it as a fill under text of passing contrast, never as text, border or ring (S).

## 4. Type scale and font stacks

```css
:root {
  /* Display (M): 40 / 48 / 60px at line-height 1; 32px on mobile */
  --text-display-sm: 2rem;   --text-display-lg: 2.5rem;
  --text-display-xl: 3.75rem;
  /* Headings (M) */
  --text-heading-md: 1.25rem; --lh-heading-md: 1.2;
  --text-heading-lg: 1.5rem;  --lh-heading-lg: 1.1;
  /* Body (M) */
  --text-body-sm: 0.875rem;  --lh-body-sm: 1.4;
  --lh-body: 1.3;            --text-lead: 2rem; /* editorial lead paragraph */
  /* Utility, mono (M) */
  --text-label-xs: 0.6875rem; --text-label-md: 0.875rem; --lh-label: 1.25;
  /* Naming face (M) */
  --text-name-sm: 1rem; --text-name-md: 1.25rem; --text-name-xl: 2.5rem;
  --tracking: 0; /* M: letter-spacing is normal at every size */

  --font-name: "Doto", "Geist Mono", monospace; /* S: dot-matrix role */
  --measure: 36rem; /* M: 576px editorial body column */
}
```

Licensed alternatives, checked November 2026 (S):

| Role | On the site | Use instead | Licence |
| --- | --- | --- | --- |
| Display | NType 82 (proprietary) | Instrument Serif, Young Serif, or the client's display face | SIL OFL 1.1 |
| Body | Geist | Geist | SIL OFL 1.1 (Vercel) |
| Utility | Geist Mono, Lettera Mono | Geist Mono, or JetBrains Mono, IBM Plex Mono | SIL OFL 1.1 |
| Naming | Ndot (proprietary) | Doto, DotGothic16, Sixtyfour | SIL OFL 1.1 |

Self-host fonts with `font-display: swap` and set `size-adjust` on the fallback if the swap shifts layout (S). For numbers in tables, add `font-variant-numeric: tabular-nums` to the body face (S).

## 5. Grid, breakpoints and spacing

```css
:root {
  --cols: 6;                 /* M: below 768px */
  --margin: 8px;             /* M: outer padding, equals --gutter */
  --space-row-sm: 40px;      /* M: row gaps inside sections */
  --space-row-md: 64px;
  --space-row-lg: 96px;
  --space-app-section: 48px; /* S: section gap in dense apps */
  --nav-max: 45rem;          /* M: nav max-width from 1280px */
  --hero-h-mobile: 82svh;    /* M: 693 of 844px */
}
@media (min-width: 768px) { :root { --cols: 12; } }

.grid {
  display: grid;
  grid-template-columns: repeat(var(--cols), minmax(0, 1fr));
  gap: var(--gutter);
  padding-inline: var(--margin);
}
```

Breakpoints in the site's CSS (M): 400, 640, **768** (6 → 12 columns, section gap 96 → 144px), 914, **1024** (category row turns from a snap row into a grid; hover zoom begins), **1280** (inline nav links replace the menu button; nav capped at 45rem), 1400 (nav labels 13 → 14px), 1536, 1792. Use these three as the ones that change composition; the rest tune spans.

Spans the site uses at 1440 (M): headers and nav `4 / span 6` (nav: full width below 768, `3 / span 8` from 768); category row `2 / span 10`; editorial gallery `1 / span 5`, `8 / span 5`, `7 / span 3`; collection tiles `span 4` (3 per row), `span 6` at 768, full width below.

## 6. Radii and surfaces

```css
:root {
  --radius-button-lg: 6px;  /* M: 48px buy-card buttons and selectors */
  --radius-pill: 999px;     /* M: small status tags only ("New") */

  /* Frost: one blur, several tints. M */
  --blur: blur(45px);
  --frost-light: rgb(255 255 255 / 0.8);  /* nav, panels, buy card */
  --frost-subtle: rgb(89 90 90 / 0.05);   /* selectors on frost */
  --frost-dark: rgb(60 60 60 / 0.6);      /* chrome on dark pages */
  --frost-dark-subtle: rgb(255 255 255 / 0.08);
}
@media (prefers-reduced-transparency: reduce) {
  :root { --frost-light: #fff; --frost-dark: var(--grey-1000); --blur: none; } /* S */
}
```

No shadow tokens: the site has none (M). If a project needs elevation for a floating panel over busy content, use a 1px `--rule` outline before a shadow (S).

## 7. Motion

```css
:root {
  --dur-fast: 150ms;   /* M: nav link opacity */
  --dur-base: 200ms;   /* M: button background */
  --dur-slow: 300ms;   /* M: underline colour */
  --dur-media: 500ms;  /* M: image hover zoom */
  --dur-chrome: 480ms; /* M: nav slide, measured 0.476s */
  --ease-snap: cubic-bezier(.74, 0, .19, .99); /* M: 220ms custom curve */
  --dim: 0.6; --zoom: 1.02; /* M: sibling opacity on hover; image hover scale */
}
@media (prefers-reduced-motion: reduce) {
  :root { --dur-media: 0ms; --dur-chrome: 0ms; --zoom: 1; } /* M for zoom, S for chrome */
}
```

## 8. Focus and accessibility

```css
:root {
  --focus-width: 2px;   /* M */
  --focus-offset: 2px;  /* M: 2px controls, 4px tiles and tabs */
  --focus-color: var(--ink);    /* S: the site's yellow fails on light */
  --focus-halo: var(--paper);   /* S: keeps 3:1 on any background */
  --target-min: 24px;   /* S: WCAG 2.2 minimum */
  --target-touch: 44px; /* S */
}

:focus-visible {
  outline: var(--focus-width) solid var(--focus-color);
  outline-offset: var(--focus-offset);
  box-shadow: 0 0 0 calc(var(--focus-offset) + var(--focus-width) + 2px) var(--focus-halo);
}
```

## 9. Mapping to Tailwind and CSS-in-JS

Keep the custom properties as the source of truth and point the framework at them.

**Tailwind v4** (`@theme inline` so utilities such as `bg-paper`, `text-ink`, `rounded-tile` read the variables at runtime):

```css
@import "tailwindcss";
@theme inline {
  --color-paper: var(--paper);   --color-tile: var(--tile);
  --color-rule: var(--rule);     --color-muted: var(--muted);
  --color-text: var(--text);     --color-ink: var(--ink);
  --color-signal: var(--signal);
  --font-display: var(--font-display); --font-sans: var(--font-body);
  --font-mono: var(--font-mono);
  --text-display: var(--text-display); --text-label: var(--text-label);
  --radius-tile: var(--radius-tile);   --radius-control: var(--radius-control);
  --ease-ui: var(--ease);
  --breakpoint-md: 768px; --breakpoint-lg: 1024px;
}
```

**Tailwind v3** (`tailwind.config.js`):

```js
module.exports = {
  theme: {
    extend: {
      colors: { paper: 'var(--paper)', tile: 'var(--tile)', ink: 'var(--ink)',
                text: 'var(--text)', muted: 'var(--muted)', signal: 'var(--signal)' },
      fontFamily: { display: 'var(--font-display)', mono: 'var(--font-mono)' },
      borderRadius: { tile: 'var(--radius-tile)', control: 'var(--radius-control)' },
      transitionTimingFunction: { ui: 'var(--ease)' },
    },
  },
};
```

**CSS-in-JS** (styled-components, Emotion, vanilla-extract): export a theme object whose values are the variable references, so dark mode stays a class swap:

```js
export const theme = {
  color: { paper: 'var(--paper)', ink: 'var(--ink)', signal: 'var(--signal)' },
  font: { display: 'var(--font-display)', mono: 'var(--font-mono)' },
  space: { group: 'var(--space-group)', section: 'var(--space-section)' },
};
```

**A token file** (Style Dictionary, DTCG JSON): store primitives there, generate the CSS custom properties, and keep the semantic layer in CSS.
