# Search and evaluation

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `agent.h`, `agent.cpp`, `zobrist.h`, `zobrist.cpp`, `neural_network.h` and the `Board` members the search calls (`board.h`, `board.cpp`), plus runtime probes in Godot 4.7.2 headless (scratch copy of the project, prebuilt `template_debug` library), compiler probes for `sizeof(TTEntry)` and the `int16_t` narrowing values, a standalone C++ harness for piece-list order, a `std::sort` stability probe compiled with the same GCC version as the prebuilt Linux library (version and linkage read with `readelf` and `strings`), and a repeated-search probe in Godot 4.7.2 for warm-TT drift. **Audience:** contributors and maintainers.

`Agent` (`C.H.E.S.S/modules/agent.h`, `agent.cpp`) is the only chess search in the project. It is a fixed-depth alpha-beta minimax over the fast move pipeline of `Board`, with a static, process-wide transposition table and a material evaluation. An optional neural-network evaluation exists but is effectively constant (see [Evaluation](#evaluation)). Method signatures live in [api-agent-and-nn.md](../reference/api-agent-and-nn.md); the move generator and make/unmake it relies on live in [board-engine.md](./board-engine.md); the network and training live in [neural-network.md](./neural-network.md).

## At a glance

| Property | Current behaviour |
|---|---|
| Algorithm | Fixed-depth alpha-beta minimax with separate max and min branches (not negamax). White maximises, black minimises. |
| Depth control | Plies only. `run_iterative_deepening(max_depth)` searches depths 1..`max_depth`; `get_best_move(depth)` searches one depth. |
| Time and node limits | None. No stop flag, no node counter, no deadline. A search runs to completion. |
| Quiescence, extensions, reductions | None. Depth 0 is a hard horizon. No null move, late-move reduction, aspiration window or principal-variation search exists in `agent.cpp`. |
| Terminal positions | Checkmate and stalemate only, tested at every interior node and leaf that does not return on a TT hit first; the root has no terminal test and returns an empty result. No repetition, 50-move or insufficient-material rule ([KI-018](../known-issues.md#ki-018)). |
| Move ordering | TT move, promotions, MVV-LVA captures, two killers per ply, history table, small castling bonus. |
| Transposition table | One static table of 2^20 entries of 16 bytes (16 MiB), shared by every `Agent`, never cleared. |
| Evaluation | Material only, white-centric centipawns. NN path gated behind `use_neural_network` and an initialised net; its output is cast to `int`, so it is effectively constant: 0, or 1 when the sigmoid saturates ([KI-002](../known-issues.md#ki-002)). |
| Score convention | Integer centipawns from white's side. Mate is `+/-(100000 - ply)`. |
| Result | `{from, to, score}` plus `depth` from iterative deepening. No promotion piece, no principal variation. Empty dictionary on "no move". |
| Concurrency | Searches the shared `Board` in place; not thread-safe; one search at a time ([KI-071](../known-issues.md#ki-071)). |

## Public surface

`Agent` extends `NeuralNet`, so every `Agent` also has its own weights and the inherited network methods (see [api-agent-and-nn.md](../reference/api-agent-and-nn.md) for signatures and the full list).

| Method | Group | Role in search and evaluation |
|---|---|---|
| `set_board(board)` | Binding | Stores a raw, non-owning `Board*` ([KI-035](../known-issues.md#ki-035)). Must be called first. |
| `get_board()` | Binding | Returns the stored pointer. |
| `run_iterative_deepening(max_depth)` | Search | Searches depths 1..`max_depth`, returns the last completed iteration. Used by the live scenes. |
| `get_best_move(depth)` | Search | One fixed-depth search. No GDScript caller ([KI-069](../known-issues.md#ki-069)). |
| `evaluate(color)` | Evaluation | Static evaluation of the current board. `color` is 8 (white) or 16 (black), not Board's 0/1 ([KI-024](../known-issues.md#ki-024)). |
| `evaluate_material()` | Evaluation | Material balance, no arguments, white-centric. |
| `set_use_neural_network(bool)`, `get_use_neural_network()` | Evaluation | Switch for the NN branch of `evaluate`. Default is `false`. |
| `get_features()`, `get_features_for_color(color)` | NN input | 781-float feature vector; see [neural-network.md](./neural-network.md). |
| `train_on_current_position`, `train_on_batch`, `score_to_target` | Training | Not part of search. See [neural-network.md](./neural-network.md). |

Not bound to GDScript: `minimax_internal`, the TT functions (`tt_store`, `tt_probe`, `tt_clear`, `tt_new_search`), killer and history helpers, `score_move`, `score_moves`, `sort_moves`.

Without a board (`set_board` never called, or a non-`Board` argument) these methods return a silent sentinel: `{}` from the two searches, `0` from `evaluate` and `evaluate_material`, `[]` from `get_features` and `get_features_for_color`, and `0.0` from `train_on_current_position` ([KI-035](../known-issues.md#ki-035); the sentinels collide with valid values, [KI-036](../known-issues.md#ki-036)). `train_on_batch` has no board check: it trains whenever the network is initialised and `use_neural_network` is true.

### Live callers

| Caller | Call | Thread |
|---|---|---|
| `computer_vs_computer.gd` (`_threaded_ai_search`) | `run_iterative_deepening(AI_DEPTH)`, `AI_DEPTH = 5` | Worker `Thread`; the result returns through `call_deferred` and is applied with `Board.make_move`. |
| `computer_vs_computer.gd` (distillation training) | `run_iterative_deepening(DISTILLATION_SEARCH_DEPTH)`, constant 3 | Main thread, after the worker has been joined ([KI-071](../known-issues.md#ki-071)). The target it produces is defective ([KI-029](../known-issues.md#ki-029)). |
| `player_vs_computer.gd` | `run_iterative_deepening(AI_DEPTH)`, `AI_DEPTH = 5` | Never reached: the scene declares the AI as `NeuralNet`, which has no search methods ([KI-001](../known-issues.md#ki-001)). |

## Search algorithm

### Call flow

```text
GDScript
  Agent.run_iterative_deepening(max_depth)              Agent.get_best_move(depth)
        | for d = 1 .. max_depth                               | one pass
        v                                                      v
  ROOT LOOP (identical code in both entry points)
        generate_all_pseudo_legal -> score_moves(ply 0) -> sort_moves
        for each root move:
            make_move_fast
            own king attacked?  yes -> skip (illegal)
                                no  -> minimax_internal(d-1, ply 1, alpha, beta, !maximizing)
            unmake_move_fast
        keep first strictly-best move; store root TT entry (EXACT)
        v
  minimax_internal(depth, ply, alpha, beta, is_maximizing)
        1. TT probe          -> cutoff, window narrowing, or best move for ordering
        2. terminal test     -> is_king_in_check + has_legal_moves -> mate or stalemate score
        3. depth == 0        -> evaluate(root colour) -> TT store (depth 0, EXACT) -> return
        4. generate, score, sort moves
        5. MAX branch or MIN branch:
             make, legality test, recurse, unmake, update alpha/beta,
             on cutoff: killer + history for quiet moves, TT store, return
        6. normal exit: TT store with bound flag
```

`depth` is the number of plies still to search below a node. `ply` is the distance from the root and is used only for mate scores, killer slots, and (at leaves) the root-colour parity trick described under [Evaluation](#evaluation).

### Root loops

The root loop appears twice, in `Agent::get_best_move` and inside `Agent::run_iterative_deepening`; the copies are identical apart from the depth variable. How the root differs from interior nodes is tabulated under [The four copies](#the-four-copies). Facts the tables do not carry:

- Both reset killers and history and bump `tt_age` once per call (`tt_new_search`). Iterative deepening does this once before the loop, not once per iteration.
- Root moves are ordered with the same scorer as interior nodes. The only TT information used at the root is the stored best move of the root position; the stored score and depth are ignored.
- The root keeps the first move that is strictly better than the best so far (`>` for white, `<` for black), so among equal scores the first move in sorted order wins.
- If no pseudo-legal move survives the own-king test, `best_from` stays `-1` and the result is an empty dictionary. Checkmate, stalemate and "no board" are therefore indistinguishable to the caller.
- When a legal move was found, one `TT_FLAG_EXACT` entry for the root position is stored with the chosen move, at the search depth (`get_best_move`) or the iteration depth (`run_iterative_deepening`).

`run_iterative_deepening` additionally:

- Re-generates and re-sorts root moves each iteration. The only carry-over between iterations is the root TT move, the killers, the history table and the warmed TT. Scores of the other root moves are not used for ordering.
- Records `depth` in the result.
- Stops early when `best_score >= CHECKMATE_SCORE - 100` or `<= -CHECKMATE_SCORE + 100`, that is, once a forced mate is found.
- Keeps the last completed iteration as its answer. Because there is no time limit, every requested iteration completes.
- Returns `{}` without searching when `max_depth < 1`; `get_best_move(depth <= 0)` has no depth bound and can run until the game ends or the stack overflows ([KI-025](../known-issues.md#ki-025)).

### Interior nodes

`minimax_internal` is called with `ply >= 1`. In order:

1. **TT probe.** Looks up the full 64-bit hash. If an entry exists its stored move is remembered for ordering regardless of its depth. If `entry.depth >= depth`, the stored score is used according to its flag: `EXACT` returns it; `ALPHA` (upper bound) returns it when `<= alpha`, otherwise lowers `beta`; `BETA` (lower bound) returns it when `>= beta`, otherwise raises `alpha`. `original_alpha` is captured before this narrowing ([KI-004](../known-issues.md#ki-004)).
2. **Terminal test.** Computes `is_king_in_check` for the side to move and `has_legal_moves()`. If there is no legal move the node returns a mate or stalemate score (below). Terminal results are never stored in the TT. The test runs after the TT probe and before the `depth == 0` test, so a mate or stalemate at the horizon is scored as such instead of by material; [KI-068](../known-issues.md#ki-068) records this order as deliberate. Cost: `in_check` is computed even when it is not needed, and interior nodes generate their move list twice (same entry).
3. **Leaf.** At `depth == 0`, calls `evaluate`, stores a depth-0 `EXACT` entry with no move (`255`/`255`), and returns.
4. **Move generation and ordering.** `generate_all_pseudo_legal`, `score_moves`, `sort_moves` (see [Move ordering](#move-ordering)).
5. **Snapshot.** Saves en-passant square, castling rights and hash, which `unmake_move_fast` needs to restore state.
6. **Move loop.** For each move: `make_move_fast`; discard it if it leaves the mover's own king attacked (the only legality test: there is no pin detection); otherwise recurse with `depth - 1`, `ply + 1` and the opposite `is_maximizing`; then `unmake_move_fast`. Pseudo-legal generation plus this test is why the search needs the make/unmake pair around every move.
7. **Cutoff.** On a beta (max) or alpha (min) cutoff the move is unmade first, then, if it is neither a capture nor a promotion, it becomes a killer for this ply and its history entry grows by `depth * depth`; the node stores the best score with the cutoff flag and returns.
8. **Normal exit.** Stores the best score and best move with the flag described in the table below.

Scores are fail-soft (a node can return a value outside its window). The search never negates scores and never uses `INT_MIN`/`INT_MAX` in arithmetic, so those sentinels do not overflow.

### Terminal scores

| Situation | Score returned | Note |
|---|---|---|
| Side to move is white (maximiser), no legal move, in check | `-100000 + ply` | White is mated. |
| Side to move is black (minimiser), no legal move, in check | `100000 - ply` | Black is mated. |
| No legal move, not in check | `0` | Stalemate. |
| Root has no legal move | `{}` | Empty dictionary, not a score. |

`ply` is the distance from the root in plies, so a mate delivered by the root move is `+/-99999`. Runtime probe (2026-11-27): `6k1/5ppp/8/8/8/8/8/R3K3 w - - 0 1` with `run_iterative_deepening(4)` returned `from=0, to=56, score=99999, depth=1` (iterative deepening stopped at depth 1). The mirrored black position `r3k3/8/8/8/8/8/5PPP/6K1 b - - 0 1` returned `from=56, to=0, score=-99999, depth=1`.

### The four copies

Search logic exists in four places: the max and min branches of `minimax_internal`, and the two root loops ([KI-069](../known-issues.md#ki-069)). A change to ordering, TT use or pruning must be made in all four unless the entry point is dead. The root loops are the same code; the branches differ as follows.

**Max branch versus min branch (`minimax_internal`)**

| Aspect | Max branch (white to move) | Min branch (black to move) |
|---|---|---|
| Initial best score | `INT_MIN` | `INT_MAX` |
| Improvement test | `score > best_score` | `score < best_score` |
| Window update | `alpha = max(alpha, score)` | `beta = min(beta, score)` |
| Cutoff test | `score >= beta` | `score <= alpha` |
| `is_maximizing` passed to child | `false` | `true` |
| TT flag on cutoff | `TT_FLAG_BETA` (lower bound) | `TT_FLAG_ALPHA` (upper bound) |
| TT flag on normal exit | `ALPHA` if `best_score <= original_alpha`, else `EXACT` | Always `EXACT` ([KI-004](../known-issues.md#ki-004)) |
| Killer and history update on cutoff | Same | Same |

The normal-exit TT flag is the one real divergence between the branches: the min branch has no `original_beta`, so a min node whose children all fail high stores a lower bound as `EXACT`. KI-004 notes that this first matters at root depth 5 for a white root (depth 4 for a black root). Live CvC searches to `AI_DEPTH = 5`, so it reaches that threshold for both colours ([Known limits](#known-limits)).

**Root loops versus interior nodes**

| Aspect | Root loops | `minimax_internal` |
|---|---|---|
| Starting window | `INT_MIN`, `INT_MAX` | Passed in, possibly narrowed by the TT |
| TT cutoff | Never | Yes |
| TT move for ordering | Yes | Yes |
| Terminal test | No (empty result instead) | Yes |
| Cutoffs | Never | Yes |
| Killers and history | Not updated | Updated on quiet cutoffs |
| TT store | One `EXACT` entry with best move | Per node, flag as above |
| Ply used for scoring and killers | 0 | 1 and deeper |

**`get_best_move` versus `run_iterative_deepening`**

| Aspect | `get_best_move(depth)` | `run_iterative_deepening(max_depth)` |
|---|---|---|
| Depths searched | `depth` only | 1..`max_depth` |
| Result keys | `from`, `to`, `score` | `from`, `to`, `score`, `depth` |
| Early exit on mate | No | Yes, once `abs(score) >= 99900` |
| Invalid depth | `depth <= 0` recurses without bound | `max_depth < 1` returns `{}` |

## Move ordering

Moves are scored in `Agent::score_move`, then sorted descending. Higher scores are searched first. Scores are `int16_t`; every score other than the TT move stays below `SCORE_TT_MOVE`.

| Priority | Class | Score | Detail |
|---|---|---|---|
| 1 | TT move | 30000 | Matches `from`/`to` only (see promotions below). Ignored when the entry has no move (`255`). |
| 2 | Queen promotion | 20000, plus MVV-LVA for the captured piece when it is also a capture | Highest of the non-TT classes. |
| 3 | Captures (including en passant) | 10000 + MVV-LVA | `mvv_lva[victim][attacker]` = `10 * victim_value - attacker_value`. |
| 4 | Rook, bishop, knight promotion | 9000 + 10 * piece type (R 9040, B 9030, N 9020), plus MVV-LVA with a pawn attacker when capturing | A non-capturing underpromotion ranks below every non-king capture and above the killers. |
| 5 | Killer 1 / killer 2 | 8000 / 7500 | Per ply, per `Agent`, matched by `from`/`to`. |
| 6 | Quiet moves by history | `min(7000, history / 10)`, plus 50 for a castling move | Used when the history value is positive. `history` is a per-`Agent` `[from][to]` table. |
| 7 | Other quiet moves | 0, plus 50 for a castling move | The castling +50 is added to every castling move that is not a killer, whether it lands in this row or in the history row above. |

Details that matter when tuning:

- MVV-LVA uses its own value table `{P 100, N 300, B 300, R 500, Q 900, K 10000}`, different from the evaluation values (N 320, B 330, K 0). Because the king counts as 10000, a king capture scores low: `K x pawn` is `10000 + (1000 - 10000) = 1000`, below any killer. Captures are not filtered by static exchange, so a queen taking a defended pawn still sorts ahead of every killer.
- Killers are stored only for non-capture, non-promotion moves that cause a cutoff. `store_killer` ignores plies at or beyond `MAX_PLY` (64). The two slots shift on insertion.
- The history table is `int32_t[64][64]`, indexed by squares only (not by colour or piece). A cutoff adds `depth * depth`; when any entry exceeds `HISTORY_MAX` (400000) every entry is halved.
- Killers and history are per `Agent` instance (unlike the TT) and are cleared at the start of every `get_best_move` or `run_iterative_deepening` call.
- All four promotion pieces are generated for a promoting pawn, with identical `from`/`to`. The TT-move bonus is keyed on `from`/`to`, so when a node's stored TT best move is that promotion (at the root: when the previous iterative-deepening iteration chose it) all four variants tie at 30000 and their order is left to the sort. For any other `from`/`to` they keep separate scores: 20000 for the queen and 9040, 9030, 9020 for rook, bishop, knight, before any capture bonus ([KI-020](../known-issues.md#ki-020)).
- `sort_moves` uses its own insertion sort (stable) for fewer than 10 moves and `std::sort` otherwise. `std::sort` is not guaranteed stable, but in the shipped Linux build it behaves as a stable sort up to 16 moves; see [Ties](#ties). The comment above `sort_moves` that says "counting sort" is stale ([KI-081](../known-issues.md#ki-081)).

### Ties

All evaluation ties are decided by this ordering, because the root keeps the first of equal scores. With material-only evaluation, quiet positions tie constantly ([KI-070](../known-issues.md#ki-070)).

**Rule.** In the shipped Linux build, equal-scored moves keep generation order in lists of up to 16 moves and come out in an implementation-defined permutation of generation order in lists of 17 or more. The tie-break therefore depends on both the generation order and the sort.

The 10-move cutoff in the source is only where `sort_moves` switches from its own insertion sort to `std::sort`; the C++ standard does not make `std::sort` stable. The measured threshold depends on the compiler and standard library behind the shipped binary: `strings` on the prebuilt `template_debug` Linux library shows `GCC: (GNU) 15.3.1`, and `readelf -d` lists only `libm`, `libc` and the loader as `NEEDED`. Probe (2026-11-27): compiled with the same g++ 15.3.1 and the same comparator (strictly greater score) on a struct shaped like `FastMove` with random equal scores, and compared with `std::stable_sort` over 2000 trials per size. Sizes 10 to 16 gave 0 unstable results; sizes 17 to 24 gave 2000 of 2000. The installed libstdc++ 15 header `bits/stl_algo.h` explains the break: `_S_threshold` is 16, introsort partitioning runs only while more than 16 elements remain, and `std::sort` on 16 or fewer elements is a plain `__insertion_sort`. The Windows and macOS builds were not probed, and a different compiler or library version may place the break elsewhere. The register ([KI-020](../known-issues.md#ki-020), [KI-070](../known-issues.md#ki-070)) states the cutoff as 10 moves, which is the source-level switch, not the measured behaviour of this build.

**Generation order.** It follows the piece list. `Board` removes pieces from the list by swapping the last entry into the hole and appends on add, so a make/unmake pair can leave the list in a different order ([KI-067](../known-issues.md#ki-067)). Runtime probe with the standalone harness (2026-11-27): from the start position the first generated moves are `b1c3 b1a3 g1h3 g1f3`; after one make/unmake of the first move they become `h2h3 h2h4 g1h3 g1f3`.

**Evidence.** Godot 4.7.2 headless, prebuilt library, fresh process, standard start position: `run_iterative_deepening(1)`, `get_best_move(1)` and `run_iterative_deepening(3)` each returned `from=11, to=19` (d2-d3) with score 0. At depth 1 all 20 root moves score 0 and a cold TT, killers and history give no ordering information, yet the first generated move is `b1c3` (`from=1, to=18`); a stable sort would have returned it. Inferred: the 20-move list is past the 16-move limit under which this build's `std::sort` keeps equal scores in order (see Rule), so the permutation comes from `std::sort`. Treat d2-d3 as an accident of ordering, not as a property of the engine.

**Consequence.** The chosen move is not a pure function of the FEN. It depends on the piece-list permutation left by earlier searches, on the sort, and on the TT contents.

## Transposition table

### Layout and size

```text
struct TTEntry (16 bytes, 2^20 entries = 16 MiB)
  uint64_t key        full Zobrist hash; 0 marks an empty slot
  int16_t  score      stored score, narrowed from int
  int8_t   depth      remaining depth when stored
  uint8_t  flag       0 EXACT, 1 ALPHA (upper bound), 2 BETA (lower bound)
  uint8_t  best_from  best or cutoff move, 255 = none
  uint8_t  best_to
  uint8_t  age        tt_age at store time
  uint8_t  padding
```

`TT_SIZE` is 1048576. `sizeof(TTEntry)` is 16 (checked with a compiler probe), so the table is 16 MiB; the "~24MB" comment in `agent.h` is wrong ([KI-081](../known-issues.md#ki-081), [KI-072](../known-issues.md#ki-072)). The index is `key % TT_SIZE`, which is the low 20 bits of the hash. A probe succeeds only on an exact 64-bit key match.

### Hash

The TT key is the full 64-bit hash from `Board::get_hash()`. `Board` maintains it incrementally in `make_move_fast` and `unmake_move_fast` (`unmake` restores the saved value), and the hash carries no history, so the TT cannot tell a repeated position from a fresh one ([KI-018](../known-issues.md#ki-018)). For what is hashed and how the keys are generated, see [board-engine.md](./board-engine.md#zobrist-hashing). The en-passant file is hashed after every double pawn push ([KI-064](../known-issues.md#ki-064)).

### Lifecycle and sharing

- `tt_table` is a static pointer allocated with `new[]` and zero-filled by the first `Agent` constructor, and never freed ([KI-072](../known-issues.md#ki-072)).
- Every `Agent` in the process uses the same table. `tt_clear()` exists but is private, not bound and has no callers, so nothing ever clears it: entries survive across moves, games, scenes and evaluator changes ([KI-027](../known-issues.md#ki-027)).
- `tt_age` is a `uint8_t` incremented once per `get_best_move` or `run_iterative_deepening` call (wraps modulo 256). It is read only by the replacement test in `tt_store`. `tt_probe` ignores it, so stale entries from old searches are served as if current.
- Access is unsynchronised; see [Threading](#board-mutation-and-threading).

Observed (2026-11-27, Godot 4.7.2 headless): in a fresh process, `4k3/8/8/8/8/8/8/R3K3 w - - 0 1` searched with material evaluation returns `score=500` at depth 2. In another process, the same search with the NN switched on first (a `[781, 8, 1]` net, which evaluates to 0) and then switched off on the same board returned `score=0`: the depth-0 entries stored by the NN search were served to the material search.

### Where entries are stored

| Site | Depth | Flag | Move |
|---|---|---|---|
| Leaf (`depth == 0`) | 0 | `EXACT` | none |
| Interior cutoff, max branch | remaining depth | `BETA` | cutoff move |
| Interior cutoff, min branch | remaining depth | `ALPHA` | cutoff move |
| Interior normal exit, max branch | remaining depth | `ALPHA` or `EXACT` | best move |
| Interior normal exit, min branch | remaining depth | `EXACT` | best move |
| Root loop | search or iteration depth | `EXACT` | chosen move |
| Terminal node (mate, stalemate) | not stored | | |

### Replacement policy

`tt_store` overwrites the slot when any of these holds: the slot is empty (`key == 0`), the key is the same, the stored `age` differs from the current `tt_age`, or the stored depth is less than or equal to the new depth. It declines only when the key differs, the age matches and the stored depth is greater. The same-key clause means a shallower search of a position replaces a deeper entry, including its best move ([KI-026](../known-issues.md#ki-026)). Per the register, a depth-0 leaf store overwrites a deeper `ALPHA` or `BETA` entry that the probe found but that did not cut off (a deeper `EXACT` hit returns before the store), and KI-026 rates this as an efficiency issue only.

### Score storage and mate scores

`TTEntry.score` is `int16_t` and `tt_store` narrows with `static_cast`. Mate scores (`+/-(100000 - ply)`) are outside the range and wrap with the sign inverted ([KI-003](../known-issues.md#ki-003)). Values checked with a compiler probe:

| Score | Stored and read back as |
|---|---|
| 99999 | -31073 |
| 99997 | -31075 |
| 100000 | -31072 |
| -99999 | 31073 |
| -99997 | 31075 |

Verified by reading `tt_store` and `tt_probe`: the score is narrowed with `static_cast<int16_t>`, neither function takes or applies a ply (mate scores are stored ply-absolute, with no `+/-ply` correction), and an `EXACT` hit returns the narrowed value directly. The search-level consequences are as reported in [KI-003](../known-issues.md#ki-003), whose evidence is a Python replica of the TT and minimax logic that was not run on the real binary, and none of them was reproduced here:

- An `EXACT` hit on a mate-bearing node returns a value about 310 pawns in the wrong direction.
- Mate scores in `ALPHA` and `BETA` entries wrap into looser bounds, so they are useless rather than wrong-signed.
- A reused ply-absolute mate distance overstates how close the mate is, because the depth gate only admits hits stored at a shallower ply.

The warm-TT drift in step 8 of [Changing the search safely](#changing-the-search-safely) (a mate score of 99997 followed by 1000 on repeated searches of one position) is consistent with this corruption but does not isolate its cause. The root of a mate-in-1 is still found because root loops take no TT cutoffs. Ordinary centipawn scores fit in `int16_t`. Depths are narrowed to `int8_t`, so a depth above 127 would wrap (no caller approaches it: live depths are 3 and 5).

## Evaluation

### Material (default)

`Agent::evaluate_material()` sums piece values over the white piece list and subtracts the black piece list. It reads the piece lists, not the mailbox scan, so it depends on the lists being in sync with `squares[]` ([KI-022](../known-issues.md#ki-022) describes how the bound `set_piece_on_square` breaks that).

| Piece | Evaluation (centipawns) | Ordering table (MVV-LVA) |
|---|---|---|
| Pawn | 100 | 100 |
| Knight | 320 | 300 |
| Bishop | 330 | 300 |
| Rook | 500 | 500 |
| Queen | 900 | 900 |
| King | 0 | 10000 |

There is nothing else: no piece-square tables, mobility, pawn structure, king safety, tempo, mate-distance bonus, or draw scoring ([KI-070](../known-issues.md#ki-070)). Material is positive when white is ahead, regardless of who is to move.

### Neural-network branch

`Agent::evaluate(color)` uses the network only when `use_neural_network && network_initialized`. `set_use_neural_network(true)` on an `Agent` without an initialised network silently falls back to material (verified 2026-11-27: `evaluate(8)` and `evaluate(16)` both returned the material value 500 on a rook-up position). With an initialised net the branch runs `extract_features(color)` (ranks flipped when `color == COLOR_BLACK`, castling and side-to-move swapped; see [KI-030](../known-issues.md#ki-030)), then `forward_pass`, and returns `static_cast<int>(output)`.

The output layer is always a sigmoid, so the output is in `[0, 1]` and the cast gives 0 for every non-terminal position, unless the LUT sigmoid saturates to exactly `1.0` (pre-activation of 8 or more, `NeuralNet::sigmoid`), which casts to 1 ([KI-002](../known-issues.md#ki-002)). The register notes that training targets are clamped to `[0.01, 0.99]`, which keeps a trained net away from saturation. Verified 2026-11-27: with a `[781, 8, 1]` net, `evaluate(8)` and `evaluate(16)` were both 0 while `evaluate_material()` was 500. A `[781, 1]` net with all 781 weights set to 1.0 and bias 0 returned `evaluate(8) = 1` and `evaluate(16) = 1` on the start position. Searches with the NN on therefore see only forced mates and stalemate, and choose by move ordering.

### Sign conventions

| Quantity | Convention | Where |
|---|---|---|
| Search scores, TT scores | White-centric: positive favours white | `minimax_internal`, root loops |
| `evaluate_material()` and the material branch of `evaluate(color)` | White-centric; `color` is ignored | `agent.cpp` |
| NN output, and training targets from `train_on_current_position` | Side-relative (`sigmoid(cp/600)` of the viewed side's score) | [neural-network.md](./neural-network.md) |
| Mate scores | White-centric (`-100000 + ply` when white is mated) | terminal test |
| `Agent` colour arguments | 8 / 16 | `evaluate`, `get_features_for_color`, `train_on_current_position` |
| `Board` colour arguments and `get_turn()` | 0 / 1 | everything else |

The comment on `evaluate` in `agent.h` ("from the given colour's perspective") is wrong for the material branch ([KI-081](../known-issues.md#ki-081)). The two conventions meet at the leaf: `minimax_internal` calls `evaluate` with the root mover's colour, derived from `ply` parity. That is harmless for material, but a side-relative NN value for a black root would be treated as white-centric, inverting the search ([KI-028](../known-issues.md#ki-028)). Leaf TT entries also depend on the root colour, which makes the shared TT unsafe once evaluators produce colour-dependent values ([KI-027](../known-issues.md#ki-027)). Proposed: when the NN branch is repaired, convert its output to white-centric centipawns inside `evaluate` and keep TT entries evaluator-independent.

## Results

`get_best_move` and `run_iterative_deepening` return a `Dictionary`:

| Key | Type | Present | Meaning |
|---|---|---|---|
| `from` | int | Always (non-empty result) | Source square, `rank * 8 + file`, a1 = 0. |
| `to` | int | Always | Destination square. |
| `score` | int | Always | Score in centipawns, white-centric; `+/-99900` and beyond means a forced mate was found. |
| `depth` | int | `run_iterative_deepening` only | Depth of the last completed iteration. |

An empty dictionary means any of: no board, no legal move (checkmate or stalemate), or `max_depth < 1`. Callers cannot tell these apart ([KI-025](../known-issues.md#ki-025), [KI-036](../known-issues.md#ki-036)).

What is missing:

- **Promotion piece.** The search generates and scores all four promotion pieces separately, but the result carries only `from` and `to`, and scenes apply it with `Board.make_move`, which always promotes to a queen and checks neither turn nor legality. If an under-promotion is strictly best, the played position differs from the searched one ([KI-020](../known-issues.md#ki-020)). Probe (2026-11-27): `4k3/P7/8/8/8/8/8/4K3 w - - 0 1` with `run_iterative_deepening(1)` returned `{from: 48, to: 56, score: 900, depth: 1}` (a7a8) with no piece field.
- **Principal variation, node count, time, TT statistics.** None are tracked, so strength and speed cannot be measured from the result alone.

## Board mutation and threading

The search never copies the board. `Agent` keeps a raw `Board*` and calls `make_move_fast`/`unmake_move_fast` on it directly, and `Board::has_legal_moves()` (declared `const`) casts away `const` to do the same.

State that the search changes and restores: `squares[]`, side to move, castling rights, en-passant square, hash, king cache, piece-list contents. Verified 2026-11-27: `get_fen()` before and after `run_iterative_deepening(3)` and `get_best_move(3)` from the start position was identical. State the fast path never touches: halfmove and fullmove clocks, `move_history`, promotion-pending flags. The piece-list order is restored only as a set ([KI-067](../known-issues.md#ki-067)).

Implications:

- While a search runs, no other thread may call any `Board` method, including getters ([KI-071](../known-issues.md#ki-071)). The static TT has no lock either, so two `Agent`s must not search concurrently, even on separate boards.
- There is no stop flag. A running search cannot be cancelled; closing a scene joins the worker thread and blocks until the search ends ([KI-039](../known-issues.md#ki-039)).
- The live scenes stay safe only by serialising: one worker at a time, joined before the next `make_move`, training or search ([KI-071](../known-issues.md#ki-071)).
- An `Agent` does not track the lifetime of its `Board` ([KI-035](../known-issues.md#ki-035)).
- A board that has a side without a king (custom FEN) makes the search index attack tables with square 255 ([KI-015](../known-issues.md#ki-015)).
- Each `minimax_internal` frame holds a 256-entry `MoveList` (about 1.5 KB), and `has_legal_moves` allocates another transiently at every node, so unbounded recursion exhausts the stack quickly ([KI-025](../known-issues.md#ki-025)).

Scene-level handling of the worker thread is in [ui-and-scenes.md](./ui-and-scenes.md); the board-side invariants are in [board-engine.md](./board-engine.md).

## Known limits

| Limit | Effect | Register | Severity |
|---|---|---|---|
| Only stalemate is a draw | The engine cannot avoid or seek repetition, the 50-move rule or dead positions; dead-drawn lines are searched like any other. | [KI-018](../known-issues.md#ki-018) | minor |
| No quiescence | Scores swing with depth parity. Observed 2026-11-27: Kiwipete depths 1 to 4 gave 330, 10, 330, 10. Depths 5 and above also swing (see the note below the table), but there KI-004 can corrupt scores too. Inferred: the depth 1 to 4 swing is a horizon effect of searching without quiescence. | [KI-070](../known-issues.md#ki-070) | info |
| Material-only evaluation | At equal material, moves come from ordering ties. | [KI-070](../known-issues.md#ki-070) | info |
| NN evaluation is effectively constant | A trained net cannot influence play. | [KI-002](../known-issues.md#ki-002), [KI-028](../known-issues.md#ki-028) | major, minor |
| Tie order depends on the sort and the piece list | Equal-scored moves keep generation order only up to 16 moves in the shipped Linux build (the source switches to `std::sort` at 10); the result depends on earlier searches and the TT, not only on the FEN ([Ties](#ties)). | [KI-067](../known-issues.md#ki-067), [KI-070](../known-issues.md#ki-070) | info, info |
| TT bounds and mate scores | Wrong EXACT stores from the min branch; mate scores flip sign through the TT. | [KI-004](../known-issues.md#ki-004), [KI-003](../known-issues.md#ki-003) | major, major |
| Shared, never-cleared TT | Cross-agent and cross-evaluator pollution; hard-to-reproduce results. | [KI-027](../known-issues.md#ki-027) | minor |
| Under-promotion lost | Search and game can diverge. | [KI-020](../known-issues.md#ki-020) | minor |
| No time or node limit, no stop flag | Cost is set by depth alone; no cancellation. | [KI-039](../known-issues.md#ki-039) | minor |
| Unvalidated depth | `get_best_move(0)` has no depth bound and can recurse until the stack overflows; `run_iterative_deepening(0)` returns `{}`. | [KI-025](../known-issues.md#ki-025) | minor |
| Redundant terminal test | Throughput cost only, per the register; the per-node cost was derived from the call structure and not measured. | [KI-068](../known-issues.md#ki-068) | info |

Severity is copied from the register; the Severity cell lists one value per linked entry, in order.

**Reachable in live play.** Live CvC searches with `run_iterative_deepening(5)` and, by default, the material evaluation (the default model load fails, per [KI-002](../known-issues.md#ki-002) and [KI-070](../known-issues.md#ki-070)). [KI-004](../known-issues.md#ki-004) is therefore reachable today: the register says it first appears at root depth 5 for a white root and depth 4 for a black root, and that CvC's `AI_DEPTH = 5` reaches it. [KI-003](../known-issues.md#ki-003) is reachable whenever a mate-bearing `EXACT` entry is hit by transposition; the register says it is reachable only through CvC. The register's evidence for KI-004 is a Python port of the TT logic and says its effect on real move choice was not measured; KI-003's search-level evidence is likewise a Python replica, not run on the real binary. The NN rows are not reached by default CvC. PvC is blocked outright ([KI-001](../known-issues.md#ki-001)).

**Depth 5 and above.** Observed 2026-11-27 from the start position: `+100` at depth 5, `-100` at depth 6, `+100` at depth 7; Kiwipete depths 5 to 7: 230, -90, 190. These depths are inside the range where KI-004 can corrupt white-root scores, so the swings cannot be attributed to the missing quiescence alone. Depths 1 to 4 are the cleaner horizon evidence: KI-004 does not apply to a white root below depth 5, and those scores are not mate values, though whether a pruned line held a mate (KI-003) was not checked.

Observed cost (2026-11-27, Godot 4.7.2 headless, prebuilt `template_debug` library, one cold-TT run per row, wall clock from `Time.get_ticks_msec`; machine-specific, not a benchmark): start position depth 5 / 6 / 7 took about 10 / 73 / 258 ms; Kiwipete (`r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1`) depth 4 / 5 / 6 / 7 took about 10 / 54 / 203 / 1106 ms. These are whole-search timings. Unknown: the cost of evaluation relative to the rest of a node, because evaluation was not timed in isolation (`evaluate_material` is a single pass over the two piece lists), and the NN branch was not timed at all.

## Trying the search

A throwaway `extends SceneTree` script run headless with `--script` (see [testing-and-validation.md](../development/testing-and-validation.md) for the recipe). The output comments are what the probe printed on 2026-11-27 (both searches ran in one process on one `Agent`):

```gdscript
extends SceneTree

func _init():
	var board = Board.new()
	root.add_child(board)  # _ready resets the board, so set the FEN afterwards
	board.setup_board("6k1/5ppp/8/8/8/8/8/R3K3 w - - 0 1")
	var agent = Agent.new()
	agent.set_board(board)
	root.add_child(agent)
	print(agent.run_iterative_deepening(4))  # { "from": 0, "to": 56, "score": 99999, "depth": 1 }
	# mirrored position, black to move: black mates with a8a1
	board.setup_board("r3k3/8/8/8/8/8/5PPP/6K1 b - - 0 1")
	print(agent.run_iterative_deepening(4))  # { "from": 56, "to": 0, "score": -99999, "depth": 1 }
	quit()
```

The extension must be built first and the editor or process restarted after each rebuild ([build-system.md](../development/build-system.md)).

## Changing the search safely

1. **Touch every copy.** Apply the change to the max branch, the min branch and both root loops ([The four copies](#the-four-copies)), or consolidate first. Proposed: one negamax node function and one root routine would remove the duplication ([KI-069](../known-issues.md#ki-069)); do that as a separate, behaviour-preserving change.
2. **Keep the make/unmake bracket intact.** Snapshot en-passant, castling and hash before the first `make_move_fast`; every exit from the move loop, including a cutoff `return`, must call `unmake_move_fast` first. Use only fast-path `Board` members. Do not call UI-path methods (`attempt_move`, `make_move`, `get_legal_moves_for_piece`) inside the search.
3. **Keep the score convention.** Scores are white-centric `int` centipawns; white maximises. A new evaluator that is side-relative must convert inside `evaluate` ([KI-028](../known-issues.md#ki-028)).
4. **Treat the TT as shared global state.** Check the case you are changing:
   - Score range or type: the probe sign-extends `int16_t`, so larger values need a wider `TTEntry.score` first; mate scores also need ply normalisation ([KI-003](../known-issues.md#ki-003)).
   - Bound logic: keep `ALPHA` as an upper bound and `BETA` as a lower bound, as the probe assumes ([KI-004](../known-issues.md#ki-004)).
   - Evaluator or weights: the old entries stay in the table, and `tt_clear` is private and unbound ([KI-027](../known-issues.md#ki-027)).
   - `TT_SIZE`: the size comment in `agent.h` is already wrong ([KI-081](../known-issues.md#ki-081)).
   - Proposed: widen the score, add `original_beta` to the min branch, and bind a clear function that is called whenever the evaluator or weights change.
5. **Keep ordering scores in range.** Scores are `int16_t`; keep every non-TT score below `SCORE_TT_MOVE` (30000). The largest today is a queen-promotion capture, at most 28900.
6. **Do not add concurrency by accident.** Any second search thread, or any `Board` call from another thread during a search, breaks the unsynchronised TT and board ([KI-071](../known-issues.md#ki-071)). Proposed: if a stop flag is added, check it only after `unmake_move_fast`, never between make and unmake, so the board is always restored.
7. **Validate.** Move-generation changes: perft values in [testing-and-validation.md](../development/testing-and-validation.md). Search changes, with a cold TT in a fresh process:
   - The two mate-in-1 probes in [Trying the search](#trying-the-search) return `99999` (white to move) and `-99999` (black to move) at depth 1.
   - `get_fen()` is unchanged after a search.
   - The result's `to` is in `board.get_legal_moves_for_piece(result.from)` for the searched position. Run it after the search has returned: the query temporarily writes `squares[]` and restores it ([api-board.md](../reference/api-board.md)), so it must not overlap a search.
   - Proposed: also compare the score against a reference search with the TT disabled. The comparison has to reach root depth 5 for a white root (depth 4 for a black root) to exercise the min-branch flag bug, which the register says first appears there ([KI-004](../known-issues.md#ki-004)); a comparison limited to depth 3 cannot expose it.
8. **Account for non-determinism.** Because of [KI-067](../known-issues.md#ki-067) and the persistent TT, two runs from the same FEN can choose different tied moves, and a warm TT can change scores as well. Observed (2026-11-27, Godot 4.7.2 headless, prebuilt `template_debug` library): `4k3/8/8/8/8/8/8/R3K2R w KQ - 0 1` searched with `run_iterative_deepening(4)` six times in a row on one `Agent` returned `0 -> 48` score 99997 at depth 3, then `7 -> 55` score 99997 at depth 4, then `4 -> 2` score 1000 at depth 4 on each of the last four calls. A second `setup_board` of the same FEN followed by another search still returned `4 -> 2` with 1000, and so did a brand-new `Agent` on a brand-new `Board` in the same process. Inferred: the persistent state is the process-wide TT ([KI-027](../known-issues.md#ki-027)); the cause was not isolated. Proposed: run each comparison in a fresh process with a cold TT, and do not treat moves or scores from a warm TT as a stable comparison key.
9. **Rebuild, restart, update the register.** The manifest has no `reloadable` key, so restart the editor or game after every rebuild ([build-system.md](../development/build-system.md)). If a change fixes a register entry, update [known-issues.md](../known-issues.md) and the sections above.

## Related documents

- [overview.md](./overview.md) for where `Agent` sits among the layers and the runtime data flow.
- [conventions.md](../development/conventions.md) for code style and the how-to recipes.
- [troubleshooting.md](../development/troubleshooting.md) for symptom-to-fix entries.
- [glossary.md](../glossary.md) for the chess-engine terms used here.
