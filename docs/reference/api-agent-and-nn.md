# API reference: Agent and NeuralNet

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `agent.h`, `agent.cpp`, `neural_network.h`, `neural_network.cpp` and `register_types.cpp`, plus runtime probes in Godot 4.7.2 (headless, Flatpak) against a scratch copy of `C.H.E.S.S/` using the prebuilt Linux `template_debug` library (not rebuilt); the usage patterns were run through a `SceneTree` runner script, which was also re-checked on a copy with and without the import cache. **Audience:** contributors and maintainers.

Everything GDScript can call on the two native AI classes registered by the GDExtension. The `Board` class is in [api-board.md](api-board.md). How search, evaluation and training work internally is in [search-and-evaluation.md](../architecture/search-and-evaluation.md) and [neural-network.md](../architecture/neural-network.md); this page only covers the call surface and its observable behaviour. Terms such as TT, ply and centipawn are in the [glossary](../glossary.md).

Every defect that changes how a call behaves is linked to the [known-issues register](../known-issues.md). Statements marked "Observed" were reproduced in the probes described in [Verification record](#verification-record); everything else was read from source.

| Task | Start at |
|---|---|
| Search once and apply the move | [Pattern 1](#pattern-1-attach-a-board-search-apply-the-move), [`run_iterative_deepening`](#run_iterative_deepening) |
| Search without freezing the UI | [Pattern 2](#pattern-2-search-on-a-worker-thread), [Instance state and threading](#instance-state-and-threading) |
| Train, save and load a chess `Agent` | [Pattern 3](#pattern-3-initialise-train-save-load), [`load_network`](#load_network) |
| Use a standalone network | [Pattern 4](#pattern-4-a-standalone-network-with-one-training-example), [NeuralNet reference](#neuralnet-reference) |
| Run a pattern yourself | [Running a pattern](#running-a-pattern) |

Top hazards: the PvC scene calls `Agent`-only methods on a `NeuralNet` ([KI-001](../known-issues.md#ki-001)); NN evaluation scores every non-terminal leaf 0 ([KI-002](../known-issues.md#ki-002)); a network loaded without a prior `initialize_neural_network` crashes the process on first use, including inside search ([KI-005](../known-issues.md#ki-005)); the CvC model paths are mangled by the C++ prefix ([KI-006](../known-issues.md#ki-006)); the 0/1 and 8/16 colour conventions mix silently ([KI-024](../known-issues.md#ki-024)).

## Class model

```text
Node2D (engine)
 |
 +-- Board        separate class, see api-board.md
 |
 +-- NeuralNet    12 bound methods: network setup, inference, SGD, .nn persistence
      |
      +-- Agent   13 bound methods of its own + all 12 inherited from NeuralNet
```

| Fact | Detail |
|---|---|
| Registration | `initialize_chess_ai_module` in `register_types.cpp`, at `MODULE_INITIALIZATION_LEVEL_SCENE`, in the order `Board`, `NeuralNet`, `Agent` (parent before child). Entry symbol `chess_ai_library_init`. |
| Instantiation | Both are concrete: `NeuralNet.new()` and `Agent.new()` work. Observed with `ClassDB.can_instantiate`. |
| Members exposed | Methods only. Observed: no properties, signals or integer constants on either class (`ClassDB.class_get_property_list`, `class_get_signal_list`, `class_get_integer_constant_list` with `no_inheritance = true`). |
| Scene tree | Both extend `Node2D`, but no method needs the node to be in the tree. Observed: an `Agent` that was never added to the tree set a board, searched and trained. `NeuralNet::_ready` is empty, and `Agent::_ready` only calls it. |
| Lifetime | They are `Node`s, not reference counted. An instance that is not freed leaks (the probes printed "ObjectDB instances were leaked at exit"). Free with `free()` or `queue_free()`, or parent them to a node that is freed. |
| Per-instance state | Network weights, activation buffers, the feature buffer, killer moves, the history table, the board pointer and the `use_neural_network` flag. |
| Process-wide state | A 1,048,576-entry transposition table (16 MiB: `sizeof(TTEntry)` is 16) allocated by the first `Agent` constructed and never freed or cleared, the MVV-LVA table, and the 4096-entry sigmoid lookup table built by the first `NeuralNet` constructed. See [KI-027](../known-issues.md#ki-027) and [KI-072](../known-issues.md#ki-072). |

### Which class has which method

This split is the cause of [KI-001](../known-issues.md#ki-001): the PvC scene creates `NeuralNet.new()` and then calls `set_board` and `run_iterative_deepening`, which exist only on `Agent`. Observed: `NeuralNet.new().has_method("set_board")` and `has_method("run_iterative_deepening")` both return `false`. The reverse is fine: every `NeuralNet` method can be called on an `Agent`, and an `Agent` has its own independent network.

| Group | `NeuralNet` (12) | Added by `Agent` (13) |
|---|---|---|
| Network setup | `initialize_neural_network`, `set_layer_weights`, `set_activation_function` | |
| Network queries | `get_activation_function`, `is_network_initialized`, `get_layer_sizes`, `get_num_layers`, `get_input_size` | |
| Inference | `predict` | `evaluate`, `evaluate_material` |
| Features | | `get_features`, `get_features_for_color` |
| Training | `train_single_example` | `train_on_current_position`, `train_on_batch`, `score_to_target` |
| Persistence | `save_network`, `load_network` | |
| Board and engine control | | `set_board`, `get_board`, `set_use_neural_network`, `get_use_neural_network` |
| Search | | `run_iterative_deepening`, `get_best_move` |

### Callers in the repository

Per-scene call sites are owned by [search-and-evaluation.md](../architecture/search-and-evaluation.md#live-callers) and [ui-and-scenes.md](../architecture/ui-and-scenes.md). In short: `computer_vs_computer.gd` is the only scene that calls into these classes successfully, and `player_vs_computer.gd` calls `set_board` and `run_iterative_deepening` on a `NeuralNet` and fails ([KI-001](../known-issues.md#ki-001)). CvC passes `load_network` and `save_network` a path the C++ side mangles ([KI-006](../known-issues.md#ki-006)).

Bound, but called from no script in `C.H.E.S.S/scenes/` (searched for `.name(` calls): `predict`, `set_layer_weights`, `set_activation_function`, `get_activation_function`, `is_network_initialized`, `get_layer_sizes`, `get_num_layers`, `get_input_size`, `get_board`, `evaluate`, `get_features`, `get_best_move`, `train_on_batch`. Treat their behaviour below as read from source and probes, not exercised by the game.

## Conventions that apply to every method

### Colours

| Where | Convention |
|---|---|
| `Board.get_turn()` and the colour parameters of `Board` methods | 0 = white, 1 = black |
| `Agent.evaluate`, `Agent.get_features_for_color`, `Agent.train_on_current_position` | 8 = white, 16 = black (`COLOR_WHITE` and `COLOR_BLACK` in `board.h`) |
| `Agent.run_iterative_deepening`, `Agent.get_best_move` | no colour parameter: the side to move is `board.get_turn()` |

The 8 and 16 constants are C `#define`s and are not bound, so each script redeclares them. `Agent` tests only `color == 16`. Any other value, including 0, 1 and 8, silently behaves as white: observed, `get_features_for_color(0)`, `(1)` and `(8)` return identical arrays that differ from `(16)`. Passing a Board-style 0/1 to an `Agent` method, or 8/16 to a `Board` method, is never rejected ([KI-024](../known-issues.md#ki-024)).

```gdscript
const COLOR_WHITE = 8
const COLOR_BLACK = 16

var agent_color := COLOR_WHITE if board.get_turn() == 0 else COLOR_BLACK
```

### Squares and moves

Squares are integers 0..63 with `rank * 8 + file`, a1 = 0, h8 = 63, the same as `Board`. `board.square_to_algebraic(sq)` converts. A search result names only `from` and `to`; it carries no promotion piece ([KI-020](../known-issues.md#ki-020)).

### Argument coercion

Colour parameters are C++ `uint8_t`. godot-cpp converts the incoming integer with a plain cast, so values wrap modulo 256: observed, `get_features_for_color(272)` and `get_features_for_color(-240)` both returned the same array as `get_features_for_color(16)`, and `(264)` the same as `(8)`. In the debug build a dynamic call with a wrongly typed argument is not silent: GDScript raises a `SCRIPT ERROR` ("Invalid type in function 'set_use_neural_network (via call)' in base 'Agent'. Cannot convert argument 2 from String to bool."), which aborts the calling function, yet the method still runs with the coerced value. Observed: after `agent.call("set_use_neural_network", "x")` the flag read back `true`, and the line after the call never executed. Array elements are coerced with no error at all: observed, `predict(["a", "b", "c", "d"])` returned a number instead of failing. The release build was not run; [KI-023](../known-issues.md#ki-023) reports from source that it does no validation.

### Error reporting

The C++ layer never uses Godot's error channel: `C.H.E.S.S/modules/` contains no `ERR_PRINT`, `ERR_FAIL_*` or `push_error`. A failure is a line printed to stdout ("Error: ...") plus a sentinel return value that is also a legal result ([KI-036](../known-issues.md#ki-036)). A script cannot tell failure from success by the return value alone. Inferred: for the same reason these failures do not appear in the editor's error panel; the probes ran headless and the panel was not observed. The `SCRIPT ERROR` for wrong argument types described above is raised by the engine, not by this code.

| Condition | Call | Returns | Printed |
|---|---|---|---|
| Network not initialised | `predict` | `0.5` | no |
| Network not initialised | `train_single_example` | `0.0` | "Error: Network not initialized" |
| Network not initialised, or `use_neural_network` false | `train_on_current_position`, `train_on_batch` | `0.0` | no |
| Input width differs from `get_input_size()` | `predict` | `0.5` | "Error: Input size mismatch. Expected N, got M" |
| Input width differs | `train_single_example`, `train_on_batch` | loss against 0.5, **and the weights still change if the instance already ran a successful forward pass** (on a net that never did, the update is a no-op; [KI-031](../known-issues.md#ki-031)) | same mismatch line |
| Input width differs, NN evaluation enabled | `evaluate`, and every search leaf | `0` | the mismatch line, once per leaf |
| No board attached | `evaluate`, `evaluate_material`, `train_on_current_position` | `0` or `0.0` | no |
| No board attached | `get_features`, `get_features_for_color` | `[]` | no |
| No board attached | `run_iterative_deepening`, `get_best_move` | `{}` | no |
| No legal move at the root (checkmate or stalemate) | `run_iterative_deepening`, `get_best_move` | `{}` | no |
| `max_depth < 1` | `run_iterative_deepening` | `{}` | no |
| `depth < 1` | `get_best_move` | not `{}`: a segmentation fault on a cold TT, a stale entry on a warm one ([KI-025](../known-issues.md#ki-025)) | no |
| Bad layer index | `get_activation_function` | `""` | "Error: Invalid layer index N" |
| File or architecture problem | `save_network`, `load_network` | `false` | "Error: ..." |

An empty dictionary from `run_iterative_deepening` therefore means any of: no board, depth below 1, checkmate, or stalemate ([KI-025](../known-issues.md#ki-025)); from `get_best_move` it means no board, checkmate or stalemate. To tell them apart, call `board.is_game_over()` first: it is true for checkmate, stalemate and the 50-move draw, and `board.get_game_result()` says which (observed: 2 for a black win, 3 for stalemate). A `{}` while `is_game_over()` is false therefore means a missing board or, for `run_iterative_deepening` only, a depth below 1; otherwise the root loop leaves the result empty only when no root move is legal. Observed from `run_iterative_deepening` on the start position: depth 3 returned a move and depth 0 returned `{}`, both with `is_game_over()` false.

### Instance state and threading

No method takes a lock. Treat each instance as single-threaded.

- Several methods write instance buffers: `get_features*`, `train_on_current_position` and the NN path of `evaluate` write the feature buffer, and `predict`, the NN path of `evaluate` and all training methods write the layer buffers. Do not call any method on an `Agent` from another thread while a search is running on that same `Agent`.
- A search makes and unmakes moves in place on the shared `Board`. While a search runs, no other thread may call any `Board` method, including methods that only read state such as `get_fen`, because the search is rewriting the same arrays ([KI-071](../known-issues.md#ki-071)).
- The transposition table is a process-wide static with no synchronisation, shared by every `Agent`. Two searches must never run concurrently, even on different `Agent`s and different `Board`s.
- Nothing cancels a search: there is no time limit, stop flag or node limit. Joining a worker thread blocks until the current search ends.
- Training and `save_network` or `load_network` are main-thread work in the live CvC scene, run only after the search thread is joined.

The shipped pattern (CvC) is: start the search in a `Thread`, return the result with `call_deferred`, join the thread in the deferred handler, then apply the move and train. See [Pattern 2](#pattern-2-search-on-a-worker-thread).

### Board lifetime

`set_board` stores a raw, non-owning pointer. If the `Board` is freed while an `Agent` still holds it, the next call is a use-after-free. Proposed: free the `Agent`, or call `set_board(null)`, before freeing the `Board` ([KI-035](../known-issues.md#ki-035)).

## NeuralNet reference

Signatures are as registered with Godot (printed by `ClassDB.class_get_method_list`); they are listed once, in the summary tables, and not repeated under each method. "Returns" names the GDScript type; C++ `float` is widened to GDScript `float`, so values print with float32 precision (for example `0.54432785511017`).

| Method | Signature | Returns |
|---|---|---|
| `predict` | `predict(input_array: Array) -> float` | output in [0, 1], or `0.5` sentinel |
| `initialize_neural_network` | `initialize_neural_network(layer_sizes: Array, activation: String = "sigmoid") -> void` | nothing |
| `save_network` | `save_network(filename: String) -> bool` | success flag |
| `load_network` | `load_network(filename: String) -> bool` | success flag |
| `set_layer_weights` | `set_layer_weights(layer_index: int, weights: Array, biases: Array) -> void` | nothing |
| `set_activation_function` | `set_activation_function(layer_index: int, activation_type: String) -> void` | nothing |
| `get_activation_function` | `get_activation_function(layer_index: int) -> String` | name or `""` |
| `is_network_initialized` | `is_network_initialized() -> bool` | flag |
| `get_layer_sizes` | `get_layer_sizes() -> Array` | array of int |
| `get_num_layers` | `get_num_layers() -> int` | number of weight layers |
| `get_input_size` | `get_input_size() -> int` | width of layer 0 |
| `train_single_example` | `train_single_example(input_features: Array, target_output: float, learning_rate: float) -> float` | squared error |

The network is a dense multilayer perceptron with a single scalar output. Hidden layers use the activation chosen at initialisation; the output layer is always a sigmoid and cannot be changed. The sigmoid is a 4096-entry lookup table over [-8, 8] without interpolation, saturating to exactly 0.0 or 1.0 outside that range (observed: a hand-set net whose exact output is sigmoid(0.75) = 0.67918 returned 0.67879) ([KI-033](../known-issues.md#ki-033)). The network has no getter for weights or biases, no way to seed the weight RNG, and no batch gradient accumulation.

### `predict`

- **Parameters:** `input_array`, an array of numbers whose length equals `get_input_size()`. A `PackedFloat32Array` was accepted (observed). Elements are converted to float without type checking ([KI-023](../known-issues.md#ki-023)).
- **Returns:** the network output, a float in [0, 1]. Returns `0.5` for an uninitialised network (silently), for a width mismatch (prints "Error: Input size mismatch. Expected N, got M") and for missing weights (prints "Error: Weights not set"). A genuine output of 0.5 is indistinguishable. If the output layer was built with more than one neuron, only neuron 0 is computed.
- **Effects:** overwrites the layer activation buffers. Does not train and does not touch `use_neural_network`.
- **Preconditions:** `is_network_initialized()` is true. After `load_network`, the network must have been initialised with identical layer sizes first, otherwise a net with hidden layers crashes the process: observed, load into a fresh `Agent` then `predict` gave "Program crashed with signal 11" ([KI-005](../known-issues.md#ki-005)). The same applies to `evaluate`, search and `train_on_current_position` with the NN enabled; see [`load_network`](#load_network).
- **Threading:** writes instance buffers; one thread per instance.
- **Caveats:** on an `Agent`, `predict` works regardless of `use_neural_network`. Outputs move in lookup-table steps ([KI-033](../known-issues.md#ki-033)).

### `initialize_neural_network`

- **Parameters:** `layer_sizes` is `[input, hidden..., output]` with at least 2 entries, each a positive int. The output size should be 1: forward pass and training read only output neuron 0, so `[4, 3, 2]` initialises but the second output is never used. `activation` is one of `"linear"`, `"relu"`, `"sigmoid"`, `"tanh"` (case-insensitive), applied to every hidden layer. The C++ parameter is named `default_activation`; the registered name is `activation`.
- **Returns:** nothing. Success is visible only through `is_network_initialized()`.
- **Effects:** discards any existing network, then allocates weights, biases, activation buffers, pre-activation buffers, deltas and gradient buffers. Weights are uniform in +/- sqrt(2 / (fan_in + fan_out)) drawn from libc `rand()`; biases are 0. Prints the architecture and activation list to stdout. An unrecognised `activation` prints a warning and uses `"sigmoid"`.
- **Determinism:** nothing seeds `rand()`. Observed: the first `[4, 3, 1]` network created in each of two separate Godot processes gave the identical first prediction, 0.54432785511017. Training runs are reproducible only by accident ([KI-073](../known-issues.md#ki-073)).
- **Failure behaviour:** fewer than 2 entries prints an error and leaves the network cleared and uninitialised. A non-positive size at index 1 or later prints an error and returns after the earlier sizes were already stored, so `is_network_initialized()` is false while `get_layer_sizes()` and `get_input_size()` report a phantom architecture: observed for `[4, 3, 0, 1]`, which left `get_layer_sizes() == [4, 3]` and `get_input_size() == 4`. A failed re-initialisation also destroys a previously valid network ([KI-034](../known-issues.md#ki-034)).
- **Preconditions:** none. Call it again to reset weights.
- **Threading:** one thread per instance; never while a search is using this `Agent`.
- **Caveats:** for an `Agent` to use the network in search it must have 781 inputs, should have one output, and `set_use_neural_network(true)` must be called as well. `initialize_neural_network` does not enable it. Only the input width is enforced: observed, an `Agent` initialised as `[781, 8, 2]` with `"relu"` trained (`train_on_current_position(8, 0.1)` returned 0.00017381), evaluated (`evaluate(8)` returned 0) and searched (`run_iterative_deepening(2)` returned `{ "from": 11, "to": 19, "score": 0, "depth": 2 }`) without error, using only output neuron 0 ([KI-032](../known-issues.md#ki-032) notes that output size 1 is not enforced).

### `save_network`

- **Parameters:** `filename`, a bare name. The code builds `res://models/` + `filename` and appends `.nn` only when the name does not already end in `.nn`. Observed: `save_network("probe_c")` wrote `probe_c.nn` and `save_network("probe_b.nn")` wrote `probe_b.nn`. A full `res://` or `user://` path does not work (it becomes `res://models/res://...`, [KI-006](../known-issues.md#ki-006)), and subdirectories are not created: observed, `"sub/x"` returned `false` with "Cannot open file for writing: res://models/sub/x.nn".
- **Returns:** `true` on success. `false` if the network is uninitialised, `res://` cannot be opened, the `models` directory cannot be created, or the file cannot be opened. Write errors after opening are not checked ([KI-032](../known-issues.md#ki-032)).
- **Effects:** creates `res://models/` if missing (observed), overwrites an existing file without prompting, prints the full path. Layout: magic `NNWB`, version 1, layer sizes, hidden activation ids, then per weight layer a count and the weights and a count and the biases; observed size for `[4, 3, 1]` is 124 bytes. The full format is in [neural-network.md](../architecture/neural-network.md) and the corrected field list is in [KI-084](../known-issues.md#ki-084).
- **Preconditions:** initialised network.
- **Threading:** main thread, no search running on this instance.
- **Caveats:** `models/` is not gitignored, so a saved file shows up as an untracked, uncommitted change. [KI-074](../known-issues.md#ki-074) records that and also expects `res://` to be read-only in exported builds, so saving should fail there (Unknown: no export was made here).

### `load_network`

- **Parameters:** same naming rule as `save_network`. Observed: a name without the suffix (`"probe_a"`) and a name with it (`"probe_b.nn"`) both load; `"res://models/probe_b.nn"` fails with "Cannot open file for reading: res://models/res://models/probe_b.nn".
- **Returns:** `true` on success. `false` if the file does not open, the magic is not `NNWB`, the version is not 1, or a weight or bias count disagrees with the layer sizes.
- **Effects:** replaces layer sizes, hidden activation ids, weights and biases with the file contents, sets the initialised flag, prints the architecture. Does not touch `use_neural_network`.
- **Preconditions:** **call `initialize_neural_network` first with identical layer sizes, then `load_network`.** The loader allocates only the activation buffers. The pre-activation, delta and gradient buffers come from the earlier initialisation. Observed: init then load, then `predict` and `train_single_example`, work. Load alone, then any one of `predict`, `evaluate` with the NN enabled, `run_iterative_deepening` with the NN enabled, or `train_on_current_position`, crashed the process with "Program crashed with signal 11" (exit code 134), each in its own process on a loaded `[781, 16, 1]` net ([KI-005](../known-issues.md#ki-005)). The same load-only `Agent` searched normally while `use_neural_network` was false (depth 1 returned `d2d3`). The order is not interchangeable: observed, calling `initialize_neural_network` after a successful load re-randomised the weights. In a fresh process, a `NeuralNet` initialised as `[4, 3, 1]` with `"relu"` gave `predict([1.0, 0.5, 0.25, 0.1]) == 0.48096159`; after `save_network`, `load_network` the prediction was unchanged, and after a second `initialize_neural_network([4, 3, 1], "relu")` it was 0.41820201 (identical in two runs; the figures depend on the unseeded RNG and the platform, [KI-073](../known-issues.md#ki-073)).
- **Failure behaviour:** a bad magic or version returns `false` before anything is cleared; observed, the existing network stayed initialised. A failure after that point (count mismatch, truncated file) leaves a cleared or partial network with `is_network_initialized()` false. Counts and sizes read from the file are not validated, so a corrupt header can abort the process ([KI-032](../known-issues.md#ki-032)).
- **Threading:** main thread, no search running on this instance.
- **Caveats:** loading a file of a different shape over an initialised network leaves stale-size buffers and can corrupt memory ([KI-005](../known-issues.md#ki-005)). The sequence `load_network`, `set_use_neural_network(true)`, then search is the one `computer_vs_computer.gd` runs in `setup_agents` whenever a load succeeds, with no initialise step, so it is the crash path that will surface once the path defect ([KI-006](../known-issues.md#ki-006)) is fixed. For exported games, [KI-074](../known-issues.md#ki-074) expects `res://` to be the read-only pack and `.nn` files not to be packed under the current export filters; Unknown here, because no export was made.

### `set_layer_weights`

- **Parameters:** `layer_index` selects a **weight layer** `i`, which connects `layer_sizes[i]` to `layer_sizes[i + 1]`. Valid range is 0 to `get_num_layers() - 1`; the last index is the output layer. `weights` is `layer_sizes[i + 1]` arrays (one per neuron) of `layer_sizes[i]` numbers each, indexed `[neuron][input]`. `biases` is `layer_sizes[i + 1]` numbers. The header comment calling index 0 "the first hidden layer" means the weights feeding it.
- **Returns:** nothing. Success prints "Layer N weights and biases set successfully"; every failure prints an error.
- **Effects:** overwrites the weights and biases of that layer. Gradient buffers are untouched.
- **Failure behaviour:** the outer array size and bias count are checked before writing, but each neuron row is checked inside the write loop. A bad row `k` returns after rows 0 to `k - 1` and their biases were already overwritten. Observed: a call with a bad second row changed `predict` ([KI-034](../known-issues.md#ki-034)).
- **Preconditions:** initialised network.
- **Threading:** one thread per instance.
- **Caveats:** there is no corresponding getter, so a script cannot read weights back or copy one network into another except through `save_network` and `load_network`.

### `set_activation_function`

- **Parameters:** `layer_index` is a **hidden** layer index (0 = first hidden layer) or `-1` for all hidden layers. The valid range is 0 to the hidden-layer count minus 1, where the hidden-layer count is `get_num_layers() - 1`. `activation_type` is `"linear"`, `"relu"`, `"sigmoid"` or `"tanh"`, case-insensitive (observed: `"TANH"` accepted).
- **Returns:** nothing. Success prints a confirmation line; failures print "Error: ...".
- **Effects:** changes the activation used in both the forward pass and backpropagation for that layer. The output layer cannot be changed.
- **Failure behaviour:** uninitialised network, an unknown activation string, or an out-of-range index print an error and change nothing. `-1` on a network with no hidden layer (for example `[4, 1]`) prints success and changes nothing (observed).
- **Threading:** one thread per instance.
- **Caveats:** changing the activation of a trained network changes its function without retraining. The file stores the ids, so `save_network` afterwards persists the change.

### `get_activation_function`

- **Parameters:** `layer_index`, a hidden layer index. Unlike `set_activation_function`, `-1` is not accepted (observed: prints "Error: Invalid layer index -1" and returns `""`).
- **Returns:** `"linear"`, `"relu"`, `"sigmoid"` or `"tanh"`. Returns `""` when the network is uninitialised, the index is out of range, or the stored id is outside 0..3. The output layer has no entry: for `[4, 3, 1]`, index 1 is invalid (observed).
- **Effects:** none beyond the error print.
- **Threading:** read-only; do not call while another thread trains or reloads this instance.

### `is_network_initialized`

Returns the initialised flag. True after a successful `initialize_neural_network` or `load_network`; false on a new instance and after a failed initialisation or failed late load. This is the only reliable success check for `initialize_neural_network`, and it does not guarantee that the training buffers exist (see `load_network`). Read-only.

### `get_layer_sizes`

Returns a new array of ints, for example `[781, 256, 128, 1]`, or `[]` for a new instance. After a failed initialisation it can return a phantom partial list while `is_network_initialized()` is false ([KI-034](../known-issues.md#ki-034)). Read-only.

### `get_num_layers`

Returns `len(layer_sizes) - 1`, the number of **weight layers** (connections), not the number of layers. Observed: `[4, 3, 1]` gives 2. Returns 0 for an empty network and can return a phantom value after a failed initialisation (observed: 1 after `[4, 3, 0, 1]`). The hidden-layer count, which bounds `set_activation_function` and `get_activation_function`, is `get_num_layers() - 1`. Read-only.

### `get_input_size`

Returns `layer_sizes[0]`, or 0 when empty. For an `Agent` network used in search this must be 781. Read-only, with the same phantom-state caveat as `get_layer_sizes`.

### `train_single_example`

- **Parameters:** `input_features`, numbers of length `get_input_size()`. `target_output`, expected in [0, 1] (not enforced or clamped here). `learning_rate`, the plain SGD step; a negative value ascends the loss.
- **Returns:** `(output - target)^2` computed by the forward pass before the update. With one output neuron this is the squared error, not an average. Returns `0.0` when the network is uninitialised (prints "Error: Network not initialized").
- **Effects:** one forward pass, gradient clear, backpropagation with delta `(output - target) * output * (1 - output)` at the output, and an immediate update of every weight and bias by `learning_rate * gradient`. No momentum, batching, clipping or regularisation. It does not require `use_neural_network` (only `Agent.train_on_current_position` and `train_on_batch` check that flag).
- **Failure behaviour:** on a width mismatch the forward pass prints and returns 0.5 without refreshing the activations. The code then computes the loss against 0.5 and still back-propagates the previous example's stale activations and applies a real weight step. Observed: after a successful `predict`, one call with a 2-element input on a `[4, 3, 1]` net (target 0.9, learning rate 0.5) printed the mismatch error, returned a loss of 0.15999998 and moved `predict` from 0.54432785511017 to 0.56843245029449 (first network in a fresh process, so the figures depend on the unseeded initial weights, [KI-073](../known-issues.md#ki-073); [KI-031](../known-issues.md#ki-031)). On a net that never ran a successful forward pass the stale activations are zero and the step is a no-op: observed, the `.nn` files saved before and after such a call were byte-identical, while they differed after the same call on a net that had run `predict`.
- **Preconditions:** initialised network; after `load_network` the initialise-first rule applies. A loaded network with no hidden layer survives `predict` but crashes here ([KI-005](../known-issues.md#ki-005)).
- **Threading:** mutates weights and buffers; never concurrently with a search or a `predict` on the same instance.
- **Caveats:** a saturated output (exactly 0.0 or 1.0) has a zero gradient for that sample ([KI-033](../known-issues.md#ki-033)). Observed on the first `[781, 16, 1]` relu network created in a fresh process (`train_on_current_position`, black view after 1. e4, `learning_rate = 0.001`): the returned loss and `predict` output were identical to 14 digits at steps 0, 1, 2 and 10, then declined (loss 0.00025958 at step 0, 0.00022909 at step 100, 0.00000215 at step 2999). A second network created in the same process behaved differently at the start: loss 0.00140896 at step 0, then 0.00133697 and an unchanged output (0.46343535) through step 10, and 0.00106773 at step 100. The step at which the output first moves therefore depends on the unseeded initial weights ([KI-073](../known-issues.md#ki-073)); treat the figures as one example run. Inferred: the output only changes when it crosses a lookup-table step, so very small learning rates show no movement at first even though the weights are being updated.

## Agent reference

| Method | Signature | Returns |
|---|---|---|
| `set_board` | `set_board(board: Board) -> void` | nothing |
| `get_board` | `get_board() -> Board` | the attached board or null |
| `evaluate` | `evaluate(color: int) -> int` | static score, see below |
| `evaluate_material` | `evaluate_material() -> int` | white-centric centipawns |
| `get_features` | `get_features() -> Array` | 781 floats or `[]` |
| `get_features_for_color` | `get_features_for_color(color: int) -> Array` | 781 floats or `[]` |
| `set_use_neural_network` | `set_use_neural_network(use_nn: bool) -> void` | nothing |
| `get_use_neural_network` | `get_use_neural_network() -> bool` | flag |
| `run_iterative_deepening` | `run_iterative_deepening(max_depth: int) -> Dictionary` | `{from, to, score, depth}` or `{}` |
| `get_best_move` | `get_best_move(depth: int) -> Dictionary` | `{from, to, score}` or `{}` |
| `train_on_current_position` | `train_on_current_position(color: int, learning_rate: float) -> float` | squared error |
| `train_on_batch` | `train_on_batch(positions: Array, targets: Array, learning_rate: float) -> float` | mean squared error |
| `score_to_target` | `score_to_target(material_score: int) -> float` | target in [0.01, 0.99] |

Each `Agent` starts with no board and `use_neural_network == false`. The search and evaluation methods run on the board you attach with `set_board`; they do not accept a FEN or a position argument.

### `set_board`

- **Parameters:** a `Board` node.
- **Effects:** stores a raw pointer, nothing else. The `Board` is not reparented, copied or tracked. Several `Agent`s may share one `Board` (CvC does). `null` and any non-`Board` object both store a null pointer: observed, `set_board(null)` and `call("set_board", Node.new())` both left `get_board()` null and `run_iterative_deepening(2)` returning `{}`, with no message ([KI-035](../known-issues.md#ki-035)).
- **Preconditions:** the `Board` should already be in the tree and set up with `setup_board`. `Board._ready()` resets to the start position, and a `Board` that was never added is empty with an inconsistent king cache and hash ([KI-066](../known-issues.md#ki-066)). A board edited with `set_piece_on_square` has stale piece lists, which `Agent` reads ([KI-022](../known-issues.md#ki-022)); load positions with `setup_board(fen)` instead.
- **Threading:** call before any search starts; never while a worker uses this `Agent`.
- **Caveats:** the pointer dangles if the `Board` is freed first (see [Board lifetime](#board-lifetime)).

### `get_board`

Returns the stored `Board`, or a null object when none is set or `set_board` received a non-`Board`. Observed: `agent.get_board() == board` is `true` after `set_board(board)`. Read-only.

### `evaluate`

- **Parameters:** `color`, 8 or 16 (see [Colours](#colours)). Only 16 changes behaviour, and only on the NN path.
- **Returns:** an integer score. With no board, `0`. Two paths:
  - **Material path** (when `use_neural_network` is false or the network is uninitialised): `evaluate_material()`, centipawns, **white-centric** and independent of `color`. Observed: in a position where white is up 700, both `evaluate(8)` and `evaluate(16)` returned `+700`, even with black to move. The header comment "from the given color's perspective" is wrong for this path ([KI-081](../known-issues.md#ki-081), [KI-028](../known-issues.md#ki-028)).
  - **NN path** (`use_neural_network` true and the network initialised): extracts features for `color`, runs the forward pass, then casts the float in [0, 1] to `int`. The result is `0`, or `1` only when the sigmoid saturates at exactly 1.0. Observed: `evaluate(8)` and `evaluate(16)` both returned 0 where material was +700, and search with such an `Agent` returned score 0 ([KI-002](../known-issues.md#ki-002)). The NN value is side-relative while search treats scores as white-centric ([KI-028](../known-issues.md#ki-028)).
- **Effects:** static evaluation of the current position only. No search, no game-over check, no draw detection. The NN path overwrites the feature and activation buffers.
- **Preconditions:** a board. A net whose input width is not 781 prints a mismatch line per call and returns 0 ([KI-031](../known-issues.md#ki-031)).
- **Threading:** do not call while a search runs on this `Agent`.

### `evaluate_material`

- **Parameters:** none (it takes no colour argument, contrary to older notes: [KI-081](../known-issues.md#ki-081)).
- **Returns:** white material minus black material in centipawns: pawn 100, knight 320, bishop 330, rook 500, queen 900, king 0. Positive favours white. `0` with no board. There are no positional terms, no quiescence and no draw scoring ([KI-070](../known-issues.md#ki-070)).
- **Effects:** none. It reads the board's piece lists, so it inherits stale-list errors ([KI-022](../known-issues.md#ki-022)).
- **Threading:** reads the shared `Board`; not while a search is mutating it.

### `get_features`

Returns the 781-element feature vector from white's point of view, the same as `get_features_for_color(8)`; `[]` with no board. Every element is a float, 0.0 or 1.0, in this order: twelve piece planes of 64 squares (white pawn to king, then black pawn to king; index `plane * 64 + square`), four castling flags, one side-to-move flag and eight en-passant file flags. The index table, the constants and verified examples are in [neural-network.md](../architecture/neural-network.md#feature-encoding-781-inputs) and are not repeated here. The en-passant bit is set after every double pawn push, even when no capture is possible ([KI-064](../known-issues.md#ki-064)).

- **Effects:** overwrites the instance feature buffer and returns a copy.
- **Threading:** not while a search runs on this `Agent`.

### `get_features_for_color`

Same vector as `get_features`, built for the side `color`. Only 16 selects the black view; any other value gives the white view ([KI-024](../known-issues.md#ki-024)). The black view is not the white view of the colour-reversed position, because the piece planes are not swapped ([KI-030](../known-issues.md#ki-030)); the rules and examples are in [neural-network.md](../architecture/neural-network.md#colour-argument-and-the-black-view). `[]` with no board. Effects and threading as `get_features`.

### `set_use_neural_network`

Sets the flag that selects the NN path in `evaluate` and gates `train_on_current_position` and `train_on_batch`. It does not check that the network is initialised or that its input width is 781 ([KI-031](../known-issues.md#ki-031)). With `true` and an uninitialised network, `evaluate` still falls back to material. Default is `false`. **Enabling it on a network that was loaded but never initialised is the crash path:** the next `evaluate`, search or `train_on_current_position` aborts the process (see [`load_network`](#load_network), [KI-005](../known-issues.md#ki-005)). Because NN evaluation currently yields 0 for every non-terminal leaf ([KI-002](../known-issues.md#ki-002)), enabling it makes search choose moves by ordering and tie-breaks, not by evaluation.

### `get_use_neural_network`

Returns the flag. Read-only.

### `run_iterative_deepening`

- **Parameters:** `max_depth`, a plain int. Depth 1 means each root move followed by a static evaluation (the terminal test runs before the leaf test, so a mate or stalemate at that horizon is still seen). Values below 1 return `{}` without searching ([KI-025](../known-issues.md#ki-025)); `computer_vs_computer.gd` uses `AI_DEPTH = 5` for move search and `DISTILLATION_SEARCH_DEPTH = 3`.
- **Returns:** a Dictionary with exactly these keys, all ints:

  | Key | Meaning |
  |---|---|
  | `from` | origin square, 0..63 |
  | `to` | destination square, 0..63 |
  | `score` | white-centric centipawns for the position after the move (positive = good for white, whichever side moves); a forced mate is `+/-(100000 - ply)` with ply counted from the root, so a mate in one is `99999` |
  | `depth` | the last iteration that produced a move, which is below `max_depth` when the search stopped early on a mate |

  Observed from the start position at `max_depth = 3`: `{ "from": 11, "to": 19, "score": 0, "depth": 3 }`. Observed from `6k1/5ppp/8/8/8/8/8/R3K3 w - - 0 1` at `max_depth = 4`: `{ "from": 0, "to": 56, "score": 99999, "depth": 1 }` (search stops once `|score| >= 99900`). The result is `{}` for no board, `max_depth < 1`, or no legal root move; observed for a checkmated side.
- **Effects:** resets killer moves and the history table, increments the TT age, writes entries into the shared static TT, and for each depth makes and unmakes moves in place on the attached `Board`. The position is restored: observed, `get_fen()` was unchanged. It does not touch `move_history`, the move clocks or `promotion_pending`, but the internal piece lists are permuted by make and unmake, so move order, and therefore tie-breaks among equal scores, depend on search history ([KI-067](../known-issues.md#ki-067)). The search does not play the move; apply it yourself.
- **Preconditions:** a `Board` attached with `set_board`, in a consistent state. A position where a side with pieces has no king is undefined behaviour ([KI-015](../known-issues.md#ki-015)).
- **Threading:** blocking, not cancellable. Run it on a worker thread and make no `Board`, `Agent` or other search call until it returns ([Pattern 2](#pattern-2-search-on-a-worker-thread), [KI-071](../known-issues.md#ki-071)).
- **Caveats:**
  - The side to move is the root maximiser (white) or minimiser (black); there is no colour parameter.
  - Score quality: material-only evaluation with no quiescence ([KI-070](../known-issues.md#ki-070)); the TT stores scores as `int16_t`, so a mate score read back from a transposition has the opposite sign ([KI-003](../known-issues.md#ki-003)), and the minimising branch stores some bounds as exact ([KI-004](../known-issues.md#ki-004)). A mate in one at the root is still found: the mating reply is a terminal node, `minimax_internal` returns `CHECKMATE_SCORE - ply` from its terminal test before any `tt_store` call, so a mated position never has a TT entry for the int16 wrap to corrupt (observed result above: `score` 99999 at `depth` 1).
  - The TT is shared and never cleared, so results depend on earlier searches in the process ([KI-027](../known-issues.md#ki-027)). Observed: from `4k3/8/2p5/3p4/8/8/8/3QK3 w - - 0 1`, a material `Agent` in a fresh process returned `{from: 3, to: 1, score: 700, depth: 2}`; when an NN-enabled `Agent` had searched the same position first, the material `Agent` returned `{from: 3, to: 35, score: 0, depth: 2}`, the queen for a pawn at score 0.
  - Promotion: the search tries four promotion pieces but returns only `from` and `to`; apply the move with `Board.make_move`, which always promotes to a queen ([KI-020](../known-issues.md#ki-020), [KI-065](../known-issues.md#ki-065)).
  - Repetition, insufficient material and the 50-move rule are invisible to search ([KI-018](../known-issues.md#ki-018)).
  - Mixing evaluators or perspectives across `Agent`s in one process is unsafe until the TT is per-`Agent` ([KI-027](../known-issues.md#ki-027)).

### `get_best_move`

A single fixed-depth root search: the same root loop as one iteration of `run_iterative_deepening`, without the loop over depths and without the early stop on mate. Returns `{from, to, score}` (no `depth` key, observed) or `{}`. Parameters, effects, scores and threading are as for `run_iterative_deepening`. No script in the repository calls it ([KI-069](../known-issues.md#ki-069)).

**Do not pass a depth below 1.** The search recurses with a negative depth whose leaf test is `depth == 0`, so it never reaches a leaf. Observed: on a fresh process with kings only, `get_best_move(0)` ended in "Segmentation fault" (exit code 139). With a warm TT it can instead return a stale entry ([KI-025](../known-issues.md#ki-025)). Proposed: clamp the depth in the calling script until the entry point validates it. `run_iterative_deepening` is safe at depth below 1 but returns `{}`.

### `train_on_current_position`

- **Parameters:** `color`, 8 or 16; the feature view and the sign of the target. `learning_rate`, as for `train_single_example`.
- **Returns:** the squared error from `train_single_example`, or `0.0` with no board, an uninitialised network, or `use_neural_network` false. Observed `0.0` in each of those cases, with no message.
- **Effects:** extracts the features for `color`, takes `evaluate_material()` as the teacher (negated when `color == 16`, so the target is side-relative), maps it through `score_to_target`, and takes one SGD step. The training signal is the material count, not a search result.
- **Preconditions:** `initialize_neural_network` (or an initialise-then-load) with 781 inputs, `set_use_neural_network(true)`, and a board.
- **Threading:** mutates the weights; the CvC scene runs it on the main thread after joining the search thread.
- **Caveats:** only the value 16 means black ([KI-024](../known-issues.md#ki-024)). Because evaluation truncates the output to an int, a net trained this way cannot influence search ([KI-002](../known-issues.md#ki-002)). Observed on the first `[781, 16, 1]` relu net created in a fresh process, for the position after 1. e4 viewed as black: loss 0.00025958, unchanged across the first steps at `learning_rate = 0.001` (see `train_single_example`; the figure depends on the initial weights).

### `train_on_batch`

- **Parameters:** `positions`, an array of feature arrays (each 781 floats, for example from `get_features_for_color`). `targets`, an array of floats in [0, 1] with the same length.
- **Returns:** the mean of the per-example squared errors, each measured before that example's own update. `0.0` when the network is uninitialised, `use_neural_network` is false, the arrays are empty, or their sizes differ (the last case prints "Error: positions and targets arrays must have the same size").
- **Effects:** a loop of `train_single_example`, in order, one weight update per example. It is not a minibatch gradient and does not shuffle.
- **Preconditions:** initialised network and `set_use_neural_network(true)`. A board is not required: observed, it trained on an `Agent` with no board.
- **Failure behaviour:** an element of `positions` that is not an array becomes an empty array, which takes the width-mismatch path, and the stale-activation update still happens: observed, `train_on_batch([5], [0.9], 0.5)` printed "Expected 4, got 0" and returned 0.16 ([KI-031](../known-issues.md#ki-031)).
- **Threading:** as `train_single_example`.

### `score_to_target`

Pure function: `1 / (1 + exp(-material_score / 600))`, clamped to [0.01, 0.99]. Observed: 0 gives 0.5, +300 gives 0.62246, -300 gives 0.37754, +1000 gives 0.84113, and +/-100000 give 0.99 and 0.01. The clamp only binds beyond about +/-2757 centipawns, so in practice only mate scores. The example values in the `agent.cpp` comment and in `TRAINING_GUIDE.md` are wrong ([KI-061](../known-issues.md#ki-061)). It uses no instance state and is safe from any thread. Its inverse is not implemented, which is part of why NN output cannot be fed back into search ([KI-002](../known-issues.md#ki-002)).

## Methods that exist in C++ but are not bound

None of these can be called from GDScript. Observed in the `ClassDB` method list.

| Symbol | Visibility | Note |
|---|---|---|
| `forward_pass` | protected in `NeuralNet`, so `Agent` can call it | Reached by `predict`, `train_single_example` and the NN path of `Agent::evaluate`, so every `evaluate` call and every search leaf with NN evaluation enabled runs it. |
| `backpropagate`, `update_weights`, `clear_gradients` | public in C++ | Reached only from `train_single_example`, and so from `train_on_current_position` and `train_on_batch`. |
| `extract_features` | private | Reached through `evaluate`, `get_features*` and training. |
| `tt_clear`, `tt_new_search`, `tt_store`, `tt_probe` | private | The TT cannot be cleared from a script ([KI-027](../known-issues.md#ki-027)). |
| `minimax_internal` and the move-ordering helpers | private | The only search entry points are `run_iterative_deepening` and `get_best_move`. |
| `score_move`, `sort_moves`, killer and history helpers | private | Ordering is not configurable. |

## Verified usage patterns

Each pattern below is a complete `extends Node` script. All were run in the scratch project through the runner in [Running a pattern](#running-a-pattern) (see [Verification record](#verification-record)) and produced the output described. They use the `Board` API from [api-board.md](api-board.md).

### Running a pattern

Observed: `--script res://pat1.gd` on an `extends Node` pattern printed only the version banner and hung until `timeout` killed it, with no error. Inferred: `--script` runs the script as the main loop, which must be a `SceneTree`, so the `Node` is never instantiated. Wrap the pattern in a `SceneTree` runner that instances it, keeps the process alive and quits. Save this as `run.gd` next to the pattern, in a scratch copy of `C.H.E.S.S/` that contains the built library and has been imported once (see below; build and import steps are in [getting-started.md](../development/getting-started.md)):

```gdscript
extends SceneTree

func _init() -> void:
	var path: String = OS.get_cmdline_user_args()[0]
	root.add_child(load(path).new())
	await create_timer(3.0).timeout  # Pattern 2 needs the process alive until its deferred handler runs
	quit()
```

```text
godot --headless --path <scratch copy> --editor --quit                      # once, builds the gitignored .godot/ cache
godot --headless --path <scratch copy> --script res://run.gd -- res://pat1.gd
```

Run the import first. Observed: on a copy that had the library but no `.godot/` directory, as in a copy of a fresh clone, the runner printed `Parse Error: Identifier "Board" not declared in the current scope` (then the same for `Agent`) and `Failed to load script "res://pat1.gd"`, and the process hung until `timeout` killed it (exit 124). After the import the same pattern ran. The first import with the library present can itself exit 134 and still leave a usable cache ([getting-started.md, section 4](../development/getting-started.md#4-import-the-project)).

Observed for Pattern 1 only: the same script attached to the root `Node` of a hand-written scratch scene and run as `godot --headless --path <scratch copy> --quit-after 20 res://<scene>.tscn` printed the same output. Patterns 2 to 4 were not run that way. Pattern 3 writes a file under `res://models/`, so never run it against the working tree.

### Pattern 1: attach a board, search, apply the move

```gdscript
extends Node

func _ready() -> void:
	var board := Board.new()
	add_child(board)  # Board._ready() resets to the start position, so set up afterwards
	board.setup_board("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1")

	var agent := Agent.new()
	add_child(agent)
	agent.set_board(board)

	var result: Dictionary = agent.run_iterative_deepening(3)
	if result.is_empty():
		# {} is ambiguous: no board, depth < 1, checkmate or stalemate
		print("no move; game over: ", board.is_game_over(), " result: ", board.get_game_result())
		return
	print("%s%s score %d depth %d" % [
		board.square_to_algebraic(result["from"]),
		board.square_to_algebraic(result["to"]),
		result["score"], result["depth"]])
	board.make_move(result["from"], result["to"])  # no legality check, always queens
	print(board.get_fen())
```

Observed output: `d2d3 score 0 depth 3`, then `rnbqkbnr/pppppppp/8/8/8/3P4/PPP1PPPP/RNBQKBNR b KQkq - 0 1`. The move is an ordering tie among equal-material moves, not a judgement ([KI-070](../known-issues.md#ki-070)). With the fool's-mate position `rnb1kbnr/pppp1ppp/8/4p3/6Pq/5P2/PPPPP2P/RNBQKBNR w KQkq - 1 3` in place of the start position, the empty branch printed `no move; game over: true result: 2`; a `{}` with `game over: false` would mean a missing board or an invalid depth ([Error reporting](#error-reporting)).

### Pattern 2: search on a worker thread

```gdscript
extends Node

var board: Board
var agent: Agent
var thread := Thread.new()

func _ready() -> void:
	board = Board.new()
	add_child(board)
	board.setup_board("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1")
	agent = Agent.new()
	add_child(agent)
	agent.set_board(board)
	thread.start(_search.bind(3))

func _search(depth: int) -> void:
	# Worker thread: no other code may call any Board or Agent method until this returns.
	var result: Dictionary = agent.run_iterative_deepening(depth)
	call_deferred("_on_search_done", result)

func _on_search_done(result: Dictionary) -> void:
	thread.wait_to_finish()  # join before touching the Board again
	if result.is_empty():
		return
	board.make_move(result["from"], result["to"])
	print(board.get_fen())

func _exit_tree() -> void:
	if thread.is_started():
		thread.wait_to_finish()  # a running search cannot be cancelled; this blocks
```

Observed: the deferred handler applied d2d3 and printed `rnbqkbnr/pppppppp/8/8/8/3P4/PPP1PPPP/RNBQKBNR b KQkq - 0 1`; a probe of the same shape that printed the worker's result showed `{ "from": 11, "to": 19, "score": 0, "depth": 3 }`. This mirrors `computer_vs_computer.gd`. Only one search may be in flight at a time because the transposition table is shared and unsynchronised ([KI-071](../known-issues.md#ki-071)).

### Pattern 3: initialise, train, save, load

Run this against a scratch copy of `C.H.E.S.S/` ([Running a pattern](#running-a-pattern)), not the working tree: `save_network("my_net")` creates `res://models/my_net.nn`, and `models/` is not gitignored ([KI-074](../known-issues.md#ki-074)). The last line deletes the file; the empty `models/` directory stays. A longer recipe with a `[781, 256, 128, 1]` net is in [neural-network.md](../architecture/neural-network.md#recipe-train-save-and-reload-in-a-scratch-project); this page owns the minimal call sequence.

```gdscript
extends Node

const LAYERS := [781, 16, 1]
const COLOR_BLACK = 16

func _ready() -> void:
	var board := Board.new()
	add_child(board)
	board.setup_board("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1")
	board.make_move(12, 28)  # 1. e4

	var trainer := Agent.new()
	add_child(trainer)
	trainer.set_board(board)
	trainer.initialize_neural_network(LAYERS, "relu")
	trainer.set_use_neural_network(true)  # train_on_current_position returns 0.0 without it
	var features: Array = trainer.get_features_for_color(COLOR_BLACK)
	print("predict before ", trainer.predict(features))
	for i in 3:
		print("loss ", trainer.train_on_current_position(COLOR_BLACK, 0.1))
	print("predict after ", trainer.predict(features))
	print("saved ", trainer.save_network("my_net"))  # writes res://models/my_net.nn

	var loader := Agent.new()
	add_child(loader)
	loader.set_board(board)
	loader.initialize_neural_network(LAYERS, "relu")  # first, with identical sizes
	print("loaded ", loader.load_network("my_net"))  # then load
	loader.set_use_neural_network(true)
	print("round trip equal ", trainer.predict(features) == loader.predict(features))
	print("train after load ", loader.train_on_current_position(COLOR_BLACK, 0.1))
	DirAccess.remove_absolute(ProjectSettings.globalize_path("res://models/my_net.nn"))  # clean up
```

Observed in a fresh process, with `trainer` the first network created (one example run: the figures depend on the unseeded initial weights, [KI-073](../known-issues.md#ki-073)):

```text
predict before 0.48388838768005
loss 0.00025958404876
loss 0.00022909318795
loss 0.00017381185899
predict after 0.48779240250587
saved true
loaded true
round trip equal true
train after load 0.00014902543626
```

The loss falls on each step and the output moves from 0.4839 to 0.4878; at `learning_rate = 0.001` neither moves for the first steps (see the caveat under `train_single_example`). The loss printed after the load equals the squared error of the trained output against the target 0.5 (material is level after 1. e4), so the loaded network carries the trained weights. Reversing the order (load, then initialise) throws away the loaded weights; omitting the initialise step crashes ([KI-005](../known-issues.md#ki-005)). An `Agent` with the network enabled still searches with constant-zero leaf scores (observed in a separate probe, [KI-002](../known-issues.md#ki-002)).

### Pattern 4: a standalone network with one training example

```gdscript
extends Node

func _ready() -> void:
	var net := NeuralNet.new()
	add_child(net)
	net.initialize_neural_network([4, 3, 1])  # default activation "sigmoid"
	if not net.is_network_initialized():
		return
	var x := [1.0, 0.0, 0.5, 1.0]
	for i in 3:
		var loss: float = net.train_single_example(x, 0.9, 0.5)
		print("loss %f output %f" % [loss, net.predict(x)])
```

Observed when run as the first network in a fresh process: the loss fell from 0.126503 to 0.095312 over the three calls while the output after each update rose from 0.568432 to 0.610944. The starting weights, and so these numbers, depend on the unseeded `rand()` state ([KI-073](../known-issues.md#ki-073)). `NeuralNet` is not tied to chess: any input width works. Only an `Agent` used for search needs 781 inputs.

### Calls that crash or corrupt state (observed)

| Call sequence | Result |
|---|---|
| `load_network("<saved net with a hidden layer>")` on an `Agent` that was not initialised first, then `predict`; or, with `set_use_neural_network(true)`, then `evaluate`, `train_on_current_position` or `run_iterative_deepening(1)` | process abort: "Program crashed with signal 11", exit code 134 ([KI-005](../known-issues.md#ki-005)) |
| `agent.get_best_move(0)` on a fresh process | segmentation fault, exit code 139 ([KI-025](../known-issues.md#ki-025)) |
| `train_single_example` or `train_on_batch` with a wrong-width input, on an instance that already ran a successful forward pass | prints the mismatch error, then moves the weights ([KI-031](../known-issues.md#ki-031)) |
| `initialize_neural_network([4, 3, 0, 1])` | prints an error and leaves a phantom `get_layer_sizes() == [4, 3]` ([KI-034](../known-issues.md#ki-034)) |

Failures that only return a sentinel or an error value are described under each method and in [Error reporting](#error-reporting); missing methods on `NeuralNet` are in [Which class has which method](#which-class-has-which-method). For symptom-to-fix lookup across build, load and training, see [troubleshooting.md](../development/troubleshooting.md), in particular [TRN-04](../development/troubleshooting.md#trn-04) for the load crash. For how the scenes use these calls and which of them are live, see [ui-and-scenes.md](../architecture/ui-and-scenes.md).

## Verification record

| Item | Detail |
|---|---|
| Environment | Godot 4.7.2 (Flatpak), `--headless --script`, Linux x86_64. Probes were `extends SceneTree` scripts; the four patterns, which `extend Node`, were run through the runner in [Running a pattern](#running-a-pattern). A scratch copy of `C.H.E.S.S/` with the prebuilt `libkCC_modules.linux.template_debug.x86_64.so` already in `C.H.E.S.S/bin/`; no build was run. The pattern runs need the copy to have been imported once ([Running a pattern](#running-a-pattern)). Nothing in the repository was modified apart from this page. |
| Signatures | Printed with `ClassDB.class_get_method_list(cls, true)`. The 12 `NeuralNet` and 13 `Agent` names equal the `D_METHOD` names in the two `_bind_methods` functions; no properties, signals or constants. |
| Patterns 1 to 4 | Run through the `SceneTree` runner. Pattern 3 was re-run in this form with `learning_rate = 0.1`, and Pattern 1 with a checkmated position to exercise its empty branch. Outputs quoted above. |
| Probes behind the "Observed" statements | Uninitialised-network sentinels; initialisation failures; activation getters and setters; `set_layer_weights` including a bad row; width-mismatch training; save and load including `sub/x`, a doubled `res://` path, a garbage file and load-then-initialise order; load without initialise, then `predict`, `evaluate`, `train_on_current_position` and a depth-1 search with the NN enabled, each crashing in its own process, and the same search with the flag off, which ran; `get_best_move(0)` (crash); a wrongly typed `call` argument (`SCRIPT ERROR`, method still ran); wrong-width `train_single_example` on a cold and a warm net (saved `.nn` files compared); `run_iterative_deepening` and `is_game_over` on a checkmate, a stalemate, the start position and depth 0; `set_board(null)` and a non-`Board` argument; feature indices in both colours; `evaluate` in both colours; shared-TT carry-over between a material `Agent` and an NN `Agent`; a threaded search. |
| Not verified | The `template_release` library, Windows and macOS builds, exported builds (read-only `res://`), the editor UI (including its error panel; every probe ran headless), any concurrent access (only serialised use was run), and timing and strength. Numeric outputs of random networks depend on the unseeded libc `rand()` state and the platform. |

Known gaps in this page are tracked in [known-issues.md](../known-issues.md). Where this page and a source comment disagree, the source behaviour described here wins. The comment and doc drift this page points out is registered in three places: the Agent items in [KI-081](../known-issues.md#ki-081), the `score_to_target` example values in [KI-061](../known-issues.md#ki-061), and the feature-encoding and turn-bit header comments in [KI-030](../known-issues.md#ki-030). The `set_layer_weights` header comment ("0 = first hidden layer", see [`set_layer_weights`](#set_layer_weights)) is not in the register.
