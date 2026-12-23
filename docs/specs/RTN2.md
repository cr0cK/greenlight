---
code: RTN2
status: active
version: v1.7
created: 2026-12-23
builds-on: RTN, TAB
replaces:
  - "RTN §Scope: nothing watched by default (kept: what a routine is, D-Bus only, the one write, systemd's history)"
  - "RTN §Reading systemd: which timers are taken, and when the connection opens and closes (kept: the rest)"
  - "RTN §Updates: which signals count and what a read covers (kept: the throttle, the owner changes, the polling fallback, failed reads)"
  - "RTN §Preferences: the groups, what a switch means, and the stored setting (kept: the rows' texts, the single read, the read error)"
  - "RTN §Menu: when the section shows, its order, `Reading systemd…`, and `No watched routine is loaded by systemd.` (kept: the rest)"
  - "RTN §Failure notifications: when a routine's baseline starts and ends (kept: the rest)"
  - "RTN §Out of scope: a setting to turn the failure notifications or the dot off (kept: the rest)"
  - "TAB §Tabs: what the Routines tab holds (kept: the other tabs)"
  - "TAB §Unsaved changes: the setting of the Routines tab (kept: the rest)"
tracking: "#105"
---

# Greenlight — RTN2 specification

RTN2 shows every routine by default and lets the user hide the ones they do not want. Under RTN a
routine appears only after its switch is turned on, so the timer most likely to be missed, the
one just created and forgotten, can fail for weeks with no row, no notification, and no red dot.
RTN2 builds on RTN and TAB, whose rules all still apply except the parts its front matter lists in
`replaces`. Where RTN, TAB, or PRM says *watched routine*, read *shown routine*, as defined below.

## Shown routines

- A **routine** is, as in RTN, a timer unit of the user's systemd instance that activates a
  `.service` unit. Greenlight takes the timers `ListUnitsByPatterns([], ['*.timer'])` returns with
  the load state `loaded`, active or not.
- A routine is **shown** unless the user has hidden it. A shown routine has everything a watched
  one has under RTN: its row, **Run now**, **View logs**, its failure notifications, and its part
  in the red dot.
- A **hidden** routine has none of these. Outside the preferences window, Greenlight drops it from
  systemd's list by name, before any read of its properties and without listening to it. A service
  it shares with a shown routine is still read for that one.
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
- A timer that appears while Greenlight runs has its row once the next read completes, without
  opening the preferences or reloading the extension: within 2 seconds when systemd answers
  promptly, or at the next poll under RTN's polling fallback.
- A timer that systemd no longer lists loses its row at the next read.
- Hiding a routine removes its row, its lines, and its part in the dot at once, without waiting
  for a read. A reply already on its way brings none of them back. Un-hiding one reads the timers
  again.
- A transient timer (`systemd-run --user --on-active=…`) is a routine like any other for as long
  as systemd lists it. One that comes and goes between two reads is never seen.
- A row that goes takes its lines with it, and forgets its **Run now**: the job goes on in systemd,
  and its late answer adds nothing to a row that comes back under the same name, whose **Run now**
  follows the state it shows, as in RTN.

## Failure notifications

- RTN's rules apply to every shown routine. In particular, the first successful read of a routine
  is a quiet baseline when the extension starts, when **Show routines** is turned on, when the
  routine is un-hidden, and when a timer appears for the first time: a failure that is already
  there shows its row and the dot, and does not notify. The next failed run does.
- A timer that systemd unloads and lists again keeps its baseline: a failed run that is newer than
  the last one read notifies. Greenlight forgets the baseline when the routine is hidden, when
  **Show routines** is turned off, or when the extension stops. So a run that failed while
  **Show routines** was off does not notify when it is turned on again.
- A run already notified does not notify again, whatever is hidden, shown, or turned off and on
  in between, until the extension stops.
- A run two shown timers share notifies once, as in RTN: under the first name, in plain name order
  whatever the menu's order, among the timers whose read first shows it after their baseline.
- Hiding a routine, or turning **Show routines** off, stops later notifications. One already
  delivered stays, and still opens the logs.

## Menu

- The **Routines** section shows when **Show routines** is on and it has something to say: at
  least one row, or a line under its heading. So it is absent when systemd lists no timer, and
  when every routine is hidden.
- Until the first read answers or fails, the section is absent: RTN's `Reading systemd…` line is
  gone, so the section does not flash on a computer without routines. RTN's `No watched routine is
  loaded by systemd.` line is gone too.
- When systemd's bus name has no owner, the section shows only if at least one row is left: the
  rows are dimmed under `systemd is not running`, as in RTN. Without a row, it is absent: a computer
  without a systemd user instance has no routine.
- A connection to the bus that closes unexpectedly is a failed read as a whole, not a missing
  owner, even when GIO reports the name as vanished too. While the connection is open, a missing
  owner wins over the error of an earlier read.
- A first read that fails for any other reason shows the heading and `Could not read systemd:
  <cause>`. A shown timer whose own first read fails shows `Could not read <name>: <cause>` under
  the heading. Both are RTN's rules.
- **Order**: the **Failed** routines come first, then the others, each group sorted by name. A
  stale row counts with the state it shows.
- While the menu is open, a routine keeps the group it had when the menu opened, so a change of
  state never moves a row under the pointer, or away from the user who just pressed its **Run
  now**. A routine that appears or comes back while the menu is open joins the group of its state;
  that, or a row that goes, can move the others. The groups are computed again when the menu opens.
- The rest of the section is RTN's: the scroll area as tall as six single-line rows, the
  separators, the keyboard focus, and hiding while quick open has text. The area is at its
  top each time the menu opens. A read then keeps its scroll position, as far as the rows left
  allow and as keeping the focused button in view requires.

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
- A hidden timer that is not among the routines read (systemd does not list it, or lists it with
  another load state than `loaded`) keeps a row, its switch off, subtitled `Not loaded by
  systemd`, so it can be un-hidden. Once un-hidden and saved, it has no row the next time the
  window opens, unless systemd lists it.
- With no timer listed, the row `No systemd user timers` shows, as in RTN, after the rows of the
  hidden timers if any.
- When systemd could not be read, the row `Could not read systemd timers` shows, as in RTN, then
  one row per hidden timer, its switch off, subtitled `Stored; not read from systemd`.
- A timer that is neither hidden nor in that one read has no row in the window, and a save leaves
  it shown.

### Unsaved changes

- The **Routines** tab has two settings under TAB: **Show routines**, and the set of hidden
  timers. Their baselines are the stored `routines-enabled` and `hidden-routines`. The tab has
  unsaved changes when either differs, the set being compared whatever its order.
- The hidden set is the timers whose switch is off. While the read is still running, it is the
  stored one, so saving another tab, or **Show routines** alone, keeps `hidden-routines` as stored.
- A save writes only the setting that changed, as TAB says, or both in one batch. The extension
  reads both each time either changes.

## Out of scope

- A pattern or a rule that hides several timers at once, such as every timer of the distribution.
- A setting to hide a routine from the menu but keep its notifications, or the reverse.
- A setting to turn the failure notifications or the dot off while the rows stay: only **Show
  routines** and hiding a routine turn them off, with the rows.
- Hiding a routine from its row in the menu.
- A timer file that is not loaded: a disabled timer nothing refers to, or one whose file systemd
  refuses (load state `bad-setting` or `error`), has no row.
- The rest of RTN's own out of scope stands.

## Plans

### RTN2-P1: every routine by default

- **Scope**: the whole spec. The PR closes issue #104. It also updates the
  README's Routines section, feature line, and preferences steps. The specs RTN2 replaces parts of
  stay as they are until RTN2 is `done`.
- **Temporary restrictions**: none.
- **Acceptance**:
  - Unit tests (`node --test`):
    - reading `hidden-routines`: sorted, each once, anything that is not a `.timer` dropped;
    - which manager signals count: a new `.timer`, a hidden one, the service of a shown routine,
      and another unit;
    - the order: failed first, by name in each group, a stale failed row; with the menu open, a
      routine that fails or recovers keeps its group, and a new one joins the group of its state;
    - whether the section shows: before the first read, with no routine, with every routine
      hidden, without an owner with and without a row left, and with a failed first read;
    - the line under the heading, with and without a row left: a closed connection whose name
      vanished too gives the read error, and an owner lost after a failed read gives RTN's missing
      owner;
    - which entries of systemd's list are read: loaded and inactive, another load state, hidden;
    - failures: a timer that appears already failed does not notify, and its next failed run does;
      a timer unloaded and listed again with a newer failed run notifies; one hidden, then
      un-hidden, starts from a quiet baseline, and so do all after **Show routines** is turned off
      and on, a run that failed meanwhile included; a run already notified never notifies twice;
    - `planChanges`: each of the two settings alone, both, neither, and a read still running.
  - In the headless GNOME Shell, against the systemd mock, with default settings:
    - every mock timer has a row, the failed one first, and the dot shows;
    - a timer added to the mock while the shell runs gets its row within 2 seconds; when it is
      added already failed, no notification shows; its next failed run notifies;
    - a timer removed from the mock loses its row;
    - with the menu closed, a timer added after a read that found none, and one added after every
      routine was hidden, each get a row; the first again with `Subscribe()` refused, at the next
      poll;
    - the mock's call log shows no property read of a hidden timer;
    - with a `GetUnit` reply held, hiding the failed timer removes its row, its lines, and the dot
      before the reply is released, and none comes back after; the same with **Show routines** off;
    - hiding the failed timer through the preferences' save removes its row and the dot; un-hiding
      it brings them back without a notification;
    - turning **Show routines** off removes the section and the dot, and the mock then sees
      Greenlight's connection leave the bus; turning it on brings them back;
    - with no timer, and with no owner for systemd's name since the start, no section and no
      doubled separator show;
    - with eight timers, one failed and last by name, the failed row is visible without scrolling,
      **Preferences…** stays in view on a 1280×600 monitor, a read keeps the scroll position, both
      with no button focused and with a button of the last row focused, and reopening the menu
      starts at the top;
    - **Run now** on the failed row, with the menu open, leaves the row in place while it runs and
      after it succeeds; at the next opening the row is back in name order.
    - with a stored hidden timer and the preferences' list reply held, saving **Show routines** alone
      keeps `hidden-routines`; once released, the rows are insensitive while the switch is off, and
      no banner shows; the same with a failed read.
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
    today. It takes what is hidden instead, and an unloaded timer stays known. Turning **Show
    routines** off needs its own call, which clears the baselines and the runs seen but keeps the
    runs notified. `headingLines` loses
    two lines; `normalizeWatched` and `sameWatched` serve the hidden list, under names that say so.
    The preferences keep `sortRoutines`; the menu's order is a new pure function that takes the
    groups fixed when the menu opened.
  - `src/extension.js`: listen to `changed::routines-enabled` and `changed::hidden-routines` with
    one handler that reads both keys. `_updateSectionVisibility()` already handles the separators.
  - `src/changes.js` adds the two keys under `ROUTINES_TAB`. The rows of a failed read still give
    the hidden set, since they list every stored timer.
  - `scripts/screenshots/systemd-mock` already adds and removes a timer on request (`add`,
    `remove`), with `UnitNew` and `UnitRemoved`. It does not log property reads yet, and lists
    every timer as `loaded`.
  - `headingLines` tests `noOwner` before `error` today, and a closed connection must win. Swapping
    the two tests is wrong: losing the owner does not clear `error`, so the error of an earlier read
    would hide the missing owner. The watcher needs to tell a closed connection from a failed read.
  - `_renderRoutines()` rebuilds the rows, then gives the focus back to the new button, whose
    `key-focus-in` scrolls to an item that may have no allocation yet: the list could jump at each
    read. Check it first in the headless GNOME Shell.
