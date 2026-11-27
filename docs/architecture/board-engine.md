# Board rules engine

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `board.h`, `board.cpp`, `zobrist.h`, `zobrist.cpp`, the Agent call sites and the godot-cpp argument-call helpers; a re-run of the audit's standalone C++ perft and random-walk harness (not committed, see [testing-and-validation.md](../development/testing-and-validation.md) section 6), including a copy of the walk driver that counts plies per walk, plus scratch C++ probes built against the unmodified sources; and runtime probes in Godot 4.7.2 (headless, scratch copy of the project with the prebuilt Linux debug extension). **Audience:** contributors and maintainers.

`Board` is the whole chess rules engine: position state, move generation, legality, make/unmake, FEN import and export, game-end detection and perft. It is one class derived from `Node2D` (registered in `register_types.cpp`). It draws nothing and emits no signals; GDScript scenes poll it, and `Agent` searches on the same object in place ([search-and-evaluation.md](search-and-evaluation.md)). Zobrist keys live in `zobrist.h` and `zobrist.cpp`. Signatures and argument details for every bound method are in [api-board.md](../reference/api-board.md).

Three facts shape the rest of this page:

1. Two separately written move pipelines (UI/Array and fast) run over the same state. A rule change must be made in both ([Changing a rule safely](#changing-a-rule-safely)).
2. Legality is "pseudo-legal move, then the mover's own king must not be attacked afterwards". There are no pin masks and no check-evasion generator.
3. The engine trusts its inputs. FEN parsing, castling rights, `set_piece_on_square`, `make_move` and the `uint8_t` binding arguments are barely validated ([Known defects](#known-defects-touching-this-subsystem)).

Find your task:

| If you want to | Go to |
|---|---|
| Change a movement, castling, en passant, promotion or game-end rule | [Changing a rule safely](#changing-a-rule-safely) |
| Debug a perft mismatch or a make/unmake bug | [Make and unmake](#make-and-unmake) (the `unmake_move_fast` contract), [Perft](#perft), and [testing-and-validation.md](../development/testing-and-validation.md) section 4.3 |
| Apply a move from a script or a computer player | [Human move protocol](#human-move-protocol) (`attempt_move` versus `make_move`) |
| Load a FEN or set up a position from a script | [Lifecycle](#lifecycle) (when `setup_board` is safe) and [FEN](#fen) |
| Ask whether a Board call mutates state (thread safety) | [Which calls mutate state temporarily](#which-calls-mutate-state-temporarily) |
| Decide which Board defect to fix first | [Known defects touching this subsystem](#known-defects-touching-this-subsystem) |

| File (`C.H.E.S.S/modules/`) | Contents |
|---|---|
| `board.h` | Piece and colour `#define`s, `FastMove`, `Move`, `MoveList`, the `Board` class |
| `board.cpp` | All logic: tables, hashing helpers, FEN, both pipelines, game end, perft, utilities, `_bind_methods` |
| `zobrist.h`, `zobrist.cpp` | `namespace Zobrist`: key tables, PRNG, `init()` |

New `.cpp` files must sit directly in `modules/` to be built ([build-system.md](../development/build-system.md)).

## Representation

### Mailbox and coordinates

`squares[64]` is a `uint8_t` mailbox. Index = `rank * 8 + file`; rank 0 is white's back rank and file 0 is the a-file, so a1 = 0, h1 = 7, a8 = 56, h8 = 63. One rank up is +8.

Direction order used by the tables and the slider loops (`DIR_OFFSETS` in `board.cpp`):

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Direction | N | S | E | W | NE | NW | SE | SW |
| Offset | +8 | -8 | +1 | -1 | +9 | +7 | -7 | -9 |

Indices 0-3 are rook rays and 4-7 are bishop rays; `squares_to_edge[sq][dir]` uses the same order. The `DIR_*` macros in `board.h` are not referenced by any code.

Bound coordinate helpers:

| Helper | Behaviour |
|---|---|
| `coords_to_pos(rank, file)` | `rank * 8 + file`, or 255 when either value is outside 0..7 |
| `pos_to_coords(pos)` | `Vector2i(rank, file)` (x is the rank, y the file), or `(-1, -1)` when `pos >= 64`. Scenes convert with `Vector2i(file, 7 - rank)` in their own `square_to_grid` ([ui-and-scenes.md](ui-and-scenes.md)) |
| `square_to_algebraic(pos)` | `"e4"`, or an empty string when `pos >= 64` |
| `algebraic_to_square(s)` | Reads only the first two characters; lowercase file `a`-`h` and rank `1`-`8` only; 255 when shorter than two characters or out of range (probe: `"E3"` is rejected, `"e3xyz"` is read as `e3`) |

### Piece byte

A square holds `type | colour`:

| Bits | Meaning |
|---|---|
| 0-2 (`PIECE_TYPE_MASK` = 7) | Type: 0 none, 1 pawn, 2 knight, 3 bishop, 4 rook, 5 queen, 6 king |
| 3 (value 8) | `COLOR_WHITE` |
| 4 (value 16) | `COLOR_BLACK` |

| Piece | Pawn | Knight | Bishop | Rook | Queen | King |
|---|---|---|---|---|---|---|
| White | 9 | 10 | 11 | 12 | 13 | 14 |
| Black | 17 | 18 | 19 | 20 | 21 | 22 |

The macros are unscoped `#define`s in `board.h`, shared with `agent.cpp`; GDScript redeclares the same numbers as scene constants.

| Macro | Value or expansion | Meaning |
|---|---|---|
| `PIECE_NONE`, `PIECE_PAWN`, `PIECE_KNIGHT`, `PIECE_BISHOP`, `PIECE_ROOK`, `PIECE_QUEEN`, `PIECE_KING` | 0, 1, 2, 3, 4, 5, 6 | Piece types |
| `COLOR_NONE`, `COLOR_WHITE`, `COLOR_BLACK` | 0, 8, 16 | Colour bits |
| `PIECE_TYPE_MASK`, `COLOR_MASK` | 7, 24 | Masks for the type bits and the colour bits |
| `GET_PIECE_TYPE(x)`, `GET_COLOR(x)` | `x & 7`, `x & 24` | Decode a piece byte |
| `MAKE_PIECE(type, color)` | `type \| color` | Build a piece byte |
| `IS_EMPTY(x)` | `(x & 7) == 0` | True when the type bits are 0 |
| `IS_WHITE(x)`, `IS_BLACK(x)` | `(x & 24) == 8`, `(x & 24) == 16` | True only for exactly that colour |
| `DIR_N` ... `DIR_SW` | +8, -8, +1, -1, +9, +7, -7, -9 | Direction offsets; referenced by no code (`DIR_OFFSETS` in `board.cpp` is used instead) |

Two consequences. `IS_EMPTY` looks only at the type bits, so a byte such as 8 or 16 counts as empty without being 0. `IS_BLACK` is not the complement of `IS_WHITE`: both are false for a byte with no colour bits (and for one with both set), and wherever the code does `if (IS_WHITE(...)) ... else ...` (notably the piece lists) such a byte falls into the black branch.

Board methods take colour as 0 = white, 1 = black (`get_turn`, `is_check`, `is_checkmate`, `is_stalemate`, `get_all_possible_moves`, `get_king_pos`). Piece bytes use 8/16. Mixing the two is silent and gives wrong answers ([KI-024](../known-issues.md#ki-024)).

### Precomputed tables

Built once, by the first `Board` constructor, and then read-only:

| Table | Contents |
|---|---|
| `knight_attack_squares[64][8]`, `knight_attack_count[64]` | On-board knight targets per square |
| `king_attack_squares[64][8]`, `king_attack_count[64]` | On-board king targets per square |
| `squares_to_edge[64][8]` | Steps available in each of the 8 directions |

All three are indexed by a square 0-63. Passing 255 (a missing king, see [KI-015](../known-issues.md#ki-015)) reads outside them.

### Move records

`FastMove` (6 bytes: `from`, `to`, `flags`, `captured`, `int16_t score`) is used by the fast pipeline. `score` is written by Agent move ordering, not by Board.

| `flags` | Meaning |
|---|---|
| bit 0 (1) | Capture. Not set for en passant |
| bit 1 (2) | En passant. `captured` holds the captured pawn |
| bit 2 (4) | Castling (king moves two files) |
| bits 3-5 (`(flags >> 3) & 7`) | Promotion piece type, 0 = none. Queen 40, rook 32, bishop 24, knight 16; add 1 when the promotion captures |

Because en passant does not set bit 0, `flags & 1` is false for an en passant capture. Proposed: test for "captures something" with `flags & 3`, not `flags & 1`.

Readers of `flags` outside `board.cpp`: `Agent::score_move` decodes the capture bit, the en passant bit, the castling bit (a +50 ordering bonus for quiet castling moves) and the promotion bits, and the cutoff handling in both branches of `minimax_internal` tests capture, en passant and promotion to decide whether to record a killer and history entry ([search-and-evaluation.md](search-and-evaluation.md)). Adding a flag or changing what one means therefore changes search ordering, which perft cannot see.

`Move` is the UI-path history record: `from`, `to`, `captured_piece` (piece byte; the captured pawn for en passant), `promotion_piece` (full piece byte including colour, 0 if none), `is_castling`, `is_en_passant`, `en_passant_target_before`, `halfmove_clock_before`, `castling_rights_before[4]`, `hash_before`.

`MoveList` holds 256 `FastMove` entries plus a count, lives on the stack, and `add` does no bounds check. A probe position with 218 legal moves generated exactly 218 pseudo-legal moves. Whether any input can exceed 256 is Unknown ([Unknown](#unknown) lists what was tried).

## State

| Member | Type | Meaning |
|---|---|---|
| `squares[64]` | `uint8_t` | Mailbox, see above |
| `white_king_pos`, `black_king_pos` | `uint8_t` | King square cache; 255 when that side has no king |
| `white_piece_list[16]`, `black_piece_list[16]`, `white_piece_count`, `black_piece_count` | `uint8_t` | Squares of each side's pieces (squares only, not types) |
| `turn` | `uint8_t` | 0 white to move, 1 black |
| `castling_rights[4]` | `bool` | Index 0 = white king-side, 1 = white queen-side, 2 = black king-side, 3 = black queen-side |
| `en_passant_target` | `uint8_t` | Square index, or 255 for none |
| `halfmove_clock` | `uint8_t` | Plies since the last pawn move or capture. Wraps at 256 ([KI-017](../known-issues.md#ki-017)) |
| `fullmove_number` | `uint16_t` | Incremented after each black move |
| `move_history`, `move_history_notation` | `vector<Move>`, `vector<String>` | UI-path history; notation is coordinate style (`e2e4`, `a7a8n`) |
| `promotion_pending`, `promotion_pending_from`, `promotion_pending_to` | `bool`, `uint8_t` x2 | Human promotion handshake |
| `current_hash` | `uint64_t` | Zobrist hash of the position |

Invariants the code relies on:

| # | Invariant | Established by | Broken by |
|---|---|---|---|
| 1 | Each piece list holds exactly the squares occupied by that side's pieces, at most 16 per side, in no defined order | `rebuild_piece_lists` after FEN and start setup; add/remove calls in every make and unmake | `set_piece_on_square` ([KI-022](../known-issues.md#ki-022)); FENs with more than 16 pieces for a side ([KI-014](../known-issues.md#ki-014)); castling without a rook ([KI-013](../known-issues.md#ki-013)); a stale `commit_promotion` ([KI-016](../known-issues.md#ki-016)) |
| 2 | King cache equals that side's king square, or 255 when absent | `update_king_cache` in `parse_fen`; explicit 4/60 in `initialize_starting_position`; updated by every make and unmake that moves a king | King-less or multi-king FENs (the highest-numbered king wins); `set_piece_on_square` removing a king; constructor state ([KI-066](../known-issues.md#ki-066)) |
| 3 | `current_hash == calculate_hash()` | `calculate_hash` after FEN and start setup; incremental XORs in make; restore from snapshot in unmake | Not true between construction and `_ready`/`setup_board` ([KI-066](../known-issues.md#ki-066)). Held across 117,068 plies of random play in the audit ([KI-063](../known-issues.md#ki-063)) |
| 4 | `move_history` and `move_history_notation` have equal length; each `Move` can be reverted | `attempt_move`, `commit_promotion`, `make_move` push both; `revert_move` pops both | Nothing found |
| 5 | `promotion_pending` is true only between `attempt_move` returning 2 and `commit_promotion`; the board is unchanged while it is true | The promotion handshake | `revert_move` does not clear it, and neither does `setup_board` with a valid FEN; `setup_board` with an invalid FEN does, because it falls back to `initialize_starting_position()` ([KI-016](../known-issues.md#ki-016)) |
| 6 | `turn` is 0 or 1 and flips exactly once per make and once per unmake | Both make/unmake pairs | Nothing found |
| 7 | A castling right implies the king on e1/e8 and a rook on the matching corner | Normal play: king and rook moves, and captures on a corner, clear rights | Any FEN with inconsistent rights ([KI-013](../known-issues.md#ki-013)) |
| 8 | `en_passant_target` is 255 or the square behind a pawn that just moved two ranks | Both make functions | A FEN with any ep square ([KI-014](../known-issues.md#ki-014)) |

The halfmove and fullmove counters and `move_history` are maintained only by the UI/Array pipeline. The fast pipeline never touches them, so they carry no snapshot obligation there.

`friend class NeuralNet` is declared in `board.h`, but neither `neural_network.h` nor `neural_network.cpp` refers to `Board`. `Agent` reads the board through public accessors, for example `get_squares`, the piece list getters, `get_castling_rights`, `get_en_passant_target`, `get_king_pos`, `get_hash` and `get_turn`.

## Lifecycle

| Step | What happens |
|---|---|
| Constructor | Calls `Zobrist::init()` and `init_attack_tables()` (both idempotent), then `clear_board()`, then sets: turn 0, ep 255, clocks 0 and 1, all four castling rights true, king cache 4 and 60, hash 0. The squares and piece lists are empty. This is not a valid position: the king cache points at empty squares and the hash differs from `calculate_hash()` ([KI-066](../known-issues.md#ki-066)). Probe: `get_fen()` on a Board whose `_ready` has not run returns `8/8/8/8/8/8/8/8 w KQkq - 0 1` |
| `_ready()` | `initialize_starting_position()`: places the start position, resets rights, ep, clocks and `promotion_pending`, clears history, rebuilds lists, recomputes the hash |
| `setup_board(fen)` | `parse_fen`; if that returns false, `initialize_starting_position()` instead. Returns nothing, so the caller cannot tell the fallback happened |
| `clear_board()` | Zeroes `squares`, clears both history vectors, sets the king cache to 255, zeroes both piece counts and the hash. Does not touch `turn`, castling, ep, clocks or `promotion_pending` |

Rule: `setup_board(fen)` must run after `_ready` has run on that Board, or the Board must never be added to the tree. `_ready` runs when the Board enters a tree that is already running, so there are two safe patterns and one to avoid:

| Pattern | Code shape | Probe result (Godot 4.7.2, headless) |
|---|---|---|
| Detached Board (safe) | `Board.new()`, then `setup_board(fen)`; never `add_child` | `_ready` never runs; `get_fen()` returned the FEN that was set |
| In-tree Board (safe) | `add_child(board)` under a parent that is already in the tree (a scene's own `_ready`, or any later callback), then `setup_board(fen)` in the same function | `_ready` ran inside `add_child` (`get_fen()` was already the start position); the FEN set afterwards survived one frame later |
| `add_child` from a `SceneTree` script's `_init` (avoid) | `root.add_child(board)` then `setup_board(fen)` inside `_init` | The root is not yet inside the tree during `_init` (`is_inside_tree()` was false), `_ready` fired on the first frame and replaced the FEN with the start position |

In source order, all five scripts that create a Board (`board_0.gd`, `player_vs_player.gd` (orphaned), `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd`) use the in-tree pattern: each calls `add_child(board)` from its own `_ready`, then `setup_board(start_fen)` ([KI-066](../known-issues.md#ki-066)). Runtime behaviour differs in PvC: its `_ready` errors at `neural_net.set_board(board)`, which sits between `add_child` and `setup_board`, so `setup_board` never runs there and the Board keeps the start position from `Board._ready` regardless of `start_fen` ([KI-001](../known-issues.md#ki-001)). Proposed: a throwaway headless perft or rules check written as a `SceneTree` script should use the detached pattern.

## FEN

### Parsing

`parse_fen` splits on a single space (`String::split` keeps empty fields, so a double space shifts every later field; probe: `<placement>  b - - 0 1` with two spaces before `b` read as white to move, no rights and fullmove 0). It begins with `clear_board()`.

| Field | What is read | What is not checked |
|---|---|---|
| Placement | Starts at a8 (square 56). `/` subtracts 16 from the running square, digits `1`-`8` skip, letters `pnbrqkPNBRQK` place a piece. Any other character, including `0` and `9`, makes the whole parse fail | That each rank sums to 8 (a longer or shorter rank misaligns the following ranks; out-of-range squares are silently dropped), exactly one king per side, no pawns on rank 1 or 8, at most 16 pieces per side |
| Turn | Only the string `b` selects black; any other string (including `B`, `-`) selects white. If the field is absent, `turn` keeps its previous value | Validity of the string |
| Castling | All four rights are cleared, then letters `K`, `Q`, `k`, `q` set them; other characters are ignored; `-` or a missing field leaves all four false | That the king and rook stand on their home squares ([KI-013](../known-issues.md#ki-013)) |
| En passant | `-` means none; otherwise `algebraic_to_square` of the field (first two characters only; 255, meaning none, when unreadable) | Rank, pawn presence, whose turn it is |
| Halfmove, fullmove | `to_int()` narrowed into `uint8_t` and `uint16_t` (300 becomes 44, -5 becomes 251, 70000 becomes 4464; a fullmove of 0 is accepted). Missing fields default to 0 and 1 | Range |

After the fields: `update_king_cache()` (when several kings exist the highest square wins), `rebuild_piece_lists()` (silently drops a side's pieces beyond 16), `current_hash = calculate_hash()`. `parse_fen` does not touch `promotion_pending`.

The only failure is an unknown placement character. In that case `clear_board()` has already run, and `setup_board` loads the start position instead; probe: `"garbage"` and a rank containing `9` both left the start position. An empty string is not a failure: it yields an empty board that keeps the previous turn. Details and examples: [KI-014](../known-issues.md#ki-014), [KI-017](../known-issues.md#ki-017), [KI-015](../known-issues.md#ki-015) (king-less boards reach undefined behaviour in the fast pipeline).

### Emission

`get_fen()` (`generate_fen`) always writes all six fields: placement rank 8 to rank 1, `w`/`b`, rights in `KQkq` order or `-`, the ep square or `-`, halfmove, fullmove. The ep square is printed after every two-square pawn move whether or not an enemy pawn can capture ([KI-064](../known-issues.md#ki-064)); the hash includes it for the same reason. Canonical six-field FENs round-trip unchanged (probes: the start position and Kiwipete). A placement-only input comes back expanded to six fields.

## The two move pipelines

Both pipelines read and write the same members. What they share:

- The attack tables (`knight_attack_*`, `king_attack_*`, `squares_to_edge`) and `DIR_OFFSETS`, read by the `add_*` and the `generate_*` functions alike.
- `is_square_attacked_fast`, which reads `squares[]` and the tables, never the piece lists, and `is_king_in_check` on top of it. The UI path calls `is_king_in_check`; the fast loops call `is_square_attacked_fast` directly on the cached king square. Agent's terminal test calls `is_king_in_check`.
- The piece-list helpers (`add_piece_to_list`, `remove_piece_from_list`) and the hash helpers (`hash_piece`, `hash_castling`, `hash_en_passant`, `hash_side`), called from both make functions.
- The Board members listed under [State](#state).

Move generation, make/unmake and the make / test own king / unmake legality sequence are written separately in each pipeline.

### UI/Array pipeline

Built on Godot `Array`s of target squares; used by scenes for highlights, human moves, undo, applying computer-player moves and game-end queries.

```text
attempt_move(start, end)                         [bound; permanent when it returns 1]
  |-- early return 0: promotion_pending, square >= 64, empty square, wrong colour for turn
  |-- get_legal_moves_for_piece(start)           [bound]
  |     |-- get_pseudo_legal_moves_for_piece
  |     |     |-- add_pawn_moves / add_knight_moves / add_bishop_moves
  |     |     |   add_rook_moves / add_queen_moves / add_king_moves
  |     |     `-- add_castling_moves
  |     |           `-- can_castle_kingside / can_castle_queenside -> is_square_attacked_fast
  |     `-- would_be_in_check_after_move(from, to, colour)   once per pseudo-legal target
  |           `-- is_king_in_check -> is_square_attacked_fast
  |-- pawn reaches rank 0 or 7?  yes: promotion_pending = true, return 2 (board unchanged)
  `-- make_move_internal(from, to, record) -> push Move and notation -> return 1

commit_promotion(type)  -> make_move_internal -> replace pawn at `to`, fix hash -> push
make_move(start, end)   -> make_move_internal -> queen replacement if pawn on last rank -> push
revert_move()           -> pop Move and notation -> revert_move_internal
get_all_possible_moves(colour) -> get_legal_moves_for_piece for each occupied square of colour
is_checkmate(c) / is_stalemate(c) -> is_king_in_check(c), then get_all_possible_moves(c)
is_game_over() / get_game_result() -> is_checkmate / is_stalemate / halfmove_clock >= 100
```

`get_legal_moves_for_piece` and `get_all_possible_moves` are not turn-aware ([KI-019](../known-issues.md#ki-019)). The UI path returns one target per promotion square (no piece choice) and never carries a move flag: `make_move_internal` infers castling from a king moving two files and en passant from a pawn landing on `en_passant_target`.

### Fast pipeline

Built on `FastMove`/`MoveList` with no heap allocation; used by perft and by Agent search.

```text
callers (each runs the shared block below)
  get_perft_analysis(d)   [bound; root loop, calls count_all_moves(d - 1) per legal move]
  count_all_moves(d)      [not bound; recursive]
  has_legal_moves()       [not bound; const via const_cast; stops at the first legal move]
  Agent                   [minimax_internal (max and min branches), get_best_move and
                           run_iterative_deepening (root loops); minimax_internal's terminal
                           test is is_king_in_check + has_legal_moves]

shared block
  1. generate_all_pseudo_legal(moves)
       |-- iterates the side-to-move's piece list
       |-- generate_pawn_moves / generate_knight_moves / generate_bishop_moves
       |   generate_rook_moves / generate_queen_moves / generate_king_moves
       `-- generate_castling_moves (king only) -> is_square_attacked_fast
  2. snapshot ep, castling rights and hash
  3. for each FastMove m in moves:
       make_move_fast(m)
       own king attacked?   is_square_attacked_fast(cached king square, enemy colour)
         no  -> legal: count and recurse / return true / search the child
         yes -> illegal: skip
       unmake_move_fast(m, ep_before, castling_before, hash_before)
```

### Which methods use which pipeline

| Method | Bound | Pipeline | State effect |
|---|---|---|---|
| `get_turn`, `get_piece_on_square`, `get_fen`, `get_moves` | yes | none | Read only |
| `is_check` | yes | shared (`is_king_in_check`) | Read only |
| `pos_to_coords`, `coords_to_pos`, `square_to_algebraic`, `algebraic_to_square` | yes | utility | Read only |
| `setup_board` | yes | none | Permanent: full reset |
| `set_piece_on_square` | yes | none | Permanent: `squares`, hash, king cache only (no piece lists) |
| `attempt_move` | yes | UI | Temporary during the legality query, then permanent: result 1 makes the move; result 2 sets only the promotion-handshake members (`promotion_pending`, `promotion_pending_from`, `promotion_pending_to`) and leaves `squares[]` and the history unchanged |
| `commit_promotion`, `make_move` | yes | UI make | Permanent |
| `revert_move` | yes | UI unmake | Permanent |
| `get_legal_moves_for_piece`, `get_all_possible_moves` | yes | UI | Temporary |
| `is_checkmate` | yes | UI | Temporary only when the side is in check |
| `is_stalemate` | yes | UI | Temporary only when the side is not in check |
| `is_game_over`, `get_game_result` | yes | UI | Through the two rows above |
| `get_perft_analysis` | yes | Fast | Temporary (all fast-path state) |
| `count_all_moves`, `has_legal_moves` | no | Fast | Temporary (all fast-path state) |
| `generate_*`, `generate_all_pseudo_legal` | no | Fast | Read only |
| `make_move_fast` | no | Fast | Permanent until `unmake_move_fast` |
| `is_square_attacked_fast`, `is_king_in_check` | no | shared | Read only |
| `get_hash`, `get_squares`, `get_*_piece_list/count`, `get_king_pos`, `get_castling_rights`, `get_en_passant_target` | no | Agent accessors | Read only |

Consumers in practice: scenes use the UI path, including `make_move` for computer-player moves; only the Perft scene calls `get_perft_analysis`; no scene calls `set_piece_on_square`, `get_all_possible_moves`, `is_check`, `is_checkmate`, `is_stalemate` or the coordinate helpers other than `square_to_algebraic` (grep of `C.H.E.S.S/scenes`). `Agent` chooses moves with the fast pipeline and the scene applies them with the UI pipeline's `make_move`, so a pipeline divergence would appear as a mismatch between what search evaluated and what was played. The PvC scene soft-locks after the first human move, before any computer move is applied ([KI-001](../known-issues.md#ki-001)), so only CvC exercises that handoff today.

### Legality and attack detection

`is_square_attacked_fast(pos, attacking_color)` takes 0/1 and tests, in order: knights (table), king (table), pawns (the attacker's pawns sit at `pos - 8 +/- 1` for white and `pos + 8 +/- 1` for black, with a file guard), then eight slider rays using `squares_to_edge`, where a queen matches every ray, a rook rays 0-3 and a bishop rays 4-7. `is_king_in_check(color)` returns false when the cached king square is 255.

Castling generation, in both pipelines: the right flag must be set; the squares between king and rook must be empty (for queen-side that includes the b-file square); the king's square and the two squares it crosses or lands on must not be attacked (the b-file square need not be safe). The fast generator also requires the king to stand on e1/e8; the UI path hard-codes e1/e8 for the empty-square and attack tests without checking where the king is. Neither checks that a rook is present ([KI-013](../known-issues.md#ki-013)).

Promotion: the fast generator emits four `FastMove`s (Q, R, B, N) for each pawn push or capture onto the last rank. The UI path lists one target and asks for the piece through the promotion handshake.

## Make and unmake

### UI/Array pair: `make_move_internal` / `revert_move_internal`

`make_move_internal(from, to, record)` fills the `Move` record before changing anything, and callers push the record onto `move_history`. Order of effects:

1. Save `captured_piece`, `en_passant_target_before`, `halfmove_clock_before`, `castling_rights_before`, `hash_before`; XOR out the old ep file key.
2. En passant (pawn landing on `en_passant_target`): record the captured pawn, remove it from the list, XOR it out, clear its square.
3. Ordinary capture: remove the captured piece from its list and XOR it out.
4. King moving two files: move the rook, with list and hash updates, and mark `is_castling`.
5. XOR the mover out of `from` and into `to`, move it, update its list entry, update the king cache.
6. Set `en_passant_target` after a two-rank pawn move (and XOR its key in), else 255.
7. Clear castling rights (king move clears both of that side; a move from or to a1, h1, a8 or h8 clears that corner's right), XORing each cleared right.
8. Clock: reset to 0 on a pawn move or capture, otherwise increment; increment `fullmove_number` after a black move.
9. XOR the side key and flip `turn`.

Promotion is applied after the call by `commit_promotion` and `make_move`: they XOR the pawn out of `to`, overwrite the square with the new piece, XOR it in, and set `record.promotion_piece` to the new piece byte. The piece lists need no change because they hold squares only.

`revert_move_internal(move)` restores `squares` (including the pawn for a promotion, the captured pawn for en passant and the rook for castling), the piece lists, the king cache, castling rights, ep, `halfmove_clock` and `current_hash` from the record, flips `turn`, and decrements `fullmove_number` when the mover was black. The fullmove number, turn and king cache are not stored in the record; they are derived (mover colour, flip, king on `to`). `revert_move()` calls it after popping the history; it is a no-op on empty history (probe) and does not touch `promotion_pending`.

Probe: six plies followed by six `revert_move()` calls restored the start FEN and an empty `get_moves()`.

### Fast pair: `make_move_fast` / `unmake_move_fast`

`make_move_fast(m)` does the same state changes as the UI pair but is driven by the flags in `m` (flag 2 removes the pawn behind `to`; flag 4 relocates the rook, king-side when `to - from` is +2; the promotion bits place the promoted piece) and skips the clocks, history and `Move` record. Because it keeps no record, the caller must snapshot what it cannot recompute, before the call:

```cpp
uint8_t ep_before = board->get_en_passant_target();
bool castling_before[4];
const bool *cr = board->get_castling_rights();
for (int i = 0; i < 4; i++) castling_before[i] = cr[i];   // copy, not the live pointer
uint64_t hash_before = board->get_hash();

board->make_move_fast(m);
/* test own king, recurse */
board->unmake_move_fast(m, ep_before, castling_before, hash_before);
```

Contract for `unmake_move_fast`:

| Requirement | Why |
|---|---|
| Pass the same `m` that was made, with `flags` and `captured` unchanged | It rebuilds captured pieces, promotions, ep and rook moves from them |
| Unmake in reverse (LIFO) order, with nothing else changing the board in between | It reads the moving piece from `squares[m.to]` |
| Take the three snapshots before `make_move_fast`, and copy `castling_rights` into a local array | Unmake copies `castling_before` back into `castling_rights`; the pointer from `get_castling_rights()` aliases the live array that make just modified |
| Unmake even when the move turned out illegal | The legality test happens after the make |

What each unmake restores:

| State | Restored by |
|---|---|
| `squares`, king cache, `turn` | `unmake_move_fast` itself (piece and colour read from `squares[m.to]`; `turn` flipped) |
| Piece lists | `unmake_move_fast`, as a set; the order changes ([KI-067](../known-issues.md#ki-067)) |
| `castling_rights`, `en_passant_target`, `current_hash` | The caller's snapshot arguments |
| `halfmove_clock`, `fullmove_number`, `move_history`, `promotion_pending` | Never changed by the fast pair |

Verified: in the audit harness's random walks (re-run on 2026-11-27; the harness is not committed, see [testing-and-validation.md](../development/testing-and-validation.md) section 6), unmaking every fast-path move restored squares, piece lists as sets, king cache, castling, ep, hash and turn exactly, and the invariant check passed after every make ([KI-063](../known-issues.md#ki-063)).

### Piece-list discipline

`remove_piece_from_list(square, piece)` selects the list from the colour bits of the `piece` argument and swap-removes by moving the last element into the gap; `add_piece_to_list` appends and silently drops the 17th entry; a remove that finds no match does nothing. Consequences:

- Any code that persistently writes `squares[]` must update the lists, and must remove before overwriting, because the list is chosen from the piece being removed. Passing 0 selects the black list.
- The list order is history-dependent: after a make/unmake pair the same squares appear in a different order. Move-generation order, and so tie-breaking among equal scores in search, follows it ([KI-067](../known-issues.md#ki-067)).
- The UI legality query (`would_be_in_check_after_move`) does not touch the lists at all.

## Zobrist hashing

`zobrist.cpp` fills the key tables once, in a fixed order, from a PRNG seeded with `0x98765432FEDCBA01` (xorshift64 steps followed by a multiply by `0x2545F4914F6CDD1D`). The keys therefore do not change between runs. `Zobrist::init()` is called from every `Board` constructor and guarded by a plain `initialized` flag.

| Table | Size | Index |
|---|---|---|
| `piece_keys` | 12 x 64 | piece index 0-5 white P, N, B, R, Q, K; 6-11 black; then square |
| `castling_keys` | 4 | same order as `castling_rights` |
| `en_passant_keys` | 8 | file of the ep square |
| `side_key` | 1 | XORed in when black is to move |

`Board::get_zobrist_piece_index` computes `(type - 1) + (white ? 0 : 6)`. `Zobrist::get_piece_index` in `zobrist.h` is the same formula and has no callers.

`calculate_hash` XORs: every piece key for its square, the key of each true castling right, the ep file key when `en_passant_target < 64` (regardless of whether a capture is possible, [KI-064](../known-issues.md#ki-064)), and `side_key` when `turn == 1`. Not hashed: the clocks, move history and `promotion_pending`, so the hash carries no repetition information (`Move.hash_before` is stored but only used to restore the hash; [KI-018](../known-issues.md#ki-018)).

Incremental update points:

| Site | Operations |
|---|---|
| `initialize_starting_position`, `parse_fen` | Full `calculate_hash()` |
| `make_move_fast`, `make_move_internal` | Old ep key out; captured piece out; castling rook out and in; mover out at `from`; mover (or promoted piece) in at `to`; new ep key in; each cleared castling right out; `side_key` |
| `commit_promotion`, `make_move` (queen) | Pawn at `to` out, promoted piece in |
| `set_piece_on_square` | Old piece out, new piece in |
| `unmake_move_fast`, `revert_move_internal` | No XOR: the hash is set from the snapshot (`hash_before`) |

Only Agent uses the hash value, through `get_hash()` (transposition-table keys), and `get_hash()` is not bound to GDScript. Board's own fast loops (`count_all_moves`, `get_perft_analysis`, `has_legal_moves`) read `current_hash` only to take the snapshot they later pass to `unmake_move_fast`; no perft decision depends on its value, so a hash bug in either make function is invisible to perft node counts. Verifying the hash needs a harness or a temporary binding (see [Changing a rule safely](#changing-a-rule-safely), step 6). `hash_piece` ignores empty pieces and squares >= 64 but indexes `piece_keys` by `(type - 1) + 6 * black`, so an unvalidated byte from `set_piece_on_square` can read past the table ([KI-022](../known-issues.md#ki-022)).

## Game end

| Method | Rule |
|---|---|
| `is_checkmate(color)` | `is_king_in_check(color)` and no legal move for `color` |
| `is_stalemate(color)` | not in check and no legal move for `color` |
| `is_game_over()` | `is_checkmate(turn)`, or `is_stalemate(turn)`, or `halfmove_clock >= 100` |
| `get_game_result()` | Tested in this order: `is_checkmate(0)` gives 2, `is_checkmate(1)` gives 1, `is_stalemate(turn)` gives 3, `halfmove_clock >= 100` gives 3, otherwise 0 |

`get_game_result()` codes: 0 ongoing, 1 white wins, 2 black wins, 3 draw. Stalemate and the 50-move draw both return 3. Checkmate takes precedence over the clock at exactly 100. Probes: the fool's-mate position returned 2 with `is_game_over()` true; a stalemate position returned 3; a FEN halfmove clock of 100 returned 3 and 99 returned 0.

Limits:

- The 50-move rule is an automatic draw at 100 plies, not a claim, and the `uint8_t` clock wraps at 256, so a game that keeps being played flips back to ongoing ([KI-017](../known-issues.md#ki-017)).
- There is no repetition or insufficient-material detection, and the fast pipeline cannot see any draw rule ([KI-018](../known-issues.md#ki-018)). Agent's own terminal test is `is_king_in_check` plus `has_legal_moves` at every node ([KI-068](../known-issues.md#ki-068)).
- `is_checkmate`, `is_stalemate` and `get_all_possible_moves` take a colour and ignore whose turn it is ([KI-019](../known-issues.md#ki-019)); the colour is 0/1 ([KI-024](../known-issues.md#ki-024)).
- The engine never locks play. `attempt_move` has no game-over guard, and the live PvP scene only prints the result ([KI-007](../known-issues.md#ki-007)).

## Human move protocol

```text
IDLE    --attempt_move, rejected------------------------------------> IDLE      returns 0
IDLE    --attempt_move, legal, not a promotion-----------------------> IDLE      returns 1, Move pushed
IDLE    --attempt_move, legal pawn move onto rank 1 or 8-------------> PENDING   returns 2, board unchanged
PENDING --attempt_move, any move-----------------------------------> PENDING   returns 0
PENDING --commit_promotion(s)--------------------------------------> IDLE      move made with the piece from s[0]
PENDING --revert_move----------------------------------------------> PENDING   flag not cleared (KI-016)
PENDING --setup_board, valid FEN-----------------------------------> PENDING   flag not cleared (KI-016)
PENDING --setup_board, invalid FEN---------------------------------> IDLE      start position loaded; initialize_starting_position() clears the flag
```

| Call | Result |
|---|---|
| `attempt_move(start, end)` | 0 rejected (promotion pending, a square >= 64, empty source, piece not of the side to move, or target not in the legal set); 1 move made; 2 promotion pending and nothing changed. Rejection reasons are not distinguished, and no error is printed ([KI-036](../known-issues.md#ki-036)) |
| `commit_promotion(type_str)` | Does nothing unless a promotion is pending. Reads only the first character: `q`, `r`, `b`, `n` in either case; anything else, including an empty string, promotes to a queen |
| `revert_move()` | Undoes the last recorded move; does not clear `promotion_pending` and there is no cancel call ([KI-016](../known-issues.md#ki-016)) |
| `make_move(start, end)` | Applies the move without legality, turn or `promotion_pending` checks and always promotes to a queen; this is how the computer player's moves are applied ([KI-065](../known-issues.md#ki-065), [KI-020](../known-issues.md#ki-020)) |

Probes (Godot 4.7.2): `a7a8` on `4k3/P7/...` returned 2 with the FEN unchanged and a king move then returned 0; `commit_promotion("n")` produced a knight and the history entry `a7a8n`; `revert_move()` restored the pawn; `make_move(a7, a8)` produced a queen and `a7a8q`; `e2e4` returned 1 and set the FEN ep field to `e3`.

Square and colour arguments are `uint8_t` at the binding, so out-of-range integers wrap modulo 256 before the `>= 64` guards run ([KI-023](../known-issues.md#ki-023)).

## Which calls mutate state temporarily

Only the calls below write shared members and then undo the write. Every method marked "Read only" in the method table is a pure read.

| Callee | Reached from | Writes temporarily | Undone by |
|---|---|---|---|
| `would_be_in_check_after_move` | `get_legal_moves_for_piece`, therefore `get_all_possible_moves`, `attempt_move` (after its early rejections), `is_checkmate` (only when in check), `is_stalemate` (only when not in check), `is_game_over`, `get_game_result` | `squares[from]`, `squares[to]`, the ep-captured square, and the mover's king cache entry. Not the piece lists, hash, turn or counters | Explicit restore at the end of the function |
| `has_legal_moves` (`const`, writes through `const_cast`) | Agent terminal test | Everything the fast pair writes: `squares`, piece lists, king cache, castling, ep, hash, `turn` | `unmake_move_fast` plus the local snapshot |
| `count_all_moves`, `get_perft_analysis` | Perft (`get_perft_analysis` is the bound entry point) | Same as above, recursively | Same |
| `make_move_fast` and the Agent search loops | Search | Same | Same |

Permanent writers: `setup_board`, `_ready`, `attempt_move` (result 1 makes the move; result 2 sets the promotion-handshake members only), `commit_promotion`, `make_move`, `revert_move`, `set_piece_on_square`.

A temporary write is still a data race if another thread reads the Board. The operating rule stays: while a worker thread runs search or perft, the main thread must not call any Board method, including the getters ([KI-080](../known-issues.md#ki-080), [KI-071](../known-issues.md#ki-071), [ui-and-scenes.md](ui-and-scenes.md)). Board has no locking.

## Perft

`count_all_moves(depth)` returns 1 at depth 0. Otherwise it generates pseudo-legal moves for the side to move, snapshots ep, castling and hash, and for each move does `make_move_fast`, tests the mover's own king, recurses with `depth - 1` when legal, and calls `unmake_move_fast`. It counts leaf nodes one by one: no bulk counting, no hash table, no move ordering.

`get_perft_analysis(depth)` is the bound entry point. It runs the same loop at the root and returns a `Dictionary` mapping each legal root move to the node count of its subtree at `depth - 1` (the "divide"). Keys are coordinate strings: `from` and `to` squares plus a lowercase promotion letter when promoting (`e2e4`, `b7b8q`); castling appears as the king move and en passant as a plain from/to. The perft total is the sum of the values. `count_all_moves` is not bound.

Both take a `uint8_t` depth. `get_perft_analysis(0)` calls `count_all_moves(255)` and does not return in practice ([KI-021](../known-issues.md#ki-021)); use depth 1 or more.

### Verified reference totals

The counts below are what this engine produced; the harness reproduced all of them on 2026-11-27 (see "Re-run" below). [KI-063](../known-issues.md#ki-063) records that the totals match published reference values. That comparison was not re-checked here (no network access was allowed) and nothing in the repository holds those values, so it is Unknown from the repository alone. Inferred: the labels "Kiwipete (2)" and "3" to "6" in the table follow the conventional perft-suite numbering; nothing in the repository defines them.

| Position | FEN | d1 | d2 | d3 | d4 | d5 |
|---|---|---|---|---|---|---|
| Start | `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1` | 20 | 400 | 8902 | 197281 | 4865609 |
| Kiwipete (2) | `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1` | 48 | 2039 | 97862 | 4085603 | not run |
| 3 | `8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - - 0 1` | 14 | 191 | 2812 | 43238 | 674624 |
| 4 | `r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1` | 6 | 264 | 9467 | 422333 | not run |
| 5 | `rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ - 1 8` | 44 | 1486 | 62379 | 2103487 | not run |
| 6 | `r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - - 0 10` | 46 | 2079 | 89890 | 3894594 | not run |

Re-run on 2026-11-27:

- The audit harness (unmodified `board.cpp` and `zobrist.cpp` compiled against hand-written stub godot-cpp headers, so `Array` and `Dictionary` behaviour is not covered) printed OK for all 26 counts above, and its post-perft invariant check (piece lists, king cache, `hash == calculate_hash()`) was clean for all six positions.
- In Godot 4.7.2 headless with the prebuilt debug extension, the sum of `get_perft_analysis(d).values()` equalled the start-position values for d1 to d5 and the Kiwipete values for d1 to d4.

What each position exercises, counted over every legal move made at any ply up to the verified depth (a throwaway counter in the scratch harness; a promotion counts once per piece):

| Position | Depth | En passant | Castling | Promotion |
|---|---|---|---|---|
| Start | 5 | 258 | 0 | 0 |
| Kiwipete | 4 | 1975 | 131268 | 15172 |
| 3 | 5 | 1290 | 0 | 0 |
| 4 | 4 | 4 | 7801 | 60200 |
| 5 | 4 | 0 | 1082 | 5072 |
| 6 | 4 | 0 | 0 | 0 |

So the start position alone does not test castling or promotion, and en passant first appears at depth 5.

### What perft does not cover

Perft exercises only the fast pipeline's generation, make/unmake and legality. It does not validate the UI path (`attempt_move`, undo, history, clocks, promotion handshake), the hash, game-end detection, FEN round-tripping, or the Agent. A GDScript cross-check of the UI path against the fast path is possible with bound methods only. Proposed: compare the set of `from`+`to` strings built from `get_all_possible_moves(get_turn())` with the keys of `get_perft_analysis(1)` cut to four characters. A scratch probe doing this over random games (20 games of up to 120 plies from each of the six positions above, fixed seed, promotions committed to random pieces) compared 13,626 positions with no differences. Test strategy and the runnable recipe live in [testing-and-validation.md](../development/testing-and-validation.md).

## Pipeline agreement and known divergences

On every legal position tested, both pipelines agree ([KI-063](../known-issues.md#ki-063)). Re-run on 2026-11-27: the harness's 600 random games contain 117,068 plies in total, split into 47,309 plies of a fast-path walk and 69,759 plies of a UI-path walk (counts from a copy of the walk driver that tallies each walk separately). Both walks checked the hash, piece-list and king-cache invariants after every make, with no inconsistency, and the fast walk also checked that unmaking every move restored the state. The comparisons between the pipelines run only in the UI walk. Before each of its moves, the UI and fast legal-move sets were equal and `has_legal_moves()` matched the UI list; at a terminal position, `is_checkmate`/`is_stalemate` matched the terminal state; and `revert_move` restored FEN and hash at every step. The Godot-binding probe in [Perft](#what-perft-does-not-cover) agrees. The pipelines are near copies, and duplication is the standing risk.

They do diverge on inconsistent inputs:

| Input | Divergence |
|---|---|
| King not on e1/e8 but with a castling right | UI path lists a phantom castle; the fast path does not ([KI-013](../known-issues.md#ki-013)) |
| FEN without a king for a side with pieces | UI path is safe; fast path reads outside the attack tables ([KI-015](../known-issues.md#ki-015)) |
| Pawns beside the ep square of the side not to move | UI path lists phantom ep moves; the fast path generates only for the side to move ([KI-019](../known-issues.md#ki-019)) |
| `set_piece_on_square` | UI path sees the change; fast path iterates stale piece lists ([KI-022](../known-issues.md#ki-022)) |
| Under-promotion | Search considers four pieces; `make_move` applies a queen ([KI-020](../known-issues.md#ki-020)) |

A castling right without a rook is not a divergence. Neither pipeline checks for a rook, so both castle anyway; both read the missing rook as piece byte 0, which the piece-list helpers file under black, so both append a phantom square to the black list ([KI-013](../known-issues.md#ki-013)). Probe (scratch C++ harness, 2026-11-27) on `4k3/8/8/8/8/8/8/4K3 w KQkq - 0 1`: `attempt_move(4, 6)` returned 1 and the FEN became `4k3/8/8/8/8/8/8/6K1 b kq - 1 1`; `black_piece_count` went from 1 to 2 and the harness's list-consistency check failed; after `revert_move` the count was still 2. The fast pair gave the same result: after `make_move_fast` for e1g1 and `unmake_move_fast` the count was still 2. The damage persists in both pipelines; it does not heal on unmake or revert.

## Changing a rule safely

Every row lists the sites in both pipelines plus the shared sites and the readers of the changed state in `agent.cpp`. Proposed: change all the sites in a row together, in one commit.

| Rule area | UI/Array pipeline sites | Fast pipeline sites | Shared or other sites |
|---|---|---|---|
| Piece movement | `add_pawn_moves`, `add_knight_moves`, `add_bishop_moves`, `add_rook_moves`, `add_queen_moves`, `add_king_moves`; dispatch in `get_pseudo_legal_moves_for_piece` | `generate_pawn_moves`, `generate_knight_moves`, `generate_bishop_moves`, `generate_rook_moves`, `generate_queen_moves`, `generate_king_moves`; dispatch in `generate_all_pseudo_legal` | `init_attack_tables`, `DIR_OFFSETS`; `is_square_attacked_fast` re-implements the attack geometry (knight, king, pawn, sliders) and must agree with the generators; `Agent::score_move` and the cutoff handling in `minimax_internal` read the capture flags (flags 1 and 2) |
| Castling | `can_castle_kingside`, `can_castle_queenside`, `add_castling_moves`; rook move in `make_move_internal` and `revert_move_internal`; `would_be_in_check_after_move` (it does not move the rook) | `generate_castling_moves` (flag 4); rook move in `make_move_fast` and `unmake_move_fast` | Rights clearing in both make functions (king move and the four corner squares); `hash_castling`; the castling field in `parse_fen`, `generate_fen`, `calculate_hash`; `Move.castling_rights_before`; Agent features read `get_castling_rights`; `Agent::score_move` gives quiet castling moves a +50 ordering bonus (flag 4) |
| En passant | Target test in `add_pawn_moves`; ep removal in `would_be_in_check_after_move`; `make_move_internal` (`is_en_passant`, capture square); `revert_move_internal` | Flag 2 in `generate_pawn_moves`; `make_move_fast`; `unmake_move_fast` | Target set after a two-rank push in both make functions with `hash_en_passant`; the ep field in `parse_fen`, `generate_fen`, `calculate_hash`; Agent reads `get_en_passant_target`; `Agent::score_move` and the cutoff handling in `minimax_internal` treat flag 2 as a capture |
| Promotion | Rank test in `attempt_move`; `commit_promotion`; queen fix-up in `make_move`; the pawn restore in `revert_move_internal`; suffix in `move_to_notation` | Four variants for push and capture in `generate_pawn_moves`; promotion bits in `make_move_fast` and `unmake_move_fast`; suffix in `get_perft_analysis` | Encodings differ: `Move.promotion_piece` is a full piece byte, `FastMove.flags` holds the type shifted by 3. Agent results carry no piece ([KI-020](../known-issues.md#ki-020)); `Agent::score_move` and the cutoff handling in `minimax_internal` decode `(flags >> 3) & 7` |
| Legality filter | `would_be_in_check_after_move` (called from `get_legal_moves_for_piece`) | The make / test own king / unmake sequence in `has_legal_moves`, `count_all_moves`, `get_perft_analysis`, and the four loops in `agent.cpp` (max and min branches of `minimax_internal`, the root loops of `get_best_move` and `run_iterative_deepening`) | `is_king_in_check`, `is_square_attacked_fast` |
| Game end and clocks | `is_checkmate`, `is_stalemate`, `is_game_over`, `get_game_result`; clock updates in `make_move_internal` and `revert_move_internal`; `Move.halfmove_clock_before` | `has_legal_moves`; the Agent terminal test. The fast pair does not track clocks | `halfmove_clock` and `fullmove_number` in `parse_fen`, `generate_fen`, `initialize_starting_position` |
| New persistent state field | Member in `board.h`; initial value in the `Board::Board()` constructor (it sets its members directly and does not call `initialize_starting_position`, and a Board that is never added to the tree never runs `_ready`, see [Lifecycle](#lifecycle) and [KI-066](../known-issues.md#ki-066)); reset in `initialize_starting_position` (and in `clear_board` if it must not survive `parse_fen`, which calls `clear_board`); `parse_fen`, `generate_fen`; a before-value in `Move`, saved in `make_move_internal`, restored in `revert_move_internal` | An extra snapshot argument on `unmake_move_fast` and at every call site: `has_legal_moves`, `count_all_moves`, `get_perft_analysis` and the four Agent loops | If it affects the position's identity: `calculate_hash`, a `hash_*` helper and every XOR site listed in the Zobrist table; if Agent should see it: a public getter and the feature encoding ([neural-network.md](neural-network.md)) |

Proposed procedure:

1. Decide the rule change, then edit every site in the row for both pipelines. Proposed: keep the two make functions structurally parallel so the next reader can diff them.
2. Keep the invariants: update the piece lists with remove before overwrite; update the king cache when a king moves; mirror every state change in the hash and in `calculate_hash`; add any new restored state to the `Move` record and to the fast-path snapshot.
3. Rebuild the `template_debug` library and restart Godot; the extension does not hot-reload ([build-system.md](../development/build-system.md)).
4. Run perft on all six positions to the depths shown in the totals table (d1 to d4, and d5 for the start position and position 3) and compare. [testing-and-validation.md](../development/testing-and-validation.md) section 4 has a runnable script (`perft_check.gd`, section 4.2) and the reference values. The start position and position 3 cover en passant but never castling or promotion; Kiwipete and positions 4 and 5 cover castling and promotion.
5. Compare the UI and fast legal-move sets, because perft cannot see UI-path bugs. The recipe is `pipeline_check.gd` in [testing-and-validation.md](../development/testing-and-validation.md) section 4.4; the idea is described under [What perft does not cover](#what-perft-does-not-cover).
6. If the change touches hashing, piece lists or the king cache, check `hash == calculate_hash()` and list/cache consistency after make, unmake and revert. GDScript cannot do this today: `get_hash` is public but not bound, `calculate_hash` is private and not bound, and the piece lists and king cache have no bound getters. The audit used a standalone C++ harness that is not committed ([testing-and-validation.md](../development/testing-and-validation.md) section 6). Proposed: temporarily add one bound diagnostic method on `Board` that recomputes the hash and rescans `squares[]` against the piece lists and king caches and returns a mismatch string, the option described in section 7.3 of the same page; remove it or keep it as a test hook once the maintainers decide.
7. If behaviour visible to users or other docs changes, update this page and the relevant entries in [known-issues.md](../known-issues.md).

## Known defects touching this subsystem

The engine is verified on legal positions: perft and the random-game checks found no inconsistency ([KI-063](../known-issues.md#ki-063)). Many entries below are reachable from a scene with no custom FEN and no script, and the "Reachable today" column says which. Reachable that way: [KI-007](../known-issues.md#ki-007) and the clock wrap of [KI-017](../known-issues.md#ki-017) (PvP), [KI-018](../known-issues.md#ki-018) (the game-end queries in PvP and CvC), [KI-020](../known-issues.md#ki-020), [KI-065](../known-issues.md#ki-065), [KI-067](../known-issues.md#ki-067), [KI-068](../known-issues.md#ki-068) and [KI-071](../known-issues.md#ki-071) (CvC), and [KI-036](../known-issues.md#ki-036) and [KI-064](../known-issues.md#ki-064) (every mode). [KI-063](../known-issues.md#ki-063) is a finding about agreement, not a defect. The remaining defects are input-validation and API hazards that need a custom FEN, a script or a dead binding ([KI-013](../known-issues.md#ki-013), [KI-014](../known-issues.md#ki-014), [KI-015](../known-issues.md#ki-015), [KI-021](../known-issues.md#ki-021), [KI-022](../known-issues.md#ki-022)), or are latent or unreachable today ([KI-016](../known-issues.md#ki-016), [KI-019](../known-issues.md#ki-019), [KI-023](../known-issues.md#ki-023), [KI-024](../known-issues.md#ki-024), [KI-066](../known-issues.md#ki-066), and [KI-080](../known-issues.md#ki-080), which is documentation drift). CvC and the other non-default scenes run only when their `.tscn` is launched directly. Severity and full descriptions are in [known-issues.md](../known-issues.md); the "Reachable today" column is each entry's "Reachable from" field as recorded on 2026-11-27.

| ID | Reachable today | Explained in |
|---|---|---|
| [KI-007](../known-issues.md#ki-007) | Live PvP, after every move and promotion | [Game end](#game-end) |
| [KI-013](../known-issues.md#ki-013) | Custom `start_fen` or script calls to `setup_board` only | [Legality and attack detection](#legality-and-attack-detection), [Pipeline agreement](#pipeline-agreement-and-known-divergences) |
| [KI-014](../known-issues.md#ki-014) | Custom `start_fen` or scripts only | [Parsing](#parsing) |
| [KI-015](../known-issues.md#ki-015) | Perft scene, CvC and scripts, with a custom FEN | [Parsing](#parsing), [Pipeline agreement](#pipeline-agreement-and-known-divergences) |
| [KI-016](../known-issues.md#ki-016) | Latent: scripts, or a future UI that cancels the picker or restarts from a FEN | [Human move protocol](#human-move-protocol) |
| [KI-017](../known-issues.md#ki-017) | Live PvP (moves continue after the draw message); FEN truncation via custom FEN or scripts only | [Game end](#game-end) |
| [KI-018](../known-issues.md#ki-018) | PvP and CvC (game-end queries); Agent search | [Game end](#game-end) |
| [KI-019](../known-issues.md#ki-019) | Latent: direct API calls only | [UI/Array pipeline](#uiarray-pipeline) |
| [KI-020](../known-issues.md#ki-020) | CvC today | [Pipeline agreement](#pipeline-agreement-and-known-divergences) |
| [KI-021](../known-issues.md#ki-021) | Scripts only; the Perft scene starts at depth 1 | [Perft](#perft) |
| [KI-022](../known-issues.md#ki-022) | Dead binding: no scene or script calls it | [Piece-list discipline](#piece-list-discipline) |
| [KI-023](../known-issues.md#ki-023) | Latent: dynamic or untyped calls only | [Human move protocol](#human-move-protocol) |
| [KI-024](../known-issues.md#ki-024) | Latent | [Piece byte](#piece-byte) |
| [KI-036](../known-issues.md#ki-036) | All modes | [Human move protocol](#human-move-protocol) |
| [KI-063](../known-issues.md#ki-063) | All modes (a finding about agreement, not a defect) | [Pipeline agreement](#pipeline-agreement-and-known-divergences) |
| [KI-064](../known-issues.md#ki-064) | Every double pawn push | [Emission](#emission), [Zobrist hashing](#zobrist-hashing) |
| [KI-065](../known-issues.md#ki-065) | CvC; not the default PvP scene | [Human move protocol](#human-move-protocol) |
| [KI-066](../known-issues.md#ki-066) | No current scene | [Lifecycle](#lifecycle) |
| [KI-067](../known-issues.md#ki-067) | Agent search in CvC | [Piece-list discipline](#piece-list-discipline) |
| [KI-068](../known-issues.md#ki-068) | CvC | [Game end](#game-end) |
| [KI-071](../known-issues.md#ki-071), [KI-080](../known-issues.md#ki-080) | KI-071: CvC (live). KI-080: documentation drift, no code path | [Which calls mutate state temporarily](#which-calls-mutate-state-temporarily) |

## Unknown

- Behaviour of the `template_release` build and of the Windows and macOS builds. The audit built nothing. It loaded and ran only the prebuilt Linux `template_debug` library in `C.H.E.S.S/bin`. Prebuilt `template_release` (Linux) and Windows `template_debug` and `template_release` libraries are also in that directory (dated 2026-11-10 in the audit checkout) and were not loaded or run; no macOS library is there. Source reading only: in the godot-cpp checkout at the repo root, the argument-count checks and `VariantCasterAndValidate` in `include/godot_cpp/core/binder_common.hpp` sit under `DEBUG_ENABLED` / `DEBUG_METHODS_ENABLED` (`include/godot_cpp/core/defs.hpp` defines the second from the first), and `tools/godotcpp.py` defines `DEBUG_ENABLED` only for the `editor` and `template_debug` targets. So a `template_release` build compiles those checks out, which matches what [KI-023](../known-issues.md#ki-023) states; this was not confirmed by running a release build.
- Whether any input, including a malformed FEN, can generate more than 256 pseudo-legal moves and overflow `MoveList`. What was tried (scratch C++ harness, 2026-11-27, side to move white, no kings, castling off, 16 white queens and nothing else, since the piece list holds at most 16): a random search of 200,000 placements (RNG seed 1) peaked at 235 moves, and a hill-climb over queen placements (200 restarts of 20,000 single-queen moves, RNG seed 7) peaked at 251. Both are below 256 but close, and neither search covers other piece mixes or promotions, so this proves nothing either way. Carried over from the audit: the two probes are uncommitted scratch programs, so a reader cannot reproduce the numbers from the repository alone. The numbers also depend on the seeds and on the stub godot-cpp headers; the two scratch programs were re-run on 2026-11-27 and printed 235 and 251.
- Whether concurrent construction of several `Board` objects is safe: `Zobrist::init()` and `init_attack_tables()` use plain, unsynchronised flags.

Related pages: [overview.md](overview.md), [search-and-evaluation.md](search-and-evaluation.md), [neural-network.md](neural-network.md), [ui-and-scenes.md](ui-and-scenes.md), [api-board.md](../reference/api-board.md), [testing-and-validation.md](../development/testing-and-validation.md), [conventions.md](../development/conventions.md), [glossary.md](../glossary.md).
