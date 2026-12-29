# Nothing Design

[![skills.sh](https://skills.sh/b/karagionikos/nothing-design)](https://skills.sh/karagionikos/nothing-design)

Asked to build an invented pottery studio's booking page "using nothing-design", an agent that didn't have the skill set the studio's name in dot-matrix type: Nothing's signature, not the studio's. Borrow a look and you copy what belongs to someone else.

Nothing Design is an agent skill built from 80 findings on nothing.tech. It separates the judgment, which travels to any brand, from the signatures, which stay Nothing's. A train operator can use it and still look like a train operator.

Independent study, not affiliated with Nothing. [See the output](#output).

## Install

```bash
npx skills@latest add karagionikos/nothing-design
```

```bash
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

## Principles at a glance

- **One focal point per viewport.** A product, a headline or one colour; everything else steps back.
- **One job per typeface.** Display for what matters, a grey sans for reading, small uppercase mono for labels and controls.
- **Greyscale chrome, colour from content.** The signal colour marks the primary action, the current state or a live status, and nothing else.
- **Group by tone and space, not by lines.** A 3% tonal step, an 8px radius, no shadows.
- **A fluid grid with thin gutters.** Twelve columns edge to edge, reading width capped by spans.
- **Recompose for the thumb.** On mobile the primary action moves to the bottom and carries its key value.
- **Motion answers the user.** Content never animates on load or as it scrolls into view, and loops stop under reduced motion.
- **Accessibility outranks fidelity.** Where the site falls short, the skill teaches the accessible version.

## Status

Version 1.1.0. The evidence was last checked against nothing.tech on 29 December 2026: of the 70 original findings, 51 held, 18 had changed and one could not be checked. See the [changelog](CHANGELOG.md) for what that changed in the skill, and the [test results](RESEARCH.md#tests) for how it did against the version before.

To report a poor result or a change on nothing.tech, [open an issue](https://github.com/karagionikos/nothing-design/issues/new/choose). To help, read [CONTRIBUTING.md](CONTRIBUTING.md).

## Research

Another public skill of this name generates interfaces in Nothing's look; this one adapts the approach to brands that keep their own, and also reviews existing pages.

Every rule traces to [RESEARCH.md](RESEARCH.md): 70 findings captured on nothing.tech on 27 November 2026 at 390, 768, 1440 and 1920 px, checked again on 29 December 2026 with ten new ones. It also holds a rule-to-evidence map, the test results, and a list of what was deliberately not adopted. The research file stays in the repository and is not installed with the skill.

## Output

[OUTPUT: filled in Phase 5]

## Disclaimer

This is an independent study. It is not affiliated with, endorsed by or sponsored by Nothing Technology Ltd. "Nothing" and all related names and marks are trademarks of their respective owners. The repository contains no Nothing fonts, logos, product photography or other assets; where the skill describes Nothing's typefaces, it recommends openly licensed alternatives.

## License

[MIT](LICENSE)
