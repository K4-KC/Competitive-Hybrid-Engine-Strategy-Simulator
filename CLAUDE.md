# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

C.H.E.S.S. is a Godot 4 pixel-art chess game. The Godot project root (`res://`) is the `C.H.E.S.S/` subdirectory, not the repo root. All chess rules and AI live in a C++ GDExtension (`C.H.E.S.S/modules/`) built with SCons against a separately cloned `godot-cpp/`. GDScript scenes in `C.H.E.S.S/scenes/` provide the UI. Escape the dots in `C.H.E.S.S` when using it in a regex. Export output paths contain spaces and parentheses, so quote them.

## Building the GDExtension

Prerequisites: `godot-cpp/` must be cloned at the repo root on branch `4.5` (it is gitignored: `git clone -b 4.5 https://github.com/godotengine/godot-cpp.git`), and SCons must be installed (`pip install -r requirements.txt`). Run scons from the repo root. In a git worktree, `godot-cpp` is a symlink to the main checkout's clone (the `/godot-cpp` ignore rule covers both).

```bash
scons platform=linux target=template_debug -j$(nproc)                  # the build the editor / `godot --path` load (manifest's linux.debug entry)
scons platform=linux target=template_release -j$(nproc)
scons platform=windows target=template_debug use_mingw=yes -j$(nproc)  # MinGW cross-compile from Linux/WSL
scons platform=linux target=template_debug compiledb=yes               # also writes compile_commands.json
scons platform=linux target=template_debug debug_symbols=yes          # symbols without changing the output name
```

`build_modules.sh` (Linux/WSL, all platforms) and `build_modules_macos.sh` (native Mac) are interactive wrappers around these commands, but both are unreliable: `build_modules_macos.sh` exits silently at its first `((BUILD_COUNT++))` under `set -e` and never builds, and `build_modules.sh` assumes `nproc` and an OSXCross macOS toolchain. Call scons directly.

- Output goes to `C.H.E.S.S/bin/libkCC_modules.<platform>.<target>.<arch>.{so,dll}`. The name must match an entry in `C.H.E.S.S/bin/gdexample.gdextension`, or the extension fails to load. Godot logs a "GDExtension dynamic library not found" error, which is easy to miss among the parse errors that follow. These options change the suffix and break the match: `dev_build=yes`, `precision=double`, `threads=no`, `target=editor`, any arch other than x86_64 on Linux/Windows (including the auto-detected default on an ARM host), and any arch other than `universal` on macOS. macOS output is forced to `.so` in `SConstruct` to match the manifest.
- New `.cpp` files must sit directly in `C.H.E.S.S/modules/`, because the Glob is not recursive. Objects go to `build_cache/<platform>/`.
- The code is compiled with `-fno-exceptions`, and `NDEBUG` is defined for both template targets, so `assert()` does nothing.
- The manifest has no `reloadable = true`, so the editor won't hot-reload the library. Restart the editor or game after rebuilding.
- The binaries are gitignored. On a fresh clone, every script that uses `Board`/`Agent`/`NeuralNet` as a type fails to parse until the extension is built.

## Running and testing

There is no test suite, linter, or formatter config, and no Godot binary in the repo.

```bash
godot --headless --path C.H.E.S.S --editor --quit    # one-time headless import (creates C.H.E.S.S/.godot/)
godot --headless --path C.H.E.S.S --script <file.gd> # run a throwaway `extends SceneTree` script; call quit() at the end
```

- `godot --path C.H.E.S.S` boots straight into the PvP board (`run/main_scene` is `scenes/player_vs_player/player_vs_player.tscn`), fullscreen (`window/size/mode=3`) at a 480x270 viewport with integer scaling. The bare `scenes/main/main.tscn` menu is bypassed: `setup_main_menu_ui()` is still commented out, so its mode buttons never appear (its scene paths now point at the real files). To try another mode, run its `.tscn` directly (e.g. `godot --path C.H.E.S.S res://scenes/perft_analysis/perft_analysis.tscn`). Scenes never quit on their own, so wrap non-interactive runs in `timeout`. Only the PvP board (Q or Esc) and `main.gd` (Q) handle a quit key; PvC, CvC, and Perft have none, and fullscreen has no close button.
- **Checking move-generation changes:** write a SceneTree script that does `Board.new()`, then `setup_board(fen)`, sums `get_perft_analysis(d).values()` for `d >= 1` (`d = 0` effectively never returns), and calls `quit()`. Expected values: start position 20 / 400 / 8902 / 197281 / 4865609. The start position never castles or promotes, so also test Kiwipete (`r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1` → 48 / 2039 / 97862). The Perft scene prints the same counts but compares them against nothing, and its per-move divide covers only the final depth (`perft_max_depth`).
- Perft only exercises the *fast* move pipeline (see below). It does **not** validate UI move legality or game-end detection.

## Architecture

### C++ layer (`C.H.E.S.S/modules/`)

`register_types.cpp` (entry symbol `chess_ai_library_init`) registers `Board` (Node2D), `NeuralNet` (Node2D), and `Agent` (extends `NeuralNet`). GDScript only sees methods bound in each class's `_bind_methods`. To expose one, add a `ClassDB::bind_method` line, rebuild, and restart the editor.

**Board** (`board.h/.cpp`) is the entire rules engine.
- It is a `uint8_t squares[64]` mailbox: index `rank*8 + file`, a1=0, h8=63. A piece byte combines the type in the low 3 bits (P=1 N=2 B=3 R=4 Q=5 K=6) with the color (8=white, 16=black). These are unbound `#define`s, so each board-drawing script redeclares them as GDScript consts.
- **Two color conventions.** `get_turn()` and Board's color params (`is_check`, `is_checkmate`, `get_all_possible_moves`, ...) use 0=white/1=black. Agent's `evaluate`, `get_features_for_color`, and `train_on_current_position` take 8/16.
- **Two duplicated move-generation pipelines.** A rule change or bug fix must be applied to both.
  1. *UI/Array path*: `get_legal_moves_for_piece` → `add_*_moves`/`can_castle_*` → `would_be_in_check_after_move` filter. `make_move_internal` fills a `Move` record that its public callers (`attempt_move`, `commit_promotion`, `make_move`) push onto `move_history`. `revert_move` pops the record and calls `revert_move_internal`. This path maintains the halfmove/fullmove clocks and backs `is_checkmate`/`is_stalemate`/`is_game_over`/`get_game_result`.
  2. *Fast path*: `MoveList`/`FastMove` (flags 1=capture, 2=en passant, 4=castling, promotion type `<<3`). `generate_all_pseudo_legal` iterates piece lists. `make_move_fast`/`unmake_move_fast` skip history and clocks, and callers must snapshot ep, castling, and hash before making a move. Perft and Agent search use this path. The make, test-own-king, unmake legality sequence is repeated in `has_legal_moves`, `count_all_moves`, and `get_perft_analysis`.
  Neither path detects pins. A move is legal if making it does not leave the mover's own king attacked.
- **Legal-move queries are not read-only.** `would_be_in_check_after_move` (reached via `get_legal_moves_for_piece`, `get_all_possible_moves`, and one branch each of `is_stalemate`/`is_checkmate`) and `has_legal_moves` (via `const_cast` despite being `const`) temporarily write `squares[]` and the king cache. `get_turn`, `get_piece_on_square`, `get_fen`, `get_moves`, and `is_check` are genuine reads. The thread rule below still stands as a data-race rule: no Board call from the main thread while a worker owns the Board.
- **Piece lists** (`white_piece_list`/`black_piece_list`, squares only) feed the fast path and Agent eval. Any code that persistently writes `squares[]` must update them, removing *before* overwriting because the list is picked by the piece's color bits. The bound `set_piece_on_square` does **not** update them.
- Game end covers checkmate, stalemate, and the 50-move rule, but not repetition or insufficient material. The 50-move rule is an automatic draw at `halfmove_clock >= 100`, and that clock is a `uint8_t` that wraps at 256. `get_game_result()` returns 0=ongoing, 1=white wins, 2=black wins, 3=draw (3 covers both stalemate and the 50-move draw). The live PvP scene only `print()`s the result and does not lock play.
- `Board._ready()` resets to the start position, so call `setup_board(fen)` *after* `add_child(board)`. A Board that is never added to the tree stays empty until `setup_board`.
- Human move protocol: `attempt_move(from, to)` returns 0 (rejected), 1 (made), or 2 (promotion pending, board unchanged). On 2, call `commit_promotion("q"|"r"|"b"|"n")`. The bound `make_move(from, to)` skips legality and turn checks and always promotes to queen. It is how AI moves are applied.

**Agent** (`agent.h/.cpp`) inherits `NeuralNet`, so each Agent has its own weights. It holds a non-owning `Board*` (`set_board`) and searches by making and unmaking moves **in place on that shared Board**.
- Search is alpha-beta minimax. White maximizes, black minimizes, and iterative deepening goes by depth only. There is no quiescence, time limit, or stop flag. Search logic exists in **four copies**: the max and min branches of `minimax_internal`, plus the root loops in `get_best_move` and `run_iterative_deepening`. Changes to search, ordering, or the TT must go into all four.
- Score convention: minimax assumes leaf scores are centipawns from white's side. The material path does this: `evaluate_material()` takes no arguments, and the material branch of `Agent::evaluate(color)` ignores `color`. The NN branch of `evaluate()` does not: features are mirrored for black, the targets are side-relative `score_to_target` = sigmoid(cp/600), and the sigmoid output in [0, 1] is cast straight to `int`, so every non-terminal NN leaf scores 0 in practice. TT scores are stored as `int16_t`, so a mate score (`CHECKMATE_SCORE` = 100000 minus ply) wraps and comes back with the **opposite sign** (99997 becomes -31075), and mate scores are stored ply-absolute with no ply normalisation.
- The transposition table is static and process-wide: all Agent instances share it, and it is never cleared. Results come back as `{from, to, score[, depth]}`, with no promotion piece.

**NeuralNet** (`neural_network.h/.cpp`) is a dense MLP with runtime-defined layer sizes, trained by SGD, using a binary `.nn` format. The input is the 781-feature encoding built in `Agent::extract_features`.
- `save_network`/`load_network` always prepend `res://models/` and append `.nn` only if the name does not already end with it, so pass bare names (`"white_agent"`); full `res://` or `user://` paths become `res://models/res://...`. Saves land in `C.H.E.S.S/models/`, which is not gitignored. `res://` is read-only in exports.
- `load_network` allocates `activations` but not `z_values`, `deltas`, or the gradient buffers, so the first forward pass through a hidden layer segfaults, and `train_single_example` crashes even for a net with no hidden layer. Call `initialize_neural_network` with the same layer sizes **before** `load_network`; calling it after re-randomises the loaded weights.

### GDScript layer (`C.H.E.S.S/scenes/`)

- Each mode scene is self-contained. `_ready` creates its own `Board`, reads an optional `get_tree().root.get_meta("start_fen")`, and draws pieces and highlights from the Aseprite atlas `assets/sprites/board_sheet.{png,json}` (16x16 slices). The board background is a separate texture node in each `.tscn`.
- **There is no shared base class or helper.** Piece consts, asset loading, board drawing, and coordinate conversion are copy-pasted across `player_vs_player/board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, and `perft_analysis.gd`. Input and promotion UI are copied too, except in CvC. The copies have drifted (e.g. only PvP has auras, animated highlights, and seasonal sprites). A fix in one usually needs repeating in the others.
- Rendering is pull-based: `refresh_visuals()` polls `get_piece_on_square` for all 64 squares. C++ emits no signals.
- Scene grid coords are `Vector2i(file, 7 - rank)`. The bound `Board.pos_to_coords` returns `Vector2i(rank, file)` and no scene uses it, so don't mix the two.
- PvP: the scene root has no script, and the logic lives in `board_0.gd` on the `CanvasLayer/board0` TextureRect. `player_vs_player/player_vs_player.gd` is orphaned dead code that preloads deleted assets (it also uses the old 64px `TILE_SIZE`).
- PvC, CvC, and Perft run search or perft on a GDScript `Thread` against the live `Board`, and the C++ side has no locking. While `ai_thinking`/`is_analyzing` is set, the main thread must not call *any* Board method. PvC and CvC return the result via `call_deferred`. Perft prints from the worker thread.
- `computer_vs_computer.gd` is the NN training harness: two Agents share one Board. Config is top-of-script consts (`LOAD_MODELS_ON_START`, `MODEL_*_PATH`, `LEARNING_RATE`, ...) plus `var TRAINING_MODE` (0=none, 1=heuristic, 2=distillation). Training runs on the main thread after each move.
- The `WindowDpi` autoload was removed (it forced a 512x512 content scale and resized the window, which broke the 480x270 fullscreen UI). `window_dpi.gd` is now an unreferenced leftover, so don't re-add it without checking the PvP layout. Every live scene draws with `TILE_SIZE = 16` and `BOARD_OFFSET = (8, 8)`, so the board is 128px (8 x 16) inside the 480x270 viewport. `BOARD_OFFSET` is the half-tile centring offset for `Sprite2D` positions, not a margin. In PvP the board texture sits at x 176..304, y 72..200.
- `.tscn` files reference scripts and textures by uid, so move a `.gd`'s `.gd.uid` sidecar with it. Hard-coded `res://` strings (`change_scene_to_file`, `load()`) are not uid-tracked.

## Known broken or stale

- PvC (`player_vs_computer.gd`) does `NeuralNet.new()` and then calls `set_board`/`run_iterative_deepening`. Those are bound only on `Agent`, so `_ready` aborts at that call (before `setup_ui`, so nothing is drawn), White can make one move, and then `make_ai_move()` crashes on the null `thinking_label` with `ai_thinking` left true, which blocks all further input including undo.
- CvC passes `res://assets/models/*.nn` to `load_network`/`save_network`, which C++ turns into `res://models/res://assets/...`. With the default `LOAD_MODELS_ON_START = true`, the load fails (logged once per agent) and the nets are never initialised, because `initialize_neural_network` only runs in the `else` branch. Training returns 0.0 loss every move, and the game-end save fails with "Cannot save uninitialized network". With `LOAD_MODELS_ON_START = false` the nets train, but the save fails on the doubled path instead.
- 84 verified defects, hazards, and doc-drift items (ids KI-001 to KI-084) are catalogued in `docs/known-issues.md`. Check it before assuming a behaviour is intended.
- `TRAINING_GUIDE.md` has outdated source paths (`src/`, `keychan-chess/`), model paths, and NN-eval claims. The README mentions Stockfish, which is neither in the repo nor used by code. Its "C++: use tabs" instruction doesn't match the actual code, which uses 4 spaces.
- Godot versions: the project was last saved by **4.7** (`config/features`; the 4.7 editor also moved the export presets' `runnable` flags into a `[runnable_presets]` section), while CI (`deploy.yml`) and the README use 4.5. godot-cpp `4.5` with `compatibility_minimum = "4.5"` still loads in newer editors, so don't bump it unless CI moves too.

## CI and repo conventions

- **Pushing any change to `C.H.E.S.S/CHANGELOGS.md`, on any branch, triggers a public release** through `deploy.yml` (itch.io, GitHub Release, Discord). The version comes from the first `## ` header, and a `-` in it marks a prerelease. Don't edit the file unless you are cutting a release. CI never builds the GDExtension, and the Godot export then fails at the first preset in each matrix job ("Failed to copy shared object"), so no zip is produced and the itch.io, GitHub Release, and Discord steps never run. Until CI builds or stages the library, the trigger is hazardous but nothing gets published. Export preset names `windows`/`linux`/`macos` must stay unchanged. Separately, every push, branch, and PR event is posted to Discord (`discord-commits.yml`).
- Indentation: C++ uses 4 spaces, GDScript uses tabs. `.gitattributes` enforces LF line endings.
- **No AI attribution anywhere.** Do not credit AI as an author or co-author in commit messages, PR descriptions, issues, review comments, or release notes. That means no `Co-Authored-By: Claude ...` trailers and no "Generated with Claude Code" lines.
