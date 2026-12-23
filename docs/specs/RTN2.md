---
code: RTN2
status: draft
version: v1.7
created: 2026-12-23
builds-on: RTN
tracking: "#105"
---

# Greenlight — RTN2 specification

RTN2 shows every routine by default and lets the user hide the ones they do not want. Under RTN a
routine appears only after its switch is turned on, so the timer most likely to be missed, the
one just created and forgotten, can fail for weeks with no row, no notification, and no red dot.
RTN2 builds on RTN, whose rules all still apply except the ones it replaces: which routines are
watched (**Scope**), when the connection to systemd is open and which signals count (**Reading
systemd**, **Updates**), the **Routines** tab's switches and stored setting (**Preferences**), when
the menu section shows, its order, and two of its lines (**Menu**). It also changes TAB's setting
of the **Routines** tab. Where RTN says *watched routine*, read *shown routine*, as defined below.

## Shown routines

- A **routine** is, as in RTN, a timer unit of the user's systemd instance that activates a
  `.service` unit. Greenlight takes the timers `ListUnitsByPatterns([], ['*.timer'])` returns with
  the load state `loaded`, active or not.
- A routine is **shown** unless the user has hidden it. A shown routine has everything a watched
  one has under RTN: its row, **Run now**, **View logs**, its failure notifications, and its part
  in the red dot.
- A **hidden** routine has none of these, and Greenlight reads nothing about it outside the
  preferences window: it is dropped from the list by name, before its properties are read.
- Timers shipped by the distribution (`systemd-tmpfiles-clean.timer`, `grub-boot-success.timer`)
  follow the same rule as the user's own: shown until hidden.
- A timer is hidden by its unit name. The choice stays when the timer is unloaded, deleted, or
  created again under the same name.
- **Show routines**, a general switch, is on by default. While it is off, there is no **Routines**
  section, no failure notification, and no red dot, and Greenlight makes no systemd call outside
  the preferences window. The hidden routines stay stored.

## Storage

- `routines-enabled` (boolean, default `true`) holds **Show routines**.
- `hidden-routines` (list of strings, default empty) holds the unit names of the hidden timers
  (`grub-boot-success.timer`), sorted, each once. Reading it drops anything that does not end with
  `.timer`.
- `watched-routines` leaves the schema. A stored value is not converted: a timer it lists is shown
  anyway, and one it does not list was either unwanted or never seen, which it cannot tell apart.
  After the update every routine shows, and the user hides the ones they do not want. The README
  says so.

## Updates

- While **Show routines** is on, Greenlight keeps its own connection to the session bus and its
  `Subscribe()`, as RTN describes, even when no routine is shown: that is how it learns of a new
  one. The connection closes when **Show routines** is turned off or the extension is disabled.
- Each read lists every timer again, then reads the properties of the shown ones and of their
  services. The list is part of every read, so a timer that appears or leaves needs no other step.
- Of the manager's signals, these count and lead to a read, at most once per second as in RTN:
  - `UnitNew` and `UnitRemoved` of any `.timer` unit that is not hidden, or of the service of a
    shown routine;
  - `JobRemoved` of a shown routine's timer or service;
  - `Reloading`, always.
- A timer that appears while Greenlight runs has its row within 2 seconds, or within 30 seconds
  under RTN's polling fallback, without opening the preferences or reloading the extension.
- A timer that systemd no longer lists loses its row at the next read.
- Hiding a routine removes its row, its lines, and its part in the dot at once, without waiting
  for a read. A reply already on its way brings none of them back. Un-hiding one reads the timers
  again.
- A transient timer (`systemd-run --user --on-active=…`) is a routine like any other for as long
  as systemd lists it.

## Failure notifications

- RTN's rules apply to every shown routine. In particular, the first successful read of a routine
  is a quiet baseline when the extension starts, when **Show routines** is turned on, when the
  routine is un-hidden, and when a timer appears for the first time: a failure that is already
  there shows its row and the dot, and does not notify. The next failed run does.
- A timer that systemd unloads and lists again keeps its baseline: a failed run that is newer than
  the last one read notifies. Greenlight forgets the baseline when the routine is hidden, when
  **Show routines** is turned off, or when the extension stops.
- A run already notified does not notify again, whatever is hidden, shown, or turned off and on
  in between, until the extension stops.

## Menu

- The **Routines** section shows when **Show routines** is on and it has something to say: at
  least one row, or a line under its heading. So it is absent when systemd lists no timer, and
  when every routine is hidden.
- Until the first read answers or fails, the section is absent: RTN's `Reading systemd…` line is
  gone, so the section does not flash on a computer without routines. RTN's `No watched routine is
  loaded by systemd.` line is gone too.
- When systemd's bus name has no owner and Greenlight has read no routine since the connection
  opened, the section is absent: a computer without a systemd user instance has no routine. Once
  a routine has a row, losing the name dims the rows under `systemd is not running`, as in RTN.
- A first read that fails for any other reason shows the heading and `Could not read systemd:
  <cause>`. A shown timer whose own first read fails shows `Could not read <name>: <cause>` under
  the heading. Both are RTN's rules.
- **Order**: the **Failed** routines come first, then the others, each group sorted by name. A
  stale row counts with the state it shows.
- While the menu is open, a routine keeps the group it had when the menu opened, so a row does not
  move under the pointer, or away from the user who just pressed its **Run now**. A routine that
  appears while the menu is open joins the group of its state. The groups are computed again when
  the menu opens.
- The rest of the section is RTN's: the scroll area as tall as six single-line rows, the
  separators, the keyboard focus, and hiding while quick open has text. A read keeps the scroll
  position of the area.

## Preferences

- The **Routines** tab holds two groups.
- The first, **Routines**, is described `Show your systemd user timers in the menu. Greenlight
  reads them from systemd and never changes a unit.` It holds one switch row, **Show routines**.
- The second, **Timers**, is described `Every timer shows unless you turn it off here. A hidden
  timer has no row, no notification, and no red dot.` It holds one switch row per timer, sorted by
  name whatever its state, with RTN's title and subtitle. A switch on means shown.
- While the **Show routines** switch is off, the rows of **Timers** are insensitive and keep their
  positions.
- The timers are read once when the window opens, as in RTN, whether **Show routines** is on or
  off, with the row `Reading systemd timers…` meanwhile.
- A hidden timer that systemd does not list keeps a row, its switch off, subtitled `Not loaded by
  systemd`, so it can be un-hidden. Once un-hidden and saved, it has no row the next time the
  window opens, unless systemd lists it.
- With no timer listed, the row `No systemd user timers` shows, as in RTN, after the rows of the
  hidden timers if any.
- When systemd could not be read, the row `Could not read systemd timers` shows, as in RTN, then
  one row per hidden timer, its switch off, subtitled `Stored; not read from systemd`.
- A timer that appears while the window is open has no row in it, and a save leaves it shown.

### Unsaved changes

- The **Routines** tab has two settings under TAB: **Show routines**, and the set of hidden
  timers. Their baselines are the stored `routines-enabled` and `hidden-routines`. The tab has
  unsaved changes when either differs, the set being compared whatever its order.
- The hidden set is the timers whose switch is off. While the read is still running, it is the
  stored one, so saving another tab, or **Show routines** alone, keeps `hidden-routines` as stored.
- A save writes both settings in one batch, and the extension acts on the pair, never on one of
  them alone.

## Out of scope

- A pattern or a rule that hides several timers at once, such as every timer of the distribution.
- A setting to hide a routine from the menu but keep its notifications, or the reverse.
- Hiding a routine from its row in the menu.
- A timer file that is not loaded: a disabled timer nothing refers to, or one whose file systemd
  refuses (load state `bad-setting` or `error`), has no row.
- RTN's own out of scope stands.

## Plans

### RTN2-P1: every routine by default

- **Scope**: the whole spec. The PR closes issue #104. It also rewrites the rules RTN2 replaces, in
  RTN (**Scope**, **Reading systemd**, **Updates**, **Preferences**, **Menu**, **Failure
  notifications**, **Panel indicator**), TAB (the **Routines** tab's content and its unsaved
  changes), and PRM (the panel dot's wording), each with `v1.7` in `amended`, and the README's
  Routines section, feature line, and preferences steps.
- **Temporary restrictions**: none.
- **Acceptance**:
  - Unit tests (`node --test`):
    - reading `hidden-routines`: sorted, each once, anything that is not a `.timer` dropped;
    - which manager signals count: a new `.timer`, a hidden one, the service of a shown routine,
      and another unit;
    - the order: failed first, by name in each group, a stale failed row; with the menu open, a
      routine that fails or recovers keeps its group, and a new one joins the group of its state;
    - whether the section shows: before the first read, with no routine, with every routine
      hidden, without an owner before and after a routine was read, and with a failed first read;
    - failures: a timer that appears already failed does not notify, and its next failed run does;
      a timer unloaded and listed again with a newer failed run notifies; one hidden, then
      un-hidden, starts from a quiet baseline; a run already notified never notifies twice;
    - `planChanges`: each of the two settings alone, both, neither, and a read still running.
  - In the headless GNOME Shell, against the systemd mock, with default settings:
    - every mock timer has a row, the failed one first, and the dot shows;
    - a timer added to the mock while the shell runs gets its row within 2 seconds; when it is
      added already failed, no notification shows; its next failed run notifies;
    - a timer removed from the mock loses its row;
    - hiding the failed timer through the preferences' save removes its row and the dot; un-hiding
      it brings them back without a notification;
    - turning **Show routines** off removes the section and the dot, and the mock then sees
      Greenlight's connection leave the bus; turning it on brings them back;
    - with no timer, and with no owner for systemd's name since the start, no section and no
      doubled separator show;
    - with eight timers, one failed and last by name, the failed row is visible without scrolling,
      **Preferences…** stays in view on a 1280×600 monitor, and a read keeps the scroll position;
    - **Run now** on the failed row, with the menu open, leaves the row in place while it runs and
      after it succeeds; at the next opening the row is back in name order.
    Screenshots, and no `JS ERROR` or `JS WARNING` in the log.
  - `scripts/screenshots.sh` runs with default routine settings except one hidden timer;
    `menu.png` shows the failed routine first, and `preferences-routines.png` both groups.
  - `npm run lint` and `make check` pass.
- **Technical notes**:
  - Checked on systemd 262: starting a new timer emits `UnitNew` with the timer's name, and
    `ListUnitsByPatterns` returns it at once. Asking for the status of a disabled timer
    (`systemctl --user status`) emits `UnitNew` and `UnitRemoved` too, but the timer is never
    listed: the read those signals cause finds nothing new.
  - `src/systemd.js`: `RoutineWatcher.setWatched(units)` becomes one call that takes the pair
    `{enabled, hidden}`. `_read()` passes the pattern `*.timer`; `readTimers` takes a filter on the
    list's entries (unit name and load state), applied before `readUnit`. `_apply()` no longer
    compares with a list of patterns. `start()` and the job waits are unchanged.
  - `src/routines.js`: `FailureTracker.observe(routines, watched)` prunes by the watched list
    today. It takes what is hidden instead, and an unloaded timer stays known. `headingLines` loses
    two lines; `normalizeWatched` and `sameWatched` serve the hidden list, under names that say so.
    The preferences keep `sortRoutines`; the menu's order is a new pure function that takes the
    groups fixed when the menu opened.
  - `src/extension.js`: listen to `changed::routines-enabled` and `changed::hidden-routines` with
    one handler that reads both keys. `_updateSectionVisibility()` already handles the separators.
  - `src/changes.js` adds the two keys under `ROUTINES_TAB`. The rows of a failed read still give
    the hidden set, since they list every stored timer.
  - `scripts/screenshots/systemd-mock` already adds and removes a timer on request (`add`,
    `remove`), with `UnitNew` and `UnitRemoved`.
