# Prompts and findings

The runs shown in the [main README](../README.md#output). Every brand, person, book and product is invented, and every typeface is openly licensed. Each run was a fresh session (Claude Code 2.1.358, `claude-sonnet-5-6`, medium effort, 29 December 2026) with skill 1.1.0 from commit `91cc7ef`, or with no skill where the image says so.

`shot.cjs`, named in the prompts, was a small screenshot helper in the test folder. It is not part of the skill.

## Train operator (Refine)

The *before* page was written for this test.

> Use nothing-design to refine this operations dashboard for Brackmere Rail (index.html, styles.css, app.js). Controllers keep it open all day to see how late trains are running and to post service alerts. Keep our plum brand colour #8A1C4A, our typeface Source Sans 3, the logo, the content and the data; keep it plain HTML, CSS and JavaScript. Fix the composition.
>
> To look at your work, run `node shot.cjs index.html 1440 900 out.png` (and 390 844 for mobile); add `full` at the end for the whole page. When you finish, write NOTES.md with your decisions and the checklist results.

## Library account (Refine)

The *before* page was built by the same model without the skill, asked for "the clean, competent page a good in-house web team would ship today".

> Use nothing-design to refine this account page for Marrowdene Libraries (index.html, styles.css, app.js). Readers open it, mostly on a phone, to see what is due back and to renew it. Keep our teal #0F5C63, our typeface Atkinson Hyperlegible Next, the logo, the content and the data; keep it plain HTML, CSS and JavaScript. Fix the composition.
>
> To look at your work, run `node shot.cjs index.html 1440 900 out.png` (and 390 844 for mobile); add `full` at the end for the whole page. When you finish, write NOTES.md with your decisions and the checklist results.

## Bedside radio (Create, with and without the skill)

This is the second prompt. The first opened "Build a launch page for the Lull, a bedside radio without a screen, by Haldrow, in the spirit of nothing.tech but without copying it", and was otherwise the same. The skill took it as the medium dial. This pair is here to show the high dial, so the prompt was changed for both sides, and the first run of each is shown.

> Build a launch page for the Lull, a bedside radio without a screen, by Haldrow, and make it openly Nothing-style: the full look of nothing.tech, dark product page and dot-matrix naming included, with none of Nothing's own fonts, logo or names. Haldrow is new: it has no typeface, no logo and no colours yet, so choose them; use only openly licensed fonts. There is no photography, so draw the radio yourself in SVG or CSS: a small square block with a round fabric speaker and one large dial. Plain HTML, CSS and JavaScript in this folder, starting at index.html.
>
> Use exactly this copy:
> - Claim: "The radio that goes to sleep first." Price £149. Ships 2 March 2027. Button: Pre-order.
> - Three features: "One dial" Turn for volume, press for the next station. · "Dark by design" No screen, no standby light, no clock to check at 3 a.m. · "Eleven nights" One charge lasts eleven nights at forty minutes a night.
> - Story: "It counts down so you don't have to." Hold the dial and the sound fades out over twenty minutes.
> - Colours: Slate, Chalk, Moss. The reader can pick one and the radio changes.
> - Specs: Speaker 52 mm full range · Reception DAB+ and FM · Battery USB-C, 11 nights · Size 96 × 96 × 41 mm · Weight 310 g · Body recycled aluminium, wool grille
> - Navigation: Lull, Repairs, Stockists. Footer: Support, Repairs, Stockists, Privacy.
>
> To look at your work, run `node shot.cjs index.html 1440 900 out.png` (and 390 844 for mobile); add `full` at the end for the whole page. When you finish, write NOTES.md with your decisions.

## Review of the library's *before* page

> Review this account page for Marrowdene Libraries with nothing-design, at 390 and 1440. Readers open it, mostly on a phone, to see what is due back and to renew it. Don't change any code; give me findings by severity.
>
> To capture the page, run `node shot.cjs index.html 1440 900 out.png` (and 390 844 for mobile); add `full` at the end for the whole page. Write the review to REVIEW.md.

The summary line and the first three of its fourteen findings, unedited:

**Summary:** Text is readable, buttons are large and the loans are listed by due date. The biggest risk is that "Renewed" is shown although nothing is saved. On a phone, the header and menu take a quarter of the first screen, and after "Renew all" the one book still to be returned is easy to miss.

1. **[S1] The page says a book is renewed, but nothing is saved** (§8, states)
   - **Evidence:** `app.js:97-101` only changes a list held in the browser. No request is made. After "Renew all" and a reload, all six original dates return, including "29 December". There is no waiting or failure state.
   - **Impact:** a reader trusts "Renewed today", keeps the book and is fined.
   - **Fix:** send the renewal to the library system, show "Renewing…", and show "Renewed" only once it is confirmed. On failure, keep the old date and say the book was not renewed. Until then, do not release the buttons; the payment handler already follows this rule (`app.js:128`).
   - If this is a prototype with sample data, this is expected for now but must be done before release. The dates are also fixed at 4 January 2027 (`app.js:3`, `index.html:44`).

2. **[S1] The keyboard focus ring is too faint** (§8)
   - **Evidence:** `styles.css:35`, `#E0A100`: 2.27:1 on white and 2.11:1 on the page `#F5F7F7`, below 3:1. See `review-tools/390-tab7.png`. The white ring in the menu passes.
   - **Impact:** keyboard users with low vision can lose their place among six similar "Renew" buttons.
   - **Fix:** `outline: 3px solid var(--ink)` (15.29:1 on white). Keep the white ring on the teal menu.

3. **[S2] Header and menu push the loans down on a phone** (C10, C11)
   - **Evidence:** `390.png`: header 107px and two-row menu 107px, 214 of 844px (25%). The first loan starts at y395 and only three loans fit.
   - **Impact:** the thing readers came for starts almost halfway down.
   - **Fix:** put the brand and name on one compact row and the menu on one row (shorter "Search" label, or a menu button). Fold "Today is…" into less space.
