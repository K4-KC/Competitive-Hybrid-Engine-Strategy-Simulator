# Conventions and recipes

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `.editorconfig`, `.gitattributes`, `.gitignore`, `C.H.E.S.S/modules/*`, `C.H.E.S.S/scenes/**/*.gd`, both workflows, `export_presets.cfg` and `git log`; whitespace, naming and commit-message measurements with small scripts; headless probes in Godot 4.7.2 against a scratch copy of the project (moving scripts and textures with and without their sidecars, `.gd.uid` generation, calling an unbound method, loading scripts without the built library, a `--quit-after` smoke run); SCons 4.11.0 dry runs in a scratch tree (new `.cpp` pickup, compile flags; the retained dry-run output was re-read for the latest revision, not re-run); a review pass that re-checked individual claims against `git show` and `git log`, `deploy.yml`, the cited C++ and GDScript sources, `player_vs_player.tscn`, the root `.gitignore` (with a scratch-repo probe of how a trailing slash treats a symlink) and `strings` output for the font. **Audience:** contributors and maintainers.

Labels used below: **Observed** means measured on the files at the commit above. **Rule** means the project states it (`CLAUDE.md`, the workflows) and the code or CI agrees. `Inferred:` marks a reading of intent, `Proposed:` marks a recommendation that no file in the repository implements, and `Unknown` marks what could not be determined. The style rules in section 1 and the commit rules in section 4 are enforced by review alone: the tree holds no formatter or linter configuration and no pull-request CI, and the only warning flag in the build is godot-cpp's own `-Wwrite-strings` (section 1.2). [KI-079](../known-issues.md#ki-079) records the missing pull-request CI, test directory and linter config. Sections 3.2 to 3.4 describe CI behaviour that does act on pushes.

## 1. Code style as measured

The tables describe what the existing files do. Match the file you are editing.

### 1.1 Files, encoding and whitespace

| Item | Convention | Basis |
|---|---|---|
| Encoding | UTF-8, no BOM. Both `.editorconfig` files (repo root and `C.H.E.S.S/`) set only `charset = utf-8`. | Config read; every tracked text file decodes as UTF-8 |
| Line endings | LF. `.gitattributes` is `* text=auto eol=lf` (root and `C.H.E.S.S/`). | `git ls-files --eol` reports LF in index and working tree for every tracked text file |
| C++ indentation | 4 spaces. | 2,855 non-blank lines in `modules/` start with spaces, none with a tab, and no tab character appears anywhere in the folder |
| GDScript indentation | Tabs. | 1,743 non-blank lines start with a tab and none with spaces, across all 7 `.gd` files |
| Other text files | YAML workflows, shell scripts and the Aseprite JSON files indent with spaces. `.tscn`, `.cfg`, `.godot`, `.gdextension` and `.import` files have no indentation and are written by the editor. | Counted |
| Enforcement | None. Neither `.editorconfig` has an indent rule, and the nested `.editorconfig` and `.gitattributes` duplicate the root ones. | [KI-079](../known-issues.md#ki-079) |
| README disagrees | The README's Code Style section says "C++: Use tabs". The code does the opposite, so follow the code ([KI-059](../known-issues.md#ki-059)). | Measured above |
| Line length | No limit is configured. 99% of lines are at most 104 columns in C++ and 97 in GDScript (tab counted as 4); the longest are 194 and 164. | Measured |
| Trailing whitespace | Not enforced. Several files end lines with spaces or tabs, mostly on whitespace-only lines but not only there: `board.cpp` 194 lines (190 whitespace-only), `agent.cpp` 89 (87), `player_vs_computer.gd` 53 (45), `perft_analysis.gd` 40 (29), `player_vs_player.gd` 26 (21), `main.gd` and `board.h` 25 each, `agent.h` 9, `zobrist.cpp` 8. | Counted per file with a pattern for trailing space or tab; the whitespace-only subset in parentheses |
| Final newline | Present in every tracked text file except `deploy.yml`, `build_modules.sh` and the two empty `.gdignore` files. | Counted |

Proposed: add `[*.{cpp,h}]` with `indent_style = space` and `indent_size = 4`, and `[*.gd]` with `indent_style = tab`, to `.editorconfig`, and correct the README line. Do not add trailing whitespace in new code, and do not strip it from existing files in unrelated commits (the diffs would bury the real change).

### 1.2 C++ (`C.H.E.S.S/modules/`)

| Element | Convention |
|---|---|
| Files | One `.h` and `.cpp` pair per class, lowercase snake_case: `board`, `agent`, `neural_network`. Support files: `zobrist` and `register_types`. |
| Types | PascalCase: `Board`, `Agent`, `NeuralNet`, `FastMove`, `MoveList`, `TTEntry`, `KillerMove`. The one namespace is `Zobrist`. |
| Functions, methods, variables, members | snake_case with no prefix or suffix (no `m_`, no trailing underscore). A bound method's GDScript name equals its C++ name in all 47 bindings. |
| Parameters | Plain snake_case. Godot's `p_` prefix appears only on `Agent::set_board(Board* p_board)` and in `register_types.h` and `register_types.cpp` (`p_level`, `p_get_proc_address`, `p_library`). The out-parameter of `chess_ai_library_init` is `r_initialization`. |
| Constants | Upper-snake `#define`s in headers (`PIECE_PAWN`, `COLOR_WHITE`, `CHECKMATE_SCORE`, `TT_SIZE`, `SCORE_*`). Exceptions: class-scope `static constexpr` or `static const` (`SIGMOID_LUT_SIZE`, `HISTORY_MAX`) and file-scope `static const` tables in `.cpp` files. |
| Integer types | Fixed width in `board.*`: `uint8_t` for squares, colours, move flags and the `Board::get_perft_analysis` depth, `uint64_t` for hashes. Plain `int` for locals and scores, for the `Agent` search depths (`run_iterative_deepening(int max_depth)`, `get_best_move(int depth)`) and for `NeuralNet` layer indices. `float` for network values, targets and learning rates. |
| Include guards | `#ifndef NAME_H`, `#define NAME_H`, then `#endif // NAME_H` in `board.h`, `agent.h`, `neural_network.h` and `zobrist.h`. `register_types.h` uses `CHESS_AI_REGISTER_TYPES_H` and a bare `#endif`. No `#pragma once`. `board.h`, `agent.h`, `neural_network.h` and `register_types.h` carry `using namespace godot;`; `zobrist.h` does not (it holds only `namespace Zobrist`). |
| Class layout | `GDCLASS(Class, Base)`, then state and helpers under `private:` (`protected:` in `NeuralNet`, which `Agent` derives from), `protected: static void _bind_methods();`, then `public:`. |
| Section banners | `// ==================== TITLE ====================` between groups in `board.cpp`, `agent.cpp` and `neural_network.cpp` (`zobrist.cpp` and `register_types.cpp` have none). `_bind_methods` sits under a `GODOT BINDINGS` banner at the end of `agent.cpp` and `neural_network.cpp`, and right after the constructor in `board.cpp`. |
| Braces | K&R: opening brace on the same line. A body on the following lines always has braces; a single statement on the same line as its `if` or `for` does not (`if (pos >= 64) return 0;`). |
| Pointers and references | `T* name` for pointers, `const String &name` for references. Two exceptions: `GDExtensionInitialization *r_initialization` in `register_types.cpp`, and the range-for variable `const float& feature` in `agent.cpp`. |
| Casts | `static_cast<>` in `agent.*` and `neural_network.*`, C-style `(int)x` in `board.cpp`. Proposed: `static_cast` in new code. |
| Comments | `//`. The only `/* */` is an inline default-value note in `neural_network.cpp`. No Doxygen. |

Build constraints that shape the code (SCons 4.11.0 dry run with `verbose=yes` on Linux; `SConstruct` adds no flags of its own, and the repository pins SCons 4.10.1):

- Both template targets compile with `-std=c++17 -fno-exceptions -DNDEBUG`. There is no `try` or `throw`, `assert()` does nothing, and the only warning flag is godot-cpp's own `-Wwrite-strings`.
- Error reporting is ad hoc. `neural_network.cpp` has 37 `UtilityFunctions::print` calls, of which 24 start with `Error`, one is a `Warning` and 12 are status messages (initialised, saved, loaded, architecture lines); `agent.cpp` has 1, an `Error` print; `board.cpp` has none; and nothing uses `ERR_PRINT` or `ERR_FAIL_*` ([KI-036](../known-issues.md#ki-036)). Failure is a sentinel return (`0`, `{}`, `[]`, `false`, `0.0`) that can collide with a valid result. Proposed: use `ERR_FAIL_COND_V_MSG` for argument errors in new methods so failures reach the editor's error panel.
- The move generator, make/unmake and search use fixed-size arrays (`squares[64]`, `MoveList`) and `inline` helpers. Godot `Array` appears on the UI/Array pipeline and at the binding boundary only.

### 1.3 GDScript (`C.H.E.S.S/scenes/`)

| Element | Convention |
|---|---|
| Files and folders | snake_case, one folder per mode: `scenes/<mode>/<mode>.tscn` and `<mode>.gd` with its `.gd.uid`. PvP's live script is `board_0.gd`, attached to the `board0` node. `player_vs_player.gd` beside it is an orphan ([KI-076](../known-issues.md#ki-076)). |
| Functions and variables | snake_case. A leading underscore marks Godot callbacks (`_ready`, `_input`, `_exit_tree`, `_process`) and handlers (`_on_promotion_selected`, `_threaded_ai_search`). |
| Constants | Upper-snake `const` at the top of the script (`TILE_SIZE`, `AI_DEPTH`, `PIECE_PAWN`). `TRAINING_MODE` in `computer_vs_computer.gd` is the one upper-snake `var`, because it is reassigned. |
| Node names | PascalCase (`Highlights`, `Pieces`, `Board0`). The PvP scene also has lowercase `background` and `board0` nodes. |
| Structure | `extends` on line 1. No `class_name`, no declared signals, no `@onready`, no autoloads. One `@export` (`perft_max_depth`). |
| Typing | Partial. Return types on 34 of 125 functions across the five scripts that run (`main.gd`, `board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd`); `:=` is not used in them (only the orphan `window_dpi.gd` does). Engine objects are typed where held (`var board: Board`, `var white_agent: Agent`). |
| Comments and strings | `#` followed by a space, `# --- Section ---` dividers, no `##` doc comments. The one exception to comment-only documentation is `computer_vs_computer.gd`, where 10 functions open with a single-line triple-quoted docstring-style string (`"""Configure agents ..."""`); no other script has one. Strings use double quotes. Functions are separated by one blank line: 137 of the 149 top-level `func` lines in `scenes/**/*.gd` have exactly one blank line above, 12 have none and none has two. The README links Godot's GDScript style guide; what that guide asks for was not checked here (Unknown). |
| Output | Status goes through `print()`. Load failures use `push_error()` (16 calls across the scenes). |

A script that uses `Board`, `Agent` or `NeuralNet` as a type depends on the built extension. Probe: with the libraries removed, `board_0.gd` fails with `Could not find type "Board" in the current scope`, and the PvP scene still instantiates with `script = null` on the `board0` node, which is a quiet failure.

### 1.4 Constants shared across the C++/GDScript boundary

The piece and colour encoding exists as `#define`s in `board.h` and as copy-pasted GDScript `const`s in every board-drawing script; comments in `player_vs_computer.gd` and `computer_vs_computer.gd` say "must match board.h". Nothing checks the copies. An encoding change means editing `board.h`, the code that depends on it in `agent.cpp` (`extract_features` uses `COLOR_BLACK` and `GET_PIECE_TYPE`; `agent.h` takes the macros from `board.h` and names them only in comments), and every GDScript copy (`board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd`, and the orphaned `player_vs_player.gd` if it is kept; no other `.gd` file declares the constants). Colour arguments use two conventions (Board 0 and 1, Agent 8 and 16) that nothing validates ([KI-024](../known-issues.md#ki-024)); see [overview.md](../architecture/overview.md#7-two-colour-conventions).

### 1.5 Files the editor owns

`.tscn`, `.import`, `.gd.uid`, `project.godot` and `export_presets.cfg` are written by Godot. Let the editor (or a headless import) write them, and do not hand-edit `uid://` values. The project was last saved by Godot 4.7 while CI exports with 4.5 ([KI-050](../known-issues.md#ki-050)); saving from another editor version rewrites headers and presets. Scenes already differ (`format=4` in `player_vs_player.tscn`, `format=3` in the others). Commit 8311f09 is such a rewrite and was committed on its own; do the same for editor-version churn so a real change is not buried.

## 2. Paths, uids and `res://`

### 2.1 The sidecar rule

Rule (`CLAUDE.md`, confirmed by probe): every `.gd` has a tracked `.gd.uid` next to it, and every imported asset has a tracked `.import` file. `.tscn` files name scripts and textures by both `uid://` and `path=`. Move, rename or delete a file together with its sidecar, and stage both.

Probes in a scratch copy of the project (Godot 4.7.2, headless), loading `player_vs_player.tscn` after each move without editing the scene:

| Move | Result |
|---|---|
| `board_0.gd` and `board_0.gd.uid` together, then one headless import | Scene loads; the `board0` node's script resolves to the new path. The `.tscn` still holds the old path as text. |
| `board_0.gd` alone | The import creates a new `.uid` at the new path and leaves the old one orphaned. Load logs `ext_resource, invalid UID ... using text path instead`, then `referenced non-existent resource`. The scene still instantiates, with `script = null` on that node. |
| `background.png` and `background.png.import` together | Texture resolves at the new path. |
| `background.png` alone, fresh `.godot` cache | `Unable to open file: res://.godot/imported/...ctex`; the node's texture is null. |
| Correct move, but no import afterwards | Load fails with `Attempt to open script ... File not found`, because the local uid cache still points at the old path. |

Consequences:

- After any move, run `godot --headless --path C.H.E.S.S --editor --quit` once before testing. The same command generates a missing `.gd.uid` for a new script (probe: a new `newmode.gd` gained `newmode.gd.uid`).
- A stale `C.H.E.S.S/.godot/` cache can hide a bad move: the texture-only move loaded fine until the cache was deleted. Proposed: after moving assets, delete `C.H.E.S.S/.godot/` (ignored, regenerated by the import) and re-run before trusting a green result.
- Whether Godot rewrites a stale `path=` in the `.tscn` when the scene is next saved was not probed (Unknown). Proposed: after a move, re-save the scene in the editor and check that the diff shows the new path.

### 2.2 Strings that carry no uid

These are plain `res://` text. Nothing updates them when a file moves, so search for the old path across tracked files (`git grep -n "old/path" -- C.H.E.S.S`) and edit them by hand.

| Where | What |
|---|---|
| `board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd` | The atlas paths `res://assets/sprites/board_sheet.json` and `.png` in `_ready`. The JSON is read with `FileAccess`, not as an imported resource. |
| `main.gd` | The three mode scene paths and `res://assets/fonts/SheepyK4.ttc`. |
| `computer_vs_computer.gd` | `MODEL_WHITE_PATH` and `MODEL_BLACK_PATH` (`res://assets/models/*.nn`), which are wrong for the C++ side ([KI-006](../known-issues.md#ki-006)). |
| `neural_network.cpp` | The `res://models/` prefix and `.nn` suffix are built in C++. `save_network` and `load_network` take a bare name such as `"white_agent"`; a full path becomes `res://models/res://...`. `res://` is read-only in exported builds ([KI-074](../known-issues.md#ki-074)). |
| `bin/gdexample.gdextension` | `res://bin/libkCC_modules.<platform>.<target>.<arch>.<ext>`; must match the built file names ([build-system.md](build-system.md), [KI-078](../known-issues.md#ki-078)). |
| `project.godot` | `windows_native_icon="res://chess.ico"` and the `folder_colors` paths. The main scene and the icon are stored as uids. |
| `player_vs_player.tscn` | Aseprite Wizard metadata: `res://aseprite/CHESS_UI.aseprite` and `res://assets/textures/backgrounds` ([KI-077](../known-issues.md#ki-077)). |
| `deploy.yml` | `C.H.E.S.S/CHANGELOGS.md` and `C.H.E.S.S/exports`. |

### 2.3 Names that need quoting

`C.H.E.S.S` contains dots, so escape them in a regex or use `grep -F` and `git grep -F`. Export paths contain spaces and parentheses (`exports/C.H.E.S.S. - Competitive Hybrid Engine Strategy Simulator (Win).zip`). The working branch is `fix/we're-back`, which contains an apostrophe: quote it in shell (`git checkout "fix/we're-back"`). Its worktree folder name drops the punctuation (`fix-we-re-back`).

## 3. Repository rules

### 3.1 No AI attribution

Rule (`CLAUDE.md`): no AI attribution anywhere. Do not credit an AI as author or co-author in commit messages, pull request descriptions, issues, review comments or release notes. That means no `Co-Authored-By` trailer naming an AI and no "Generated with ..." footer. The same applies to these docs and to code comments. A minimal check on a commit message must print nothing:

```bash
git log -1 --format=%B | grep -iE 'co-authored-by|generated (with|by)'
```

Status at `cdb5f3b`: two commits in HEAD's history carry such trailers. `7f8df59` predates the rule (`eef60a4`, a descendant of it, adds the rule to `CLAUDE.md`); `cdb5f3b` is the one true violation ([KI-056](../known-issues.md#ki-056)). Proposed: switch off any tool or template that appends such trailers by default, and leave the rewriting of a pushed branch to a maintainer decision rather than a side effect of a feature commit.

### 3.2 `C.H.E.S.S/CHANGELOGS.md` publishes a release

Rule: do not edit this file unless you are cutting a release.

- `deploy.yml` runs on any push, to any branch, that touches `C.H.E.S.S/CHANGELOGS.md`. It has no branch filter ([KI-010](../known-issues.md#ki-010)).
- The release tag comes from the first line that starts with `## `: `deploy.yml` deletes every `## ` substring on that line with `sed 's/## //g'` and pipes the result through `xargs`, which drops matched quotes, trims the line and re-joins its words. A plain header such as `v0.1.0-pre-alpha` comes through unchanged; anything else may not (probes in [release-and-ci.md](release-and-ci.md#version-and-prerelease-parsing)). A `-` in the result marks a prerelease. The release notes are the lines after that header up to the next `## ` header. The file holds one release header today.
- [KI-009](../known-issues.md#ki-009) predicts, from a static trace that has never been run, that every matrix leg fails at the export step because CI never builds the extension; no `Build and Release` run appears in the Actions history observed on 2026-11-27, so no observed run shows that failure. [KI-010](../known-issues.md#ki-010) records that the same push is a live publish trigger from any branch. Treat any push that touches the file as a release regardless of that prediction. Inferred: once CI builds or stages the library, or on a branch that tracks it, the push publishes to itch.io and GitHub Releases and posts to Discord ([release-and-ci.md](release-and-ci.md#what-actually-happens-on-a-changelogsmd-push-today)).
- Changes under `docs/` do not match the workflow's path filter. Commit docs, code and changelog separately, and put the changelog last.

Details of the pipeline and a safe release procedure are in [release-and-ci.md](release-and-ci.md).

### 3.3 Export preset names

Rule: keep the preset names `windows`, `linux` and `macos` in `export_presets.cfg`. `deploy.yml` uses them as the matrix values, and its rename step expects `exports/<preset>.zip` (`windows.zip`, `linux.zip`, `macos.zip`). The register records two related defects from static traces: every matrix job exports all three presets ([KI-045](../known-issues.md#ki-045)), and the macOS preset's `export_path` starts with `./` instead of `exports/` ([KI-011](../known-issues.md#ki-011)). The reasoning and the paths that must stay put are in [release-and-ci.md](release-and-ci.md#names-and-paths-that-must-not-change). Export paths hold spaces and parentheses, so quote them.

### 3.4 Everything you push is announced

`discord-commits.yml` posts every push, branch creation, branch deletion and pull request open or close to a Discord channel, so assume branch names, titles, commit messages and changed file paths are public there. Branch names and pull request titles are expanded into shell in that workflow ([KI-048](../known-issues.md#ki-048)). Proposed: keep them free of shell metacharacters (backticks, `$`, double quotes) until the workflow is fixed. Details are in [release-and-ci.md](release-and-ci.md#expression-injection-hazard-ki-048).

### 3.5 What is tracked and what is ignored

| Tracked | Ignored |
|---|---|
| `.gd.uid`, `.import`, `.tscn`, `project.godot`, `export_presets.cfg` | `C.H.E.S.S/.godot/` (import cache) |
| `C.H.E.S.S/bin/gdexample.gdextension` and its `.uid` | Everything else in `C.H.E.S.S/bin/` (the compiled `.so` and `.dll`) |
| `C.H.E.S.S/aseprite/*.aseprite` sources | `build_cache/`, `*.o`, `.sconsign.dblite`, `compile_commands.json`, `/godot-cpp`, `C.H.E.S.S/exports/`, `C.H.E.S.S/addons/` |
| `.claude/skills/` and `.claude/agents/` (tooling files, not needed to build or contribute) | The rest of `.claude/` |
| `docs/` | |

The table is an excerpt; the root `.gitignore` is authoritative. Also ignored there: export artefacts (`*.pck`, `*.zip`, `*.exe`, `*.apk`, `*.aab`, `*.ipa`), `C.H.E.S.S/*.translation`, `stockfish/`, editor and OS files, and the macOS export folder `/C.H.E.S.S/C.H.E.S.S. - Competitive Hybrid Engine Strategy Simulator (macOS)/`, which a `.gitignore` comment says is built into the project root rather than `exports/` ([KI-011](../known-issues.md#ki-011)). A nested `C.H.E.S.S/.gitignore` adds `.godot/` and `/android/`.

`C.H.E.S.S/models/` is not ignored, and a saved 781-256-128-1 network (the CvC architecture) is about 0.9 MB per agent. Do not commit model files by accident ([KI-074](../known-issues.md#ki-074)). The `/godot-cpp` pattern has no trailing slash on purpose: commit `a85775e` ("ignore godot-cpp symlinks as well as directories") made it so, and a scratch-repo probe showed that a `/link/` pattern does not ignore a symlink to a directory while `/link` does. At the `cdb5f3b` baseline `.gitignore` ignored all of `.claude/` with one line (`.claude/`, present since the initial commit `ac23f27`). Commit `97ff3c5`, which postdates that baseline, replaced it with `.claude/*` plus `!.claude/skills/` and `!.claude/agents/`, which is why those two folders appear as tracked in the table above. Layout and ownership are in [overview.md](../architecture/overview.md#3-repository-layout).

### 3.6 Licence state

There is no `LICENSE`, `COPYING` or `NOTICE` file in the tracked tree. The README says "MIT License" with no text, holder or year. The font `C.H.E.S.S/assets/fonts/SheepyK4.ttc` embeds the description `Font inspired by and mostly taken directly from a PC game called "Sheepy: A Short Adventure" and added in my own style` (`strings` output), and the file also contains the informal string `It's free`. No licence name, holder or terms are stated in it. `godot-cpp` is a separate clone outside the repository ([KI-055](../known-issues.md#ki-055)). Proposed: until a maintainer adds a licence, do not assume terms beyond the README line, and record the source and licence of any third-party code or asset you add. Proposed: add a `LICENSE` with holder and year and a note on third-party and asset licences.

## 4. Commits, branches and pull requests

Observed in `git log` of the checked-out branch (10 commits, tip `c6edbcc`; the three newest postdate the `cdb5f3b` baseline of this page: `ac522ff` and `c6edbcc` each add one tracked file under `.claude/`, and `97ff3c5` changes only `.gitignore` so that those paths can be tracked), with the older history on `backup/main-pre-squash` (158 commits) for comparison.

| Aspect | What the history shows |
|---|---|
| Subject line | Imperative, at most 71 characters, no trailing period. 5 of 10 are plain sentence case (`Launch fullscreen into the new-UI PvP board`, `Update Godot project files for 4.7`). 4 of 10 take a lowercase prefix and a lowercase subject (`docs:`, `docs(build):`, `chore:` twice). 1 is a default merge message. |
| Body | 6 of 10 have one, wrapped at 72 to 79 columns. 4 of the 6 are hyphen bullets that explain why (`c6edbcc`, `ac522ff`, `97ff3c5`, `cdb5f3b`); 2 are plain prose paragraphs (`8311f09`, `7f8df59`). |
| Pre-squash history | Mixed: `feat:`, `fix(pvp):`, `fix(ai):`, `chore:`, `build:` appear in 8 of 158 subjects; 140 are untyped (`initial UI update`, `version testing 23`); 10 are merges, including `Merge pull request #N from <owner>/<branch>`. |
| Trailers | Two commits carry a `Co-Authored-By` trailer: `cdb5f3b`, against the rule in section 3.1, and `7f8df59`, which predates the rule. |
| Branches | `main` is the default (`origin/HEAD` points at it). Neither the README nor `CLAUDE.md` states a branch-naming rule. Typed names (`<type>/<slug>`) appear on three branches: `fix/we're-back`, `dev/macos-setup` and `design/user-interface` (named in a pre-squash merge subject). At least four merged branches named in pre-squash merge subjects are untyped (`UI-Main`, `no-zorbist`, `fen-optimized`, `godot-cpp-dll`), and the README's own example is `cool-new-feature`. `backup/main-pre-squash` and `backup/we're-back-pre-squash` hold pre-squash history; `ac23f27` is the root commit of the current lineage. |
| Tags | `v0.1.0-pre-alpha`. CI derives the release tag from the changelog header, not from git tags (section 3.2). |
| Pull requests | The README asks for a feature branch, a clear commit message, and a short description of what changed and why. There is no template and no PR-time CI ([KI-079](../known-issues.md#ki-079)). Whether the project prefers merge commits or squashes is Unknown: both appear. |

Proposed practice that follows from the repository's own files:

- One logical change per commit. Keep a `.gd` with its `.gd.uid` and the `.tscn` that references it, and a texture with its `.import`.
- Keep a rule change together across both move pipelines, and a search change across the four copies in `agent.cpp`, in one commit ([5.3](#53-change-a-chess-rule-both-pipelines), [5.4](#54-change-search-behaviour-four-copies)).
- Keep a `_bind_methods` addition with the GDScript that first uses it.
- Keep separate: engine, each mode's scenes, project and export config, build scripts, CI workflows, assets, docs.
- There is no CI on pull requests, so run the build and the perft check yourself before opening one ([testing-and-validation.md](testing-and-validation.md)).

## 5. Recipes

Each recipe names every file to touch. Method and rationale live in the linked pages; do not copy them here.

### 5.1 Add a bound method to `Board`, `Agent` or `NeuralNet`

Files: `C.H.E.S.S/modules/<class>.h`, `<class>.cpp`, one reference page, plus the class's architecture page.

1. Declare the method under `public:` in the header, in the matching banner group, and implement it in the matching `.cpp` section.
2. Bind it in that class's `_bind_methods` with one quoted argument name per parameter, as all 47 existing bindings do (22 in `Board`, 13 in `Agent`, 12 in `NeuralNet`). A C++ default argument is invisible to GDScript, so add `DEFVAL(...)` after the method pointer. Both forms exist today:

```cpp
ClassDB::bind_method(D_METHOD("attempt_move", "start", "end"), &Board::attempt_move);
ClassDB::bind_method(D_METHOD("initialize_neural_network", "layer_sizes", "activation"), &NeuralNet::initialize_neural_network, DEFVAL("sigmoid"));
```

3. Choose parameter types deliberately. Bound `uint8_t` parameters wrap modulo 256 and type-mismatched calls still run ([KI-023](../known-issues.md#ki-023)). `int` parameters that are range-checked in C++ already exist: `Board::coords_to_pos` returns 255 out of range, and `NeuralNet::set_layer_weights`, `set_activation_function` and `get_activation_function` print an error and return early on a bad layer index. `Agent::run_iterative_deepening(int max_depth)` and `get_best_move(int depth)` also take `int` but do not check the depth against a lower bound. Decide the colour convention (Board 0/1, Agent 8/16, [KI-024](../known-issues.md#ki-024)) and state it in the reference entry.
4. If the method reads or writes `Board` state, say so in the reference entry. No `Board` method may run on the main thread while a worker thread searches or runs perft ([ui-and-scenes.md](../architecture/ui-and-scenes.md)).
5. Rebuild `template_debug` and restart Godot; the manifest has no `reloadable` flag ([build-system.md](build-system.md)). A script that calls a method the loaded library does not bind fails at the call with `Invalid call. Nonexistent function '...' in base 'Board'` (probe), so a stale binary looks like a typo.
6. Try it from a throwaway `extends SceneTree` script ([testing-and-validation.md](testing-and-validation.md)). Do not add a scene for it.
7. Update the reference: for `Board`, [api-board.md](../reference/api-board.md) needs a row in the method index and a section. For `Agent` or `NeuralNet`, [api-agent-and-nn.md](../reference/api-agent-and-nn.md) needs the class table row, a section, a row in "Callers in the repository", and a removal from "Methods that exist in C++ but are not bound" if the symbol was listed there. Then run this self-check. It prints a name when no `docs/reference` page has, for that name, either a level-3 or level-4 heading consisting of the name in backticks or a method-index table row whose first cell links the name, and it prints nothing otherwise. It cannot detect a missing index row when the section exists (or the reverse), or a missing "Callers in the repository" entry, so read the reference page too:

```bash
for n in $(grep -ho 'D_METHOD("[a-z_0-9]*"' C.H.E.S.S/modules/*.cpp | cut -d'"' -f2); do
    grep -rqE "^#{3,4} \`$n\`\$|^\| \[\`$n\`\]\(" docs/reference || echo "no section or index row: $n"
done
```

8. For a new class, include its header in `register_types.cpp` and add `ClassDB::register_class<T>()` in `initialize_chess_ai_module` after its base class (the order is `Board`, `NeuralNet`, `Agent`). Add the file per [5.2](#52-add-a-cpp-file).

### 5.2 Add a `.cpp` file

Files: the new `.cpp` and `.h` in `C.H.E.S.S/modules/`. Do not edit `SConstruct`.

1. Put the file directly in `C.H.E.S.S/modules/`. `SConstruct` maps that folder to `build_cache/<platform>/` and globs `*.cpp` there without recursion (a plain `Glob` over `<build_dir>/*.cpp`). Probe (SCons 4.11.0 dry run in a scratch tree, output retained): a new `modules/probe_new.cpp` appears in the compile list, and `modules/sub/probe_sub.cpp` does not.
2. Include headers by bare name (`#include "zobrist.h"`); `C.H.E.S.S/modules/` is on the include path. Follow section 1.2: guard, `using namespace godot;` where needed, banners.
3. If it defines a registered class, follow step 8 of [5.1](#51-add-a-bound-method-to-board-agent-or-neuralnet).
4. Rebuild each target you will run or ship. The output name must still match a `[libraries]` entry in `bin/gdexample.gdextension` ([build-system.md](build-system.md), [KI-078](../known-issues.md#ki-078)).
5. `modules/.gdignore` keeps Godot's file scan out of the folder (probe: the editor filesystem cache lists `board_sheet.png` but nothing under `modules/` or `aseprite/`). Do not put Godot resources there.
6. Docs: the repository layout in [overview.md](../architecture/overview.md#3-repository-layout), the file table of the class's architecture page, and [build-system.md](build-system.md) only if the build flow changed.

### 5.3 Change a chess rule (both pipelines)

Files: `C.H.E.S.S/modules/board.cpp`, `board.h`; `agent.cpp` and `agent.h` where the state is visible to search or features; the scenes that call the changed protocol. The sites to edit, by rule area, are in the table at [board-engine.md](../architecture/board-engine.md#changing-a-rule-safely), with the procedure and invariants beneath it; that page owns them.

1. Find your rule's row in that table and edit every site it lists in both pipelines, plus the shared sites, in one commit. The two pipelines are near copies and must change together ([KI-063](../known-issues.md#ki-063)).
2. If the state feeds the network, extend `extract_features` and the `NN_*` constants in `agent.h`; a changed input width makes `forward_pass` print an input size mismatch ([neural-network.md](../architecture/neural-network.md)).
3. If a protocol the scenes use changes, update every caller. `attempt_move` and `commit_promotion`: `board_0.gd`, `player_vs_computer.gd`, `perft_analysis.gd` (and the orphaned `player_vs_player.gd`). `is_game_over` and `get_game_result`: `board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd` (and the orphan). `make_move` (always queens, [KI-065](../known-issues.md#ki-065)): `player_vs_computer.gd`, `computer_vs_computer.gd`.
4. Rebuild `template_debug`, restart Godot, and validate. Perft exercises only the fast pipeline ([What perft does not cover](../architecture/board-engine.md#what-perft-does-not-cover)); the runnable perft recipe and reference totals, and the UI-path comparison recipe (`pipeline_check.gd`, section 4.4 of that page), are in [testing-and-validation.md](testing-and-validation.md). Which check applies to which change is listed under [Which check for which change](testing-and-validation.md#8-which-check-for-which-change-today).
5. Hash, piece-list and king-cache consistency cannot be checked from GDScript today: `get_hash` is not bound and the lists and king cache have no bound getters. Proposed: bind one diagnostic method on `Board` ([testing-and-validation.md](testing-and-validation.md#73-invariant-fuzz-for-hash-and-piece-lists)). Until one exists, read the changed code against the invariants in steps 2 and 6 of the procedure in [board-engine.md](../architecture/board-engine.md#changing-a-rule-safely), or add a temporary diagnostic binding and remove it afterwards.
6. Update the docs per section 6.

### 5.4 Change search behaviour (four copies)

Files: `C.H.E.S.S/modules/agent.cpp`, `agent.h`; the GDScript callers if the result changes. The comparison of the four copies is in [The four copies](../architecture/search-and-evaluation.md#the-four-copies), and the procedure and invariants are in [Changing the search safely](../architecture/search-and-evaluation.md#changing-the-search-safely).

1. Apply the change to all four copies: the max branch and the min branch of `minimax_internal`, the root loop in `get_best_move`, and the root loop in `run_iterative_deepening` ([KI-069](../known-issues.md#ki-069)). The make/unmake bracket, score convention, transposition table, ordering ranges and threading rules that the change must respect are listed in [search-and-evaluation.md](../architecture/search-and-evaluation.md#changing-the-search-safely); this recipe does not repeat them.
2. `get_best_move` has no caller in `scenes/` but is bound, so do not let it drift: keep it in sync or remove the binding on purpose.
3. If the result dictionary changes (`from`, `to`, `score`, `depth`), update `player_vs_computer.gd` and both `run_iterative_deepening` call sites in `computer_vs_computer.gd`. The result carries no promotion piece, and scenes apply it with `Board.make_move`, which always queens ([KI-020](../known-issues.md#ki-020)).
4. Rebuild, restart, and validate with the checks in the same section of that page; update [api-agent-and-nn.md](../reference/api-agent-and-nn.md) and the architecture page.

### 5.5 Add a scene mode

Files: `C.H.E.S.S/scenes/<mode>/<mode>.tscn`, `<mode>.gd` and its `.gd.uid`; `main.gd` only if the menu is re-enabled; `project.godot` only to change the launch scene. Layout facts are in [ui-and-scenes.md](../architecture/ui-and-scenes.md) and [visual-and-ui-design.md](../design/visual-and-ui-design.md).

1. Choose one scene structure and copy from the script that matches it; do not mix the two. The click mapping differs, so board code copied across them needs its coordinate origin re-checked.

| Structure | Scene tree | Copy from | Click mapping |
|---|---|---|---|
| PvP style | `Node2D` root, then a `CanvasLayer` holding, among other nodes, a `background` rectangle and a 128 x 128 `board0` `TextureRect` that carries the script, centred horizontally (offsets -64 to 64) and 1 px below the vertical centre (offsets -63 to 65, as [KI-082](../known-issues.md#ki-082) records) | `board_0.gd` (`extends TextureRect`) | `get_local_mouse_position()`, relative to the rectangle |
| PvC, CvC, Perft style | `Node2D` root that carries the script, with one `Board0` `Sprite2D` child | `player_vs_computer.gd` or `perft_analysis.gd` (`extends Node2D`) | `event.position` in viewport pixels; the board sits in the top-left corner with the art 1 px low ([KI-075](../known-issues.md#ki-075)); CvC has no input handler |

2. Copy the board-drawing code from that script (there is no shared base class). The code is: the constants (`TILE_SIZE`, `BOARD_OFFSET`, `PIECE_*`, `COLOR_*` and the two masks), the variables `sprites`, `slices_data`, `texture_cache` and `spritesheet_texture`, and the functions `load_aseprite_assets`, `get_slice_texture`, `decode_piece`, `get_data_at`, `grid_to_square`, `square_to_grid`, `grid_to_pixel`, `pixel_to_grid`, `is_on_board` and `refresh_visuals`. The PvC, CvC and Perft copies also have `piece_texture`, which `refresh_visuals` calls. `refresh_visuals` calls `get_data_at` and `grid_to_pixel` and adds each sprite with `$Pieces.add_child(s)`; `_input` calls `pixel_to_grid` and `is_on_board`. In `board_0.gd`, `refresh_visuals` also calls `is_christmas_season()`: copy that function or delete the branch, and leave out the aura code, which only PvP has.
3. The `Highlights` and `Pieces` nodes are in no `.tscn`: each live scene creates them in `_ready` as `Node2D` children, named explicitly, after loading the atlas and before `Board.new()`. `$Pieces` is null if they are missing, so the first `refresh_visuals()` fails. `Board._ready()` resets the position, so `setup_board` must come after `add_child` ([KI-066](../known-issues.md#ki-066)). Keep this `_ready` order, which the four live scripts follow in outline (`setup_ui()` is each mode's own UI setup; PvC and CvC also create their agents after `Board.new()`):

```gdscript
func _ready():
	load_aseprite_assets("res://assets/sprites/board_sheet.json", "res://assets/sprites/board_sheet.png")

	var hl_node = Node2D.new()
	hl_node.name = "Highlights"
	add_child(hl_node)

	var pieces_node = Node2D.new()
	pieces_node.name = "Pieces"
	add_child(pieces_node)

	board = Board.new()
	add_child(board)

	setup_ui()

	var start_fen = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"
	if get_tree().root.has_meta("start_fen"):
		start_fen = get_tree().root.get_meta("start_fen")
	board.setup_board(start_fen)
	refresh_visuals()
```

4. Add a quit key (Q or Esc, as in `board_0.gd`): the project is fullscreen with no close button, and only PvP and `main.gd` have one ([KI-039](../known-issues.md#ki-039)).
5. If it uses an engine, create `Agent.new()`, not `NeuralNet.new()` (`set_board` and the search exist only on `Agent`, [KI-001](../known-issues.md#ki-001)), `add_child` it, then `set_board(board)`.
6. If it runs search or perft on a `Thread`, follow the existing pattern: set a busy flag, call no `Board` method from the main thread while it is set, return results with `call_deferred`, and join the thread in `_exit_tree`.
7. Entry point. Nothing registers a scene automatically. Run it directly with `godot --path C.H.E.S.S res://scenes/<mode>/<mode>.tscn`. To reach it from the menu, re-enable `setup_main_menu_ui()` in `main.gd` (commented out, [KI-043](../known-issues.md#ki-043)) and add a button, a `_on_<mode>_selected` handler, a line in `_update_button_visuals` and a branch in the `match selected_mode` of `_on_play_pressed`; note that typing a FEN with `q` quits the menu ([KI-044](../known-issues.md#ki-044)). To make it the default, change `run/main_scene` in Project Settings so the editor writes the uid.
8. Run the headless import so the `.gd.uid` exists, then commit the `.gd`, `.gd.uid` and `.tscn` together.
9. Smoke test (probe: PvP printed its ready lines and exited with code 0):

```bash
timeout 60 godot --headless --path C.H.E.S.S res://scenes/<mode>/<mode>.tscn --quit-after 5
```

10. Update [ui-and-scenes.md](../architecture/ui-and-scenes.md) and [status.md](../status.md), and [visual-and-ui-design.md](../design/visual-and-ui-design.md) if layout or assets changed.

### 5.6 Add a sprite slice

Files: `C.H.E.S.S/aseprite/board_sheet.aseprite`, `C.H.E.S.S/assets/sprites/board_sheet.png`, `board_sheet.json`, and the scene scripts that use the name.

1. Work through the checklist in [visual-and-ui-design.md](../design/visual-and-ui-design.md#checklist-add-or-change-an-atlas-slice). It owns the free cells, the layer to draw on, the naming patterns together with their irregular names (`k_santa_aura`, `moved_`), the export under the same file names so the `.import` sidecar and uid stay valid, and the reimport. The Aseprite Wizard plugin that the scene metadata records is not in the repository ([KI-077](../known-issues.md#ki-077)).
2. Add the `get_slice_texture("<name>")` call in each scene script that needs the slice. Every scene keeps its own loader copy and its own list of names, and the strings in the scripts are the only link between art and code, so a slice added to the sheet is not used anywhere until a script asks for it by name.
3. Commit the `.aseprite`, `.png` and `.json` together, with the scene-script change in a separate commit per section 4.
4. Update [visual-and-ui-design.md](../design/visual-and-ui-design.md) (slice table and counts).

### 5.7 Add a doc and keep docs current

Files: the new page under `docs/`, `docs/README.md`, and the pages that should link to it.

Adding a page:

1. Check that no existing page owns the topic; each page owns one topic and others link to it. Put it in the matching folder (`architecture/`, `reference/`, `design/`, `development/`) with a lowercase kebab-case name.
2. Line 1 is the only H1. Line 3 is a single blockquote with the date and commit you verified against and the method you used:

```text
# <Title>

> **Last verified:** <YYYY-MM-DD> against commit `<short sha>`. **Method:** <what you actually did>. **Audience:** contributors and maintainers.
```

3. State only what you verified from source or a probe. Use symbol names, not line numbers (line numbers belong only in [known-issues.md](../known-issues.md)). Mark intent as `Inferred:`, recommendations as `Proposed:`, gaps as `Unknown`.
4. Cite a known issue as `[KI-007](../known-issues.md#ki-007)` with the relative path for your folder, after reading the entry, with one clause of context. Do not restate it.
5. Diagrams are ASCII in fences tagged `text`; no diagram-as-code blocks. Markdown uses spaces; tabs appear only inside code samples that follow the language's convention (GDScript). No emoji, no marketing wording, no credit lines for tools or authors (section 3.1).
6. Link the page from the doc map in [README.md](../README.md) and from the "Related documents" of the pages it touches.
7. Run the self-checks. Each prints nothing when the tree is clean:

```bash
# tab characters outside code fences
find docs -name '*.md' -print0 | xargs -0 awk '/^[`][`][`]/{f=!f} !f && /\t/{print FILENAME ":" FNR}'
# line 1 is an H1 and line 3 is the standard header
find docs -name '*.md' -print0 | xargs -0 awk 'FNR==1 && !/^# /{print FILENAME ": line 1 is not an H1"} FNR==3 && !/^> \*\*Last verified:\*\* [0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9] against commit `[0-9a-f]+`\. \*\*Method:\*\* .* \*\*Audience:\*\* contributors and maintainers\.$/{print FILENAME ": line 3 is not the standard header"}'
# every KI id cited in the docs exists in the register
grep -rhoE 'KI-[0-9]{3}' docs | sort -u | while read id; do grep -q "^### $id " docs/known-issues.md || echo "unknown: $id"; done
```

Proposed: a script that also checks relative links and heading anchors, run in a pull-request workflow.

Keeping pages current:

- When code changes, update the pages in section 6 in the same commit, and bump the header date, commit and method of each page you re-verified. Do not bump the header of a page you only edited without re-checking its other claims.
- [known-issues.md](../known-issues.md) ids are stable. Never renumber or delete an entry. Add new entries at the end with the next free id, and when a fix lands set the entry's Status and edit every page that still describes the defect as present.
- `CLAUDE.md`, `README.md` and `TRAINING_GUIDE.md` are secondary and partly wrong ([KI-057](../known-issues.md#ki-057) to [KI-062](../known-issues.md#ki-062), [KI-080](../known-issues.md#ki-080) to [KI-084](../known-issues.md#ki-084)). Verify a statement against the code before copying it into a page, and correct the stale file when you touch it.

## 6. If you change X, update docs Y

| If you change | Update |
|---|---|
| Rules, FEN, game end, perft, move generation, make/unmake in `board.h` and `board.cpp` | [board-engine.md](../architecture/board-engine.md); [api-board.md](../reference/api-board.md) if bound behaviour or return values change; [testing-and-validation.md](testing-and-validation.md) if perft values or the recipe change; [glossary.md](../glossary.md) for a new term |
| Any `_bind_methods`: add, remove, rename or change a signature | [api-board.md](../reference/api-board.md) or [api-agent-and-nn.md](../reference/api-agent-and-nn.md); the class's architecture page; [known-issues.md](../known-issues.md) if it touches [KI-023](../known-issues.md#ki-023), [KI-024](../known-issues.md#ki-024) or [KI-036](../known-issues.md#ki-036) |
| Search, ordering, transposition table or evaluation in `agent.cpp` and `agent.h` | [search-and-evaluation.md](../architecture/search-and-evaluation.md); [api-agent-and-nn.md](../reference/api-agent-and-nn.md); [status.md](../status.md) if behaviour users see changes |
| Feature extraction, `NeuralNet`, training modes, the `.nn` format, `computer_vs_computer.gd` config | [neural-network.md](../architecture/neural-network.md); [api-agent-and-nn.md](../reference/api-agent-and-nn.md); [troubleshooting.md](troubleshooting.md) for new symptoms |
| `register_types.cpp`, a new class or a new `.cpp` file | [overview.md](../architecture/overview.md) (layers, layout); the class's architecture page; [build-system.md](build-system.md) if the build flow changes |
| `SConstruct`, `requirements.txt`, `build_modules*.sh`, `gdexample.gdextension`, the godot-cpp pin | [build-system.md](build-system.md); [getting-started.md](getting-started.md); [troubleshooting.md](troubleshooting.md); [KI-008](../known-issues.md#ki-008), [KI-054](../known-issues.md#ki-054), [KI-078](../known-issues.md#ki-078) entries if affected |
| `.github/workflows/*`, `export_presets.cfg`, `C.H.E.S.S/CHANGELOGS.md` | [release-and-ci.md](release-and-ci.md); section 3.2 and 3.3 of this page; the CI entries in [known-issues.md](../known-issues.md) |
| Any scene in `C.H.E.S.S/scenes/` (input, rendering, threading, a new mode) | [ui-and-scenes.md](../architecture/ui-and-scenes.md); [status.md](../status.md); [visual-and-ui-design.md](../design/visual-and-ui-design.md) for layout or input affordances; [troubleshooting.md](troubleshooting.md) |
| Atlas slices, `aseprite/` sources, backgrounds, fonts | [visual-and-ui-design.md](../design/visual-and-ui-design.md); [ui-and-scenes.md](../architecture/ui-and-scenes.md) if the lookup code changes |
| `project.godot` (main scene, viewport, stretch, autoloads), Godot version | [overview.md](../architecture/overview.md) (lifecycle); [ui-and-scenes.md](../architecture/ui-and-scenes.md); [visual-and-ui-design.md](../design/visual-and-ui-design.md) (viewport); [getting-started.md](getting-started.md); [KI-050](../known-issues.md#ki-050) entry |
| `.editorconfig`, `.gitattributes`, `.gitignore`, licence files, commit or branch practice | This page (sections 1 to 4); [overview.md](../architecture/overview.md) layout if tracked files change; [KI-055](../known-issues.md#ki-055) or [KI-079](../known-issues.md#ki-079) entries |
| A game mode, an engine-building feature or any item from the README's vision | [game-design.md](../design/game-design.md); [status.md](../status.md); [roadmap.md](../roadmap.md) |
| A fix for a register entry, or a newly found defect | [known-issues.md](../known-issues.md) (set the Status, or add the next id at the end); every page that cites the id or describes the behaviour; [status.md](../status.md) and [roadmap.md](../roadmap.md) if it unblocks or blocks a phase |
| `README.md`, `TRAINING_GUIDE.md` or `CLAUDE.md` | The matching drift entries ([KI-057](../known-issues.md#ki-057) to [KI-062](../known-issues.md#ki-062), [KI-080](../known-issues.md#ki-080) to [KI-084](../known-issues.md#ki-084)); [README.md](../README.md) (docs index) if the reading order changes |
| Tests or validation scripts you add | [testing-and-validation.md](testing-and-validation.md); [getting-started.md](getting-started.md) if the verify step changes |
| A new page under `docs/` | [README.md](../README.md) doc map; the "Related documents" of neighbouring pages; section 5.7 of this page if the rules change |
