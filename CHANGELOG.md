# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- A level's time starts again when a death starts the level from its beginning; after a
  checkpoint it goes on from the time the checkpoint was reached at (the deaths of the run
  stay counted either way).
- On high-resolution screens (Retina) the window is drawn at the screen's own pixels: the
  picture and the texts are sharper, and whole-multiple scaling has finer steps.

## [0.2.1] - 2026-11-23

Built with [ouro-framework](https://github.com/metalsnake-classic-mac-ports/ouro-framework)
0.1.0, as 0.2.0.

### Added

- A ready-made Windows version (x64): `ouro-scout-windows-x64.zip` on the release page,
  with the 0.2.0 release as the first.
- Homebrew installs ready-made on Linux on ARM64 too.
- Scaling can be off: "Original size" shows the picture at its size in the middle of the
  window or the screen.
- `OURO_PREFS=<folder>` keeps the settings, records and the kept game in that folder
  instead of the usual one (for tests or a fresh start).

### Removed

- Settings are no longer taken over from the settings folder's old name `S.C.Out`
  (before October 2026); the game starts with its defaults there.

## [0.2.0] - 2026-11-20

Built with [ouro-framework](https://github.com/metalsnake-classic-mac-ports/ouro-framework)
0.1.0, the screens shared by all Ouro ports; building from source needs it next to
the port (see the README).

### Added

- A level selection: every level with its name, a preview and your best, first and
  latest time.
- Continue: quitting keeps the game, the menu offers to play on.
- Rewind: Backspace shows a timeline of snapshots (one every 5 seconds) to play on from.
- Options: scaling by whole multiples or filling the window.

### Changed

- The menus are the pages shared by all Ouro ports, in S.C.Out's look.
- Dying costs no lives and there is no game over; the level screen counts your deaths.
- No passwords: the level screen names the level; the cheat NOWALL is typed on the main
  menu.

## [0.1.1] - 2026-11-07

### Changed

- The code is under the GNU General Public License, version 3 or later. This release
  replaces 0.1.0, which was withdrawn because it named the MIT license by mistake (in its
  package metadata and on the website); otherwise the game is the same.

[Unreleased]: https://github.com/metalsnake-classic-mac-ports/Ouro-S.C.Out/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/metalsnake-classic-mac-ports/Ouro-S.C.Out/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/metalsnake-classic-mac-ports/Ouro-S.C.Out/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/metalsnake-classic-mac-ports/Ouro-S.C.Out/releases/tag/v0.1.1
