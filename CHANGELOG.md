# Changelog

What you will notice after an update. IDs such as E13 are rows in [RESEARCH.md](RESEARCH.md); C7 is a rule in the skill.

## 1.1.0 (29 December 2026)

The 70 findings were compared with nothing.tech again: 51 held, 18 had changed and one could not be checked.

**Brought up to date**

- Dark pages sit on charcoal, #181818, with black bands and #2E2E2E panels. The first version had them on near-black, a misreading (E13, E71).
- Images zoom less on hover: 1.02 instead of 1.05 (E54).
- Headlines over photos are easier to read on phones: the scrim there is darker and taller. The first version missed that value (E33).
- Navigation labels are 13px on laptop widths and 14px from 1400px (E04), and footers no longer use the dot-matrix face (E06, E32).

**Fixed**

- Focus rings stay visible on dark pages and dark bands for brands with a dark signal colour (§8; contrast in the evidence map).
- Dashboards put the list people act on beside the main figure, with charts after it (C1; see Tests).
- Settings, docs and cart screens no longer fail the type-scale check at 32px over 16px (C5; E48, E49).
- A brand with its own typeface and colours gets the low dial unless you ask for more, so results look less like Nothing (§1).
- Three worked examples (settings, launch page, docs) are corrected where they broke the skill's own rules.
- On phones, an action bar over a list runs to the screen edges, so no cut-off text shows beneath it (COMPONENTS.md §5; see Tests).
- The motion rule no longer contradicts itself: content never animates as it scrolls into view, while the navigation still hides and returns (§7; E39, E44, E73).
- If you call the skill with a request, it starts on it instead of greeting you first.
- The README gives the right command for each install route, with update and remove steps for the plugin and a fix for name clashes.

## 1.0.0 (27 November 2026)

- First release: twelve composition rules, tokens, components, a review mode, worked examples and 70 findings from nothing.tech.
- Installs with the `skills` CLI or as a Claude Code plugin.
