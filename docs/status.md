# Project status

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of the sources, configuration and register, plus headless runs on Godot 4.7.2 (Flatpak) against a scratch copy of the project (see [What is verified and how](#what-is-verified-and-how)). **Audience:** contributors and maintainers.

## Snapshot

| Item | Value |
|---|---|
| Date | 2026-11-27 |
| Audited commit | `cdb5f3b` on branch `fix/we're-back`. The checked-out HEAD, `c6edbcc`, is three commits ahead (`97ff3c5`, `ac522ff`, `c6edbcc`) that touch only `.claude/` and `.gitignore` (`git diff --stat cdb5f3b HEAD`), so the product code is the same. Seven commits are reachable from `cdb5f3b`. |
| Release label | `v0.1.0-pre-alpha`: the first `## ` header of `C.H.E.S.S/CHANGELOGS.md` (the line the release workflow parses; the `-` makes it a prerelease) and the "Current Stable Version" line of the root `README.md`. The git tag of that name points at `e680255`, which is not an ancestor of `cdb5f3b`. `project.godot` has no `config/version`, so the game itself carries no version string. |
| Godot | `project.godot` was last saved by 4.7 (`config/features`). CI exports with 4.5 (`GODOT_VERSION: "4.5"` in `deploy.yml`); the root README says 4.5+ ([KI-050](known-issues.md#ki-050)). godot-cpp (a symlink to the shared clone in this worktree) is on branch `4.5`; the manifest sets `compatibility_minimum = "4.5"`. Every runtime check on this page ran on 4.7.2 stable. Runs on 4.5 or 4.6 were not made. |
| Native library in the working tree | `C.H.E.S.S/bin/` holds four libraries (Linux and Windows, debug and release) and no macOS library. They are gitignored, untracked and stripped (`file`), with file times 2026-11-10 16:29 to 16:48 (+05:30). Git tracks only the manifest and its uid, so a fresh clone has no library until it is built ([build-system](development/build-system.md)). **Unknown:** which source revision built them. No build record exists, and the only commit that touches `modules/` (`ac23f27`, 2026-11-10 22:18 +05:30) is later than the build times. **Inferred:** they match the audited sources. Evidence for that: the 47 methods that `ClassDB` reports on `Board`, `Agent` and `NeuralNet` in the loaded Linux debug library are exactly the `D_METHOD` names in the sources, and the perft and pipeline results agree with the expected behaviour. Every runtime result on this page describes the sources only to that extent. |
| Size | 4,215 lines of C++, 2,651 lines of GDScript, 5 scenes; details in [Measurements](#measurements) |
| Known issues | 84 entries: 1 blocker, 11 major, 50 minor, 22 info ([register](known-issues.md)) |

## Summary

C.H.E.S.S. today is a local two-player chess game on top of a C++ rules engine, with a material-only alpha-beta engine and a neural-network scaffold behind it. It is not the engine-building meta-game the root README describes: none of the README's planned features exists in player-facing form, and three have partial prototypes (network training, console analytics, the CvC viewer). A fresh clone has no native library, and nothing runs until `scons` builds one ([getting-started](development/getting-started.md)); the libraries in the working tree have unknown provenance ([Snapshot](#snapshot)).

The default launch opens the PvP board, where two people can play on one screen to checkmate or stalemate. The result is only `print()`ed, there is no input lock, and a 50-move draw does not end play ([KI-007](known-issues.md#ki-007)); repetition and insufficient-material draws are not detected ([KI-018](known-issues.md#ki-018)). The rules engine matched the published perft counts on six positions (the counts were recalled, not checked against a reference offline; Inferred), and its two move pipelines agreed on random games. The search engine plays legal, material-greedy chess but has two major transposition-table bugs ([KI-003](known-issues.md#ki-003), [KI-004](known-issues.md#ki-004)). `Agent::evaluate` casts the network's sigmoid output to an integer, so with the network enabled it returns 0 except at saturation, and a trained net cannot influence play ([KI-002](known-issues.md#ki-002)); CvC's model paths cannot load or save ([KI-006](known-issues.md#ki-006)).

Of the four scenes other than PvP, only CvC and Perft run; PvC is the register's one blocker ([KI-001](known-issues.md#ki-001)) and the main menu is disabled. The release workflow is predicted to fail at export on this tree ([KI-009](known-issues.md#ki-009); not observed in CI), and the repository has no automated tests.

## Status definitions

| Status | Meaning |
|---|---|
| Working | Its stated function ran end to end in a verified run on the audited commit (headless Godot for scene rows). Aspects that no run could cover, such as rendering on a real display, are listed in [Not verified](#not-verified) and do not downgrade the status. If the function itself was not run, the status is Partial. Linked issues are gaps, latent hazards that need unusual input, or cosmetic defects; the row names them. |
| Partial | Part of it works, or it works only in some configurations, or part of its stated function was not run. Either a linked issue makes results wrong or unreliable in a reachable configuration, or the Evidence column says what was not verified. |
| Broken | Its stated function fails when exercised (crash, script error, wrong output, failed step), whether or not a default path reaches it. A qualifier such as "predicted" in the cell says the failure was derived, not observed. |
| Dormant | The code exists but is switched off or unreachable from the default launch, and whether it would work if enabled was not established. |
| Not started | Nothing for it exists in the repository. |

Evidence labels used below. **Probe** means run on 2026-11-27 for this page (headless Godot 4.7.2 against a scratch copy). None of the probe scripts is committed. The docs hold recipes for some of them: perft and the pipeline differential in [testing-and-validation section 4](development/testing-and-validation.md#4-headless-recipes), the search, network and scene smoke runs in [sections 7.4 to 7.6](development/testing-and-validation.md#74-search-sanity), and the scripted PvP session in [ui-and-scenes](architecture/ui-and-scenes.md#clicking-through-pvp-from-a-scenetree-script). The CvC runs, the mate-in-3 search, the saturation probe and the API read-back have no committed recipe; [Other probes](#other-probes-run-for-this-page) states what each did. **Static** means read from source only. **Observed** means taken from the GitHub listings saved during the audit, dated 2026-11-27. **Inferred** and **Unknown** have their usual meaning.

**Run directly** means launched by scene path and not reachable from the default launch: `godot --path C.H.E.S.S res://scenes/<dir>/<scene>.tscn` ([ui-and-scenes](architecture/ui-and-scenes.md#2-launching-scenes-and-driving-them-from-scripts)).

## At a glance

Statuses describe the audited commit with the prebuilt libraries found in the working tree and the project imported once. No row describes a shipped build: CI cannot currently produce one ([KI-009](known-issues.md#ki-009)). Full numbers and caveats are under [What is verified and how](#what-is-verified-and-how).

| Component | Status | Evidence | Blocking and related issues |
|---|---|---|---|
| Board rules, UI/Array path | Working | Probe: scripted PvP session (mate detected, undo) and the `pipeline_check.gd` recipe, 120 random games, 0 failures ([probes](#other-probes-run-for-this-page)). See [board-engine](architecture/board-engine.md). | No blocker. Latent, need a custom FEN or direct API use: [KI-013](known-issues.md#ki-013), [KI-014](known-issues.md#ki-014), [KI-016](known-issues.md#ki-016), [KI-019](known-issues.md#ki-019). Game end is incomplete: [KI-017](known-issues.md#ki-017), [KI-018](known-issues.md#ki-018). |
| Fast pipeline and perft | Working | Probe: 26 (position, depth) cells, 0 mismatches against recalled counts ([Perft](#perft)). Covers only the fast pipeline. See [board-engine](architecture/board-engine.md). | No blocker. [KI-021](known-issues.md#ki-021) (`get_perft_analysis(0)` never returns) and [KI-015](known-issues.md#ki-015) (king-less FEN) need unusual input. |
| Search with material evaluation | Partial | Probe: mate in one found, hanging queen taken, Board unchanged; but a forced mate in 3 returned a material score at depths 5 and 6 ([probes](#other-probes-run-for-this-page)). Static: no quiescence, positional terms, time limit or stop flag. See [search-and-evaluation](architecture/search-and-evaluation.md). | [KI-003](known-issues.md#ki-003), [KI-004](known-issues.md#ki-004) (major); [KI-026](known-issues.md#ki-026), [KI-027](known-issues.md#ki-027), [KI-070](known-issues.md#ki-070), [KI-020](known-issues.md#ki-020). |
| NN evaluation | Broken | Probe: with the network enabled, `evaluate(8)` and `evaluate(16)` returned 0 where material evaluation returns 700 ([probes](#other-probes-run-for-this-page)). See [neural-network](architecture/neural-network.md). | [KI-002](known-issues.md#ki-002) (major); [KI-005](known-issues.md#ki-005) (a loaded net with hidden layers crashes on its first forward pass), [KI-028](known-issues.md#ki-028), [KI-030](known-issues.md#ki-030). |
| NN training harness | Partial | Probe: with the default CvC config both model loads fail and training reports 0.0 loss; with `LOAD_MODELS_ON_START = false` the nets train but the save fails ([probes](#other-probes-run-for-this-page)). Bare-name save and load round trip: [probe in testing-and-validation 7.5](development/testing-and-validation.md#75-network-round-trip), not re-run here. | [KI-006](known-issues.md#ki-006) (major); [KI-037](known-issues.md#ki-037), [KI-029](known-issues.md#ki-029), [KI-005](known-issues.md#ki-005), [KI-073](known-issues.md#ki-073), [KI-074](known-issues.md#ki-074). |
| PvP scene (default launch) | Working | Probe: scripted session of four moves reached checkmate, which was detected and printed; selection and undo work. Rendering on a real display was not inspected ([Not verified](#not-verified)). See [What a player can do today](#what-a-player-can-do-today-in-the-default-launch). | [KI-007](known-issues.md#ki-007) (major gap: no result, no lock); [KI-041](known-issues.md#ki-041), [KI-042](known-issues.md#ki-042). |
| PvC scene | Broken | Probe: `SCRIPT ERROR: Invalid call. Nonexistent function 'set_board' in base 'NeuralNet'` at `_ready` ([smoke runs](#other-probes-run-for-this-page)). Register: soft-lock after White's first move, not repeated here. Run directly. See [ui-and-scenes](architecture/ui-and-scenes.md#1-scene-inventory). | [KI-001](known-issues.md#ki-001) (blocker); [KI-038](known-issues.md#ki-038) and [KI-039](known-issues.md#ki-039) once it runs. |
| CvC scene | Partial | Probe: a material-versus-material game ran to checkmate in 108 plies; model load and save fail ([CvC runs](#other-probes-run-for-this-page)). No input, no quit key, one game per launch. Run directly. | [KI-006](known-issues.md#ki-006), [KI-037](known-issues.md#ki-037), [KI-039](known-issues.md#ki-039), [KI-003](known-issues.md#ki-003), [KI-004](known-issues.md#ki-004). |
| Perft scene | Partial | Probe: the start-position table printed 20 / 400 / 8,902 / 197,281 / 4,865,609 ([probes](#other-probes-run-for-this-page)). It compares nothing, so it cannot fail. Run directly. | [KI-040](known-issues.md#ki-040), [KI-039](known-issues.md#ki-039), [KI-021](known-issues.md#ki-021). |
| Main menu | Dormant | Static: `setup_main_menu_ui()` is commented out in `_ready`, so `main.tscn` builds no menu. Probe: the scene loads and exits cleanly. Whether the menu would work if enabled was not run. Run directly. See [ui-and-scenes](architecture/ui-and-scenes.md#8-the-main-menu). | [KI-043](known-issues.md#ki-043), [KI-044](known-issues.md#ki-044). |
| Build, Linux | Partial | The debug and release x86_64 libraries in `C.H.E.S.S/bin/` carry the manifest's names; the debug one loaded in every run on this page; `chess_ai_library_init` is exported (`nm -D`); they import `GLIBC_2.38` (`objdump -T`). A clean rebuild was not run (scons was out of scope) and no build record ties these libraries to the audited sources ([Snapshot](#snapshot)). Dry runs and partial builds: [build-system](development/build-system.md). | [KI-053](known-issues.md#ki-053), [KI-078](known-issues.md#ki-078). |
| Build, Windows cross-compile | Partial | Two x86-64 PE DLLs exist in `C.H.E.S.S/bin/`; `objdump -p` lists only `KERNEL32.dll` and `msvcrt.dll` as imports ([build-system](development/build-system.md#binary-compatibility)). Not loaded on Windows; no native Windows build was tried. | [KI-078](known-issues.md#ki-078). |
| Build, macOS | Partial | No macOS library exists in the working tree and none was built or loaded. `SConstruct` forces the `.so` suffix on macOS; the native macOS helper script exits before it calls scons. Universal libraries are tracked only on `origin/dev/macos-setup` and at the old release tag ([release-and-ci](development/release-and-ci.md#branches-that-track-the-libraries)). | [KI-008](known-issues.md#ki-008) (major), [KI-054](known-issues.md#ki-054), [KI-051](known-issues.md#ki-051). |
| CI and release pipeline | Broken (predicted) | Static trace plus a local Godot 4.7.2 export probe, reported in [release-and-ci](development/release-and-ci.md) and not re-run here: `deploy.yml` never builds the extension, so the export fails at the first preset and the publish steps are skipped. Not run on 4.5 or in CI. Observed: the saved Actions listing holds 11 runs (2026-05-10 to 2026-11-26), all of the Discord notifier, none of `Build and Release`. The trigger is live on any branch. | [KI-009](known-issues.md#ki-009), [KI-010](known-issues.md#ki-010), [KI-011](known-issues.md#ki-011), [KI-012](known-issues.md#ki-012) (all major); [KI-045](known-issues.md#ki-045), [KI-050](known-issues.md#ki-050). |
| Exported packages | Partial | Reported in [release-and-ci](development/release-and-ci.md#native-libraries-at-export-time), not re-run here: a local `--export-release linux` with the libraries present produced a zip with the executable, the `.pck` and the library; without them the windows and linux exports fail. No exported executable was launched. Observed: the one release, `v0.1.0-pre-alpha`, was created by `github-actions[bot]` on 2025-12-25; its two assets (Windows 2025-12-25, macOS 2026-05-10) were uploaded under a user account, and there is no Linux asset. Inferred: the workflow once created the release object. How the assets were built is Unknown; their contents were not opened. | [KI-009](known-issues.md#ki-009), [KI-012](known-issues.md#ki-012), [KI-052](known-issues.md#ki-052), [KI-053](known-issues.md#ki-053), [KI-074](known-issues.md#ki-074). |
| Automated tests | Not started | Static: no test file, runner or framework is tracked, and no workflow checks anything on a pull request. Two recipes exist in [testing-and-validation](development/testing-and-validation.md) but are not in the repository. | [KI-079](known-issues.md#ki-079). |
| Documentation | Partial | Static: the root `README.md`, `TRAINING_GUIDE.md` and `CLAUDE.md` contain verified errors; the register lists them. | [KI-057](known-issues.md#ki-057) to [KI-062](known-issues.md#ki-062), [KI-080](known-issues.md#ki-080), [KI-081](known-issues.md#ki-081) (comment drift around `Agent`), [KI-083](known-issues.md#ki-083), [KI-084](known-issues.md#ki-084). |

## What a player can do today in the default launch

Command: `godot --path C.H.E.S.S`. `run/main_scene` is the PvP scene; the window is fullscreen (`window/size/mode=3`) at a 480x270 viewport with integer scaling. The extension must be built and the project imported once, otherwise `board_0.gd` does not parse ([getting-started](development/getting-started.md)). The behaviour below was read from `board_0.gd`. Selection, moving, mate detection and undo were exercised with synthetic input in a headless run for this page; the promotion picker was not driven in that run (a scripted click-and-button session that queened a pawn is recorded in [ui-and-scenes](architecture/ui-and-scenes.md#clicking-through-pvp-from-a-scenetree-script), and the pipeline check promotes through the API). Rendering on a real display was not inspected.

**Works**

| Feature | Behaviour |
|---|---|
| Click to move | Left-click a piece of the side to move to select it; click a highlighted target to move. Clicking the selected piece deselects it; clicking another own piece switches the selection. Pieces of the side not to move cannot be selected. |
| Legal-move hints | Every legal target of the selected piece gets a move marker, or a capture marker when it holds a piece. A pawn diagonal onto an empty square is drawn as a capture, which covers en passant. |
| Selection and auras | A selection frame and a per-piece-type aura are drawn under the selected piece. Only PvP has auras. |
| Last-move marker | Two animated markers (two frames at 2 fps) on the from and to squares, redrawn after an undo that leaves a previous move. |
| Promotion | Moving a pawn to the last rank opens a four-button picker (queen, rook, bishop, knight). Board input is blocked until one is chosen; there is no cancel. |
| Undo | Left arrow takes back one ply, down to the start position. There is no redo. Holding the key repeats and reprints the whole FEN history to the console each time ([KI-041](known-issues.md#ki-041)). |
| Rules | Castling, en passant, promotion and check legality are enforced by `Board.attempt_move`; a move is legal when the mover's own king is not attacked afterwards. |
| Quit | Q or Esc (key-down, no repeat). It also works while the promotion picker is open. |
| Seasonal art | King sprites and the king aura switch to Santa variants from 1 December to 6 January by system date (`is_christmas_season`). |
| Console output | The start FEN, the FEN after every move, and the game result are `print()`ed. The scene logs two engine errors on each completed move, each completed promotion and each undo that leaves a previous move to re-highlight; an undo back to the start position logs none ([KI-042](known-issues.md#ki-042)). |

**Missing** (entries with a register link; the full list is in [ui-and-scenes](architecture/ui-and-scenes.md#314-what-pvp-does-not-have))

| Missing | Evidence |
|---|---|
| Any on-screen result or check indicator | Probe: the runtime tree has 0 `Label` nodes, and `board_0.gd` never calls `is_check`. After checkmate the scene only prints "Game Over: Checkmate! Black wins!" ([KI-007](known-issues.md#ki-007)). |
| A game-over lock | Probe: after the scripted mate, a piece of the mated side was still selectable (it has no targets) and undo still worked. A 50-move draw is not terminal at all; play continues ([KI-007](known-issues.md#ki-007), [KI-017](known-issues.md#ki-017)). |
| Stalemate versus 50-move draw | One message, "Draw / Stalemate!", covers both ([KI-007](known-issues.md#ki-007)). |
| Repetition and insufficient-material draws | Not implemented in `Board` ([KI-018](known-issues.md#ki-018)). |
| New game, restart, return to menu | No code for any of them. The menu is disabled ([KI-043](known-issues.md#ki-043)). |
| Play against the computer | PvC is broken ([KI-001](known-issues.md#ki-001)) and not reachable from the default launch. |
| Custom start position | Only the disabled menu sets the `start_fen` root meta ([KI-043](known-issues.md#ki-043)); no launch route supplies one. |

Also absent, with no register entry: board flip (the grid mapping `grid_to_square` is fixed, White at the bottom), turn indicator, move list, captured pieces, clocks, resign and draw offer, drag and drop, redo, promotion cancel, keyboard play, sound (no audio file or node exists), and saving or loading a game.

## What is broken, ranked

Order: register severity first, then tier, most direct first. The register does not rank within a severity; the tiers are a presentation choice for this page.

| Tier | Meaning |
|---|---|
| T1 | Reached by the default launch. |
| T2 | Reached by the live release pipeline. |
| T3 | Reached by a shipped scene or script launched by hand (run directly). |
| T4 | Latent: no shipped scene or script reaches it today, or it is hidden behind another defect. |

All 12 blocker and major entries are listed. The 50 minor and 22 info entries are in the [register index](known-issues.md#index).

| Rank | Issue | Severity | Tier | What breaks | Reached from today |
|---|---|---|---|---|---|
| 1 | [KI-001](known-issues.md#ki-001) | blocker | T3 | PvC calls `set_board` and `run_iterative_deepening` on a `NeuralNet`, which has neither. `_ready` aborts and the game soft-locks after White's first move. README and CHANGELOGS still advertise PvC ([KI-043](known-issues.md#ki-043)). | The PvC scene |
| 2 | [KI-007](known-issues.md#ki-007) | major | T1 | No on-screen game result, no game-over lock, no distinction between stalemate and the 50-move draw. | Default launch |
| 3 | [KI-009](known-issues.md#ki-009) | major | T2 | CI never builds the extension; the export is predicted to fail at the first preset in every job, so nothing publishes. | Any push touching `CHANGELOGS.md` |
| 4 | [KI-010](known-issues.md#ki-010) | major | T2 | The release workflow fires on any branch and any edit of `CHANGELOGS.md`, with no gate; tag target and re-release behaviour are hazardous. | Any push touching `CHANGELOGS.md` |
| 5 | [KI-003](known-issues.md#ki-003) | major | T3 | The transposition table stores 16-bit scores: mate scores come back with the opposite sign and are not ply-normalised. | CvC (default material evaluation) |
| 6 | [KI-004](known-issues.md#ki-004) | major | T3 | The min branch stores fail-high results as exact entries; first reachable at root depth 5 for White, which is CvC's depth. | CvC |
| 7 | [KI-006](known-issues.md#ki-006) | major | T3 | CvC passes `res://assets/models/*.nn`, which C++ prefixes again, so CvC cannot load or save a model. Bare names work ([probe, testing-and-validation 7.5](development/testing-and-validation.md#75-network-round-trip)). | CvC at start and at game end |
| 8 | [KI-002](known-issues.md#ki-002) | major | T3 | NN evaluation is effectively constant 0, so a trained net cannot influence play. | CvC with the network enabled (not the default) |
| 9 | [KI-008](known-issues.md#ki-008) | major | T3 | `build_modules_macos.sh` exits silently before any scons call. | The script, run by hand on macOS |
| 10 | [KI-005](known-issues.md#ki-005) | major | T4 | `load_network` leaves training buffers unallocated: the first forward pass of a loaded net with hidden layers crashes the process; a loaded net without hidden layers survives `predict` and crashes in training. | No shipped scene while [KI-006](known-issues.md#ki-006) blocks the load; any script that calls bare-name `load_network` and then predicts, evaluates or trains |
| 11 | [KI-011](known-issues.md#ki-011) | major | T4 | The macOS preset exports to the project root, so the CI rename step fails on every macOS leg. | Hidden behind [KI-009](known-issues.md#ki-009) |
| 12 | [KI-012](known-issues.md#ki-012) | major | T4 | Release artifacts are zipped twice (Godot's zip, then the action's). | Hidden behind [KI-009](known-issues.md#ki-009) |

Minor entries that the default launch reaches: [KI-017](known-issues.md#ki-017) (the 50-move clock wraps at 256 and play continues past the draw), [KI-018](known-issues.md#ki-018), [KI-041](known-issues.md#ki-041) and [KI-042](known-issues.md#ki-042).

Dependencies between entries, from the register's own Reachable-from and Impact lines:

- Fixing [KI-006](known-issues.md#ki-006) alone exposes [KI-005](known-issues.md#ki-005) (crash on a loaded net) and makes [KI-002](known-issues.md#ki-002) apply to every run that loads a model.
- Fixing [KI-009](known-issues.md#ki-009) alone exposes [KI-011](known-issues.md#ki-011), [KI-012](known-issues.md#ki-012) and [KI-045](known-issues.md#ki-045); the release doc lists the rest ([release-and-ci](development/release-and-ci.md#defects-hidden-behind-the-first-failure)).
- Fixing [KI-001](known-issues.md#ki-001) alone leaves [KI-038](known-issues.md#ki-038) (the human cannot pick a colour, game over is console-only).

Sequencing of fixes is in [roadmap](roadmap.md).

## What is verified and how

All runs below are single runs on one machine (Godot 4.7.2 stable, Flatpak build, the prebuilt Linux debug library, a scratch copy of `C.H.E.S.S/`). The repository was not written to. The library's provenance is Unknown ([Snapshot](#snapshot)).

### Perft

Re-run for this page with a SceneTree script that sums the values of `Board.get_perft_analysis(depth)` and compares them with the expected counts. The six positions and their FENs are in [testing-and-validation](development/testing-and-validation.md#3-perft-reference-values).

| Position | Counts, depth 1 to 4 or 5 | Result |
|---|---|---|
| start | 20 / 400 / 8,902 / 197,281 / 4,865,609 | match, 5 depths |
| kiwipete | 48 / 2,039 / 97,862 / 4,085,603 | match, 4 depths |
| pos3 | 14 / 191 / 2,812 / 43,238 / 674,624 | match, 5 depths |
| pos4 | 6 / 264 / 9,467 / 422,333 | match, 4 depths |
| pos5 | 44 / 1,486 / 62,379 / 2,103,487 | match, 4 depths |
| pos6 | 46 / 2,079 / 89,890 / 3,894,594 | match, 4 depths |

26 cells, 0 mismatches, and `get_fen()` was unchanged after perft on every position. The expected counts were recalled from the widely published perft tables; no reference engine or table is in the repository, so they were not checked against one offline (Inferred). Deeper values (depth 5 and 6 of the harder positions) were observed once in a standalone harness only and are in the testing doc. Perft exercises only the fast pipeline; it validates neither the UI path, game end, clocks nor the Zobrist hash ([testing-and-validation](development/testing-and-validation.md#23-what-perft-validates-and-what-it-does-not)).

The register reports that a separate standalone harness, built outside the repository from the sources against stub headers, found hash, piece lists and king caches consistent over 600 random games (117,068 plies) ([KI-063](known-issues.md#ki-063)). A re-run of the prebuilt harness binary `walk` on 2026-11-27 printed `plies=117068` and 0 for every inconsistency counter (fixed seed 12345, 600 games). That harness covers `board.cpp` and `zobrist.cpp` only, not the Godot container types ([testing-and-validation](development/testing-and-validation.md#6-what-the-audit-did-once-not-committed)).

### Other probes run for this page

| Probe | Result |
|---|---|
| Headless import of a fresh scratch copy | Exit 0; `.godot/extension_list.cfg` was created. Earlier audit runs saw exit 134 on some first imports ([testing-and-validation](development/testing-and-validation.md#41-prerequisites)); this one did not. |
| Bound API read-back | `ClassDB.class_get_method_list(class, true)` on the loaded library: `Board` 22, `Agent` 13, `NeuralNet` 12 own methods. The names equal the `D_METHOD` names in `board.cpp`, `agent.cpp` and `neural_network.cpp`. This checks the bound surface only, not the engine internals. |
| `pipeline_check.gd` recipe | 120 seeded random games, 14,150 plies, UI and fast legal-move sets equal before every move, every game undone to its start FEN, 0 failures. It reached 17 castles, 1 en passant and 106 promotions, so en passant coverage is thin ([recipe](development/testing-and-validation.md#44-pipeline_checkgd)). |
| Smoke runs with `--quit-after 30` (all five scenes) | All five exited 0 on a re-run for this page, including CvC (0.7 s wall time); [testing-and-validation 7.6](development/testing-and-validation.md#76-scene-smoke-tests) reports the same. PvC printed its script error and still exited 0, so the exit status says nothing about health. |
| CvC without `--quit-after` | Run for 40 s under `timeout`: the game finished, but the scene does not exit on its own, and the saved log ends with the shell's `Terminated` line ([KI-039](known-issues.md#ki-039)). The wrapper's exit status was not recorded. |
| PvP runtime tree | 32 piece sprites at start, 4 promotion buttons in a hidden panel, a hidden `TextureButton` and a hidden `BGStensil`, 0 `Label` nodes. |
| Scripted PvP session (f2f3, e7e5, g2g4, d8h4) | Final FEN `rnb1kbnr/pppp1ppp/8/4p3/6Pq/5P2/PPPPP2P/RNBQKBNR w KQkq - 1 3`, `get_game_result()` 2, console line "Game Over: Checkmate! Black wins!". A click on a2 then selected the pawn. Left arrow reduced the move count from 4 to 3 and the result returned to 0. The run logged 10 `SpriteFrames already has animation 'default'` errors: two for each of the four moves and two for the undo, which left three moves to re-highlight ([KI-042](known-issues.md#ki-042)). |
| Search probes | Mate in one (`6k1/5ppp/8/8/8/8/8/R3K3 w`): a1a8, score 99999. Hanging queen: exd5, score 100. In both, the returned move was legal and the FEN was unchanged. |
| Forced mate in 3 (`8/R7/2R5/8/8/8/2K5/5k2 w`), `run_iterative_deepening` | Depths 5 and 6 returned a7a1 with score 1000, not a mate score. Depth 7, run afterwards in the same process, returned a mate score (99993). The register's fresh-process runs returned 1000 at all three depths ([KI-003](known-issues.md#ki-003)); the difference fits the never-cleared shared table ([KI-027](known-issues.md#ki-027)) and was not investigated further. |
| NN evaluation | `[781, 16, 1]` ReLU net, network enabled, FEN `4k3/8/2p5/3p4/8/8/8/3QK3 w - - 0 1`: `evaluate(8)` = `evaluate(16)` = 0 where material gives 700, and a depth-2 search returned d1d5 (Qxd5) with score 0 ([KI-002](known-issues.md#ki-002)). A `[781, 1]` net with all-zero weights and bias 20.0 returned 1 for both colours, and with bias 0.0 or 7.0 returned 0: the output is a sigmoid in [0, 1] cast to `int`, so 0 is the only value a net can return until its output saturates at 1.0 (`SIGMOID_LUT_RANGE` is 8). |
| CvC, default constants (40 s window) | Two model-load errors, "Neural Network Disabled" for both agents, 108 plies, "Checkmate! Black wins!", "Average loss: 0.000000", two "Cannot save uninitialized network" errors. The scene's log holds 108 "completed search" lines totalling 3,085 ms. |
| CvC, `LOAD_MODELS_ON_START = false` (scratch copy only) | Both nets initialised as `[781, 256, 128, 1]`, 43 plies ending "Checkmate! White wins!", average loss 0.065011 over 86 positions, two "Cannot open file for writing: res://models/res://assets/models/..." errors. The log holds 43 "completed search" lines totalling 56,340 ms, the longest 3,624 ms; the last (the mating move) is a depth-1 search of 0 ms. The cause of the slower search was not investigated. |
| Perft scene | Start-position depth 5 took 524.9 ms in the first run and 511.8 ms and 517.6 ms in two re-runs (the scene's own table shows about 9.3 to 9.5 million nodes per second). Single timings on one machine, not a benchmark. |
| Binaries | `file`, `objdump` and `nm -D` on the four libraries as described in the Build rows. |

### Not verified

- Rendering and input on a real display: fullscreen behaviour, mouse and keyboard on a live window, and how the art looks. Only synthetic input in headless runs was used.
- Which source revision built the local libraries ([Snapshot](#snapshot)). The match with `cdb5f3b` is Inferred from the API read-back and the probe results.
- Godot 4.5 and 4.6 runtimes, including loading the extension and the 4.7-saved export presets (CI uses 4.5, [KI-050](known-issues.md#ki-050)).
- Loading the extension on Windows or macOS, any native Windows or macOS build, and any macOS binary.
- A clean scons rebuild from this commit. Scons was not run for this page.
- Any CI run. The release workflow, the double-zip behaviour and the macOS rename failure are static traces plus local probes ([KI-009](known-issues.md#ki-009), [KI-011](known-issues.md#ki-011), [KI-012](known-issues.md#ki-012)). Whether `BUTLER_API_KEY` is valid and what the December 2025 runs did are Unknown.
- The contents of the two release assets, how they were built, and whether any exported executable runs.
- Zobrist hash, piece-list and king-cache consistency from GDScript: those fields are not bound ([api-board](reference/api-board.md)). The standalone harness above covers them outside the engine.
- Playing strength, training effectiveness and long-run stability. Only functional probes were made.

## Root README versus reality

Here "the README" and "the root README" mean the repository-root `README.md`, which is partly stale ([KI-057](known-issues.md#ki-057) to [KI-059](known-issues.md#ki-059)); this section checks its claims against the code. "Implemented" means the feature works as described. "Partial" means a user-visible prototype or a reduced form exists but not as the README describes it. "Broken" is used once, for a mode the README lists as present that fails when run. The per-feature constraints and the planned-feature mapping are owned by [game-design](design/game-design.md#planned-features-status-and-constraints).

### "Current Features"

| README claim | Status | Evidence |
|---|---|---|
| Complete rules: move generation, validation, castling, en passant, promotion | Implemented | Perft match and the pipeline differential above. Hazards only on inconsistent FENs ([KI-013](known-issues.md#ki-013), [KI-014](known-issues.md#ki-014)). |
| FEN import and export | Implemented | `setup_board` and `get_fen`; input is not validated ([KI-014](known-issues.md#ki-014)) and the en passant square is emitted after every double push ([KI-064](known-issues.md#ki-064)). |
| Move history and undo | Implemented | `get_moves`, `revert_move`; the PvP Left-arrow undo ([KI-041](known-issues.md#ki-041)). |
| "Checkmate, stalemate, and draw condition recognition" | Partial | Checkmate, stalemate and the 50-move rule only; no repetition or insufficient material ([KI-018](known-issues.md#ki-018)); the clock wraps at 256 ([KI-017](known-issues.md#ki-017)). |
| "Classic material and positional evaluation" | Partial | Material only ([KI-070](known-issues.md#ki-070)). |
| Alpha-beta pruning | Implemented | `Agent` search; related table bugs [KI-003](known-issues.md#ki-003), [KI-004](known-issues.md#ki-004). |
| Transposition tables with Zobrist hashing | Partial | Present and used on every search; two major bugs and a table shared by all agents ([KI-003](known-issues.md#ki-003), [KI-004](known-issues.md#ki-004), [KI-027](known-issues.md#ki-027)). |
| MVV-LVA move ordering | Implemented | `Agent::score_move`; it also orders the table move, promotions, killers and history ([search-and-evaluation](architecture/search-and-evaluation.md)). |
| Iterative deepening | Implemented | `Agent.run_iterative_deepening`, depth-limited only. |
| Neural-network agent structure, "foundation laid" | Partial | Network, 781-feature encoder, trainer and `.nn` format exist; evaluation is effectively constant 0 ([KI-002](known-issues.md#ki-002)). The README also calls it "placeholder" and says there is no save or load; the code is further along than that ([KI-059](known-issues.md#ki-059)). |
| PvP | Implemented | The default launch. |
| PvC, "with all optimizations enabled" | Broken | [KI-001](known-issues.md#ki-001). |
| Perft mode, "validating move generation accuracy" | Partial | Prints counts and compares nothing ([KI-040](known-issues.md#ki-040)). |
| Click-to-move board with move hints; highlight overlays | Implemented | PvP and Perft scenes; PvC is broken and CvC has no input. |
| Pixel art, 16x16 tiles, all pieces in both colours | Implemented | 26 atlas slices include 12 base piece slices and 2 seasonal kings ([visual-and-ui-design](design/visual-and-ui-design.md)). |
| Custom pixel font | Partial | `SheepyK4.ttc` exists; only the disabled menu loads it. The live PvP scene draws no text. |
| 480x270 viewport | Implemented | `project.godot`. |
| Godot Engine 4.5 | Partial | Project saved by 4.7, CI on 4.5 ([KI-050](known-issues.md#ki-050)). |
| C++ modules `board`, `agent`, `neural_network`, `zobrist` | Implemented | All four are built into one library; `register_types.cpp` registers `Board`, `NeuralNet` and `Agent`. |
| Aseprite workflow with the Aseprite Wizard addon | Partial | The `.aseprite` sources are tracked; the addon is not in the repository ([KI-077](known-issues.md#ki-077)). |

### "Planned Features"

Status word and a short evidence clause per row; the constraints from the register are in [game-design](design/game-design.md#planned-features-status-and-constraints). Of the 11 items, 8 are Not started and 3 are Partial.

| README item | Status | Evidence |
|---|---|---|
| Engine Building Mechanics | Not started | No engine-definition type or builder UI. GDScript can set the network layout, activations and weights, the `use_neural_network` flag, the search entry point and depth, and per-call learning rates, but nothing presents these as a player choice. |
| Team Management | Not started | Nothing models a roster; CvC wires one Agent per colour in a script. |
| Multiplayer Battles | Not started | No networking code or server component (a search of `scenes/`, `modules/` and `project.godot` for networking classes found none). |
| Tournament Mode | Not started | No lobby, bracket or result storage. |
| Engine Upgrades | Not started | No unlock state, progression or persistence location ([KI-074](known-issues.md#ki-074)). |
| Neural Network Training | Partial | A trainable MLP, training calls and the CvC harness exist; there is no player-facing UI, and persistence and play influence are broken ([KI-006](known-issues.md#ki-006), [KI-002](known-issues.md#ki-002)). |
| Advanced Move Ordering Options | Not started | One fixed ordering and no selector. |
| Performance Analytics | Partial | Console prints only: the Perft scene prints nodes per second and CvC prints per-search time and depth. `Agent` has no counters (static, `agent.h` and `agent.cpp`). |
| Spectator Mode | Partial | Local only: the CvC scene shows an engine-versus-engine game, but it takes no input, has no quit key and has no spectator role or remote feed ([KI-039](known-issues.md#ki-039)). |
| Replay System | Not started | In-memory `fen_history` and undo only; no record format, storage or forward stepping. |
| Audio System | Not started | No audio file or audio node. |

## Measurements

Taken on 2026-11-27 from the working tree at `cdb5f3b`; the commands are in [How to update this page](#how-to-update-this-page). Line counts are physical lines (`wc -l`), blanks and comments included.

| Measure | Value |
|---|---|
| C++, `Board` (`board.cpp` 1,624, `board.h` 291) | 1,915 lines |
| C++, `Agent` (`agent.cpp` 896, `agent.h` 205) | 1,101 lines |
| C++, `NeuralNet` (`neural_network.cpp` 865, `neural_network.h` 175) | 1,040 lines |
| C++, Zobrist (`zobrist.cpp` 63, `zobrist.h` 44) | 107 lines |
| C++, registration (`register_types.cpp` 41, `register_types.h` 11) | 52 lines |
| **C++ total** (10 files) | **4,215 lines** |
| GDScript, live scene scripts (`board_0.gd` 411, `player_vs_computer.gd` 572, `computer_vs_computer.gd` 573, `perft_analysis.gd` 485, `main.gd` 215) | 2,256 lines, 5 files |
| GDScript, orphaned (`player_vs_player.gd` 363, `window_dpi.gd` 32; referenced by nothing, [KI-076](known-issues.md#ki-076)) | 395 lines, 2 files |
| **GDScript total** | **2,651 lines, 7 files** |
| Scene files (`.tscn`) | 5 files, 199 lines (153 are the PvP scene, which embeds two images as text) |
| Build (`SConstruct` 36, `build_modules.sh` 240, `build_modules_macos.sh` 104, `requirements.txt` 1) | 381 lines |
| CI (`deploy.yml` 217, `discord-commits.yml` 105) | 322 lines |
| Config (`project.godot` 48, `export_presets.cfg` 397, `gdexample.gdextension` 13) | 458 lines; 3 export presets |
| Existing docs outside `docs/` (`README.md` 280, `TRAINING_GUIDE.md` 484) | 764 lines |
| Scenes | 5: four mode scenes (PvP, PvC, CvC, Perft) and the main menu; 1 is the default; 3 of the 4 mode scenes run (PvP, CvC, Perft) |
| Classes registered by the extension | 3: `Board`, `NeuralNet`, `Agent` |
| Bound methods (`ClassDB::bind_method`) | `Board` 22; `NeuralNet` 12; `Agent` 13 of its own plus the 12 it inherits, so 25 callable on an `Agent`; 47 distinct in total |
| Bound signals, properties, static methods | 0, 0, 0 (no `ADD_SIGNAL`, `ADD_PROPERTY` or `bind_static_method` anywhere in `modules/`) |
| Art assets | `board_sheet.png` 112x64 with 26 slices (14 piece, 5 highlight, 7 aura); 3 background PNGs at 480x270; 1 font; 2 Aseprite sources |
| Native libraries present locally | 4 (Linux and Windows, debug and release); 6 are named by the manifest |
| Register entries | 84: blocker 1, major 11, minor 50, info 22 |
| Register by kind | bug 22, risk 17, ci 10, stale-doc 12, tech-debt 12, missing-feature 6, build 5 |
| Register by status | 83 Open; 1 recorded as fixed in an uncommitted working tree only ([KI-082](known-issues.md#ki-082)) |
| Automated tests | 0 (no tracked file name contains `test` or `spec`; no PR-time workflow) |

## How to update this page

1. Change a status only after re-running the evidence for it. Use the recipes in [testing-and-validation](development/testing-and-validation.md) for the engine rows and a `--quit-after` smoke run for scene rows. If you could not re-run something, leave the old status and say so in the Evidence cell.
2. Use only the five statuses in [Status definitions](#status-definitions); a short qualifier in the cell, such as "predicted", is allowed. Every status needs an evidence link, a probe or a "Static" label. Write Unknown rather than guess.
3. When a register entry is fixed, set its Status in [known-issues](known-issues.md) first, then edit the rows, the ranking and the counts here that cite it. Add new entries to the register at the end and cite them here; do not renumber.
4. Recompute the measurements from the repository root:

```bash
wc -l C.H.E.S.S/modules/*.cpp C.H.E.S.S/modules/*.h
wc -l C.H.E.S.S/scenes/*/*.gd C.H.E.S.S/window_dpi.gd C.H.E.S.S/scenes/*/*.tscn
grep -c 'ClassDB::bind_method' C.H.E.S.S/modules/board.cpp C.H.E.S.S/modules/agent.cpp C.H.E.S.S/modules/neural_network.cpp
grep -o '\*\*Severity:\*\* [a-z]*' docs/known-issues.md | sort | uniq -c
grep -o '\*\*Kind:\*\* [a-z-]*' docs/known-issues.md | sort | uniq -c
git ls-files | grep -ciE 'test|spec'
```

5. Bump the header date, commit and method only for what you re-verified, and run the self-checks in [conventions](development/conventions.md#57-add-a-doc-and-keep-docs-current).
6. Update this page in the same change as any scene, mode or build change ([conventions](development/conventions.md) lists which docs each change touches).

## Related documents

[docs index](README.md) (reading order and doc map), [roadmap](roadmap.md), [known-issues](known-issues.md), [overview](architecture/overview.md), [ui-and-scenes](architecture/ui-and-scenes.md), [testing-and-validation](development/testing-and-validation.md), [release-and-ci](development/release-and-ci.md), [game-design](design/game-design.md), [glossary](glossary.md).
