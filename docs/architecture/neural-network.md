# Neural network and training

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `neural_network.h`, `neural_network.cpp`, `agent.h`, `agent.cpp`, `register_types.cpp`, `computer_vs_computer.gd` and `TRAINING_GUIDE.md`, plus runtime probes in Godot 4.7.2 (headless) against a scratch copy of `C.H.E.S.S/` with the prebuilt Linux library, including re-runs of the search, call-order, initialisation, recipe and CvC training-game probes. **Audience:** contributors and maintainers.

## At a glance

The multilayer perceptron (MLP), the 781-feature encoder, the single-sample trainer and the `.nn` file format are implemented and behave as described below when driven from a script. What is missing is the connection to play: the leaf score is the network output cast to `int`, which is 0 unless the output saturates at exactly 1.0, and trained weights do not get there (targets are clamped to `[0.01, 0.99]`), so in practice a trained network's weights do not influence move choice. Enabling a network replaces material evaluation with that constant, so the agent loses material awareness and chooses by move ordering. Only hand-set weights can saturate the output (see [the network in search](#the-network-in-search)). The shipped Computer-vs-Computer (CvC) configuration never creates a network, and the CvC model paths cannot be saved or loaded. CvC is the only scene that creates a network-capable `Agent`; Player-vs-Computer (PvC), the scene meant for human-vs-engine play, cannot run ([KI-001](../known-issues.md#ki-001)).

| Capability | State today | Where |
|---|---|---|
| Build and run an MLP of any depth, any layer sizes | Works. Only output neuron 0 is ever computed, so output size must be 1 | [NeuralNet class](#neuralnet-class) |
| Online SGD, one example per update | Works. Probe: 200 updates at learning rate 0.001 on one example moved the output from 0.494 to 0.504 against a target of 0.897 | [Backward pass](#backward-pass-and-update) |
| 781-feature encoding, white and black views | Works as coded; the black view is not a colour-symmetric mirror ([KI-030](../known-issues.md#ki-030)) | [Feature encoding](#feature-encoding-781-inputs) |
| `save_network` / `load_network` with bare names | Works if `initialize_neural_network` ran first with identical sizes ([KI-005](../known-issues.md#ki-005)) | [Persistence](#persistence) |
| CvC save and load with its own path constants | Always fails ([KI-006](../known-issues.md#ki-006)) | [Training harness](#training-harness) |
| CvC default configuration trains | No: the initialisation branch is never reached ([KI-037](../known-issues.md#ki-037)) | [Training harness](#training-harness) |
| CvC with `LOAD_MODELS_ON_START = false`, `TRAINING_MODE = 1` | Trains and prints losses; end-of-game save fails ([KI-006](../known-issues.md#ki-006)) | [Observed runs](#observed-runs) |
| Distillation (`TRAINING_MODE = 2`) | Cannot be reached with usable models, and its target is wrong when it is ([KI-029](../known-issues.md#ki-029)) | [Training harness](#training-harness) |
| Network influence on search | Trained weights have no practical influence: the leaf score is `int(sigmoid output)`, which is 0 unless the output saturates (only hand-set weights do; trained targets are clamped to `[0.01, 0.99]`). Enabling the net replaces material evaluation with that constant ([KI-002](../known-issues.md#ki-002)) | [Network in search](#the-network-in-search) |

`README.md` lists "Neural network evaluation is structural only (placeholder)" and, as a separate bullet, "No save/load functionality for custom engines" ([KI-059](../known-issues.md#ki-059) reads the two together); the code is further along than that and the integration is further behind. `TRAINING_GUIDE.md` is assessed claim by claim in [TRAINING_GUIDE.md versus reality](#training_guidemd-versus-reality).

## Component map

```text
computer_vs_computer.gd            two Agent nodes, one shared Board
  |  initialize_neural_network / load_network / save_network
  |  train_on_current_position / get_features_for_color / train_single_example
  v
Agent (agent.cpp)  --extends-->  NeuralNet (neural_network.cpp)
  extract_features(color)          layer_sizes, weights, biases, activation ids
  evaluate(color)  [NN branch]     forward_pass, backpropagate, update_weights
  score_to_target                  sigmoid look-up table (static)
  train_on_current_position        save_network / load_network  (.nn files)
  reads Board: squares, piece lists, castling, en passant, turn
```

Each `Agent` owns its own weights, activations and training buffers. Process-wide state, shared by every instance: the sigmoid look-up table (`NeuralNet` statics `sigmoid_lut` and `sigmoid_lut_initialized`, filled by the first constructor); the transposition table and its bookkeeping (`Agent` statics `tt_table`, `tt_initialized`, `tt_age`; see [KI-027](../known-issues.md#ki-027)); the MVV-LVA ordering table (`Agent::mvv_lva_table`); and the libc `rand()` state that `initialize_neural_network` draws from ([KI-073](../known-issues.md#ki-073)). `NeuralNet` is registered as an instantiable class, so it can be used standalone for `predict` and `train_single_example` (verified without adding it to the scene tree); `set_board`, search and the feature methods exist only on `Agent`. The method-by-method contract is in [api-agent-and-nn.md](../reference/api-agent-and-nn.md); this page does not repeat it.

## NeuralNet class

### Layer model

A network is described by an array of layer sizes, `[input, hidden..., output]`. Three index spaces are used in the code, and mixing them up is the usual source of confusion.

| Index space | Range | Used by |
|---|---|---|
| Layer `k` | `0 .. N-1`, where `N = layer_sizes.size()` | `layer_sizes[k]`, `activations[k]`, `z_values[k]`, `deltas[k]` (`k = 0` is the input layer) |
| Weight layer `w` | `0 .. N-2` | `weights[w][neuron][input]`, `biases[w][neuron]`, `weight_gradients[w]`, `bias_gradients[w]`; connects layer `w` to layer `w+1` |
| Hidden layer `h` | `0 .. N-3` | `activation_functions[h]`, which acts on layer `h+1`; the public `set_activation_function(h, ...)` and `get_activation_function(h)` |

`get_num_layers()` returns `N-1`, the number of weight layers: 3 for `[781, 256, 128, 1]`. The `.nn` header field called `num_layers` holds `N`, which is 4 for the same network ([KI-084](../known-issues.md#ki-084) describes the file). A network with `N = 2` has no hidden layer and computes `sigmoid(W x + b)`; it initialises, predicts and trains (probe, 2026-11-27).

The harness architecture is `[781, 256, 128, 1]` with ReLU hidden layers: 233,217 parameters (232,832 weights plus 385 biases).

### Activations

| Id | Name | Forward | Derivative in backprop (argument) |
|---|---|---|---|
| 0 | `linear` | identity | 1 (`z`) |
| 1 | `relu` | `max(0, z)` | `z > 0 ? 1 : 0` (`z`) |
| 2 | `sigmoid` | look-up-table sigmoid | `a * (1 - a)` (activation `a`) |
| 3 | `tanh` | `std::tanh` | `1 - a * a` (activation `a`) |

Assignment:

- `initialize_neural_network(sizes, name)` applies one name to every hidden layer. Names are case-insensitive. An unknown name prints a warning and falls back to `sigmoid`. Omitting the argument means `"sigmoid"`.
- `set_activation_function(h, name)` changes hidden layer `h`; `h = -1` changes all hidden layers. Mixed activations are possible and are stored in the `.nn` file.
- The output layer is always a sigmoid. It is not stored, has no id and cannot be changed.
- An activation id outside 0..3 (possible only from a loaded file) is treated as sigmoid in both passes; the architecture printout shows it as `unknown`.
- Only output neuron 0 is computed by `forward_pass` and only `deltas[output][0]` is set by backpropagation. A network built with an output size above 1 runs, but `predict` returns neuron 0 and the other outputs get no gradient (probe: `[4, 3, 2]` returned a scalar). Nothing rejects such a size ([KI-032](../known-issues.md#ki-032)).

### Sigmoid look-up table

`NeuralNet::sigmoid(x)` does not call `exp`. The constructor fills a 4096-entry table once (`SIGMOID_LUT_SIZE = 4096`, `SIGMOID_LUT_RANGE = 8`). Entry `i` holds `1 / (1 + exp(-x_i))` with `x_i = -8 + 16 * i / 4095`.

- `x <= -8` returns exactly `0.0`, `x >= 8` returns exactly `1.0`.
- Otherwise the index is `int((x + 8) / 16 * 4095)`: truncation, no interpolation. The index truncates and the sigmoid is increasing, so the result is at or below the true sigmoid; neighbouring entries differ by at most about 0.001 (maximum slope 0.25 times a step of 16/4095).
- Consequences: the output is piecewise constant, and a saturated output has an exactly zero gradient `a * (1 - a)`. A `NaN` input gives an undefined cast and an out-of-bounds read ([KI-033](../known-issues.md#ki-033)).
- Observed in a probe: with the harness architecture, the first of 200 repeated updates at learning rate 0.001 on one position left the output bit-identical. Inferred: the update was smaller than one table step.

### Initialisation

`initialize_neural_network` validates that there are at least two sizes and that each is positive, then allocates and fills everything:

- Weights are uniform in `[-f, f]` with `f = sqrt(2 / (fan_in + fan_out))`, drawn with libc `rand()`. For the default network that is about 0.044, 0.072 and 0.125 for the three weight layers. The source comment calls this Xavier; Xavier-uniform would use `sqrt(6 / (fan_in + fan_out))`.
- Biases start at 0.
- Nothing in the repository seeds `rand()` ([KI-073](../known-issues.md#ki-073)). Probe, 2026-11-27: across two separate launches of one Godot 4.7.2 Flatpak build on Linux, the first `[4, 3, 1]` net created gave the same `predict` output both times (0.4585811198) and so did the second (0.4392515421); within one launch the two nets differ. Inferred: initial weights repeat from launch to launch. Unknown: whether other engine versions, platforms or export templates seed libc `rand()`; the register says the engine-side premise was not checked against engine source.
- After a successful call it prints the architecture and activation list to stdout. A call that fails validation prints only an `Error: ...` line and returns before that printout. Re-initialising an existing network is allowed; it clears five containers and resizes the training buffers.
- A failed call leaves a phantom `layer_sizes` with `network_initialized == false` ([KI-034](../known-issues.md#ki-034)).

### Buffers and who allocates them

| Buffer | Shape | `initialize_neural_network` | `load_network` | `forward_pass` |
|---|---|---|---|---|
| `layer_sizes`, `weights`, `biases`, `activation_functions` | see above | allocates (random weights) | fills from file | reads |
| `activations` | `[N][layer_sizes[k]]` | allocates | allocates | re-sizes only if its outer size differs from `N` |
| `z_values` | `[N][layer_sizes[k]]` | allocates | **does not** | writes (hidden layers) |
| `deltas` | `[N][layer_sizes[k]]` | allocates | **does not** | not used |
| `weight_gradients`, `bias_gradients` | same shape as weights, biases | allocates (zeroed) | **does not** | not used |

`load_network` clears the same five containers as `initialize_neural_network` but leaves the four training buffers untouched. On a fresh instance they are empty, so the first hidden-layer forward pass writes through an empty `z_values` and the process dies with SIGSEGV; a loaded network with no hidden layer survives `predict` but crashes in `train_single_example` ([KI-005](../known-issues.md#ki-005)). The workaround is the call order described under [Call order](#call-order).

### Forward pass

`forward_pass(input)` is protected and not bound; `predict(Array)` and `train_single_example` call it.

1. Not initialised or empty: return `0.5`, no message. Input length different from `layer_sizes[0]`: print `Error: Input size mismatch. Expected N, got M` and return `0.5`. Empty weights or biases: print `Error: Weights not set` and return `0.5`. The sentinel `0.5` is also a legal output ([KI-036](../known-issues.md#ki-036)).
2. Copy the input into `activations[0]`.
3. For each hidden layer `1 .. N-2`, pick the routine by `activation_functions[layer - 1]` (default sigmoid if the vector is short) and compute `z = b + W a_prev`, store `z` in `z_values[layer]` and the activation in `activations[layer]`. ReLU and sigmoid use a four-way unrolled loop over raw pointers; linear and tanh use plain indexed loops.
4. Output layer: only neuron 0, `sigmoid(b[0] + W[0] . a_prev)` through the look-up table, stored in `activations[N-1][0]` and returned. Its `z` is not stored.

### Backward pass and update

`train_single_example(features, target, lr)` is the only bound training entry on `NeuralNet`. It runs, in order: forward pass, loss, `clear_gradients`, `backpropagate`, `update_weights`. `backpropagate`, `update_weights` and `clear_gradients` are public in C++ but not bound.

```text
loss        = (output - target)^2                      (returned, measured before the update)
delta[out]  = (output - target) * output * (1 - output)
delta[l]    = (sum_k delta[l+1][k] * W[l][k][j]) * f'(l, j)       for hidden layers, last to first
dW[l][k][j] = delta[l+1][k] * a[l][j]        db[l][k] = delta[l+1][k]
W -= lr * dW        b -= lr * db
```

Key: `l` is a layer index (`a[l]`, `delta[l]`); `W[l]`, `dW[l]` and `b[l]` belong to the weight layer joining layer `l` to layer `l+1`; `k` indexes neurons of layer `l+1` and `j` neurons of layer `l`. Here `k` is a neuron index, not the layer index `k` of the table above.

- It is plain SGD with batch size one. Gradients are zeroed at the start of every call, so nothing accumulates across examples. There is no momentum, weight decay, clipping or learning-rate schedule.
- The reported loss is the full squared error, but the gradient is that of half the squared error (`output - target`, not `2 * (output - target)`). The effective step is half of what the reported loss implies.
- `target` is not range-checked. The output delta uses the look-up-table output, so a saturated output gives a zero gradient ([KI-033](../known-issues.md#ki-033)).
- If the forward pass fails (size mismatch), `train_single_example` still back-propagates the previous example's activations and applies a real step ([KI-031](../known-issues.md#ki-031)).
- `Agent::train_on_batch(positions, targets, lr)` loops `train_single_example` over the pairs and returns the mean of the per-example losses. It is sequential SGD, not a mini-batch, and no scene calls it.
- Measured in a probe (2026-11-27, `[781, 256, 128, 1]` ReLU, one fixed position, target 0.897, lr 0.001): 200 updates moved the output from 0.494 to 0.504. One game of the harness gives each agent on the order of 100 to 200 updates, each on a different position.

### Hazards in the class

| Hazard | Issue |
|---|---|
| `load_network` leaves training and forward buffers unallocated | [KI-005](../known-issues.md#ki-005) |
| Loader trusts counts and sizes; a failed load wipes the live network | [KI-032](../known-issues.md#ki-032) |
| Failed initialise leaves a phantom architecture; `set_layer_weights` half-applies | [KI-034](../known-issues.md#ki-034) |
| Training on a wrong-width input corrupts weights | [KI-031](../known-issues.md#ki-031) |
| Saturation and `NaN` in the look-up table | [KI-033](../known-issues.md#ki-033) |
| Unseeded initial weights | [KI-073](../known-issues.md#ki-073) |
| Failures are stdout prints or sentinel returns, never engine errors | [KI-036](../known-issues.md#ki-036) |

Inferred: a network's buffers are per instance, but `forward_pass` writes `activations` and `z_values`, so one instance must not be used from two threads at once. The harness avoids this by training only after the search thread has been joined.

## Feature encoding (781 inputs)

`Agent::extract_features(color)` fills `input_features` with 781 floats, each exactly `0.0` or `1.0`, from the board as it stands. It iterates the board's piece lists (not a scan of `squares[]`), so a stale list entry becomes a bad feature index ([KI-022](../known-issues.md#ki-022)). It returns early, leaving the vector untouched, if no board is attached; the bound `get_features*` methods then return an empty array.

### Layout

Square index is `rank * 8 + file` with a1 = 0 and h8 = 63. Piece planes are `plane * 64 + square`, and the plane is the piece type minus one, plus six for black.

| Indices | Count | Content |
|---|---|---|
| 0-63, 64-127, 128-191 | 3 x 64 | white pawn, knight, bishop (planes 0, 1, 2) |
| 192-255, 256-319, 320-383 | 3 x 64 | white rook, queen, king (planes 3, 4, 5) |
| 384-447, 448-511, 512-575 | 3 x 64 | black pawn, knight, bishop (planes 6, 7, 8) |
| 576-639, 640-703, 704-767 | 3 x 64 | black rook, queen, king (planes 9, 10, 11) |
| 768-771 | 4 | castling rights: white kingside, white queenside, black kingside, black queenside |
| 772 | 1 | side-to-move flag |
| 773-780 | 8 | en-passant file, one-hot a to h; all zero when there is no en-passant target |

The constants are `NN_PIECE_INPUTS = 768`, `NN_CASTLING_INPUTS = 4`, `NN_TURN_INPUT = 1`, `NN_EP_INPUTS = 8`, `NN_TOTAL_INPUTS = 781` in `agent.h`.

Not encoded: halfmove clock, fullmove number, repetition history, check status, move counts. The en-passant bit is set after every double pawn push whether or not a capture is possible, because the board stores the target that way ([KI-064](../known-issues.md#ki-064)).

### Colour argument and the black view

The `color` argument uses the Agent convention (8 white, 16 black; [KI-024](../known-issues.md#ki-024)). Only the value `16` selects the black view; `0`, `1`, `8` and everything else give the white view (verified: the vectors for 0, 1 and 8 are identical). `get_features()` is the white view.

| Element | White view (`color != 16`) | Black view (`color == 16`) |
|---|---|---|
| Piece squares | as stored | rank flipped: `sq' = (7 - rank) * 8 + file` |
| Piece planes | white in 0-5, black in 6-11 | **unchanged**: white still in 0-5, black in 6-11 |
| Castling slots 768-771 | WK, WQ, BK, BQ | swapped in pairs: BK, BQ, WK, WQ |
| Side-to-move flag 772 | 1.0 when `get_turn() == 0` (white to move) | 1.0 when `get_turn() == 1` (black to move) |
| En-passant file | file of the target | file of the rank-flipped target, which is the same file |

So the flag means "the viewed side is to move", not "white to move" as the comment in `agent.h` says. The comments in `agent.h` and `agent.cpp` call the flip "horizontal"; it is a rank (vertical) flip. Because the piece planes are not swapped while castling and the flag are, the black view of a position is not the white view of its colour-reversed twin. One network cannot share weights across colours; the harness works around this by giving each colour its own network ([KI-030](../known-issues.md#ki-030)).

### Verified examples (2026-11-27)

| Position and call | Result |
|---|---|
| Start position, white view | 37 non-zero features: 32 pieces, 4 castling, flag at 772 = 1.0 |
| Start position, black view | 36 non-zero features; flag = 0.0 because white is to move |
| White rook a1 (index 192) | white view: index 192 set. Black view: index 248 set (plane 3, square 56) |
| Black king e8 (plane 11, square 60) | white view: 764. Black view: 708 (square 4) |
| After `1.e4`, black to move | en-passant index 777 (773 + file e) set in both views; flag 0.0 in white view, 1.0 in black view |
| `r3k2r/8/8/8/8/8/8/R3K2R w Kq - 0 1` | castling slots white view `[1, 0, 0, 1]`, black view `[0, 1, 1, 0]` |

## Training targets

`Agent::score_to_target(cp)` converts a centipawn score to a target in `[0.01, 0.99]`:

```text
target = clamp( 1 / (1 + exp(-cp / 600)), 0.01, 0.99 )
```

The material source is `Agent::evaluate_material()`, white-centric, with P 100, N 320, B 330, R 500, Q 900 and K 0. Values printed by the compiled function:

| cp | -1000 | -300 | -100 | 0 | 100 | 300 | 1000 |
|---|---|---|---|---|---|---|---|
| target | 0.1589 | 0.3775 | 0.4584 | 0.5000 | 0.5416 | 0.6225 | 0.8411 |

The clamp binds from 2758 cp upward (2757 gives 0.98999876) and symmetrically below. The example table in the comment above `score_to_target` and the one in `TRAINING_GUIDE.md` are wrong ([KI-061](../known-issues.md#ki-061)).

`train_on_current_position(color, lr)` negates the material score when `color == 16` (exactly that value), builds the same-colour feature vector, converts the score and calls `train_single_example`. It returns `0.0` without doing anything if no board is attached, the network is not initialised, or `use_neural_network` is false. Forgetting `set_use_neural_network(true)` is therefore silent (verified). `Agent()` starts with `use_neural_network = false`, and neither `initialize_neural_network` nor `load_network` changes it (verified: the flag was still false after initialisation), so call `set_use_neural_network(true)` explicitly; the harness does. The inverse mapping, from network output back to centipawns, is not implemented anywhere ([KI-002](../known-issues.md#ki-002)).

Inferred: material is a linear function of the twelve piece planes, so mode 1's target is representable by this network; what the network learns is "count the pieces" and nothing positional.

## Training harness

`C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd` is the only code that trains, and the only scene that creates a network-capable `Agent` (`Agent.new()` for each colour); PvC, the scene meant for human-vs-engine play, cannot run ([KI-001](../known-issues.md#ki-001)). Run the scene directly (`res://scenes/computer_vs_computer/computer_vs_computer.tscn`); it is not reachable from the default launch. Scene-level behaviour (drawing, threads) is in [ui-and-scenes.md](./ui-and-scenes.md).

### Run a training game today

The configuration is hand-edited in the scene script, so work on a copy. Steps:

1. Copy `C.H.E.S.S/` plus the built library to a scratch directory (see [getting-started.md](../development/getting-started.md)), so the constant edits and any `models/` directory stay out of the working tree.
2. In the copy's `computer_vs_computer.gd`, set `const LOAD_MODELS_ON_START = false`. Leave `var TRAINING_MODE = 1`. Optionally lower `const AI_DEPTH` (the default is 5).
3. Run `timeout <seconds> godot --headless --path <copy> res://scenes/computer_vs_computer/computer_vs_computer.tscn`.
4. Expect per-ply `[Heuristic Training] ...` lines every 10th ply, a `=== TRAINING SUMMARY ===` block after the game, and two `Cannot open file for writing: res://models/res://assets/models/...` errors; the weights are lost at exit ([KI-006](../known-issues.md#ki-006)).
5. The process does not exit after the game: the scene has no quit key and the script never calls `quit()` ([KI-039](../known-issues.md#ki-039)), so `timeout` or a kill is required. Probe, 2026-11-27: with `AI_DEPTH = 2` and the settings above the process was still running when `timeout 150` stopped it, after printing the summary.

Run time: with `AI_DEPTH = 2` the summary appeared after about 2 seconds in one headless run on the audit machine. Unknown for depth 5, which was not timed.

### Configuration

| Name | Default | Kind | Meaning |
|---|---|---|---|
| `TRAINING_MODE` | `1` | `var` | 0 none, 1 heuristic, 2 distillation. Rewritten to 0 on a failed distillation load |
| `LOAD_MODELS_ON_START` | `true` | `const` | Selects which branch of `setup_agents()` runs |
| `SAVE_MODELS_AFTER_GAME` | `true` | `const` | Save both nets when the game ends and `TRAINING_MODE > 0` |
| `MODEL_WHITE_PATH`, `MODEL_BLACK_PATH` | `res://assets/models/{white,black}_agent.nn` | `const` | Passed to `load_network` / `save_network`; wrong form, see [KI-006](../known-issues.md#ki-006) |
| `LEARNING_RATE` | `0.001` | `const` | SGD step |
| `TRAIN_EVERY_N_MOVES` | `1` | `const` | Train when `move_count % N == 0`. `move_count` counts plies, so the "Move 10" in the log is ply 10 |
| `DISTILLATION_SEARCH_DEPTH` | `3` | `const` | Teacher search depth in mode 2 |
| `AI_DEPTH` | `5` | `const` | Iterative-deepening limit for every move |
| network sizes | `[781, 256, 128, 1]`, `"relu"` | literal in `setup_agents()` | Only used by the initialise branch |

### Agent setup

`setup_agents()` is `if LOAD_MODELS_ON_START: try to load, else: initialise (mode 1) or require a load (mode 2)`. `initialize_neural_network` is called only in the `else` branch. The `LOAD_MODELS_ON_START` constant defaults to `true`.

| `LOAD_MODELS_ON_START` | `TRAINING_MODE` | What `setup_agents()` does | Result today |
|---|---|---|---|
| `true` (default) | any | `load_network` for each agent; on success `set_use_neural_network(true)`, on failure `false` | Both loads fail on the path. Material evaluation, no network, training returns 0.0. `TRAINING_MODE` is not reset ([KI-037](../known-issues.md#ki-037)). If a load did succeed there is no `initialize_neural_network` call, so the first leaf evaluation would crash ([KI-005](../known-issues.md#ki-005)) |
| `false` | 1 | initialise both agents with `[781, 256, 128, 1]` ReLU and enable the network | Trains. Search uses the network and sees constant 0 ([KI-002](../known-issues.md#ki-002)). Save fails on the path |
| `false` | 2 | load both; if either fails, disable both, print "Distillation mode requires existing trained models" and set `TRAINING_MODE = 0`; else enable both | Loads fail, so it falls back to mode 0. A successful load would again skip the initialise call |
| `false` | 0 | disable the network on both agents | Material evaluation |

### Per-ply flow

```text
worker thread:  Agent.run_iterative_deepening(AI_DEPTH)         search for the side to move
main thread, after the worker is joined (_on_ai_search_complete):
  board.make_move(from, to); redraw; move_count += 1
  if TRAINING_MODE > 0 and move_count % TRAIN_EVERY_N_MOVES == 0:
      train_agents_on_current_position()
          mode 1: train_heuristic(white_agent, 8);  train_heuristic(black_agent, 16)
          mode 2: train_distillation(white_agent, 8); train_distillation(black_agent, 16)
          total_training_loss += white_loss + black_loss;  num_training_examples += 2
          every 10th ply: print "[Heuristic|Distillation Training] Move N | Avg Loss ... | White Loss ... | Black Loss ..."
  check_game_over()
      not over -> call_deferred("make_next_ai_move")
      over     -> game_finished = true
                  if TRAINING_MODE > 0: finalize_training(); save_trained_models() if SAVE_MODELS_AFTER_GAME
```

Both agents train on every position, including positions where the other colour just moved, and including the final position. Training never overlaps a search: the worker is joined before `make_move`. The harness plays exactly one game per launch and has no restart. `training_positions` and `training_targets` are declared and never used, so there is no replay buffer or batching.

### What each mode trains on

| Mode | Features | Target | Notes |
|---|---|---|---|
| 0 | none | none | Inference only |
| 1 heuristic | `extract_features(color)` inside `train_on_current_position` (the same vector `get_features_for_color(color)` returns; GDScript does not call the getter in this mode) | `score_to_target(+/- evaluate_material())`, negated for black | Material only. Returns 0.0 silently if the network is off or uninitialised |
| 2 distillation | `get_features_for_color(color)` | `score_to_target(score)` where `score` comes from `agent.run_iterative_deepening(DISTILLATION_SEARCH_DEPTH)` on the shared board, run on the main thread | The search score is white-centric and is not negated for black; with the network enabled it is 0 except for mates, so the target is the constant 0.5 ([KI-029](../known-issues.md#ki-029)). It calls `train_single_example` directly, so an uninitialised net prints `Error: Network not initialized` instead of returning silently. An empty search result (no legal moves) returns 0.0 |

Mode 2 runs two depth-3 searches per ply on the main thread, through the same shared transposition table as the move searches ([KI-027](../known-issues.md#ki-027)). With the default `LOAD_MODELS_ON_START = true` and `TRAINING_MODE` hand-edited to 2, no network exists and it prints `Error: Network not initialized` twice per trained ply ([KI-037](../known-issues.md#ki-037)); the default `TRAINING_MODE = 1` prints nothing here because `train_on_current_position` returns `0.0` silently.

### Observed runs

Observation date 2026-11-27, Godot 4.7.2 headless, scratch copy of the project, one run per row. `AI_DEPTH` was lowered to 2 where noted to shorten the game; nothing else was changed except the listed constants. These describe single games, not averages.

| Configuration | Observed |
|---|---|
| Defaults (depth 5) | Two `Cannot open file for reading: res://models/res://assets/models/...` lines; both agents "Neural Network Disabled"; 108 plies ending in checkmate; `Total positions trained: 216` and `Average loss: 0.000000`; both saves fail with `Cannot save uninitialized network` |
| `LOAD_MODELS_ON_START = false`, mode 1, depth 2 | Both nets initialised and enabled; every search score printed was 0; 208 plies, draw by the 50-move rule; `Total positions trained: 416`, `Average loss: 0.028498`; both saves fail with `Cannot open file for writing: res://models/res://assets/models/white_agent.nn`; an empty `models/` directory is left behind |
| Defaults but `TRAINING_MODE = 2`, depth 2 | Loads fail, network off; `Error: Network not initialized` printed 220 times over a 111-ply game; average loss 0.000000 |
| `LOAD_MODELS_ON_START = false`, `TRAINING_MODE = 2`, depth 2 | Loads fail; "Distillation mode requires existing trained models" message; `TRAINING_MODE` set to 0; material play; game ended after 176 plies by the 50-move rule |

A low printed loss is weak evidence of learning. A network that always outputs 0.5 has a squared error of `(sigmoid(cp / 600) - 0.5)^2` per sample: 0.0017 at 100 cp, 0.015 at 300 cp, 0.039 at 500 cp, and it only passes 0.05 at about 577 cp of material difference.

## Persistence

### Path rules

`save_network(name)` and `load_network(name)` both build `res://models/` + `name`, and append `.nn` only if `name` does not already end in `.nn`. The prefix is unconditional, so these do not work: full `res://` paths, `user://` paths, absolute paths. `res://` is the `C.H.E.S.S/` directory, so files land in `C.H.E.S.S/models/`.

| Argument | File used | Probe result |
|---|---|---|
| `"white_agent"` | `res://models/white_agent.nn` | works |
| `"white_agent.nn"` | `res://models/white_agent.nn` | works |
| `"res://models/tiny.nn"` | `res://models/res://models/tiny.nn` | open fails, returns `false` |
| `"res://assets/models/white_agent.nn"` (the CvC constants) | `res://models/res://assets/models/white_agent.nn` | open fails, returns `false` ([KI-006](../known-issues.md#ki-006)) |

`save_network` requires `network_initialized`, creates `res://models` if it is missing (even when the subsequent file open then fails), does not create sub-directories, and does not check write errors. `models/` is not gitignored, and in an exported build `res://` is read-only ([KI-074](../known-issues.md#ki-074)). The harness constants `MODEL_*_PATH` and the guide's examples use the failing form ([KI-060](../known-issues.md#ki-060)).

### `.nn` byte layout

Written by `save_network`, read by `load_network`. Little-endian (Godot `FileAccess` default; confirmed by a hex dump), floats are IEEE-754 binary32, no padding, no checksum, no trailing data. `N` is `layer_sizes.size()` and `H` is `activation_functions.size()` (`N - 2` in files this code writes).

| Offset | Size (bytes) | Type | Field | Value |
|---|---|---|---|---|
| 0 | 4 | bytes | magic | `4E 4E 57 42` ("NNWB") |
| 4 | 4 | u32 | version | 1 |
| 8 | 4 | u32 | `N` | layer count, input and output included |
| 12 | 4 x `N` | i32 | layer sizes | `layer_sizes[0 .. N-1]` |
| 12 + 4`N` | 4 | u32 | `H` | number of hidden layers |
| 16 + 4`N` | 4 x `H` | i32 | activation ids | 0 linear, 1 relu, 2 sigmoid, 3 tanh |
| 16 + 4`N` + 4`H` | | | weight blocks | one block per weight layer `w = 0 .. N-2`, in order |

Each weight block, with `in = layer_sizes[w]` and `out = layer_sizes[w+1]`:

| Size (bytes) | Type | Field | Value |
|---|---|---|---|
| 4 | u32 | weight count | `out * in` |
| 4 x `out` x `in` | f32 | weights | row-major `[neuron][input]` |
| 4 | u32 | bias count | `out` |
| 4 x `out` | f32 | biases | `[neuron]` |

Total size is `16 + 4N + 4H + sum over w of (8 + 4 * out * (in + 1))`. Measured: `[4, 3, 1]` gives 124 bytes and `[781, 256, 128, 1]` gives 932,932 bytes, both matching the formula. Note for maintainers: the [KI-074](../known-issues.md#ki-074) entry quotes 932,936 bytes for the second file; the formula and the measured file size both give 932,932, so the register figure needs correcting. Not stored: the output activation (always sigmoid), learning rate, optimiser state, gradients, training counters, the feature encoding version.

The 124-byte `[4, 3, 1]` ReLU file, as dumped, is laid out like this:

```text
4E 4E 57 42                                  magic "NNWB"
01 00 00 00                                  version 1
03 00 00 00                                  N = 3
04 00 00 00  03 00 00 00  01 00 00 00        layer sizes 4, 3, 1
01 00 00 00                                  H = 1
01 00 00 00                                  activation id 1 (relu), the single hidden layer
0C 00 00 00  <12 floats>                     block 0: weight count 12 (3 x 4), weights
03 00 00 00  <3 floats>                      block 0: bias count 3, biases
03 00 00 00  <3 floats>                      block 1: weight count 3 (1 x 3), weights
01 00 00 00  <1 float>                       block 1: bias count 1, bias
```

`TRAINING_GUIDE.md` lists only magic, version, layer sizes, activation ids and "float arrays"; a file written from that description fails the count checks ([KI-084](../known-issues.md#ki-084)).

### Validation on load

| Check | On failure |
|---|---|
| File opens | prints `Cannot open file for reading`, returns `false`; state untouched |
| Magic is `NNWB` | prints `Invalid file format (bad magic number)`, returns `false`; state untouched |
| Version is 1 | prints `Unsupported file version`, returns `false`; state untouched |
| Weight count equals `out * in` per layer | prints `Weight count mismatch at layer w`, returns `false`; the network has already been cleared |
| Bias count equals `out` per layer | prints `Bias count mismatch at layer w`, returns `false`; the network has already been cleared |

After the version check the loader clears `layer_sizes`, `weights`, `biases`, `activations` and `activation_functions` and sets `network_initialized = false`, so a later failure destroys a previously working network. Nothing checks: `N >= 2` (a zero-layer header aborts the process), size bounds, positive sizes, `H == N - 2`, activation ids, output size 1, end of file, trailing data, or finite floats ([KI-032](../known-issues.md#ki-032)). A successful load restores the activation ids from the file, overriding whatever `initialize_neural_network` was given (probe: a sigmoid net became relu after loading a relu file).

### Call order

Because `load_network` does not allocate the training buffers, the only working sequence today is initialise first with the sizes you expect, then load:

| Sequence | Result |
|---|---|
| `initialize_neural_network(sizes)` then `load_network` of a file with the same sizes | Works. Probe: `predict` equals the saved net's output and `train_single_example` runs |
| `load_network` only, network with a hidden layer | SIGSEGV on the first `predict`, `evaluate` or training call ([KI-005](../known-issues.md#ki-005)) |
| `load_network` only, no hidden layer | `predict` works, `train_single_example` crashes ([KI-005](../known-issues.md#ki-005); the register's runtime evidence, not re-probed here) |
| initialise with sizes A, then load a file with more or wider layers | Training buffers keep the old sizes. Probe, 2026-11-27: `[4, 3, 1]` initialised, `[4, 8, 1]` loaded: `predict` returned a value and `train_single_example` crashed with signal 11 ([KI-005](../known-issues.md#ki-005), which calls this a heap overflow). Inferred: the out-of-bounds access depends on the file being larger than the initialised net |
| initialise with sizes A, then load a file with fewer or narrower layers | Not an error in the one case probed: `[4, 2, 1]` loaded into an initialised `[4, 3, 1]` ran `predict` and two training steps. Inferred: the oversized buffers are merely unused |
| `load_network` then `initialize_neural_network` | Weights re-randomised; the loaded values are gone (probe) |

Proposed: until [KI-005](../known-issues.md#ki-005) is fixed, compare `get_layer_sizes()` with the expected array after every load.

## The network in search

`Agent::evaluate(color)` takes the network branch only when `use_neural_network && network_initialized`. Otherwise it returns `evaluate_material()` (white-centric, ignoring `color`). Calling `set_use_neural_network(true)` on an agent without an initialised network silently keeps material evaluation. The shared search mechanics are in [search-and-evaluation.md](./search-and-evaluation.md); only the network side is covered here.

The network is consulted at depth-0 leaves of `minimax_internal`, after the transposition-table probe and the terminal test. The colour passed is the root mover's, derived from ply parity; the root loops never call `evaluate`. The branch is:

```text
extract_features(color);  nn_score = forward_pass(input_features);  return static_cast<int>(nn_score);
```

The output of the final layer is in `[0, 1]`, so the cast yields 0 for every output below exactly 1.0, and 1 only when the pre-activation reaches 8 ([KI-002](../known-issues.md#ki-002)). Effects today:

- Every non-terminal leaf scores 0 unless the output saturates. Training does not get there: the register notes that targets are clamped to `[0.01, 0.99]`, which keeps a trained net's pre-activations near +/-4.6, short of the 8 needed. Enabling an initialised network therefore replaces material evaluation with a constant, which does change the chosen move: the agent loses material awareness, sees forced mates and stalemate, and otherwise chooses by move ordering (a mate score served from the transposition table comes back with the wrong sign, [KI-003](../known-issues.md#ki-003); detail in [search-and-evaluation.md](./search-and-evaluation.md)). Probes, 2026-11-27, each in a fresh process, depth 3 from `4k3/8/2p5/3p4/8/8/8/3QK3 w - - 0 1`: a material agent returned e1 to f2 with score 800; an agent with a `[781, 16, 1]` ReLU net enabled returned d1 to d5 (the queen takes a pawn defended by the c6 pawn) with score 0. In the observed CvC network run (below) every logged score was 0.
- Saturation is reachable by hand-set weights. A `[781, 1]` net with all weights 0 and bias 10.0 (via `set_layer_weights`) gave `predict` 1.0, `evaluate(8)` 1, and `run_iterative_deepening(2)` a score of 1 on the same position.
- Two interactions with the search are covered in [search-and-evaluation.md](./search-and-evaluation.md#sign-conventions): the side-relative network target versus the white-centric search would invert a black-root search once the cast is fixed ([KI-028](../known-issues.md#ki-028)), and the transposition table is shared by all agents, so one evaluator's leaf scores can be served to another ([KI-027](../known-issues.md#ki-027)). Probe: after a network agent searched the position above, a fresh material agent searching the same position returned the identical result (score 0) although its material balance is +700 cp.
- A net whose input width is not 781 makes every leaf print the mismatch error and return 0 ([KI-031](../known-issues.md#ki-031), [KI-036](../known-issues.md#ki-036)); `set_use_neural_network` does not check the width.

## Recipe: train, save and reload in a scratch project

`save_network` writes into the project directory it runs against, and `C.H.E.S.S/models/` is not gitignored ([KI-074](../known-issues.md#ki-074)). Proposed: run this against a copy of `C.H.E.S.S/` that includes the built library (see [getting-started.md](../development/getting-started.md)), not the working tree. Run it with `godot --headless --path <copy> --script recipe.gd`; it needs no scene.

```gdscript
extends SceneTree

func _init():
	var board = Board.new()
	root.add_child(board)  # still empty here (_ready has not run); setup_board() below sets the position
	var agent = Agent.new()
	root.add_child(agent)
	agent.set_board(board)

	agent.initialize_neural_network([781, 256, 128, 1], "relu")
	agent.set_use_neural_network(true)  # train_on_current_position returns 0.0 without it

	board.setup_board("4k3/8/8/8/8/8/PPPP4/3QK3 w - - 0 1")
	var features = agent.get_features_for_color(8)  # 8 = white view
	var target = agent.score_to_target(agent.evaluate_material())
	print("target ", target, " before ", agent.predict(features))
	var loss = 0.0
	for i in range(200):
		loss = agent.train_on_current_position(8, 0.001)
	print("last loss ", loss, " after ", agent.predict(features))

	print("saved: ", agent.save_network("scratch_net"))  # res://models/scratch_net.nn

	var copy = Agent.new()
	root.add_child(copy)
	copy.initialize_neural_network([781, 256, 128, 1], "relu")  # first, same sizes
	print("loaded: ", copy.load_network("scratch_net"))
	print("copy predicts ", copy.predict(features))
	quit()
```

Expected on 2026-11-27: the target prints 0.8972, the output moves only from about 0.494 to 0.504 after 200 updates, `saved` and `loaded` are `true`, and `copy` predicts the same value as `agent`. The resulting file is 932,932 bytes. Do not drop the `setup_board` call: probe, 2026-11-27, immediately after `root.add_child(board)` in `_init` (and in `_initialize`), `get_fen()` returned `8/8/8/8/8/8/8/8 w KQkq - 0 1` and the white feature view had 5 non-zero entries (four castling bits and the turn flag), so `Board._ready()` and its reset to the start position had not run.

## TRAINING_GUIDE.md versus reality

Verdicts: **Supported** (the code does this), **Partly** (true with a material omission), **Not supported** (contradicted by the code), **Accurate (not implemented)** (the guide itself presents the item as future work and the code does not contain it), **Unknown** (not derivable from the repository). Section names are the guide's.

| # | Guide claim | Verdict | Evidence and notes |
|---|---|---|---|
| 1 | Three modes: none, heuristic, distillation | Supported | `TRAINING_MODE` 0/1/2 in `computer_vs_computer.gd`; mode 2 is not usable ([KI-029](../known-issues.md#ki-029), [KI-006](../known-issues.md#ki-006)) |
| 2 | Input is 781 features: 768 piece-square, 4 castling, 1 side to move, 8 en-passant | Supported | `agent.h` constants; exact layout above. The guide omits the black-view mirroring ([KI-030](../known-issues.md#ki-030)) |
| 3 | Hidden layers 256 then 128, ReLU; output 1 sigmoid neuron | Partly | The `[781, 256, 128, 1]` `"relu"` literal is built only when `LOAD_MODELS_ON_START = false` and `TRAINING_MODE = 1`; the shipped default never builds it ([KI-037](../known-issues.md#ki-037)) |
| 4 | SGD, MSE, learning rate 0.001, full backpropagation | Supported | Batch size one; reported loss is the full squared error while the gradient is that of half of it; look-up-table sigmoid saturates ([KI-033](../known-issues.md#ki-033)) |
| 5 | Mode 1 target is `1 / (1 + exp(-score / 600))` from material P100 N320 B330 R500 Q900 | Partly | Formula and values match. Omitted: clamp to [0.01, 0.99] and negation for black ([KI-061](../known-issues.md#ki-061)) |
| 6 | Mode 1 config `LOAD_MODELS_ON_START = false` etc. | Supported | The constants must be edited by hand; the shipped default is `true` and the guide never says so ([KI-060](../known-issues.md#ki-060)) |
| 7 | "Agents will play moves that preserve/gain material" | Not supported | NN leaf score is 0 unless the output saturates, which trained weights do not reach ([KI-002](../known-issues.md#ki-002), [KI-062](../known-issues.md#ki-062)) |
| 8 | Typical final loss 0.01-0.05 | Unknown | One observed run: 0.0285 over 416 samples (depth 2, one game). A constant 0.5 output already scores under 0.05 up to about 577 cp of material difference, so the figure does not show learning |
| 9 | Mode 1 stage: "play 1 game (typically 30-60 moves)" | Unknown | The harness does not control game length; observed 108 plies (depth 5, defaults) and 208 plies (depth 2, training) |
| 10 | Mode 2 needs a pre-trained model first | Supported | Enforced only in the `LOAD_MODELS_ON_START = false` branch; no model can be saved or loaded through the CvC paths ([KI-006](../known-issues.md#ki-006)) |
| 11 | Mode 2 teacher search "uses neural network evaluation at leaf nodes" | Partly | It calls the network, but the cast makes every leaf 0 unless the output saturates ([KI-002](../known-issues.md#ki-002)) |
| 12 | Distillation example: depth-3 score +250 gives target 0.72 | Not supported | The formula gives 0.6027 for +250 ([KI-061](../known-issues.md#ki-061)); the real teacher is a constant 0.5 apart from mates, unnegated for black ([KI-029](../known-issues.md#ki-029)) |
| 13 | Network learns forks, pins and skewers; "plays tactically sound moves" | Not supported | Constant targets, inert evaluation ([KI-062](../known-issues.md#ki-062)) |
| 14 | "Loss may initially increase" when switching to distillation | Unknown | Distillation cannot run meaningfully today |
| 15 | Stage 1 saves to `res://assets/models/white_agent.nn` and `black_agent.nn` | Not supported | Files can only land in `res://models/` with bare names; the quoted path fails ([KI-006](../known-issues.md#ki-006), [KI-060](../known-issues.md#ki-060)) |
| 16 | Stages 2 and 3 (re-run with higher depth) improve saved models | Not supported | Stage 1 cannot save; the loop also trains toward a constant target ([KI-029](../known-issues.md#ki-029)) |
| 17 | `NeuralNet` methods `train_single_example`, `backpropagate`, `update_weights`, `clear_gradients` | Supported | All exist; only `train_single_example` is bound. `clear_gradients` clears per-call, so nothing accumulates |
| 18 | Backpropagation pseudo-code | Supported | Matches `backpropagate`; sigmoid and tanh derivatives take the activation, not `z` |
| 19 | `Agent` training methods `train_on_current_position`, `train_on_batch`, `score_to_target` | Partly | All bound. `train_on_batch` is sequential SGD, not a batch, and unused by the scenes |
| 20 | `score_to_target` examples: +300 gives 0.75, -300 gives 0.25, +1000 gives 0.88 | Not supported | 0.6225, 0.3775, 0.8411 ([KI-061](../known-issues.md#ki-061)) |
| 21 | Source links `src/neural_network.h`, `src/agent.*`, `keychan-chess/scenes/computer_vs_computer.gd` | Not supported | Real paths are `C.H.E.S.S/modules/*` and `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd` ([KI-060](../known-issues.md#ki-060)) |
| 22 | GDScript function names `train_agents_on_current_position`, `train_heuristic`, `train_distillation`, `finalize_training`; the `train_distillation` listing | Supported | The listing omits the empty-search-result guard and the colour sign problem |
| 23 | `.nn` format: magic, version, layer sizes, activation ids, float arrays | Partly | Count fields and per-layer blocks are missing; correct layout above ([KI-084](../known-issues.md#ki-084)) |
| 24 | Models stored under `res://assets/models/` | Not supported | See row 15; also read-only in exports ([KI-074](../known-issues.md#ki-074)) |
| 25 | Loading with `load_network("res://assets/models/white_agent.nn")` in GDScript or C++ | Not supported | Doubled path, and no `initialize_neural_network` first ([KI-006](../known-issues.md#ki-006), [KI-005](../known-issues.md#ki-005)) |
| 26 | `LOAD_MODELS_ON_START = true` loads automatically | Partly | The load is attempted and fails; agents fall back to material evaluation |
| 27 | Console output format `[Heuristic Training] Move 10 \| Avg Loss ... \| White Loss ... \| Black Loss ...` and the summary block | Supported | Printed every 10th ply; "Move" counts plies. In the default configuration all losses are 0.000000 ([KI-037](../known-issues.md#ki-037)) |
| 28 | Loss bands: below 0.05 good, 0.05-0.10 acceptable, above 0.10 high | Unknown | Not derived from the code; see row 8 |
| 29 | Custom loop calls `make_next_ai_move()` in a `while` over `board.is_game_over()` | Not supported | Inferred from the code: `make_next_ai_move` starts a worker thread and its result arrives through `call_deferred`, so a blocking main-thread loop never receives it; training is already triggered from `_on_ai_search_complete`. The scene plays one game per launch |
| 30 | Learning-rate presets 0.01 / 0.001 / 0.0001 and their stability | Unknown | Only the constant is real; stability is untested |
| 31 | Progressive distillation depth 2, 3, 4 | Not supported | Same blockers as rows 15 and 16 |
| 32 | Troubleshooting: "Distillation mode requires existing trained models" | Supported | Printed (as `ERROR: ...`) only in the `LOAD_MODELS_ON_START = false`, mode 2 branch |
| 33 | "Loss not decreasing": lower the rate, enlarge the net, raise `TRAIN_EVERY_N_MOVES` | Unknown | `TRAIN_EVERY_N_MOVES` only reduces the number of updates; no evidence it reduces noise |
| 34 | "Outputs always 0.5: weights not being updated" | Partly | Real sources: `forward_pass` returns 0.5 silently for an uninitialised net, and also for a width mismatch or empty weights, though those two print `Error: Input size mismatch ...` or `Error: Weights not set`; `train_on_current_position` returns 0.0 silently when the network is off or uninitialised ([KI-062](../known-issues.md#ki-062); its wording calls the width-mismatch and missing-weights cases silent, which overstates them) |
| 35 | "Models not saving: create `res://assets/models/` manually" | Not supported | `save_network` creates `res://models` itself; real causes are the doubled path, an uninitialised net and read-only `res://` in exports ([KI-060](../known-issues.md#ki-060)) |
| 36 | Theory: the network learns to predict 3-ply search in one pass; self-amplification | Not supported | The evaluation is inert ([KI-002](../known-issues.md#ki-002)); stated as design intent, not behaviour |
| 37 | Future work: batch training, replay buffer, curriculum, policy head, temporal-difference learning | Accurate (not implemented) | The guide lists these as potential enhancements; none exists in the code; `training_positions` and `training_targets` are unused variables |
| 38 | Summary: "plays tactically sound moves", "improves through self-play" | Not supported | See rows 7, 13, 15 |

## Proposed repair order

Proposed, not scheduled; dependencies and exit criteria belong in [roadmap.md](../roadmap.md). Steps 1 to 4 are prerequisites for any trained network to be observable in play.

1. Convert the network output to white-centric centipawns in `Agent::evaluate`: invert `score_to_target` (`cp = 600 * logit(clamp(p, 0.01, 0.99))`), negate for the black view, and return the result from `evaluate` ([KI-002](../known-issues.md#ki-002), [KI-028](../known-issues.md#ki-028)). Until then a trained network's weights do not influence a move in practice.
2. Make transposition entries evaluator-independent: a per-`Agent` table, an evaluator or weights id in the key, or clearing the table when weights change ([KI-027](../known-issues.md#ki-027)). In CvC two networks share one table, so without this a trained network's influence is contaminated even after step 1.
3. Allocate every buffer in one helper used by both `initialize_neural_network` and `load_network`, and validate the loader ([KI-005](../known-issues.md#ki-005), [KI-032](../known-issues.md#ki-032)).
4. Fix the CvC paths and the init/load flow: pass bare names or extend the C++ to accept `user://`; initialise a fresh network whenever loading fails and training is requested ([KI-006](../known-issues.md#ki-006), [KI-037](../known-issues.md#ki-037), [KI-074](../known-issues.md#ki-074)). Until then nothing persists between launches, because the end-of-game save always fails.
5. Correct the distillation sign and, if one network is ever shared between colours, the plane swap ([KI-029](../known-issues.md#ki-029), [KI-030](../known-issues.md#ki-030)).
6. Add a seed entry point and ignore `models/` ([KI-073](../known-issues.md#ki-073), [KI-074](../known-issues.md#ki-074)).
7. Rewrite or replace `TRAINING_GUIDE.md` from this page ([KI-060](../known-issues.md#ki-060), [KI-061](../known-issues.md#ki-061), [KI-062](../known-issues.md#ki-062), [KI-084](../known-issues.md#ki-084)).

## Related documents

- [search-and-evaluation.md](./search-and-evaluation.md): search, transposition table, material evaluation, sign conventions.
- [board-engine.md](./board-engine.md): the board state the features are read from.
- [ui-and-scenes.md](./ui-and-scenes.md): the CvC scene around the harness.
- [api-agent-and-nn.md](../reference/api-agent-and-nn.md): bound method signatures and error behaviour.
- [troubleshooting.md](../development/troubleshooting.md): symptoms for load, save and training failures.
- [known-issues.md](../known-issues.md): the register cited throughout; [glossary.md](../glossary.md) for terms.
