# Stack

## Stack at a glance

| Piece | Setting |
|---|---|
| Godot | project saved by 4.7; CI (`deploy.yml`) uses 4.5 |
| godot-cpp | branch `4.5` |
| SCons | pinned in `requirements.txt` |
| C++ | C++17, `-fno-exceptions`, `NDEBUG` (`assert()` does nothing); set by godot-cpp |
| GDScript | all UI |

| Class | Extends | Role |
|---|---|---|
| `Board` | `Node2D` | rules engine: mailbox board, move generation, FEN, game end, perft |
| `NeuralNet` | `Node2D` | dense MLP trained by SGD |
| `Agent` | `NeuralNet` | alpha-beta search and evaluation on a shared `Board`; has its own weights |

## How the GDExtension is wired

- **Manifest** `C.H.E.S.S/bin/gdexample.gdextension`: `entry_symbol` is the `extern "C"` function in `register_types.cpp`. There is no `reloadable`, so a rebuilt library is not picked up until the editor or game restarts.
- **`[libraries]`** keys are feature tags, `<os>.<debug|release>[.<arch>]` (macOS entries omit the arch). The editor and `godot --path` use the `debug` entry.
- **`register_types.cpp`** registers `Board`, `NeuralNet`, `Agent` at `MODULE_INITIALIZATION_LEVEL_SCENE` (parent before child).
- **`_bind_methods()` is the only way GDScript sees C++.** An unbound method is a runtime error even through a typed variable.

```cpp
ClassDB::bind_method(D_METHOD("initialize_neural_network", "layer_sizes", "activation"), &NeuralNet::initialize_neural_network, DEFVAL("sigmoid"));
```

- **Types**: `uint8_t` parameters arrive as int and are truncated to 8 bits (`get_piece_on_square(264)` reads square 8).
- **Not exposed**: the `#define` piece constants (scenes redeclare them as `const`); no properties, enums or constants on any class.
- **Lifecycle**: `Board::_ready()` resets to the start position, so call `setup_board(fen)` after `add_child`. A `Board` never added to the tree starts empty and works after `setup_board`.
- **Missing library**: scripts that type a variable as `Board`/`Agent`/`NeuralNet` fail to parse, after a `GDExtension dynamic library not found` error that is easy to miss among the parse errors. On a fresh clone the extension also does not load until one import has created `.godot/extension_list.cfg`.
- **NeuralNet files**: `save_network`/`load_network` take a bare name and always use `res://models/<name>.nn`; `models/` is created on first save and is not gitignored.

## Engine conventions

- **Squares** are `rank * 8 + file` (a1 = 0, h8 = 63). **Piece byte** = type (low 3 bits: P=1 N=2 B=3 R=4 Q=5 K=6) | colour (white 8, black 16).
- **Two colour conventions**: `Board` takes 0 = white, 1 = black (`get_turn`, `is_check`, ...); `Agent` takes 8/16 (`evaluate`, ...).
- **Scene grid** coordinates are `Vector2i(file, 7 - rank)`. `Board.pos_to_coords(sq)` returns `Vector2i(rank, file)`; do not mix the two.
- **Agent and Board**: `Agent.set_board(board)` stores a non-owning `Board*`. Search makes and unmakes moves in place on that Board, so several Agents can share one.
- **Threads**: a `Thread` that uses a `Board` owns it. `modules/` has no locking, so the main thread must not call any Board method until the worker finishes.
- **Two separate move-generation pipelines**: the UI path (Array-based, keeps `move_history` and the clocks; used by the scenes) and the fast path (`MoveList`/`FastMove`, `make_move_fast`/`unmake_move_fast`; used by perft and Agent search). The fast path reads `white_piece_list`/`black_piece_list`, so any persistent write to `squares[]` must update them (the bound `set_piece_on_square` does not). A rule change must be made in both.

## Rendering and assets

- **Display** (`project.godot`): 480x270 viewport, stretch `canvas_items`, integer scale, fullscreen, nearest filtering. The board is 8 x 16 = 128 px.
- **Atlas** `assets/sprites/board_sheet.png` (16x16 slices) + `board_sheet.json` (Aseprite export). Scripts read `meta.slices[]` and build an `AtlasTexture` from each slice's name and bounds. Sources are in `aseprite/`; the font is `assets/fonts/SheepyK4.ttc`.
- **Drawing is pull-style**: scenes poll `Board.get_piece_on_square`; C++ never calls GDScript, emits signals or touches the scene tree.
