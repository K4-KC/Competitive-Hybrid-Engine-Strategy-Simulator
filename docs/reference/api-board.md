# API reference: Board

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `board.h`, `board.cpp` and `register_types.cpp`, plus headless runtime probes in Godot 4.7.2 against a scratch copy of the project with the prebuilt Linux debug extension: a ClassDB listing of `Board`, probes of the behaviours quoted in each section, and the section 10 examples assembled into one script and run. **Audience:** contributors and maintainers.

`Board` (`C.H.E.S.S/modules/board.h`, `board.cpp`) is the rules engine exposed to GDScript. This page covers what GDScript can call. Internals (the two move pipelines, piece lists, hashing) are in [board-engine.md](../architecture/board-engine.md). `Agent` and `NeuralNet` are in [api-agent-and-nn.md](api-agent-and-nn.md).

## 1. Conventions

### 1.1 Class facts

| Item | Value |
|---|---|
| Class | `Board`, extends `Node2D`. Registered by `ClassDB::register_class<Board>()` in `register_types.cpp` at `MODULE_INITIALIZATION_LEVEL_SCENE`. |
| Creation | `Board.new()`. ClassDB reports it instantiable. |
| Bound surface | 22 methods, all documented below. No properties, signals or constants are registered (ClassDB probe returned empty lists). `Board` overrides only `_ready` and draws nothing. |
| `_ready` | Resets to the start position. It runs when the node first enters the tree, so call `setup_board` after `add_child` ([KI-066](../known-issues.md#ki-066)). |
| Not bound | Everything else on the C++ class, for example `get_hash`, `count_all_moves`, `is_king_in_check`, `has_legal_moves`, `is_square_attacked_fast`, `make_move_fast`, `unmake_move_fast`, the `generate_*` family and the king and piece-list accessors. The ClassDB listing holds only the 22 methods in this page, and `has_method()` returned false for each of these names that was probed. |

A `Board` that was never added to the tree is not initialised: its squares are empty until `setup_board` runs, and its king cache, castling rights and hash are not consistent with that empty board ([KI-066](../known-issues.md#ki-066)). After `setup_board` it is usable without being in the tree, but a later `add_child` fires `_ready` and discards the setup (probe: a FEN set before `add_child` read back as the start position afterwards).

### 1.2 Square encoding

Every `pos`, `square`, `start` and `end` argument is an index `rank * 8 + file`, with rank 0 the white back rank and file 0 the a-file.

| Square | a1 | b1 | h1 | a2 | e2 | e4 | a7 | a8 | e8 | h8 |
|---|---|---|---|---|---|---|---|---|---|---|
| Index | 0 | 1 | 7 | 8 | 12 | 28 | 48 | 56 | 60 | 63 |

Valid squares are 0..63. The sentinel for "no square" is 255 (returned by `coords_to_pos` and `algebraic_to_square`). Scenes use a different grid, `Vector2i(file, 7 - rank)`; the bound `pos_to_coords` returns `Vector2i(rank, file)`, with the rank in x. See [ui-and-scenes.md](../architecture/ui-and-scenes.md).

### 1.3 Piece byte

`get_piece_on_square` returns one byte: the piece type in the low three bits ORed with a colour flag.

| Type | Empty | Pawn | Knight | Bishop | Rook | Queen | King |
|---|---|---|---|---|---|---|---|
| Low three bits | 0 | 1 | 2 | 3 | 4 | 5 | 6 |

| Colour flag | White | Black | Type mask | Colour mask |
|---|---|---|---|---|
| Value | 8 | 16 | 7 | 24 |

Probe on the start position: a1 (white rook) = 12, e1 white king = 14, e2 white pawn = 9, e8 black king = 22. Decode with `piece & 7` and `piece & 24`.

These values are `#define`s in `board.h` and are not bound: there is no `Board.PIECE_PAWN`. Redeclare what you need as GDScript consts (every scene does; see the first example below). The same applies to the masks and the `DIR_*` offsets.

### 1.4 Colour convention

| Where | White | Black |
|---|---|---|
| Return value of `get_turn` | 0 | 1 |
| Colour parameter of `get_all_possible_moves` | 0 | 1 (the C++ tests `color == 0`, so every other value selects black's pieces) |
| Colour parameter of `is_check`, `is_checkmate`, `is_stalemate` | 0 | 1. Only 0 and 1 are meaningful: for 2 or more, the black king is tested against black attackers (the C++ computes the attacker colour as `1 - color` in a `uint8_t`, which is non-zero) |
| Colour bits of a piece byte | 8 | 16 |
| `Agent` colour parameters | 8 | 16 |
| `get_game_result` return | 1 = white wins | 2 = black wins; 3 = draw |

Convert a piece byte to a `Board` colour with `0 if (piece & 24) == 8 else 1`. Passing the wrong convention is silent and returns a plausible wrong answer. Probe on the start position: `is_check(0)` and `is_check(1)` return false, while `is_check(2)`, `is_check(8)`, `is_check(16)` and `is_check(255)` return true ([KI-024](../known-issues.md#ki-024)).

### 1.5 Argument types and coercion

GDScript sees all numeric parameters as `int`. In C++ the `pos`, `square`, `start`, `end`, `piece`, `color` and `depth` parameters are `uint8_t`, so an out-of-range int wraps modulo 256 and a float truncates before the method's own `>= 64` guard runs. Probes: `get_piece_on_square(256)` returned the piece on square 0, and `attempt_move(264, 272)` played a2a3. `coords_to_pos` is the exception: it takes unnarrowed ints and does its own range check (`coords_to_pos(256, 0)` returned 255, while `pos_to_coords(256)` returned `(0, 0)`).

A call with the wrong argument type still runs the method with the coerced value ([KI-023](../known-issues.md#ki-023)). In the debug extension build the call also raises a script error that aborts the calling GDScript function, but the method has already run. Probe: `board.call("setup_board", 5)` reported `Cannot convert argument 2 from int to String` and left the board empty (`8/8/8/8/8/8/8/8 w - - 0 1`). Per KI-023, a release build does no validation at all (from source, not run here). Proposed: pass typed `int` and `String` values and range-check them in GDScript.

### 1.6 Return values and failure

The C++ layer never raises an error. Bad input gives a sentinel that can collide with a valid value ([KI-036](../known-issues.md#ki-036)):

| Situation | Result |
|---|---|
| Square out of range in a query | `get_piece_on_square` 0, `get_legal_moves_for_piece` `[]`, `pos_to_coords` `(-1, -1)`, `square_to_algebraic` `""` |
| Rejected move | `attempt_move` returns 0 |
| Unparsable FEN | `setup_board` loads the start position and returns nothing ([KI-014](../known-issues.md#ki-014)) |
| Nothing to do | `commit_promotion` with no pending promotion and `revert_move` with empty history are no-ops |
| Unparsable algebraic or bad coordinates | `algebraic_to_square` and `coords_to_pos` return 255 |

### 1.7 Move representations

No move object is bound. Moves appear in three shapes, and only the string shape carries a promotion piece:

| Shape | Produced by | Example |
|---|---|---|
| Destination `int` (origin is the argument) | `get_legal_moves_for_piece` | `20` |
| `Dictionary` `{"from": int, "to": int}` | `get_all_possible_moves` | `{ "from": 12, "to": 28 }` |
| `String`, long algebraic ("UCI"): origin, destination, optional lowercase `q`/`r`/`b`/`n` | `get_moves`, keys of `get_perft_analysis` | `"e2e4"`, `"a7a8n"`, castling `"e1g1"` |

Castling is a king move of two squares (`e1g1`, `e1c1`, `e8g8`, `e8c8`). En passant is a pawn move onto the en passant square. There are no capture, check or disambiguation marks.

### 1.8 Mutation and threading

There are no locks and no signals. While any worker thread uses a `Board` (search, perft), the main thread must not call any method on it, including the pure reads: they read data the worker is rewriting, so they are data races even when they would not corrupt state ([KI-071](../known-issues.md#ki-071), [KI-080](../known-issues.md#ki-080)). The scenes follow this with an `ai_thinking` / `is_analyzing` flag; see [overview.md](../architecture/overview.md) and [ui-and-scenes.md](../architecture/ui-and-scenes.md).

The nine methods marked const in the [index](#2-method-index) are pure reads. The legal-move queries, the game-end queries and the legality check inside `attempt_move` temporarily write `squares[]` and the king cache and restore them before returning. `get_perft_analysis` makes and unmakes moves on the fast pipeline and restores everything except piece-list order ([KI-067](../known-issues.md#ki-067)). Which internal call writes what is in [board-engine.md](../architecture/board-engine.md#which-calls-mutate-state-temporarily).

State touched by the persistent methods (`setup_board`, `set_piece_on_square`, `attempt_move`, `commit_promotion`, `make_move`, `revert_move`):

| Method | Squares, hash | Turn | Castling, en passant | Clocks | History | `promotion_pending` |
|---|---|---|---|---|---|---|
| `setup_board` | Rebuilt from the FEN (start position on failure) | From FEN; unchanged if the FEN has one field ([KI-014](../known-issues.md#ki-014)) | From FEN | From FEN | Cleared | Cleared only on the failure fallback ([KI-016](../known-issues.md#ki-016)) |
| `set_piece_on_square` | One square and the hash; king cache if a king is placed; piece lists not updated | No | No | No | No | No |
| `attempt_move` returns 1 | Updated | Flipped | Updated | Updated | +1 record | Must be clear |
| `attempt_move` returns 2 | Unchanged | Unchanged | Unchanged | Unchanged | Unchanged | Set |
| `commit_promotion` | Updated | Flipped | Updated | Updated | +1 record | Cleared (only if it was set) |
| `make_move` | Updated | Flipped | Updated | Updated | +1 record | Ignored |
| `revert_move` | Restored | Flipped back | Restored | Restored | -1 record | Ignored, not cleared |

An `Agent` stores a raw `Board*` with no lifetime tracking, so do not free a `Board` while an `Agent` still holds it ([KI-035](../known-issues.md#ki-035); see [api-agent-and-nn.md](api-agent-and-nn.md)).

### 1.9 State with no getter

Some state is not bound (see "Not bound" in [1.1](#11-class-facts)). Proposed ways to get at it:

| State | Proposed approach |
|---|---|
| Pending promotion | Track it in the caller: it is set when `attempt_move` returns 2 and cleared by `commit_promotion`. The scenes keep an `is_promoting` flag for this. `revert_move` does not clear it, and `setup_board` clears it only when it falls back to the start position ([KI-016](../known-issues.md#ki-016)). |
| Castling rights, en passant square, halfmove clock, fullmove number | Fields 3 to 6 of `get_fen().split(" ")`. Probe after `e2e4` from the start position: `["rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR", "b", "KQkq", "e3", "0", "1"]`. The en passant field is printed after every double push ([KI-064](../known-issues.md#ki-064)), and the clock is a `uint8_t` ([KI-017](../known-issues.md#ki-017)). |
| Whether the side to move is in check | `board.is_check(board.get_turn())`. Probe: true after `f2f3 e7e5 g2g4 d8h4`, where `get_game_result()` is 2. |

## 2. Method index

| Method | Group | Returns | Bound const |
|---|---|---|---|
| [`get_turn`](#get_turn) | State | `int` | yes |
| [`get_piece_on_square`](#get_piece_on_square) | State | `int` | yes |
| [`set_piece_on_square`](#set_piece_on_square) | State | nothing | no |
| [`setup_board`](#setup_board) | Setup | nothing | no |
| [`get_fen`](#get_fen) | Setup | `String` | yes |
| [`attempt_move`](#attempt_move) | Moves | `int` | no |
| [`commit_promotion`](#commit_promotion) | Moves | nothing | no |
| [`revert_move`](#revert_move) | Moves | nothing | no |
| [`get_moves`](#get_moves) | Moves | `Array` of `String` | yes |
| [`make_move`](#make_move) | Moves | nothing | no |
| [`get_legal_moves_for_piece`](#get_legal_moves_for_piece) | Queries | `Array` of `int` | no |
| [`get_all_possible_moves`](#get_all_possible_moves) | Queries | `Array` of `Dictionary` | no |
| [`is_check`](#is_check) | Game state | `bool` | yes |
| [`is_checkmate`](#is_checkmate) | Game state | `bool` | no |
| [`is_stalemate`](#is_stalemate) | Game state | `bool` | no |
| [`is_game_over`](#is_game_over) | Game state | `bool` | no |
| [`get_game_result`](#get_game_result) | Game state | `int` | no |
| [`get_perft_analysis`](#get_perft_analysis) | Perft | `Dictionary` | no |
| [`pos_to_coords`](#9-coordinate-and-notation-helpers) | Utility | `Vector2i` | yes |
| [`coords_to_pos`](#9-coordinate-and-notation-helpers) | Utility | `int` | yes |
| [`square_to_algebraic`](#9-coordinate-and-notation-helpers) | Utility | `String` | yes |
| [`algebraic_to_square`](#9-coordinate-and-notation-helpers) | Utility | `int` | yes |

## 3. State access

#### `get_turn`

`get_turn() -> int`

- **Returns:** 0 if white is to move, 1 if black is to move. A new `Board` starts at 0.
- **Effects:** none.
- **Caveats:** the value follows applied moves, not piece colours. `make_move` flips it whatever colour moved ([KI-065](../known-issues.md#ki-065)). A one-field FEN leaves it unchanged rather than resetting it ([KI-014](../known-issues.md#ki-014)).

#### `get_piece_on_square`

`get_piece_on_square(pos: int) -> int`

- **Parameters:** `pos`, a square index.
- **Returns:** the piece byte ([1.3](#13-piece-byte)), 0 for an empty square. Also 0 for `pos` 64..255 (`pos` is narrowed to `uint8_t` first, so 256 reads square 0).
- **Effects:** none. Reads `squares[]`, so it sees `set_piece_on_square` edits.
- **Caveats:** 0 means both "empty" and "out of range".

#### `set_piece_on_square`

`set_piece_on_square(pos: int, piece: int) -> void`

- **Parameters:** `pos`, a square index (ignored if >= 64); `piece`, a raw byte, not validated.
- **Effects:** writes `squares[pos]` and XORs the Zobrist hash out for the old piece and in for the new one. If the new piece's type bits are king it sets that colour's king cache; removing a king does not clear the cache. It does not update the piece lists, castling rights, en passant, clocks, turn or history.
- **Caveats:** the UI-path queries (`get_legal_moves_for_piece`, `get_all_possible_moves`, `is_check`) read `squares[]`, while perft and `Agent` search read the piece lists, so the two disagree afterwards. Probe: clearing e2 and putting a pawn on e4 on the start position gave 30 moves from `get_all_possible_moves` and 29 from the sum of `get_perft_analysis(1)`. The only difference was `e4e5`: perft omits it because the new pawn is not in the piece list, so the UI-path count of 30 is the correct one for the edited board. Stale list entries can also corrupt `Agent` feature extraction ([KI-022](../known-issues.md#ki-022)). Proposed: build positions with `setup_board(fen)` instead. No GDScript file in the repository calls this method.

## 4. Setup and FEN

#### `setup_board`

`setup_board(fen_notation: String) -> void`

- **Parameters:** a FEN string. Fields are split on single spaces, so repeated spaces shift every later field.
- **Returns:** nothing. There is no success flag; check the result with `get_fen`.
- **Effects:** `parse_fen` first clears the board, which also clears the move history, so `get_moves()` is empty and `revert_move()` does nothing afterwards. On success it rebuilds the king cache, piece lists and hash. On failure it silently loads the start position (and resets turn, rights and clocks).
- **Preconditions:** call it after `add_child` ([KI-066](../known-issues.md#ki-066)). Do not call it while a promotion is pending ([KI-016](../known-issues.md#ki-016)).
- **What the caller sees:** an unknown placement character (including `0` and `9`) makes the call load the start position; an empty string is not a failure and gives an empty board. Rank shape, king count, castling rights, the en passant square and the clocks are taken on trust. Missing trailing fields take defaults: no castling rights (not `KQkq`), no en passant square, halfmove 0, fullmove 1; a missing side-to-move field leaves the turn unchanged. Clocks are truncated to `uint8_t` and `uint16_t` (300 becomes 44). The field-by-field table and its probes are in [board-engine.md](../architecture/board-engine.md#parsing).

**Caveats:** [KI-014](../known-issues.md#ki-014) (no validation: bad FENs become the start position or a corrupted board, a king-less or malformed position is accepted), [KI-013](../known-issues.md#ki-013) (castling rights are trusted against piece placement), [KI-015](../known-issues.md#ki-015) (a side with pieces but no king reaches undefined behaviour in perft and `Agent` search), [KI-017](../known-issues.md#ki-017) (clock truncation).

#### `get_fen`

`get_fen() -> String`

- **Returns:** a six-field FEN: placement from rank 8, `w`/`b`, castling letters in `KQkq` order or `-`, en passant square or `-`, halfmove clock, fullmove number. Start position: `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1`.
- **Effects:** none.
- **Caveats:** the en passant square is emitted after every two-square pawn push whether or not an enemy pawn can capture, so equal positions can give different strings ([KI-064](../known-issues.md#ki-064); probe: after `e2e4` the FEN contains `e3`). The string reflects `set_piece_on_square` edits and carries no move history.

## 5. Making and undoing moves

#### `attempt_move`

`attempt_move(start: int, end: int) -> int`

The human-move entry point. It validates, then applies.

- **Parameters:** `start`, `end`: square indices.
- **Returns:** 0 rejected, 1 made, 2 promotion pending (board unchanged).
- **Rejected (0) when:** a promotion is already pending; either square is >= 64 after narrowing; `start` is empty; the piece on `start` is not the colour to move; `end` is not in `get_legal_moves_for_piece(start)`.
- **Effects on 1:** applies the move, including castling (king moves two squares), en passant (pawn onto the en passant square) and captures; updates castling rights, en passant square, clocks, hash, piece lists and turn; appends one record and one notation string to the history.
- **Effects on 2:** the pawn reaches the last rank. Nothing on the board changes and nothing is appended to the history; the target is remembered. Call `commit_promotion` next, and do not call `revert_move` or `setup_board` in between ([KI-016](../known-issues.md#ki-016)). While pending, every `attempt_move` returns 0, which looks the same as an illegal move.
- **Caveats:** no game-over guard ([KI-007](../known-issues.md#ki-007)): after a 50-move draw, `attempt_move` still accepts moves (probe: `e8e7` accepted at halfmove clock 100). After checkmate the mated side simply has no legal move. Legality inherits the castling caveat ([KI-013](../known-issues.md#ki-013)). Narrowing: `attempt_move(264, 272)` plays a2a3 ([KI-023](../known-issues.md#ki-023)).

#### `commit_promotion`

`commit_promotion(type_str: String) -> void`

- **Parameters:** `type_str`: only the first character is read, case-insensitive: `q`, `r`, `b`, `n`. Any other input, including `""`, `"x"`, `"k"` and `"knight"`, silently promotes to a queen.
- **Effects:** if a promotion is pending, plays the remembered pawn move, replaces the pawn on the last rank with the chosen piece in the mover's colour, appends the history record (notation gains the piece letter, e.g. `a7a8n`) and clears the pending flag.
- **Preconditions:** a promotion must be pending. With nothing pending it returns without doing anything.
- **Caveats:** it does not re-validate. If the board changed after `attempt_move` returned 2 (for example `revert_move` or `setup_board`), the stale commit plays the old move out of turn or writes a colourless piece ([KI-016](../known-issues.md#ki-016)). There is no cancel call. The PvP, PvC and Perft scenes block input and undo while a promotion is pending; the CvC scene has no promotion UI and no undo, and always queens through `make_move`.

#### `revert_move`

`revert_move() -> void`

- **Effects:** pops the last history record and restores squares, piece lists, king cache, castling rights, en passant square, halfmove clock, fullmove number, hash and turn. A promoted piece reverts to a pawn. It works for moves made by `attempt_move`, `commit_promotion` and `make_move` alike. With empty history it does nothing.
- **Caveats:** it does not clear a pending promotion ([KI-016](../known-issues.md#ki-016)). History starts at the last `setup_board`, so there is no undo past the loaded position. Each call undoes one ply; holding the PvP undo key repeats it ([KI-041](../known-issues.md#ki-041)).

#### `get_moves`

`get_moves() -> Array`

- **Returns:** a new `Array` of `String`, one per ply since the last `setup_board`, oldest first, in the long algebraic form of [1.7](#17-move-representations). Probes: `["e2e4"]`, `["e1g1", "e8c8"]`, `["a7a8n"]`.
- **Effects:** none. The array is a copy.
- **Caveats:** `make_move` promotions are recorded as `...q`. The list starts empty after `setup_board`, whatever position was loaded.

#### `make_move`

`make_move(start: int, end: int) -> void`

The path used to apply AI moves.

- **Parameters:** `start`, `end`: square indices.
- **Preconditions:** none beyond both squares being < 64 and `start` being non-empty; otherwise it returns silently. It does not check legality, whose turn it is, or a pending promotion ([KI-065](../known-issues.md#ki-065)).
- **Effects:** applies the move like `attempt_move` does. Castling is inferred from a king moving two squares and en passant from a pawn moving onto the en passant square. A pawn reaching the last rank is always replaced by a queen. The history gets a record. The turn flips whatever colour moved: probe on the start position, `make_move(52, 36)` (a black pawn) left black to move.
- **Caveats:** `Agent` search considers four promotion pieces but its result carries only `from` and `to`, so an under-promotion that the search preferred is played as a queen ([KI-020](../known-issues.md#ki-020)). Own-piece targets are applied as given.

## 6. Legal-move queries

Both methods use the UI pipeline (pseudo-legal generation filtered by "does this leave my king attacked"), not the fast pipeline that perft and search use. The register reports that the two pipelines agreed on every legal position its out-of-repository harness tested ([KI-063](../known-issues.md#ki-063); not reproduced in full here). Probe in the extension: the move set from `get_all_possible_moves(get_turn())` equalled the root keys of `get_perft_analysis(1)` (promotion letters stripped) on the start position, Kiwipete, and three further perft test positions. Neither is turn-aware ([KI-019](../known-issues.md#ki-019)).

#### `get_legal_moves_for_piece`

`get_legal_moves_for_piece(square: int) -> Array`

- **Parameters:** `square`, a square index.
- **Returns:** an `Array` of `int` destination squares. `[]` for an empty or out-of-range square. A promotion square appears once, with no piece choice. Castling appears as the king's two-square destination (`6` or `2` for white). Order follows the generator: pawns forward one, forward two, then captures (toward the a-file first); knights and kings in table order; sliders by direction; castling targets last. Probes: knight b1 gives `[18, 16]`; white pawn e4 with a black pawn on d5 gives `[36, 35]`; king e1 against a rook on d2 gives `[5, 11]`; a pinned knight gives `[]`.
- **Effects:** temporarily writes `squares[]` and the king cache while testing each candidate, then restores them.
- **Caveats:** the colour comes from the piece on the square, not from the turn, so it answers for the side that is not to move. After 1.e4 the probe `get_legal_moves_for_piece(11)` (white pawn d2, black to move) returns `[19, 27, 20]`: the last entry is a phantom en passant move onto e3 ([KI-019](../known-issues.md#ki-019)). It trusts castling rights without checking the king's real square or a rook ([KI-013](../known-issues.md#ki-013)). Proposed: call `attempt_move` for the authoritative accept/reject.

#### `get_all_possible_moves`

`get_all_possible_moves(color: int) -> Array`

- **Parameters:** `color`, 0 for white, anything else for black ([1.4](#14-colour-convention)).
- **Returns:** an `Array` of `Dictionary`, each `{"from": int, "to": int}`, ordered by origin square ascending and then as in `get_legal_moves_for_piece`. Promotions appear once, not four times: from `1n5k/P7/8/8/8/8/8/K7 w` the pawn gives `{from: 48, to: 56}` and `{from: 48, to: 57}`. Empty when the colour has no legal move. From the start position the count is 20 for either colour.
- **Effects:** as `get_legal_moves_for_piece`, once per piece.
- **Caveats:** not turn-aware, so asking for the side that is not to move returns phantom en passant moves (probe: after 1.e4, `get_all_possible_moves(0)` returned 32 entries including `d2e3` and `f2e3`, [KI-019](../known-issues.md#ki-019)). `get_all_possible_moves(8)` and `(1)` both return black's moves ([KI-024](../known-issues.md#ki-024)).

## 7. Game state

Colour arguments use the 0/1 convention ([1.4](#14-colour-convention)). Game end covers checkmate, stalemate and an automatic draw at halfmove clock 100. It does not detect repetition or insufficient material ([KI-018](../known-issues.md#ki-018)). Nothing freezes the board when the game ends; the caller must stop play ([KI-007](../known-issues.md#ki-007), a major issue: the live PvP scene only prints the result).

#### `is_check`

`is_check(color: int) -> bool`

- **Returns:** whether that colour's king is attacked, using the cached king square. False when the colour has no king.
- **Effects:** none (a pure read).
- **Caveats:** colour convention ([KI-024](../known-issues.md#ki-024)).

#### `is_checkmate`

`is_checkmate(color: int) -> bool`

- **Returns:** true if the colour is in check and has no legal move.
- **Effects:** when in check, runs the temporary-write generation described in [1.8](#18-mutation-and-threading); otherwise returns false immediately.
- **Caveats:** not tied to the turn; `get_game_result` calls it for both colours.

#### `is_stalemate`

`is_stalemate(color: int) -> bool`

- **Returns:** true if the colour is not in check and has no legal move.
- **Effects:** when not in check, runs the temporary-write generation; otherwise returns false immediately.
- **Caveats:** not tied to the turn. Probe: in `7k/5Q2/6K1/8/8/8/8/8 w` (white to move) `is_stalemate(1)` is true while `is_game_over()` is false.

#### `is_game_over`

`is_game_over() -> bool`

- **Returns:** true if the side to move is checkmated or stalemated, or the halfmove clock is 100 or more.
- **Effects:** one legal-move generation per call.
- **Caveats:** it cannot say why. The clock is a `uint8_t`, so it wraps at 256: if play continues past the draw, the result flips back to "ongoing" ([KI-017](../known-issues.md#ki-017)).

#### `get_game_result`

`get_game_result() -> int`

- **Returns:** 0 ongoing, 1 white wins, 2 black wins, 3 draw.
- **Precedence:** checkmate of either colour wins over a stalemate or the clock draw (probe: the fool's mate position with clock 100 returns 2). The exact test order is in [board-engine.md](../architecture/board-engine.md#game-end).
- **Effects:** one legal-move generation on a legal position.
- **Caveats:** 3 covers both stalemate and the clock draw. Proposed: use `is_stalemate(get_turn())` to tell them apart. The 50-move draw is automatic at clock 100 here, not claimable. See [KI-017](../known-issues.md#ki-017), [KI-018](../known-issues.md#ki-018).

## 8. Perft

#### `get_perft_analysis`

`get_perft_analysis(depth: int) -> Dictionary`

- **Parameters:** `depth`, at least 1. The type is `uint8_t`: `0` never returns because `depth - 1` wraps to 255 ([KI-021](../known-issues.md#ki-021)), and 256 narrows to 0 ([KI-023](../known-issues.md#ki-023)).
- **Returns:** a `Dictionary` mapping each legal root move of the side to move (`String`, long algebraic with promotion letter, castling as a king move: `"e2e4"`, `"a7a8q"`, `"e1g1"`) to the number of leaf nodes `depth - 1` plies below it (`int`). The sum of the values is the perft count for `depth`. Probes: start position `depth 1` gives 20 keys all with value 1; `depth 3` sums to 8902 (`e2e4` = 600); a promoting pawn contributes four keys, `a7a8q`, `a7a8r`, `a7a8b`, `a7a8n`; a checkmated position gives `{}`.
- **Effects:** temporary make/unmake on the fast pipeline. Squares, hash, castling rights, en passant and turn are restored. Clocks, history and `promotion_pending` are not touched. The order of the dictionary keys is not stable: two identical consecutive calls on the start position returned different key order, because the piece lists are permuted by make/unmake ([KI-067](../known-issues.md#ki-067)). The key set is the same.
- **Preconditions:** a king for each side that has pieces ([KI-015](../known-issues.md#ki-015)); position set through `setup_board`, not `set_piece_on_square` ([KI-022](../known-issues.md#ki-022)).
- **Caveats:** it blocks until finished, with no progress report or cancel; the Perft scene runs it on a worker thread, during which the Board must not be touched ([1.8](#18-mutation-and-threading)). It exercises only the fast pipeline, so it does not validate `attempt_move`, `get_legal_moves_for_piece` or game-end detection. Expected counts and a runnable recipe are in [testing-and-validation.md](../development/testing-and-validation.md). The Perft scene itself only prints counts and compares nothing ([KI-040](../known-issues.md#ki-040)).

## 9. Coordinate and notation helpers

All four are pure reads and ignore board state.

| Method | Signature | Behaviour |
|---|---|---|
| `pos_to_coords` | `pos_to_coords(pos: int) -> Vector2i` | `Vector2i(rank, file)`, so x is the rank: `0` gives `(0, 0)`, `12` gives `(1, 4)`, `63` gives `(7, 7)`. `pos >= 64` gives `(-1, -1)`. No scene uses it; scene grids are `(file, 7 - rank)`. |
| `coords_to_pos` | `coords_to_pos(rank: int, file: int) -> int` | `rank * 8 + file`; 255 if either argument is outside 0..7. Argument order is rank first. `(1, 4)` gives 12; `(8, 0)` and `(-1, 0)` give 255. |
| `square_to_algebraic` | `square_to_algebraic(pos: int) -> String` | `"a1"`..`"h8"`; `""` for `pos >= 64`. |
| `algebraic_to_square` | `algebraic_to_square(algebraic: String) -> int` | Reads only the first two characters: a lowercase file `a`..`h` then a rank `1`..`8`. 255 on anything else: `"E4"`, `"i1"`, `"a9"`, `"e"` and `""` all give 255. Trailing characters are ignored: `"e44"` and `"e4xx"` give 28. |

`pos_to_coords` and `square_to_algebraic` narrow `pos` to `uint8_t` like every other square argument; `coords_to_pos` does not narrow ([KI-023](../known-issues.md#ki-023)).

## 10. Usage examples

The blocks below concatenate into one script (`extends Node`, tabs for indentation). The concatenated script was run headless in Godot 4.7.2 against the prebuilt Linux debug extension, with a driver that called every helper and printed the results quoted in the comments. The AI move is the one the driver printed; the move an `Agent` picks can differ between runs because it depends on prior search history ([KI-067](../known-issues.md#ki-067)).

Setup and constants. The `Board` type needs the extension to be loaded when the script is parsed ([getting-started.md](../development/getting-started.md)).

```gdscript
extends Node

const START_FEN = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"

# The C++ #defines are not visible to GDScript: redeclare what you need.
const PIECE_PAWN = 1
const PIECE_KNIGHT = 2
const PIECE_BISHOP = 3
const PIECE_ROOK = 4
const PIECE_QUEEN = 5
const PIECE_KING = 6
const COLOR_WHITE = 8
const COLOR_BLACK = 16
const TYPE_MASK = 7
const COLOR_MASK = 24

var board: Board
var ai: Agent


func _ready():
	board = Board.new()
	add_child(board)  # Board._ready() resets to the start position ...
	board.setup_board(START_FEN)  # ... so set a position up after add_child.
	ai = Agent.new()  # default material evaluation: no network setup needed
	add_child(ai)
```

Squares and piece bytes:

```gdscript
func square_of(file: int, rank: int) -> int:
	return rank * 8 + file  # a1 = 0, h8 = 63


func square_to_grid(sq: int) -> Vector2i:
	return Vector2i(sq & 7, 7 - (sq >> 3))  # scene convention: (file, 7 - rank)


func describe(sq: int) -> String:
	var piece := board.get_piece_on_square(sq)
	if piece == 0:
		return board.square_to_algebraic(sq) + ": empty"
	var color := "white" if (piece & COLOR_MASK) == COLOR_WHITE else "black"
	return "%s: %s type %d" % [board.square_to_algebraic(sq), color, piece & TYPE_MASK]
	# describe(4) -> "e1: white type 6"; square_to_grid(12) -> (4, 6)
```

A human move, including promotion:

```gdscript
# Returns true when a move was made. `promotion` is "q", "r", "b" or "n".
func play_human_move(from_sq: int, to_sq: int, promotion := "q") -> bool:
	var result := board.attempt_move(from_sq, to_sq)
	if result == 2:
		# Board is unchanged and a promotion is pending. A real UI would ask
		# the player here and must block all other input until it answers.
		board.commit_promotion(promotion)
		return true
	return result == 1
	# "8/P6k/8/8/8/8/8/K7 w - - 0 1": play_human_move(48, 56, "n")
	#   -> true, FEN "N7/7k/8/8/8/8/8/K7 b - - 0 1", get_moves() ["a7a8n"]
	# From the start position, play_human_move(12, 36) (e2e5) -> false, board unchanged.
```

Applying an AI move, and undo. Call it as `play_ai_move(ai, 2)`, with `ai` from the setup block. The argument must be an `Agent`: a plain `NeuralNet` has no `set_board` or search methods, which is what breaks PvC ([KI-001](../known-issues.md#ki-001)). A new `Agent` starts with `use_neural_network` false, so the search uses the material evaluation and needs no `initialize_neural_network` call (probe: `get_use_neural_network()` returned false and the search ran). Search arguments and results are in [api-agent-and-nn.md](api-agent-and-nn.md).

```gdscript
# This blocks the main thread; the scenes run the search on a Thread instead.
func play_ai_move(agent: Agent, depth: int) -> Dictionary:
	agent.set_board(board)
	var best := agent.run_iterative_deepening(depth)
	if best.is_empty():
		return best  # no board, depth < 1, or no legal move
	board.make_move(best["from"], best["to"])  # always promotes to a queen
	return best
	# play_ai_move(ai, 2) from the start position
	#   -> {"from": 11, "to": 19, "score": 0, "depth": 2} and get_moves() == ["d2d3"].
	# On a checkmated side it returns {}.


func undo() -> void:
	board.revert_move()  # one ply; a no-op when the history is empty
	# Against the computer, call it twice to undo the player's last move as well
	# (the PvC scene reverts the AI reply and the player's move).
```

Game end and perft:

```gdscript
func game_end_text() -> String:
	match board.get_game_result():
		1:
			return "white wins"
		2:
			return "black wins"
		3:
			# 3 covers stalemate and the halfmove-clock draw; tell them apart yourself.
			if board.is_stalemate(board.get_turn()):
				return "draw (stalemate)"
			return "draw (halfmove clock)"
	return ""  # 0: ongoing
	# Fool's mate (f2f3 e7e5 g2g4 d8h4) -> "black wins"
	# "7k/5Q2/6K1/8/8/8/8/8 b - - 0 1" -> "draw (stalemate)"
	# "4k3/8/8/8/8/8/8/R3K3 w - - 100 80" -> "draw (halfmove clock)"


# depth must be >= 1. Start position: perft(1) = 20, perft(3) = 8902.
func perft(depth: int) -> int:
	var total := 0
	for nodes in board.get_perft_analysis(depth).values():
		total += nodes
	return total
```

## 11. Known issues by method

Reverse index only; the register entries own the details. Severity is copied from the register and the rows run from most to least severe. Scene-level entries cited above ([KI-001](../known-issues.md#ki-001), [KI-040](../known-issues.md#ki-040)) are not repeated.

| Issue | Severity | Methods | One-line context |
|---|---|---|---|
| [KI-007](../known-issues.md#ki-007) | major | `attempt_move`, `is_game_over`, `get_game_result` | Game end is reported but never enforced; the PvP scene only prints. |
| [KI-013](../known-issues.md#ki-013) | minor | `setup_board`, `get_legal_moves_for_piece`, `attempt_move`, `make_move` | Castling rights are trusted; no rook or king-square check. |
| [KI-014](../known-issues.md#ki-014) | minor | `setup_board` | No FEN validation; failure falls back to the start position silently. |
| [KI-015](../known-issues.md#ki-015) | minor | `get_perft_analysis` | A side with pieces but no king reaches undefined behaviour. |
| [KI-016](../known-issues.md#ki-016) | minor | `attempt_move`, `commit_promotion`, `revert_move`, `setup_board` | The pending-promotion flag is not cleared by undo or setup; no cancel. |
| [KI-017](../known-issues.md#ki-017) | minor | `is_game_over`, `get_game_result`, `setup_board` | Halfmove clock is a `uint8_t` and wraps. |
| [KI-018](../known-issues.md#ki-018) | minor | `is_game_over`, `get_game_result` | No repetition or insufficient-material detection. |
| [KI-019](../known-issues.md#ki-019) | minor | `get_legal_moves_for_piece`, `get_all_possible_moves`, `is_stalemate` | Not turn-aware; phantom en passant moves for the other side. |
| [KI-020](../known-issues.md#ki-020) | minor | `make_move` | Always promotes to a queen, so an under-promotion chosen by search is not played. |
| [KI-021](../known-issues.md#ki-021) | minor | `get_perft_analysis` | Depth 0 never returns. |
| [KI-022](../known-issues.md#ki-022) | minor | `set_piece_on_square` | Leaves piece lists and king cache out of sync. |
| [KI-023](../known-issues.md#ki-023) | minor | methods with `uint8_t` parameters (every method with a square, colour, piece or depth argument except `coords_to_pos`) | Narrowing wraps silently; wrong argument types still run the method. |
| [KI-024](../known-issues.md#ki-024) | minor | `is_check`, `is_checkmate`, `is_stalemate`, `get_all_possible_moves` | 0/1 versus 8/16 mix-ups are silent. |
| [KI-035](../known-issues.md#ki-035) | minor | `Board` lifetime (`Agent.set_board`) | An `Agent` holds a raw `Board*`; freeing the `Board` first leaves it dangling. |
| [KI-036](../known-issues.md#ki-036) | minor | all | Failures return sentinels; no error channel. |
| [KI-041](../known-issues.md#ki-041) | minor | `revert_move` (PvP undo key) | Holding the key rewinds many moves. |
| [KI-063](../known-issues.md#ki-063) | info | `get_legal_moves_for_piece`, `get_all_possible_moves`, `get_perft_analysis` | The two pipelines agree on every legal position tested; duplication is the standing risk. |
| [KI-064](../known-issues.md#ki-064) | info | `get_fen` | En passant square emitted after every double push. |
| [KI-065](../known-issues.md#ki-065) | info | `make_move` | No legality, turn or pending-promotion check. |
| [KI-066](../known-issues.md#ki-066) | info | `setup_board` | `_ready` discards a FEN set before `add_child`. |
| [KI-067](../known-issues.md#ki-067) | info | `get_perft_analysis` | Key order changes between calls. |
| [KI-071](../known-issues.md#ki-071), [KI-080](../known-issues.md#ki-080) | info | all | No locking; do not touch the Board while a worker runs. |
