# Architecture overview

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `project.godot`, `main.gd`, `board_0.gd`, the other scene scripts, `register_types.cpp`, the three class headers and the relevant `.cpp` bodies, `SConstruct`, the GDExtension manifest and `.gitignore`, git history checks of which files are tracked (at `cdb5f3b` and at the checked-out HEAD `c6edbcc`), plus headless runtime probes in Godot 4.7.2 against a scratch copy of the project with the prebuilt Linux debug extension. **Audience:** contributors and maintainers.

## 1. What the project is today

C.H.E.S.S. is a Godot 4 pixel-art chess application (480x270 viewport, integer scaling, fullscreen) whose rules and AI live in a C++ GDExtension. The README's vision is a competitive meta-game: players build, tune and field their own chess engines, manage rosters, and fight in multiplayer battles and tournaments. The README itself files all of that under "Planned Features". None of it exists in the code: there is no networking code, no engine-building or roster scene, and no progression. See [game-design.md](../design/game-design.md) for how the code maps to the vision.

What exists is a rules engine (`Board`), a material-only alpha-beta searcher with iterative deepening, a process-wide transposition table, and killer/history/MVV-LVA ordering (`Agent`), plus a trainable dense network scaffold (`NeuralNet`) whose output currently cannot influence play ([KI-002](../known-issues.md#ki-002)). Launching the project opens local two-player chess (PvP). PvC, CvC, Perft and the main menu exist as scenes but cannot be reached from the default launch ([KI-043](../known-issues.md#ki-043)), and PvC is broken ([KI-001](../known-issues.md#ki-001)). Per-mode state is in [status.md](../status.md).

To build and run first, read [getting-started.md](../development/getting-started.md). Terms such as alpha-beta, MVV-LVA, transposition table, perft and Zobrist are defined in [glossary.md](../glossary.md). A default launch needs a built extension (section 2) and a one-time project import that creates `C.H.E.S.S/.godot/` (section 3).

Statements below marked "probe" come from headless Godot runs, either a scene launch or a `SceneTree` script. The recipes to repeat them are in [testing-and-validation.md](../development/testing-and-validation.md#4-headless-recipes) and, for driving the PvP board with synthetic clicks, in [ui-and-scenes.md](ui-and-scenes.md#2-launching-scenes-and-driving-them-from-scripts).

## 2. Layers

```text
 +---------------------------------------------------------------------------+
 | Godot 4 process          project root C.H.E.S.S/  (res://)                |
 |                                                                           |
 |  GDScript scenes  (res://scenes/*)                                        |
 |  +-----------+ +-----------+ +-----------+ +-----------+ +-----------+    |
 |  | PvP       | | PvC       | | CvC       | | Perft     | | main menu |    |
 |  | board_0.gd| | broken    | | NN train  | | prints    | | disabled  |    |
 |  | DEFAULT   | | KI-001    | | harness   | | counts    | | KI-043    |    |
 |  +-----+-----+ +-----+-----+ +-----+-----+ +-----+-----+ +-----------+    |
 |        |             |             |             |                        |
 |   main thread     Thread        Thread        Thread                      |
 +--------|-------------|-------------|-------------|------------------------+
          v             v             v             v
          bound methods only: no signals, and C++ never calls GDScript
 +---------------------------------------------------------------------------+
 | GDExtension     libkCC_modules.<platform>.<target>.<arch>.{so,dll}        |
 | sources C.H.E.S.S/modules/            entry symbol chess_ai_library_init  |
 |                                                                           |
 |  Agent (Node2D)  -- raw Board* (set_board) -->  Board (Node2D)            |
 |  alpha-beta, TT, ordering, eval                 rules, FEN, history,      |
 |        | extends                                perft, Zobrist,           |
 |        v                                        squares[64] + piece lists |
 |  NeuralNet (Node2D)                                                       |
 |  MLP, SGD, .nn save/load                                                  |
 |                                                                           |
 |  process-wide statics: attack tables, Zobrist keys, sigmoid LUT,          |
 |  MVV-LVA table, transposition table (16 MiB, allocated by the first Agent)|
 +--------|----------------------------|-------------------------|-----------+
          v                            v                         v
   res://assets/                res://models/*.nn         root meta "start_fen"
   atlas, backgrounds, font     written by save_network   (set only by the
   (read-only at runtime)       at runtime (KI-074)        disabled main menu)
```

Classes each scene instantiates (verified from the `.new()` calls in `C.H.E.S.S/scenes/`):

| Scene | Instantiates |
|---|---|
| PvP | `Board` |
| Perft | `Board` |
| CvC | `Board` and two `Agent` |
| PvC | `Board` and a standalone `NeuralNet` (the defect, [KI-001](../known-issues.md#ki-001)) |

The diagram annotates [KI-001](../known-issues.md#ki-001) (PvC), [KI-043](../known-issues.md#ki-043) (menu) and [KI-074](../known-issues.md#ki-074) (model files).

Rules that follow from the diagram:

- Only methods are bound to GDScript. `modules/` contains no signal, property, enum or constant bindings, and no code that calls back into GDScript or touches the scene tree. Scenes therefore poll: `refresh_visuals()` reads all 64 squares through `Board.get_piece_on_square`.
- `register_types.cpp` registers `Board`, `NeuralNet`, `Agent` at `MODULE_INITIALIZATION_LEVEL_SCENE`, in that order. `Agent` derives from `NeuralNet`, so the order matters. GDScript files that use these names as types fail to parse when the library is missing (probe: `Could not find type "Board" in the current scope` at `board_0.gd`, after `GDExtension dynamic library not found`).
- Without the native library nothing playable loads, including the default PvP scene. CI does not build the library ([KI-009](../known-issues.md#ki-009)); see [release-and-ci.md](../development/release-and-ci.md).

## 3. Repository layout

```text
<repo root>/
  C.H.E.S.S/                    Godot project root (res://). Godot sees only this subtree.
    project.godot               viewport 480x270, fullscreen, main scene = PvP, no autoloads
    export_presets.cfg          windows / linux / macos presets (CI references the names)
    CHANGELOGS.md               pushing any edit to it, on any branch, triggers the release workflow;
                                do not edit outside a release (KI-010; the export is expected to fail
                                per a static trace, never run, KI-009)
    chess.ico, icon.png(.import)  application icons
    window_dpi.gd(.uid)         orphan: no autoload, scene or script references it (KI-076)
    scenes/                     GDScript scenes, one folder per mode
      player_vs_player/         player_vs_player.tscn (main scene), board_0.gd (live logic),
                                player_vs_player.gd (orphan, preloads deleted assets)
      player_vs_computer/  computer_vs_computer/  perft_analysis/  main/
    modules/                    C++ sources; .gdignore hides them from Godot
      register_types.*  board.*  agent.*  neural_network.*  zobrist.*
    bin/                        gdexample.gdextension(+.uid) tracked; compiled libraries ignored
    assets/                     sprites/board_sheet.{png,json}, textures/backgrounds/, fonts/
    aseprite/                   *.aseprite sources; .gdignore; lives here, not at the repo root
    .godot/                     import cache; ignored; generated by an editor or headless-editor run
    models/                     created by NeuralNet::save_network; not ignored (KI-074); absent until then
    exports/  addons/           ignored; export output; editor plugins are not vendored (KI-077)
    .editorconfig  .gitattributes  .gitignore   own tracked copies; the first two duplicate the root files (KI-079)
    C.H.E.S.S. - Competitive Hybrid Engine Strategy Simulator (macOS)/   ignored; macOS export output
  docs/                         this tree; outside the Godot project root, so Godot never imports it
  .github/workflows/            deploy.yml (release), discord-commits.yml (event notifier)
  SConstruct                    SCons entry point; pulls in godot-cpp/SConstruct
  build_modules.sh  build_modules_macos.sh   interactive wrappers; see KI-008, KI-054
  requirements.txt              pins SCons 4.10.1
  godot-cpp/                    ignored; clone of branch 4.5 (a symlink inside git worktrees)
  build_cache/  .sconsign.dblite  compile_commands.json   ignored; SCons objects, state and compile database
  *.pck  *.zip  *.exe  *.apk  *.aab  *.ipa                 ignored anywhere; export outputs
  README.md  TRAINING_GUIDE.md  partly stale (KI-057 to KI-062); not authoritative
  CLAUDE.md                     contributor notes file; secondary source, partly wrong at the audited
                                commit (KI-081 open; KI-080, KI-082, KI-083 marked fixed)
  .claude/                      tool-local directory; at the checked-out HEAD (c6edbcc) only skills/
                                and agents/ are tracked and the rest is ignored; at cdb5f3b the whole
                                directory was ignored and nothing in it was tracked
  .editorconfig  .gitattributes  .gitignore
```

Issues annotated in the block, as links: [KI-008](../known-issues.md#ki-008) and [KI-054](../known-issues.md#ki-054) (build scripts), [KI-009](../known-issues.md#ki-009) and [KI-010](../known-issues.md#ki-010) (release trigger, and a CI export with no native library that a static trace expects to fail), [KI-057](../known-issues.md#ki-057) to [KI-062](../known-issues.md#ki-062) (stale README and TRAINING_GUIDE), [KI-074](../known-issues.md#ki-074) (models directory), [KI-076](../known-issues.md#ki-076) (orphans), [KI-077](../known-issues.md#ki-077) (editor plugins), [KI-079](../known-issues.md#ki-079) (duplicate and template files), [KI-080](../known-issues.md#ki-080) to [KI-083](../known-issues.md#ki-083) (statements in the contributor notes file; only KI-081 is open).

`CHANGELOGS.md` is the release trigger: the workflow runs on a push to any branch that changes it and holds `contents: write`, and the Discord notifier separately announces pushes on every branch. Do not edit it outside a release; see [release-and-ci.md](../development/release-and-ci.md).

The README's "Project Structure" block is wrong ([KI-058](../known-issues.md#ki-058)). It puts `aseprite/` at the repo root (it is `C.H.E.S.S/aseprite/`), lists a `stockfish/` directory that is not in the repository (only a gitignore entry remains, [KI-057](../known-issues.md#ki-057)), and omits `.github/`, `TRAINING_GUIDE.md`, `build_modules_macos.sh`, `CHANGELOGS.md`, `export_presets.cfg`, `CLAUDE.md` and the `models/` output directory. Its install step 5 also points at `<clone>/project.godot`; the file is `C.H.E.S.S/project.godot`.

Build output is `C.H.E.S.S/bin/libkCC_modules<suffix>.{so,dll}`. The suffix must match a `[libraries]` entry in `bin/gdexample.gdextension` (still the template name `gdexample`, [KI-079](../known-issues.md#ki-079)) or the extension does not load; see [build-system.md](../development/build-system.md) and [KI-078](../known-issues.md#ki-078). Godot version skew: the project was last saved by 4.7, godot-cpp and CI are 4.5 ([KI-050](../known-issues.md#ki-050)).

## 4. Runtime lifecycle

### 4.1 Default launch, to the first frame

Observed with `godot --headless --path C.H.E.S.S --quit-after 5`, run in a scratch copy of the project so the generated `.godot/` stays out of the checkout: the log prints `PvP Mode Ready. White to move.` and the start FEN, nothing else. The run needs the built extension and the one-time import ([getting-started.md](../development/getting-started.md)). The PvP internals are documented in [ui-and-scenes.md](ui-and-scenes.md#3-the-pvp-board-board_0gd); this section is the narrative path through them.

1. The engine reads `C.H.E.S.S/project.godot`. `run/main_scene` is `uid://cfnymn6n4bk1u`, which resolves to `scenes/player_vs_player/player_vs_player.tscn`. There is no `[autoload]` section, so no singleton runs first.
2. The engine reads `res://.godot/extension_list.cfg` (generated, ignored), which names `res://bin/gdexample.gdextension`. It selects the `[libraries]` entry matching the running build. In the probe (editor binary) it mapped `libkCC_modules.linux.template_debug.x86_64.so`.
3. It calls `chess_ai_library_init`, which registers `initialize_chess_ai_module`. At scene level that function registers `Board`, `NeuralNet`, `Agent`. `uninitialize_chess_ai_module` is empty ([KI-072](../known-issues.md#ki-072)).
4. The scene instantiates: `PlayerVsPlayer` (Node2D, no script) > `CanvasLayer` > `background` (TextureRect), `board0` (TextureRect with `board_0.gd`, an AtlasTexture region of 128x128), and two hidden dead nodes `TextureButton` and `BGStensil` ([KI-076](../known-issues.md#ki-076)).
5. `board_0.gd::_ready()` runs (detail in [ui-and-scenes.md](ui-and-scenes.md#33-startup-_ready)):
   1. `load_aseprite_assets(board_sheet.json, board_sheet.png)` fills `slices_data` with the atlas slice rectangles.
   2. It adds `Highlights` and `Pieces` (Node2D) under `board0`.
   3. `board = Board.new()`, then `add_child(board)`. The Board constructor builds the static attack tables and Zobrist keys once. `Board::_ready()` runs `initialize_starting_position()`.
   4. `setup_ui()` builds a hidden promotion `PanelContainer` with four buttons.
   5. It reads the root meta `start_fen` if present, otherwise uses the standard FEN. With the menu disabled, nothing sets it on the default path.
   6. `board.setup_board(fen)` calls `parse_fen`, and on failure silently falls back to the start position ([KI-014](../known-issues.md#ki-014)). It must run after `add_child`, because `Board::_ready()` discards any earlier setup ([KI-066](../known-issues.md#ki-066)). Probes: a standalone Board given a FEN before it entered the tree showed the start position once its `_ready` had run, while the scene's own `setup_board` call after `add_child` kept a custom `start_fen`.
   7. `fen_history.append(board.get_fen())`, then `refresh_visuals()` creates one `Sprite2D` per piece (32 in the start position) under `Pieces`, positioned at `grid * 16 + (8, 8)`.
6. The first frame draws the background, the 128x128 board at viewport x 176..304, y 72..200 (probe: `board0` global rect `(176, 72)` size `(128, 128)`), and the pieces. No `Thread` exists in PvP.

### 4.2 One human move in PvP

All of it runs on the main thread. Everything except the promotion choice runs inside `board_0.gd::_input(event)`. The promotion choice (item 6) runs in `_on_promotion_selected`, a `Button` `pressed` callback connected in `setup_ui()`, and repeats the post-move steps itself. The rules side of this protocol is in [board-engine.md](board-engine.md#human-move-protocol); the scene side is in [ui-and-scenes.md](ui-and-scenes.md#35-input).

1. Q or Esc (not a key echo) calls `get_tree().quit()`. If `is_promoting`, the handler returns. Left arrow calls `revert_last_move()`.
2. A left click converts `get_local_mouse_position()` through `pixel_to_grid` and `is_on_board`. Scene grid coordinates are `Vector2i(file, 7 - rank)`; `grid_to_square` gives `rank * 8 + file`.
3. First click on a piece of the side to move (`decode_piece(...).color == board.get_turn()`): `select_piece` spawns highlights. It calls `get_valid_moves_for_piece`, which calls `Board.get_legal_moves_for_piece(square)` (UI pipeline: `get_pseudo_legal_moves_for_piece`, then `would_be_in_check_after_move` filter).
4. Second click on a highlighted target: the scene recomputes the targets, then calls `board.attempt_move(from, to)`. In C++ it rejects if a promotion is pending, a square is out of range, the source is empty, or the piece is not the mover's colour. It then re-runs `get_legal_moves_for_piece`.
5. Return value 1: `make_move_internal` has applied the move (squares, piece lists, king cache, castling rights, en passant, clocks, Zobrist hash, `turn` flip), and a `Move` record and a UCI-style string were pushed. The scene runs `update_last_move_visuals`, `deselect_piece`, `refresh_visuals`, `record_fen`, `check_game_over`.
6. Return value 2 (pawn reaches the last rank): `promotion_pending` is set and the board is unchanged. The scene shows the promotion panel (`start_promotion`). A button calls `_on_promotion_selected(type)`, which calls `board.commit_promotion("q"|"r"|"b"|"n")`, then repeats the post-move steps of item 5.
7. `check_game_over` calls `Board.is_game_over()` and `get_game_result()` and only `print()`s the result. The scene never locks play after a game ends ([KI-007](../known-issues.md#ki-007)).

Undo is `Board.revert_move()` (pops the `Move` record, `revert_move_internal`), then `refresh_visuals()`. Holding the key repeats it ([KI-041](../known-issues.md#ki-041)).

## 5. AI move flow (PvC and CvC)

Intended flow, as written in `player_vs_computer.gd` and `computer_vs_computer.gd`:

```text
 main thread                                      worker thread
 -----------                                      -------------
 AI to move (board.get_turn())
 ai_thinking = true; show label
 Thread.new().start(_threaded_ai_search) ------>  agent.run_iterative_deepening(AI_DEPTH = 5)
                                                    per depth 1..5, at the root:
                                                      generate_all_pseudo_legal, score, sort
                                                      make_move_fast -> minimax_internal -> unmake_move_fast
                                                      (in place on the shared Board; static TT)
                                                    returns {from, to, score, depth}
 <------ call_deferred("_on_ai_search_complete")
 ai_thread.wait_to_finish(); ai_thinking = false
 board.make_move(from, to)    no legality check, always queens
 update_last_move_visuals, refresh_visuals, check_game_over (PvC also record_fen)
 CvC only: train on the main thread; if not game over, call_deferred("make_next_ai_move")
```

Where it breaks today:

| Stage | What happens | Issue |
|---|---|---|
| PvC `_ready` | Declares `NeuralNet.new()`, but `set_board` and `run_iterative_deepening` exist only on `Agent`. `_ready` aborts before `setup_ui()`, White can move once, then the scene soft-locks with `ai_thinking` stuck true. | [KI-001](../known-issues.md#ki-001) (blocker) |
| CvC setup | With the default `LOAD_MODELS_ON_START = true` both model loads fail (paths become `res://models/res://assets/...`), the nets are never initialised, so CvC plays material against material and training returns 0.0. | [KI-006](../known-issues.md#ki-006), [KI-037](../known-issues.md#ki-037) |
| Evaluation | When the NN is enabled (not the default CvC config: it needs a loaded or initialised net, for example `LOAD_MODELS_ON_START = false` with `TRAINING_MODE` 1), the NN branch of `Agent::evaluate` casts a [0,1] sigmoid to `int`, so every non-terminal leaf scores 0. Material eval is white-centric, the NN branch is root-relative. | [KI-002](../known-issues.md#ki-002), [KI-028](../known-issues.md#ki-028) |
| Search | TT scores are stored as `int16_t`, so a stored mate comes back with the opposite sign. | [KI-003](../known-issues.md#ki-003) |
| Applying the move | The result carries no promotion piece and `Board.make_move` always queens, so search and game can diverge. | [KI-020](../known-issues.md#ki-020), [KI-065](../known-issues.md#ki-065) |
| Loading a model | `load_network` sizes only `activations`. `z_values`, `deltas` and the gradient buffers are sized only in `initialize_neural_network`, so the first forward pass on a loaded net with hidden layers indexes the empty `z_values` and segfaults. | [KI-005](../known-issues.md#ki-005) |
| Reaching the scenes | The menu is never built (the `setup_main_menu_ui()` call is commented out in `main.gd`) and PvC, CvC, Perft have no quit key. Run the `.tscn` directly. | [KI-043](../known-issues.md#ki-043), [KI-039](../known-issues.md#ki-039) |

The only AI path that plays a game today is default CvC: material evaluation, depth 5 iterative deepening, one game per launch, and a model save at the end that fails. Probe (CvC scene, default constants, Godot 4.7.2): the log shows two `Cannot open file for reading: res://models/res://assets/models/*.nn` errors, `Neural Network Disabled` for both agents, then alternating `White plays` / `Black plays` lines with `depth: 5`. Search internals are in [search-and-evaluation.md](search-and-evaluation.md); training in [neural-network.md](neural-network.md).

## 6. Threading model

PvP is single-threaded. The other three scenes run one `Thread` against the live `Board`. The full per-scene table (thread variable, start trigger, data passed, exit behaviour) is in [ui-and-scenes.md](ui-and-scenes.md#6-threading); in short:

| Scene | Worker calls | Main-thread guard | Join |
|---|---|---|---|
| `player_vs_computer.gd` | `neural_net.run_iterative_deepening(5)` | `ai_thinking` | `_on_ai_search_complete` calls `wait_to_finish()` |
| `computer_vs_computer.gd` | `current_agent.run_iterative_deepening(5)` | `ai_thinking`; no `_input` handler | same; training runs on the main thread after the join |
| `perft_analysis.gd` | `board.get_perft_analysis(d)` for `d = 1..perft_max_depth` (default 5) | `is_analyzing` in `_input`; the `analysis_queued` branch is dead code because `print_perft_analysis` is only reached while `is_analyzing` is false ([KI-040](../known-issues.md#ki-040)) | not joined on completion; `cleanup_thread()` joins at the next analysis or at `_exit_tree` |

**Rule: while a worker owns a Board, the main thread must not call any method on it, including getters.** The C++ layer has no locking. Search and perft mutate `squares[]`, piece lists, the king cache, castling and en passant state, and the hash in place (`make_move_fast`/`unmake_move_fast`; `has_legal_moves` is `const` but casts the constness away). Even `get_turn()` or `get_piece_on_square()` reads data the worker is rewriting, so it is a data race even where it would not corrupt state ([KI-071](../known-issues.md#ki-071), [KI-080](../known-issues.md#ki-080)). The static TT is likewise unsynchronised, so two concurrent searches in one process are unsupported.

Working pattern in PvC and CvC: set `ai_thinking`, start the thread, let the worker compute, return a plain `Dictionary` through `call_deferred`, join with `wait_to_finish()` in `_on_ai_search_complete` on the main thread, and only then touch the Board. Perft differs. Its worker `print()`s a table and ends with `call_deferred("_on_perft_analysis_complete")` with no arguments; that callback sets `is_analyzing = false` and does not join (it also holds the dead `analysis_queued` branch noted in the table above). The thread is joined later by `cleanup_thread()`, at the start of the next `print_perft_analysis` or in `_exit_tree`. Inputs are captured on the main thread before the worker starts: `print_perft_analysis` builds a `Dictionary` from `get_fen()` and `get_turn()` first. Constraints for new code:

- Proposed: put quit handlers before the `ai_thinking` / `is_analyzing` early return in `_input`, because that guard otherwise swallows the key ([KI-039](../known-issues.md#ki-039)).
- Proposed: capture anything you need from the Board (FEN, turn) before starting the worker, as `print_perft_analysis` does.
- Searches have no stop flag or time limit, so `_exit_tree` blocks in `wait_to_finish()` until the search ends. Proposed: do not pass `depth <= 0` to `get_best_move`, which can recurse until stack overflow ([KI-025](../known-issues.md#ki-025)).

Proposed: if a future change needs concurrent reads, give each worker its own `Board` (built with `setup_board(board.get_fen())`, which carries no move history, and attached with `Agent.set_board`) instead of adding locks. The static TT would still be shared. `Board` derives from `Node2D`, not from a reference-counted class, so a per-worker Board must be freed explicitly: call `free()` after `wait_to_finish()`, and only once no `Agent` still holds the pointer ([KI-035](../known-issues.md#ki-035)). Do not `add_child` it after `setup_board`, because `_ready` resets the position ([KI-066](../known-issues.md#ki-066)).

## 7. Two colour conventions

| Context | White | Black | Where |
|---|---|---|---|
| Board colour parameters and turn | 0 | 1 | bound: `get_turn()`, `is_check`, `is_checkmate`, `is_stalemate`, `get_all_possible_moves`; internal: `turn`, `is_square_attacked_fast`, `get_king_pos` |
| Piece byte colour bits | 8 | 16 | `get_piece_on_square` (type in the low 3 bits), `COLOR_MASK` = 24; scenes decode these to 0/1 in `decode_piece` |
| Agent colour parameters | 8 | 16 | `evaluate`, `get_features_for_color`, `train_on_current_position` |
| `get_game_result()` return codes (a third numbering) | 1 = white wins | 2 = black wins | also 3 = draw (stalemate or 50-move rule), 0 = ongoing |

Why this causes bugs: nothing validates the value, and the `Board` square, colour and depth parameters are `uint8_t`, so out-of-range or mistyped arguments wrap modulo 256 instead of failing ([KI-023](../known-issues.md#ki-023)). `Board` tests `color == 0` and treats everything else as black, then computes `1 - color`; `Agent` tests only `color == COLOR_BLACK` and treats everything else as white. A wrong-convention call returns a plausible wrong answer instead of an error ([KI-024](../known-issues.md#ki-024)). Probe on the start position: `is_check(0)` and `is_check(1)` return false, `is_check(8)` and `is_check(16)` return true. The five board-drawing scripts (`board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd` and the orphan `player_vs_player.gd`) declare `COLOR_WHITE = 8` and `COLOR_BLACK = 16` while `get_turn()` returns 0/1; `main.gd` declares neither. Inferred: carrying both numberings in one script makes the mix-up easy. A second, separate sign convention exists for scores: minimax is white-centric, while the NN path is side-relative ([KI-028](../known-issues.md#ki-028)).

Squares have a similar split. `Board` indexes `rank * 8 + file` (a1 = 0, h8 = 63); scenes use `Vector2i(file, 7 - rank)` and convert with `grid_to_square` / `square_to_grid`; the bound `Board.pos_to_coords` returns `Vector2i(rank, file)`, and no scene uses it.

## 8. Ownership and lifetime

| Object | Created by | Owner and lifetime | Holds | Notes |
|---|---|---|---|---|
| `Board` | `Board.new()` + `add_child` in each scene's `_ready` | Scene tree. No scene frees it explicitly; it dies with the scene. One per scene. | `squares[64]`, piece lists, `move_history`, clocks, hash | A Board outside the tree is empty with inconsistent caches until `setup_board` ([KI-066](../known-issues.md#ki-066)). |
| `Agent` | `Agent.new()` + `add_child`; only CvC does this (two) | Scene tree | Raw non-owning `Board*` (from `set_board`), its own weights (inherited), killers, history table, feature buffer | No lifetime tracking, and a non-Board argument silently nulls the pointer ([KI-035](../known-issues.md#ki-035)). PvP and Perft create none. |
| `NeuralNet` | As the base of `Agent`; standalone only in PvC (the bug) | Scene tree | `layer_sizes`, weights, biases, activations, gradient buffers | Per-instance weights; sigmoid LUT is static. |
| Transposition table | First `Agent::Agent()` via `init_tt()` | Process; never freed, never cleared (`tt_clear()` is private and uncalled) | 2^20 entries x 16 bytes = 16 MiB | Shared by every Agent, so scores from different evaluators mix ([KI-027](../known-issues.md#ki-027), [KI-072](../known-issues.md#ki-072)). Never allocated in PvP or Perft. |
| Attack tables, Zobrist keys | `Board` constructor | Process | Static, idempotent init, not thread-guarded | |
| `.nn` model files | `save_network` / `load_network` | `res://models/`; read-only in exports | Binary weights | Name is always prefixed with `res://models/` ([KI-006](../known-issues.md#ki-006), [KI-074](../known-issues.md#ki-074)). |

Two Agents in CvC share one Board and one TT. Search leaves the Board in its original state only because every `make_move_fast` is paired with `unmake_move_fast`; the scene applies the chosen move itself with `Board.make_move`.

## 9. Duplication hotspots

| Hotspot | Copies | Where | Refs |
|---|---|---|---|
| Move pipelines | 2 | UI/Array path and fast path; method names are in [board-engine.md](board-engine.md#the-two-move-pipelines). The make, test-own-king, unmake loop also repeats in `has_legal_moves`, `count_all_moves` and `get_perft_analysis`. Perft exercises only the fast path. | [KI-063](../known-issues.md#ki-063) |
| Search logic | 4 (3 live) | `minimax_internal` max branch and min branch, plus the root loops in `get_best_move` and `run_iterative_deepening`; `get_best_move` has no GDScript caller. Detail in [search-and-evaluation.md](search-and-evaluation.md). | [KI-069](../known-issues.md#ki-069) |
| Scene code | 4 live + 1 orphan | `board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd`, plus orphan `player_vs_player.gd`. Atlas loading, coordinate helpers, input and promotion UI are copy-pasted and have drifted (only PvP has auras, animated highlights, seasonal sprites). Detail in [ui-and-scenes.md](ui-and-scenes.md#5-the-other-scenes-and-how-they-drift). | [KI-075](../known-issues.md#ki-075), [KI-076](../known-issues.md#ki-076) |

Proposed rules for changes (recommendations, not observed behaviour):

- Apply every rule change to both move pipelines, and treat a passing perft run as covering only the fast one.
- Apply ordering, TT and search changes to every live search copy, and decide explicitly whether to touch the unused `get_best_move` copy.
- When fixing a scene, check the other live scene scripts for the same code, because they share no base class or helper. The checklist is in [ui-and-scenes.md](ui-and-scenes.md#fixing-something-that-exists-in-four-copies).

A smaller fourth duplication: the piece and colour constants are `#define`s in `board.h` and are redeclared as GDScript `const`s in each of the five board-drawing scripts (including the orphan); nothing keeps them in sync.

## 10. Where to read next

| If you want to | Read |
|---|---|
| Orient by role and see the doc map and maintenance rules | [README.md](../README.md) |
| Know what works in each mode right now | [status.md](../status.md) |
| Decide what to do next, with dependencies and exit criteria | [roadmap.md](../roadmap.md) |
| Look up a defect, hazard or doc drift by id | [known-issues.md](../known-issues.md) |
| Decode a term (FEN, perft, Zobrist, TT, MVV-LVA, ...) | [glossary.md](../glossary.md) |
| Change chess rules, FEN handling or game-end detection | [board-engine.md](board-engine.md) |
| Change search, ordering, the TT or evaluation | [search-and-evaluation.md](search-and-evaluation.md) |
| Work on the network, features, training modes or `.nn` files | [neural-network.md](neural-network.md) |
| Change a scene, rendering, input or threading in GDScript | [ui-and-scenes.md](ui-and-scenes.md) |
| Call a `Board` method from GDScript | [api-board.md](../reference/api-board.md) |
| Call an `Agent` or `NeuralNet` method from GDScript | [api-agent-and-nn.md](../reference/api-agent-and-nn.md) |
| Understand the intended game and the open design questions | [game-design.md](../design/game-design.md) |
| Change visuals, layout, atlas slices or the art pipeline | [visual-and-ui-design.md](../design/visual-and-ui-design.md) |
| Set up, build, import and run for the first time | [getting-started.md](../development/getting-started.md) |
| Understand SCons options, output names, the manifest or cross-compiling | [build-system.md](../development/build-system.md) |
| Verify a change (perft values, recipes, test strategy) | [testing-and-validation.md](../development/testing-and-validation.md) |
| Cut a release or touch the workflows and export presets | [release-and-ci.md](../development/release-and-ci.md) |
| Follow code conventions or a how-to recipe, or update these docs | [conventions.md](../development/conventions.md) |
| Fix a build, load, run or training symptom | [troubleshooting.md](../development/troubleshooting.md) |
