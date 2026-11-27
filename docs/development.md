# Development

## Build

Needs `godot-cpp/` at the repo root (gitignored; in a git worktree it is a symlink to the main checkout's clone), SCons (`pip install -r requirements.txt`) and, for Windows from Linux, MinGW-w64 (`x86_64-w64-mingw32-g++` on PATH, or `MINGW_PREFIX`). Run from the repo root.

```bash
git clone -b 4.5 https://github.com/godotengine/godot-cpp.git
scons platform=linux target=template_debug      # what the editor and `godot --path` load
scons platform=linux target=template_release    # what a release export packs
scons platform=windows target=template_debug use_mingw=yes    # use_mingw is optional on a Linux host
```

New `.cpp` files must sit directly in `C.H.E.S.S/modules/` (the Glob is not recursive).

File name contract: the output must equal a `[libraries]` entry in `C.H.E.S.S/bin/gdexample.gdextension`, `libkCC_modules.<platform>.<target>.<arch>.<so|dll>`, with `x86_64` on Linux/Windows and `universal` on macOS (macOS output is forced to `.so` in `SConstruct`). Anything else is never loaded. These break the match: `dev_build=yes`, `precision=double`, `threads=no`, `target=editor`, and any arch but `x86_64` (Linux/Windows) or `universal` (macOS).

## Running Godot

Godot is the system Flatpak `org.godotengine.Godot` (4.7), not on PATH. Below, `godot` means `flatpak run org.godotengine.Godot`. The Flatpak has host filesystem access except `/tmp`, which is private to the sandbox: keep projects and scripts out of `/tmp`, or pass `--filesystem=<dir>`.

```bash
godot --headless --path C.H.E.S.S --editor --quit    # import; creates C.H.E.S.S/.godot/
godot --path C.H.E.S.S                               # default scene: PvP board
godot --path C.H.E.S.S res://scenes/perft_analysis/perft_analysis.tscn
godot --headless --path C.H.E.S.S --script "$PWD/x.gd"   # throwaway `extends SceneTree` script, ends with quit(code)
```

- A relative `--script` path is resolved against the project (`res://`), not the shell directory, so pass an absolute path.
- Scenes never quit by themselves: add `--quit-after <frames>` for non-interactive runs.

## Controls

Left click selects a piece, then a target (`player_vs_player`, `player_vs_computer`, `perft_analysis`). A promotion shows on-screen piece buttons.

| Scene | Undo | Quit |
|---|---|---|
| `player_vs_player` | Left arrow | Q or Esc |
| `player_vs_computer` | Left arrow | none |
| `perft_analysis` | Left arrow | none |
| `computer_vs_computer` | none | none |
| `main` | none | Q |

## Checking move generation

Sum `Board.get_perft_analysis(depth).values()`. Perft does not cover UI legality or game-end detection. The start position never reaches castling or promotion within depth 5, hence the Kiwipete and promotion positions. Save this as `perft_check.gd` and run it as a throwaway script; it exits 1 on any mismatch (about 2 s).

```gdscript
extends SceneTree

# fen, expected perft(1..n)
const CASES = [
	["rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1", [20, 400, 8902, 197281, 4865609]],
	["r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq - 0 1", [48, 2039, 97862, 4085603]],
	["r3k2r/Pppp1ppp/1b3nbN/nP6/BBP1P3/q4N2/Pp1P2PP/R2Q1RK1 w kq - 0 1", [6, 264, 9467, 422333]],
]

func _init():
	var board = Board.new()
	var bad = 0
	for k in CASES.size():
		board.setup_board(CASES[k][0])
		for i in CASES[k][1].size():
			var n = 0
			for v in board.get_perft_analysis(i + 1).values():
				n += v
			var ok = n == CASES[k][1][i]
			if not ok:
				bad += 1
			print("%s case %d depth %d: %d" % ["OK" if ok else "MISMATCH", k, i + 1, n])
	board.free()
	quit(1 if bad else 0)
```

## Release

- `deploy.yml` (trigger rule: CLAUDE.md) takes the tag from the first `## ` header of `C.H.E.S.S/CHANGELOGS.md`; a `-` in it marks a prerelease.
- Export preset names `windows`, `linux`, `macos` must not change: the job matrix, the `<preset>.zip` archive name and the rename step depend on them.
- `discord-commits.yml` posts push, branch and PR events to Discord.
