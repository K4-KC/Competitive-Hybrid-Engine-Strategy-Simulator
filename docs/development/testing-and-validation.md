# Testing and validation

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `board.h`, `board.cpp`, `perft_analysis.gd`, both workflow files, `README.md` and the audit harness sources; a re-run of the audit's standalone C++ harness plus one deeper perft run; headless runtime probes and both scripts in section 4 in Godot 4.7.2 (Flatpak) against a scratch copy of the project with the prebuilt Linux debug extension; a second pass re-checked the import exit codes, the depth-0 hang with its `timeout` behaviour, the scene smoke paths and the divide snippet in section 4.3 on further scratch copies; a final pass re-timed the Perft scene (eight runs in all) and each harness binary, and compared objects recompiled from the repository's `board.cpp` and `zobrist.cpp` with the harness's. **Audience:** contributors and maintainers.

## 1. State of validation

The repository has no automated tests: no test directory, runner, framework or linter config, and no workflow that checks anything on a pull request ([KI-079](../known-issues.md#ki-079)). `deploy.yml` fires only on a push that touches `C.H.E.S.S/CHANGELOGS.md` and is a release pipeline ([release-and-ci](release-and-ci.md)); `discord-commits.yml` also fires on pull request open and close, but only posts a Discord message. In the Actions history observed on 2026-11-27 no workflow had run anything but the Discord notifier (details in [release-and-ci](release-and-ci.md)). CI does not compile the extension ([KI-009](../known-issues.md#ki-009)) and runs no check on any change. Inferred: a rules, search or training regression is therefore found only by someone playing or reading.

| Subsystem | Protection today | Gap |
|---|---|---|
| Fast move pipeline (perft, search) | The Perft scene prints node counts; the script in section 4.2 compares them. Both are manual and the script is not in the repository. | Nothing runs it on a change. |
| UI/Array pipeline, undo, promotion protocol | Playing PvP by hand; the script in section 4.4 on demand. | No committed check. |
| Game end | Nothing. | Known defects and gaps: [KI-007](../known-issues.md#ki-007), [KI-017](../known-issues.md#ki-017), [KI-018](../known-issues.md#ki-018). |
| Zobrist hash, piece lists, king cache | Only the audit's one-off C++ harness (section 6). | Not reachable from GDScript (section 2.2). |
| Search (`Agent`) | Nothing. | Several known defects, section 7.4. |
| Neural net | Nothing. | Known broken paths: [KI-002](../known-issues.md#ki-002), [KI-005](../known-issues.md#ki-005), [KI-006](../known-issues.md#ki-006). |
| Scenes | Nothing. | PvC fails in `_ready` ([KI-001](../known-issues.md#ki-001)). |
| Build and export | Nothing on pull requests. | Inferred from a static trace that was never run: the release workflow fails at export ([KI-009](../known-issues.md#ki-009)). |

The README describes Perft mode as validating move generation accuracy and says Stockfish is included for perft tests. The scene compares counts with nothing and no reference engine is in the repository ([KI-057](../known-issues.md#ki-057), [KI-040](../known-issues.md#ki-040)).

**Quick path for a rules change.** The commands were run; the routine itself is a proposal, not a project policy (section 8).

1. Rebuild `template_debug` ([build-system](build-system.md)) and start a fresh Godot process. The scripts test the library in `C.H.E.S.S/bin/`, not the sources.
2. Save `perft_check.gd` (section 4.2) and `pipeline_check.gd` (section 4.4) outside the checkout, for example in `~/chess-scratch/`. Import the project once if `C.H.E.S.S/.godot/` is missing (section 4.1).
3. From the repository root run `godot --headless --path C.H.E.S.S --script ~/chess-scratch/perft_check.gd`, then the same with `pipeline_check.gd`. Both must exit 0. Section 8 lists the checks for other kinds of change.

## 2. What each existing mechanism validates

### 2.1 The Perft scene

`scenes/perft_analysis/perft_analysis.tscn` calls `board.get_perft_analysis(depth)` for depth 1 to `perft_max_depth` (exported, default 5) on a worker thread, sums the returned values and `print()`s a table. At the final depth it also prints the per-move breakdown (the divide). It repeats this at start-up and after every move or undo.

What it does not do ([KI-040](../known-issues.md#ki-040)):

- It compares nothing with expected values, so it cannot fail.
- The divide is printed only at the final depth.
- Each depth is recomputed from scratch, so "Total (Accumulated)" is a sum of separate runs (5,072,212 for the start position, which is 20 + 400 + 8,902 + 197,281 + 4,865,609).
- With the menu disabled nothing sets the `start_fen` root meta, so it analyses the start position or whatever you play by hand ([KI-043](../known-issues.md#ki-043)).
- It has no quit key ([KI-039](../known-issues.md#ki-039)).

Observed on 2026-11-27 (Godot 4.7.2, one machine, not a benchmark): over eight runs of the start-position table, depth 5 took 487 to 532 ms and the overall rate was 9.15 to 10.0 million nodes/s. `godot --headless --path C.H.E.S.S --quit-after 1 res://scenes/perft_analysis/perft_analysis.tscn` printed the complete table and exited by itself after about one second of wall-clock (0.96 to 1.05 s in three timed runs through the Flatpak wrapper), because the exit path joins the worker thread (`_exit_tree` calls `cleanup_thread`). Without `--quit-after` the scene runs until killed.

### 2.2 What GDScript can reach

Only `get_perft_analysis` is bound for perft. The attributes tests would most like to read are C++-only.

| Need | Bound? | Use |
|---|---|---|
| Perft count or divide | `get_perft_analysis(depth)` yes; `count_all_moves` no | Sum the dictionary values (section 5). |
| Root legal moves, fast pipeline | via `get_perft_analysis(1)` keys | Keys are `e2e4`, `e7e8q`. |
| Legal moves, UI pipeline | `get_all_possible_moves(color)`, `get_legal_moves_for_piece(square)` | Colour is 0/1 ([KI-024](../known-issues.md#ki-024)); query only the side to move ([KI-019](../known-issues.md#ki-019)). |
| Zobrist hash, piece lists, king cache | No (`get_hash` and the list getters are C++-only) | Cannot be asserted from a script. |
| Load a position | `setup_board(fen)` | Never `set_piece_on_square` ([KI-022](../known-issues.md#ki-022)). |
| Game result | `get_game_result()` (0 ongoing, 1 white, 2 black, 3 draw), `is_checkmate`, `is_stalemate`, `is_check`, `is_game_over` | |
| Apply a move | `attempt_move` (0, 1, 2) then `commit_promotion` on 2 | `make_move` skips the legality, turn and `promotion_pending` checks (it only bounds-checks the squares and needs a non-empty source) and queens any pawn reaching the last rank ([KI-065](../known-issues.md#ki-065)). |

Signatures and return values are in [api-board](../reference/api-board.md). A `Board` that is never added to the tree keeps what `setup_board` gives it. Adding it to the tree runs `_ready`, which resets to the start position, so call `setup_board` after `add_child` ([KI-066](../known-issues.md#ki-066)).

### 2.3 What perft validates and what it does not

A matching count validates the path `generate_all_pseudo_legal` -> `make_move_fast` -> own-king attack test -> `unmake_move_fast` (see [board-engine](../architecture/board-engine.md)): pseudo-legal generation per piece, castling conditions (empty squares, not out of or through check), en passant, the four promotion pieces with and without capture, and check legality. It also validates that `unmake_move_fast` restores the squares, castling rights, en passant square and side to move well enough that every later node generates and counts correctly. It does not check piece-list order, which swap-remove changes on every make and unmake ([KI-067](../known-issues.md#ki-067)), or the hash (below).

It does not validate:

- **The UI/Array pipeline.** `add_*_moves`, `can_castle_*`, `would_be_in_check_after_move`, `make_move_internal`, `revert_move_internal`, `attempt_move` and `commit_promotion` are never run. A bug there passes perft.
- **Clocks and history.** `make_move_fast` touches neither the halfmove/fullmove clocks nor `move_history`.
- **Game end.** `is_checkmate`, `is_stalemate`, `is_game_over` and `get_game_result` are not called.
- **Incremental Zobrist hashing.** Perft snapshots `current_hash` before a move and the unmake call writes the snapshot back, so an error in the incremental hash updates is invisible to it.
- **FEN output.** Perft never calls `generate_fen`. The script in section 4.2 calls `get_fen()` (which returns `generate_fen()`) on its six positions, but a difference from the input FEN only prints a `NOTE` line and does not change the exit status; the script fails only if the FEN changes across perft, so wrong but stable `generate_fen` output still exits 0. Do not count it as validation of FEN output.
- **Inconsistent input.** Castling rights that do not match the placement, king-less boards, bad en passant squares ([KI-013](../known-issues.md#ki-013), [KI-014](../known-issues.md#ki-014), [KI-015](../known-issues.md#ki-015)).
- **Search, evaluation and the network.**

Totals can also hide compensating errors. The divide localises a mismatch only when compared with a reference engine's divide for the same position; none is in the repository.

### 2.4 UI legality and game end

Nothing automated covers either. PvP uses `get_legal_moves_for_piece` for highlights and `attempt_move`; it prints the game result and stops nothing ([KI-007](../known-issues.md#ki-007)). On legal positions the two pipelines agree ([KI-063](../known-issues.md#ki-063)); on inconsistent FENs they diverge ([KI-013](../known-issues.md#ki-013)). The script in section 4.4 compares them through the bound API and also compares `is_checkmate` / `is_stalemate` with the empty legal set at every game end it reaches. Repetition and insufficient material are not implemented ([KI-018](../known-issues.md#ki-018)); the 50-move clock exists but wraps at 256 ([KI-017](../known-issues.md#ki-017)). No committed check covers any of the three.

## 3. Perft reference values

The repository holds no reference engine and no table of expected counts, so the counts below were not produced or checked here against one. Verified: this engine's perft totals equal every count listed (the audit's standalone harness for every cell, and the script in section 4.2 inside Godot for the plain values). Inferred from memory, not checkable offline: that the six positions are the Chess Programming Wiki's perft positions 1 to 6 (start and kiwipete being 1 and 2) and that the counts, including the d5/d6 values marked †, are the values published there. [KI-063](../known-issues.md#ki-063) states that the totals match published values, and its verification note says the verifier could not re-run the harness and that the quoted counts are the standard published values.

| Name | FEN | Notes from the FEN |
|---|---|---|
| start | `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1` | No castling and no promotion occur within five plies, so it never exercises them. |
| kiwipete | `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1` | All four castling rights, dense middlegame. |
| pos3 | `8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - - 0 1` | Endgame; after black c7-c5, an en passant capture on c6 would expose the white king on a5 to the rook on h5. |
| pos4 | `r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1` | Black castling rights only; pawns on a7 and b2 near promotion. |
| pos5 | `rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ - 1 8` | White pawn on d7 can promote by capture; the black knight on f2 attacks the queen on d1 and the rook on h1. |
| pos6 | `r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - - 0 10` | No castling rights, symmetric middlegame. |

| Name | d1 | d2 | d3 | d4 | d5 | d6 |
|---|---:|---:|---:|---:|---:|---:|
| start | 20 | 400 | 8,902 | 197,281 | 4,865,609 | 119,060,324 † |
| kiwipete | 48 | 2,039 | 97,862 | 4,085,603 | 193,690,690 † | |
| pos3 | 14 | 191 | 2,812 | 43,238 | 674,624 | 11,030,083 † |
| pos4 | 6 | 264 | 9,467 | 422,333 | 15,833,292 † | |
| pos5 | 44 | 1,486 | 62,379 | 2,103,487 | 89,941,194 † | |
| pos6 | 46 | 2,079 | 89,890 | 3,894,594 | 164,075,551 † | |

Plain values are the depths the audit's standalone harness checked and that the script in section 4.2 checks inside Godot. Values marked † were observed once on 2026-11-27 with the standalone harness only (all six matched, 63.7 s wall-clock in total on one machine; the compiler flags were not recorded); they are not in the script and were not run in Godot. Proposed: keep them out of any default test run; kiwipete d5 alone is 193.7 million nodes.

## 4. Headless recipes

Both scripts were run on 2026-11-27 with Godot 4.7.2. The CI version is 4.5 ([KI-050](../known-issues.md#ki-050)); the scripts were not run on it. Windows and macOS were not tried.

### 4.1 Prerequisites

1. **The extension must be built** and present in `C.H.E.S.S/bin/` under the name the manifest lists. A Godot editor binary loads the `linux.debug` entry, `libkCC_modules.linux.template_debug.x86_64.so`. The scripts test that binary, not the sources: after any change under `C.H.E.S.S/modules/`, rebuild `template_debug` first and start a fresh Godot process, because the manifest has no `reloadable` key and a running process keeps the library it loaded ([LOD-06](troubleshooting.md#lod-06)). A stale build gives a false pass. Observed: with that file removed Godot logged `GDExtension dynamic library not found: 'res://bin/gdexample.gdextension'` and the script failed to load; removing the `template_release` file changed nothing. Build steps are in [getting-started](getting-started.md) and [build-system](build-system.md).
2. **A one-time import** so `C.H.E.S.S/.godot/extension_list.cfg` exists (gitignored): `godot --headless --path C.H.E.S.S --editor --quit`. Observed on fresh copies without `.godot`: without the import the script fails to parse (`Identifier "Board" not declared in the current scope`, exit 1). On fresh copies the first import run completed the import and then aborted with exit code 134, and a second run exited 0 (re-checked on 2026-11-27 on a further fresh copy; [LOD-07](troubleshooting.md#lod-07) records the outcome). The cause was not investigated. `deploy.yml` names its import step "(Ignore Crash)" and appends `|| true`. Proposed: do not use the exit status. Check that `extension_list.cfg` exists, which shows only that the import ran, and that the log has no `dynamic library not found` line ([getting-started](getting-started.md#4-import-the-project) has the full checks).
3. **Scripts outside `C.H.E.S.S/` load fine.** Proposed: keep them there, outside the checkout. A script under the project folder is a project resource, and the export presets (`export_filter="all_resources"`, empty `exclude_filter`) do not exclude it; Inferred: it would be packed into exported builds. A folder such as `scratch/` in the repository root is untracked but not gitignored (`git check-ignore` reports nothing for it), so a script saved there shows up in `git status` and can be committed by accident. Use a directory outside the checkout, for example `~/chess-scratch/`, or list the folder in the repository's local exclude file (`git rev-parse --git-path info/exclude` prints its path). A relative `--script` path is resolved against the project directory (observed), so prefer an absolute path.
4. **`godot` is your Godot 4 executable on `PATH`,** and the commands in this section run from the repository root. The audit host runs the Flatpak build, which sees only directories it has been granted: `flatpak run --filesystem=<dir> org.godotengine.Godot ...`, with scripts under your home directory (observed; [getting-started](getting-started.md) has the details).

### 4.2 `perft_check.gd`

Checks the six positions to the depths in section 3 that are not marked † through `get_perft_analysis`, checks that perft leaves the FEN unchanged, prints one line per case and exits 1 on any mismatch.

```gdscript
extends SceneTree

# Perft regression check for the fast move pipeline (Board.get_perft_analysis).
# Prints one line per (position, depth) and exits non-zero on any mismatch.

const CASES := [
	{
		"name": "start",
		"fen": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
		"counts": [20, 400, 8902, 197281, 4865609],
	},
	{
		"name": "kiwipete",
		"fen": "r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1",
		"counts": [48, 2039, 97862, 4085603],
	},
	{
		"name": "pos3",
		"fen": "8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - - 0 1",
		"counts": [14, 191, 2812, 43238, 674624],
	},
	{
		"name": "pos4",
		"fen": "r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1",
		"counts": [6, 264, 9467, 422333],
	},
	{
		"name": "pos5",
		"fen": "rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ - 1 8",
		"counts": [44, 1486, 62379, 2103487],
	},
	{
		"name": "pos6",
		"fen": "r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - - 0 10",
		"counts": [46, 2079, 89890, 3894594],
	},
]

func _init() -> void:
	var failures := 0
	var started := Time.get_ticks_msec()
	for c in CASES:
		# A Board that is never added to the tree keeps what setup_board gives it.
		var board := Board.new()
		board.setup_board(c["fen"])
		var fen_before: String = board.get_fen()
		if fen_before != c["fen"]:
			print("NOTE %s: get_fen() gives '%s'" % [c["name"], fen_before])
		var counts: Array = c["counts"]
		for i in counts.size():
			var depth: int = i + 1  # never pass 0: get_perft_analysis(0) does not return
			var t0 := Time.get_ticks_msec()
			var divide: Dictionary = board.get_perft_analysis(depth)
			var got: int = 0
			for move_key in divide:
				got += divide[move_key]
			var ok: bool = got == counts[i]
			if not ok:
				failures += 1
			print("%-8s d%d  got %10d  want %10d  %s  (%d ms)" % [
				c["name"], depth, got, counts[i], "ok" if ok else "MISMATCH",
				Time.get_ticks_msec() - t0])
		# Perft must leave the position untouched.
		if board.get_fen() != fen_before:
			failures += 1
			print("FAIL %s: FEN changed across perft: '%s'" % [c["name"], board.get_fen()])
		board.free()
	print("perft_check: %d failure(s), %d ms total" % [failures, Time.get_ticks_msec() - started])
	quit(1 if failures > 0 else 0)
```

Run it from the repository root:

```bash
godot --headless --path C.H.E.S.S --script /absolute/path/to/perft_check.gd
echo $?
```

Observed output (single run; about 16.6 million leaf nodes counted over all depths; wall-clock 2.2 s including engine start-up, 1,755 ms measured inside the script):

```text
start    d1  got         20  want         20  ok  (0 ms)
start    d2  got        400  want        400  ok  (0 ms)
start    d3  got       8902  want       8902  ok  (1 ms)
start    d4  got     197281  want     197281  ok  (21 ms)
start    d5  got    4865609  want    4865609  ok  (521 ms)
kiwipete d1  got         48  want         48  ok  (0 ms)
kiwipete d2  got       2039  want       2039  ok  (0 ms)
kiwipete d3  got      97862  want      97862  ok  (11 ms)
kiwipete d4  got    4085603  want    4085603  ok  (466 ms)
pos3     d1  got         14  want         14  ok  (0 ms)
pos3     d2  got        191  want        191  ok  (0 ms)
pos3     d3  got       2812  want       2812  ok  (0 ms)
pos3     d4  got      43238  want      43238  ok  (5 ms)
pos3     d5  got     674624  want     674624  ok  (71 ms)
pos4     d1  got          6  want          6  ok  (0 ms)
pos4     d2  got        264  want        264  ok  (0 ms)
pos4     d3  got       9467  want       9467  ok  (1 ms)
pos4     d4  got     422333  want     422333  ok  (50 ms)
pos5     d1  got         44  want         44  ok  (0 ms)
pos5     d2  got       1486  want       1486  ok  (0 ms)
pos5     d3  got      62379  want      62379  ok  (8 ms)
pos5     d4  got    2103487  want    2103487  ok  (218 ms)
pos6     d1  got         46  want         46  ok  (0 ms)
pos6     d2  got       2079  want       2079  ok  (0 ms)
pos6     d3  got      89890  want      89890  ok  (9 ms)
pos6     d4  got    3894594  want    3894594  ok  (371 ms)
perft_check: 0 failure(s), 1755 ms total
```

Exit status: 0 on this run. With one expected count altered (pos6 d3 set to 89,891) the script printed `MISMATCH` for that line and exited 1. A parse failure (extension not loaded) also exits 1, with no `perft_check:` line. A `NOTE` line means `get_fen()` did not reproduce the input text. One cause is `setup_board` rejecting the FEN and silently loading the start position ([KI-014](../known-issues.md#ki-014)); another is a non-canonical FEN string. None of the six positions triggered it. Timings are one observation on one machine.

### 4.3 Reading a failure

As general perft practice (not specific to this code): a mismatch at depth 1 or 2 usually points at move generation, and one that first appears at depth 3 or more at state handled by make/unmake (castling rights, the en passant square, rook captures). To find the offending move you need a divide from a reference engine for the same FEN. The repository has no reference engine and the README's Stockfish section is stale ([KI-057](../known-issues.md#ki-057)). Proposed: use any external engine or perft tool that prints per-move counts for the FEN. Unknown here: Stockfish's `go perft <depth>` is recalled to print one `move: count` line per root move, but it was not run and no Stockfish was available to check. Print this engine's divide in the same shape from a SceneTree script, after `setup_board`, and diff the two sorted lists:

```gdscript
var divide: Dictionary = board.get_perft_analysis(depth)
var keys := divide.keys()
keys.sort()
for k in keys:
	print("%s: %d" % [k, divide[k]])
```

The snippet was run on the start position at depth 2 and printed `a2a3: 20`, `a2a4: 20`, `b1a3: 20` and so on, one line per root move. Repeat on the FEN after the first root move whose count differs, with `depth - 1`. A rule fix must go into both pipelines ([KI-063](../known-issues.md#ki-063)), so run the script in the next section as well.

### 4.4 `pipeline_check.gd`

Plays seeded random games through the bound API. Before every move it compares the UI/Array pipeline's legal moves (`get_all_possible_moves`) with the fast pipeline's (`get_perft_analysis(1)` keys with the promotion suffix dropped). At each game end it checks `is_check` / `is_checkmate` / `is_stalemate` against the empty move set, and it finally undoes the whole game with `revert_move`, comparing FENs ply by ply.

```gdscript
extends SceneTree

# Differential check of the two move pipelines through the bound API only.
#   UI/Array path : Board.get_all_possible_moves(turn)
#   fast path     : Board.get_perft_analysis(1)   (keys are "e2e4", "g7g8q", ...)
# Plays seeded random games with attempt_move/commit_promotion, compares both
# legal-move sets before every move, checks the game-end predicates when the
# set is empty, then undoes the whole game with revert_move and compares FENs.

const FENS := [
	"rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
	"r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1",
	"8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - - 0 1",
	"r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1",
	"rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ - 1 8",
	"r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - - 0 10",
]
const GAMES := 120
const MAX_PLIES := 120
const SEED := 12345

var failures := 0
var castles := 0
var en_passants := 0
var promotions := 0

func ui_moves(board: Board, turn: int) -> Array:
	var seen := {}
	for m in board.get_all_possible_moves(turn):
		seen[board.square_to_algebraic(m["from"]) + board.square_to_algebraic(m["to"])] = true
	var keys := seen.keys()
	keys.sort()
	return keys

func fast_moves(board: Board) -> Array:
	var seen := {}
	for key in board.get_perft_analysis(1):
		seen[String(key).substr(0, 4)] = true  # drop the promotion suffix
	var keys := seen.keys()
	keys.sort()
	return keys

func fail(msg: String) -> void:
	failures += 1
	print("FAIL: " + msg)

func _init() -> void:
	var rng := RandomNumberGenerator.new()
	rng.seed = SEED
	var plies := 0
	var started := Time.get_ticks_msec()
	for g in GAMES:
		var board := Board.new()
		board.setup_board(FENS[g % FENS.size()])
		var fens: Array = [board.get_fen()]
		for ply in MAX_PLIES:
			var turn: int = board.get_turn()
			var ui := ui_moves(board, turn)
			var fast := fast_moves(board)
			if ui != fast:
				fail("legal sets differ at %s\n  ui:   %s\n  fast: %s" % [board.get_fen(), ui, fast])
				break
			if ui.is_empty():
				var in_check: bool = board.is_check(turn)
				if in_check != board.is_checkmate(turn) or (not in_check) != board.is_stalemate(turn):
					fail("game-end predicates disagree at " + board.get_fen())
				break
			if board.get_game_result() != 0:
				break  # 50-move draw
			var all: Array = board.get_all_possible_moves(turn)
			var pick: Dictionary = all[rng.randi_range(0, all.size() - 1)]
			var kind: int = board.get_piece_on_square(pick["from"]) & 7
			if kind == 6 and absi(pick["to"] - pick["from"]) == 2:
				castles += 1
			elif kind == 1 and pick["to"] % 8 != pick["from"] % 8 and board.get_piece_on_square(pick["to"]) == 0:
				en_passants += 1
			var result: int = board.attempt_move(pick["from"], pick["to"])
			if result == 2:
				promotions += 1
				board.commit_promotion(["q", "r", "b", "n"][rng.randi_range(0, 3)])
			elif result != 1:
				fail("attempt_move rejected its own legal move at " + board.get_fen())
				break
			plies += 1
			fens.append(board.get_fen())
		for i in range(fens.size() - 1, 0, -1):
			board.revert_move()
			if board.get_fen() != fens[i - 1]:
				fail("revert_move mismatch: got %s want %s" % [board.get_fen(), fens[i - 1]])
				break
		board.free()
	print("covered: %d castles, %d en passants, %d promotions" % [castles, en_passants, promotions])
	print("pipeline_check: %d games, %d plies, %d failure(s), %d ms" % [
		GAMES, plies, failures, Time.get_ticks_msec() - started])
	quit(1 if failures > 0 else 0)
```

Observed output (exit 0):

```text
covered: 17 castles, 1 en passants, 106 promotions
pipeline_check: 120 games, 14150 plies, 0 failure(s), 2691 ms
```

Notes on what this does and does not show:

- **Coverage is thin for en passant.** 120 games reached one en passant capture. With `GAMES` set to 600 the run took 14.4 s and covered 67 castles, 9 en passants and 482 promotions over 69,787 plies, again with 0 failures. The counts come from Godot 4.7.2's seeded generator and may differ on another version. Proposed: cover rare rules with targeted positions (section 7.2) rather than longer random runs. Inferred from the two runs above (9 en passants in 600 games against 1 in 120), not measured further.
- **It can fail.** Fed the FEN `4k3/8/8/8/8/8/8/3K3R w K - 0 1` (a king on d1 holding a kingside right, [KI-013](../known-issues.md#ki-013)) in place of the six, the script printed `FAIL: legal sets differ` with `d1f1` only in the UI list and exited 1.
- **It sees legal move sets and `revert_move` only.** Hash, piece-list and king-cache consistency are not visible through the bound API. A stale piece list would show up only indirectly, as a difference between the two sets.
- **It queries only the side to move**, because the UI path emits phantom en passant moves for the other side ([KI-019](../known-issues.md#ki-019)), and it always calls `commit_promotion` after a result of 2 ([KI-016](../known-issues.md#ki-016)).

## 5. Depth 0 and the bound perft API

Use `get_perft_analysis(depth)` with `depth >= 1`. It returns a Dictionary from each legal root move (`from` + `to` + a promotion letter for promotions) to the number of leaf nodes `depth - 1` plies below it; the values sum to the perft count. At `depth` 1 every value is 1, so `get_perft_analysis(1).size()` is the number of legal moves in the fast pipeline.

Never pass 0. `get_perft_analysis` calls `count_all_moves(depth - 1)`, and with a `uint8_t` depth of 0 the expression wraps to 255, so the call never returns ([KI-021](../known-issues.md#ki-021)). Observed on 2026-11-27: on the start position a call with 0 was still running at about 98 % CPU ten seconds in, when it was killed. Because bound parameters are `uint8_t`, integer arguments wrap modulo 256: 256 behaves like 0, and a negative depth is reduced the same way (-1 becomes 255, -256 becomes 0) ([KI-023](../known-issues.md#ki-023)). `count_all_moves(0)` does return 1, but it is not bound.

If you probe depth 0 deliberately, expect to end the engine process yourself. With the Flatpak build, `timeout 8 flatpak run ...` ended only the `flatpak run` wrapper (exit status 124) and the sandboxed `godot-bin` kept running at about 98 % CPU (observed on 2026-11-27). Proposed cleanup: find the process by its script name with `pgrep -af 'godot-bin.*<script name>'`, then `kill <pid>`. Avoid `pkill -f godot-bin`, which also ends any editor you have open.

Perft on the worker thread follows the project's thread rule: while a worker owns the `Board`, the main thread must not call any `Board` method ([ui-and-scenes](../architecture/ui-and-scenes.md)). The headless scripts here are single-threaded.

## 6. What the audit did once (not committed)

The audit that produced the [register](../known-issues.md) ran a standalone C++ harness outside the repository. It is evidence, not a test: it lives only in the audit's scratch directory, and this document does not commit it. What it was:

- `board.cpp` and `zobrist.cpp` compiled against hand-written stub godot-cpp headers, with `private` and `protected` redefined as `public` (in the harness header `h.hpp`) to read internals. The register says the two sources were unmodified. A check on 2026-11-27 supports that for one object set: compiling the current `board.cpp` and `zobrist.cpp` with `g++ -std=c++17 -O2 -DNDEBUG` against the stub headers gave object files byte-identical to the harness's `board_fast.o` and `zobrist_fast.o`. The harness binaries do not record which object set each linked, and the flags of the other object sets were not recorded, so Unknown for those. `Array`, `Dictionary` and `String` behave as the stubs do, not as the engine's, so the UI/Array pipeline's container use is not covered ([KI-063](../known-issues.md#ki-063)).
- The same six positions as section 3 and the same counts (start d1-5, kiwipete d1-4, pos3 d1-5, pos4-6 d1-4), plus a post-perft invariant check.
- Random-game fuzz, 600 games with a fixed seed (12345), cycling the six positions. Per game, a fast-pipeline walk and a UI-pipeline walk (`attempt_move`, random promotion piece). After every ply it recomputed the Zobrist hash and compared it with `current_hash`, compared both piece lists with a scan of `squares[]`, and compared the king caches. Unmaking the whole fast walk had to restore a snapshot of the board fields; the piece lists in the snapshot and in the scan are compared as sorted sets, so order is not checked ([KI-067](../known-issues.md#ki-067)). In the UI walk it also compared the UI and fast legal sets, `has_legal_moves`, the checkmate and stalemate predicates, and the hash of a board re-parsed from the FEN; finally it reverted every move and compared FENs and hashes.
- A tree walk comparing legal sets and invariants at every node of a shallow tree: 3 plies from the start position, 2 plies from each other position.

Result as recorded in [KI-063](../known-issues.md#ki-063): 117,068 plies over both walks, hash, piece lists, king caches and make/unmake/revert state consistent, and the UI and fast legal sets equal at every perft node. A re-run of the harness binaries on 2026-11-27 again found no inconsistency, no legal-set divergence and no `revert_move` mismatch. Timed separately, the perft binary took 1.7 s, each of the two walk binaries about 3 s and the tree binary 0.4 s; all four in sequence took about 8 s. The walk and tree details above come from the harness source and that re-run, not from the register.

The register attributes the evidence for [KI-013](../known-issues.md#ki-013), [KI-015](../known-issues.md#ki-015), [KI-017](../known-issues.md#ki-017), [KI-018](../known-issues.md#ki-018) and [KI-022](../known-issues.md#ki-022) to a "finder harness" and does not say how it was built. Inferred: the same stub-header approach, because the audit's probe programs include the same `h.hpp` and contain the matching positions for KI-013, KI-015, KI-022 and the FEN-clock truncation half of KI-017; the K-versus-K and clock-wrap runs for KI-018 and KI-017 are not in the audit's scratch directory. Limits: six legal positions only, one seed, no search, evaluation, network or scenes.

The standalone route is not a good basis for a committed test. Linked against the real godot-cpp, `Board` cannot be constructed outside a running engine: godot-cpp 4.5's `Wrapped` constructor calls the engine's `classdb_construct_object2` through an interface function pointer. Inferred: that pointer exists only once the engine has loaded the library, which is why the audit used stubs.

## 7. Proposed test strategy

Everything in this section is a proposal. Nothing here exists in the repository, and the decisions belong to the maintainers ([roadmap](../roadmap.md) for sequencing).

### 7.1 Principles

- **Plain SceneTree scripts first.** Both scripts above need no framework and exit non-zero on failure. Add a framework only if the suite outgrows them. Note that `C.H.E.S.S/addons/` is gitignored, so an addon framework could not live there without changing `.gitignore`.
- **Run inside Godot with the real extension.** It exercises the `Array`/`Dictionary` paths the stub harness cannot, at the cost of the C++-only state in section 2.2.
- **Deterministic and quick by default.** A default run under about ten seconds on a development machine (the two scripts above took about 4.5 s of script time here), with deeper runs behind an explicit flag.
- **Test the side to move, legal FENs, depth at least 1.** Inputs outside that hit known hazards ([KI-014](../known-issues.md#ki-014), [KI-019](../known-issues.md#ki-019), [KI-021](../known-issues.md#ki-021), [KI-025](../known-issues.md#ki-025)).
- **A failing known issue is recorded, not hidden.** Where current behaviour is wrong, pin it in an expected-failure list that names the KI id, so fixing it flips the test.

### 7.2 Layers

| # | Layer | Content | Needs a C++ change? | Status of the ingredients |
|---|---|---|---|---|
| 1 | Perft | `perft_check.gd` as in section 4.2, plus an opt-in deep flag for the † counts. | No | Exists as a recipe; verified. |
| 2 | Rule-position suite | A table of FEN, action, expectation (below). | No | Expectations observed today; not committed. |
| 3 | Pipeline differential and invariant fuzz | `pipeline_check.gd` as in section 4.4; a hash, piece-list and king-cache check needs a new binding (7.3). | Differential part: no. Invariant check: yes (a new binding and a rebuild). | Script exists as a recipe; the binding does not. |
| 4 | Search sanity | Mate-in-N, board restored after search, legal move returned (7.4). | No | One probe run. |
| 5 | Network round trip | Initialise, save, load, compare predictions (7.5). | No | One probe run. |
| 6 | Scene smoke | Headless run of each scene for a few frames, output scanned (7.6). | No | One probe run. |
| 7 | CI | A pull-request workflow running 1 to 6 (7.7). | No, but the job must build the extension. | Not started. |

Proposed first step: commit the two scripts from sections 4.2 and 4.4 under `tests/` (7.8) with a runner. That needs no C++ change and no fix for [KI-009](../known-issues.md#ki-009). Effort estimates for any layer: Unknown.

Rule-position suite examples. Every expectation was observed on 2026-11-27 (Godot 4.7.2); all are API-level and need no scene.

| Case | FEN | Expectation |
|---|---|---|
| Checkmate | `rnb1kbnr/pppp1ppp/8/4p3/6Pq/5P2/PPPPP2P/RNBQKBNR w KQkq - 1 3` | `get_game_result()` is 2, `is_checkmate(0)` true, no legal moves. |
| Stalemate | `7k/5Q2/6K1/8/8/8/8/8 b - - 0 1` | Result 3, `is_stalemate(1)` true, `is_checkmate(1)` false. |
| Castling through check | `5r2/8/8/8/8/8/8/R3K2R w KQ - 0 1` | `e1g1` absent, `e1c1` present. |
| En passant | `rnbqkbnr/ppp1pppp/8/8/3pP3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 3` | `d4e3` present. |
| En passant exposing the king | `8/8/8/KPp4r/8/8/8/7k w - c6 0 1` | `b5c6` absent (4 legal moves). |
| Promotion protocol | `7k/P7/8/8/8/8/8/K7 w - - 0 1` | `attempt_move(48, 56)` returns 2 and the board is unchanged; `commit_promotion("n")` puts a white knight (value 10) on a8, FEN `N6k/8/8/8/8/8/8/K7 b - - 0 1`, `get_moves()` is `["a7a8n"]`; `revert_move()` restores the start FEN. |
| Rook capture clears the right | `r3k2r/8/8/8/8/8/6b1/R3K2R b KQkq - 0 1`, then `attempt_move(14, 7)` | FEN `r3k2r/8/8/8/8/8/8/R3K2b w Qkq - 0 2`. |
| 50-move boundary | `4k3/8/8/8/8/8/8/R3K3 w - - 99 100`, then `... - 100 100` | Result 0, then 3 (`is_game_over()` true). |
| Known gap, expected failure | `4k3/8/8/8/8/8/8/4K3 w - - 0 1` | Result 0 today although the position is dead drawn ([KI-018](../known-issues.md#ki-018)); the test should flip when insufficient material is added. |

### 7.3 Invariant fuzz for hash and piece lists

The audit harness checked hash, piece lists and king caches after every ply, and it is the only layer that could catch an incremental hash error. From GDScript those fields are unreachable. Two options:

- **Bind one diagnostic method** on `Board` that recomputes the hash, rescans `squares[]` against the piece lists and king caches, and returns a string describing any mismatch (empty when consistent). `pipeline_check.gd` would call it after every ply. Cost: a new public method (documented in [api-board](../reference/api-board.md)), a rebuild and an editor restart; the rules stay in one place.
- **Keep a stub-header C++ harness** under `tests/`. Cost: the stubs and the `private` redefinition must be maintained, and it still cannot run containers as the engine does.

Proposed: the first. Unknown: how much of the existing harness could be reused as the body of that method.

### 7.4 Search sanity

Candidates, each in a fresh process because the transposition table is process-wide, never cleared and shared by every `Agent` ([KI-027](../known-issues.md#ki-027)):

- **Mate in N.** One probe on 2026-11-27, in a fresh process: with `Agent.new()` and `set_board(board)` on `6k1/5ppp/8/8/8/8/8/R3K3 w - - 0 1`, `get_best_move(1)`, `(2)` and `(3)` each returned `a1a8` with score 99999. Mate-in-2 and mate-in-3 positions are untested; Unknown whether the search finds them at the depth stated. Check any mate score carefully: transposition-table mate scores are corrupted when stored ([KI-003](../known-issues.md#ki-003)), and a table flag error first appears at depth 5 for a white root ([KI-004](../known-issues.md#ki-004)).
- **Board restored.** After a search the FEN must equal the FEN before it (in the probe it did). Search mutates the shared board in place ([KI-071](../known-issues.md#ki-071)).
- **Legal move.** The returned `{from, to}` must appear in `get_all_possible_moves`.
- **What not to assert.** Specific quiet moves (ties follow generation order, [KI-067](../known-issues.md#ki-067)); a promotion piece (the result carries none, [KI-020](../known-issues.md#ki-020)); anything with the network enabled, whose output is effectively constant 0 ([KI-002](../known-issues.md#ki-002)). Never call with depth below 1 ([KI-025](../known-issues.md#ki-025)).

Detail on search and scoring is in [search-and-evaluation](../architecture/search-and-evaluation.md).

### 7.5 Network round trip

Probe run on 2026-11-27: `initialize_neural_network([4, 3, 1], "relu")`, `predict([0.1, 0.2, 0.3, 0.4])` gave 0.49462777376175; `save_network("zz_roundtrip")` returned true; a second net initialised with the same sizes and then `load_network("zz_roundtrip")` returned true and predicted the identical value; a third freshly initialised net predicted a different one. The file was 124 bytes.

Constraints a test must respect:

- **Initialise before loading,** with identical sizes: `load_network` allocates only some buffers ([KI-005](../known-issues.md#ki-005)), and initialising afterwards re-randomises the weights.
- **Pass a bare name.** `save_network` writes `res://models/<name>.nn` and creates `models/` if absent; a path is doubled ([KI-006](../known-issues.md#ki-006)).
- **Clean up.** `models/` is not gitignored ([KI-074](../known-issues.md#ki-074)). The probe removed its file with `DirAccess.remove_absolute("res://models/zz_roundtrip.nn")`, and the empty directory stayed.
- **Do not test malformed files yet.** A zero-layer header aborts the process ([KI-032](../known-issues.md#ki-032)).

See [neural-network](../architecture/neural-network.md) and [api-agent-and-nn](../reference/api-agent-and-nn.md).

### 7.6 Scene smoke tests

`godot --headless --path C.H.E.S.S --quit-after 30 res://scenes/<scene>/<scene>.tscn` exits by itself, with `<scene>` one of `player_vs_player`, `player_vs_computer`, `computer_vs_computer`, `perft_analysis` or `main`; each scene sits in a folder of its own name (for example `res://scenes/main/main.tscn`). Observed on 2026-11-27: all five scenes exited with status 0. Without the folder, `res://scenes/main.tscn` printed `ERROR: Cannot open file 'res://scenes/main.tscn'` and exited 1. The exit status is not enough: PvC logged `SCRIPT ERROR: Invalid call. Nonexistent function 'set_board' in base 'NeuralNet'` ([KI-001](../known-issues.md#ki-001)) and still exited 0. CvC reported two failed model loads as plain `Error: Cannot open file ...` lines, not engine errors, because the C++ layer prints instead of raising ([KI-036](../known-issues.md#ki-036), [KI-006](../known-issues.md#ki-006)).

Proposed: capture the output and fail on `SCRIPT ERROR`, `ERROR:` or `Error:`, with an allow-list that names each known line by KI id. Today PvC would fail and CvC would need the allow-list entry. A smoke test that plays a PvP move would also log two engine errors per move ([KI-042](../known-issues.md#ki-042)); not run here. Scene behaviour beyond start-up (clicks, promotion picker, undo) has no headless driver; Unknown what that would take. The scenes are described in [ui-and-scenes](../architecture/ui-and-scenes.md).

### 7.7 CI integration

A new workflow, separate from `deploy.yml`, triggered on `pull_request` and pushes to the default branch. It must not list `C.H.E.S.S/CHANGELOGS.md` as a path and no step may edit that file: a push touching it starts the release pipeline on any branch ([KI-010](../known-issues.md#ki-010)). Steps:

1. Check out; clone godot-cpp on branch `4.5` at the repository root (it is gitignored); `pip install -r requirements.txt`.
2. `scons platform=linux target=template_debug -j$(nproc)`. Call scons directly, not the wrapper scripts ([KI-008](../known-issues.md#ki-008), [KI-054](../known-issues.md#ki-054)). The output name must match the manifest ([KI-078](../known-issues.md#ki-078)); see [build-system](build-system.md).
3. Install a Godot binary and run the import (section 4.1), tolerating its exit status and asserting that `extension_list.cfg` exists and that the log has no `dynamic library not found` line.
4. Run the layer 1 to 5 scripts and fail on a non-zero exit, then the layer 6 smoke scan.

Open decisions: which Godot version to pin (CI uses 4.5, the project is saved by 4.7, the scripts here ran on 4.7.2 only, [KI-050](../known-issues.md#ki-050)); whether to cache the godot-cpp build. Unknown: how long the build would take on a hosted runner, as no CI build has been measured. A workflow like this also addresses the gap recorded in [KI-079](../known-issues.md#ki-079); the release failure itself ([KI-009](../known-issues.md#ki-009); a static trace, never run) is a separate fix covered in [release-and-ci](release-and-ci.md).

### 7.8 Where the files should live

```text
tests/
  run.sh                   # runs every layer, non-zero exit on any failure
  godot/
    perft_check.gd
    pipeline_check.gd
    rules_check.gd
    search_check.gd
    nn_roundtrip_check.gd
  smoke.sh                 # scene smoke with output scan and KI allow-list
```

A repository-root `tests/` keeps scripts out of `res://`, so the export presets do not pick them up, and the Godot import scanner never touches them. Scripts are invoked as `godot --headless --path C.H.E.S.S --script ../tests/godot/<name>.gd` (the path is project-relative, section 4.1). New checks should be listed here and in [conventions](conventions.md) so the docs stay in step.

## 8. Which check for which change, today

Proposed minimum validation per kind of change. The repository has no validation policy (section 1), so this table is a recommendation built from what exists today. `perft_check.gd` and `pipeline_check.gd` are the scripts in sections 4.2 and 4.4; they are not in the repository, so save them first (section 4.1). Every row that touches `C.H.E.S.S/modules/` starts with a rebuild of `template_debug` and a fresh Godot process, because the scripts load the library in `C.H.E.S.S/bin/`.

| Change | Proposed minimum validation |
|---|---|
| Move generation, make/unmake, castling, en passant or promotion logic in `board.cpp` (apply to both pipelines) | Rebuild first. `perft_check.gd` exits 0; `pipeline_check.gd` exits 0; a few PvP moves including undo and the promotion picker. |
| UI/Array path only (`add_*_moves`, `would_be_in_check_after_move`, `make_move_internal`, `attempt_move`) | Rebuild first. `pipeline_check.gd`; PvP by hand. |
| Game-end functions | Rebuild first. The rule positions in section 7.2 by hand; PvP only prints the result. |
| `Agent` search, ordering, transposition table, evaluation | Rebuild first. No automated check. Run a fresh-process probe as in section 7.4 and read [search-and-evaluation](../architecture/search-and-evaluation.md). |
| `NeuralNet`, feature encoding, `.nn` format | Rebuild first. No committed check. Run the round trip in section 7.5 by hand. |
| Scene scripts | `--quit-after` run with the output scanned (section 7.6). |
| Build, export, CI | Local scons build; no pull-request check exists. See [release-and-ci](release-and-ci.md). |

Common failures when running these are collected in [troubleshooting](troubleshooting.md).
