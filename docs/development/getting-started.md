# Getting started

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `SConstruct`, both build scripts, `requirements.txt`, the GDExtension manifest, `project.godot`, and godot-cpp's `SConstruct` and `tools/`; `scons -n` dry runs (nothing compiled; repeated for the Linux output order, and with and without `verbose=yes` for Windows) against a scratch copy of the build files; one Windows build attempt in that copy with a nonexistent `MINGW_PREFIX`, which failed at its first compile; headless runs of the Flatpak build of Godot 4.7.2 against scratch copies of the project holding the prebuilt Linux libraries, including repeated first imports on fresh copies and the `perft_check.gd` recipe from testing-and-validation.md. No build completed, no GUI editor session was run, and nothing in the repository was touched. **Audience:** contributors and maintainers.

Path from a fresh clone to a running game and a checked engine. Build options, the full naming contract and cross-compilation detail are in [build-system.md](build-system.md); symptoms and fixes are in [troubleshooting.md](troubleshooting.md).

In this page `godot` means your Godot 4 executable. The audit host runs it as the Flatpak `org.godotengine.Godot` (4.7.2), which needed `--filesystem=<dir>` for project paths outside its default access. Its sandbox has a private `/tmp`: a file written to the host's `/tmp` was not visible from inside it (checked 2026-11-27). With a Flatpak build, keep scripts and scratch projects under your home directory or pass `--filesystem=<dir>`.

## What does not work today

| Area | State | Do instead |
|---|---|---|
| `build_modules_macos.sh` | Exits silently before any `scons` call ([KI-008](../known-issues.md#ki-008)). | Run `scons` directly ([3.3](#33-macos)). |
| `build_modules.sh` | Interactive, Linux/WSL-oriented (`nproc`, OSXCross path), prints a stale ".dylib" message ([KI-054](../known-issues.md#ki-054)). | Run `scons` directly. |
| Player vs Computer scene | Cannot work: `_ready` aborts and play freezes after White's first move ([KI-001](../known-issues.md#ki-001)). | Nothing; it needs a code fix. |
| Linux libraries on older distros | The maintainer's local `.so` files import `GLIBC_2.38` symbols, so they will not load on distros with an older glibc ([KI-053](../known-issues.md#ki-053)). | Build on the oldest distro you need to support (Proposed). A library you build yourself is not affected on your own machine (Inferred: it links against your own glibc). |
| Native library in CI exports | CI never builds it: `deploy.yml` has no `scons` step. The register's trace is that the export then fails at the first preset in every job; that was derived by reading Godot and godot-export sources and was not run, and the Actions history observed 2026-11-27 holds no "Build and Release" run ([KI-009](../known-issues.md#ki-009)). | Nothing to do locally: a local build is not part of the pipeline. See [release-and-ci.md](release-and-ci.md). |
| `C.H.E.S.S/CHANGELOGS.md` | A push that touches it, on any branch, starts the public release workflow ([KI-010](../known-issues.md#ki-010)). | Do not edit it unless you are cutting a release; see [release-and-ci.md](release-and-ci.md). |
| Main menu | Never appears, so no mode is reachable from the UI ([KI-043](../known-issues.md#ki-043)). | Launch scenes directly ([5.2](#52-other-scenes)). |
| Quit key | Only the PvP board handles Q/Esc. PvC, CvC and Perft have none and run fullscreen, and closing one during a search or perft run waits for the worker thread, which can look like a hang ([KI-039](../known-issues.md#ki-039)). | Run those scenes bounded with `--quit-after N` or `timeout N` ([5.2](#52-other-scenes)). A windowed, closable launch was not tested ([RUN-03](troubleshooting.md#run-03)). |
| Tests | No test suite and no PR-time CI ([KI-079](../known-issues.md#ki-079)). | Run the check in [section 6](#6-verify-your-build) by hand. |

## 1. Prerequisites

| Component | What matters | Source |
|---|---|---|
| Godot | The manifest declares 4.5 as the minimum (`compatibility_minimum`). Only 4.7.2 was run for this page; 4.5 and 4.6 editors were not tried on this project. The project was last saved by 4.7 and CI exports with 4.5 ([KI-050](../known-issues.md#ki-050)). Proposed: use 4.7.x to edit. | `compatibility_minimum = "4.5"` in `C.H.E.S.S/bin/gdexample.gdextension`; `config/features` in `project.godot` |
| Git | Clones this repository and godot-cpp. | Section 2 |
| godot-cpp | Branch `4.5`, cloned to `godot-cpp/` at the repo root. Not a submodule and not pinned. Do not use `master`. | godot-cpp `README.md`; its `gdextension/extension_api.json` declares Godot 4.5.0 stable |
| Python | 3.8 or newer. The README's "3.6+" is stale ([KI-058](../known-issues.md#ki-058)). | `EnsurePythonVersion(3, 8)` in `godot-cpp/SConstruct` |
| SCons | `requirements.txt` pins `SCons==4.10.1`; godot-cpp only demands 4.0 or newer. The dry runs for this page used system SCons 4.11.0 on Python 3.14.2. | `EnsureSConsVersion(4, 0)`; `requirements.txt` |
| C++ compiler | C++17, exceptions disabled. Linux uses the SCons default (`g++`; the audit host has GCC 15.3.1). `use_llvm=yes` selects clang (read from `linux.py`, not tried). Minimum compiler version: Unknown, the sources do not state one. | `godot-cpp/tools/common_compiler_flags.py`, `linux.py` |
| MinGW-w64 | Windows DLLs only: `x86_64-w64-mingw32-g++`, `-gcc`, `-gcc-ar` and `-ranlib` on `PATH`. | `godot-cpp/tools/windows.py` |
| Xcode command line tools | Native macOS builds only; not exercised here. | `build_modules_macos.sh` header |
| Disk | The maintainer checkout's `godot-cpp/` held about 620 MB in total (`du -sm` gave 621, of which `gen/` 291 MB, `bin/` 293 MB, `.git` 26 MB, `src/` 4 MB, the rest under 10 MB) after four builds (Linux and Windows, debug and release). One machine, observed 2026-11-27. | Observed |

The renderer is Forward+ (`config/features`). GPU and driver support for it is Godot's requirement and was not probed; headless runs need no GPU.

Package lines. Proposed starting points taken from the README, not run for this page: Debian or Ubuntu `sudo apt install build-essential python3 python3-pip git`; Fedora `sudo dnf install gcc-c++ python3 python3-pip git`; Arch `sudo pacman -S base-devel python python-pip git`. For Windows DLLs on Debian or Ubuntu add `mingw-w64` (the README's WSL line and `build_modules.sh` both name it); package names on other distributions: Unknown, not tried.

## 2. Get the sources

```bash
git clone https://github.com/K4-KC/Competitive-Hybrid-Engine-Strategy-Simulator.git
cd Competitive-Hybrid-Engine-Strategy-Simulator
git clone -b 4.5 https://github.com/godotengine/godot-cpp.git
python3 -m venv venv && . venv/bin/activate    # venv/ is gitignored
pip install -r requirements.txt
```

- The remote URL is the maintainer checkout's `origin`. The README uses a longer name that redirects ([KI-058](../known-issues.md#ki-058)).
- The venv applies to one shell: run `. venv/bin/activate` again in each new terminal before `scons`.
- `godot-cpp/` must sit next to `SConstruct`, which calls `SConscript("godot-cpp/SConstruct")`. Without it `scons` stops with `missing SConscript file 'godot-cpp/SConstruct'` (observed; [BLD-01](troubleshooting.md#bld-01)).
- `/godot-cpp` is gitignored, and nothing pins the commit. The maintainer's clone is at `27d9dd2`, 30 commits after the `godot-4.5-stable` tag (`git describe`). Its local `FETCH_HEAD`, written 2026-11-27, names `27d9dd2` for branch `4.5`; whether that is still the remote tip: Unknown (no network check was made). Proposed: check out that tag for reproducible builds (not tried).
- In a git worktree, link the main checkout's clone (`ln -s <main checkout>/godot-cpp godot-cpp`; the ignore rule covers a symlink). Builds then write `gen/` and `bin/` into the shared clone. The built libraries are untracked, so a new worktree has none: rebuild or copy them.

## 3. Build the extension

Run every `scons` command from the repo root. A fresh clone has only the manifest and its `.uid` in `C.H.E.S.S/bin/`; the libraries are gitignored.

### 3.1 Linux

```bash
scons platform=linux target=template_debug   -j"$(nproc)"   # loaded by the editor and `godot --path`
scons platform=linux target=template_release -j"$(nproc)"   # release export templates
ls C.H.E.S.S/bin/libkCC_modules.*                           # see the expected names below
```

Expect `C.H.E.S.S/bin/libkCC_modules.linux.template_debug.x86_64.so` after the first line and `libkCC_modules.linux.template_release.x86_64.so` after the second (the `scons -n` dry run ends with a `Linking Shared Library` line naming the debug file). Any other name is not loaded: see [3.5](#35-output-names-and-the-manifest) and [BLD-04](troubleshooting.md#bld-04).

- Bare `scons` does the first line on a Linux x86_64 host: `platform` defaults to the host and `target` to `template_debug`. `-j` is optional; godot-cpp then uses the core count minus one when there are more than four.
- Why two targets: godot-cpp states that editor and `template_debug` binaries are interchangeable and that release templates need `template_release`. The manifest has one entry for each. The editor and `godot --path` ask for the debug entry. A release-only build does not load there (observed: `GDExtension dynamic library not found`).
- The first build generates bindings from `godot-cpp/gdextension/extension_api.json`, then compiles about a thousand godot-cpp sources (1022 in the dry run) and the five module sources (`agent`, `board`, `neural_network`, `register_types`, `zobrist`), then links. In the `scons -n` output the five module compiles are mixed in with the godot-cpp compiles, and where they fall is not stable: in repeated dry runs on one scratch copy `zobrist.cpp` was the second compile line in some runs and the last compile before the link in others. What held in every run was five `Compiling shared C.H.E.S.S/modules/*.cpp` lines and `Linking Shared Library` as the last build line. Later builds only redo what changed (not timed here).

| Written by a build | Ignored by git |
|---|---|
| `godot-cpp/gen/` (bindings) and `godot-cpp/bin/libgodot-cpp.<platform>.<target>.<arch>.a` | yes (`/godot-cpp`) |
| `build_cache/<platform>/*.os` (module objects) | yes |
| `C.H.E.S.S/bin/libkCC_modules.<platform>.<target>.<arch>.so` (or `.dll`) | yes (`C.H.E.S.S/bin/*` except the manifest and its `.uid`) |
| `.sconsign.dblite` (SCons state, also created by `-n`) | yes |

Optional: `compiledb=yes` also writes `compile_commands.json` (gitignored), and `debug_symbols=yes` adds symbols; neither changes the output name.

### 3.2 Windows, cross-compiled from Linux or WSL

```bash
scons platform=windows target=template_debug   use_mingw=yes -j"$(nproc)"
scons platform=windows target=template_release use_mingw=yes -j"$(nproc)"
```

Expect `C.H.E.S.S/bin/libkCC_modules.windows.template_debug.x86_64.dll` and the `template_release` equivalent.

- On a Linux host godot-cpp takes its MinGW cross branch even without `use_mingw=yes`: a `scons -n platform=windows target=template_debug verbose=yes` dry run printed `x86_64-w64-mingw32-g++` compile commands. Without `verbose=yes` the dry run prints only the abbreviated `Compiling` and `Linking Shared Library` lines, so the compiler name does not show. The project's script passes `use_mingw=yes` anyway.
- `MINGW_PREFIX` (or `mingw_prefix=`) points at a toolchain root; the compiler is then `<prefix>/bin/x86_64-w64-mingw32-g++`. A missing compiler stops the build at its first compile command, not before it: with `MINGW_PREFIX=/nonexistent` in a scratch copy, scons generated the bindings, printed `Compiling godot-cpp/src/godot.cpp ...`, then failed with `sh: ... x86_64-w64-mingw32-g++: No such file or directory` and `Error 127`, leaving no library in `C.H.E.S.S/bin/` ([BLD-07](troubleshooting.md#bld-07)).
- **From a Windows host.** The README requires WSL with Ubuntu for Windows builds; this was not run for this page (no Windows host). The README's steps are: install WSL with `wsl --install -d Ubuntu` in an administrator PowerShell; inside the WSL shell run `sudo apt install build-essential python3 python3-pip mingw-w64 git` and `pip3 install scons`; `cd` to the project through `/mnt/<drive>/...` (its example is `/mnt/c/...`); then run `build_modules.sh`. Proposed: replace that last step with sections 2 and 3 of this page inside WSL, running the `scons` commands above from the repo root, because the script is not recommended ([3.4](#34-the-build-scripts)). Whether the tree should live on the Windows drive or the WSL filesystem: Unknown, not tried.
- **Which Godot loads which file.** Inferred from the manifest keys: a Godot running inside WSL is a Linux process and asks for the `linux.*` entries, so build `platform=linux` there too; the DLL is for a Windows Godot. Loading the WSL-built DLL in a Windows Godot: Not tried.
- godot-cpp also has native MSVC and MinGW branches; they were not exercised and no repo document covers them.

### 3.3 macOS

Not run in this audit; traced from `SConstruct` and godot-cpp's `macos.py`, with a dry run through the OSXCross path. On a Mac, run these from the repo root and not `build_modules_macos.sh` ([KI-008](../known-issues.md#ki-008)):

```bash
scons platform=macos target=template_debug   -j"$(sysctl -n hw.ncpu)"
scons platform=macos target=template_release -j"$(sysctl -n hw.ncpu)"
```

- `arch` defaults to `universal` and `SConstruct` forces the `.so` suffix, so the output is `libkCC_modules.macos.template_debug.universal.so`, which the manifest lists. Other `arch` values give unlisted names ([KI-078](../known-issues.md#ki-078)).
- Cross-compiling from Linux needs OSXCross (`OSXCROSS_ROOT` and `osxcross_sdk=<darwinNN>`). See [build-system.md](build-system.md) and [BLD-10](troubleshooting.md#bld-10).

### 3.4 The build scripts

Do not use either build script. `build_modules.sh` is an interactive Linux/WSL wrapper whose macOS lines add `osxcross_sdk=darwin25.1` and whose summary says ".dylib" ([KI-054](../known-issues.md#ki-054), [BLD-06](troubleshooting.md#bld-06)), and `build_modules_macos.sh` never builds ([KI-008](../known-issues.md#ki-008), [BLD-05](troubleshooting.md#bld-05)). Run the `scons` lines above; the scripts' prompts and OSXCross detection are covered in [build-system.md](build-system.md).

### 3.5 Output names and the manifest

The file name is built by `SConstruct` and godot-cpp, and Godot picks it by the manifest key. A name the manifest does not list is not loaded.

```text
libkCC_modules . <platform> . <target> [.dev] [.double] . <arch> [.simulator] [.nothreads] . so|dll
```

| Manifest key | File in `C.H.E.S.S/bin/` | Command |
|---|---|---|
| `linux.debug.x86_64` | `libkCC_modules.linux.template_debug.x86_64.so` | `scons platform=linux target=template_debug` |
| `linux.release.x86_64` | `libkCC_modules.linux.template_release.x86_64.so` | `scons platform=linux target=template_release` |
| `windows.debug.x86_64` | `libkCC_modules.windows.template_debug.x86_64.dll` | `scons platform=windows target=template_debug use_mingw=yes` |
| `windows.release.x86_64` | `libkCC_modules.windows.template_release.x86_64.dll` | `scons platform=windows target=template_release use_mingw=yes` |
| `macos.debug` | `libkCC_modules.macos.template_debug.universal.so` | `scons platform=macos target=template_debug` |
| `macos.release` | `libkCC_modules.macos.template_release.universal.so` | `scons platform=macos target=template_release` |

Options that change the name and make the library unloadable (names confirmed with `scons -n`): `dev_build=yes`, `precision=double`, `threads=no`, `target=editor`, and an `arch` other than `x86_64` (Linux, Windows) or `universal` (macOS). On an ARM Linux host the default arch is `arm64`, giving `.arm64.so` with no manifest entry ([KI-078](../known-issues.md#ki-078)). The option-by-option detail is in [build-system.md](build-system.md).

To check a name without compiling, add `-n` and read the `Linking Shared Library` line.

## 4. Import the project

```bash
godot --headless --path C.H.E.S.S --editor --quit
```

This creates the gitignored `C.H.E.S.S/.godot/` cache. `--import` in place of `--editor --quit` behaves the same. Without the import, the headless command-line runs checked for this page did not load the extension (see "Skipping the import").

- **Is the import good? Do not use the exit code.** Godot exits 0 after a failed extension load, and the first import with a working library can exit 134 ([LOD-01](troubleshooting.md#lod-01), [LOD-07](troubleshooting.md#lod-07)). Instead check three things:
  1. The log contains neither `GDExtension dynamic library not found` nor `Error loading extension`: `godot --headless --path C.H.E.S.S --editor --quit 2>&1 | grep -E 'Error loading extension|dynamic library not found'` prints nothing on a good import and the `ERROR:` lines on a missing or misnamed library ([LOD-01](troubleshooting.md#lod-01)).
  2. `C.H.E.S.S/.godot/extension_list.cfg` exists. It shows only that the import ran: it also exists when the library failed to load (observed), so check 1 is the one that catches a library problem.
  3. If the first run exited 134, rerun the command; the second run should finish and exit 0 ([LOD-07](troubleshooting.md#lod-07)).
- **The exit-134 outcome.** Observed with the Flatpak build of Godot 4.7.2 (3 of 3 first runs on fresh copies of the project, rechecked 2026-11-27: `--editor --quit` twice, `--import` once; earlier scratch copies gave the same result, count not recorded); not tried with an upstream binary or other versions. Every first run on an empty `.godot/` with the library present finished the import and then died with `Aborted (core dumped)` (exit 134). The next run exited 0, and the cache from the aborted run was usable. An empty project holding only `project.godot` and `C.H.E.S.S/bin/` reproduced it; the same first run without the library files exited 0. Cause: Unknown.
- **Skipping the import.** Without it, `godot --headless --path C.H.E.S.S` printed no scene output and had to be killed by `timeout` after 20 to 60 s (observed twice), and the recipe in [section 6](#6-verify-your-build) fails to parse with `Identifier "Board" not declared in the current scope` ([testing-and-validation.md](testing-and-validation.md) section 4.1). Inferred: the extension is registered through `.godot/extension_list.cfg`, which the import writes and which lists `res://bin/gdexample.gdextension`.
- **Order.** Importing before the library exists is fine: after a later build, running worked without re-importing (observed).
- **Editor.** Inferred, not run (only headless runs were probed): the editor imports on first open, and its Project Manager takes `C.H.E.S.S/project.godot` through Import (the project is in `C.H.E.S.S/`, not at the repo root; [KI-058](../known-issues.md#ki-058)). The editor loads the `template_debug` library at start. The manifest has no `reloadable` key; in a non-editor process `reload_extension` printed `GDExtension reloading is disabled` ([LOD-06](troubleshooting.md#lod-06)). Proposed: restart the editor and any running game after every rebuild. How an open editor reacts to a changed library file is Unknown.

## 5. Run

### 5.1 Default scene

```bash
godot --path C.H.E.S.S
```

`run/main_scene` is the PvP board. The window is fullscreen (`window/size/mode=3`) with a 480x270 viewport, integer-scaled, not resizable. Rendering on a real display was not probed, and no windowed or closable launch was tested; the bounded runs below are the tested way to end a run.

Headless smoke run (observed, with `--quit-after 10`):

```bash
godot --headless --path C.H.E.S.S --quit-after 10
```

The success signal is the printed `PvP Mode Ready. White to move.` line followed by the start FEN, not the exit code: the run exits 0 even when the library failed to load ([LOD-01](troubleshooting.md#lod-01)).

PvP controls: left-click a piece, then a legal target; Left arrow takes back a move; **Q or Esc quits**. Game end is only printed to the terminal ([KI-007](../known-issues.md#ki-007)).

### 5.2 Other scenes

Pass the scene path after the project flags. Scenes do not exit on their own, so bound non-interactive runs with `--quit-after N` or `timeout N`. Ctrl+C in the launching terminal was not tested against a fullscreen window. A close request during a CvC or Perft run waits for the worker thread ([KI-039](../known-issues.md#ki-039)).

| Scene (`godot --path C.H.E.S.S <path>`) | Observed | Quit key |
|---|---|---|
| `res://scenes/player_vs_player/player_vs_player.tscn` | The default scene. | Q or Esc |
| `res://scenes/player_vs_computer/player_vs_computer.tscn` | Script error `Nonexistent function 'set_board' in base 'NeuralNet'` at `_ready` ([KI-001](../known-issues.md#ki-001)). | None |
| `res://scenes/computer_vs_computer/computer_vs_computer.tscn` | Prints a model-load error per agent (`res://models/res://assets/models/white_agent.nn`), then plays a material-evaluation game ([KI-006](../known-issues.md#ki-006), [KI-037](../known-issues.md#ki-037)). | None |
| `res://scenes/perft_analysis/perft_analysis.tscn` | Prints a depth 1 to 5 table and the divide for depth 5 to stdout (start position: 20, 400, 8902, 197281, 4865609). Compares nothing ([KI-040](../known-issues.md#ki-040)). | None |
| `res://scenes/main/main.tscn` | The menu never appears ([KI-043](../known-issues.md#ki-043)). | Q |

For what each scene does internally, see [ui-and-scenes.md](../architecture/ui-and-scenes.md) and [status.md](../status.md).

## 6. Verify your build

The check is the perft recipe owned by [testing-and-validation.md](testing-and-validation.md): perft on the fast move pipeline over six positions, each depth compared with a reference count. It needs the built extension and the import from [section 4](#4-import-the-project).

1. Save `perft_check.gd` from [section 4.2](testing-and-validation.md#42-perft_checkgd) of that page outside the repo, for example as `~/chess-scratch/perft_check.gd` (under your home directory because of the Flatpak `/tmp` note above).
2. Run it:

```bash
godot --headless --path C.H.E.S.S --script ~/chess-scratch/perft_check.gd
```

Expected (observed 2026-11-27, Godot 4.7.2 Flatpak, prebuilt Linux debug library, about two seconds): 26 case lines each marked `ok`, then `perft_check: 0 failure(s), <N> ms total`, exit 0. The full expected output is in testing-and-validation.md. The recipe never adds its `Board` to the scene tree; in a scene, `Board._ready()` resets the position, so call `setup_board` after `add_child` ([KI-066](../known-issues.md#ki-066)).

| Output | Meaning | Next step |
|---|---|---|
| `ERROR: GDExtension dynamic library not found` or `Error loading extension`, then `Could not find type "Board"` parse errors; an import or scene run still exits 0 | No library for this OS and build type, or a name the manifest does not list. A release-only build produces this. | [3.5](#35-output-names-and-the-manifest); [LOD-01](troubleshooting.md#lod-01), [BLD-04](troubleshooting.md#bld-04). |
| ``version `GLIBC_2.38' not found`` | A library copied from another machine needs a newer glibc than yours. Inferred: a library you built yourself links against your own glibc, so you will not meet this. | [LOD-03](troubleshooting.md#lod-03), [KI-053](../known-issues.md#ki-053). |
| `Identifier "Board" not declared in the current scope`, exit 1, and no library error above it | The project was not imported. | [Section 4](#4-import-the-project). |
| `MISMATCH` lines | Fast-pipeline move generation disagrees with the reference counts. | [testing-and-validation.md](testing-and-validation.md) section 4.3. |

Perft covers only the fast pipeline. A pass says nothing about the UI move path, game-end detection, Agent search or the neural net, and the Perft scene cross-checks nothing ([KI-040](../known-issues.md#ki-040)). The wider reference values and the proposed test strategy are in [testing-and-validation.md](testing-and-validation.md).

## 7. Where next

The [docs index](../README.md) lists every page by role.
