# Build View

What a firmware build left behind: what fills the memory, how much of it is left, what grew
since an older build, how long the build took and what the compiler said. Reads the ELF
file (with its DWARF), the link map of GNU ld, ninja's log and the build's log; builds
nothing, calls no other tool. One of the
View family (the window follows its interface manifest); Polish and English.

![The window with the demo firmware](img/okno.png)

- **Memory**: the build as a tree (memory region → output section → module → object →
  symbol), drawn as a map of rectangles and listed as a table that sorts. Every byte of a
  section is in exactly one entry: a symbol, bytes without a symbol, a fill.
- **Symbols**: one table of all symbols with their section, object, module, region, and the
  file and line that define them; C++ names as the sources have them; a filter over all
  columns.
- **Changes**: against an older build (one chosen, or what the files held before they were
  read again): the symbols that came, went, grew or shrank, and the difference at every
  level of the tree, in the map too.
- **History**: every build looked at is kept (SQLite in the user's data folder) with its
  commit; a chart of the regions build after build; any two builds compared; a folder of
  releases added at once.
- **Limits**: `build-view.json` in the project says how much a region, a section, a module
  or a symbol may take; what is over is red in the window.
- **Build times**: from `.ninja_log`: the steps of a run on a line of time, the longest
  first, added up by target or folder; the time one step ran alone; each step against the
  time it took before.
- **Warnings**: from the build's log (`ninja | tee build.log`): file, line, flag and text
  of GCC and Clang; counted by flag or file; the ones an older build did not have.
- A source file opens in SELforge, when that is installed.
- **Without the window**: `build-view report`, `check` (the exit code says whether a limit
  is exceeded) and `diff --markdown` (a table for a pull request).
- **Regions**: what is used and what is free of each region of the linker script; initial
  values of `.data` counted in flash as well as in RAM.
- **Dropped**: what `--gc-sections` left out, by object.
- A build folder with several programs; a build written again is noticed and read on demand.

State: stages E0 to E4 of the plan (in Polish), with the packages and the
first release.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Build-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `build-view-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `build-view-<version>-win64.zip` | unzip anywhere, run `build-view.exe` |
| Debian, Ubuntu | `build-view_<version>_amd64.deb` | `sudo apt install ./build-view_<version>_amd64.deb`; the menu entry, `build-view` on the command line |
| any Linux | `build-view-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `build-view-<version>-macos-arm64.zip` | Build View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

Start View installs and starts it too.

The manual as PDF:
[Build-View-manual.pdf](https://github.com/ArkadiuszRaj/Build-View-release/releases/latest/download/Build-View-manual.pdf),
[Build-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/Build-View-release/releases/latest/download/Build-View-podrecznik.pdf).

## Updates

Build View looks for a newer release by itself and offers it at the bottom right (and in
**Help › About**): **Upgrade** fetches it, checks it against the SHA-256 of the release and
installs it the way it was installed, **Start the new version** opens it. **Later** and **Skip
this version** keep it as it is.

## Running it from the sources

```
make            # fetches src/view-shell (the View-Shell submodule, the family's shared code), builds dist/
node bin/build-view.js --demo
node bin/build-view.js path/to/build
make test       # type check and unit tests
make e2e        # the window in Chromium (mouse and touch)
```

The browser of `make e2e` is found by View-Shell's `chromiumPath`
(`src/view-shell/tools/chromium.mjs`): the one of `VIEW_CHROMIUM` (the family's variable),
`BUILD_VIEW_CHROMIUM` or `START_VIEW_CHROMIUM`, else playwright-core's own, else the newest
installed in `~/.cache/ms-playwright`.

Manual: English, polski. The manual test plan (in Polish): docs/testy-manualne.md. The demo firmware's sources
and the script that builds it (needs `arm-none-eabi-gcc`) are in `test/fixtures`; its two
builds are in `demo/`. The other programs the tests read are built by the scripts beside it:
`cases.sh` (an STM32Cube project's script, LTO, `-gz`), `cxx.sh` (C++23 with exceptions and
RTTI, linked with libstdc++), `arch.sh` (big-endian ARM, RISC-V 32, AArch64), `sarif.sh`.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences: its THIRD-PARTY-NOTICES.
