# Game design

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of README.md, C.H.E.S.S/CHANGELOGS.md, C.H.E.S.S/modules/agent.h and agent.cpp, neural_network.cpp (initialisation, activation setters, save path, forward pass and `_bind_methods`), zobrist.cpp, board_sheet.json, a visual check of the PNG art under C.H.E.S.S/assets, a parse of the binary headers of the two Aseprite sources in C.H.E.S.S/aseprite (layer and slice names only, pixels not viewed), every script and scene under C.H.E.S.S/scenes/, project.godot and the .gdextension manifest, plus runtime probes in Godot 4.7.2 (headless, scratch copy of the project with the prebuilt debug library): ClassDB method, property and signal listing for Board, NeuralNet and Agent, Agent evaluation and search calls, initial-weight and input-width probes (the initial-weight probe rerun in three separate processes), and a 60-second run of the CvC scene. **Audience:** contributors and maintainers.

The game described by the README is a design intent, not a specification. This document separates three things: what the README states, what the code does today, and what the README leaves undefined. Labels used: **README states** (quoted or tightly paraphrased), **Inferred:** (reasoned from code, not stated anywhere), **Proposed:** (a suggestion, not a decision), **Undefined** (the README is silent).

## Vision as stated in the README

The README's opening paragraph and its "What is C.H.E.S.S.?" section make four claims. Quotes are verbatim.

| Element | README states |
|---|---|
| Engine-building meta-game | "A unique chess engine building strategy game that transforms traditional chess into a competitive meta-game. Build, optimize, and battle with your own custom chess engines!" and "Instead of just playing chess, you become an engine architect." |
| Engine components as player choices | "Design intelligent chess AI agents from scratch, implementing algorithms like alpha-beta pruning, Zobrist hashing, move ordering strategies, and even neural network-based evaluation. Your engine-building choices directly impact competitive success." |
| Rosters, substitutions, game plans | "The game features multiplayer battles where you assemble teams of engines and face off tactically. Manage your roster, make strategic substitutions, develop game plans, and adapt to your opponent's strengths and weaknesses." |
| Aesthetic | "Built with charming pixel art visuals and a vibrant card-game aesthetic, C.H.E.S.S. blends the timeless depth of chess with modern strategy gaming." |

The README's "Planned Features" section states that its eleven listed features "are part of the vision but not yet implemented", and its "Known Limitations" list says there is no multiplayer networking, no progression or unlock system, no save/load for custom engines and "Limited to single-device play". The "Contributing" section names "Engine building UI, team management, multiplayer networking" as game-feature work and "Better move ordering, opening books, neural network integration" as engine work.

Caveats on the source:

- The README expands the name as "Competitive Hybrid Engine Strategy Simulator" but never says what "Hybrid" means. See [What does "Hybrid" mean](#what-does-hybrid-mean).
- Parts of the README's current-feature list are stale or inaccurate ([KI-059](../known-issues.md#ki-059)): it lists "material and positional evaluation" (the code evaluates material only, [KI-070](../known-issues.md#ki-070)), lists PvC as a working mode ([KI-001](../known-issues.md#ki-001), [KI-043](../known-issues.md#ki-043)) and omits the CvC scene. The vision paragraphs above are the only parts used here as intent.
- Nothing in the README, CHANGELOGS.md or the code defines rules for any meta-game element (economy, roster size, substitution, scoring). Those are listed in [Open design questions](#open-design-questions).

## Vision versus code

Verified by reading the sources and searching scripts, scenes, C++ sources and project.godot for terms such as card, roster, team, deck, economy, currency, unlock, upgrade, shop, matchmaking, lobby, tournament, multiplayer, spectator, replay, audio, sound and music (no matches), for networking classes (ENet, HTTP, WebSocket, multiplayer API: none) and for `user://` (no use anywhere). The project defines no autoloads and the C++ layer registers only three classes.

Everything the meta-game would sit on exists in some form: a rules engine (see [Board engine](../architecture/board-engine.md)), a search engine (see [Search and evaluation](../architecture/search-and-evaluation.md)) and a trainable network (see [Neural network](../architecture/neural-network.md)). Nothing above those layers exists: no networking, roster, engine definition, upgrade or economy code, and the two per-colour Agents in CvC are wired together in a script.

The only blocker in the register, [KI-001](../known-issues.md#ki-001), is in the PvC scene (it calls methods that exist only on `Agent`), not in the lower layers. The majors in the lower layers are [KI-002](../known-issues.md#ki-002) (NN evaluation returns 0 for every non-terminal leaf), [KI-003](../known-issues.md#ki-003) and [KI-004](../known-issues.md#ki-004) (transposition-table score and flag bugs) and [KI-005](../known-issues.md#ki-005) (a loaded net crashes on its first forward pass).

## Planned features: status and constraints

README wording in the first column. "Exists" was verified in source or by probe. "Constraints" gives register ids with a few words of context; the register has the full description. Hazards shared by every multi-engine feature are owned by [Constraints for running several engines in one process](#constraints-for-running-several-engines-in-one-process), and rows cite them by id.

| Planned feature (README) | Exists in code today | Missing | Constraints from the register |
|---|---|---|---|
| **Engine Building Mechanics**: "Player-driven AI construction and customization system" | No engine definition type and no builder UI. Building blocks are per-`Agent` state and call arguments ([Engine components](#engine-components)); CvC configures two Agents from top-of-script consts. | Engine description, builder UI, validation, per-component switches (only the network flag and the search entry point can be chosen today). | [KI-069](../known-issues.md#ki-069): duplicated search copies. [KI-036](../known-issues.md#ki-036): no error channel. [KI-034](../known-issues.md#ki-034): failed init leaves partial state. |
| **Team Management**: "Multi-engine roster with strategic deployment" | Nothing models a roster. CvC runs two Agents (one per colour) on one Board; the script picks the Agent from the side to move. | Roster data, deployment and substitution rules, UI, per-match engine selection. | [Shared-process constraints](#constraints-for-running-several-engines-in-one-process): [KI-027](../known-issues.md#ki-027), [KI-071](../known-issues.md#ki-071). [KI-028](../known-issues.md#ki-028), [KI-030](../known-issues.md#ki-030): an NN engine is tied to one colour. |
| **Multiplayer Battles**: "Online competitive matchmaking via universal server" | No networking code and no server component in the repo. PvP is two humans on one device. | Transport, server, identity, matchmaking, a rule for where engines execute. | [KI-039](../known-issues.md#ki-039): no stop flag or time limit on search. [KI-074](../known-issues.md#ki-074): no way to store or ship engine files in an export. Reproducibility: [KI-067](../known-issues.md#ki-067), [KI-073](../known-issues.md#ki-073) ([shared-process constraints](#constraints-for-running-several-engines-in-one-process)). |
| **Tournament Mode**: "Friend lobbies and exclusive tournaments" | Nothing. CvC plays one game per launch, shows the result in a label and prints it, and stores nothing. | Lobbies, brackets, scheduling, result storage. | [KI-037](../known-issues.md#ki-037): one game per launch. [KI-018](../known-issues.md#ki-018): no repetition or insufficient-material draws. [KI-007](../known-issues.md#ki-007): one draw code for stalemate and the 50-move draw. |
| **Engine Upgrades**: "Progressive unlock system for advanced algorithms" | No unlock state or progression (README: "No progression or unlock system"). The algorithms exist, but only two selections exist today: the `use_neural_network` flag and the choice of search entry point (`run_iterative_deepening` versus `get_best_move`). Alpha-beta, the table, move ordering and hashing have no switch ([Engine components](#engine-components)). | Component switches beyond those two, unlock state, a persistence location, a definition of the tiers. | [KI-002](../known-issues.md#ki-002): NN evaluation cannot improve play today. [KI-070](../known-issues.md#ki-070): material-only evaluation, so no positional tier. [KI-069](../known-issues.md#ki-069): each switch must be added to every search copy. [KI-074](../known-issues.md#ki-074): no writable location in exports. [KI-003](../known-issues.md#ki-003), [KI-004](../known-issues.md#ki-004): table bugs (Inferred: the table is not a strict upgrade today). |
| **Neural Network Training**: "Player-customizable machine learning models" | A trainable MLP (`NeuralNet`: layer sizes, hidden activations, SGD), `Agent.train_on_current_position` (material target), `train_on_batch`, `.nn` save and load, the 781-feature encoding, and the CvC harness with `TRAINING_MODE` 0, 1, 2. No player-facing UI. | NN evaluation that influences play, working persistence, a working search-derived training signal, any UI. | [KI-002](../known-issues.md#ki-002): leaf scores 0, so a trained net cannot change a move. [KI-006](../known-issues.md#ki-006), [KI-037](../known-issues.md#ki-037): the default CvC config cannot load, save or train. [KI-005](../known-issues.md#ki-005): a loaded net crashes on its first forward pass. [KI-029](../known-issues.md#ki-029): the distillation target is effectively constant. |
| **Advanced Move Ordering Options**: "Multiple strategies beyond MVV-LVA" | One fixed ordering, `Agent::score_move`: transposition-table move, promotions, MVV-LVA captures, two killers per ply, history heuristic, small castling bonus. More than the README's "MVV-LVA", but no strategy selector and no alternative. | A strategy abstraction, a selector, alternative strategies. | [KI-069](../known-issues.md#ki-069): duplicated search copies. [KI-067](../known-issues.md#ki-067): tie-breaks depend on search history. [KI-026](../known-issues.md#ki-026): shallow table stores overwrite deeper entries and their best moves. |
| **Performance Analytics**: "Detailed engine statistics and performance metrics" | The search result is `{from, to, score}` plus `depth` from iterative deepening. `Agent` has no node, cutoff or table-hit counters (verified in `agent.h` and `agent.cpp`). CvC (and PvC, which cannot run) time each search with `Time.get_ticks_msec` and print elapsed time, depth and score. The Perft scene prints nodes and nodes per second, which measures move generation, not search. | Search counters, a collection API, storage, display. | [KI-040](../known-issues.md#ki-040): the Perft scene only prints. No register entry covers the missing search counters. |
| **Spectator Mode**: "Watch engine battles unfold" | The CvC scene shows an engine game being played (board, a "thinking" label, a move/turn status label) when launched directly. It handles no input at all (no pause, speed or quit). | An observer role, a remote feed, playback controls. | [KI-039](../known-issues.md#ki-039): no quit key, and exit blocks on the search thread. [KI-075](../known-issues.md#ki-075): layout drift from PvP. [KI-037](../known-issues.md#ki-037): one game per launch. |
| **Replay System**: "Review and analyze past matches" | In-memory only. `Board.get_moves()` returns UCI-style strings (promotion letter appended); `get_fen()`, `setup_board(fen)` and `revert_move()` exist. PvP, PvC and Perft keep a `fen_history` and step back with the Left arrow. Nothing writes or reads a game record. | A record format, storage, a loader, forward stepping and an analysis view, a stored result. | [KI-074](../known-issues.md#ki-074): no writable location in exports. [KI-014](../known-issues.md#ki-014): `setup_board` does no validation and silently falls back to the start position. [KI-064](../known-issues.md#ki-064): FEN always carries the en-passant square after a double push. [KI-007](../known-issues.md#ki-007): PvP and PvC only print the result. |
| **Audio System**: "Sound effects and background music" | Nothing: no audio files (no .ogg, .wav, .mp3, .opus), no audio nodes, no bus layout or other `.tres`/`.res` resources in the project. | Everything. | None in the register. |

Vision elements that are not in the "Planned Features" list:

| Element | Exists in code today | Missing | Constraints |
|---|---|---|---|
| "make strategic substitutions", "develop game plans", "adapt to your opponent's strengths and weaknesses" | Nothing. Mechanically, which Agent searches a given move is the caller's choice (CvC picks by side to move), so switching engines between moves needs no engine change. | Definitions of substitution, game plan and adaptation (see [What is a roster or team](#what-is-a-roster-or-team)), and any opponent-information model. | [KI-027](../known-issues.md#ki-027): engines that alternate on one position read each other's cached scores ([shared-process constraints](#constraints-for-running-several-engines-in-one-process)). |
| Opening books (README "Contributing") | Not implemented; no book code in `agent.cpp` or `board.cpp`. | Everything. | None in the register. |

## Engine components

Inferred: the "engine components" a player might assemble are the algorithms the README names (alpha-beta pruning, Zobrist hashing, move ordering, iterative deepening, material versus network evaluation). The table states how each is or is not controllable from GDScript today. The search internals, including ordering stage scores and piece-value tables, are documented in [Search and evaluation](../architecture/search-and-evaluation.md); the full bound API is in [Agent and NeuralNet reference](../reference/api-agent-and-nn.md).

| Component | Implemented in | Scope | Toggle or setting through the bound API today | Notes |
|---|---|---|---|---|
| Alpha-beta pruning | `Agent::minimax_internal` and the root loops in `get_best_move` and `run_iterative_deepening` | Code path | None. Always on. There is no plain-minimax path. | Search logic exists in several copies, so a switch must be edited in each ([KI-069](../known-issues.md#ki-069)). |
| Search depth | Argument of `get_best_move(depth)` and `run_iterative_deepening(max_depth)` | Per call | The argument itself. Live callers pass constants: 5 (PvC, CvC), 3 (CvC distillation). | Depth is not validated ([KI-025](../known-issues.md#ki-025)). No stop flag or time limit ([KI-039](../known-issues.md#ki-039)); no node counter or node limit (verified absence in `agent.cpp`). |
| Iterative deepening | `Agent::run_iterative_deepening` | Entry point | Chosen by calling it instead of `get_best_move`; no flag. It adds a `depth` key to the result and stops early on a mate-range score. | `get_best_move` has no GDScript caller ([KI-069](../known-issues.md#ki-069)); it returns no `depth`. |
| Transposition table | `Agent::tt_store`, `Agent::tt_probe`, keyed by the Board hash | Process-wide static, 2^20 entries of 16 bytes ([KI-072](../known-issues.md#ki-072)) | None. Always probed and stored; not resizable; the clear function is private and unbound. | Shared by all Agents ([KI-027](../known-issues.md#ki-027)). Bugs: [KI-003](../known-issues.md#ki-003) (16-bit scores flip mate scores), [KI-004](../known-issues.md#ki-004) (min branch stores fail-highs as exact), [KI-026](../known-issues.md#ki-026) (shallow stores overwrite deeper entries). |
| Zobrist hashing | `zobrist.cpp`; `Board` maintains the hash incrementally | Board | None. The hash is not exposed to GDScript. | Keys come from a fixed seed in `zobrist.cpp`, so hashes are stable across runs. [KI-064](../known-issues.md#ki-064): the en-passant square is hashed after every double push, so rule-identical positions can hash differently. |
| Move ordering | `Agent::score_move`, `score_moves`, `sort_moves` | Killers and history are per Agent and cleared at the start of each search; the MVV-LVA table is static | None. Every stage is always on; stage scores are `#define` constants. | MVV-LVA uses its own piece-value constants, which differ from the material values; both are tabulated in [Search and evaluation](../architecture/search-and-evaluation.md). |
| Material evaluation | `Agent::evaluate_material` | Per Agent | The default. `evaluate_material()` and `evaluate(color)` are bound; the piece values are `#define` constants and cannot be changed at runtime. | White-centric, no positional terms, no quiescence ([KI-070](../known-issues.md#ki-070)). |
| Network evaluation | `Agent::evaluate` | Per Agent | `set_use_neural_network(bool)`. It takes effect only when a network is also initialised (see probe results below). | Every non-terminal leaf scores 0 ([KI-002](../known-issues.md#ki-002)). [KI-028](../known-issues.md#ki-028): the NN score is relative to the root colour while minimax is white-centric. |
| Network architecture | `NeuralNet` | Per instance | `initialize_neural_network(layer_sizes, activation)` (`activation` defaults to `"sigmoid"`), `set_activation_function(layer_index, activation_type)` for hidden layers, `set_layer_weights`, `load_network`. The output is always a single sigmoid (`NeuralNet::forward_pass`), so `activation` and `set_activation_function` affect hidden layers only. The input width is not checked at initialisation: `Agent` feeds 781 features (`NN_TOTAL_INPUTS`), and any other first-layer size makes every forward pass print an error and return 0.5 (see [Neural network](../architecture/neural-network.md)). | [KI-005](../known-issues.md#ki-005): a loaded net crashes on its first hidden-layer forward pass. [KI-032](../known-issues.md#ki-032): `.nn` loading is barely validated. [KI-034](../known-issues.md#ki-034): a failed initialise leaves partial state. |
| Network training | `NeuralNet`, `Agent` | Per instance | `train_single_example`, `Agent.train_on_current_position(color, learning_rate)`, `Agent.train_on_batch`. The learning rate is a per-call argument. | [KI-029](../known-issues.md#ki-029): the distillation target is effectively constant. [KI-031](../known-issues.md#ki-031): `train_single_example` ignores a failed forward pass. |
| Quiescence, null-move pruning, late-move reductions, aspiration windows, time management, draw detection in search | Not implemented | n/a | n/a | No such code in `agent.cpp`. See [KI-070](../known-issues.md#ki-070) and [KI-018](../known-issues.md#ki-018). |

The reachable runtime knobs are therefore: the depth argument, the choice of entry point, the `use_neural_network` flag, and the network's architecture, activations and weights. `Agent` binds 13 methods of its own plus the 12 it inherits from `NeuralNet` (ClassDB listing, Godot 4.7.2), with no properties and no signals of its own; nothing is configurable from the editor inspector either. Everything else (ordering stages and scores, piece values, table size, hashing, the algorithm set) is compiled in and changes only by editing C++ and rebuilding.

Probe results (scratch project, 2026-11-27):

- `set_use_neural_network(true)` on an Agent with no initialised network: `evaluate` and search still use material evaluation (queen-up position: `evaluate(8)` and `evaluate(16)` both returned 900).
- After `initialize_neural_network([781, 8, 1], "relu")` with the flag on: both calls returned 0 in that position ([KI-002](../known-issues.md#ki-002)); with the flag off, 900 again.
- Return shape and the promotion limitation of the search entry points: see [KI-020](../known-issues.md#ki-020) and the [Agent and NeuralNet reference](../reference/api-agent-and-nn.md).

Inferred: with [KI-002](../known-issues.md#ki-002) open, the only setting that changes play in a meaningful way is search depth; switching on the network changes play only by making move choice ordering-driven. Engines built from the current API therefore cannot yet differ in a way a player could build on.

### Constraints for running several engines in one process

- **Shared Board and table.** One Board is searched in place by whichever Agent holds it, and the transposition table is a single unsynchronised static. Concurrent searches, even on separate Boards, would share that table ([KI-071](../known-issues.md#ki-071)); live CvC is safe only because searches are serialised. An Agent holds a raw Board pointer with no lifetime tracking ([KI-035](../known-issues.md#ki-035)).
- **Cross-engine cache reads.** Engines with different evaluators or weights read each other's cached scores and best moves, and nothing clears the table ([KI-027](../known-issues.md#ki-027)).
- **Depth-only resource budget.** Equal-resource matches can be defined only by depth: there is no stop flag or time limit ([KI-039](../known-issues.md#ki-039)), and `Agent` has no node counter or node limit (verified in `agent.h` and `agent.cpp`; no register entry covers it).
- **Reproducibility.** The chosen move is not a pure function of the position: generation order changes with search history ([KI-067](../known-issues.md#ki-067)), and the shared table is never cleared. Initial network weights come from libc `rand()`, and no code in `modules/` or `scenes/` seeds it. Unknown: whether the host engine seeds libc `rand()` (its source was not checked). A probe on 2026-11-27 gave identical `predict` output for a fresh `[4, 3, 1]` net in three separate Godot 4.7.2 processes, so on that version the initial weights repeat from launch to launch; other versions were not checked. The random initialisation cannot be seeded or varied through the API, although weights can be set explicitly with `set_layer_weights` or `load_network`. Two nets created in one process differ only because they consume consecutive draws ([KI-073](../known-issues.md#ki-073)).

### Proposed: minimum before any component becomes toggleable

- Proposed: fix [KI-002](../known-issues.md#ki-002) before offering network evaluation as a selectable component.
- Proposed: reduce the duplicated search copies ([KI-069](../known-issues.md#ki-069)) before adding switches, so each flag is implemented once.
- Proposed: give each engine its own transposition table, or add a bound way to clear or isolate it, before two differently configured engines share a process ([KI-027](../known-issues.md#ki-027)).

Sequencing belongs in the [roadmap](../roadmap.md).

## Game modes today

| Mode | Scene | Purpose (source) | How it is reached | State today |
|---|---|---|---|---|
| PvP | `scenes/player_vs_player/player_vs_player.tscn` (logic in `board_0.gd`) | README: "Classic two-player chess on the same device". Inferred: also the most complete board UI (only PvP has auras, animated highlights and seasonal sprites, [KI-075](../known-issues.md#ki-075)). | The default main scene (`run/main_scene` in project.godot is this scene's uid). | Works: click-to-move with legal-move highlights, promotion picker, Left-arrow undo. No clocks; the result is only printed ([KI-007](../known-issues.md#ki-007)). Q or Esc quits. |
| PvC | `scenes/player_vs_computer/player_vs_computer.tscn` | CHANGELOGS (v0.1.0-pre-alpha): "Player Vs Computer with the heuristic engine with all the optimizations". | Running the scene directly. | Cannot work ([KI-001](../known-issues.md#ki-001), blocker). Even once repaired, the human always plays the side to move in the start FEN ([KI-038](../known-issues.md#ki-038)). |
| CvC | `scenes/computer_vs_computer/computer_vs_computer.tscn` | No source states one: README and CHANGELOGS do not mention CvC. Inferred from the script: engine against engine on one Board, plus the network training harness (`TRAINING_MODE` 0 none, 1 material-supervised, 2 search-distilled). | Running the scene directly. Not mentioned in README, CHANGELOGS or the menu. | Runs. One game per launch ([KI-037](../known-issues.md#ki-037)); both agents search at depth 5. With shipped constants the model load fails, both agents use material evaluation and training returns 0.0 ([KI-006](../known-issues.md#ki-006)). A 60-second probe on 2026-11-27 showed exactly that: two model-load errors, both agents reported "Neural Network Disabled", "Avg Loss: 0.000000" at move 10. |
| Perft | `scenes/perft_analysis/perft_analysis.tscn` | README: "Performance analysis tool for validating move generation accuracy" (listed under Game Modes). CHANGELOGS: "performance analysis for checking the board rules programming". | Running the scene directly. | Prints counts and compares them with nothing ([KI-040](../known-issues.md#ki-040)). |
| Main menu | `scenes/main/main.tscn` | From the code: a mode picker (PvP, PvC, Perft) with a start-FEN field. | Not reachable: the menu construction call is commented out ([KI-043](../known-issues.md#ki-043)). | Bypassed. It has no CvC button. |

All four mode scenes read an optional start position from the `start_fen` metadata on the scene-tree root. Only the main menu sets it, so without the menu only the standard start position is reachable.

Inferred mapping to the vision: PvP is plain chess and carries none of the meta-game. CvC is the closest existing prototype of an engine-versus-engine match and of the training loop behind "Neural Network Training". PvC (human against an engine) is not part of the README's vision text, though the README lists it as a current mode. Perft is tooling for the rules engine that every other mode depends on. For scene internals see [UI and scenes](../architecture/ui-and-scenes.md).

## Open design questions

The README does not decide any of the following. Each entry gives what the README says, why the decision matters and what it blocks. Register entries are context, not answers. Only the **README states** lines carry the README's content. The "Why it matters" and "Blocks" lines are design reasoning, Inferred unless a clause cites the code or a register entry.

### What does "building an engine" mean?

- **README states:** "Design intelligent chess AI agents from scratch, implementing algorithms like ..." and "Player-driven AI construction and customization system". Whether the player writes code, selects components, tunes parameters, trains weights, or a mix, is undefined.
- **Why it matters:** Inferred: it decides whether an engine is data (component selection, parameters, weights) or player-supplied code. Data matches the existing per-Agent state; executable player code does not exist in any form here and carries safety and multiplayer consequences.
- **Blocks:** the engine definition and save format, the builder UI, component switches, the upgrade system, and the execution model for multiplayer.

### What does "Hybrid" mean?

- **README states:** the name only; "Hybrid" is not defined. CHANGELOGS describes the first release as "Heuristic model with good old tree search".
- **Why it matters:** Inferred: the only hybrid in the code is learned evaluation inside classical alpha-beta search. If that is the intended meaning, network evaluation is central rather than optional.
- **Blocks:** priority of the [KI-002](../known-issues.md#ki-002) fix and the shape of the component taxonomy.

### Do humans still play chess moves in the target game?

- **README states:** "Instead of just playing chess, you become an engine architect." It also lists PvP and PvC as current modes and describes a click-to-move board. Whether human-played games remain in the final game is undefined.
- **Why it matters:** Inferred: it scopes the interactive UI (selection, highlights, promotion picker, undo) against a spectate-only UI.
- **Blocks:** whether repairing PvC ([KI-001](../known-issues.md#ki-001), [KI-038](../known-issues.md#ki-038)) is part of the target, and the direction of [visual and UI design](visual-and-ui-design.md).

### Economy and progression

- **README states:** "Progressive unlock system for advanced algorithms" and, under limitations, "No progression or unlock system". Undefined: currency or experience, unlock order and cost, whether progress is earned by match results, whether it persists per player, whether it can be lost.
- **Why it matters:** Inferred: it determines balance (can a cheap engine beat an unlocked one?), persistence needs, and whether a server must hold player state.
- **Blocks:** Engine Upgrades, the persistence format ([KI-074](../known-issues.md#ki-074)), matchmaking brackets, and the order in which components must be made toggleable.

### How do unlocks map to algorithms?

- **README states:** the algorithm list "alpha-beta pruning, Zobrist hashing, move ordering strategies, and even neural network-based evaluation", and, in Contributing, "opening books". Which items are tiers, which are parameters (for example depth), and which are always available is undefined.
- **Why it matters:** Proposed: fix the component list before the search is refactored for switches. Today there is no plain-minimax path, so a "no alpha-beta" baseline tier needs new code, and Zobrist hashing lives in `Board` rather than `Agent` ([Engine components](#engine-components)).
- **Blocks:** the component-switch refactor ([KI-069](../known-issues.md#ki-069)), content planning for algorithms that do not exist yet (opening books, alternative ordering strategies), and balance.

### What is a roster or team?

- **README states:** "assemble teams of engines", "Manage your roster", "make strategic substitutions", "develop game plans", "Multi-engine roster with strategic deployment". Undefined: team size; whether team members play simultaneously on separate boards or in sequence; when substitution can happen (between games, between moves, mid-game); what a game plan is (an opening choice, per-matchup settings, an engine-to-colour assignment) and what "adapt" requires the player to see about an opponent.
- **Why it matters:** Inferred: it defines match structure and any game state beyond a single Board. Mechanically, substitution between moves is already possible, but the shared table leaks one engine's results into the next ([KI-027](../known-issues.md#ki-027); see [shared-process constraints](#constraints-for-running-several-engines-in-one-process)).
- **Blocks:** the match runner, team and roster UI, the multi-engine API, and the decision on transposition-table ownership.

### How are engines scored and matched?

- **README states:** "Online competitive matchmaking" and "adapt to your opponent's strengths and weaknesses". Undefined: games per match, colour assignment, tie-breaks, rating system, matchmaking inputs, resource budgets, and how much of an opponent's build is visible.
- **Why it matters:** Inferred: fairness between engines needs a resource budget per engine. Today only depth is enforceable ([KI-039](../known-issues.md#ki-039); see [shared-process constraints](#constraints-for-running-several-engines-in-one-process)), and no search statistics exist to adjudicate on.
- **Blocks:** matchmaking, tournaments, leaderboards, balance, and Performance Analytics (which needs a decision on which metrics matter).

### What is multiplayer?

- **README states:** "Online competitive matchmaking via universal server", "Friend lobbies and exclusive tournaments", and currently "Limited to single-device play". "Universal server" is not defined.
- **Why it matters:** Inferred: the architecture follows from where engines run. Server-side execution needs deterministic, sandboxed engines; client-side execution needs a cheating model; live versus asynchronous play changes spectating and substitution.
- **Blocks:** all networking, server work, accounts, Tournament Mode, Spectator Mode over a network, and how engine files are transferred ([KI-074](../known-issues.md#ki-074)).

### Determinism requirements

- **README states:** nothing. **Undefined:** whether the same engine, position and seed must give the same move, and whether a seed is part of an engine definition.
- **Facts today:** Zobrist keys use a fixed seed, so hashes are stable. The chosen move depends on generation order that changes with search history ([KI-067](../known-issues.md#ki-067)), and the shared transposition table is never cleared ([KI-027](../known-issues.md#ki-027)). Initial random network weights were identical on every launch in the Godot 4.7.2 probe, and the random initialisation cannot be seeded through the API; weights can be set explicitly with `set_layer_weights` or `load_network` ([KI-073](../known-issues.md#ki-073)). Depth-only searches are free of wall-clock effects; a time-based limit would not be. Details: [shared-process constraints](#constraints-for-running-several-engines-in-one-process).
- **Why it matters:** Inferred: replays that can be verified, server-side adjudication, reproducible training and regression tests all assume that the same engine, position and seed give the same move.
- **Blocks:** verifiable replays, server-adjudicated matches, reproducible training runs, and a test strategy for search behaviour.

### Win conditions beyond chess results

- **README states:** nothing. The Board reports checkmate for either side, or a single draw code that covers both stalemate and the automatic 50-move draw ([KI-007](../known-issues.md#ki-007)). Repetition and insufficient material are not detected ([KI-018](../known-issues.md#ki-018)). Undefined: whether draws score, whether there is resignation or adjudication, whether resource exhaustion or illegal output loses, whether a team or match has a score above single games.
- **Why it matters:** Inferred: engine-versus-engine matches need unambiguous, finite outcomes. Today a dead-drawn game ends only at the 100-halfmove cap ([KI-018](../known-issues.md#ki-018)).
- **Blocks:** the match runner, tournament scoring, leaderboards, and any on-screen result display.

### Is the card-game aesthetic a mechanic or a style?

- **README states:** "a vibrant card-game aesthetic". The art in the repo is chess-piece art plus UI and background art, and none of it is card-shaped. The atlas `board_sheet` has 26 slices (12 piece sprites, two Santa-king variants, five highlight sprites named move, capture, selected, moved and moved_, seven aura sprites). The other art is `background.png` (mode-button art for PvP, PvC and Perft, small icons and panels), `board0.png` (the board) and `backgroundBGLayer_.png` (a layer export that looks blank white), plus the font `SheepyK4.ttc`. That was checked by viewing the PNG files. The two Aseprite sources in `C.H.E.S.S/aseprite/` were not rendered: parsing their binary headers listed 26 slice names in `board_sheet.aseprite` (the same as the atlas) and 21 layer names in `CHESS_UI.aseprite`, none mentioning cards, decks or hands, but their pixels were not viewed. Whether engines or components are presented as cards, and whether collection or draw mechanics exist, is undefined. Asset detail belongs to [visual and UI design](visual-and-ui-design.md).
- **Why it matters:** Inferred: if cards are a mechanic, UI scope, asset production and the economy change; if a style, it is a skin on a menu and roster screen.
- **Blocks:** UI design (see [visual and UI design](visual-and-ui-design.md)), asset production and, possibly, the economy.

### Where do player engines live, and can they be shared?

- **README states:** "No save/load functionality for custom engines". The only persistence code is `NeuralNet::save_network`, and a `.nn` file holds layer sizes, activation ids, weights and biases only: no name, no component selection, no search depth and no `use_neural_network` flag. Saving is blocked by [KI-006](../known-issues.md#ki-006) in CvC, and `res://` is read-only in exports with nothing using `user://` ([KI-074](../known-issues.md#ki-074)).
- **Why it matters:** Inferred: an engine that is more than weights needs a container format, a storage location and a loading path that survives export.
- **Blocks:** saved engines, rosters that persist between sessions, sharing or trading, and server-side storage.

### Proposed: order of decisions

These are suggestions about sequencing, not answers to the questions above.

- Proposed: decide "What does building an engine mean?" and the component list first. They gate the refactor of the search copies and the engine file format.
- Proposed: decide match outcomes and resource budgets (win conditions, scoring) before any match runner. A depth-only budget is the only enforceable one today.
- Proposed: treat networking and tournaments as downstream of single-process, repeatable engine-versus-engine matches; nothing in them can be tested until results are reproducible.

## Related documents

- [Search and evaluation](../architecture/search-and-evaluation.md), [Neural network](../architecture/neural-network.md) and [Board engine](../architecture/board-engine.md): how the engine layers work.
- [UI and scenes](../architecture/ui-and-scenes.md) and [Visual and UI design](visual-and-ui-design.md): the scene layer and the visual language.
- [Agent and NeuralNet reference](../reference/api-agent-and-nn.md): the bound API summarised in [Engine components](#engine-components).
- [Status](../status.md), [Roadmap](../roadmap.md), [Known issues](../known-issues.md) and [Glossary](../glossary.md).
