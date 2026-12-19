# AGENTS.md

Guidance for AI agents working on Greenlight, a GNOME Shell 49, 50, and 51 extension that monitors GitHub pull
requests through the `gh` CLI. Read CONTRIBUTING.md for the human workflow; this file holds what
the code does not tell you.

## Layout

Everything that ships lives in `src/`; `make check` packs it into the extension zip and picks up
new `src/*.js` modules on its own.

| Path | Role |
|---|---|
| `src/extension.js` | Panel indicator, refresh loop, notifications, menu, quick open, previews |
| `src/prefs.js` | Adwaita preferences window in three tabs; every setting is applied by the banner's **Save** (or `Ctrl+S`) |
| `src/filters.js` | Owner and repository filter storage |
| `src/order.js` | Owner section order, and the unsaved row order of the preferences (pure) |
| `src/quickopen.js` | Quick open parsing, fuzzy repository ranking, recent repositories (pure) |
| `src/preview.js` | GraphQL queries and check-rollup classification (pure) |
| `src/github.js` | gh failure explanations and the owner reachability query (pure) |
| `src/quotas.js` | Agent quota parsing, labels, pace, and notification periods (pure) |
| `src/customagents.js` | Custom agent commands: forms, clash rules, `custom-agents` storage, identifiers, comparison (pure) |
| `src/agents.js` | Finds and runs the claude, codex, and agy CLIs for quotas; shared by extension and prefs |
| `src/changes.js` | Unsaved changes of the preferences: tabs with changes and keys a save writes (pure) |
| `src/save.js` | The save batch of the preferences window: values that differ, locked keys refuse it (pure) |
| `src/markdown.js` | GitHub-flavored Markdown to Pango markup blocks (pure) |
| `src/schemas/` | GSettings schema; settings live under `org.gnome.shell.extensions.greenlight` |
| `tests/` | `node --test` suites for the pure modules |
| `docs/specs/<CODE>.md` | Specs by topic, with their index in `docs/specs/README.md` and mockups in `docs/specs/mockups/` |
| `scripts/sandbox.sh` | Windowed, isolated GNOME Shell running the checkout |
| `scripts/screenshots.sh` | Regenerates `docs/screenshots/` from fictional data served by `scripts/screenshots/` (gh, claude, codex, agy) |

The pure modules import nothing from `gi://`, so `node --test` covers them. Keep new logic there
when it can live without GNOME APIs.

## Commands

```sh
npm ci && pre-commit install --install-hooks   # once
npm run lint                                   # ESLint
make check                                     # schema, parse, unit tests, zip in dist/
scripts/sandbox.sh                             # try it in a windowed GNOME Shell
```

`make check` and `npm run lint` must pass before you declare work done.

## Verify UI changes in a real GNOME Shell

Unit tests do not prove the menu works. For any user-visible change, run the extension in a
headless GNOME Shell and drive it, rather than asking the user to check:

- Launch `gnome-shell --headless --wayland --no-x11 --wayland-display=<short-name>
  --virtual-monitor 1280x800` inside `dbus-run-session`, with `XDG_DATA_HOME` and
  `XDG_CONFIG_HOME` pointing at a scratch directory and `GSETTINGS_BACKEND=keyfile`. Seed
  `org.gnome.shell enabled-extensions` in that keyfile, and never touch the user's dconf.
- The Wayland socket path must stay under 108 bytes, so keep the display name short and leave
  `XDG_RUNTIME_DIR` at its usual `/run/user/<uid>`.
- GNOME Shell starts `ibus-daemon` from `PATH`. Outside the desktop session it can outlive the
  private bus, then spin and grow by gigabytes a minute until the machine runs out of memory.
  Put an `ibus-daemon` symlink to `true` first in the shell's `PATH`, as `scripts/screenshots.sh`
  and `scripts/sandbox.sh` do; input methods are then off, and typing goes through XKB. After a
  run, `pgrep -x ibus-daemon` must list only the desktop's own.
- `gh` keeps its token in the desktop keyring, which a private D-Bus session cannot reach. Pass
  `GH_TOKEN=$(gh auth token)` and `GH_CONFIG_DIR=~/.config/gh`.
- `org.gnome.Shell.Eval` and `org.gnome.Shell.Screenshot` need unsafe mode. Enable it with a
  throwaway helper extension in the scratch directory whose `enable()` sets
  `global.context.unsafe_mode = true`. Never ship that helper.
- Reach the extension from Eval with
  `Main.extensionManager.lookup('greenlight@cr0ck.github.io').stateObj`.
- Drive input with a Clutter virtual device:
  - `notify_keyval` types characters, but keypad keys only work through `notify_key` with evdev
    codes (KP1 = 79).
  - `notify_button` takes Clutter button numbers (`Clutter.BUTTON_PRIMARY` = 1), not evdev codes.
  - Send pointer motion in its own step before clicking or scrolling, or the event lands on the
    old position.
- GNOME Shell caches extension modules. After editing code, restart the headless shell;
  disabling and re-enabling the extension keeps running the old code.
- Look at the screenshots, and grep the shell log for `JS ERROR` and `JS WARNING`.

`scripts/sandbox.sh` uses the mutter devkit instead. Do not pass `--virtual-monitor` there: the
devkit shows its own monitor, and the panel would land on an invisible one.

## GJS, St, and Clutter pitfalls already hit here

- `St.BoxLayout` has no `vertical` property in GNOME Shell 51: constructing one with it throws.
  Use `orientation: Clutter.Orientation.VERTICAL`, which 49 and 50 have too.
- `Clutter.get_default_backend()` is gone in 51: use `global.stage.context.get_backend()` (the
  harness too).
- `Gio.Cancellable.connect(callback)` is `g_cancellable_connect`, not a signal connect. Do not
  pass a signal name.
- `GSettings.delay()` is permanent: the object stays in delay-apply mode after `apply()`, and
  later writes through it are never saved. Never call `delay()` on the extension's settings
  object.
- The Shell theme has no `dim-label` class (it is GTK only). Dim text with `opacity`, as
  `createDimLabel` does.
- `St.Label` ellipsizes by default, which silently disables `line_wrap`. Use `wrapLabel()`.
- A `PopupBaseMenuItem` with `reactive: false` renders as insensitive (greyed). For a static
  block, use `{activate: false, hover: false, can_focus: false}`.
- `St.ScrollView` with `vfade` ignored `-st-vfade-offset` on the preview, so the preview has no
  fade.
- The menu is built once in `_buildMenu()` from persistent sections. Refreshes rebuild only the
  refresh and content sections, so text typed in quick open survives. Do not go back to
  `menu.removeAll()`.
- The pull request list scrolls because `_contentSection.actor` is swapped for an `St.ScrollView`
  before `addMenuItem`. The panel menu caps the height.
- The preview has a fixed height on purpose. With a variable height, retargeting a lower row
  could leave the pointer on a sibling row and retarget in a loop.
- Everything rendered with markup goes through `markdown.js`, which escapes text. Only http(s)
  links are clickable; keep it that way.

## gh calls

- Always pass argument arrays through `_runGh(args, cancellable)`, never a shell string.
- `_runGh` tracks concurrent processes, each with its own timeout. Cancelling the cancellable
  kills the process.
- GraphQL calls pass `--hostname github.com`, so an inherited `GH_HOST` cannot redirect them.
- `gh api graphql` exits with 1 when the response contains a `NOT_FOUND` error, but still prints
  the data. Parse stdout before trusting the exit code.
- Quick open makes no network call to open a number. GitHub redirects `/issues/<n>` to
  `/pull/<n>`.

## Agent quota calls

- Never read, store, or send an agent credential. Anthropic's terms forbid third-party apps to
  collect or intermediate Claude.ai tokens, so quotas come from the unmodified CLIs:
  `claude -p /usage` (with `--no-session-persistence` and `disableAllHooks`, it costs no tokens)
  and `codex app-server` `account/rateLimits/read`.
- GNOME Shell's `PATH` usually lacks `~/.local/bin`, where both CLIs install; `findCli` looks
  there too.
- `codex app-server` quits as soon as stdin closes, before answering: write the three messages
  at once, keep stdin open, and stop the process after the response with id 2.
- `communicate_utf8_async` returns only once stdout closes, even after the process is killed: a
  child of the CLI can hold it open. Give it its own cancellable and cancel that at the timeout.
- Signed out or on an API key, `claude -p /usage` still exits 0 and prints session costs; only
  the `You are currently using your subscription` first line means quotas follow.
- `agy -p /usage --output-format json` answers without an agent turn. Signed out, it prints
  `Authentication required` on stderr, then starts `xdg-open` from its own `PATH` (it ignores
  `BROWSER`) and waits: a real browser tab. The runner always puts a no-op `xdg-open`, written
  mode 0755 under `~/.cache/greenlight/no-browser/`, first in its `PATH`, and ends the process
  at the stderr line (pipes closed, then SIGTERM, like the Codex runner). Never run `agy`
  signed out without it, and run the binary, not the shell alias that adds
  `--dangerously-skip-permissions`. `communicate_utf8_async` cannot stop early, so stderr is read
  line by line and stdout to its end.

## Versions, releases, and docs

- The UUID is `greenlight@cr0ck.github.io`. Never change it casually: changing it makes users
  reinstall.
- release-please owns `CHANGELOG.md`, `package.json` `version`, and `src/metadata.json`
  `version-name`. Do not edit them by hand. `metadata.json` must not get an integer `version`:
  extensions.gnome.org sets it.
- The repository is public: never put session links, local paths, or private organization and
  repository names in commits, PR texts, docs, or test fixtures.
- Commits and PR titles use Conventional Commits. PRs are squash-merged, so the PR title is the
  commit release-please reads. `feat` bumps the minor version, `fix` the patch, and breaking
  changes the major version. `docs`, `test`, `build`, `ci`, `chore`, and `style` are hidden
  changelog sections and never trigger a release.
- release-please runs as a GitHub App (`RELEASE_APP_CLIENT_ID` variable,
  `RELEASE_APP_PRIVATE_KEY` secret), not with GITHUB_TOKEN. GitHub holds `pull_request`
  workflows on PRs opened by GITHUB_TOKEN for manual approval, and checks dispatched on the
  release branch never attach to the PR, so do not switch back.
- release-please only rewrites an open release PR when its release notes change. A CI or config
  fix merged as a hidden type (`chore`, `ci`, ...) never reaches that branch, so its checks keep
  failing on the old config. Run `gh pr update-branch <release PR>` to merge main into it.
- The gitleaks pre-commit hook only scans staged changes. CI scans the full history with a
  checksum-pinned gitleaks binary; bump its version and SHA-256 together.
- Specs follow the spec delivery process of the `sdp` Claude Code plugin, enabled in
  `.claude/settings.json`: a new feature starts with a spec PR (`sdp:spec`), and its plans ship
  as their own PRs. `docs/specs/README.md` holds the project settings the plugin reads.
- A user-visible change updates README.md and the spec that owns the behavior in the same PR. When
  it changes the menu or the preferences window, run `scripts/screenshots.sh`, look at the new
  images, and commit them; extend `scripts/screenshots/gh` rather than capturing real data.
  The README shows the menu screenshots side by side at equal widths, so `crop_menus` gives them
  one size; a new menu capture joins that call, and its `<img>` gets the same `width`.
  Source, docs, and UI strings are in English.
- A defect found outside the task at hand becomes a GitHub issue with its reproduction, not a
  wider PR.
