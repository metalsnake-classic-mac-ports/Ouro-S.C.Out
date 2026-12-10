# <img src="docs/player.png" alt="" width="32" height="32"> S.C.Out
Arcade and strategy game by Atreid Concept, published by Kalisto; the Mac version
is from 1993 ([Wikipedia](http://en.wikipedia.org/wiki/S.C.OUT)).
Website: https://metalsnake-classic-mac-ports.github.io/Ouro-S.C.Out/

![Level 68 of S.C.Out in Ouro S.C.Out](docs/screenshot.png)

## About this project
Ouro S.C.Out: a new implementation of S.C.Out in Rust, for macOS, Windows and Linux.
The game data comes from the original Mac version (1993):
`ouro-scout-extract` converts the original disk image `SCOUT_1_4.dsk` into a
data pack, `data/ouro-scout-data.zip` (PNG, WAV, FLAC and text), which is
built into the game. The gameplay should stay as close to the original as possible,
with optional modern extensions.

Part of *MetalSnake's Classic Mac Ports*; "Ouro" (from Ouroboros) is the
name these ports share.

Work in progress, see [TODO.md](TODO.md).

## Installing
With [Homebrew](https://brew.sh) (macOS, Linux on x86-64 and ARM64):

    brew install metalsnake-classic-mac-ports/games/ouro-scout
    ouro-scout

On Windows (10 or newer, x64), download `ouro-scout-windows-x64.zip` from the
[latest release](https://github.com/metalsnake-classic-mac-ports/Ouro-S.C.Out/releases/latest), unpack it and start
`ouro-scout.exe`. It is not signed: the first time, Windows asks you to confirm
(More info, Run anyway).

## Playing
`ouro-scout` shows the logo, the title and the menu: Continue, New Game,
Levels, Options, About and Quit.

As in every Ouro port:
- Dying costs no lives; the level screen counts your deaths.
- The level selection starts any level and shows your best, first and latest
  time.
- Quitting keeps the game for Continue.
- Backspace rewinds: the last snapshots (one every 5 seconds) form a timeline
  to play on from.

Keys (the game keys can be changed in Options → Keys):

| Key | Action |
|---|---|
| Arrow keys | Move |
| Return | Take, drop or swap an object; use a teleporter |
| Space | Fire a missile |
| Esc | Self destruct (as in the original) |
| Backspace | Rewind: the timeline of snapshots |
| Command P (Ctrl P) | Pause and open the menu |
| Command Q (Ctrl Q) | Quit |
| F11, Command F (Ctrl F) | Full screen |

The game pauses when its window loses the focus.

### Options and files
The options set the keys, the sound, the scaling and full screen. They are
saved in SDL's preference folder (macOS:
`~/Library/Application Support/Ouro S.C.Out`), together with the records and
the kept game. `OURO_PREFS=<folder>` keeps all of them in another folder
instead, for tests or a fresh start.

The game data is built into the program. A data pack given on the command
line, in `SCOUT_DATA`, or as `ouro-scout-data.zip` beside the program or in
the current folder replaces it.

## Building
You need Rust (via [rustup](https://rustup.rs)) and SDL3
(macOS: `brew install sdl3`). The port takes the screens shared by all
Ouro ports from [ouro-framework](https://github.com/metalsnake-classic-mac-ports/ouro-framework),
which must sit next to it:

    git clone https://github.com/metalsnake-classic-mac-ports/ouro-framework
    git clone https://github.com/metalsnake-classic-mac-ports/Ouro-S.C.Out
    cd Ouro-S.C.Out
    cargo test
    cargo run --release -p scout

Without Homebrew (older Macs, Linux, Windows) Cargo can build SDL3 itself and
link it into the game; it needs CMake and a C compiler (on Linux also the
development files of X11/Wayland, ALSA/PulseAudio/PipeWire; the website lists
the packages):

    cargo run --release -p scout --features sdl3/build-from-source-static

For development:
- `--dev` adds keys: N / P next / previous level, R restart, Tab level map,
  F1 palette.
- `ouro-scout DATA --export LEVEL out.bmp [screen|map|level] [PALETTE]` writes
  a level as an image, `ouro-scout DATA --export-menu PAGE out.bmp` a menu
  page.
- `ouro-scout-extract [OPTIONS] [DISK] OUT_DIR` (crate `scout-original`)
  exports graphics (PNG, single and/or sheets), sounds (WAV), the music and
  its unused earlier version (ProTracker `.mod` and WAV), levels (text and/or
  pictures of the whole level), level codes and the palette as the game reads
  them, and the data pack `ouro-scout-data.zip` (`--only pack`: everything
  the game needs in ordinary formats; the music rendered with the bugs of the
  original player fixed, or with `--music original` as the original plays
  it); `--help` lists the options. Install it with
  `cargo install --path crates/scout-original`; with `SCOUT_DISK` set to the
  disk image it works from any folder, e.g.
  `ouro-scout-extract --only level-images ~/scout-levels`

The tests that need the original disk (crate `scout-original`) look for it at
`re/work/SCOUT_1_4.dsk` and are skipped without it.

## Folders
- `crates/scout-core/`: game model and simulation, no I/O
- `crates/scout-data/`: the game data and the data pack the game reads
- `crates/scout-original/`: reads the original (HFS disk image, resource fork,
  LZRW1-A, PICT, palettes, sounds, the music player of CODE 10), writes the
  data pack; the tool `ouro-scout-extract` and the tests against the original
- `crates/scout/`: the SDL3 frontend
- `data/ouro-scout-data.zip`: the game data, made with
  `ouro-scout-extract --only pack re/work/SCOUT_1_4.dsk data`
- `CHANGELOG.md`: what changed in each version; `TODO.md`: what is still to do
- `NOTES.md`: how the original works, from the analysis of its 68k code
- `BUGS.md`: bugs and oddities of the original and how the rewrite
  treats them
- `re/tools/`: tools to read and unpack the resources of the original game

## Credits
S.C.Out © 1992 Atreid Concept, published by Kalisto. Program: Mathieu
Marciacq; Mac version: Fabrice Armisen; graphics: Stephan Renaudin; sound
effects: Olivier Bailly-Maître; music: Fred Motte; compression: Ross
Williams (LZRW1-A). The game data in `data/` is theirs; this project is not
affiliated with them.

Paul Mercat's C++ port (2008, http://mercat.jean.free.fr/S.C.Out/) was the
starting point of this project; it is in the git history before 2026-10-22.

## License
The code is free software under the GNU General Public License, version 3
or later (see [LICENSE](LICENSE)). The game data in `data/` (graphics,
sounds, music, levels) is not covered by it: it belongs to the authors of
the original game. The font of the website (Chakra Petch) is under the SIL
Open Font License.
