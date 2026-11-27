# Known issues

Detrimental and stack-level problems only; not an exhaustive list.

- PvC cannot run: `player_vs_computer.gd` creates a `NeuralNet`, but `set_board` and `run_iterative_deepening` are bound only on `Agent`, so `_ready` aborts and the scene freezes after the first move. Use `Agent`.
- Transposition table (`agent.h`, `agent.cpp`): `TTEntry::score` is `int16_t`, so `tt_store` wraps mate scores and flips their sign; the min branch of `minimax_internal` also stores fail-high results as `TT_FLAG_EXACT`.
- NN evaluation is constant: `Agent::evaluate` casts the [0,1] sigmoid output to `int`, so every non-terminal leaf scores 0.
- `NeuralNet::load_network` does not allocate the buffers that `predict` and training need, so using a loaded net crashes. Call `initialize_neural_network` with the same layer sizes first, then `load_network`.
- CvC (`computer_vs_computer.gd`) passes `res://assets/models/*.nn` (the path rule is in `stack.md`), so models never load or save, and with the default `LOAD_MODELS_ON_START` the nets are never initialised.
- `Board::get_perft_analysis(0)` never returns; use depth >= 1.
- `deploy.yml` cannot release: nothing builds the extension (`C.H.E.S.S/bin/*` is gitignored), so the export fails; the macOS preset also exports to `./` instead of `exports/`.
- `build_modules_macos.sh` exits 1 before calling scons; run scons directly.
- Locally built Linux `.so` files link against the build machine's glibc and will not load on older distros.
