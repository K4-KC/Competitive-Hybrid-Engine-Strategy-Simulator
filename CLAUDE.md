# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

C.H.E.S.S. is a Godot 4 pixel-art chess game. `res://` is the `C.H.E.S.S/` subdirectory, not the repo root. Rules and AI live in a C++ GDExtension (`C.H.E.S.S/modules/`, built with SCons against `godot-cpp/`); GDScript scenes (`C.H.E.S.S/scenes/`) are the UI. Escape the dots in `C.H.E.S.S` in regexes, and quote export paths (spaces, parentheses).

This is a solo project: the maintainer designs and builds the features. Don't plan or scaffold for hypothetical future needs.

## Docs

- `docs/stack.md`: GDExtension wiring, engine conventions, rendering. Read it before editing `modules/` or `scenes/`.
- `docs/development.md`: build, run, controls, perft check, release. Read it before building or running anything, and run the perft check after changing move generation.
- `docs/known-issues.md`: known problems. `docs/roadmap.md`: a few lines.
- **Keep docs minimal.** Document only the stable stack and mechanics that won't change much: no per-feature, per-function, or per-bug docs, no issue registers or speculative plans. State a fact in exactly one place.

## Rules

- **Pushing any change to `C.H.E.S.S/CHANGELOGS.md`, on any branch, triggers the release workflow.** Don't edit it unless cutting a release.
- **No AI attribution anywhere** (commits, PRs, issues, review comments, release notes): no `Co-Authored-By` trailers, no "Generated with" lines.
- Indentation: C++ 4 spaces, GDScript tabs.
- `.tscn` files reference scripts and textures by uid, so move a `.gd`'s `.gd.uid` sidecar with it.

## Traps

- Agent search logic exists in four copies (the max and min branches of `minimax_internal`, plus the root loops in `get_best_move` and `run_iterative_deepening`): change all four.
- The mode scenes (`board_0.gd`, `player_vs_computer.gd`, `computer_vs_computer.gd`, `perft_analysis.gd`) are copy-pasted and have drifted: a fix usually needs repeating in each.
