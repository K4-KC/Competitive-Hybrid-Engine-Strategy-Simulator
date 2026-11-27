# UI and Scenes

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `C.H.E.S.S/scenes/**` (scripts and `.tscn` files), `project.godot`, `export_presets.cfg`, `window_dpi.gd`, `board_sheet.json`, `board0.json`, the git history of `main.gd` and commit `cdb5f3b`, and the register in `known-issues.md`, plus runtime probes in Godot 4.7.2 (headless, scratch copy of the project with the prebuilt Linux extension: scripted input, tree dumps, decoded image bounds of two PNGs, a `--export-pack` run; no rendered output was inspected). **Audience:** contributors and maintainers.

Everything the player sees is GDScript in `C.H.E.S.S/scenes/`. Each mode is a self-contained scene that builds its own `Board`, draws pieces from one sprite atlas and handles its own input. There is no shared base class, autoload or helper, so the same code exists in four copies that have drifted apart.

What to know before touching this layer:

- **One scene works end to end locally: PvP.** It is the project's `run/main_scene`. It still prints only to the console when a game ends ([KI-007](../known-issues.md#ki-007)) and logs two engine errors per move ([KI-042](../known-issues.md#ki-042)).
- **PvC cannot work** ([KI-001](../known-issues.md#ki-001), blocker). **CvC plays a full game** but cannot load or save a model ([KI-006](../known-issues.md#ki-006)). **Perft prints counts** and compares them with nothing ([KI-040](../known-issues.md#ki-040)). The **main menu is inert** ([KI-043](../known-issues.md#ki-043)).
- "Works" and "Runs today" mean a local run with the extension built and the project imported. No scene ships from CI: it never builds the extension, so its export is expected to fail at the first preset ([KI-009](../known-issues.md#ki-009), major; reproduced on Godot 4.7.2 against a library-less scratch copy, traced statically for CI's 4.5, not observed in CI; see [release-and-ci.md](../development/release-and-ci.md#native-libraries-at-export-time)).
- Scripts that name `Board`, `Agent` or `NeuralNet` as types do not even parse until the extension is built (see [Prerequisites](#prerequisites-extension-and-import)).
- Search and perft run on worker threads against the live `Board`; the main thread must not touch the `Board` while one runs ([Threading](#6-threading)).
- A fix in one scene does not reach the others ([KI-075](../known-issues.md#ki-075)). Use the checklist in [Fixing something that exists in four copies](#fixing-something-that-exists-in-four-copies).

Terms are in the [glossary](../glossary.md). Layer-level context is in [overview.md](./overview.md); the C++ calls the scenes make are in [api-board.md](../reference/api-board.md) and [api-agent-and-nn.md](../reference/api-agent-and-nn.md).

## 1. Scene inventory

| Scene and script | Purpose | Launch | Runs today | First failure or limit | Owner of the `Board` |
|---|---|---|---|---|---|
| `scenes/player_vs_player/player_vs_player.tscn`; script `board_0.gd` on node `CanvasLayer/board0` (the scene root has no script) | Two humans, one screen | `godot --path C.H.E.S.S` (it is `run/main_scene`, `uid://cfnymn6n4bk1u`) | yes | No on-screen result ([KI-007](../known-issues.md#ki-007)); `SpriteFrames already has animation 'default'` twice per move ([KI-042](../known-issues.md#ki-042)) | `board_0.gd::_ready` creates `Board.new()` as a child of `board0` |
| `scenes/player_vs_computer/player_vs_computer.tscn`; `player_vs_computer.gd` on the root | Human against the engine | `godot --path C.H.E.S.S res://scenes/player_vs_computer/player_vs_computer.tscn` | no | `_ready` calls `neural_net.set_board(board)` on a `NeuralNet`; observed: `Invalid call. Nonexistent function 'set_board' in base 'NeuralNet'` ([KI-001](../known-issues.md#ki-001)) | Scene script, child of the root; a `NeuralNet` sibling is meant to read it through a raw pointer |
| `scenes/computer_vs_computer/computer_vs_computer.tscn`; `computer_vs_computer.gd` on the root | Two `Agent`s play each other; doubles as the network training harness | `godot --path C.H.E.S.S res://scenes/computer_vs_computer/computer_vs_computer.tscn` | partially | Model load fails (`res://models/res://assets/models/white_agent.nn`), both agents fall back to material evaluation, training loss is 0.0, the end-of-game save fails ([KI-006](../known-issues.md#ki-006), [KI-037](../known-issues.md#ki-037)). Observed: a complete 108-ply game ending in checkmate inside a 30 s timeout. No input, no quit key | Scene script; two `Agent`s share it through `set_board` |
| `scenes/perft_analysis/perft_analysis.tscn`; `perft_analysis.gd` on the root | Playable board that prints a perft table for the current position | `godot --path C.H.E.S.S res://scenes/perft_analysis/perft_analysis.tscn` | yes | Prints only; compares nothing ([KI-040](../known-issues.md#ki-040)); no quit key ([KI-039](../known-issues.md#ki-039)). Observed start-position counts 20 / 400 / 8,902 / 197,281 / 4,865,609 | Scene script; the worker thread calls the `Board` directly |
| `scenes/main/main.tscn`; `main.gd` on the root | Mode menu | `godot --path C.H.E.S.S res://scenes/main/main.tscn` | partially | Loads and builds no menu: the `setup_main_menu_ui()` call is commented out ([KI-043](../known-issues.md#ki-043)). The scene still declares a `Board0` sprite at `(256, 256)` that is misplaced for the 480x270 viewport ([KI-044](../known-issues.md#ki-044)). Q quits | None |

"Runs today" means a local run with the extension built and the project imported ([Prerequisites](#prerequisites-extension-and-import)); it does not mean the scene ships, because the release pipeline cannot currently publish a build ([KI-009](../known-issues.md#ki-009)).

Not scenes, but easy to mistake for live code: `scenes/player_vs_player/player_vs_player.gd` and `window_dpi.gd` are referenced by nothing; see [Dead and orphaned code](#9-dead-and-orphaned-code).

Of the five scripts, only `main.gd` avoids extension types, so `main.tscn` is the one scene that loads without the built library (observed in a scratch copy with the binaries removed: the extension-load errors shown below and no script errors; no rendered output was inspected).

### Prerequisites: extension and import

1. **The extension must be built.** `board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd` and `perft_analysis.gd` declare `var board: Board` (and `NeuralNet` or `Agent`). Those classes exist only after the GDExtension in `C.H.E.S.S/bin/` loads.
2. **The project must have been imported once.** On a copy without `C.H.E.S.S/.godot/` (gitignored), run `godot --headless --path C.H.E.S.S --editor --quit` first. [testing-and-validation.md](../development/testing-and-validation.md#41-prerequisites) records that without it scripts fail to parse and that the first import run may exit non-zero. Setup steps are in [getting-started.md](../development/getting-started.md).

All commands on this page run from the repository root.

Observed in a scratch copy with the binaries removed, running the default scene (abridged: paths shortened and the engine-source `at:` lines dropped):

```text
ERROR: Can't open dynamic library, file not found: '<project>/bin/libkCC_modules.linux.template_debug.x86_64.so'.
ERROR: GDExtension dynamic library not found: 'res://bin/gdexample.gdextension'.
ERROR: Error loading extension: 'res://bin/gdexample.gdextension'.
SCRIPT ERROR: Parse Error: Could not find type "Board" in the current scope.
          at: GDScript::reload (res://scenes/player_vs_player/board_0.gd)
SCRIPT ERROR: Parse Error: Identifier "Board" not declared in the current scope.
          at: GDScript::reload (res://scenes/player_vs_player/board_0.gd)
ERROR: Failed to load script "res://scenes/player_vs_player/board_0.gd" with error "Parse error".
```

The first line is the string to search for. The library errors are the root cause; the parse errors that follow are consequences. Line numbers are omitted. Build steps are in [getting-started.md](../development/getting-started.md) and [build-system.md](../development/build-system.md); the full set of symptoms is in [troubleshooting.md](../development/troubleshooting.md).

## 2. Launching scenes and driving them from scripts

```bash
godot --path C.H.E.S.S                                                        # PvP (default)
godot --path C.H.E.S.S res://scenes/perft_analysis/perft_analysis.tscn       # any other scene by path
timeout 60 godot --headless --path C.H.E.S.S res://scenes/computer_vs_computer/computer_vs_computer.tscn
```

- Scenes never quit on their own, and among the mode scenes only PvP handles a quit key ([PvP quit keys](#313-quit-keys); the menu script also quits on Q), so wrap non-interactive runs in `timeout` (exit status 124 is the timeout, not a failure). CvC idles after "Model saving complete."
- The project starts fullscreen ([Display settings](#7-display-settings-and-the-windowdpi-removal)). Godot also has a `--windowed` command-line option; it was not exercised here.
- Every mode scene reads an optional start position from `get_tree().root.get_meta("start_fen")`. Only the disabled main menu sets it, so no launch route supplies one. To test a position, set the meta from a script before instantiating the scene (below). The FEN is not validated here; an invalid FEN silently becomes the start position ([KI-014](../known-issues.md#ki-014)).
- Scene grid coordinates, `Board` squares and `Board.pos_to_coords` use different layouts; see [Coordinates](#34-coordinates).

### Clicking through PvP from a SceneTree script

The following was run on 2026-11-27 (Godot 4.7.2, headless) and played a7-a8 and queened. Details that mattered:

- Use `Input.parse_input_event`. `get_viewport().push_input` did not move the viewport mouse, so `get_local_mouse_position()` stayed at the viewport origin and PvP ignored the click (`selected_pos` stayed `null`).
- Set `global_position` as well as `position`. With only `position` set on the events, the local mouse position read `(-176, -72)` and nothing was selected.
- A preceding `InputEventMouseMotion` is optional: with `global_position` set, a click sent with no motion event selected the e2 pawn in a separate probe (local mouse `(72, 104)`).
- `await process_frame` after `add_child` and after each click.
- The last step emits the button's `pressed` signal. That exercises the connected `_on_promotion_selected` handler but not the click-to-button input path, so it is not a test of the picker's mouse handling.

```gdscript
extends SceneTree

# Viewport position of the centre of a square in the PvP scene (board0 sits at 176,72).
func square_centre(file: int, rank: int) -> Vector2:
	return Vector2(176 + file * 16 + 8, 72 + (7 - rank) * 16 + 8)

func click(pos: Vector2) -> void:
	for pressed in [true, false]:
		var button := InputEventMouseButton.new()
		button.button_index = MOUSE_BUTTON_LEFT
		button.pressed = pressed
		button.position = pos
		button.global_position = pos
		Input.parse_input_event(button)

func _init() -> void:
	root.set_meta("start_fen", "4k3/P7/8/8/8/8/8/4K3 w - - 0 1")
	var scene = load("res://scenes/player_vs_player/player_vs_player.tscn").instantiate()
	root.add_child(scene)
	await process_frame
	var view = scene.get_node("CanvasLayer/board0")
	click(square_centre(0, 6)); await process_frame  # a7
	click(square_centre(0, 7)); await process_frame  # a8, opens the promotion panel
	view.promotion_buttons["q"].pressed.emit()  # same signal a button click raises
	print(view.board.get_fen())
	quit()
```

Run it with `godot --headless --path <copy of C.H.E.S.S> --script <file.gd>` as described in [testing-and-validation.md](../development/testing-and-validation.md). Do not point the engine at a checkout you want to keep clean: opening a project writes `.godot/`.

## 3. The PvP board (`board_0.gd`)

[overview.md section 4](./overview.md#4-runtime-lifecycle) is the narrative launch path and one-move flow; this section holds the tables and internals a maintainer needs to change the scene.

### 3.1 Scene file and runtime node tree

`player_vs_player.tscn` declares the nodes marked `scene`; the script adds the rest in `_ready` and `setup_ui`. Verified by dumping the tree at runtime (Godot 4.7.2, headless, scratch copy). Only `Highlights` and `Pieces` are named in the script; every other node it creates gets an engine-generated name, shown here as the runtime dump printed it.

```text
PlayerVsPlayer              Node2D, no script                              scene
`-- CanvasLayer             layer 1                                        scene
    |-- background          TextureRect 480x270, background.png            scene
    |-- board0              TextureRect 128x128 at viewport (176,72)       scene, script board_0.gd
    |   |-- Highlights      Node2D, created first: drawn below the pieces  _ready
    |   |-- Pieces          Node2D, up to 32 Sprite2D (16x16 each)          _ready (sprites: @Sprite2D@N)
    |   |-- @Board@2        GDExtension node (no drawing)                  _ready
    |   `-- @CanvasLayer@3  children use viewport coordinates              setup_ui
    |       `-- @PanelContainer@4   hidden; position (10,52)               setup_ui
    |           `-- @HBoxContainer@5                                       setup_ui
    |               `-- @Button@6 .. @Button@9   the four promotion buttons setup_ui
    |-- TextureButton       hidden, empty texture (dead)                   scene
    `-- BGStensil           hidden, z_index -1 (dead)                      scene
```

- The `@Name@N` names are what Godot assigned to nodes added without a `name`; treat the exact numbers as incidental. `board0.get_node("Board")` and `board0.get_node("CanvasLayer")` return null (checked in the same dump). The script keeps references to the `Board`, the panel and the buttons in the member variables `board`, `promotion_panel` and `promotion_buttons`, and uses `$Highlights` and `$Pieces` by path.
- `background` and `board0` are anchored to the viewport centre (`anchor = 0.5`). `board0` has offsets -64, -63, 64, 65, which places it at viewport x 176..304, y 72..200. Both set `texture_filter = 1` (nearest).
- `board0` shows an `AtlasTexture` whose region is `Rect2(176, 72, 128, 128)` of an embedded 480x270 texture. The opaque art in `assets/textures/backgrounds/board0.png` has the same bounds (decoded: used rect `(176, 72, 128, 128)`). The board is 128 px wide (8 x 16); `BOARD_OFFSET = (8, 8)` is a half-tile centring offset, not a margin ([KI-082](../known-issues.md#ki-082)).
- `Highlights` and `Pieces` are children of `board0`, so every sprite position is board-local: tile centre = `grid * 16 + (8, 8)`.
- The promotion panel lives in a second `CanvasLayer`, so its position is in viewport coordinates, not board-local.
- The textures and metadata in the scene come from the Aseprite Wizard plugin, which is not in the repo ([KI-077](../known-issues.md#ki-077)).

### 3.2 State

| Variable | Type | Meaning |
|---|---|---|
| `board` | `Board` | The rules engine; owned by this script |
| `sprites` | `Dictionary` | Grid position `Vector2i` to the `Sprite2D` currently shown there (not to a piece identity) |
| `selected_pos` | `Vector2i` or `null` | Grid position of the selected piece |
| `highlight_sprites` | `Array` | Temporary overlays: selection frame, aura, move and capture markers |
| `last_move_sprites` | `Array` | The two animated last-move markers |
| `slices_data`, `texture_cache`, `spritesheet_texture` | `Dictionary`, `Dictionary`, `Texture2D` | Atlas slice rectangles, cached `AtlasTexture`s, the sheet |
| `promotion_panel`, `promotion_buttons` | `PanelContainer`, `Dictionary` | Hidden picker and its four buttons keyed `q r b n` |
| `is_promoting` | `bool` | Picker open; gates all board input except quit |
| `pending_promotion_move_start`, `pending_promotion_move_end` | `Vector2i` or `null` | The pawn move waiting for a piece choice |
| `fen_history` | `Array` of `String` | Start FEN plus one per completed move; used only for the printout on undo |

Piece types and colours are redeclared as GDScript constants (`PIECE_*`, `COLOR_WHITE = 8`, `COLOR_BLACK = 16`, `PIECE_TYPE_MASK = 7`, `COLOR_MASK = 24`) because the C++ `#define`s are not bound. `decode_piece(byte)` returns `{}` for an empty square, otherwise `{"type": "p"|"n"|"b"|"r"|"q"|"k", "color": 0|1}` with 0 = white, matching `Board.get_turn()` (see the two colour conventions in [overview.md](./overview.md#7-two-colour-conventions)).

### 3.3 Startup (`_ready`)

The step-by-step launch path (project load, extension load, scene instantiation, first frame) is in [overview.md section 4.1](./overview.md#41-default-launch-to-the-first-frame). What is specific to this script:

- The atlas is loaded first, then `Highlights` and `Pieces` are added under `board0`; creation order is draw order, so highlights sit beneath pieces.
- `Board.new()` and `add_child(board)` come before `setup_board`, because `Board._ready()` resets to the start position ([KI-066](../known-issues.md#ki-066)).
- `setup_ui()` builds the hidden promotion panel. Its button icons are preset to the white `q r b n` slices and replaced per promotion.
- `fen_history` is seeded with `board.get_fen()` after `setup_board`, then `refresh_visuals()` draws the pieces.
- The script prints `PvP Mode Ready. White to move.` and the FEN. The first line is hard-coded text: it says "White to move" even for a FEN with Black to move.

### 3.4 Coordinates

These coordinate systems meet in the scene scripts:

| System | Shape | Origin and direction |
|---|---|---|
| `Board` square | `int` 0..63 | `rank * 8 + file`; a1 = 0, h8 = 63 |
| Scene grid | `Vector2i(file, 7 - rank)` | (0,0) is a8 at top left; y grows downward |
| `Board.pos_to_coords` | `Vector2i(rank, file)` | Bound on `Board`; not used by any scene |
| Board-local pixels | `Vector2` | Origin at the board's top-left corner; tile centre at `grid * 16 + (8, 8)` |
| Viewport pixels | `Vector2` | 480x270; PvP adds the board origin (176, 72) |

The formulas below have the same logic in every live script that defines the function. CvC has no `parse_uci_move`, and its `pixel_to_grid` and `is_on_board` are defined but unused ([Dead and orphaned code](#9-dead-and-orphaned-code)):

```text
grid_to_square(g)  = (7 - g.y) * 8 + g.x
square_to_grid(s)  = Vector2i(s % 8, 7 - s / 8)          # integer division
grid_to_pixel(g)   = g * TILE_SIZE + BOARD_OFFSET        # TILE_SIZE = 16, BOARD_OFFSET = (8, 8)
pixel_to_grid(p)   = Vector2i(floor(p.x / 16), floor(p.y / 16))   # no offset subtracted
is_on_board(g)     = 0 <= g.x < 8 and 0 <= g.y < 8
parse_uci_move(u)  = [(file(u[0]), 7 - rank(u[1])), (file(u[2]), 7 - rank(u[3]))]
```

Worked example, PvP, square e2: file 4, rank 1, so grid (4, 6), square 12, board-local (72, 104), viewport (248, 176). The probe read the e2 pawn's sprite at local `(72, 104)` and global `(248, 176)`.

PvP converts a click with `pixel_to_grid(get_local_mouse_position())`, where `get_local_mouse_position()` is relative to `board0`. PvC and Perft use the global `event.position` and rely on the board being at the viewport origin; CvC has no input handler. Do not mix `Board.pos_to_coords` (rank first) with scene grid coordinates (file first).

### 3.5 Input

`_input(event)` runs on the main thread for every event, in this order:

| Step | Event | Condition | Action |
|---|---|---|---|
| 1 | Key press, not echo | `KEY_Q` or `KEY_ESCAPE` | `get_tree().quit()` and return. Runs even while the promotion panel is open |
| 2 | Any | `is_promoting` | Return: no undo and no board clicks while the picker is open |
| 3 | Key press (echo allowed) | `KEY_LEFT` | `revert_last_move()`. No `not event.echo` check ([KI-041](../known-issues.md#ki-041)) |
| 4 | Left mouse press | any | Click handler below |

Click handler:

| Selection | Click lands on | Result |
|---|---|---|
| any | off the board | Ignored; the selection stays |
| none | a piece of the side to move (`color == board.get_turn()`) | `select_piece` |
| none | empty square or enemy piece | Nothing |
| selected | the selected square | `deselect_piece` |
| selected | a square in `get_valid_moves_for_piece(selected_pos)` | `board.attempt_move(from_square, to_square)` |
| selected | another piece of the side to move | `select_piece` (switch) |
| selected | anything else | `deselect_piece` |

`get_valid_moves_for_piece` calls `Board.get_legal_moves_for_piece`, so the legal targets are computed once on select and again on the second click, and `attempt_move` validates a third time. No scene calls `is_check`, `is_checkmate`, `is_stalemate` or `get_all_possible_moves`; the only game-state queries are `get_turn`, `is_game_over` and `get_game_result`.

The handler never calls `set_input_as_handled()`. A click on a promotion button reaches `_input` first (ignored by step 2) and then the button.

### 3.6 Selection, highlights and auras

All overlays are children of `$Highlights`, spawned at the tile centre with the atlas slice named in the table. They are `Sprite2D`s except the last-move markers, which are `AnimatedSprite2D`s ([Last-move animation](#311-last-move-animation)). The art and meaning of each overlay are in [visual-and-ui-design.md](../design/visual-and-ui-design.md#highlights-last-move-and-auras); this table records which function creates and removes it.

| Overlay | Slice | Spawned by | Removed by | Kept in |
|---|---|---|---|---|
| Selection frame | `selected` | `select_piece` | `clear_temp_highlights` (via `deselect_piece`, `start_promotion`) | `highlight_sprites` |
| Aura | `p_aura`, `n_aura`, `b_aura`, `r_aura`, `q_aura`, `k_aura`; `k_santa_aura` for the king in the Christmas window | `select_piece` | same | `highlight_sprites` |
| Quiet-move marker | `move` | `select_piece`, one per legal target | same | `highlight_sprites` |
| Capture marker | `capture` | `select_piece`, one per legal target that is occupied, or where a pawn changes file | same | `highlight_sprites` |
| Last move | `moved`, `moved_` (animated) | `update_last_move_visuals` | the next `update_last_move_visuals` or an undo | `last_move_sprites` |

Capture detection: a target is a capture if its square is occupied, or if the mover is a pawn whose target file differs from its own file (an empty diagonal target can only be en passant). `spawn_highlight` returns silently when the texture is `null`. Selecting the e2 pawn in the start position creates four overlays (frame, aura, e3, e4).

The aura is a per-piece-type 16x16 overlay drawn on the selected square; the selection frame is drawn on the same square. Nothing marks a king in check.

### 3.7 Applying a move and `refresh_visuals`

On a click that completes a move, `attempt_move` returns:

| Return | Meaning | Scene action |
|---|---|---|
| 1 | Move made | `update_last_move_visuals(start, end)`, `deselect_piece`, `refresh_visuals`, `record_fen`, `check_game_over` |
| 2 | Pawn reached the last rank; board unchanged | Store the pending start and end, `refresh_visuals` (no visible change), `start_promotion(get_data_at(start))` |
| 0 | Rejected | Not expected: the target came from the same legal-move list and the picker gate keeps `promotion_pending` clear. The scene has no branch for it |

`refresh_visuals()` is pull-based: it polls `board.get_piece_on_square` for all 64 squares (loops `x` then `y` over grid coordinates).

- Empty square with a sprite: `queue_free()` the sprite and erase the dictionary entry.
- Occupied square: slice name `type + str(color)` (`p0` = white pawn, `k1` = black king); for a king in the Christmas window `"k" + str(color) + "_santa"`. An existing sprite gets the new texture, otherwise a `Sprite2D` is created under `$Pieces`. Position is set to `grid_to_pixel` either way.
- Sprites are keyed by square, so a moved piece is not slid or tweened: the old square's sprite is freed and the destination's sprite is created or retextured. There is no animation of piece movement.

No signals come from C++, so every code path that changes the board must call `refresh_visuals()` itself.

### 3.8 Promotion UI

1. `start_promotion(piece_data)` sets `is_promoting`, sets the four button icons to the mover's colour (`q r b n` plus `0` or `1`), shows the panel and calls `clear_temp_highlights()`. `selected_pos` is still set at this point.
2. A button press calls `_on_promotion_selected(type)`: `board.commit_promotion(type)`, hide the panel, clear `is_promoting`, highlight the move, `deselect_piece`, `refresh_visuals`, `record_fen`, `check_game_over`.
3. There is no cancel. While the picker is open only Q or Esc (quit) works; undo and board clicks are blocked, and the `Board` has no cancel call either ([KI-016](../known-issues.md#ki-016)).

The panel's position is the fixed `Vector2(10, 52)` in viewport coordinates. The board starts at x = 176, so in PvP the picker appears left of the board, not on it, and `anchors_preset = Control.PRESET_CENTER` has no effect on it. Measured size, the full geometry and the reasoning are in [visual-and-ui-design.md](../design/visual-and-ui-design.md#promotion-panel).

### 3.9 Undo

`revert_last_move()`, triggered by Left:

1. Return if `board.get_moves()` is empty.
2. `board.revert_move()` (pops the `Board`'s own history; see [board-engine.md](./board-engine.md)), `deselect_piece()`, pop one entry off `fen_history` if it holds more than the start FEN.
3. Free the last-move markers. If a previous move exists, parse the last UCI-style string from `board.get_moves()` with `parse_uci_move` (first four characters only) and highlight it.
4. `refresh_visuals()`, then print a line of 50 `=` followed by the whole `fen_history`.

Undo works for either side, ignores game-over state, has no redo, and repeats under key auto-repeat: probe, 2026-11-27, a Left key event with `echo = true` undid a move. Because every undo prints the whole `fen_history`, holding the key prints a quadratic number of lines ([KI-041](../known-issues.md#ki-041)).

### 3.10 Game over

`check_game_over()` runs after every completed move (not after undo and not at startup). It calls `board.is_game_over()` and `board.get_game_result()` and `print()`s one line: `Game Over: Checkmate! White wins!`, `... Black wins!`, or `Game Over: Draw / Stalemate!`.

- No label, no flag, no input lock. Probe after fool's mate: the mated side's pieces still select (with no targets) and undo still works. A 50-move draw stops nothing ([KI-007](../known-issues.md#ki-007)), and the halfmove clock wraps at 256, so the draw can reverse itself later ([KI-017](../known-issues.md#ki-017)).
- Result code 3 covers stalemate and the 50-move draw alike; repetition and insufficient material are not detected ([KI-018](../known-issues.md#ki-018)).
- Inferred: when the game is launched without a terminal, the printed line has nowhere visible to go, so the player gets no end-of-game feedback. Not observed: no export was built or run, and stdout visibility depends on how the binary is launched.

### 3.11 Last-move animation

`spawn_move_highlight(grid_pos)` builds an `AnimatedSprite2D` with a `SpriteFrames` of two frames (`moved`, `moved_`), loop on, 2.0 fps, centred, and starts `default`. `update_last_move_visuals` creates one for the origin and one for the destination. The code calls `frames.add_animation("default")` on a fresh `SpriteFrames` that already has that animation; observed on every move: two `ERROR: SpriteFrames already has animation 'default'` lines with a GDScript backtrace through `spawn_move_highlight`. The blink still works ([KI-042](../known-issues.md#ki-042)). The other scenes use a static `moved` sprite.

### 3.12 Seasonal sprites

`is_christmas_season()` reads the local system date (`Time.get_date_dict_from_system()`) and is true from 1 December through 6 January. It is called only when a king is involved: from `refresh_visuals()` for each king square (behind a `type == "k"` test) and from the king arm of `select_piece()`. A running game therefore picks up a date change at the next `refresh_visuals()` (after a move or undo) or king selection, not at the moment the clock crosses midnight.

| Effect | Normal | In season |
|---|---|---|
| King sprite | `k0`, `k1` | `k0_santa`, `k1_santa` |
| King aura | `k_aura` | `k_santa_aura` |

The date was 27 November when probed, so the season path was exercised on a scratch copy with the date test forced to true: the king sprites and the king aura used the `_santa` slices (the atlas regions matched `board_sheet.json`; the slice coordinates are in [visual-and-ui-design.md](../design/visual-and-ui-design.md#slices-by-role)). Promotion buttons never change. The other scenes have no seasonal logic.

### 3.13 Quit keys

Q or Esc quits PvP (`get_tree().quit()`), ignoring key repeat. Probe: either key ended the process. The project is fullscreen with no window close button, which is why the keys exist ([quit keys across scenes](#53-drift-matrix)). Only `main.gd` (Q, without an echo check) and PvP handle a quit key.

### 3.14 What PvP does not have

No on-screen result or check indicator, no restart or return to menu, no promotion cancel, no redo, no move list, no clock, no FEN entry. Everything it tells the player beyond the board goes to stdout.

## 4. Atlas loading (the code contract)

`load_aseprite_assets(json_path, image_path)` is the same code in PvP, PvC, CvC and Perft (a comparison of the function bodies, comments aside, found no difference):

1. `load(image_path)` into `spritesheet_texture`.
2. Parse the Aseprite JSON with `JSON.new()`.
3. For each entry in `meta.slices`, store `slices_data[name] = Rect2(x, y, w, h)` from `keys[0].bounds` (only the first key; the `frames` array is ignored).
4. `get_slice_texture(name)` returns a cached `AtlasTexture` (`atlas = spritesheet_texture`, `region = slices_data[name]`). An unknown name is a script error on the dictionary index.

Failure handling is `push_error` and `return`, leaving `slices_data` empty and the first `get_slice_texture` call failing. The JSON is read with `FileAccess`, not as an imported resource, so in an export the file must be present in the pack. The presets use `export_filter="all_resources"` with empty include filters. A Godot 4.7.2 `--export-pack` run with the `linux` preset on a scratch copy stored `res://assets/sprites/board_sheet.json` (observed 2026-11-27); 4.5, the version CI uses ([KI-050](../known-issues.md#ki-050)), was not tested, and no executable export was attempted. Packaging details are also in [visual-and-ui-design.md](../design/visual-and-ui-design.md#asset-inventory).

`board_sheet.png` is 112x64 and `board_sheet.json` defines 26 16x16 slices; PvP requests all 26 by name. The slice names, their roles and which scene requests which name are owned by [visual-and-ui-design.md](../design/visual-and-ui-design.md#how-scripts-look-slices-up); the atlas layout, art pipeline and palette are owned there too.

## 5. The other scenes and how they drift

### 5.1 Shared skeleton of PvC, CvC and Perft

Root `Node2D` with the script, and one declared child `Board0`: a `Sprite2D` at `(64, 64)` showing `board0.png` (480x270, centred). `_ready` adds `Highlights` and `Pieces` as children of the root, so the grid origin is the viewport's top-left corner and the board sits in the top-left corner. The opaque art is 1 px lower than the grid that pieces and clicks use, and there is no background layer, so the rest of the viewport shows the engine's default clear colour (`project.godot` sets none) ([KI-075](../known-issues.md#ki-075)). Coordinates and the layout comparison with PvP are in [visual-and-ui-design.md](../design/visual-and-ui-design.md#other-scenes) and the [drift matrix](#53-drift-matrix).

The promotion panel (PvC, Perft) is a `Vector2(10, 52)` node in a `CanvasLayer`, and the PvC and CvC labels sit at `Vector2(10, 140)` and `Vector2(10, 150)`. Inferred: in these scenes the panel overlaps the top-left board.

### 5.2 Per-scene notes

**PvC (`player_vs_computer.gd`).** Declares `var neural_net: NeuralNet` and calls the `Agent`-only `set_board` and `run_iterative_deepening`. `_ready` aborts at that call, so `setup_ui()` never runs and no pieces are drawn. White can still move once (the `Board` reset itself in `Board._ready()`); `make_ai_move()` then sets `ai_thinking = true` and fails on the null `thinking_label`, so `_input` returns early forever, undo included ([KI-001](../known-issues.md#ki-001)). The rest of the design, if it worked:

- `player_color = board.get_turn()` after `setup_board`, `ai_color = 1 - player_color`, so the AI-first branch (`get_turn() == ai_color`) is dead and the human cannot pick a side ([KI-038](../known-issues.md#ki-038)).
- `AI_DEPTH = 5`; the search runs on a worker thread ([Threading](#6-threading)); the result is applied with `board.make_move`, which always queens ([KI-065](../known-issues.md#ki-065), [KI-020](../known-issues.md#ki-020)).
- Undo reverts two plies (engine and player) and is refused while thinking.
- `check_game_over` prints; it adds "Congratulations! You won!" or "The computer wins!" relative to `player_color`.

**CvC (`computer_vs_computer.gd`).** Creates one `Board` and two `Agent` nodes (`WhiteAgent`, `BlackAgent`), calls `set_board` on both, runs `setup_agents()` and `setup_ui()` (a `thinking_label` and a `status_label`), then `call_deferred("make_next_ai_move")`. No `_input` handler, no promotion UI, no highlights beyond `moved`. Configuration is top-of-script: `AI_DEPTH`, `var TRAINING_MODE` (the only mutable setting: `setup_agents` assigns `TRAINING_MODE = 0` in a distillation fallback branch that [KI-037](../known-issues.md#ki-037) notes is unreachable under the default configuration), `SAVE_MODELS_AFTER_GAME`, `MODEL_WHITE_PATH`, `MODEL_BLACK_PATH`, `LOAD_MODELS_ON_START`, `LEARNING_RATE`, `TRAIN_EVERY_N_MOVES`, `DISTILLATION_SEARCH_DEPTH`. With the defaults, the model-path and initialisation defects make training a no-op ([KI-006](../known-issues.md#ki-006), [KI-037](../known-issues.md#ki-037)); training modes and the harness are described in [neural-network.md](./neural-network.md). Training runs on the main thread after each move; distillation also runs its search there. After game over it prints the result and training summary, tries to save, then idles.

**Perft (`perft_analysis.gd`).** A playable board (clicks, promotion, undo) that runs `board.get_perft_analysis(depth)` for depth 1 to `perft_max_depth` (`@export`, default 5) on a worker thread at startup and after every move, promotion or undo, printing a table to stdout from the worker. The per-move divide prints only for the final depth, and each depth is recomputed from scratch ([KI-040](../known-issues.md#ki-040)). The header line "Move N" is `fen_history.size() - 1`. Reference perft values and how to check them are in [testing-and-validation.md](../development/testing-and-validation.md).

### 5.3 Drift matrix

| Feature | PvP (`board_0.gd`) | PvC | CvC | Perft |
|---|---|---|---|---|
| Script on | `CanvasLayer/board0` (`TextureRect`); root has none | Root `Node2D` | Root `Node2D` | Root `Node2D` |
| Board art | 128x128 `AtlasTexture` of an embedded texture | `Board0` sprite, `board0.png` 480x270 at (64, 64) | same as PvC | same as PvC |
| Board on screen | x 176..304, y 72..200 | art x 0..128, y 1..129; grid from (0, 0) | same | same |
| Background layer | `background.png` 480x270 | none | none | none |
| `Pieces` and `Highlights` parent | `board0` | root | root | root |
| Click to grid | `get_local_mouse_position()` of `board0` | global `event.position` | no input handler | global `event.position` |
| Quit key | Q, Esc (key repeat ignored) | none | none | none |
| Undo (Left, no echo guard) | one ply; prints whole `fen_history` | two plies; prints current FEN; refused while thinking | none | one ply; re-runs perft |
| Input gate | `is_promoting` | `is_promoting`, `ai_thinking`, engine's turn | n/a | `is_analyzing`, `is_promoting` |
| Promotion picker | yes; icons preset at build, reset per promotion | yes, but `setup_ui` never runs ([KI-001](../known-issues.md#ki-001)); icons set per promotion | none (engine moves always queen) | yes; icons set per promotion |
| Selection overlays | frame, aura, move, capture | frame, move, capture | none | frame, move, capture |
| Last-move marker | animated, two frames, 2 fps | static `moved` | static `moved` | static `moved` |
| Seasonal king sprites | yes | no | no | no |
| `spawn_highlight` null guard | yes | no | n/a | no |
| Texture filter | explicit nearest on `background`, `board0` | project default (nearest) | project default | project default |
| Move application | `attempt_move`, `commit_promotion` | human as PvP; engine via `make_move` | `make_move` | as PvP |
| Game-over feedback | `print()` | `print()` with win text | `print()` plus `status_label` | none (never checks) |
| On-screen text | none | `thinking_label` | `thinking_label`, `status_label` | none |
| Engine objects | none | one `NeuralNet` (should be `Agent`) | two `Agent`s | none |
| Worker thread | none | engine search | engine search | perft |
| `_exit_tree` joins worker | not needed | yes | yes | yes |
| `start_fen` meta | read | read | read | read |
| `fen_history` | printed on undo | resynced on undo | not kept | move number in the perft header |
| Unused `active_positions` local in `refresh_visuals` | absent | present | present | present |

Differences in a table cell are facts read from the source; none of them is a documented design decision. Proposed: treat PvP as the reference when in doubt, except where PvP itself is defective (echo guard, game over, engine errors).

### 5.4 Which functions are copies

Use this when fixing something: grep `func <name>` across `C.H.E.S.S/scenes/*/*.gd` and expect the hits below. `player_vs_player.gd` (orphan) also contains most of them. Proposed: do not edit it, because nothing loads it ([KI-076](../known-issues.md#ki-076)).

| Function or block | PvP | PvC | CvC | Perft | Differences |
|---|---|---|---|---|---|
| `load_aseprite_assets`, `get_slice_texture` | yes | yes | yes | yes | Same code (comments aside) |
| `piece_texture(color, type)` | inline `type + str(color)` | yes | yes | yes | |
| `setup_ui` | yes | yes (+ label) | labels only | yes | PvP presets icons |
| `grid_to_square`, `square_to_grid`, `get_data_at`, `decode_piece` | yes | yes | yes | yes | Same logic; Perft formats `get_data_at` and `decode_piece` differently |
| `get_valid_moves_for_piece` | yes | yes | no | yes | Same code |
| `_input` | yes | yes | no | yes | Quit, gates, coordinate source |
| `select_piece`, `deselect_piece`, `clear_temp_highlights`, `spawn_highlight` | yes | yes | no | yes | PvP: auras, null guard |
| `update_last_move_visuals`, `spawn_move_highlight` | animated | static | static | static | |
| `refresh_visuals` | yes | yes | yes | yes | PvP: santa king, no dead local |
| `start_promotion`, `_on_promotion_selected` | yes | yes | no | yes | PvC then starts the engine; Perft then starts perft |
| `revert_last_move`, `parse_uci_move`, `record_fen` | yes | yes (two plies) | no | yes | `record_fen` prints in PvP and PvC only |
| `check_game_over` | yes | yes | yes (returns `bool`) | no | |
| `grid_to_pixel`, `pixel_to_grid`, `is_on_board` | yes | yes | yes (last two unused) | yes | Same logic; PvP formats them over several lines |
| Piece and colour constants, `TILE_SIZE`, `BOARD_OFFSET` | yes | yes | yes | yes | Also redeclared from `board.h` |

## 6. Threading

PvP is single-threaded. The other three scenes run one `Thread` against the live `Board`, with no locking in C++. The rule and its reasoning are in [overview.md](./overview.md#6-threading-model) and [board-engine.md](./board-engine.md): **while a worker runs, the main thread makes no `Board` call at all.** The rule is absolute because even a pure getter such as `get_turn` reads state that the worker's make and unmake rewrite, which is a data race ([KI-080](../known-issues.md#ki-080), [KI-071](../known-issues.md#ki-071)). Separately, some bound methods also mutate `squares[]` temporarily when called alone: the legal-move and game-end queries (through `would_be_in_check_after_move` and `has_legal_moves`) and `get_perft_analysis` (through `make_move_fast` and `unmake_move_fast`); [KI-080](../known-issues.md#ki-080) lists which getters are genuine reads.

| | PvC (when working) | CvC | Perft |
|---|---|---|---|
| Thread variable | `ai_thread` | `ai_thread` | `perft_thread` |
| Busy flag | `ai_thinking` | `ai_thinking`; `game_finished` | `is_analyzing`; `analysis_queued` (dead) |
| Started by | `make_ai_move()` after a human move or promotion; a dead AI-first branch via `call_deferred` | `make_next_ai_move()`, first via `call_deferred` at the end of `_ready`, then after each move | `print_perft_analysis()` from `_ready`, and after every move, promotion and undo |
| Worker function | `_threaded_ai_search(max_depth)` calling `neural_net.run_iterative_deepening(max_depth)`; `make_ai_move` binds `AI_DEPTH` as `max_depth` | `_threaded_ai_search(max_depth, color)` calling that colour's `Agent` | `_threaded_perft_analysis(data)` calling `board.get_perft_analysis(depth)` for depth 1..`perft_max_depth`; prints from the worker |
| Data passed in | none; the engine reads the shared `Board` | `color` | `Dictionary` (FEN, move number, turn, max depth) captured on the main thread before `start` |
| Return path | `call_deferred("_on_ai_search_complete", best_move)` | `call_deferred("_on_ai_search_complete", best_move, color)` | `call_deferred("_on_perft_analysis_complete")` |
| Join | `_on_ai_search_complete` calls `wait_to_finish()` on the main thread | same | not joined on completion; the next `cleanup_thread()` (start of the next analysis) or `_exit_tree` joins |
| Main-thread guard | `_input` returns while `ai_thinking`; undo refuses; `make_ai_move` refuses a second start | no input; training and the next move happen only after the join | `_input` returns while `is_analyzing` |
| On exit | `_exit_tree` calls `cleanup_thread()`, which blocks until the search ends | same | same; blocks until the whole run ends |

Lifecycle: set the flag, create `Thread.new()` and `start(callable.bind(...))`; the worker computes and returns through `call_deferred`, which runs on the main thread.

- PvC and CvC: the deferred callback joins the thread (`wait_to_finish()`), clears the flag, and only then touches the `Board`.
- Perft: the deferred callback `_on_perft_analysis_complete` clears `is_analyzing` without joining; the join happens later in the next `cleanup_thread()` or in `_exit_tree`. The worker's last `Board` call (`get_perft_analysis`) has already returned by the time it calls `call_deferred`, so the main thread does not race a `Board` call even though the thread has not yet been joined.

`cleanup_thread()` calls `wait_to_finish()` only if `Thread.is_started()` is true. In a probe (Godot 4.7.2, 2026-11-27) `is_started()` stayed true after the worker had finished and was false only after `wait_to_finish()`. Why the scripts guard on it is not stated in the sources.

Hazards that remain:

- No search or perft can be cancelled, and the three scripts have no quit key, so closing the window during a run blocks in `_exit_tree` ([KI-039](../known-issues.md#ki-039)).
- The transposition table is static and shared by every `Agent` without locking. CvC is safe only because its searches are strictly serialised ([KI-071](../known-issues.md#ki-071)).
- `Agent.set_board` stores a raw pointer; today the `Board` and `Agent`s are siblings and the thread is joined in `_exit_tree`, so nothing dangles ([KI-035](../known-issues.md#ki-035)).
- Engine moves are applied by `make_move` without legality checks, and promotions always become queens ([KI-065](../known-issues.md#ki-065)).
- In CvC, training and distillation run on the main thread between searches and block the frame while they run ([KI-037](../known-issues.md#ki-037)).

## 7. Display settings and the WindowDpi removal

From `C.H.E.S.S/project.godot`:

| Setting | Value | Effect |
|---|---|---|
| `application/run/main_scene` | `uid://cfnymn6n4bk1u` | `player_vs_player.tscn` |
| `display/window/size/viewport_width`, `viewport_height` | 480, 270 | Base canvas for all layouts |
| `display/window/size/mode` | 3 | Fullscreen at start; no close button |
| `display/window/size/resizable` | false | |
| `display/window/stretch/mode` | `canvas_items` | Scales rendering, not a fixed pixel buffer |
| `display/window/stretch/scale_mode` | `integer` | Only whole-number scale factors; borders when the screen is not a multiple of 480x270 (Godot's documented behaviour) |
| `display/window/stretch/aspect` | not set; reads back as `keep` | |
| `rendering/textures/canvas_textures/default_texture_filter` | 0 (nearest) | Pixel art is not smoothed, including in scenes that do not set `texture_filter` |
| Autoloads | none (no `[autoload]` section) | |
| Input map | none | Scripts read raw keycodes: `KEY_Q`, `KEY_ESCAPE`, `KEY_LEFT`, `MOUSE_BUTTON_LEFT` |

### What removing WindowDpi means

`window_dpi.gd` is an autoload script that sets `content_scale_size` to 512x512 (canvas items, keep aspect, integer stretch), sets `win.size` to 512 x the screen scale, centres the window on the first call and re-applies on screen or scale changes. Commit `cdb5f3b` removed its `[autoload]` entry. Its commit message gives the reason: the script forced a 512x512 layout and resized the window, which broke the 480x270 fullscreen UI, and "exported builds showed a small grey square". The grey square cannot be checked from anything in the repo and was not reproduced here (headless, no export run); only the script's own behaviour above was read from source.

Consequences today:

- `project.godot` alone defines scaling: a 480x270 canvas, integer-scaled, fullscreen. The four mode scenes are laid out for exactly that: 16 px tiles and a 128 px board (PvP also has a 480x270 background).
- No repo code handles high-DPI screens or window placement any more. Behaviour on scaled displays is Unknown.
- The file and its `.gd.uid` remain, unreferenced ([KI-076](../known-issues.md#ki-076)). Re-adding it as an autoload would replace the 480x270 content size with 512x512 at runtime (it assigns `content_scale_size` in `_ready`); Inferred: it would also fight the fullscreen mode. Proposed: delete it, or check the PvP layout before wiring it back in.
- The 512x512-era layout survives in `main.tscn` ([KI-044](../known-issues.md#ki-044)).

## 8. The main menu

**What exists.** `main.tscn` is a `Node2D` named `Main` with `main.gd`, a `Board0` sprite at `(256, 256)` showing `board0.png`, and an empty `CanvasLayer` (the script adds a second one in `_ready`). `main.gd` contains a complete menu builder, `setup_main_menu_ui()`:

- `PanelContainer` `MainPanel`, themed with `assets/fonts/SheepyK4.ttc` at size 8 if the font loads.
- A title label ("Chess Engine Game Mode"), three toggle buttons ("P Vs P", "P Vs C", "Perft"; there is none for CvC), a "Starting Position (FEN):" line edit, a "Default" button (fills the standard FEN) and a "Play" button.
- `_on_play_pressed()` strips the text (empty means the standard FEN), stores it with `get_tree().root.set_meta("start_fen", ...)`, picks the scene path for `selected_mode`, checks `ResourceLoader.exists` and calls `change_scene_to_file`. The paths were corrected to the real files in `cdb5f3b`.
- `_process` re-centres the panel every frame. `_input` quits on Q.

**Why it is disabled.** `_ready` creates `ui_layer` but the `setup_main_menu_ui()` call is commented out. It was already commented out in the initial commit (`ac23f27`) and still is. `cdb5f3b` made `player_vs_player.tscn` the main scene instead; its message calls `main.tscn` "the bare main scene whose menu setup is commented out". Why the call was commented out originally is Unknown. Nothing else navigates back to the menu, so PvC, CvC and Perft run only when launched by path ([KI-043](../known-issues.md#ki-043)).

**Could it work?** Mostly. Probe, 2026-11-27: after `_ready`, calling `setup_main_menu_ui()` built a 104x104 panel at `(188, 83)` inside the 480x270 viewport, and `_on_play_pressed()` with the default FEN stored the meta and switched to the PvP scene, which started with that FEN. Before re-enabling it:

| Problem | Evidence |
|---|---|
| Q quits while typing a FEN. Any FEN containing `q` or `Q` is affected, which includes every FEN with a queen on the board or a `Q`/`q` castling right (the start position has both); a FEN with neither is not. Confirmed: with the line edit focused, a Q key event ended the process | [KI-044](../known-issues.md#ki-044) |
| `Board0` sits at `(256, 256)`: the opaque art starts at texture `(176, 72)` and the sprite's top-left is `(16, 121)`, so the art spans about x 192..320, y 193..321 and roughly the bottom 51 px fall outside the 270 px viewport. [KI-044](../known-issues.md#ki-044) estimates about 43 px from the slice rectangle in `board0.json`, whose y is 64 while the art starts at 72 | [KI-044](../known-issues.md#ki-044) |
| No CvC button: `main.gd` declares only `pvp_btn`, `pvc_btn` and `perft_btn` | [KI-043](../known-issues.md#ki-043) |
| The PvC entry would lead to a scene that cannot work | [KI-001](../known-issues.md#ki-001) |
| FEN text is not validated; an invalid one silently becomes the start position | [KI-044](../known-issues.md#ki-044), [KI-014](../known-issues.md#ki-014) |
| No scene returns to the menu | [KI-043](../known-issues.md#ki-043) |

Proposed: uncomment the call, check focus (or use `_unhandled_input`) before quitting on Q, remove or re-place the `Board0` sprite, add a CvC button and back-navigation, and validate the FEN with visible feedback. Do not change `run/main_scene` until PvP stays reachable from the menu.

## 9. Dead and orphaned code

| Item | Evidence | Register |
|---|---|---|
| `scenes/player_vs_player/player_vs_player.gd` and its `.gd.uid` (`uid://07hpleqtveks`) | No scene, script or project file references it. It `preload`s 18 files that do not exist (`assets/sprites/highlights/*.png`, `assets/sprites/pieces/*.png`). Loading it logs 18 `Preload file ... does not exist` parse errors and `can_instantiate()` is false. It uses the old 64 px `TILE_SIZE` and a 4x sprite scale | [KI-076](../known-issues.md#ki-076) |
| `window_dpi.gd` and its `.gd.uid` | No autoload, scene or script references it ([What removing WindowDpi means](#what-removing-windowdpi-means)) | [KI-076](../known-issues.md#ki-076) |
| PvP scene nodes `TextureButton` (hidden, empty `AtlasTexture`) and `BGStensil` (hidden, `z_index = -1`, embedded 480x270 WebP) | Both `visible = false`, no script touches them | [KI-076](../known-issues.md#ki-076) |
| `assets/textures/backgrounds/backgroundBGLayer_.png` | Referenced by no scene or script; decoded: fully transparent (used rect has zero size) | [KI-076](../known-issues.md#ki-076) |
| `assets/textures/backgrounds/board0.json` | Referenced by no code; its slice `(176, 64, 128, 128)` disagrees with the art, which starts at y = 72 | [KI-076](../known-issues.md#ki-076) |
| `assets/fonts/SheepyK4.ttc` | Used only by the disabled menu builder | [KI-076](../known-issues.md#ki-076) |
| Menu builder, button handlers and `_process` in `main.gd` | `setup_main_menu_ui()` is never called | [KI-043](../known-issues.md#ki-043) |
| Perft `analysis_queued` and its branches | `print_perft_analysis` is only reached when `is_analyzing` is false, so the queue branch cannot run | [KI-040](../known-issues.md#ki-040) |
| PvC AI-first branch | `ai_color = 1 - player_color` makes the `get_turn() == ai_color` test at start impossible | [KI-038](../known-issues.md#ki-038) |
| CvC `pixel_to_grid`, `is_on_board`, `training_positions`, `training_targets` | Never called or read | [KI-075](../known-issues.md#ki-075) |
| `active_positions` local in `refresh_visuals` (PvC, CvC, Perft) | Filled, never read | none |
| `main.tscn` declared `CanvasLayer` | The script creates its own `ui_layer`; the declared one stays empty | none |

Tooling coupling that is not dead: the PvP scene's `metadata/_aseprite_wizard_*` entries point at `res://aseprite/CHESS_UI.aseprite` (committed, hidden from import by a `.gdignore`), and the plugin that reads them is not in the repo ([KI-077](../known-issues.md#ki-077)).

## 10. Checklists

### Adding a new mode scene

Proposed: this is a recommended procedure assembled from the defects in the register; the code enforces none of it. A shorter file-level recipe with a `_ready` code block, the menu wiring and a smoke-test command is in [conventions.md section 5.5](../development/conventions.md#55-add-a-scene-mode). This checklist adds the scene-specific traps (inherited defects, input, threads, results); use both.

1. **Decide whether a copy is the right move.** PvP (`board_0.gd`) is the most complete and least drifted reference; copy from it, not from the older scenes. Proposed: extract a shared board-view script first (see the last step of the four-copies checklist) so the new scene does not become a fifth copy. If you copy PvP, do not carry over as they are:
    - the `frames.add_animation("default")` line in `spawn_move_highlight`, which logs two errors per move ([KI-042](../known-issues.md#ki-042));
    - `check_game_over`, which only prints ([KI-007](../known-issues.md#ki-007));
    - the Left-arrow undo branch, which has no `not event.echo` guard ([KI-041](../known-issues.md#ki-041));
    - the hard-coded `White to move` print;
    - the promotion panel's fixed `Vector2(10, 52)`, which is not relative to the board (see [Promotion UI](#38-promotion-ui)).
2. **Create the files** as `C.H.E.S.S/scenes/<mode>/<mode>.tscn`, `<mode>.gd` and its `.gd.uid` sidecar, which move together; the uid rules are in [conventions.md](../development/conventions.md#21-the-sidecar-rule). `change_scene_to_file` and `load()` strings are not uid-tracked.
3. **Follow the `_ready` order**: load the atlas, add `Highlights`, then `Pieces`, then `Board.new()` and `add_child(board)`, and only then read the `start_fen` meta and call `setup_board` ([KI-066](../known-issues.md#ki-066)), then `refresh_visuals()`.
4. **Lay out for 480x270** with 16 px tiles. Proposed: if the board is not at the viewport origin, give it its own node and convert clicks with `get_local_mouse_position()` as PvP does, rather than adding offsets to `event.position`; and add a background layer, which PvC, CvC and Perft lack ([KI-075](../known-issues.md#ki-075)).
5. **Redeclare the piece and colour constants** and decode the piece byte as in `decode_piece`. Use the right colour convention per class: `Board` takes 0/1, `Agent` takes 8/16 ([KI-024](../known-issues.md#ki-024)).
6. **Input.** Proposed: put the quit handler first, before any `is_promoting`, `ai_thinking` or `is_analyzing` return, and add `not event.echo` to undo ([KI-039](../known-issues.md#ki-039), [KI-041](../known-issues.md#ki-041)).
7. **Engines.** Declare and create `Agent`, not `NeuralNet`: `set_board` and the search methods are bound only on `Agent` ([KI-001](../known-issues.md#ki-001)). Proposed: follow CvC's order (`add_child` both nodes, then `set_board`); `Agent::set_board` only stores the pointer and has no scene-tree precondition. Apply engine moves with `make_move`, knowing it queens and does not validate ([KI-065](../known-issues.md#ki-065)).
8. **Threads.** Follow [Threading](#6-threading): flag, snapshot, `Thread.new().start`, `call_deferred` result, `wait_to_finish` on the main thread, join in `_exit_tree`, no `Board` call on the main thread while the flag is set.
9. **Game results.** Proposed: show the result on screen and lock board input after game over, keeping undo ([KI-007](../known-issues.md#ki-007)), instead of copying the print-only `check_game_over`.
10. **Wire it in.** The menu is disabled, so a scene is reachable only by path. If the menu is re-enabled, add a button and a `match` arm in `main.gd` ([conventions.md](../development/conventions.md#55-add-a-scene-mode) lists the pieces).
11. **Test headless** with `timeout`, a SceneTree driver and the recipe in [Clicking through PvP](#clicking-through-pvp-from-a-scenetree-script). A normal move sequence should log no `ERROR` lines, except the two [KI-042](../known-issues.md#ki-042) lines per move if `spawn_move_highlight` was copied unchanged.
12. **Style and release safety.** Tabs in GDScript, LF line endings ([conventions.md](../development/conventions.md)). Do not edit `C.H.E.S.S/CHANGELOGS.md` unless cutting a release: a push touching it starts the release workflow ([release-and-ci.md](../development/release-and-ci.md)).
13. **Update the docs**: the inventory in [Scene inventory](#1-scene-inventory), the [drift matrix](#53-drift-matrix), and [status.md](../status.md); the full docs-maintenance rules are in [conventions.md](../development/conventions.md#57-add-a-doc-and-keep-docs-current).

### Fixing something that exists in four copies

Proposed: this is a recommended procedure; the code enforces none of it.

1. **Find every copy** with `grep -n "func <name>" C.H.E.S.S/scenes/*/*.gd` and compare against [Which functions are copies](#54-which-functions-are-copies). `player_vs_player.gd` is an orphan (nothing loads it). Proposed: ignore it and do not patch it.
2. **Diff the bodies before editing.** The copies are not identical: the coordinate source (`get_local_mouse_position()` vs `event.position`), the gates in `_input`, the `Highlights` parent and PvP's extras differ.
3. **Apply the fix to each copy in that copy's own idiom.** If a scene cannot exercise the code (CvC has no input; PvC is blocked by [KI-001](../known-issues.md#ki-001)), still patch it so the copies do not diverge further, and say so in the commit message.
4. **Verify per scene**: run each one headless under `timeout`, drive input with a SceneTree script where the scene has input, and check the log for new `ERROR` or `SCRIPT ERROR` lines. For move-generation changes the C++ side has its own checks ([testing-and-validation.md](../development/testing-and-validation.md)).
5. **Check the C++ side of UI behaviour.** A UI move rule lives in the `Board` UI/Array pipeline, not in the scenes; a scene-side fix cannot change legality ([board-engine.md](./board-engine.md)).
6. **Do not touch `CHANGELOGS.md`** as part of a fix.
7. **Update this page** if a function's copy count or a drift-matrix cell changes.
8. **Proposed, once a fix touches three or more copies:** move atlas loading, the four coordinate helpers, piece drawing, highlight management and the promotion picker into one shared script or scene that each mode attaches its own input and threading to. Constraints: `.tscn` files reference scripts by uid; PvP's scene root has no script; the three non-PvP scenes would need a background and board layout like PvP's to share it ([KI-075](../known-issues.md#ki-075)).

## 11. Defects that affect this layer

Every entry is described in full in the [register](../known-issues.md); this table only points at it. Severity is copied from the register and the rows are sorted by it.

| Id | Severity | Scene | In one clause |
|---|---|---|---|
| [KI-001](../known-issues.md#ki-001) | blocker | PvC | `NeuralNet` has no `set_board`; `_ready` aborts and play soft-locks after one move |
| [KI-006](../known-issues.md#ki-006) | major | CvC | Model paths are double-prefixed, so no model loads or saves |
| [KI-007](../known-issues.md#ki-007) | major | PvP | Game result is only printed; nothing locks play |
| [KI-009](../known-issues.md#ki-009) | major | all (release) | CI never builds the extension; the export is expected to fail at its first preset, so no scene ships from CI |
| [KI-016](../known-issues.md#ki-016) | minor | PvP | No promotion cancel; `promotion_pending` survives undo |
| [KI-020](../known-issues.md#ki-020) | minor | PvC, CvC | Search considers four promotion pieces but `make_move` always queens |
| [KI-035](../known-issues.md#ki-035) | minor | CvC | `Agent.set_board` keeps a raw `Board*`; nothing dangles today |
| [KI-037](../known-issues.md#ki-037) | minor | CvC | The default config never initialises a network |
| [KI-038](../known-issues.md#ki-038) | minor | PvC | AI-first branch is dead; no colour choice |
| [KI-039](../known-issues.md#ki-039) | minor | PvC, CvC, Perft | No quit key; exit joins an uncancellable worker |
| [KI-040](../known-issues.md#ki-040) | minor | Perft | Prints counts, checks nothing |
| [KI-041](../known-issues.md#ki-041) | minor | PvP, PvC, Perft | Undo has no key-echo guard |
| [KI-042](../known-issues.md#ki-042) | minor | PvP | Two `SpriteFrames` errors per move |
| [KI-043](../known-issues.md#ki-043), [KI-044](../known-issues.md#ki-044) | minor | Main | Menu unreachable; Q quits while typing, board misplaced, FEN unvalidated |
| [KI-065](../known-issues.md#ki-065) | info | PvC, CvC | `make_move` trusts its caller |
| [KI-066](../known-issues.md#ki-066) | info | all | `Board._ready()` discards an earlier FEN |
| [KI-071](../known-issues.md#ki-071) | info | CvC | Shared unsynchronised table; safe only through serialisation |
| [KI-075](../known-issues.md#ki-075) | info | PvC, CvC, Perft | Top-left board, 1 px art offset, no background, input drift from PvP |
| [KI-076](../known-issues.md#ki-076) | info | PvP area | Orphaned script, unused nodes and assets |
| [KI-077](../known-issues.md#ki-077) | info | PvP | Art pipeline depends on a plugin that is not in the repo |

Related pages: [status.md](../status.md), [roadmap.md](../roadmap.md), [overview.md](./overview.md), [board-engine.md](./board-engine.md), [search-and-evaluation.md](./search-and-evaluation.md), [neural-network.md](./neural-network.md), [visual-and-ui-design.md](../design/visual-and-ui-design.md), [game-design.md](../design/game-design.md).
