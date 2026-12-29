# Contributing

Report a poor result or a change on nothing.tech with the [issue forms](https://github.com/karagionikos/nothing-design/issues/new/choose). Pull requests are welcome for both.

## The evidence rule

A value the skill attributes to nothing.tech needs a row in `RESEARCH.md`: page URL, viewport, date and method. Advice that isn't from the site is marked † or S and has a reason. A new rule needs a brief that a fresh agent got wrong without it, or a pattern seen on two pages. Rule IDs (C1 to C12), section numbers and evidence IDs never change or get reused.

## Budgets

- `SKILL.md`: 300 lines and 20,000 characters.
- Four supplementary files of 250 lines each, with a contents list. None sends the reader to another.
- Frontmatter: `name` and `description` only.
- No script files, fonts or images of Nothing's property anywhere in the repository.

## Run the checks

`.github/workflows/check.yml` runs on every push and pull request. Locally:

- `pip install skills-ref`, then `agentskills validate skills/nothing-design`
- `claude plugin validate . --strict`
- `npx skills@latest add ./ --list`
- `LC_ALL=C.UTF-8 wc -l -m skills/nothing-design/*.md`

If a rule changes, give the same brief to a fresh agent with the old and the new skill, and record both under *Tests* in `RESEARCH.md`.

## Re-check the site

Visit the pages in the evidence log at 1440×900 and 390×844. Decline optional cookies, and don't log in or go past the cart. Give each row a status: holds, changed, gone or not checked. Leave the old row as it is and date the new one. Then correct the skill, `CHANGELOG.md`, the version in `plugin.json` and the README's *Status*.

## Out of scope

Native apps, slides, copies of Nothing's pages or assets, and general UI advice that has nothing to do with this look.
