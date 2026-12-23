# Specs

The specs of this repository, one file per spec code, follow the **spec delivery process** of the
`sdp` Claude Code plugin: `sdp:spec` designs a spec and its plans, `sdp:approve` gates them and
arbitrates the outbox, and `sdp:exec` implements the approved plans as stacked PRs. Each spec's
delivery is recorded as stamps in its tracking issue.

Each spec describes one topic as the product stands. A later spec that changes an earlier one's
rules lists its version in the earlier one's `amended`, or, when it takes over part of a section,
is named in the earlier one's `replaced-parts`. Mockups are in [`mockups/`](mockups/).

## Project settings

- **Owner**: `cr0cK`.
- **Releases**: release-please opens the release PR from Conventional Commits; each spec ships in
  one minor version, and its `version` is that series, vX.Y.
- **Commits and PR titles**: Conventional Commits, squash-merged, so the PR title is the commit
  release-please reads. A spec PR is `docs:`, a plan PR is usually `feat:`.
- **Design**: a GNOME Shell extension, with two toolkits and no stylesheet: colors and sizes are in
  the code.
  - The panel and its menu use St and Clutter. Their components are the `create…` functions of
    `src/extension.js` (such as `createDimLabel` and `_createRoutineItem`), over GNOME Shell's
    `PopupMenu` items. St reads a subset of CSS: no flex and no grid, the layout comes from boxes.
    AGENTS.md lists the pitfalls already hit.
  - The preferences use GTK 4 and Adwaita, in `src/prefs.js`: the stock `Adw` rows, groups, and
    banner, with no custom CSS beyond GTK's own style classes.
  - `scripts/screenshots.sh` renders both in a real GNOME Shell with fictional data. That is the
    reference for how a change looks; an HTML mockup only approximates it.
- **Checks**: `npm run lint` and `make check`. A user-visible change is verified in a headless
  GNOME Shell as AGENTS.md describes, with screenshots and the shell log free of `JS ERROR`. A
  change to the menu or the preferences window regenerates `docs/screenshots/` with
  `scripts/screenshots.sh`.
- **Reviewers**: Codex read-only (`codex exec --sandbox read-only ... < /dev/null`), then Gemini
  through `agy` (`command agy -p ... --model gemini-4-argon-high --mode plan --sandbox <
  /dev/null`), then a fresh-context agent.

## Specs

- [`PRM`](PRM.md) (2026-10-11): the pull request monitor: panel indicator, watched owners and
  repositories, searches, check statuses, the menu list, green-run notifications, preferences,
  and errors. Predates the process.
- [`QOP`](QOP.md) (2026-10-11): quick open, its keyboard shortcut, and issue and pull request
  previews. Predates the process.
- [`ABT`](ABT.md) (2026-10-12): the **About** group with the installed version. Predates the
  process.
- [`QTA`](QTA.md) (2026-11-12): Claude, Codex, and Antigravity subscription quota gauges in the
  menu; tracking issue #36.
- [`ORD`](ORD.md) (2026-11-19): the order of quick open suggestions, newest activity first, and
  the owner sections in the menu in the order of the owner blocks; tracking issue #47.
- [`TAB`](TAB.md) (2026-11-24): the preferences window in tabs (Pull requests, Agents, About),
  and a save banner on every tab while changes are unsaved;
  tracking issue #57.
- [`RTN`](RTN.md) (2026-11-24): the user's systemd timers as routines: a **Routines** tab to pick
  them, a menu section with their last and next runs, **Run now**, **View logs**, failure
  notifications, and a red dot on the panel icon; tracking issue #59.
- [`CAG`](CAG.md) (2026-11-24): custom agent commands (a wrapper on another subscription) whose
  quota Greenlight reads as Claude, Codex, or Antigravity; tracking issue #61.
- [`RTN2`](RTN2.md) (2026-12-23): every routine shown by default, with a switch per timer to hide it
  and one to turn the section off, and failed routines first in the menu; tracking issue #105.
