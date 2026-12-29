# Nothing Design

[![skills.sh](https://skills.sh/b/karagionikos/nothing-design)](https://skills.sh/karagionikos/nothing-design)

Asked to build an invented pottery studio's booking page "using nothing-design", an agent that didn't have the skill set the studio's name in dot-matrix type: Nothing's signature, not the studio's. Borrow a look and you copy what belongs to someone else.

Nothing Design is an agent skill built from 80 findings on nothing.tech. It separates the judgment, which travels to any brand, from the signatures, which stay Nothing's. A train operator can use it and still look like a train operator.

Independent study, not affiliated with Nothing. [See the output](#output).

## Install

```bash
npx skills@latest add karagionikos/nothing-design

# Install for one agent only
npx skills@latest add karagionikos/nothing-design -a claude-code
# Install globally, for every project
npx skills@latest add karagionikos/nothing-design -g
# List the skills in this repository without installing
npx skills@latest add karagionikos/nothing-design --list
```

The `skills` CLI requires Node.js 22.20 or later.

### Claude Code plugin

```
/plugin install nothing-design --marketplace karagionikos/nothing-design
```

This form needs Claude Code 2.1.275 or later. Pick one route: the plugin and a copied skill don't replace each other, so with both installed the skill loads twice.

### Manual install

Copy `skills/nothing-design/` into `~/.claude/skills/` (personal) or `.claude/skills/` in a project. For other agents, see the [CLI's agent table](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for their skill directories.

### Update and remove

| Installed with | Update | Remove |
| --- | --- | --- |
| `skills` CLI | `npx skills update` | `npx skills remove nothing-design` |
| Plugin | `claude plugin update nothing-design@nothing-design` | `claude plugin uninstall nothing-design@nothing-design` |
| Copy | Copy the folder again | Delete the folder |

### If you already have a skill with this name

Other repositories publish skills called `nothing-design`, and two skills with one name overwrite each other in the same folder. Install this one under another name:

```bash
npx skills@latest add karagionikos/nothing-design --skill nothing-design --rename <new-name>
```

## Use

The skill activates when you ask for a Nothing-inspired interface, review a UI against that sensibility, or name the look ("Nothing-style", "dot-matrix type", "monochrome with one accent"). In Claude Code you can also call it directly: `/nothing-design` after a CLI or manual install, `/nothing-design:nothing-design` after a plugin install. It does not fire on ordinary UI work; invoke it by name when you want its composition rules on another project.

Example prompts:

- **Create:** "Using nothing-design, build a launch page for our new portable speaker. We have no brand fonts yet."
- **Refine:** "Use nothing-design to restyle `src/pages/Dashboard.tsx`. Keep our brand colour and fonts; fix the composition."
- **Review:** "Review the checkout flow with nothing-design at 390 and 1440. Don't change code; give me findings by severity."

## What's inside

| File | Loads |
| --- | --- |
| `SKILL.md` | When the skill activates. Workflow, the three modes, sensibility versus signature, 12 composition rules, type, colour, motion, accessibility, core tokens, anti-patterns, checklist and quick reference. |
| `TOKENS.md` | When the agent sets up or extends a token layer. The full token set, each value marked measured or suggested, plus Tailwind v3/v4 and CSS-in-JS mappings. |
| `COMPONENTS.md` | Before the agent builds a component. Nav, buttons, pickers, tiles, action bar, dialogs, tabs, accordion, labels, media, forms and empty states, with every state and its motion. |
| `REVIEW.md` | In Review mode. Procedure, severity scale, rubric, evidence standards and output format. |
| `EXAMPLES.md` | When adapting to another brand or UI type. Worked examples at low, medium and high dial. |

## Status and research

Version 1.1.0. The evidence was last checked against nothing.tech on 29 December 2026: of the 70 original findings, 51 held, 18 had changed and one could not be checked. See the [changelog](CHANGELOG.md) for what that changed in the skill, and the [test results](RESEARCH.md#tests) for how it did against the version before.

To report a poor result or a change on nothing.tech, [open an issue](https://github.com/karagionikos/nothing-design/issues/new/choose). To help, read [CONTRIBUTING.md](CONTRIBUTING.md).

Another public skill of this name generates interfaces in Nothing's look; this one adapts the approach to brands that keep their own, and also reviews existing pages.

Every rule traces to [RESEARCH.md](RESEARCH.md): 70 findings captured on nothing.tech on 27 November 2026 at 390, 768, 1440 and 1920 px, checked again on 29 December 2026 with ten new ones. It also holds a rule-to-evidence map, the test results, and a list of what was deliberately not adopted. The research file stays in the repository and is not installed with the skill.

## Output

Every brand, person, book and product here is invented. Pages by Claude Code 2.1.358 with Claude Sonnet 5.6 and skill 1.1.0, 29 December 2026, shown as whole 1440×900 viewports. [Exact prompts and the full findings](output/README.md).

### A train operator, refined at the low dial

| Before: the page it was given | With the skill |
| --- | --- |
| ![Delay dashboard: four equal cards, a wide hourly chart, and the departures cut off below it, at 1440](output/railway-before-1440.webp) | ![The same dashboard led by 418 delay minutes, with all ten departures beside it, at 1440](output/railway-after-1440.webp) |

Rules at work: C1, C4, C7, C11. Still not right: the chart draws all of today in plum, which C7 reserves for one action or state.

### A library account, refined at the low dial

| Before: the page it was given | With the skill |
| --- | --- |
| ![My loans page: a teal menu bar, six loans in a bordered table, and three bordered cards beside it, at 1440](output/library-before-1440.webp) | ![The same page led by the headline 1 book overdue, 1 due tomorrow, with one filled Renew all button, at 1440](output/library-after-1440.webp) |

A brief the skill had never been tested on. Rules at work: C1, C4, C7, C11. Still not right: the header is off the column grid (C2), and the new headline is not in the library's copy.

### A bedside radio, created at the high dial

| Before: the same prompt, no skill | With the skill |
| --- | --- |
| ![Dark launch page for the Lull radio with the logo, name, headline and price all in dot-matrix type, at 1440](output/radio-before-1440.webp) | ![The same dark page with only the product name in dot-matrix, a serif headline and one orange Pre-order button, at 1440](output/radio-after-1440.webp) |

The first prompt said "without copying it" and came out at the medium dial, so this is the first run of a second prompt that asks for the full look. Rules at work: C1, C6, C7, C11, §4. Still not right: the dot grid runs behind the headline, which the skill advises against.

<details><summary>The same pages at 390×844</summary>

| Before | With the skill |
| --- | --- |
| ![Delay dashboard: four equal cards, a wide hourly chart, and the departures cut off below it, at 390](output/railway-before-390.webp) | ![The same dashboard led by 418 delay minutes, with all ten departures beside it, at 390](output/railway-after-390.webp) |
| ![My loans page: a teal menu bar, six loans in a bordered table, and three bordered cards beside it, at 390](output/library-before-390.webp) | ![The same page led by the headline 1 book overdue, 1 due tomorrow, with one filled Renew all button, at 390](output/library-after-390.webp) |
| ![Dark launch page for the Lull radio with the logo, name, headline and price all in dot-matrix type, at 390](output/radio-before-390.webp) | ![The same dark page with only the product name in dot-matrix, a serif headline and one orange Pre-order button, at 390](output/radio-after-390.webp) |

</details>

Review mode, on the library's *before* page, unedited:

> **Summary:** Text is readable, buttons are large and the loans are listed by due date. The biggest risk is that "Renewed" is shown although nothing is saved. On a phone, the header and menu take a quarter of the first screen, and after "Renew all" the one book still to be returned is easy to miss.
>
> 1. **[S1] The page says a book is renewed, but nothing is saved** (§8, states)
> 2. **[S1] The keyboard focus ring is too faint** (§8)
> 3. **[S2] Header and menu push the loans down on a phone** (C10, C11)

## Disclaimer

This is an independent study. It is not affiliated with, endorsed by or sponsored by Nothing Technology Ltd. "Nothing" and all related names and marks are trademarks of their respective owners. The repository contains no Nothing fonts, logos, product photography or other assets; where the skill describes Nothing's typefaces, it recommends openly licensed alternatives.

## License

[MIT](LICENSE)
