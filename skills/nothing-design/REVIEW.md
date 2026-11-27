# Review mode

How to review an interface against this sensibility. Review changes no code: it returns findings ordered by severity, each with evidence and a fix. This file extends the Quality checklist in SKILL.md; it does not repeat it.

## Contents

1. Procedure
2. Severity scale
3. Rubric
4. Evidence standards
5. Output format
6. Example findings

## 1. Procedure

1. **Establish context.** Product, audience, the brand's own assets, and the intended dial (low, medium, high). A client brand at low dial is reviewed for sensibility, not for resemblance to Nothing.
2. **Capture.** Screenshots at 390 and 1440 of every screen in scope, plus each interactive state you can reach: hover, focus-visible, active, open menus and dialogs, empty, loading, error. If you can't render, review the code and list what went unverified.
3. **Measure.** Computed font sizes and families, colours and their contrast ratios, block x-positions against the grid, gaps between groups and sections, target sizes, motion durations, and behaviour under `prefers-reduced-motion: reduce`.
4. **Walk the keyboard.** Tab through every control from the top; note order, visibility of focus, anything hidden under sticky chrome, and whether dialogs move, trap and return focus.
5. **Score** each checklist item pass or fail, then use the rubric below to find what the checklist doesn't name.
6. **Write findings**, most severe first, using the format in §5. Group duplicates: one finding per cause, with every location listed.

## 2. Severity scale

| Level | Meaning | Typical examples |
| --- | --- | --- |
| **S1 Blocker** | Excludes users or breaks a task. Fix before shipping. | Text under 4.5:1 on a primary path; focus invisible, obscured or trapped; a modal without focus management; primary target under 24×24px; motion that ignores reduced motion and loops; Nothing's fonts or assets in a client product. |
| **S2 Major** | Defeats the composition; the screen loses its point. | No focal point or two competing ones; the signal colour spent on decoration; the primary action out of reach at 390; a typeface doing two jobs; the desktop layout stacked on mobile. |
| **S3 Minor** | Weakens the system; noticeable to a careful eye. | An edge off the grid; a fifth font size; a second border style or a shadow; a section gap too close to the group gap; a hard-coded colour outside the token layer. |
| **S4 Polish** | Taste and finish. | Unbalanced headline wraps; a label that annotates nothing; uneven icon optical sizes; a chevron on one link but not its siblings. |

When unsure between two levels, pick the higher if it affects access, the lower if it affects only look.

## 3. Rubric

What to look for under each rule, how to confirm it, and the usual fix.

| Rule | Look for | Confirm by | Usual fix |
| --- | --- | --- | --- |
| C1 Focal point | Two elements of similar size and contrast in one viewport | Blur the screenshot 8px; count shapes that read first | Shrink or remove the competitor; give the focal element ≥ 2× size or 96px of space |
| C2 Grid | Left edges that drift by a few pixels; centred blocks next to grid-aligned ones | `getBoundingClientRect().x` against column lines | Snap to column spans; remove ad-hoc margins |
| C3 Measure | Body lines that grow with the viewport | Character count of the longest line at 1920 | Constrain with a span or `max-width: 36rem` |
| C4 Grouping | Borders plus shadows plus background changes on the same screen | List border and shadow declarations in use | Keep the tonal step, remove shadows, keep rules only in lists |
| C5 Scale | Many near sizes (15, 16, 18, 20, 22) | Computed `font-size` values per viewport: more than 3 at 16px or above fails | Collapse to display, one heading size and body; labels 11–14px |
| C6 Type jobs | Mono paragraphs; display face on buttons; dot-matrix sentences | Map family to role | Reassign each family to its single role |
| C7 Signal | Accent on headings, icons, borders or backgrounds | Count accent pixels or elements per viewport | Return those to greyscale; keep the accent on the one action or state |
| C8 Space | Even spacing everywhere, so groups don't separate | Ratio of section gap to group gap | Increase between-group and section gaps; tighten in-group gaps |
| C9 Annotation | Labels that repeat the headline, or decorative tags with no data | Read each label against its neighbour | Delete, or replace with the fact it should state |
| C10 Chrome | Opaque bars stacked at the top; focus landing under a sticky bar | Scroll and tab at 390 | Float and inset the bar; hide on scroll; reveal on focus; `scroll-padding` equal to the chrome heights |
| C11 Recomposition | Desktop order stacked; primary action below the fold | 390 screenshot: where is the primary action? | Bottom bar with the key value in the label; snap rows; re-cropped images |
| C12 Imagery | Photos framed in bordered cards; text on busy images without a scrim | Contrast at the lightest pixel under text | Flat field or full bleed; add the gradient scrim |

Two checks the rules don't cover:

- **Swap test (client work).** Replace the logo and product name with another brand's. If the screen still reads as Nothing's (dot-matrix headlines, yellow and red accents, parenthesised model numbers, a dot grid), the signature has leaked: S2, or S1 if Nothing's actual fonts or assets are present.
- **Token hygiene (Refine and Create).** Search the touched files for hex colours, raw pixel font sizes and durations outside the token layer. Each cluster is one S3 finding.

## 4. Evidence standards

- Every finding cites at least one of: a screenshot path with the region, `file:line`, a measured value (contrast ratio, px, ms), or a keyboard step ("Tab ×4 lands on the hidden cart button").
- Contrast is measured, not eyeballed: give both colours and the ratio.
- Say which viewport and state the evidence comes from.
- If a finding is inferred rather than measured, label it "Inferred" and say what would confirm it.

## 5. Output format

```markdown
## Review: <screen or flow> · <viewports> · <date>

**Context:** <product, brand, dial level, stack>
**Summary:** <two or three lines>. S1: n · S2: n · S3: n · S4: n

### Findings

1. **[S1] <short title>** (C7, §8)
   - **Evidence:** <screenshot path + region, or file:line>; <measured value>
   - **Impact:** <one line: who is affected and how>
   - **Fix:** <the change, with the token or value to use>

2. **[S2] …**

### Passes

<checklist items and rules that passed, one line each, with the evidence used>

### Not verified

<what could not be checked, and why>
```

## 6. Example findings

1. **[S1] Focus ring invisible on the white nav bar** (§8)
   - **Evidence:** `shots/1440-focus-nav.png`, top centre; outline #FFC700 against #FFFFFF = 1.56:1.
   - **Impact:** keyboard users cannot see where they are in the main navigation.
   - **Fix:** `outline: 2px solid var(--ink)` with a `0 0 0 4px var(--paper)` halo; keep the yellow ring only inside `.theme-dark`.

2. **[S2] Brand colour on every section heading** (C7)
   - **Evidence:** `src/styles/home.css:42` sets `h2 { color: var(--brand) }`; 6 coloured elements in the first viewport at 1440.
   - **Impact:** the "Open account" button no longer stands out; nothing reads as the primary action.
   - **Fix:** headings to `var(--ink)`; brand colour only on the primary button and the current nav item.

3. **[S3] Four border styles on the settings screen** (C4)
   - **Evidence:** `Settings.tsx:88, 104, 131, 170`: 1px solid, 1px dashed, 2px solid, plus `box-shadow` on cards.
   - **Impact:** groups compete with the content; the screen looks busier than it is.
   - **Fix:** remove card borders and shadows; use `--tile` on `--paper`; keep one 1px `--rule` between list rows.
