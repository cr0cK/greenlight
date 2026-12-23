# Changelog

All notable changes to Greenlight are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html), and release-please writes new
entries from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## [1.7.0](https://github.com/cr0cK/greenlight/compare/v1.6.0...v1.7.0) (2026-12-23)


### Added

* show every routine by default ([#107](https://github.com/cr0cK/greenlight/issues/107)) ([0ff3e06](https://github.com/cr0cK/greenlight/commit/0ff3e06c54ccaaefb14bdf3a7c15570ba0438f00))

## [1.6.0](https://github.com/cr0cK/greenlight/compare/v1.5.2...v1.6.0) (2026-12-19)


### Added

* support GNOME Shell 51 ([#100](https://github.com/cr0cK/greenlight/issues/100)) ([3edd16c](https://github.com/cr0cK/greenlight/commit/3edd16cd78fad09873ba55498e6da69db7fbc3e0))

## [1.5.2](https://github.com/cr0cK/greenlight/compare/v1.5.1...v1.5.2) (2026-12-11)


### Fixed

* read claude /usage lines that carry a "day N of 7" segment ([#96](https://github.com/cr0cK/greenlight/issues/96)) ([e798938](https://github.com/cr0cK/greenlight/commit/e79893821b8db1173f7c18d262fb2f9795252fa4))

## [1.5.1](https://github.com/cr0cK/greenlight/compare/v1.5.0...v1.5.1) (2026-11-26)


### Fixed

* end the menu's gh calls at the timeout and explain it as a network failure ([#91](https://github.com/cr0cK/greenlight/issues/91)) ([17f9d13](https://github.com/cr0cK/greenlight/commit/17f9d13c022c945bf5b9ce5df77885807d73f11c))

## [1.5.0](https://github.com/cr0cK/greenlight/compare/v1.4.0...v1.5.0) (2026-11-26)


### Added

* add custom agents to the agent quotas ([#75](https://github.com/cr0cK/greenlight/issues/75)) ([c6d4852](https://github.com/cr0cK/greenlight/commit/c6d485266509bd8e8c28645741773cc1f01fedf6))
* notify routine failures and mark them on the panel ([#71](https://github.com/cr0cK/greenlight/issues/71)) ([1d2e96b](https://github.com/cr0cK/greenlight/commit/1d2e96b6a66f45f60c05d0603a5d30d819187abf))
* run a routine now and open its logs ([#70](https://github.com/cr0cK/greenlight/issues/70)) ([846e67a](https://github.com/cr0cK/greenlight/commit/846e67ac55a2026c77a19ca72a8c1f0c032aee2d))
* show the save banner only with unsaved changes ([#67](https://github.com/cr0cK/greenlight/issues/67)) ([ca302e6](https://github.com/cr0cK/greenlight/commit/ca302e6807aa78032a020c3e620c02ac67d1de17))
* show the watched routines in the menu ([#68](https://github.com/cr0cK/greenlight/issues/68)) ([03f01fa](https://github.com/cr0cK/greenlight/commit/03f01faf34f8f7a83201c6ea1bc266da22f7d606))
* split the preferences window into tabs ([#64](https://github.com/cr0cK/greenlight/issues/64)) ([602ac99](https://github.com/cr0cK/greenlight/commit/602ac99081073bc321e08ee59c33cc6017cf288f))


### Fixed

* end gh discovery calls at the timeout when a child holds the pipe ([#86](https://github.com/cr0cK/greenlight/issues/86)) ([64c2211](https://github.com/cr0cK/greenlight/commit/64c2211379fc09aa3a513f9057a222b5c3ef6f50))
* fail the quick open lookup on a GraphQL error other than NOT_FOUND ([#85](https://github.com/cr0cK/greenlight/issues/85)) ([3286747](https://github.com/cr0cK/greenlight/commit/3286747523589cce2464e49bbe54585b21e6d9ee))
* notify when the logs terminal exits with a failure ([#82](https://github.com/cr0cK/greenlight/issues/82)) ([b7307a3](https://github.com/cr0cK/greenlight/commit/b7307a3751084f624b0fa8b17eeff213631dffaf))
* show each routine's read failure under its row ([#79](https://github.com/cr0cK/greenlight/issues/79)) ([9660477](https://github.com/cr0cK/greenlight/commit/9660477993ea786fbc9504c69a118fa8646a9138))
* show gh stderr literally in the preferences rows ([#88](https://github.com/cr0cK/greenlight/issues/88)) ([4736499](https://github.com/cr0cK/greenlight/commit/4736499dcb9f47ca8906745f92926ff56a524a28))
* stop the routine watcher from re-rendering during disable ([#80](https://github.com/cr0cK/greenlight/issues/80)) ([ab52cfc](https://github.com/cr0cK/greenlight/commit/ab52cfca02eb918d858d091fc5f928f06ffc61b8))

## [1.4.0](https://github.com/cr0cK/greenlight/compare/v1.3.0...v1.4.0) (2026-11-19)


### Added

* list quick open suggestions newest activity first ([#49](https://github.com/cr0cK/greenlight/issues/49)) ([949f0fb](https://github.com/cr0cK/greenlight/commit/949f0fb0c5b411c235fa8d241657086470a5f951))
* order the owner sections from the move buttons on the owner blocks ([#54](https://github.com/cr0cK/greenlight/issues/54)) ([86d0b00](https://github.com/cr0cK/greenlight/commit/86d0b00e2a6a29d1f9d176d559ce8ae9006b685d))
* order the owner sections of the menu from the preferences ([#52](https://github.com/cr0cK/greenlight/issues/52)) ([c7db905](https://github.com/cr0cK/greenlight/commit/c7db90511a57ec324629891c54d3ed07c7e456de))

## [1.3.0](https://github.com/cr0cK/greenlight/compare/v1.2.1...v1.3.0) (2026-11-12)


### Added

* show Antigravity's Gemini quota in the agent quotas ([#40](https://github.com/cr0cK/greenlight/issues/40)) ([13c3a27](https://github.com/cr0cK/greenlight/commit/13c3a27a1bd4bd794738af5b85c85a60a07dd5f9))
* show Claude and Codex quota gauges in the menu ([#35](https://github.com/cr0cK/greenlight/issues/35)) ([56fea32](https://github.com/cr0cK/greenlight/commit/56fea32567fa2db36cb6dcc2a8bb4c65cb49ad3f))


### Fixed

* recognize agy authentication errors by their failure phrases ([#43](https://github.com/cr0cK/greenlight/issues/43)) ([f7e786e](https://github.com/cr0cK/greenlight/commit/f7e786e0cf168d7fd9e268b2d1ff451c15e6766b))

## [1.2.1](https://github.com/cr0cK/greenlight/compare/v1.2.0...v1.2.1) (2026-11-03)


### Fixed

* show gh's own message when a refresh fails ([#30](https://github.com/cr0cK/greenlight/issues/30)) ([aec9197](https://github.com/cr0cK/greenlight/commit/aec919768526bc1bd7ad1b5673bd758c97d5f777))
* support GNOME Shell 50 ([#33](https://github.com/cr0cK/greenlight/issues/33)) ([1a6d475](https://github.com/cr0cK/greenlight/commit/1a6d475615b455e568bcd46c950868e93b89c989))

## [1.2.0](https://github.com/cr0cK/greenlight/compare/v1.1.0...v1.2.0) (2026-10-17)


### Added

* explain gh errors and missing owners under Refresh now ([#24](https://github.com/cr0cK/greenlight/issues/24)) ([57da40d](https://github.com/cr0cK/greenlight/commit/57da40d04dd860a3cae19a4ace3b1c768db790ee))
* give each owner its own block with discover, mode, and repositories ([#27](https://github.com/cr0cK/greenlight/issues/27)) ([2f45cde](https://github.com/cr0cK/greenlight/commit/2f45cde7ac5ec4ecf7b745391b4ff2a3ae10457d))
* open list previews on click instead of hover ([#22](https://github.com/cr0cK/greenlight/issues/22)) ([e09a79d](https://github.com/cr0cK/greenlight/commit/e09a79d2813a493d0f82494592cda4da09ccc2e7))
* show pull request labels ([#18](https://github.com/cr0cK/greenlight/issues/18)) ([664cf99](https://github.com/cr0cK/greenlight/commit/664cf9968b0639b72868feb77942f00b0b1d8e02))
* watch all repositories of an owner except a few ([#20](https://github.com/cr0cK/greenlight/issues/20)) ([1d94ec7](https://github.com/cr0cK/greenlight/commit/1d94ec71df542ad085379a8dfa57d58f00f9d49e))


### Fixed

* keep a paused duplicate owner from widening an enabled one ([#28](https://github.com/cr0cK/greenlight/issues/28)) ([f0f11da](https://github.com/cr0cK/greenlight/commit/f0f11da3e6f4ed7846566f7db1d8402957354411))
* keep repository selections and the cursor right in edge cases ([#23](https://github.com/cr0cK/greenlight/issues/23)) ([6bfe94c](https://github.com/cr0cK/greenlight/commit/6bfe94ce195a17d71e6ba087df7a5bcc16789120))

## [1.1.0](https://github.com/cr0cK/greenlight/compare/v1.0.2...v1.1.0) (2026-10-12)


### Added

* show the installed version in the preferences ([#14](https://github.com/cr0cK/greenlight/issues/14)) ([1baed4a](https://github.com/cr0cK/greenlight/commit/1baed4a654d7afa7b9830325270a6cf0c06ccb19))

## [1.0.2](https://github.com/cr0cK/greenlight/compare/v1.0.1...v1.0.2) (2026-10-11)


### Changed

* drop dead code ahead of the extensions.gnome.org review ([#11](https://github.com/cr0cK/greenlight/issues/11)) ([a1790fa](https://github.com/cr0cK/greenlight/commit/a1790fadbc164a4d9463d2611a707bc69d71603e))

## [1.0.1](https://github.com/cr0cK/greenlight/compare/v1.0.0...v1.0.1) (2026-10-11)


### Fixed

* dim the repository and author on pull request rows ([#6](https://github.com/cr0cK/greenlight/issues/6)) ([b425700](https://github.com/cr0cK/greenlight/commit/b425700938172248d6c4e4d581947548e3ba99f9))

## [1.0.0](https://github.com/cr0cK/greenlight/releases/tag/v1.0.0) (2026-10-10)

First public release. BabysitPR is now Greenlight.

### Changed

- The extension is named Greenlight, with the UUID `greenlight@cr0ck.github.io` and the GSettings
  schema `org.gnome.shell.extensions.greenlight`. Preferences from pre-release BabysitPR builds
  are not migrated.
- Released under the MIT license, with release-please managing versions and this changelog.

## Pre-release history (BabysitPR)

## 0.5.0 (2026-10-10)

### Added

- Quick open field in the menu to open an issue or pull request of a watched repository by
  number, with a configurable keyboard shortcut (Super+Shift+G by default). With a number, it
  lists only the repositories where that issue or pull request exists.
- Inline preview of the highlighted issue or pull request: state, author, branches, a CI bar with
  failed check names, and its description rendered as GitHub-flavored Markdown. The preview
  scrolls, opens the issue or pull request on click, and opens links clicked inside it.
- Hover previews for listed pull requests, after a configurable delay (1.5 seconds by default,
  0 to disable).

### Changed

- The pull request list scrolls inside the menu, so long lists no longer run off the screen.
- gh calls can run concurrently, each with its own timeout, so previews never interrupt a refresh.

### Fixed

- Pull requests from archived repositories are excluded from every search scope.
- Migrating v0.2 or v0.3 settings no longer leaves the settings object in delay-apply mode,
  which silently dropped every later write (notification cache, quick open history) on reload.

## 0.4.0 (2026-09-24)

### Added

- Discovery for the authenticated GitHub account and its organization memberships, with manual
  public-owner entry.
- Independent all-repository or selected-repository scopes for each enabled owner.
- Pull request sections grouped by owner, with compact review and CI badges.

### Changed

- Owners and selected repositories are queried in separate bounded `gh search prs` commands,
  then merged into the newest 30 results.
- Search scopes are no longer tied to a single organization or repository.

## 0.3.0 (2026-09-24)

### Added

- Multi-select repository filtering populated with `gh repo list` for a configurable organization
  or account.
- A single Save preferences button for repository, author, and refresh settings.
- A bundled neutral pull request icon in the GNOME panel.

### Changed

- Repository and author filters apply together when preferences are saved.
- Repository searches inspect up to the 1,000 most recently updated open pull requests for the
  selected owner.

## 0.2.0 (2026-09-24)

### Added

- Author filtering, newest-first sorting, and per-PR author, review, and CI summaries.

## 0.1.0 (2026-09-23)

### Added

- Initial GNOME Shell extension for monitoring authored open pull requests.
- Panel menu with check status, check count, and browser links.
- Desktop notifications for new green check runs.
- Configurable refresh interval and local notification-state cache.
