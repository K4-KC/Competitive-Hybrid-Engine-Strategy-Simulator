# Known issues and technical debt register

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of the sources, build scripts, workflows and configuration files, plus runtime probes where an entry's Evidence line says so (Godot 4.7.2 headless against a scratch copy of the project; standalone C++ harness for the board rules; scratch scripts). Findings were independently reviewed before inclusion; the Verification line of each entry gives the vote counts. A final correction pass re-checked the entries whose Evidence cites exact figures, or that had been flagged as unverifiable, against the current sources: the Evidence lines of KI-003, KI-005, KI-013, KI-020, KI-031, KI-034, KI-036 and KI-074 record the Godot 4.7.2 headless runs and standalone harness runs made for that pass. Figures from Python models that are not kept in the repository are not cited. **Audience:** contributors and maintainers.

This is the canonical list of defects, hazards, documentation drift and structural debt found in the repository at the commit above. Other documents link to entries here by id (for example [KI-001](#ki-001)). Ids are stable: do not renumber; add new entries at the end and mark old ones fixed instead of deleting them.

## How to read this register

| Field | Meaning |
|---|---|
| **Severity** | `blocker`: a crash, or a core mode that cannot work at all, on a live or default path. `major`: wrong chess results, silent data loss, a broken mode, or a release/CI hazard. `minor`: limited-impact bug or hazard. `info`: documentation drift or structural debt with no direct user impact. Reachability lowers a rating: a crash that no live or default path reaches is rated `major` or `minor` rather than `blocker` (for example [KI-005](#ki-005), [KI-025](#ki-025) and [KI-032](#ki-032)). |
| **Kind** | `bug`, `rules-bug`, `risk` (latent hazard), `tech-debt`, `missing-feature`, `build`, `ci`, `stale-doc`. |
| **Status** | `Open` unless stated. Update it when a fix lands. |
| **Where** | Source locations as `path:line` ranges at commit `cdb5f3b`. Paths under `godot-cpp/` are external (godot-cpp branch 4.5, a gitignored clone that is not tracked), and their line numbers hold only for that branch. |
| **Problem** | What is wrong, stated from the code. |
| **Evidence** | How the entry was checked. A named runtime run, harness, reproduction or simulation was executed during the audit (Godot 4.7.2 headless, a standalone C++ harness built from `board.cpp` against stub Godot types, bash or Python scratch scripts). Other Evidence lines rest on static reading, or on upstream sources that were read and not executed. A "Python model" re-implements the logic and was not run against the real binary; its scripts are not kept in the repository. |
| **Impact** | The consequence for contributors or users. |
| **Reachable from** | The live entry point that triggers the issue. Several entries are only reachable by running a scene directly, because the default launch is the PvP board. |
| **Proposed** | A proposed direction. It is not an agreed or reviewed plan. |
| **Verification** | How many independent reviewer votes upheld the finding across the reports consolidated into the entry, and any severity change the reviewers argued for. |

## Summary

| Severity | Count |
|---|---|
| blocker | 1 |
| major | 11 |
| minor | 50 |
| info | 22 |
| **Total** | **84** |

| Kind | Count |
|---|---|
| bug | 22 |
| build | 5 |
| ci | 10 |
| missing-feature | 6 |
| risk | 17 |
| stale-doc | 12 |
| tech-debt | 12 |

### Index

| ID | Severity | Kind | Area | Title |
|---|---|---|---|---|
| [KI-001](#ki-001) | blocker | bug | PvC scene / GDScript-C++ binding | PvC scene cannot work: NeuralNet has no set_board/run_iterative_deepening, _ready aborts and the game soft-locks after the first move |
| [KI-002](#ki-002) | major | bug | Agent evaluation / NN leaf scoring | NN evaluation is effectively constant 0: sigmoid output in [0,1] is cast to int in Agent::evaluate |
| [KI-003](#ki-003) | major | bug | Agent search / transposition table | TT stores scores as int16_t: mate scores come back with the opposite sign, and are not ply-normalised |
| [KI-004](#ki-004) | major | bug | Agent search / transposition table | TT min branch stores fail-high results as EXACT (no original_beta); flags are judged against pre-narrowing bounds |
| [KI-005](#ki-005) | major | bug | NeuralNet persistence / buffer allocation | load_network never allocates z_values/deltas/gradient buffers: predict/train on a loaded net crashes with SIGSEGV |
| [KI-006](#ki-006) | major | bug | NeuralNet persistence / CvC training harness | CvC model paths are double-prefixed (res://models/res://assets/...): no model can be loaded or saved |
| [KI-007](#ki-007) | major | missing-feature | PvP scene / game-end UX | Game result is only print()ed: live PvP shows no result, never locks play after game over, and cannot tell stalemate from a 50-move draw |
| [KI-008](#ki-008) | major | build | Build scripts | build_modules_macos.sh exits silently at the first build-count increment (set -e with ((BUILD_COUNT++))) |
| [KI-009](#ki-009) | major | ci | CI / release pipeline | CI never builds the GDExtension; the Godot export fails at the first preset in every matrix job |
| [KI-010](#ki-010) | major | ci | CI / release trigger | Release workflow fires on any branch and any CHANGELOGS.md edit; tag target and re-release behaviour are hazardous |
| [KI-011](#ki-011) | major | ci | CI / export presets | macOS preset exports to the project root, so CI's rename step fails on every macOS leg |
| [KI-012](#ki-012) | major | ci | CI / export presets | Release artifacts are double-zipped: Godot already writes a .zip, then godot-export wraps it again with 7z |
| [KI-013](#ki-013) | minor | bug | Board rules engine / castling | Castling rights are trusted: UI path ignores the king's real square, neither pipeline checks the rook, and bad targets index out of bounds |
| [KI-014](#ki-014) | minor | bug | Board rules engine / FEN | parse_fen/setup_board do no validation: silent start-position fallback, state leaks (turn), unvalidated ep and counts, uint8 clocks |
| [KI-015](#ki-015) | minor | risk | Board fast path / Agent search | King-less FEN makes the fast path and Agent search index attack tables with king square 255 (undefined behaviour) |
| [KI-016](#ki-016) | minor | risk | Board promotion protocol | promotion_pending is never cleared by revert_move/setup_board, there is no cancel, and commit_promotion turns unknown strings into queens |
| [KI-017](#ki-017) | minor | bug | Board game-end / clocks | halfmove_clock is uint8_t: wraps at 256 so the 50-move draw flips back to 'ongoing'; FEN clocks truncate |
| [KI-018](#ki-018) | minor | missing-feature | Board game-end / Agent terminal test | Game end does not detect repetition or insufficient material, and the search cannot see any draw rule |
| [KI-019](#ki-019) | minor | risk | Board UI-path move generation | UI-path legal-move queries are not turn-aware and emit phantom en-passant moves for the side not to move |
| [KI-020](#ki-020) | minor | bug | Agent search / Board move application | Search considers four promotion pieces but returns only from/to; Board.make_move always queens, so the played position can differ from the searched one |
| [KI-021](#ki-021) | minor | bug | Board perft | get_perft_analysis(0) never returns: uint8_t depth - 1 wraps to 255 |
| [KI-022](#ki-022) | minor | risk | Board public API / Agent feature extraction | Bound set_piece_on_square desyncs piece lists and king cache and accepts arbitrary bytes; stale list entries become negative-index writes in feature extraction |
| [KI-023](#ki-023) | minor | risk | GDScript-C++ binding (all bound classes) | Bound methods coerce arguments silently: uint8_t parameters wrap modulo 256, and type-mismatched calls still run the method |
| [KI-024](#ki-024) | minor | risk | Board / Agent API conventions | Board colour parameters (0/1) and Agent colour parameters (8/16) mix silently: wrong-convention calls return wrong results |
| [KI-025](#ki-025) | minor | risk | Agent search entry points | Search entry points do not validate depth: get_best_move(depth <= 0) recurses until stack overflow, run_iterative_deepening(<= 0) returns {} |
| [KI-026](#ki-026) | minor | tech-debt | Agent search / transposition table | TT replacement always overwrites same-key entries, so deeper entries and their best moves are lost to shallower stores |
| [KI-027](#ki-027) | minor | risk | Agent transposition table / CvC | One static transposition table is shared by every Agent, never cleared and ignoring age: scores from other evaluators, perspectives and older weights are served |
| [KI-028](#ki-028) | minor | bug | Agent evaluation / search integration | NN leaf score is root-colour-relative while minimax is white-centric: a black-root search would be inverted |
| [KI-029](#ki-029) | minor | bug | CvC training harness | Distillation mode (TRAINING_MODE 2) trains toward a constant target and with the wrong sign for the black agent |
| [KI-030](#ki-030) | minor | bug | Agent feature extraction | Feature mirroring for black flips ranks but does not swap piece planes (while castling and turn are swapped); header comments wrong |
| [KI-031](#ki-031) | minor | bug | NeuralNet training | train_single_example ignores a failed forward pass and back-propagates stale activations |
| [KI-032](#ki-032) | minor | bug | NeuralNet .nn load/save | .nn loader and initializer do almost no validation: unchecked counts, zero-layer header aborts the process, a failed load wipes the live network |
| [KI-033](#ki-033) | minor | risk | NeuralNet activation functions | LUT sigmoid hard-saturates to exactly 0.0/1.0 (zero output gradient) and indexes the LUT with an undefined cast for NaN |
| [KI-034](#ki-034) | minor | bug | NeuralNet setup API | initialize_neural_network leaves a phantom layer_sizes on failure; set_layer_weights half-applies before erroring |
| [KI-035](#ki-035) | minor | risk | Agent / Board ownership | Agent.set_board stores a raw Board* with no lifetime tracking, and a non-Board object silently nulls it |
| [KI-036](#ki-036) | minor | tech-debt | Error handling across Board, Agent, NeuralNet | The C++ layer has no ERR_PRINT/ERR_FAIL anywhere: failures are stdout prints or sentinel returns that collide with valid values |
| [KI-037](#ki-037) | minor | bug | CvC training harness config flow | CvC default config (LOAD_MODELS_ON_START=true) can never train: the NN-init branch is gated behind the load flag |
| [KI-038](#ki-038) | minor | missing-feature | PvC scene | PvC: AI-first branch is dead code, the human cannot choose a colour, and game over is console-only |
| [KI-039](#ki-039) | minor | risk | Scene threading / exit handling | PvC, CvC and Perft have no quit key and exiting joins the worker thread with no cancellation |
| [KI-040](#ki-040) | minor | missing-feature | Perft scene | Perft scene only prints counts: no expected-value check, final-depth-only divide, dead analysis_queued logic |
| [KI-041](#ki-041) | minor | bug | PvP input handling | Left-arrow undo has no key-echo guard: holding the key rewinds many moves and reprints the whole FEN history each time |
| [KI-042](#ki-042) | minor | bug | PvP highlights / animation | spawn_move_highlight calls add_animation('default') on a fresh SpriteFrames that already has one: two engine errors per move |
| [KI-043](#ki-043) | minor | stale-doc | main.gd / CHANGELOGS.md / README | Main menu cannot reach any mode in default or exported builds, and CHANGELOGS/README advertise PvC and Perft anyway |
| [KI-044](#ki-044) | minor | bug | main.gd / main.tscn | If the main menu is re-enabled: typing a FEN containing q/Q quits the game, main.tscn keeps a 512x512-era layout, and invalid FENs are silently replaced |
| [KI-045](#ki-045) | minor | ci | CI export step | deploy.yml passes undeclared inputs export_preset/additional_args to godot-export v5.2.1, so every matrix job exports all three presets |
| [KI-046](#ki-046) | minor | ci | CI supply chain | Third-party actions are tag/branch pinned; the secret-bearing itch.io action is pinned to @master |
| [KI-047](#ki-047) | minor | ci | CI deploy.yml Discord step | deploy.yml Discord notification builds JSON with sed, swallows HTTP errors and has a stale thumbnail repo name |
| [KI-048](#ki-048) | minor | ci | CI discord-commits.yml | discord-commits.yml interpolates branch names and PR titles directly into shell, and fork PRs fail on the empty webhook secret |
| [KI-049](#ki-049) | minor | ci | CI discord-commits.yml | discord-commits.yml commit embeds repeat the head commit's file list and can exceed Discord limits |
| [KI-050](#ki-050) | minor | ci | CI / Godot version | CI exports with Godot 4.5 while the project is saved by 4.7 (was 4.6 at the initial commit); 4.5 logs runnable errors from the 4.7 presets |
| [KI-051](#ki-051) | minor | build | macOS export preset | macOS preset: the .so extension library is never signed and signing and notarization are disabled |
| [KI-052](#ki-052) | minor | bug | Export presets metadata | Exported Windows exe and macOS app carry placeholder version and no publisher metadata (1.0.0.0 / 1.0.0, blank company, product, description) |
| [KI-053](#ki-053) | minor | build | Native-library packaging (Linux) | Locally built Linux extension binaries import glibc 2.38 (Fedora 43 toolchain) and will not load on older distros |
| [KI-054](#ki-054) | minor | build | Build scripts | build_modules.sh assumes Linux/WSL (nproc, OSXCross darwin25.1) and prints a stale '.dylib' message; README sends Mac users to it |
| [KI-055](#ki-055) | minor | risk | Repo hygiene / licensing | No LICENSE file although README declares MIT; asset licences unstated |
| [KI-056](#ki-056) | minor | risk | Repo conventions | Commit history contains Co-Authored-By trailers that the project's own no-attribution rule forbids |
| [KI-057](#ki-057) | minor | stale-doc | README | README Stockfish section and project tree describe a directory and tool that do not exist |
| [KI-058](#ki-058) | minor | stale-doc | README | README install steps, project tree and prerequisites do not match the repo layout |
| [KI-059](#ki-059) | minor | stale-doc | README | README feature/limitation claims diverge from the code (NN 'placeholder', no save/load, 4.5, tabs, CvC, draws) |
| [KI-060](#ki-060) | minor | stale-doc | TRAINING_GUIDE.md | TRAINING_GUIDE has stale source links and model paths, wrong save/load examples and a wrong 'Models Not Saving' entry |
| [KI-061](#ki-061) | minor | stale-doc | TRAINING_GUIDE.md / agent.cpp | TRAINING_GUIDE and the agent.cpp comment give wrong score_to_target example values; the clamp and black negation are undocumented |
| [KI-062](#ki-062) | minor | stale-doc | TRAINING_GUIDE.md | TRAINING_GUIDE claims NN-driven search, tactical learning and an 'always 0.5' troubleshooting entry that contradict the implementation |
| [KI-063](#ki-063) | info | tech-debt | Board rules engine / two pipelines | Fast and UI/Array pipelines agree on every legal position tested; duplication is the only standing risk |
| [KI-064](#ki-064) | info | tech-debt | FEN emission / Zobrist hashing | En-passant square is stored, emitted in FEN and Zobrist-hashed after every double pawn push, even when no enemy pawn can capture |
| [KI-065](#ki-065) | info | risk | Board move application (AI path) | Board.make_move() trusts its caller: no legality, turn or promotion_pending check, always promotes to queen |
| [KI-066](#ki-066) | info | tech-debt | Board lifecycle | Board._ready() discards any FEN set before add_child; an un-added Board is empty with king cache 4/60, all castling rights and hash 0 |
| [KI-067](#ki-067) | info | tech-debt | Piece lists / determinism | Piece-list swap-remove reorders pieces on every make/unmake, so move-generation order and equal-score tie-breaking depend on search history |
| [KI-068](#ki-068) | info | tech-debt | Agent search / terminal handling | Terminal test (is_king_in_check + has_legal_moves) runs at every node and interior nodes generate moves twice |
| [KI-069](#ki-069) | info | tech-debt | Agent search / code duplication | Search logic exists in four copies: root loops are identical, max/min branches differ only in direction and TT flags; get_best_move has no GDScript caller |
| [KI-070](#ki-070) | info | missing-feature | Agent evaluation / move selection | Evaluation is material-only with no positional terms, quiescence or draw scoring, so equal-material choices come from move-ordering ties |
| [KI-071](#ki-071) | info | risk | Concurrency / shared Board and TT | Search mutates the shared Board and an unsynchronised static TT; live CvC is safe only because searches are strictly serialised |
| [KI-072](#ki-072) | info | tech-debt | Extension lifecycle | Static TT is allocated with new[] and never freed; uninitialize_chess_ai_module is empty |
| [KI-073](#ki-073) | info | risk | NeuralNet initialisation | initialize_neural_network uses unseeded libc rand(): identical initial weights on every launch |
| [KI-074](#ki-074) | info | risk | Model persistence / export presets | Model files: models/ is not gitignored, res:// is read-only in exports with no user:// fallback, and include_filter would not ship .nn files |
| [KI-075](#ki-075) | info | tech-debt | Per-scene drift vs PvP | PvC, CvC and Perft draw the board at the viewport's top-left with a 1px art/grid offset and no background; input and layout have drifted from PvP |
| [KI-076](#ki-076) | info | tech-debt | player_vs_player.gd, window_dpi.gd, PvP scene, assets | Dead and orphaned code, assets and scene nodes in the live PvP area |
| [KI-077](#ki-077) | info | tech-debt | Project config / asset pipeline | Asset and export pipelines depend on editor plugins that are not in the repo (Aseprite Wizard, Itch.io export options) |
| [KI-078](#ki-078) | info | build | SConstruct / gdexample.gdextension | SConstruct/manifest output-name contract: several scons options and ARM hosts produce unloadable names |
| [KI-079](#ki-079) | info | missing-feature | Repo hygiene | No PR-time CI, tests, issue/PR templates, CONTRIBUTING or dependency automation; orphan and template files are tracked |
| [KI-080](#ki-080) | info | stale-doc | Documentation accuracy / thread safety | CLAUDE.md 'No Board call is read-only' is overbroad: only legal-move queries mutate; the real hazard is data races from a worker thread |
| [KI-081](#ki-081) | info | stale-doc | Documentation / agent.h / agent.cpp | Doc and comment drift around Agent: evaluate_material 'color arg', TT size, sort comment, tt_age semantics |
| [KI-082](#ki-082) | info | stale-doc | Documentation accuracy | An uncommitted CLAUDE.md revision said the 16px-tile board is 144px wide; it is 128px (8 x 16) |
| [KI-083](#ki-083) | info | stale-doc | Documentation accuracy | CLAUDE.md cites commit 7e857b4, which is not in HEAD's history |
| [KI-084](#ki-084) | info | stale-doc | TRAINING_GUIDE.md file format | TRAINING_GUIDE .nn format description omits count fields and per-layer structure |

## Blocker findings

<a id="ki-001"></a>
### KI-001 — PvC scene cannot work: NeuralNet has no set_board/run_iterative_deepening, _ready aborts and the game soft-locks after the first move

**Severity:** blocker · **Kind:** bug · **Area:** PvC scene / GDScript-C++ binding · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:31`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:82-88`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:235-236`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:414-418`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:435`, `C.H.E.S.S/modules/neural_network.cpp:846-864`, `C.H.E.S.S/modules/agent.cpp:873-896`
- **Problem:** PvC declares `var neural_net: NeuralNet`, calls `NeuralNet.new()`, then `set_board` and `run_iterative_deepening`, which are bound only on Agent. The runtime error at line 85 aborts _ready() before setup_ui(): thinking_label and promotion_panel stay null and no pieces are drawn. White can still make one move (Board._ready reset the start position); make_ai_move() then sets ai_thinking=true (417) and crashes on `thinking_label.visible` (418). No thread starts, ai_thinking never clears, and _input returns at line 236 forever (undo included). Even if line 85 were fixed, line 435 would fail the same way on the worker thread.
- **Evidence:** Runtime transcript from one audit probe (Godot 4.7.2 headless): 'Invalid call. Nonexistent function set_board in base NeuralNet' at _ready:85; after clicking e2 then e4: promotion_panel and thinking_label null, then an 'Invalid assignment ... visible ... on a base object of type Nil' error at make_ai_move:418 and ai_thread null. Independent reviewers re-derived each step statically.
- **Impact:** PvC, advertised in README and CHANGELOGS, is unplayable and freezes after the first human move. The scene has no watchdog and no quit key.
- **Reachable from:** Only by running res://scenes/player_vs_computer/player_vs_computer.tscn directly; the default launch is PvP and the main menu is disabled (main.gd:25).
- **Proposed:** Declare `var neural_net: Agent` and use Agent.new(). Guard thinking_label (or set ai_thinking only after the UI nodes are verified) and clear ai_thinking if the worker errors.
- **Verification:** Consolidated from 2 reports; 6 reviewer votes upheld the defect (4 kept blocker, 2 suggested major because the scene is off the default launch path). Blocker rating kept by reviewer majority.

## Major findings

<a id="ki-002"></a>
### KI-002 — NN evaluation is effectively constant 0: sigmoid output in [0,1] is cast to int in Agent::evaluate

**Severity:** major · **Kind:** bug · **Area:** Agent evaluation / NN leaf scoring · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:505-520`, `C.H.E.S.S/modules/agent.cpp:380-392`, `C.H.E.S.S/modules/agent.cpp:787-808`, `C.H.E.S.S/modules/neural_network.cpp:169-197`, `C.H.E.S.S/modules/neural_network.h:76-85`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:153-169`
- **Problem:** Agent::evaluate returns `static_cast<int>(forward_pass(...))`. forward_pass always ends in a LUT sigmoid in [0,1] (exactly 1.0 only for pre-activation >= 8), so every non-terminal leaf scores 0. Training cannot fix it: targets are clamped to [0.01,0.99], keeping pre-activations near +/-4.6. Search then picks by move ordering (TT move, queen promotions, MVV-LVA captures; the root's strict > keeps the first move) and only sees forced mates and stalemate. Targets are sigmoid(cp/600), a scale the search never sees; the inverse is never applied. Trace: from 4k3/8/2p5/3p4/8/8/8/3QK3 w the NN agent plays Qxd5 (queen for a pawn) at score 0. The shared static TT can also serve these zeros to a material-eval agent (see [KI-027](#ki-027)).
- **Evidence:** Runtime (one audit probe): [781,16,1] relu net with set_use_neural_network(true): eval(8)=0, eval(16)=0 while material=-500; NN search from the start position returned score 0. Independent reviewers traced agent.cpp:505-520, neural_network.cpp:193-197 and the LUT statically.
- **Impact:** With the NN enabled, play is ordering-driven and a trained net cannot influence moves, so heuristic and distillation training cannot improve strength. TRAINING_GUIDE claims ('preserve/gain material') are false. Not hit by default: default CvC falls back to material eval because model loading fails.
- **Reachable from:** computer_vs_computer.tscn when set_use_neural_network(true): LOAD_MODELS_ON_START=false with TRAINING_MODE=1, or once [KI-006](#ki-006) is fixed. PvC would hit it once repaired.
- **Proposed:** Invert score_to_target (cp = 600*logit(clamp(p,0.01,0.99))) and convert from side-relative to white-centric before returning from evaluate.
- **Verification:** Consolidated from 4 reports; 9 of 12 reviewer votes upheld major, 3 suggested minor (dormant under default config). CLAUDE.md notes the int cast but not the always-0 consequence.

<a id="ki-003"></a>
### KI-003 — TT stores scores as int16_t: mate scores come back with the opposite sign, and are not ply-normalised

**Severity:** major · **Kind:** bug · **Area:** Agent search / transposition table · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.h:29`, `C.H.E.S.S/modules/agent.h:58-67`, `C.H.E.S.S/modules/agent.cpp:156-190`, `C.H.E.S.S/modules/agent.cpp:341-365`, `C.H.E.S.S/modules/agent.cpp:372-378`, `C.H.E.S.S/modules/agent.cpp:444-497`, `C.H.E.S.S/modules/agent.cpp:659`, `C.H.E.S.S/modules/agent.cpp:740`
- **Problem:** Terminal mates return +/-(CHECKMATE_SCORE - ply) with CHECKMATE_SCORE=100000. tt_store does `static_cast<int16_t>(score)`, so a mate score returns with the OPPOSITE sign (99997 -> -31075, -99997 -> +31075). An EXACT hit returns that value directly, so a mate-bearing node revisited by transposition makes the search score a won line as about -310 pawns (or a lost one as +310). Only EXACT hits return the flipped value; ALPHA/BETA entries wrap into looser bounds. Separately, mate scores are stored ply-absolute with no +/-ply conversion on store or probe, so a distance cached at one ply is reused at another (always overstating how close the mate is, because the depth gate only admits hits stored at a shallower ply). Widening to int32 alone will still leave mate distances wrong. Entries persist across moves and agents (probe ignores age, tt_clear is never called).
- **Evidence:** ctypes arithmetic for the wrap (99997 becomes -31075). Runtime (Godot 4.7.2 headless against the prebuilt Linux debug library, default material eval, a fresh process per run): 8/R7/2R5/8/8/8/2K5/5k2 w is a forced mate in 3 (an exhaustive search over Board's fast path in a scratch harness finds no mate in 1 or 2 and a mate in 3), yet run_iterative_deepening(d) for d = 5, 6 and 7 returned a7a1 with score 1000 (a material score, no mate score), so the real binary misses this mate. No int32 control build was run, so attributing the miss to the wrap is Inferred from the source reading in Problem. An earlier reviewer Python model also reported misses on this position and on 7K/1rr5/8/3R4/8/8/8/6k1 w across tie-break seeds; its script is not kept and its counts were not reproduced, so they are not cited here.
- **Impact:** Mate finding and mate avoidance are unreliable whenever a mate-bearing EXACT entry is hit. A root mate-in-1 is still found because root loops do not take TT cutoffs. Reachable only through CvC.
- **Reachable from:** computer_vs_computer.tscn via run_iterative_deepening (default material eval). PvC and the PvP scene never reach it.
- **Proposed:** Widen TTEntry.score to int32 and apply the standard mate-score ply normalisation (store score+ply / probe score-ply for |score| above CHECKMATE_SCORE-MAX_PLY); clear the TT or compare age on probe.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld (major on the int16 report, minor on the ply-normalisation report; set to major because the sign flip dominates). CLAUDE.md records the wrap but not the sign inversion.

<a id="ki-004"></a>
### KI-004 — TT min branch stores fail-high results as EXACT (no original_beta); flags are judged against pre-narrowing bounds

**Severity:** major · **Kind:** bug · **Area:** Agent search / transposition table · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:337`, `C.H.E.S.S/modules/agent.cpp:345-365`, `C.H.E.S.S/modules/agent.cpp:452-453`, `C.H.E.S.S/modules/agent.cpp:489`, `C.H.E.S.S/modules/agent.cpp:497`
- **Problem:** The max branch classifies its normal exit with `best_score <= original_alpha ? ALPHA : EXACT`, but the min branch ends with an unconditional tt_store(..., TT_FLAG_EXACT) and there is no original_beta. A min node whose children all fail high (max children returning lower bounds >= beta) stores that lower bound as EXACT; a later probe with a different window returns it directly and mis-prunes. original_alpha is also captured before the TT narrows alpha/beta, but that second flaw is weak (harmless for depth-consistent entries). The bug needs a min node with remaining depth >= 2 and a finite beta, so it first appears at root depth 5 for a white root (depth 4 for black), not depth 3.
- **Evidence:** Static trace of the min/max copies. Not reproduced on the real binary. A reviewer's Python port of the TT logic reportedly produced wrong root values on random transposing trees at white-root depth 5 and none with the BETA-flag fix; the script is not kept, so its counts are not cited here. Effect on real chess move choice not measured.
- **Impact:** TT returns undervalued minimax values and can pick weaker root moves; entries persist because the TT is never cleared. CvC AI_DEPTH=5 reaches it.
- **Reachable from:** computer_vs_computer.tscn via run_iterative_deepening; get_best_move has no caller.
- **Proposed:** Capture original_alpha and original_beta after TT narrowing; in the min branch store BETA when best_score >= original_beta; consider a single negamax to remove the max/min duplication.
- **Verification:** 3 of 3 reviewers upheld the defect; 2 kept major, 1 lowered to minor (dev-harness only, unmeasured). Depth threshold corrected by independent reviewers. Major rating kept by reviewer majority.

<a id="ki-005"></a>
### KI-005 — load_network never allocates z_values/deltas/gradient buffers: predict/train on a loaded net crashes with SIGSEGV

**Severity:** major · **Kind:** bug · **Area:** NeuralNet persistence / buffer allocation · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.cpp:563-692`, `C.H.E.S.S/modules/neural_network.cpp:316-336`, `C.H.E.S.S/modules/neural_network.cpp:38-115`, `C.H.E.S.S/modules/neural_network.cpp:720-791`, `C.H.E.S.S/modules/neural_network.cpp:812-842`, `C.H.E.S.S/modules/agent.cpp:505-520`
- **Problem:** z_values, deltas, weight_gradients and bias_gradients are sized only in initialize_neural_network. load_network clears the rest, re-sizes only `activations`, then sets network_initialized=true. Every hidden-layer forward function (relu, sigmoid, linear, tanh) then indexes the empty z_values (null-page SIGSEGV). A loaded net with no hidden layer survives predict but train_single_example crashes at `deltas[output_layer][0]`. Loading over an already-initialised net of a different shape leaves stale-size buffers (heap overflow). The CLAUDE.md workaround is order-sensitive: initialize_neural_network must run BEFORE load_network with identical sizes, because running it afterwards re-randomises the loaded weights. Agent::evaluate uses the NN whenever use_neural_network && network_initialized, so a search crashes on the first leaf.
- **Evidence:** Runtime (Godot 4.7.2 headless, scratch copy of the project, re-run during the review of this register): a fresh NeuralNet loads a saved [10,4,1] net (load_network returns true), then predict -> 'Program crashed with signal 11'; a saved [10,1] net loads and predict returns a value (0.5414 in the re-run; initial weights are random, so the figure varies), then train_single_example -> signal 11. Independent reviewers traced all four forward variants and backprop statically.
- **Impact:** Once [KI-006](#ki-006) is fixed and a .nn exists, the first leaf evaluation on the worker thread takes down the whole process with no GDScript-level error. Latent today because every CvC load fails first.
- **Reachable from:** computer_vs_computer.gd setup_agents (138, 146, 175-176) once a load succeeds; any script calling load_network then predict/evaluate/train.
- **Proposed:** Factor buffer allocation (activations, z_values, deltas, gradients) into one helper used by both initialize_neural_network and load_network; clear training buffers at the start of load.
- **Verification:** Consolidated from 5 reports (4 code reports plus the CLAUDE.md wording); every reviewer upheld the defect. The 'blocker' rating on one report was lowered to major by 3 of 3 reviewers (latent, documented workaround).

<a id="ki-006"></a>
### KI-006 — CvC model paths are double-prefixed (res://models/res://assets/...): no model can be loaded or saved

**Severity:** major · **Kind:** bug · **Area:** NeuralNet persistence / CvC training harness · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.cpp:489-493`, `C.H.E.S.S/modules/neural_network.cpp:564-568`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:20-22`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:134-170`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:175-176`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:552-568`
- **Problem:** save_network and load_network build `res://models/` + filename and append .nn only if absent. CvC passes res://assets/models/white_agent.nn, giving res://models/res://assets/models/white_agent.nn; the open fails and the function prints and returns false. With the default const LOAD_MODELS_ON_START=true both loads fail (one error line per agent), both agents fall back to material eval, and the init branch (lines 155-169) is never reached, so the nets are never initialised: training returns 0.0 each move while the example counter still grows, and the game-end save fails at 'Cannot save uninitialized network'. With LOAD_MODELS_ON_START=false and TRAINING_MODE=1 the nets train but the save fails because the doubled path's parent directory does not exist, losing the weights. TRAINING_MODE=2 can never load its required models. Neither models/ nor assets/models/ exists and no .nn is tracked. Bare names such as 'white_agent' work.
- **Evidence:** Runtime (headless CvC): 'Error: Cannot open file for reading: res://models/res://assets/models/white_agent.nn' then 'White agent model not found or failed to load. Using material evaluation.' Independent reviewers confirmed the control flow statically; the write failure under LOAD=false is inferred from Godot's FileAccess behaviour.
- **Impact:** CvC training, persistence and model reuse cannot work with the shipped constants in any configuration. TRAINING_GUIDE documents the same failing call pattern.
- **Reachable from:** computer_vs_computer.tscn at _ready (setup_agents) and at game end (save_trained_models).
- **Proposed:** Pass bare names from GDScript or make C++ accept full res:// and user:// paths (prefer user:// for writes). Initialise a fresh net whenever a load fails and training is requested.
- **Verification:** Consolidated from 3 reports; 8 of 9 reviewer votes upheld major, 1 suggested minor. Independent reviewers noted failures are printed (not fully silent) and that under defaults the save fails earlier at the uninitialised check.

<a id="ki-007"></a>
### KI-007 — Game result is only print()ed: live PvP shows no result, never locks play after game over, and cannot tell stalemate from a 50-move draw

**Severity:** major · **Kind:** missing-feature · **Area:** PvP scene / game-end UX · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_player/board_0.gd:396-402`, `C.H.E.S.S/scenes/player_vs_player/board_0.gd:186-234`, `C.H.E.S.S/scenes/player_vs_player/player_vs_player.tscn:20-113`, `C.H.E.S.S/modules/board.cpp:1328-1365`, `C.H.E.S.S/modules/board.cpp:1501-1513`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:550-567`
- **Problem:** check_game_over() in board_0.gd only calls print(). The scene tree has no result Label (only background, board0, and two hidden nodes), there is no game_over flag, _input gates only on is_promoting, and Board.attempt_move has no game-over guard. Checkmate and stalemate stop play only implicitly (the mover has no legal targets; pieces still select). A 50-move draw (halfmove_clock >= 100) stops nothing: moves keep being accepted and the draw line reprints until a pawn move or capture. Result 3 prints 'Draw / Stalemate!' for both causes. There is no restart or return-to-menu; LEFT-undo still works after game over. PvC is print-only too (its AI stops on game over, but the human is locked out by the turn check); CvC does show a status label and sets game_finished.
- **Evidence:** Native harness (real board.cpp against stub Godot types): after the clock reached 100, 400 further plies were accepted; after fool's mate get_game_result()==2 and the mated side's attempt_move returned 0. GDScript read statically by all independent reviewers.
- **Impact:** In an exported fullscreen build stdout is invisible, so players get no visible end-of-game feedback in the default scene, and a drawn game is not terminal.
- **Reachable from:** Live default scene: board_0.gd after every move (_input) and promotion (_on_promotion_selected). PvC has the same pattern but is broken separately.
- **Proposed:** Add a game_over state that shows an on-screen result and blocks board input (keep undo), distinguish stalemate from the 50-move draw, optionally have Board expose a reason code.
- **Verification:** Consolidated from 3 reports; all independent reviewers upheld the gap. One report was rated major (2 of 3 kept it, 1 minor), the other two minor; set to major because it affects the only default scene.

<a id="ki-008"></a>
### KI-008 — build_modules_macos.sh exits silently at the first build-count increment (set -e with ((BUILD_COUNT++)))

**Severity:** major · **Kind:** build · **Area:** Build scripts · **Status:** Open

- **Where:** `build_modules_macos.sh:15`, `build_modules_macos.sh:62-63`, `build_modules_macos.sh:84`, `build_modules_macos.sh:91`
- **Problem:** The native macOS builder enables `set -e`, then counts selected builds with `[ "$BUILD_DEBUG" = true ] && ((BUILD_COUNT++))` (and the same for release). BUILD_COUNT starts at 0, the post-increment evaluates to 0 and (( )) returns status 1; as the last command of the && list it triggers errexit. This happens for every menu choice that selects a build, before the summary and before any scons call. Lines 84 and 91 (`((CURRENT_BUILD++))`) would fail the same way once the first bug is fixed.
- **Evidence:** Reproduced lines 15 and 51-63 in a scratch script under GNU bash 5.3: inputs '', 1, 2 and 12 all exit 1 silently; fixing only 62-63 still exits at line 84 before the first (stubbed) scons call; fixing 62, 63, 84 and 91 gives a full run. macOS bash 3.2 not available (same semantics expected).
- **Impact:** The only script meant for native macOS builds never builds anything and prints no error. Running scons directly (as CLAUDE.md recommends) is the working path.
- **Reachable from:** Manual invocation on macOS; not referenced by any workflow.
- **Proposed:** Use BUILD_COUNT=$((BUILD_COUNT+1)) or ((++BUILD_COUNT)) at lines 62, 63, 84 and 91, or drop set -e and check scons exit codes explicitly.
- **Verification:** 3 of 3 reviewers upheld; 2 kept major, 1 lowered to minor because direct scons is a workaround. Major rating kept by reviewer majority.

<a id="ki-009"></a>
### KI-009 — CI never builds the GDExtension; the Godot export fails at the first preset in every matrix job

**Severity:** major · **Kind:** ci · **Area:** CI / release pipeline · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:26-102`, `.gitignore:37-39`, `.gitignore:45`, `C.H.E.S.S/bin/gdexample.gdextension:8-13`, `C.H.E.S.S/export_presets.cfg:13-15`
- **Problem:** deploy.yml has no scons, godot-cpp, cache or artifact step, and `C.H.E.S.S/bin/*` and `/godot-cpp` are gitignored (only the manifest and its uid are tracked), so a CI checkout has the manifest and none of the six libraries it names. In Godot 4.5-stable (Inferred from upstream source, not executed) the GDExtension export plugin registers the matching library with add_shared_object() without an existence check; the PC exporter then fails on da->copy ('Failed to copy shared object') and the editor exits with EXIT_FAILURE; godot-export throws '1 or more exports failed'. Each matrix job therefore dies at the windows preset before any zip, itch push or release (a macOS-only export would swallow the copy error and ship without the dylib). The binaries were tracked at the tag of the only release, v0.1.0-pre-alpha (`git ls-tree v0.1.0-pre-alpha` lists six libraries under `C.H.E.S.S/bin/`; c516f65 removed them), and the current squashed lineage never tracked them. As observed on 2026-11-27 that release has two assets (a Windows zip created 2025-12-25 and a macOS zip uploaded 2026-05-10) and no Linux asset; how they were produced is Unknown.
- **Evidence:** Static trace through Godot 4.5-stable and godot-export v5.2.1 sources read from upstream copies (external, not this repository); git ls-files lists only the manifest and uid under bin/. Not run with 4.5-stable or in CI. A headless export with Godot 4.7.2 (not 4.5) of a scratch copy of the project without the libraries logged `ERROR: GDExtension: Failed to copy shared object` for the missing library. As observed on 2026-11-27 the Actions history contained only `Notify Discord on key GitHub events` runs and no Build and Release run.
- **Impact:** A push touching CHANGELOGS.md starts a workflow that errors in all three jobs and publishes nothing. If the failure were bypassed, shipped builds could not load Board, Agent or NeuralNet.
- **Reachable from:** Live: deploy.yml Godot Export step on any push touching C.H.E.S.S/CHANGELOGS.md.
- **Proposed:** Build the extension per platform in CI (older-glibc container for Linux, MinGW for Windows, osxcross or a macOS runner for macOS) and stage the outputs in C.H.E.S.S/bin/ before export; correct CLAUDE.md.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld major. CLAUDE.md's 'ships without the native library' is wrong about the failure mode: the export fails instead (see Problem).

<a id="ki-010"></a>
### KI-010 — Release workflow fires on any branch and any CHANGELOGS.md edit; tag target and re-release behaviour are hazardous

**Severity:** major · **Kind:** ci · **Area:** CI / release trigger · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:3-6`, `.github/workflows/deploy.yml:14-15`, `.github/workflows/deploy.yml:34-60`, `.github/workflows/deploy.yml:162-169`
- **Problem:** `on: push: paths: [C.H.E.S.S/CHANGELOGS.md]` has no branches filter, workflow_dispatch, environment gate or concurrency group, and the workflow has `contents: write`. Any push touching the file builds and publishes to itch.io (BUTLER_API_KEY), creates or updates a GitHub release and posts to Discord (DISCORD_WEBHOOK). The version is the first `## ` line and a '-' marks a prerelease. softprops/action-gh-release gets no target_commitish, so a NEW tag lands on the default-branch tip, not the pushed commit; for an existing tag (v0.1.0-pre-alpha, which points at e680255, not on main) the tag stays while release assets are overwritten with the pushed branch's build. A typo fix re-runs everything and re-pings Discord. The three matrix legs also run the release step in parallel against the same tag.
- **Evidence:** Workflow read in full; upstream softprops and butler sources checked. History shows 23 'version test' commits (Dec 2025) exercising the trigger repeatedly. Not run-tested here.
- **Impact:** A feature-branch changelog edit can publish a public build under a tag that points elsewhere. CLAUDE.md already warns not to edit the file outside a release.
- **Reachable from:** Any push to any branch touching C.H.E.S.S/CHANGELOGS.md.
- **Proposed:** Restrict to branches: [main] or tags, add workflow_dispatch/dry-run, set target_commitish to the pushed SHA, add a concurrency group.
- **Verification:** 3 of 3 reviewers upheld the hazard; 2 kept major, 1 lowered to minor (accident footgun for a single-maintainer repo). Major rating kept by reviewer majority.

<a id="ki-011"></a>
### KI-011 — macOS preset exports to the project root, so CI's rename step fails on every macOS leg

**Severity:** major · **Kind:** ci · **Area:** CI / export presets · **Status:** Open

- **Where:** `C.H.E.S.S/export_presets.cfg:16`, `C.H.E.S.S/export_presets.cfg:91`, `C.H.E.S.S/export_presets.cfg:141`, `.github/workflows/deploy.yml:98-100`, `.github/workflows/deploy.yml:107-139`, `.gitignore:49-50`
- **Problem:** Windows and Linux presets use export_path 'exports/...zip' but the macOS preset uses './C.H.E.S.S. - ... (macOS).zip' (dirname '.'). With use_preset_export_path and archive_output, godot-export v5.2.1 copies each archive to `<project>/dirname(export_path)`, so macos.zip lands in C.H.E.S.S/macos.zip. The Rename step requires C.H.E.S.S/exports/macos.zip and exits 1, so the macOS leg deterministically fails (fail-fast: false lets Windows and Linux continue). This is a regression: at e680255 the macOS path was 'exports/...', and the change to './C.H.E.S.S. - ... (macOS).zip' appears in two pre-squash commits, 37f4b6c ('pvp scene fix test') and 8a676f6 ('feat: HiDPI support and Godot 4.6 upgrade'), neither an ancestor of HEAD. The .gitignore comment acknowledges the project-root output.
- **Evidence:** godot-export v5.2.1 src/file.ts (moveBuildsToExportDirectory) and main.ts read by independent reviewers (upstream source, external); the original 'unverified' hedge was resolved to confirmed. Not executed.
- **Impact:** CI never produces a macOS artifact; a stray zip is left in the project root. Latent today because the export step fails earlier (see [KI-009](#ki-009)).
- **Reachable from:** CI release path only.
- **Proposed:** Give the macOS preset an exports/ export_path (and fix the .gitignore note), or make the rename step look in C.H.E.S.S/ for macOS.
- **Verification:** Consolidated from 2 reports (one major, one minor); 6 of 6 reviewer votes upheld the mechanism. Severity set to major from the higher report (2 of 3 kept it).

<a id="ki-012"></a>
### KI-012 — Release artifacts are double-zipped: Godot already writes a .zip, then godot-export wraps it again with 7z

**Severity:** major · **Kind:** ci · **Area:** CI / export presets · **Status:** Open

- **Where:** `C.H.E.S.S/export_presets.cfg:16`, `C.H.E.S.S/export_presets.cfg:91`, `C.H.E.S.S/export_presets.cfg:141`, `.github/workflows/deploy.yml:98-100`, `.github/workflows/deploy.yml:107-139`, `.github/workflows/deploy.yml:149-157`
- **Problem:** All presets set export_path to a .zip. Godot 4.5's Windows, Linux and macOS exporters write a ZIP when the path ends in zip (exe, pck and the extension library all go inside). godot-export with archive_output: true then runs `7z a <name>.zip builds/<name>/*`; its only skip is platform 'mac osx' (the Godot 3 name; Godot 4 writes 'macOS'), so every preset is re-zipped. windows.zip contains 'C.H.E.S.S. - ... (Win).zip' which contains the game. The Rename step wraps and renames that outer zip and passes it to butler and softprops. Unverified (butler's source was not available for re-checking): butler's single-zip unwrapping is reported to apply only to directories, so it would not rescue a file. The macOS leg never reaches publish (see [KI-011](#ki-011)), so Windows and Linux are the affected assets.
- **Evidence:** godot-export v5.2.1 src/file.ts and dist and the Godot 4.5 exporter sources were re-read; the butler walkutil ResolveSingleZipDir claim rests on an upstream read that could not be re-checked. Not run-tested. The two assets of v0.1.0-pre-alpha (as observed on 2026-11-27: a Windows zip created 2025-12-25 and a macOS zip uploaded 2026-05-10, see [KI-009](#ki-009)) were not downloaded or opened, so whether they are double-zipped is Unknown.
- **Impact:** GitHub Release and itch.io assets are zips whose only content is another zip; the itch app would have no executable to launch (unverified). Latent while the export step fails earlier.
- **Reachable from:** Live: deploy.yml Godot Export, Rename and Publish steps.
- **Proposed:** Set export_path to the .exe, .x86_64 or .app form and let godot-export zip it, or drop archive_output and use the Godot-made zip. Verify layout with unzip -l in CI.
- **Verification:** 3 of 3 reviewers upheld the mechanism; 2 kept major, 1 lowered to minor (latent, never run). Major rating kept by reviewer majority.

## Minor findings

<a id="ki-013"></a>
### KI-013 — Castling rights are trusted: UI path ignores the king's real square, neither pipeline checks the rook, and bad targets index out of bounds

**Severity:** minor · **Kind:** bug · **Area:** Board rules engine / castling · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1031-1075`, `C.H.E.S.S/modules/board.cpp:1136-1158`, `C.H.E.S.S/modules/board.cpp:1451-1453`, `C.H.E.S.S/modules/board.cpp:664-694`, `C.H.E.S.S/modules/board.cpp:752-771`, `C.H.E.S.S/modules/board.cpp:878-881`, `C.H.E.S.S/modules/board.cpp:323-337`
- **Problem:** can_castle_kingside/queenside hard-code king square 4 or 60 and test only the right flag, empty path and unattacked squares; add_castling_moves appends pos+2 / pos-2 for whichever king asked. The fast path guards with pos == king_pos, the UI path does not; neither checks that a rook stands on the corner, and make_move_internal/make_move_fast read squares[from+3]/[from-4] unconditionally. parse_fen copies rights without checking placement. Effects: (a) a king on d1 with the K right gets a phantom f1 castle in the UI path only; (b) KQkq with no rooks castles with no rook and, because piece byte 0 is treated as black, appends a phantom entry to the BLACK piece list (in the fast path the make adds a phantom at the destination square, f1 or d1, and the unmake removes that one but adds another at the rook's original corner, h1 or a1, so the first make plus unmake of each castle leaves one net phantom there; only repeats of the same castle are count-neutral afterwards; the entry also persists after UI moves; a later piece on that square generates wrong-side moves and a bogus white-king feature); (c) a king on a1 with the Q right yields target -2 (which narrows to 254) and a king on h8 with the k right yields 65, so selecting the king makes would_be_in_check_after_move read and write squares[254] (past the end of Board) or squares[65] (past the 64-entry array) and index attack tables out of range; a king on b1 with Q or on g8 with k gets no castle target, because its own square fails the empty-path test. attempt_move and make_move reject end >= 64, so the bad target cannot be played.
- **Evidence:** Audit harness: '4k3/8/8/8/8/8/8/3K3R w K' UI lists d1f1, fast does not; '4k3/8/8/8/8/8/8/4K3 w KQkq' leaves black_piece_count 2 after e1g1. Harness re-run on '4k3/8/8/8/8/8/8/4K3 w KQkq' (black list squares): initially [e8]; after make_move_fast(e1g1) [e8,f1]; after unmake_move_fast [e8,h1]; a second make plus unmake of e1g1 gives the same two states; after make e1c1 [e8,h1,d1] and after its unmake [e8,h1,a1]. Harness re-run: get_pseudo_legal_moves_for_piece lists target -2 for a king on a1 ('4k3/8/8/8/8/8/8/K6R w Q') and 65 for a king on h8 ('7k/8/8/8/8/8/8/4K3 b k'), and no castle target for b1 with Q or g8 with k. Independent reviewers traced all cases statically.
- **Impact:** Illegal castling offered and applied, possible UB just by selecting a king. Latent: default start FEN and all legal-FEN play are unaffected, because rights are cleared on king and rook moves.
- **Reachable from:** Only a custom start_fen root meta (set solely by the disabled main menu) or script calls to setup_board.
- **Proposed:** Add pos == king_pos and rook-present checks to can_castle_* and generate_castling_moves, or sanitise rights against placement in parse_fen.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld minor. Independent reviewers corrected: the OOB write lands past the Board allocation (heap), and make+revert leaves one phantom entry, not two.

<a id="ki-014"></a>
### KI-014 — parse_fen/setup_board do no validation: silent start-position fallback, state leaks (turn), unvalidated ep and counts, uint8 clocks

**Severity:** minor · **Kind:** bug · **Area:** Board rules engine / FEN · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:276-359`, `C.H.E.S.S/modules/board.cpp:319-321`, `C.H.E.S.S/modules/board.cpp:339-347`, `C.H.E.S.S/modules/board.cpp:1290-1294`, `C.H.E.S.S/modules/board.cpp:200-209`, `C.H.E.S.S/modules/board.h:115-125`, `C.H.E.S.S/scenes/main/main.gd:181-187`
- **Problem:** parse_fen's only failure is an unknown piece letter; setup_board (void) then silently loads the start position and callers still print the rejected FEN. Nothing checks 8x8 shape (an overlong rank overwrites the next; out-of-range squares are dropped), exactly one king per side, pawns on rank 1/8, castling against placement, or more than 16 pieces (add_piece_to_list drops the 17th, which then never moves in the fast path). `turn` is assigned only when the FEN has two or more fields and clear_board does not reset it, so a placement-only FEN inherits the previous side to move. The ep field accepts any square: '4k3/8/8/8/8/8/3PN3/4K3 w - e3 0 1' lets d2xe3 delete the white knight on e2. Halfmove/fullmove are narrowed to uint8_t/uint16_t (300 -> 44, -5 -> 251, 70000 -> 4464). King-less FENs feed the 255 sentinel into the fast path ([KI-015](#ki-015)).
- **Evidence:** Runtime (audit probes): setup_board('') gave an empty board keeping the old turn; 'garbage' gave the start position; placement-only FEN after black-to-move gave turn=1; ep example removed the own knight. Verified statically; the line-280 `parts.size()<1` check is dead because split always yields one element.
- **Impact:** A typo'd or hand-edited FEN silently becomes the start position or a corrupted board. Latent: no live scene supplies a custom FEN (menu disabled).
- **Reachable from:** Root meta start_fen (set only at main.gd:187 by the disabled menu) or scripts such as the perft SceneTree workflow in CLAUDE.md.
- **Proposed:** Validate in parse_fen (kings, shape, rights vs placement, ep, piece counts, clocks), reset all state, make setup_board return a bool and ERR_PRINT on fallback.
- **Verification:** Consolidated from 4 reports; 12 of 12 reviewer votes upheld minor (one reviewer rated the ep, turn-leak and 16-piece sub-claims as info; the >255 clock case never occurs in legal FENs).

<a id="ki-015"></a>
### KI-015 — King-less FEN makes the fast path and Agent search index attack tables with king square 255 (undefined behaviour)

**Severity:** minor · **Kind:** risk · **Area:** Board fast path / Agent search · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:223-232`, `C.H.E.S.S/modules/board.cpp:423-492`, `C.H.E.S.S/modules/board.cpp:511-512`, `C.H.E.S.S/modules/board.cpp:1536-1537`, `C.H.E.S.S/modules/board.cpp:1563-1564`, `C.H.E.S.S/modules/agent.cpp:370`, `C.H.E.S.S/modules/agent.cpp:419-420`, `C.H.E.S.S/modules/agent.cpp:464-465`, `C.H.E.S.S/modules/agent.cpp:630-631`, `C.H.E.S.S/modules/agent.cpp:711-712`
- **Problem:** parse_fen never checks for one king per side, and update_king_cache leaves a missing king at 255. is_king_in_check guards 255 (UI path), but has_legal_moves, count_all_moves, get_perft_analysis and the four Agent legality loops pass the raw cache value to is_square_attacked_fast, which indexes knight_attack_count, king_attack_count, knight/king_attack_squares and squares_to_edge (all 64 rows) out of bounds; the garbage counts then drive squares[sq] reads far outside the board array. The UI path and PvP are safe. Note: a completely empty board does not trigger it (no moves); a side with pieces but no king does.
- **Evidence:** Audit harness: 'k7/8/8/8/8/8/8/R7 w' gave count_all_moves(1)=10 instead of 14 with no crash (layout-dependent garbage); independent reviewers traced the OOB reads statically. Exact outcome (garbage legality vs crash) depends on memory layout.
- **Impact:** Wrong perft or search legality, possible crash, for any FEN where a side with pieces has no king. Not reachable from the default start position.
- **Reachable from:** Perft scene, CvC (Agent search) and SceneTree scripts with a custom start_fen; PvC is broken earlier.
- **Proposed:** Reject FENs without exactly one king per side in parse_fen and/or guard king_pos == 255 (or pos >= 64) in is_square_attacked_fast and the make/test/unmake sequences.
- **Verification:** Consolidated from 3 reports; 9 of 9 reviewer votes upheld minor. Independent reviewers corrected the example FEN and added the four agent.cpp sites.

<a id="ki-016"></a>
### KI-016 — promotion_pending is never cleared by revert_move/setup_board, there is no cancel, and commit_promotion turns unknown strings into queens

**Severity:** minor · **Kind:** risk · **Area:** Board promotion protocol · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1328-1397`, `C.H.E.S.S/modules/board.cpp:1399-1407`, `C.H.E.S.S/modules/board.cpp:200-209`, `C.H.E.S.S/modules/board.cpp:268`, `C.H.E.S.S/modules/board.cpp:276-359`, `C.H.E.S.S/modules/board.cpp:1290-1294`
- **Problem:** attempt_move returns 2 and sets promotion_pending/from/to without touching the board. Only commit_promotion (and initialize_starting_position, which setup_board runs only for an INVALID FEN) clears the flag; revert_move, clear_board and parse_fen do not, and no cancel API exists. While pending, attempt_move returns 0 for every move (same as illegal). A stale commit_promotion re-validates nothing: after revert_move it plays the old pawn move out of turn (trace: 8/P7/8/8/8/8/8/k6K b becomes Q7/8/8/8/8/8/8/k6K w); after setup_board(valid FEN) with an empty from-square it writes a colourless queen and a phantom black piece-list entry. commit_promotion also reads only type_str[0] with no default: '', 'x', 'k', 'K' and 'knight' all become queens, and it silently returns when nothing is pending.
- **Evidence:** Runtime (audit probes): commit_promotion('knight'/''/'x'/'K') left a queen; attempt_move(7,6) returned 0 while pending; setup_board(start) left attempt_move(e2,e4)=0; revert trace gave the quoted FEN. Verified statically by 12 reviewer votes.
- **Impact:** Soft-lock or illegal state if a caller undoes or re-initialises during a pending promotion. Latent: every scene blocks input and undo while is_promoting and passes only q/r/b/n; each scene calls setup_board once on a fresh Board.
- **Reachable from:** Latent; only scripts or a future UI that allows cancelling the picker or restarting from a FEN.
- **Proposed:** Clear promotion_pending in clear_board/parse_fen and revert_move, add cancel_promotion, return an error for unknown piece strings.
- **Verification:** Consolidated from 4 reports; 12 of 12 reviewer votes upheld minor.

<a id="ki-017"></a>
### KI-017 — halfmove_clock is uint8_t: wraps at 256 so the 50-move draw flips back to 'ongoing'; FEN clocks truncate

**Severity:** minor · **Kind:** bug · **Area:** Board game-end / clocks · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.h:75`, `C.H.E.S.S/modules/board.h:156`, `C.H.E.S.S/modules/board.cpp:1197-1201`, `C.H.E.S.S/modules/board.cpp:344-347`, `C.H.E.S.S/modules/board.cpp:1501-1513`
- **Problem:** The clock is a uint8_t incremented in make_move_internal. is_game_over()/get_game_result() treat halfmove_clock >= 100 as an automatic draw (FIDE: claimable at 100, automatic at 150). Because PvP keeps accepting moves after the draw, the clock wraps 255 -> 0 (about 156 further reversible plies) and the game reads as ongoing again. parse_fen assigns parts[4].to_int() into the uint8_t, so a FEN clock above 255 truncates mod 256 (300 -> 44).
- **Evidence:** Harness (audit probe): from '4k3/8/8/8/8/8/8/R3K3 w - - 98 100' the result was 0 at clock 99, 3 at 100, and 0 again about 156 plies later; '... 300 700' round-trips as 44. Independent reviewers re-traced the arithmetic.
- **Impact:** Draw status is unreliable only if play continues past the draw (which PvP allows). The wrap itself is theoretical in practice.
- **Reachable from:** Live PvP via board_0.gd (moves continue after the draw message); FEN truncation only via the disabled menu or scripts.
- **Proposed:** Use uint16_t/int or saturate the clock; stop accepting moves once get_game_result() != 0.
- **Verification:** Consolidated from 3 reports (the same wrap appears in the game-over and FEN-validation reports); primary report upheld minor by 2 of 3 reviewers, one reviewer suggested info.

<a id="ki-018"></a>
### KI-018 — Game end does not detect repetition or insufficient material, and the search cannot see any draw rule

**Severity:** minor · **Kind:** missing-feature · **Area:** Board game-end / Agent terminal test · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1485-1513`, `C.H.E.S.S/modules/board.cpp:731-873`, `C.H.E.S.S/modules/board.cpp:1197-1205`, `C.H.E.S.S/modules/agent.cpp:366-379`
- **Problem:** is_game_over()/get_game_result() cover checkmate, stalemate and halfmove_clock >= 100 only (checkmate wins precedence at exactly 100). There is no repetition or insufficient-material test: K vs K and three cycles of Nf3 Nf6 Ng1 Ng8 both report ongoing and end only at 100 halfmoves. The UI-path Move record already stores hash_before, so repetition could be counted over move_history. The fast path does not touch halfmove_clock/fullmove (make_move_fast skips clocks) and keeps no hash history, so Agent search cannot see the 50-move rule, repetition or dead positions; its terminal test is has_legal_moves() plus is_king_in_check (stalemate scores 0). Independent reviewers corrected: such games still end at 100 plies (late, not never), and CvC/PvC apply moves via make_move so the UI-path clock does end them.
- **Evidence:** Harness (audit probes): K vs K and 12 plies of knight shuffling give result 0; clocks 12 and 'w KQkq - 12 7'. Code reading by 9 reviewer votes.
- **Impact:** Dead-drawn lines run to the 100-ply cap, and the AI cannot steer toward or away from draw outcomes.
- **Reachable from:** PvP, CvC (PvC is broken) via is_game_over/get_game_result; Agent search for the fast-path blindness.
- **Proposed:** Add an insufficient-material test and a hash-history repetition check (UI path from move_history; fast path needs new state); document the 50-move draw as automatic.
- **Verification:** Consolidated from 3 reports; 9 of 9 reviewer votes upheld minor.

<a id="ki-019"></a>
### KI-019 — UI-path legal-move queries are not turn-aware and emit phantom en-passant moves for the side not to move

**Severity:** minor · **Kind:** risk · **Area:** Board UI-path move generation · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:944-951`, `C.H.E.S.S/modules/board.cpp:886-891`, `C.H.E.S.S/modules/board.cpp:1417-1459`, `C.H.E.S.S/modules/board.cpp:1485-1495`, `C.H.E.S.S/modules/board.cpp:1328-1337`, `C.H.E.S.S/modules/board.cpp:574-577`
- **Problem:** add_pawn_moves appends any diagonal target equal to en_passant_target for pawns of either colour, and would_be_in_check_after_move treats any pawn move onto it as ep. The target belongs to the side that just double-pushed, so its own pawns beside the ep square get a bogus diagonal move onto an empty square. After 1.e4 (ep=e3, black to move) get_legal_moves_for_piece(d2) returns d3, d4, e3 and get_all_possible_moves(0) contains d2e3 and f2e3. get_legal_moves_for_piece, get_all_possible_moves and is_stalemate take an arbitrary colour with no turn check; only attempt_move rejects wrong-colour pieces. The fast path generates only for the side to move (its ep branch is equally unguarded). Independent reviewers corrected: is_checkmate(non-mover) is not fooled because the non-mover cannot be in check; is_stalemate(non-mover) can be.
- **Evidence:** Audit harness: attempt_move(d2,e3) returned 0 only through the turn check; within the harness UI and fast legal sets for the side to move never diverged. Verified by tracing ep handling statically.
- **Impact:** Would mislead any new caller querying the non-moving side (premove, opponent highlights, mobility probes). No live scene does: selection sites require colour == get_turn().
- **Reachable from:** Latent; direct API calls only.
- **Proposed:** Gate the ep branch on colour == turn or return an empty list for a piece whose colour is not the side to move.
- **Verification:** Consolidated from 2 reports; 5 of 6 reviewer votes upheld minor, 1 suggested info.

<a id="ki-020"></a>
### KI-020 — Search considers four promotion pieces but returns only from/to; Board.make_move always queens, so the played position can differ from the searched one

**Severity:** minor · **Kind:** bug · **Area:** Agent search / Board move application · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:536-541`, `C.H.E.S.S/modules/board.cpp:565-569`, `C.H.E.S.S/modules/board.cpp:1461-1483`, `C.H.E.S.S/modules/agent.cpp:248-262`, `C.H.E.S.S/modules/agent.cpp:621-664`, `C.H.E.S.S/modules/agent.cpp:702-745`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:412`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:475`
- **Problem:** generate_pawn_moves emits Q/R/B/N variants with identical from/to and make_move_fast honours the piece, so search scores each separately. The result dictionary holds only {from,to,score[,depth]}, and the scenes apply it with Board.make_move, which overwrites any pawn reaching the last rank with a queen. If an under-promotion scores strictly better (a knight mate, or a queen that stalemates) the search and the game diverge. Queens sort first and the root keeps the first of equals, but from iterative-deepening depth 2 the TT-move bonus is keyed on from/to only so all four variants tie at SCORE_TT_MOVE, and std::sort is unstable for 10+ moves.
- **Evidence:** Runtime (Godot 4.7.2 headless against the prebuilt Linux debug library, default material eval, a fresh process per run): from 8/5P1k/8/7K/8/8/8/8 w, where a queen on f8 stalemates black, get_best_move(1), get_best_move(2), run_iterative_deepening(2) and run_iterative_deepening(4) each returned {from 53, to 61, score 500} (f7f8 scored as the rook promotion), and Board.make_move(53, 61) put a queen on f8 (FEN 5Q2/7k/8/7K/8/8/8/8 b, get_game_result() = 3, is_stalemate(1) true). get_best_move(3) and run_iterative_deepening(3) chose h5h4 (score 900) instead. A reviewer trace of a knight-promotion mate-in-1 played as a queen was not re-run (its FEN is not recorded here).
- **Impact:** Rare wrong-piece promotions; silent (the log prints from+to only). Only CvC reaches it today; PvC once [KI-001](#ki-001) is fixed.
- **Reachable from:** computer_vs_computer.tscn today; PvC after [KI-001](#ki-001) is fixed.
- **Proposed:** Carry the promotion piece in the result dictionary and add a make_move overload (or commit_promotion-style path) that takes it.
- **Verification:** Consolidated from 3 reports; 9 of 9 reviewer votes upheld minor.

<a id="ki-021"></a>
### KI-021 — get_perft_analysis(0) never returns: uint8_t depth - 1 wraps to 255

**Severity:** minor · **Kind:** bug · **Area:** Board perft · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1565`, `C.H.E.S.S/modules/board.cpp:1517-1518`, `C.H.E.S.S/modules/board.cpp:1547-1585`, `C.H.E.S.S/modules/board.h:281-282`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:413-417`
- **Problem:** get_perft_analysis(uint8_t depth) calls count_all_moves(depth - 1). For depth 0 the int -1 narrows to 255, a depth-255 perft that never finishes; the depth==0 base case in count_all_moves is reached only 255 plies down. The Perft scene never passes 0 (its loop starts at 1, and perft_max_depth <= 0 yields an empty range). Only ad-hoc scripts hit it.
- **Evidence:** Harness (audit probe): get_perft_analysis(0) did not return within 10 s. The same build gave start d1-d5 = 20/400/8902/197281/4865609 and Kiwipete d1-d4 = 48/2039/97862/4085603, matching published values.
- **Impact:** A script passing depth 0 hangs. Documented in CLAUDE.md.
- **Reachable from:** Scripts only; the Perft scene starts at depth 1.
- **Proposed:** Return an empty Dictionary (or the root move count) for depth 0 and clamp depth >= 1.
- **Verification:** Consolidated from 2 reports; 4 of 4 reviewer votes upheld the defect (one reviewer suggested info).

<a id="ki-022"></a>
### KI-022 — Bound set_piece_on_square desyncs piece lists and king cache and accepts arbitrary bytes; stale list entries become negative-index writes in feature extraction

**Severity:** minor · **Kind:** risk · **Area:** Board public API / Agent feature extraction · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1309-1326`, `C.H.E.S.S/modules/board.cpp:176`, `C.H.E.S.S/modules/board.cpp:79-93`, `C.H.E.S.S/modules/board.cpp:696-727`, `C.H.E.S.S/modules/zobrist.h:13`, `C.H.E.S.S/modules/agent.cpp:33-64`
- **Problem:** set_piece_on_square only bounds-checks pos. It writes squares[], toggles the hash and sets the king cache when a king is placed, but never updates white/black_piece_list or counts, never clears a king cache when a king is removed, ignores castling/ep/clocks, and does not validate the piece byte. The fast pipeline (perft, search) therefore iterates stale lists: clearing e2 and placing a pawn on e4 gives 30 UI moves vs 29 fast; evaluate_material drops by a rook after clearing a1. extract_features trusts the lists: a stale WHITE entry on an empty square gives plane -1 and writes input_features[sq-64] (heap write before the buffer, UB), a stale black entry silently sets a white-king feature; a type-7 black byte reads Zobrist::piece_keys[12] out of bounds ([12][64]); a piece later landing on a stale square generates wrong-side moves. No script calls it.
- **Evidence:** Audit harness: 30 vs 29 and evaluate_material()=-500 after set_piece_on_square(0,0); the negative-index write and the Zobrist read are by code inspection (no crash observed). Verified by 11 reviewer votes.
- **Impact:** No live impact; a hazard for any editor-style board setup or test tooling (use setup_board(fen) instead).
- **Reachable from:** Dead binding: no scene or script calls it.
- **Proposed:** Remove the binding, or validate the piece, rebuild piece lists and king cache after edits, and guard piece_type < 1 in extract_features.
- **Verification:** Consolidated from 5 reports (two info, three minor); 11 of 11 reviewer votes upheld; set to minor.

<a id="ki-023"></a>
### KI-023 — Bound methods coerce arguments silently: uint8_t parameters wrap modulo 256, and type-mismatched calls still run the method

**Severity:** minor · **Kind:** risk · **Area:** GDScript-C++ binding (all bound classes) · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:173-196`, `C.H.E.S.S/modules/board.cpp:1304-1310`, `C.H.E.S.S/modules/board.cpp:1328-1330`, `C.H.E.S.S/modules/board.cpp:1437-1440`, `C.H.E.S.S/modules/board.cpp:1547-1565`, `C.H.E.S.S/modules/neural_network.cpp:205-215`, `godot-cpp/include/godot_cpp/core/binder_common.hpp:147-159`, `godot-cpp/src/variant/variant.cpp:298`
- **Problem:** Every square, colour and depth parameter is uint8_t and godot-cpp converts via `static_cast<uint8_t>(int64)`, so ints wrap modulo 256 and floats truncate; the pos >= 64 guards catch only 64..255. attempt_move(264,272) plays a2-a3 (so do (-248,-240) and (8.9,16.2)); get_piece_on_square(256) reads square 0; get_perft_analysis(256) becomes depth 0. In template_debug and editor builds a type-mismatched dynamic call sets an error but the method STILL runs with the coerced value (setup_board(5) wipes the board; make_move(8,'x') plays a2a1q); template_release does no validation at all. Array parameters coerce each element silently (strings and null become 0, 4.9 becomes 4). coords_to_pos takes int and range-checks.
- **Evidence:** Runtime (audit probes): the listed calls produced the quoted FENs and errors. Independent reviewers confirmed the godot-cpp conversion and call helper statically; the release-build claim is from source, not run.
- **Impact:** A GDScript bug that computes a bad index becomes a legal-looking action instead of an error. Latent: live scenes gate clicks with is_on_board and pass typed values.
- **Reachable from:** Latent; dynamic or untyped calls only.
- **Proposed:** Bind with int parameters and range-check with ERR_FAIL in C++, or validate argument types before mutating state.
- **Verification:** Consolidated from 2 reports; 4 of 6 reviewer votes upheld minor, 2 suggested info (stock godot-cpp behaviour, no live call site).

<a id="ki-024"></a>
### KI-024 — Board colour parameters (0/1) and Agent colour parameters (8/16) mix silently: wrong-convention calls return wrong results

**Severity:** minor · **Kind:** risk · **Area:** Board / Agent API conventions · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:423-424`, `C.H.E.S.S/modules/board.cpp:488-492`, `C.H.E.S.S/modules/board.cpp:1417-1419`, `C.H.E.S.S/modules/board.cpp:1485-1499`, `C.H.E.S.S/modules/agent.cpp:20`, `C.H.E.S.S/modules/agent.cpp:810-840`
- **Problem:** Board treats colour 0 as white and any other value as black. With 8 or 16, is_king_in_check computes 1 - color as 249/241, so it tests the black king against black attackers: real white checks are missed and false positives are possible (is_check(16) can be true in the start position because the black queen 'attacks' e8). Agent compares only `color == COLOR_BLACK (16)`, so 0, 1 and 8 all act as white (no mirroring, no score negation). Every scene declares COLOR_WHITE=8/COLOR_BLACK=16 next to get_turn() 0/1. CLAUDE.md documents both conventions but not that mixing them is silent.
- **Evidence:** Runtime (audit probe): is_check(0)=true but (8)=false and (16)=false for a white king in check; fool's mate is_checkmate(0)=true, (8)=(16)=false; get_all_possible_moves(8), (16) and (1) all return black's moves (39 each in the fool's-mate position after 1.f3 e5 2.g4 Qh4#, where (0) returns none; 20 each in the start position); get_features_for_color(0)=(1)=(8) differ from (16).
- **Impact:** Easy silent logic errors in future GDScript. Not hit today: scenes use is_game_over/get_game_result and pass 8/16 only to Agent methods.
- **Reachable from:** Latent.
- **Proposed:** Validate colour in each bound method (ERR_FAIL on unexpected values) or unify on one convention.
- **Verification:** 2 of 3 reviewers upheld minor; 1 suggested info (no live caller).

<a id="ki-025"></a>
### KI-025 — Search entry points do not validate depth: get_best_move(depth <= 0) recurses until stack overflow, run_iterative_deepening(<= 0) returns {}

**Severity:** minor · **Kind:** risk · **Area:** Agent search entry points · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:591-667`, `C.H.E.S.S/modules/agent.cpp:632`, `C.H.E.S.S/modules/agent.cpp:381`, `C.H.E.S.S/modules/agent.cpp:669-677`, `C.H.E.S.S/modules/agent.cpp:171`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:394-397`
- **Problem:** get_best_move calls minimax_internal(depth - 1, ...). For depth <= 0 the argument is negative, the only leaf test is `depth == 0`, and the fast path has no ply cap, repetition or 50-move cut, so recursion continues until mate/stalemate or a stack overflow (each frame holds a ~1.5 KB MoveList). With a warm TT, `tt_entry->depth >= depth` is always true for negative depth, so an EXACT hit returns early with a stale score instead. run_iterative_deepening with max_depth < 1 skips its loop and returns the same empty Dictionary that means no board, mate or stalemate; callers print 'No legal moves' and CvC stalls without setting game_finished. tt_store also narrows depth to int8_t.
- **Evidence:** Runtime (audit probe): fresh process, KvK, get_best_move(0) and (-5) -> segfault exit 139; after get_best_move(1) populated the TT, get_best_move(0) returned {from:4,to:12,score:0}; run_iterative_deepening(0)/(-3) returned {}. Independent reviewers traced the recursion statically.
- **Impact:** A trivially wrong depth crashes or stalls the process. Not reachable: live depths are the constants 5 and 3 and get_best_move has no GDScript caller.
- **Reachable from:** Latent; bound API only.
- **Proposed:** Clamp depth to >= 1 at both entry points (and cap it) or ERR_FAIL; use depth <= 0 for the leaf test; return a distinct marker for no-legal-moves.
- **Verification:** Consolidated from 3 reports; 8 of 9 reviewer votes upheld minor, 1 suggested info.

<a id="ki-026"></a>
### KI-026 — TT replacement always overwrites same-key entries, so deeper entries and their best moves are lost to shallower stores

**Severity:** minor · **Kind:** tech-debt · **Area:** Agent search / transposition table · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:156-177`, `C.H.E.S.S/modules/agent.cpp:341-365`, `C.H.E.S.S/modules/agent.cpp:381-392`
- **Problem:** tt_store's should_replace includes `entry->key == key ||`, so a shallower search of the same position always replaces a deeper entry including best_from/best_to. At the leaf the code stores a depth-0 EXACT entry with move 255/255 even after a probe found a deeper but non-cutting ALPHA/BETA entry (deeper EXACT entries return before the store). The same unconditional overwrite applies to interior stores (444, 453, 489, 497). A trace needs same-parity transpositions (the hash includes side to move), e.g. depth 2 vs 0 or across iterations.
- **Evidence:** Static reading of tt_store and its call sites. Not measured on the real binary. A reviewer's Python model of the TT on kings-only trees reportedly found overwrites of deeper entries with a negligible node-count change under the fix; its script is not kept, so its figures are not cited and the minor rating rests on the source reading.
- **Impact:** Lost bounds and move-ordering hints: an efficiency issue, not a correctness failure. Compounds [KI-003](#ki-003) and [KI-004](#ki-004).
- **Reachable from:** computer_vs_computer.tscn via run_iterative_deepening.
- **Proposed:** Replace same-key entries only when the new depth >= old depth (or the new flag is EXACT); do not store depth-0 leaves over deeper entries.
- **Verification:** 3 of 3 reviewers upheld; measured cost negligible.

<a id="ki-027"></a>
### KI-027 — One static transposition table is shared by every Agent, never cleared and ignoring age: scores from other evaluators, perspectives and older weights are served

**Severity:** minor · **Kind:** risk · **Area:** Agent transposition table / CvC · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.h:110-113`, `C.H.E.S.S/modules/agent.cpp:106-125`, `C.H.E.S.S/modules/agent.cpp:145-150`, `C.H.E.S.S/modules/agent.cpp:179-190`, `C.H.E.S.S/modules/agent.cpp:381-392`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:419-420`
- **Problem:** tt_table is a process-wide static allocated by the first Agent. tt_clear() is private, unbound and has no callers; tt_probe ignores age (age only drives replacement). Leaf entries are stored as depth-0 EXACT with the score computed by whichever agent searched, from its root-colour perspective and with its weights, then served to the other agent whenever entry depth >= requested depth. CvC trains weights after every move, so entries from older weights persist, and a depth-0 probe accepts any stored entry. Today both agents share one evaluator (material, or a constant-0 NN), so the effect is benign; a mixed NN-vs-material pair requires the fix for [KI-006](#ki-006) plus exactly one model file.
- **Evidence:** Runtime (Godot 4.7.2 headless, fresh process per run, two Agents sharing one Board, depth 2, position rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBN1 w KQkq, where evaluate_material() = -500; the NN agent is a [781,16,1] relu net, whose evaluate(8) is 0): with the NN agent searching first, its root score was 0 and the material agent's later search returned 0 instead of -500; with the material agent searching first, the material, NN and material searches all returned -500. So whichever evaluator fills the shared table first decides what the other agent is served. An earlier report of 'material -500, then 0 after an NN search' was not reproduced in that order. Independent reviewers traced the mechanism statically.
- **Impact:** Latent, history-dependent search results once NN evaluation works or evaluators differ; makes training signals and agent comparisons hard to reproduce.
- **Reachable from:** computer_vs_computer.tscn (two Agents in one process); not PvP, Perft or (broken) PvC.
- **Proposed:** Per-Agent TT or an evaluator/weights generation id in the key; bind tt_clear and call it when weights change, a game resets or the evaluator switches.
- **Verification:** Consolidated from 3 reports plus the TT-leak half of the NN-eval report; 5 of 9 reviewer votes upheld minor, 4 suggested info (benign with current evaluators).

<a id="ki-028"></a>
### KI-028 — NN leaf score is root-colour-relative while minimax is white-centric: a black-root search would be inverted

**Severity:** minor · **Kind:** bug · **Area:** Agent evaluation / search integration · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:380-392`, `C.H.E.S.S/modules/agent.cpp:609-611`, `C.H.E.S.S/modules/agent.cpp:691`, `C.H.E.S.S/modules/agent.cpp:823-828`, `C.H.E.S.S/modules/agent.h:162-164`
- **Problem:** At depth 0, minimax_internal evaluates with eval_color = the root mover's colour, and the NN is trained with side-relative targets (train_on_current_position negates for COLOR_BLACK). The root loops (get_best_move and run_iterative_deepening) always treat white as maximiser and black as minimiser. For a black root the minimiser would prefer the worst positions for itself and white nodes maximise black-relative values. Material eval (white-centric, ignoring colour) is consistent, so evaluate() has two sign conventions and the agent.h comment ('from the given colour's perspective') is wrong for the material branch. Leaf TT entries also depend on root colour. Currently masked by the int cast making every NN leaf 0.
- **Evidence:** Static trace by three independent reviewers; no run possible (NN output is constant 0 today).
- **Impact:** Once [KI-002](#ki-002) is fixed, the black NN agent would play against its own net, and cross-agent TT pollution appears. Any fix must convert to white-centric inside evaluate.
- **Reachable from:** CvC black_agent when use_neural_network is true (latent).
- **Proposed:** Convert the NN value to white-relative centipawns inside evaluate (negate for a black perspective) and keep TT entries evaluator-independent.
- **Verification:** 3 of 3 reviewers lowered major to minor (latent behind the constant-0 evaluation).

<a id="ki-029"></a>
### KI-029 — Distillation mode (TRAINING_MODE 2) trains toward a constant target and with the wrong sign for the black agent

**Severity:** minor · **Kind:** bug · **Area:** CvC training harness · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:487-488`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:506-529`, `C.H.E.S.S/modules/agent.cpp:787-808`, `C.H.E.S.S/modules/agent.cpp:810-840`
- **Problem:** train_distillation gets mirrored features for the colour, runs run_iterative_deepening(3), and maps search_result['score'] straight to score_to_target for both agents. train_on_current_position negates the material score for COLOR_BLACK; distillation never does, and the search root is whoever is to move, not the agent being trained. With NN eval the leaf scores are int(sigmoid) = 0, so apart from mates the target is the constant 0.5; mate scores are white-centric, so a black agent seeing a mate for black is trained toward 0.01. Under material eval the score is white-centric centipawns, but then no network is initialised and train_single_example returns 0.0.
- **Evidence:** Static traces underlying nine reviewer votes; one reviewer built a mate-in-1 trace (r7/8/8/8/8/8/5k2/7K) where white's search and black's target gave 0.01 for a winning black position.
- **Impact:** Distillation cannot teach tactics as TRAINING_GUIDE promises. Dormant: it needs TRAINING_MODE=2 (a hand-edited var), loadable models (blocked by [KI-006](#ki-006)) and a non-crashing load ([KI-005](#ki-005)).
- **Reachable from:** computer_vs_computer.tscn with TRAINING_MODE=2; with default consts mode 2 is a no-op (net uninitialised, 'Network not initialized' printed each move).
- **Proposed:** Negate or convert the search score per colour before score_to_target, after fixing the NN-to-centipawn scale and load_network allocation.
- **Verification:** Consolidated from 3 reports (one major, two minor); 8 of 9 reviewer votes upheld, 1 refuted (claimed outcome unreachable). Set to minor because it is dormant behind three other defects.

<a id="ki-030"></a>
### KI-030 — Feature mirroring for black flips ranks but does not swap piece planes (while castling and turn are swapped); header comments wrong

**Severity:** minor · **Kind:** bug · **Area:** Agent feature extraction · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:33-90`, `C.H.E.S.S/modules/agent.h:20-21`, `C.H.E.S.S/modules/agent.h:97-107`
- **Problem:** For COLOR_BLACK, mirror_square_horizontal maps rank r to 7-r (a vertical flip). White pieces always go to planes 0-5 and black pieces to planes 6-11; only the squares are flipped. Castling and the turn bit are swapped to own-side-first form, so the vector for black-to-move in B is not identical to white-to-move in the colour-reversed position A. A single net cannot share weights across colours; it only works because CvC uses one net per colour. agent.h:21 says the turn bit is '1.0 = white' while the code emits 1.0 for the viewed side to move.
- **Evidence:** A reviewer's trace of 1.e4 with black to move vs the colour-reversed white-to-move position: plane blocks swapped, castling and turn equal.
- **Impact:** Limits shared-net or one-Agent-both-colours designs and misleads readers of the header comments. No wrong behaviour today.
- **Reachable from:** Agent.get_features_for_color/evaluate/train_on_current_position with colour 16 (CvC only).
- **Proposed:** When mirroring, also swap the white/black plane blocks (own pieces always planes 0-5) and fix the comments.
- **Verification:** 2 of 3 reviewer votes upheld minor, 1 suggested info (latent design limitation).

<a id="ki-031"></a>
### KI-031 — train_single_example ignores a failed forward pass and back-propagates stale activations

**Severity:** minor · **Kind:** bug · **Area:** NeuralNet training · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.cpp:120-137`, `C.H.E.S.S/modules/neural_network.cpp:720-791`, `C.H.E.S.S/modules/neural_network.cpp:812-842`, `C.H.E.S.S/modules/agent.cpp:842-869`
- **Problem:** forward_pass returns 0.5 with a print on an input-size mismatch or missing weights, without refreshing activations/z_values. train_single_example uses that 0.5 for the loss ((0.5-target)^2) and then runs clear_gradients, backpropagate and update_weights, which read the previous example's activations and apply a real weight step. train_on_batch converts each element with `Array position_features = positions[i]`, so a non-array element becomes an empty Array and takes the same path; neither it nor Agent.set_use_neural_network checks the input width. On a never-run net the activations are zero so the step is a no-op; corruption needs a prior successful pass on the same instance, and Agent evaluation on a non-781 net prints the mismatch on every leaf (log flood) and returns 0.
- **Evidence:** Runtime (Godot 4.7.2 headless, re-run during the review of this register): a [4,3,1] net trained once on a 4-element input (loss 0.2714, predict 0.4858), then five train_single_example calls with a 2-element input and target 1.0 each printed the mismatch error and returned loss 0.25 (= (0.5-1.0)^2), after which predict on the original input was 0.5190. The initial weights are random, so the loss and predict figures vary per run; the 0.25 and the drift of predict are the stable part. Reviewers also re-built the mechanism in Python, which was not kept.
- **Impact:** Silent weight corruption (stdout line only) on mixed-width input; log spam when a net's input layer is not 781. CvC always sends 781 features.
- **Reachable from:** Latent: bound train_single_example/train_on_batch with custom nets or malformed batches.
- **Proposed:** Have forward_pass signal failure distinctly and make train_* return early on a size mismatch; verify get_input_size() == 781 when enabling NN.
- **Verification:** Consolidated from 2 reports; 5 of 6 reviewer votes upheld minor, 1 suggested info.

<a id="ki-032"></a>
### KI-032 — .nn loader and initializer do almost no validation: unchecked counts, zero-layer header aborts the process, a failed load wipes the live network

**Severity:** minor · **Kind:** bug · **Area:** NeuralNet .nn load/save · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.cpp:598-658`, `C.H.E.S.S/modules/neural_network.cpp:248-269`, `C.H.E.S.S/modules/neural_network.cpp:455-560`
- **Problem:** Format: NNWB, u32 version=1, u32 num_layers, i32 sizes, u32 num_hidden, activation ids, then per weight layer a count plus floats and a bias count plus floats. load_network takes counts and sizes from the file unchecked: num_layers=0 makes `layer_sizes.size() - 1` wrap and weights.resize(-1) throws length_error (process aborts); huge counts allocate gigabytes; a zero-sized layer reads empty vectors. There are no EOF/error checks (a cut inside the last bias loads with a partial value). The clear block runs after the magic/version checks but before validation, so a truncated or inconsistent file destroys a previously loaded working net and leaves a partial layer_sizes with network_initialized=false. Output size == 1, activation ids 0..3 and num_activations == num_layers-2 are not enforced (a [781,64,4] net behaves as scalar). save_network does not check write errors.
- **Evidence:** Runtime (audit probe): hand-written header-only .nn aborted with std::length_error (EXIT=134); a truncated [4,3,1] file printed 'Bias count mismatch at layer 0' and left get_layer_sizes()=[4,3,1] with is_network_initialized()=false. Independent reviewers confirmed statically (bad magic/version return before the clear).
- **Impact:** A corrupt or hand-edited .nn can crash or load as a silently different network. Low likelihood: only this code writes the files, and no CvC load can currently succeed.
- **Reachable from:** GDScript load_network; CvC today fails on the path first.
- **Proposed:** Validate counts and sizes against bounds and file length, check EOF/errors, read into temporaries and commit only on success, require layer_sizes.back() == 1.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-033"></a>
### KI-033 — LUT sigmoid hard-saturates to exactly 0.0/1.0 (zero output gradient) and indexes the LUT with an undefined cast for NaN

**Severity:** minor · **Kind:** risk · **Area:** NeuralNet activation functions · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.h:76-85`, `C.H.E.S.S/modules/neural_network.h:170`, `C.H.E.S.S/modules/neural_network.cpp:735`
- **Problem:** sigmoid() returns exactly 0.0f for x <= -8 and 1.0f for x >= 8, otherwise a truncated 4096-entry LUT value. Backprop uses a*(1-a), so at a saturated output the delta is exactly 0 for that sample (the output layer is always sigmoid). For NaN input both range checks are false and `static_cast<int>(normalized*4095)` is undefined (INT_MIN on x86), so sigmoid_lut[index] reads far out of bounds. The default relu hidden layers absorb a NaN input (relu(NaN)=0), so a crash needs NaN in the output layer or a sigmoid/tanh/linear hidden net, or a NaN loaded from file. Per-sample zero gradient is not a permanent global stall, and saturation is unlikely at lr 0.001 with Xavier init.
- **Evidence:** Static trace; independent reviewers confirmed the LUT bounds and the relu(NaN) behaviour. No training run possible.
- **Impact:** Training can stall on saturated samples; NaN input turns into a native crash on non-relu nets.
- **Reachable from:** Any NeuralNet/Agent training or inference with an initialised net (CvC when NN is enabled).
- **Proposed:** Clamp or NaN-check x before indexing, interpolate the LUT, keep derivative inputs away from exactly 0/1 or use a cross-entropy-style output delta.
- **Verification:** 2 of 3 reviewer votes upheld minor, 1 suggested info (preconditions not produced by any in-repo path).

<a id="ki-034"></a>
### KI-034 — initialize_neural_network leaves a phantom layer_sizes on failure; set_layer_weights half-applies before erroring

**Severity:** minor · **Kind:** bug · **Area:** NeuralNet setup API · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.cpp:238-269`, `C.H.E.S.S/modules/neural_network.cpp:362-407`, `C.H.E.S.S/modules/neural_network.h:141-146`
- **Problem:** initialize_neural_network clears state, then pushes sizes one by one; a non-positive size at index >= 1 returns after earlier sizes are pushed, leaving layer_sizes populated while network_initialized=false and weights empty, so get_layer_sizes/get_num_layers/get_input_size report a phantom architecture (a failed re-initialise also destroys a previously valid net). set_layer_weights validates the outer array and bias count up front but each neuron row inside the write loop, so a bad row k returns after rows 0..k-1 and their biases are overwritten. The heavy paths are guarded by network_initialized, so only the three getters expose the phantom state.
- **Evidence:** Runtime (audit probe): initialize_neural_network([4,3,0,1]) printed the size error, then is_network_initialized()=false, get_layer_sizes()=[4,3], get_input_size()=4; in a re-run on a [4,3,1] net, set_layer_weights with a bad last row (2 weights instead of 4) printed 'Neuron 2 expected 4 weights, got 2' and predict on a fixed input still changed (0.4946 to 0.4625; initial weights are random, so the figures vary) because rows 0 and 1 and their biases had already been overwritten.
- **Impact:** Initialised flag and reported architecture disagree; a half-edited net is possible. Low impact.
- **Reachable from:** Latent: CvC passes a valid array and set_layer_weights has no caller.
- **Proposed:** Build into locals and commit at the end; validate all rows before writing.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-035"></a>
### KI-035 — Agent.set_board stores a raw Board* with no lifetime tracking, and a non-Board object silently nulls it

**Severity:** minor · **Kind:** risk · **Area:** Agent / Board ownership · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:777-779`, `C.H.E.S.S/modules/agent.h:89`, `C.H.E.S.S/modules/agent.cpp:13`, `C.H.E.S.S/modules/agent.cpp:591-593`, `C.H.E.S.S/modules/agent.cpp:669-671`
- **Problem:** set_board assigns a raw pointer with no ObjectID or tree_exiting hook. In the godot-cpp debug call path a wrong-class Object argument does not fail validation and the call still runs with nullptr, so every later call falls into silent `if (!board)` early returns (evaluate/evaluate_material 0, features [], searches {}, training 0.0) with no message. If a real Board is freed while an Agent holds it, the pointer dangles (use-after-free, including from the worker thread). Live scenes create Board and Agents as siblings and join the thread in _exit_tree, so no dangling use exists today.
- **Evidence:** Runtime (audit probe): after a.call('set_board', Node.new()), get_board() returned null and run_iterative_deepening(1) returned {}. Independent reviewers derived the null conversion and the overload-resolution detail statically.
- **Impact:** Hazard for scripts that free the Board separately; silent degradation on a wrong argument.
- **Reachable from:** Latent.
- **Proposed:** Store an ObjectID and re-resolve per call (or connect to tree_exiting) and ERR_PRINT on a null or invalid board.
- **Verification:** 2 of 3 reviewer votes upheld minor, 1 suggested info.

<a id="ki-036"></a>
### KI-036 — The C++ layer has no ERR_PRINT/ERR_FAIL anywhere: failures are stdout prints or sentinel returns that collide with valid values

**Severity:** minor · **Kind:** tech-debt · **Area:** Error handling across Board, Agent, NeuralNet · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp`, `C.H.E.S.S/modules/neural_network.cpp:122-137`, `C.H.E.S.S/modules/neural_network.cpp:248-267`, `C.H.E.S.S/modules/agent.cpp:505-520`, `C.H.E.S.S/modules/agent.cpp:848`
- **Problem:** A grep of modules/ finds no ERR_PRINT, ERR_FAIL, push_error or assert (NDEBUG disables assert anyway). board.cpp prints nothing; neural_network.cpp has 37 UtilityFunctions::print calls (about 25 are Error/Warning) and agent.cpp has one; nothing reaches Godot's error channel. Silent sentinels: Board methods on bad input (0, 0, []), the setup_board fallback, commit_promotion with nothing pending, every Agent method without a board, predict() on an uninitialised net (0.5, no message), train_* when not initialised (0.0). Sentinels collide with valid values (0.5 output, 0.0 loss, {} for null board / depth < 1 / mate / stalemate, get_piece_on_square 0 for empty or out of range). forward_pass prints per call with no once-guard, so a width mismatch during search floods the log. Crash or UB without diagnostics: load_network then predict, malformed .nn, get_best_move(depth <= 0), king-less FENs, stale piece lists.
- **Evidence:** Runtime (audit probe): uninitialised Agent predict([1,2,3])=0.5 with no message; a [10,4,1] net used as evaluator on the 781-feature encoding produced 469 'Input size mismatch. Expected 10, got 781' lines in one run_iterative_deepening(3) from the start position (re-run in a fresh process; get_best_move(3) alone gave 410) and still returned a move with score 0. Independent reviewers confirmed the grep and print counts.
- **Impact:** Failures are invisible in the editor's error panel and scripts cannot reliably detect them; root of several silent-degradation behaviours (CvC training 0.0 with no net).
- **Reachable from:** All modes.
- **Proposed:** Use ERR_FAIL_COND_V_MSG / ERR_PRINT for argument errors and return a distinguishable failure (bool, Error, or a Dictionary with an ok key); add a once-guard on repeated prints.
- **Verification:** 3 of 3 reviewers upheld minor; two noted that bool-returning load/save and is_network_initialized() give scripts partial detection.

<a id="ki-037"></a>
### KI-037 — CvC default config (LOAD_MODELS_ON_START=true) can never train: the NN-init branch is gated behind the load flag

**Severity:** minor · **Kind:** bug · **Area:** CvC training harness config flow · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:18`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:22`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:134-188`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:429-433`, `C.H.E.S.S/modules/agent.cpp:811`, `C.H.E.S.S/modules/neural_network.cpp:813`
- **Problem:** setup_agents() is `if LOAD_MODELS_ON_START: try load else: init random nets (mode 1) or load (mode 2)`. LOAD_MODELS_ON_START is a const defaulting to true and initialize_neural_network is called only in the else branch, so with defaults both loads fail, both agents use material eval with no initialised network, train_on_current_position returns 0.0 every move (while num_training_examples still grows and finalize prints 'Average loss: 0.000000'), and the end-of-game save fails at the uninitialised check. Because the TRAINING_MODE == 2 branch (lines 171-188) sits in the else of the LOAD_MODELS_ON_START check, it is never reached under the default constant, so its fallback that resets TRAINING_MODE to 0 (line 184) never runs; with TRAINING_MODE=2 hand-edited in, train_distillation then runs two depth-3 searches per move on the main thread and prints 'Network not initialized' twice per move. One launch plays exactly one game, and training_positions/training_targets are never used.
- **Evidence:** Static trace by three independent reviewers following the default constants; the load failure message is logged once per agent.
- **Impact:** Out of the box CvC is a deterministic material-vs-material game; training needs a hand-edit of the const, and persistence is then blocked by [KI-006](#ki-006).
- **Reachable from:** Launching computer_vs_computer.tscn directly (no menu entry).
- **Proposed:** Initialise a fresh net whenever loading fails and training is requested; make the flags independent; loop games or persist between launches.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-038"></a>
### KI-038 — PvC: AI-first branch is dead code, the human cannot choose a colour, and game over is console-only

**Severity:** minor · **Kind:** missing-feature · **Area:** PvC scene · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:100-101`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:114`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:240`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:550-567`
- **Problem:** player_color = board.get_turn() and ai_color = 1 - player_color, so the `get_turn() == ai_color` check at line 114 can never be true and the AI-first path never runs; the human always plays the side to move in the start FEN and there is no way to play Black against an engine that opens. check_game_over() only prints. After the player's own mating or stalemating move the turn equals ai_color, make_ai_move is skipped, and _input returns at line 240 on every event, so even undo stops working (after an AI mate the human can still undo).
- **Evidence:** Static trace of lines 100-114 and 240 by three independent reviewers, including a concrete Ra8# example.
- **Impact:** UX and feature gap, not a rules error. Applies only once [KI-001](#ki-001) is fixed.
- **Reachable from:** PvC scene (currently blocked by [KI-001](#ki-001)).
- **Proposed:** Add a colour-selection option and a visible game-over state that keeps undo available.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-039"></a>
### KI-039 — PvC, CvC and Perft have no quit key and exiting joins the worker thread with no cancellation

**Severity:** minor · **Kind:** risk · **Area:** Scene threading / exit handling · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:482-490`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:435-443`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:400-413`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:471-481`
- **Problem:** None of the three scripts handles Q/Esc and the project runs fullscreen (window/size/mode=3) with no close button. _exit_tree calls cleanup_thread(), which wait_to_finish()es the worker, and neither Agent.run_iterative_deepening (no stop flag or time limit) nor the Perft loop can be cancelled. A window-manager close during a search blocks until the in-flight depth-5 search or the whole perft run ends. Any new quit handler must sit before the ai_thinking/is_analyzing early return in _input. PvC never starts a search today ([KI-001](#ki-001)); thread discipline itself is respected in all three scenes.
- **Evidence:** Static reading; independent reviewers corrected the worst case: from the start position perft depth 5 is about 4.9M nodes (seconds), the Kiwipete 193.7M-node case needs a start_fen no live path supplies, and close still completes once the worker returns.
- **Impact:** Unresponsive or slow-to-exit sessions in the AI and perft scenes.
- **Reachable from:** CvC and Perft scenes launched directly (PvC is broken earlier).
- **Proposed:** Add a Q/Esc handler before the thread gates and a cancel flag checked by search and perft.
- **Verification:** 3 of 3 reviewers upheld minor with the scope corrections noted.

<a id="ki-040"></a>
### KI-040 — Perft scene only prints counts: no expected-value check, final-depth-only divide, dead analysis_queued logic

**Severity:** minor · **Kind:** missing-feature · **Area:** Perft scene · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:22`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:376-380`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:413-445`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.gd:467-469`
- **Problem:** _threaded_perft_analysis runs board.get_perft_analysis(depth) for depth 1..perft_max_depth (default 5), sums the values and print()s a table from the worker thread. Nothing compares counts to known values, so the scene cannot fail; the per-move divide prints only at the final depth; each depth is recomputed from scratch so 'Total (Accumulated)' sums separate runs. analysis_queued is dead: print_perft_analysis is only called from _ready and from handlers that are gated while is_analyzing is true, so the 'queue another analysis' branches cannot run. With no menu, the start_fen meta is never set, so only the start position (or moves played by hand) can be analysed.
- **Evidence:** Whole file read; independent reviewers traced every caller of print_perft_analysis (lines 76, 211, 327, 350) against the _input guard at 180.
- **Impact:** A move-generation regression would not be flagged by this scene; verification still needs an external SceneTree script as in CLAUDE.md.
- **Reachable from:** Launching perft_analysis.tscn directly.
- **Proposed:** Add a table of known positions and counts with mismatch flagging (divide on mismatch); remove or repurpose analysis_queued.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-041"></a>
### KI-041 — Left-arrow undo has no key-echo guard: holding the key rewinds many moves and reprints the whole FEN history each time

**Severity:** minor · **Kind:** bug · **Area:** PvP input handling · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_player/board_0.gd:187`, `C.H.E.S.S/scenes/player_vs_player/board_0.gd:193-195`, `C.H.E.S.S/scenes/player_vs_player/board_0.gd:356-381`
- **Problem:** The quit handler ignores key repeat (`not event.echo`) but the undo handler is `event.pressed and event.keycode == KEY_LEFT` with no echo check, so OS auto-repeat echo events each call revert_last_move(). Holding Left rewinds one ply per repeat until the history is empty, and each call prints every remaining fen_history entry (quadratic console output). There is no redo. The same unguarded pattern exists in PvC, Perft and the orphaned player_vs_player.gd.
- **Evidence:** Static trace by three independent reviewers following Godot's standard echo semantics; not run.
- **Impact:** Accidental loss of the game position and console spam; undo still works after game over.
- **Reachable from:** Live PvP scene whenever the promotion panel is not open.
- **Proposed:** Add `not event.echo` to the undo condition (and consider a redo).
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-042"></a>
### KI-042 — spawn_move_highlight calls add_animation('default') on a fresh SpriteFrames that already has one: two engine errors per move

**Severity:** minor · **Kind:** bug · **Area:** PvP highlights / animation · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_player/board_0.gd:272-285`, `C.H.E.S.S/scenes/player_vs_player/board_0.gd:300-305`
- **Problem:** `var frames = SpriteFrames.new()` is followed by `frames.add_animation('default')`. In Godot 4 the SpriteFrames constructor already creates 'default' and add_animation rejects duplicates with "SpriteFrames already has animation 'default'." The error is non-fatal: set_animation_loop/speed and add_frame operate on the existing animation, so the blink still works. spawn_move_highlight runs twice per update_last_move_visuals (move, completed promotion, and undo that re-highlights), giving two errors each time.
- **Evidence:** Runtime (Godot 4.7.2 headless, the same call sequence on a fresh SpriteFrames outside the PvP scene): get_animation_names() is ["default"] before any call, add_animation('default') logs `ERROR: SpriteFrames already has animation 'default'.` (engine file sprite_frames.cpp), the animation list is unchanged afterwards, and set_animation_loop and set_animation_speed then work. Independent reviewers confirmed the call sites and the absence of any guard.
- **Impact:** Red errors in the editor Debugger and stderr on every move that mask real errors. No functional breakage.
- **Reachable from:** Live PvP after every move, completed promotion and undo with history.
- **Proposed:** Delete the add_animation line (or clear_all() first).
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-043"></a>
### KI-043 — Main menu cannot reach any mode in default or exported builds, and CHANGELOGS/README advertise PvC and Perft anyway

**Severity:** minor · **Kind:** stale-doc · **Area:** main.gd / CHANGELOGS.md / README · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/main/main.gd:21-25`, `C.H.E.S.S/scenes/main/main.gd:189-204`, `C.H.E.S.S/CHANGELOGS.md:6-9`, `C.H.E.S.S/project.godot:14`, `README.md:33-34`
- **Problem:** The only change_scene_to_file call is main.gd:201, reachable only from the Play button built by setup_main_menu_ui(), whose call is commented out at main.gd:25; main.tscn is no longer the main scene and nothing navigates back to it. PvC, CvC and Perft therefore run only via `godot --path C.H.E.S.S res://scenes/<mode>/<mode>.tscn`. The menu has no CvC button and its paths now point at real files. CHANGELOGS.md ('Modes have PvP, PvC, and Perft Test', PvC described as the heuristic engine) was inaccurate when written: the menu call was already commented out in ac23f27 and the PvC script had the same defect ([KI-001](#ki-001)). README.md also lists PvC and Perft as features. Editing CHANGELOGS.md publishes a release.
- **Evidence:** Repo-wide grep for scene changes and main.tscn references; git history shows the commented call and the identical PvC lines in the initial commit.
- **Impact:** A build with the extension gets PvP only while public notes claim three modes; CI exports are worse (no extension at all).
- **Reachable from:** Unreachable from the live scene; main.tscn runs only if launched explicitly.
- **Proposed:** Correct README now and CHANGELOGS only when cutting a release (editing it triggers CI); document the direct-launch routes.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld minor.

<a id="ki-044"></a>
### KI-044 — If the main menu is re-enabled: typing a FEN containing q/Q quits the game, main.tscn keeps a 512x512-era layout, and invalid FENs are silently replaced

**Severity:** minor · **Kind:** bug · **Area:** main.gd / main.tscn · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/main/main.gd:27-30`, `C.H.E.S.S/scenes/main/main.gd:123-129`, `C.H.E.S.S/scenes/main/main.gd:181-187`, `C.H.E.S.S/scenes/main/main.tscn:9-11`, `C.H.E.S.S/modules/board.cpp:1290-1294`
- **Problem:** main.gd _input quits on any pressed KEY_Q with no focus or echo check, and _input runs before GUI input, so typing a start FEN (q and Q appear in the placement and in KQkq) into the FEN LineEdit would quit on the first q. Paste (Ctrl+V = KEY_V) and the Default button avoid it. main.tscn places Board0 (a centred 480x270 Sprite2D) at (256,256), so its top-left is (16,121) and the 128x128 board art (opaque pixels x176..303, y72..199 of the texture) lands at x192..320, y193..321 in the 480x270 viewport (upper bounds exclusive), with about 51 px below the bottom edge. The Play button stores raw text in the start_fen meta with no validation; an invalid FEN silently becomes the start position. A king-less FEN is unsafe in Perft and Agent search (the UI path is guarded, the fast path is not).
- **Evidence:** Geometry derived from the decoded 480x270 board0.png (opaque bounds x176..303, y72..199, matching PvP's atlas region Rect2(176,72,128,128); the board0.json slice says y=64) and the Sprite2D position; code read. Only the Q handler is live today (no LineEdit exists).
- **Impact:** Uncommenting setup_main_menu_ui() alone would give a menu that quits on typed FENs, draws its background misplaced and ignores bad FENs.
- **Reachable from:** Latent: the menu is not constructed; main.tscn runs only if launched directly.
- **Proposed:** Check focus or use unhandled input for Q, relayout main.tscn for 480x270, validate FEN input with feedback.
- **Verification:** 2 of 3 reviewer votes upheld minor, 1 suggested info (dormant).

<a id="ki-045"></a>
### KI-045 — deploy.yml passes undeclared inputs export_preset/additional_args to godot-export v5.2.1, so every matrix job exports all three presets

**Severity:** minor · **Kind:** ci · **Area:** CI export step · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:20-24`, `.github/workflows/deploy.yml:92-102`
- **Problem:** firebelley/godot-export@v5.2.1 declares only godot_executable_download_url, godot_export_templates_download_url, relative_project_path, archive_output, archive_root_folder, cache, relative_export_path, use_preset_export_path, wine_path, export_debug, verbose, use_godot_3 and export_as_pack. GitHub only warns about unexpected inputs. doExport() loops over every preset in export_presets.cfg, so each of the three matrix jobs exports windows, linux and macos in sequence (9 exports for 3 needed) and any failing preset aborts all jobs. The preset names matter because archives are named `<preset>.zip`, which the Rename step expects. Unverified (no v8.0.0 source was available for re-checking): v8.0.0 is reported to add presets_to_export but still have no export_preset input.
- **Evidence:** Upstream action.yml, src/constants.ts and src/godot.ts at v5.2.1 read by three independent reviewers; not run-tested. In the success path each job still finds its own zip, so the impact is wasted time and latent failure coupling.
- **Impact:** About 3x redundant export work per job; one failing preset (see [KI-009](#ki-009)) fails every platform. The macOS path issue ([KI-011](#ki-011)) does not abort Windows/Linux jobs.
- **Reachable from:** Live: deploy.yml Godot Export step.
- **Proposed:** Upgrade to a godot-export release that can filter presets (v8.0.0 is reported to have presets_to_export, unverified) and pass the matrix platform, or drop the matrix and loop once; remove the dead inputs.
- **Verification:** 3 of 3 reviewers lowered the original major to minor.

<a id="ki-046"></a>
### KI-046 — Third-party actions are tag/branch pinned; the secret-bearing itch.io action is pinned to @master

**Severity:** minor · **Kind:** ci · **Area:** CI supply chain · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:27`, `.github/workflows/deploy.yml:93`, `.github/workflows/deploy.yml:150`, `.github/workflows/deploy.yml:163`, `.github/workflows/discord-commits.yml:21`, `.github/workflows/discord-commits.yml:32`
- **Problem:** yeslayla/butler-publish-itchio-action@master receives BUTLER_CREDENTIALS (secrets.BUTLER_API_KEY) while pinned to a moving branch and is Docker-based (built and run at job time). Sniddl/discord-commits@v1.6 receives the Discord webhook; firebelley, softprops, checkout and github-script are pinned to mutable tags. deploy.yml runs with a workflow-wide contents: write token, and checkout does not set persist-credentials: false, so the token sits in .git/config where a compromised Docker action could read it. No Dependabot config exists. actions/checkout and github-script are first-party and lower risk.
- **Evidence:** All uses: lines and the .github listing read; upstream action.yml and entrypoint checked. The unquoted $CHANNEL in the butler script is not exploitable (fixed matrix values).
- **Impact:** A compromised or force-pushed upstream ref could exfiltrate the itch.io key or webhook or tamper with release assets.
- **Reachable from:** Every deploy.yml and discord-commits.yml run.
- **Proposed:** Pin to commit SHAs, enable Dependabot for github-actions, set persist-credentials: false.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-047"></a>
### KI-047 — deploy.yml Discord notification builds JSON with sed, swallows HTTP errors and has a stale thumbnail repo name

**Severity:** minor · **Kind:** ci · **Area:** CI deploy.yml Discord step · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:58-60`, `.github/workflows/deploy.yml:184`, `.github/workflows/deploy.yml:196`, `.github/workflows/deploy.yml:218`
- **Problem:** ESCAPED_LOGS converts only newlines and double quotes, so a backslash or tab in the changelog (for example 'C:\Users path') yields invalid JSON. Discord caps embed field values at 1024 characters (the body is 455 now). `curl ... $DISCORD_WEBHOOK` has no -f or exit-code check, so an HTTP 400 leaves the step green and the announcement silently lost. `BODY<<EOF` uses a fixed delimiter: a changelog line exactly 'EOF' fails the Parse step with 'Invalid format' (loud, not silent truncation). The thumbnail URL uses K4-KC/chess-ai, a renamed repo; both URLs returned 200 in a network check made during the audit on 2026-11-27 (not repeated in the correction pass, which had no network access), so it is cosmetic. The step passes user data through env, which is the safe pattern.
- **Evidence:** Reproduced the sed pipeline on a backslash input (Python json.loads: Invalid escape) and a tab (invalid control character); curl exit 0 on a stubbed HTTP 400; both thumbnail URLs returned 200 (network check observed during the audit on 2026-11-27; not re-checked).
- **Impact:** Release announcements can vanish without any CI failure.
- **Reachable from:** deploy.yml Windows matrix leg only.
- **Proposed:** Build the payload with jq, use curl --fail, and use a random heredoc delimiter.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-048"></a>
### KI-048 — discord-commits.yml interpolates branch names and PR titles directly into shell, and fork PRs fail on the empty webhook secret

**Severity:** minor · **Kind:** ci · **Area:** CI discord-commits.yml · **Status:** Open

- **Where:** `.github/workflows/discord-commits.yml:64`, `.github/workflows/discord-commits.yml:75`, `.github/workflows/discord-commits.yml:86`, `.github/workflows/discord-commits.yml:98`, `.github/workflows/discord-commits.yml:105`
- **Problem:** `${{ github.event.ref }}` (lines 64, 75) and `${{ github.event.pull_request.title }}` (line 86) are expanded into run scripts inside a double-quoted curl -d string, so backticks, $(...) and $VAR in a title or branch name are executed or expanded by bash (a title of Fix `Board` crash loses the word Board; an unbalanced double quote fails the step). Git allows these characters in branch names. Lines 97 and 104 interpolate only an integer PR number and a GitHub login, which are not injectable. Fork PRs receive no secrets, so the unquoted webhook argument is empty, curl exits 2 and the notify jobs fail. Not a privilege escalation: anyone who can create a branch can already edit workflows.
- **Evidence:** Simulated the expanded scripts with curl stubbed (command executed, text dropped) and the real curl with no URL (exit 2). Not run on GitHub.
- **Impact:** Mangled or dropped Discord messages for ordinary titles, code execution on the runner for those with branch or same-repo PR access, red checks on fork PRs.
- **Reachable from:** Live: every branch create/delete and PR opened/closed event.
- **Proposed:** Pass values via env: and reference quoted variables, or build the JSON with jq.
- **Verification:** 3 of 3 reviewers upheld minor (injection sites narrowed to lines 64, 75, 86).

<a id="ki-049"></a>
### KI-049 — discord-commits.yml commit embeds repeat the head commit's file list and can exceed Discord limits

**Severity:** minor · **Kind:** ci · **Area:** CI discord-commits.yml · **Status:** Open

- **Where:** `.github/workflows/discord-commits.yml:19-30`, `.github/workflows/discord-commits.yml:47-53`
- **Problem:** The filelist step fetches only context.sha (the head commit) and injects it as a static value in the embed template. Per the upstream source read during the audit (unverified, see Evidence), Sniddl/discord-commits@v1.6 builds one embed per payload commit from that same template, so every commit of a multi-commit push shows the head commit's files. Discord caps an embed field value at 1024 characters, 6000 per message and 10 embeds per message; commit ac23f27 (67 files) joins to about 2614 characters. The action does not check the HTTP response, so a rejected message is silently lost while the job stays green. The action has a last-commit-only input that would at least make the output consistent.
- **Evidence:** git show --name-only on ac23f27 measured (about 2614 characters). The claims about Sniddl/discord-commits@v1.6 (per-commit embeds from one template, a single POST, no res.ok check, a last-commit-only input) and the Discord limits rest on an upstream read and API documentation that could not be re-checked or tested, so treat them as Unverified.
- **Impact:** Wrong file lists on multi-commit pushes; large pushes can fail to notify without any CI failure.
- **Reachable from:** Live: every push to any branch.
- **Proposed:** Truncate the list, use last-commit-only, or compute per-commit files with a different template.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-050"></a>
### KI-050 — CI exports with Godot 4.5 while the project is saved by 4.7 (was 4.6 at the initial commit); 4.5 logs runnable errors from the 4.7 presets

**Severity:** minor · **Kind:** ci · **Area:** CI / Godot version · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:9`, `C.H.E.S.S/project.godot:15`, `C.H.E.S.S/export_presets.cfg:1-5`, `README.md:45`, `README.md:276`
- **Problem:** GODOT_VERSION is 4.5 while project.godot has config/features '4.7' (8311f09 changed it from 4.6, so the skew predates it). 8311f09 also moved per-preset `runnable` into a [runnable_presets] section. The 4.5 loader calls get_value(section, 'runnable') with no default, logs three 'Couldn't find the given section ... key ... no default was given' errors per editor start and loads all presets as runnable=false; this is harmless for --export-release, but saving presets from a 4.5 editor would write runnable=false. Godot 4.5 has no saved-by-newer-version check on the headless path, and the other 4.6/4.7 scene attributes (unique_id) are ignored. godot-cpp 4.5 with compatibility_minimum 4.5 still loads in newer editors. No Godot 4.5 binary was available to test an actual 4.5 export of this project, and the combination has never run in CI.
- **Evidence:** Godot 4.5-stable editor_export.cpp:266 and config_file.cpp:57-61 read; git history (6573639, 8311f09) and deploy.yml; no CI run exists for this combination.
- **Impact:** CI log noise and a latent risk that a 4.6/4.7-only feature is not caught; releases run on the 4.5 runtime while development uses 4.7.
- **Reachable from:** Every release run.
- **Proposed:** Bump GODOT_VERSION and the template URLs together with the project, or pin the project back.
- **Verification:** Consolidated from 2 reports; 4 of 4 reviewer votes upheld (minor on the version-skew report, info on the runnable report).

<a id="ki-051"></a>
### KI-051 — macOS preset: the .so extension library is never signed and signing and notarization are disabled

**Severity:** minor · **Kind:** build · **Area:** macOS export preset · **Status:** Open

- **Where:** `C.H.E.S.S/export_presets.cfg:158`, `C.H.E.S.S/export_presets.cfg:184`, `C.H.E.S.S/export_presets.cfg:192`, `C.H.E.S.S/export_presets.cfg:214`, `C.H.E.S.S/bin/gdexample.gdextension:12-13`, `SConstruct:7-10`
- **Problem:** Godot 4.5's macOS exporter copies a .so into Contents/Frameworks and the runtime falls back to that path, so loading works. Its signing list is {dylib, framework, empty}, so a .so is never individually signed even with signing on, and _code_sign passes no --deep. The preset has codesign/codesign=0, notarization=0 and disable_library_validation=false; with codesign=0 the auto-fix that forces library validation off never runs. Inferred from standard macOS behaviour, not tested: Gatekeeper blocks the unsigned, un-notarised app until the user overrides it (not .so-specific). The shipped v0.1.0-pre-alpha .so has an ad-hoc linker signature on its arm64 slice and its host executable has no hardened runtime, so the Apple Silicon load-failure concern was not borne out. If Developer ID signing, hardened runtime or notarisation is enabled later, the .so must become a .dylib or .framework and disable_library_validation must be true. Setting codesign=1 alone is not a reliable fix (built-in ad-hoc signing needs a signature on every lipo slice of nested code).
- **Evidence:** Godot 4.5-stable export_plugin.cpp and os_macos.mm, editor/export/codesign.cpp and docs read (upstream sources, not executed; the signing extension list, the absence of --deep and the library-validation gating were re-read against local copies of the exporter sources in the correction pass); a reviewer parsed the Mach-O load commands of the published macOS asset. Nothing was run on macOS.
- **Impact:** macOS downloads need a manual Gatekeeper override today; packaging hazard for proper distribution.
- **Reachable from:** The macos preset when a manual export bundles a locally built library (CI exports cannot reach the signing stage).
- **Proposed:** Build the extension as .dylib or .framework, sign with a Developer ID and notarise; set disable_library_validation=true when hardened runtime is on.
- **Verification:** Reviewers split 2 minor / 1 info; the Apple Silicon load-failure claim was dropped.

<a id="ki-052"></a>
### KI-052 — Exported Windows exe and macOS app carry placeholder version and no publisher metadata (1.0.0.0 / 1.0.0, blank company, product, description)

**Severity:** minor · **Kind:** bug · **Area:** Export presets metadata · **Status:** Open

- **Where:** `C.H.E.S.S/export_presets.cfg:40`, `C.H.E.S.S/export_presets.cfg:46-56`, `C.H.E.S.S/export_presets.cfg:168-170`, `C.H.E.S.S/project.godot:11-17`
- **Problem:** The Windows file_version, product_version, company_name, product_name, file_description, copyright and trademarks and the macOS short_version, version and copyright fields are all empty, and project.godot has no application/config/version. Godot 4.5's get_version falls back to 1.0.0.0 (Windows) or 1.0.0 (macOS); the rebuilt Windows VERSIONINFO carries only the two versions. The real release version (0.1.0-pre-alpha) exists only in the CHANGELOGS.md header CI parses and cannot be copied verbatim: non-numeric versions fall back to the default with a warning, so only a numeric value such as 0.1.0 works. The exe is also unsigned (codesign/enable=false). Icons are fine (config/windows_native_icon and config/icon fallbacks). SmartScreen/UAC publisher comes from the Authenticode signature, not CompanyName.
- **Evidence:** Godot 4.5-stable editor_export_preset.cpp, template_modifier.cpp and the macOS Info.plist code read (upstream sources, not executed; the get_version fallback and the macOS $short_version/$version substitution were re-read against local copies in the correction pass); chess.ico and icon.png checked. No real exported exe was inspected.
- **Impact:** Properties and Task Manager show blank product fields and a version that disagrees with the release tag. Cosmetic, no functional break.
- **Reachable from:** Every windows and macos export.
- **Proposed:** Set application/config/version (numeric) and fill company_name, product_name and file_description for Windows.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-053"></a>
### KI-053 — Locally built Linux extension binaries import glibc 2.38 (Fedora 43 toolchain) and will not load on older distros

**Severity:** minor · **Kind:** build · **Area:** Native-library packaging (Linux) · **Status:** Open

- **Where:** `C.H.E.S.S/bin/libkCC_modules.linux.template_release.x86_64.so`, `C.H.E.S.S/bin/libkCC_modules.linux.template_debug.x86_64.so`, `C.H.E.S.S/bin/gdexample.gdextension:10-11`
- **Problem:** The untracked local Linux libraries import fmodf@GLIBC_2.38, __isoc23_strtoul@GLIBC_2.38, arc4random@GLIBC_2.36 and _dl_find_object@GLIBC_2.35 and were built with the Fedora GCC 15.3.1 toolchain (host glibc 2.42), so dlopen fails with 'GLIBC_2.38 not found' on any distribution whose glibc is older than 2.38 (Inferred from general knowledge of distribution glibc versions, not tested: Ubuntu 22.04, Debian 12 and RHEL 9 are older). The v0.1.0-pre-alpha tag's tracked Linux .so (Ubuntu 24.04 GCC 13.3) also imports GLIBC_2.38, so a past release likely had the same floor. Manifest entries are x86_64 only, matching the presets; the Windows DLLs import only KERNEL32.dll and msvcrt.dll (objdump; Inferred: the C++ runtime is therefore linked statically).
- **Evidence:** objdump -T and readelf on both .so files, strings .comment, ldd --version; the tag's .so read with git. glibc versions of distros are general knowledge.
- **Impact:** Only matters when a Linux build is shipped: the extension never loads and every script using Board, Agent or NeuralNet breaks. CI currently ships no library at all.
- **Reachable from:** A manual Linux export bundling these libraries; not reachable from CI today.
- **Proposed:** Build the Linux extension in an older-glibc container in CI and record the minimum glibc.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-054"></a>
### KI-054 — build_modules.sh assumes Linux/WSL (nproc, OSXCross darwin25.1) and prints a stale '.dylib' message; README sends Mac users to it

**Severity:** minor · **Kind:** build · **Area:** Build scripts · **Status:** Open

- **Where:** `build_modules.sh:19`, `build_modules.sh:31`, `build_modules.sh:82-96`, `build_modules.sh:192`, `build_modules.sh:204`, `build_modules.sh:234`, `SConstruct:7-10`
- **Problem:** The script is interactive only (read -p; piped stdin works and empty input defaults to everything), uses nproc (absent on macOS), hard-codes osxcross_sdk=darwin25.1 and treats OSXCross as present if either the x86_64 or arm64 clang++ exists, but godot-cpp uses `x86_64-apple-<sdk>-clang` for the default universal arch, so an arm64-only toolchain passes the check and then fails inside scons. Choosing only macOS on a stock Mac ends with 'Error: No builds selected'. The final summary says 'macOS binaries (.dylib) compiled' although SConstruct forces .so and the manifest references .so. Output names match the manifest for default invocations. README.md:185-191 tells macOS users to run ./build_modules.sh, and the working native script (build_modules_macos.sh) is itself broken ([KI-008](#ki-008)).
- **Evidence:** Script, godot-cpp macos.py and godotcpp.py read; piped-stdin behaviour tested with a scratch snippet. No build was run.
- **Impact:** Cosmetic message error and a Linux-host-centric script; no CI usage today.
- **Reachable from:** Manual invocation on Linux/WSL.
- **Proposed:** Accept env/args for non-interactive runs, fix the message, make the OSXCross check match what godot-cpp invokes, point README at the native macOS route.
- **Verification:** 2 of 3 reviewer votes upheld minor, 1 suggested info.

<a id="ki-055"></a>
### KI-055 — No LICENSE file although README declares MIT; asset licences unstated

**Severity:** minor · **Kind:** risk · **Area:** Repo hygiene / licensing · **Status:** Open

- **Where:** `README.md:270-272`, `C.H.E.S.S/assets/fonts/SheepyK4.ttc`
- **Problem:** README says 'MIT License' with no text, holder or year, and no LICENSE/COPYING/NOTICE exists anywhere in the tracked tree or in history (only deleted third-party licences). godot-cpp/LICENSE.md is outside the repo. Asset licences are not stated: SheepyK4.ttc embeds a description saying it is based on the font of the game 'Sheepy: A Short Adventure', so its redistribution terms are unstated. The README line is an informal declaration of intent, so 'no licence at all' is slightly strong, but MIT requires the notice to travel with copies.
- **Evidence:** git ls-files and git log --all searches for licence files; strings on the font; README read.
- **Impact:** Contributors and users have no effective licence text; derived-font provenance is unclear.
- **Reachable from:** N/A (repo metadata).
- **Proposed:** Add a LICENSE (MIT) with holder and year and a note on third-party and asset licences.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-056"></a>
### KI-056 — Commit history contains Co-Authored-By trailers that the project's own no-attribution rule forbids

**Severity:** minor · **Kind:** risk · **Area:** Repo conventions · **Status:** Open

- **Where:** `CLAUDE.md:93`
- **Problem:** CLAUDE.md:93 forbids Co-Authored-By trailers that credit a tool as co-author. Two commits in the history up to cdb5f3b carry such a trailer: cdb5f3b (2026-11-27) and 7f8df59 (2026-11-10); the three later commits up to c6edbcc carry none. Only cdb5f3b is a true violation: 7f8df59 predates the rule (the rule was added in eef60a4, which is not an ancestor of 7f8df59). After the audited commit, c6edbcc added .claude/skills/commit/SKILL.md, which forbids trailers and says to leave older commits alone (that file does not exist at cdb5f3b). Backup branches (pre-squash) carry about ten more (12 trailer matches across all refs in total). The rule is already documented, so a CONTRIBUTING file adds little.
- **Evidence:** git log --grep and merge-base checks by three independent reviewers; rule line read; SKILL.md read at HEAD (c6edbcc), not at cdb5f3b (`git cat-file -e cdb5f3b:.claude/skills/commit/SKILL.md` fails).
- **Impact:** Convention drift; cdb5f3b is pushed to origin/fix/we're-back, so cleanup would need a rewrite of that branch.
- **Reachable from:** N/A (history).
- **Proposed:** Configure the tooling to omit trailers for this repo; optionally reword cdb5f3b before merging.
- **Verification:** 2 of 3 reviewer votes upheld minor, 1 suggested info.

<a id="ki-057"></a>
### KI-057 — README Stockfish section and project tree describe a directory and tool that do not exist

**Severity:** minor · **Kind:** stale-doc · **Area:** README · **Status:** Open

- **Where:** `README.md:194-217`, `README.md:230`, `.gitignore:44`
- **Problem:** README says 'Stockfish is included for debugging, perft tests, and position analysis' and shows a stockfish/ directory with build commands (and line 198 says to download it, contradicting 'included'). No stockfish directory is tracked, nothing in code or scripts references it, and the Perft scene compares against no reference engine. Stockfish was vendored in 7b5b198 and removed with a gitignore rule in c516f65; the ignore rule is at .gitignore:44.
- **Evidence:** grep over the worktree (README, .gitignore and CLAUDE.md only); git history; perft_analysis.gd has no OS.execute.
- **Impact:** Misleads contributors into expecting an automated reference check.
- **Reachable from:** N/A (docs).
- **Proposed:** Delete the section or describe it as an optional manual external tool; fix the tree.
- **Verification:** 3 of 3 reviewers upheld minor.

<a id="ki-058"></a>
### KI-058 — README install steps, project tree and prerequisites do not match the repo layout

**Severity:** minor · **Kind:** stale-doc · **Area:** README · **Status:** Open

- **Where:** `README.md:83`, `README.md:91-93`, `README.md:110-113`, `README.md:51`, `README.md:185-192`, `README.md:219-235`, `requirements.txt:1`
- **Problem:** Step 5 says to import `<clone>/project.godot` but it is at C.H.E.S.S/project.godot (the browser lets users find it). The clone URL and dir C.H.E.S.S.-Competitive-Hybrid-Engine-Strategy-Simulator differ from the origin name and from deploy.yml's K4-KC/chess-ai (all reported to redirect in a network check made during the audit on 2026-11-27, not re-checked, so cloning works). The tree shows aseprite/ at the root (it is C.H.E.S.S/aseprite/), the non-existent stockfish/, and omits .github/, TRAINING_GUIDE.md, build_modules_macos.sh, CHANGELOGS.md, export_presets.cfg, CLAUDE.md and the models output dir. The macOS section sends users to build_modules.sh (Linux/WSL, nproc, OSXCross) and never mentions the native script. 'Python 3.6+' conflicts with pinned SCons 4.10.1 (reported to require >=3.7 by the PyPI metadata read during the audit; not re-checked, as the correction pass had no network access). 'Aseprite Wizard addon' is claimed but C.H.E.S.S/addons/ is gitignored and no editor plugin is enabled.
- **Evidence:** git ls-files tree; README lines; PyPI metadata for SCons 4.10.1 and curl redirect checks on the repo URLs (network observations made during the audit on 2026-11-27; not re-checked).
- **Impact:** A new contributor following the README must guess the import path and the macOS build route.
- **Reachable from:** N/A (docs).
- **Proposed:** Rewrite Quick Start against the real layout, document the scons commands and the native macOS script.
- **Verification:** 3 of 3 reviewers upheld minor; the clone-URL sub-claim was weakened (redirects work).

<a id="ki-059"></a>
### KI-059 — README feature/limitation claims diverge from the code (NN 'placeholder', no save/load, 4.5, tabs, CvC, draws)

**Severity:** minor · **Kind:** stale-doc · **Area:** README · **Status:** Open

- **Where:** `README.md:5`, `README.md:21`, `README.md:31-34`, `README.md:45`, `README.md:73`, `README.md:75`, `README.md:262`
- **Problem:** README calls NN evaluation 'structural only (placeholder)' and says there is no save/load, while neural_network.cpp (865 lines) implements a trainable MLP with save_network/load_network and computer_vs_computer.gd is a training harness (broken by [KI-006](#ki-006)). Game Modes omits CvC and presents PvC as working. 'Draw condition recognition' covers only stalemate and the 50-move rule. 'Latest stable Godot 4.5' is stale against project.godot '4.7' (the '4.5+' prerequisite is not a conflict; CI and godot-cpp are both 4.5). 'C++: Use tabs' is wrong: every modules file uses 4 spaces and GDScript uses tabs. 'Current Stable Version' sits beside a pre-alpha tag.
- **Evidence:** Tab/space line counts per file, board.cpp:1503, neural_network.cpp bind list, project.godot:15; the NN 'placeholder' wording is defensible for in-search evaluation (constant 0).
- **Impact:** README under-reports the NN work and over-reports PvC and draw detection.
- **Reachable from:** N/A (docs).
- **Proposed:** Update the feature and limitations lists and the style guide.
- **Verification:** 3 of 3 reviewers upheld minor with narrowed sub-claims (4.5+ prerequisite and draw wording not contradictions).

<a id="ki-060"></a>
### KI-060 — TRAINING_GUIDE has stale source links and model paths, wrong save/load examples and a wrong 'Models Not Saving' entry

**Severity:** minor · **Kind:** stale-doc · **Area:** TRAINING_GUIDE.md · **Status:** Open

- **Where:** `TRAINING_GUIDE.md:147-149`, `TRAINING_GUIDE.md:177`, `TRAINING_GUIDE.md:203`, `TRAINING_GUIDE.md:223`, `TRAINING_GUIDE.md:267-289`, `TRAINING_GUIDE.md:402-406`, `C.H.E.S.S/modules/neural_network.cpp:468-492`
- **Problem:** Links point at `src/neural_network.h`, `src/agent.*` and `keychan-chess/scenes/computer_vs_computer.gd`, which do not exist (real: `C.H.E.S.S/modules/*` and `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd`). Models are documented at `res://assets/models/*.nn` and loaded with `load_network('res://assets/models/white_agent.nn')`, but C++ always builds res://models/ + name, so those calls fail; bare names ('white_agent') are required and files land in C.H.E.S.S/models/. 'Create res://assets/models/ manually' is wrong: save_network creates res://models itself, and the guide never says res:// is read-only in exports. The shipped scene default LOAD_MODELS_ON_START=true is never mentioned (the guide's false settings are valid edits). The same wrong constants are in computer_vs_computer.gd:20-21.
- **Evidence:** git ls-files shows no src/ or keychan-chess/; neural_network.cpp:490/565; the stage-1 and stage-2 flows traced by independent reviewers.
- **Impact:** Following the guide produces a failed save and load.
- **Reachable from:** N/A (docs).
- **Proposed:** Rewrite the Model Files and Troubleshooting sections around bare names and res://models (or user://models after a code change); keep the scene constants in sync.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld minor.

<a id="ki-061"></a>
### KI-061 — TRAINING_GUIDE and the agent.cpp comment give wrong score_to_target example values; the clamp and black negation are undocumented

**Severity:** minor · **Kind:** stale-doc · **Area:** TRAINING_GUIDE.md / agent.cpp · **Status:** Open

- **Where:** `TRAINING_GUIDE.md:90-96`, `TRAINING_GUIDE.md:210-219`, `C.H.E.S.S/modules/agent.cpp:787-808`
- **Problem:** The formula 1/(1+exp(-cp/600)) is implemented as documented, but the examples are wrong: +300 cp gives 0.6225 (documented 0.75), -300 gives 0.3775 (0.25), +1000 gives 0.8411 (0.88, and -1000 gives 0.1589, not 0.12), and the distillation diagram's +250 gives 0.6027 (0.72). The examples imply mutually inconsistent scales (about 273 and 502), so changing the scale does not fix them. The guide omits that the target is clamped to [0.01, 0.99] (binding only past about +/-2757 cp, i.e. mate scores) and that black's target uses the negated material score. The agent.cpp:788-793 comment repeats the wrong table.
- **Evidence:** Recomputed with Python on the code's formula and scale 600.
- **Impact:** Misleads anyone tuning the scale or interpreting loss values; no runtime effect.
- **Reachable from:** N/A (docs and a comment).
- **Proposed:** Replace the table with 0.62/0.38/0.84/0.16/0.60, update the C++ comment, document the clamp and the black negation.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld minor.

<a id="ki-062"></a>
### KI-062 — TRAINING_GUIDE claims NN-driven search, tactical learning and an 'always 0.5' troubleshooting entry that contradict the implementation

**Severity:** minor · **Kind:** stale-doc · **Area:** TRAINING_GUIDE.md · **Status:** Open

- **Where:** `TRAINING_GUIDE.md:64-68`, `TRAINING_GUIDE.md:79-86`, `TRAINING_GUIDE.md:98-107`, `TRAINING_GUIDE.md:125-130`, `TRAINING_GUIDE.md:396-400`, `TRAINING_GUIDE.md:479-484`, `C.H.E.S.S/modules/agent.cpp:515`
- **Problem:** The guide says heuristic training makes agents 'play moves that preserve/gain material', that distillation search 'uses neural network evaluation at leaf nodes' and teaches forks, pins and skewers, and that the result 'plays tactically sound moves'. Because Agent::evaluate truncates the sigmoid output to int, NN leaf scores are 0, the trained net never influences move choice and the distillation teacher is a constant 0.5 apart from mates (Stage 2 also cannot load the models Stage 1 cannot save). 'Network outputs always 0.5 - Cause: weights not being updated' omits the real silent sources: forward_pass returns 0.5 for an uninitialised net, missing weights or an input-size mismatch, and train_on_current_position returns 0.0 whenever use_neural_network is false or the net is uninitialised (the shipped CvC default). There is no known-issues section.
- **Evidence:** Traced by independent reviewers through computer_vs_computer.gd, agent.cpp and neural_network.cpp; a concrete Qxd5 trace shows the NN agent giving up a queen.
- **Impact:** Readers expect working NN play and distillation that the code cannot deliver; the guide should state NN evaluation is non-functional.
- **Reachable from:** N/A (docs).
- **Proposed:** Document the NN eval as non-functional until [KI-002](#ki-002) and [KI-028](#ki-028) are fixed and list the real causes of constant 0.5/0.0 outputs.
- **Verification:** Consolidated from 2 reports; 6 of 6 reviewer votes upheld minor.

## Informational findings and structural debt

<a id="ki-063"></a>
### KI-063 — Fast and UI/Array pipelines agree on every legal position tested; duplication is the only standing risk

**Severity:** info · **Kind:** tech-debt · **Area:** Board rules engine / two pipelines · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:731-873`, `C.H.E.S.S/modules/board.cpp:915-1209`, `C.H.E.S.S/modules/board.cpp:494-520`, `C.H.E.S.S/modules/board.cpp:1517-1585`
- **Problem:** make_move_fast/unmake_move_fast and make_move_internal/revert_move_internal are near-copies (castling rights, ep, rook-corner rights, Zobrist, piece lists), and the make/test-own-king/unmake sequence repeats in has_legal_moves, count_all_moves and get_perft_analysis plus four times in agent.cpp. No behavioural divergence was found on legal positions: perft totals match published values (start 20/400/8902/197281/4865609; Kiwipete 48/2039/97862/4085603; positions 3-6 too), and 600 random games (117,068 plies) kept incremental hash == calculate_hash, piece lists, king caches and make/unmake/revert state consistent, with UI and fast legal sets equal at every perft node. The pipelines do diverge on inconsistent FENs (castling: [KI-013](#ki-013); king-less: [KI-015](#ki-015)).
- **Evidence:** Dynamic check done outside the repo: unmodified board.cpp and zobrist.cpp compiled against hand-written stub godot-cpp headers; Array/Dictionary behaviour not covered.
- **Impact:** No bug on normal play. Any rule change must go into both pipelines; the harness could become a regression test.
- **Reachable from:** All modes: PvP/PvC use the UI path; Perft and Agent use the fast path.
- **Proposed:** Turn the harness into a regression test (perft counts, hash and list invariants); consider sharing code between pipelines.
- **Verification:** 1 of 1 reviewer vote upheld (could not re-run the harness; quoted counts are the standard published values).

<a id="ki-064"></a>
### KI-064 — En-passant square is stored, emitted in FEN and Zobrist-hashed after every double pawn push, even when no enemy pawn can capture

**Severity:** info · **Kind:** tech-debt · **Area:** FEN emission / Zobrist hashing · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1173-1180`, `C.H.E.S.S/modules/board.cpp:793-800`, `C.H.E.S.S/modules/board.cpp:131-134`, `C.H.E.S.S/modules/board.cpp:408-413`
- **Problem:** make_move_internal and make_move_fast set en_passant_target and XOR its file key into the hash on every two-square pawn move without checking for an adjacent enemy pawn. generate_fen prints it and calculate_hash hashes it, so the three stay consistent (incremental and recomputed hashes were found equal). Rule-identical positions reached by different move orders get different hashes and FEN strings, which lowers TT hits, differs from engines that emit only capturable ep squares, and would be a trap for hash-based repetition detection. Move generation stays correct and perft is unaffected.
- **Evidence:** Code reading of both make functions, generate_fen and calculate_hash.
- **Impact:** Lower TT hit rate and FEN output that differs from some external tools; no wrong moves.
- **Reachable from:** Every double pawn push in PvP/PvC/CvC/Perft.
- **Proposed:** Record and hash the ep square only when an enemy pawn attacks it, or document the convention.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-065"></a>
### KI-065 — Board.make_move() trusts its caller: no legality, turn or promotion_pending check, always promotes to queen

**Severity:** info · **Kind:** risk · **Area:** Board move application (AI path) · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:1461-1483`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:475`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:412`
- **Problem:** make_move only bounds-checks the squares and a non-empty source, then runs make_move_internal and force-replaces a pawn reaching the last rank with a queen. It ignores promotion_pending and whose turn it is, so an illegal or own-piece target is applied as given and the turn flips. Castling and en passant are inferred purely from king displacement and the ep square, so AI castling and ep are handled correctly. The Agent generates four promotion types but returns no piece (see [KI-020](#ki-020)).
- **Evidence:** Code read; callers pass Agent results straight in.
- **Impact:** Cosmetic for correct AI output, but any buggy search result is applied without a safety net.
- **Reachable from:** CvC; PvC once fixed. Not the default PvP scene.
- **Proposed:** Carry the promotion piece in the AI result and add an optional legality check for debug builds.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-066"></a>
### KI-066 — Board._ready() discards any FEN set before add_child; an un-added Board is empty with king cache 4/60, all castling rights and hash 0

**Severity:** info · **Kind:** tech-debt · **Area:** Board lifecycle · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.cpp:145-171`, `C.H.E.S.S/modules/board.cpp:234-274`
- **Problem:** _ready() calls initialize_starting_position(), overwriting an earlier setup_board (confirmed). One detail CLAUDE.md omits: after the constructor, an un-added Board has empty squares (clear_board) but white/black king cache 4/60, all four castling rights true and current_hash 0, so its hash differs from calculate_hash() of the empty squares and its king cache points at empty squares. All five scene scripts call add_child before setup_board.
- **Evidence:** board.cpp lines 145-171, 200-209, 234-274 and board_0.gd:56-65.
- **Impact:** None in live scenes; relevant only if a detached Board is used (an Agent or perft run) and assumed consistent.
- **Reachable from:** Not triggered by any current scene.
- **Proposed:** Initialise the constructor state consistently or document it.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-067"></a>
### KI-067 — Piece-list swap-remove reorders pieces on every make/unmake, so move-generation order and equal-score tie-breaking depend on search history

**Severity:** info · **Kind:** tech-debt · **Area:** Piece lists / determinism · **Status:** Open

- **Where:** `C.H.E.S.S/modules/board.h:115-142`, `C.H.E.S.S/modules/board.cpp:696-727`, `C.H.E.S.S/modules/board.cpp:775`, `C.H.E.S.S/modules/board.cpp:832-835`
- **Problem:** remove_piece_from_list overwrites the removed slot with the last element and add_piece_to_list appends, so make plus unmake restores the same set of squares in a different order; generate_all_pseudo_legal iterates in list order. Played UI moves permute the lists too. From the start position the first moves 'b1c3 b1a3 g1h3 ...' become 'h2h3 h2h4 g1h3 ...' after one make/unmake. Perft totals are unaffected; Agent tie-breaks among equal scores (strict > at the root) follow the move-ordering result, which falls back to generation order for moves with equal ordering scores (for example quiet moves with no history score), and combined with the never-cleared static TT the chosen move is not a pure function of the FEN.
- **Evidence:** Harness (standalone C++ harness against board.cpp): from the start position the first eight generated moves b1c3 b1a3 g1h3 g1f3 a2a3 a2a4 b2b3 b2b4 became h2h3 h2h4 g1h3 g1f3 a2a3 a2a4 b2b3 b2b4 after make_move_fast and unmake_move_fast of the first move. An independent reviewer's hand-trace of the list permutation agrees.
- **Impact:** AI behaviour is hard to reproduce for debugging or tests.
- **Reachable from:** Agent search in CvC (and PvC once fixed).
- **Proposed:** Restore slot order on unmake or sort moves deterministically before ordering.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-068"></a>
### KI-068 — Terminal test (is_king_in_check + has_legal_moves) runs at every node and interior nodes generate moves twice

**Severity:** info · **Kind:** tech-debt · **Area:** Agent search / terminal handling · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:367-392`, `C.H.E.S.S/modules/agent.cpp:395-398`, `C.H.E.S.S/modules/board.cpp:494-520`
- **Problem:** The terminal check (368-378) deliberately precedes the depth==0 test so a mate at the horizon is seen; that order is correct. The cost: is_king_in_check is computed unconditionally though in_check is read only when there are no moves, and has_legal_moves generates pseudo-legal moves and make/unmakes until one is legal, after which interior nodes generate the same list again (396). Mate and stalemate leaves return before any tt_store, so terminal positions are never cached. No other terminal conditions (50-move, repetition, insufficient material) are visible to search.
- **Evidence:** Hand traces of mate-in-1 at depth 1 and a stalemating move; per-node cost derived from the call structure, not measured.
- **Impact:** Search throughput only; no wrong results from the ordering.
- **Reachable from:** computer_vs_computer.tscn via run_iterative_deepening.
- **Proposed:** Reuse the generated list for the terminal test and compute in_check only when no legal move exists.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-069"></a>
### KI-069 — Search logic exists in four copies: root loops are identical, max/min branches differ only in direction and TT flags; get_best_move has no GDScript caller

**Severity:** info · **Kind:** tech-debt · **Area:** Agent search / code duplication · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:337`, `C.H.E.S.S/modules/agent.cpp:411-500`, `C.H.E.S.S/modules/agent.cpp:591-667`, `C.H.E.S.S/modules/agent.cpp:669-757`
- **Problem:** get_best_move's root loop (599-656) and run_iterative_deepening's inner loop (680-737) are identical after whitespace and the depth rename; they differ only around the loop (ID adds the early break on |score| >= CHECKMATE_SCORE-100 and a depth key). The max and min branches differ in six places (initial value, comparison, alpha/beta update, cutoff test, is_maximizing argument, cutoff flag) plus the one real asymmetry: the normal-exit TT flag (see [KI-004](#ki-004)). get_best_move is bound but never called from GDScript; the live callers use run_iterative_deepening (computer_vs_computer.gd:370/514, player_vs_computer.gd:435), so the live code is effectively three copies.
- **Evidence:** diff over extracted line ranges (identical for the root loops); grep over scenes for callers.
- **Impact:** No new defect; every ordering or TT change must still touch all used copies.
- **Reachable from:** run_iterative_deepening live in CvC; get_best_move dead from GDScript.
- **Proposed:** Consolidate into a single negamax and one root routine.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-070"></a>
### KI-070 — Evaluation is material-only with no positional terms, quiescence or draw scoring, so equal-material choices come from move-ordering ties

**Severity:** info · **Kind:** missing-feature · **Area:** Agent evaluation / move selection · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:522-552`, `C.H.E.S.S/modules/agent.cpp:246-298`, `C.H.E.S.S/modules/agent.cpp:595-596`, `C.H.E.S.S/modules/agent.cpp:635`, `C.H.E.S.S/modules/agent.cpp:716`
- **Problem:** evaluate_material sums only P/N/B/R/Q values (king 0); there are no piece-square tables, mobility, king-safety or pawn terms, no quiescence and no repetition or insufficient-material scoring in the fast path. The root's strict comparison keeps the first of equal moves. clear_killers and clear_history run once at the start of run_iterative_deepening (and of get_best_move), not per iteration, so in the first two iterations the quiet root order is TT move, then promotions and captures, then castling (+50), then generation order; from the third iteration on, history scores accumulated by quiet cutoffs (up to SCORE_HISTORY_MAX = 7000, applied when the history value is positive) also order the quiet root moves. sort_moves uses insertion sort below 10 moves and unstable std::sort otherwise. This is the only evaluation that actually runs in default CvC. README.md:24 still claims 'material and positional evaluation'.
- **Evidence:** grep for pst/positional/quiescence finds nothing; ordering constants in agent.h and agent.cpp.
- **Impact:** Inferred: with no term that separates equal-material positions, a root choice among equal moves is decided by move ordering and the keep-the-first rule (see Problem) rather than by any plan, so progress in quiet or simple endgame positions beyond the search horizon is not expected. Play strength was not measured.
- **Reachable from:** computer_vs_computer.tscn default path.
- **Proposed:** Add piece-square tables and mobility/king safety, quiescence, and tie scrubbing.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-071"></a>
### KI-071 — Search mutates the shared Board and an unsynchronised static TT; live CvC is safe only because searches are strictly serialised

**Severity:** info · **Kind:** risk · **Area:** Concurrency / shared Board and TT · **Status:** Open

- **Where:** `C.H.E.S.S/modules/agent.cpp:417-449`, `C.H.E.S.S/modules/agent.cpp:106-125`, `C.H.E.S.S/modules/board.cpp:494-514`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:338-392`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:435-443`
- **Problem:** Agent searches in place with make_move_fast/unmake_move_fast; Board::has_legal_moves is const but const_casts and mutates squares[]. tt_table, tt_age and tt_initialized are plain statics with no locking and the Agent holds a raw Board* with no lifetime check. In CvC only one worker exists at a time: make_next_ai_move starts it, _on_ai_search_complete joins it before make_move or training, and the next search is scheduled via call_deferred; training and distillation run on the main thread after the join, and _exit_tree joins the worker (no stop flag). make_next_ai_move's is_game_over() call at line 340 precedes the ai_thinking guard but is unreachable during a search.
- **Evidence:** Static trace of computer_vs_computer.gd:338-440; no second concurrent search or board access found.
- **Impact:** No race today; any change that allows two concurrent searches or a Board query during a search will corrupt the board and TT.
- **Reachable from:** computer_vs_computer.tscn (live); PvC is broken.
- **Proposed:** Add a stop flag/atomic, give each search its own Board copy or add a mutex.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-072"></a>
### KI-072 — Static TT is allocated with new[] and never freed; uninitialize_chess_ai_module is empty

**Severity:** info · **Kind:** tech-debt · **Area:** Extension lifecycle · **Status:** Open

- **Where:** `C.H.E.S.S/modules/register_types.cpp:19-29`, `C.H.E.S.S/modules/agent.cpp:118-125`, `C.H.E.S.S/modules/agent.cpp:773-775`, `C.H.E.S.S/modules/agent.h:56-67`
- **Problem:** The 2^20-entry table is allocated by the first Agent constructor (init_tt) and lives until process exit; the terminator body is only the level check and the Agent destructor does not free it. TTEntry is 16 bytes, so the table is 16 MiB, not the '~24MB' in the agent.h:56 comment. Registration order (Board, NeuralNet, Agent) is correct for the inheritance chain; the register_types.cpp comment is outdated. Harmless while the library is not reloadable (the manifest has no reloadable = true).
- **Evidence:** Code read; sizeof arithmetic for TTEntry.
- **Impact:** None today; would leak or dangle if the library became reloadable.
- **Reachable from:** Library unload (editor/game exit).
- **Proposed:** Free tt_table in uninitialize_chess_ai_module and fix the size comment.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-073"></a>
### KI-073 — initialize_neural_network uses unseeded libc rand(): identical initial weights on every launch

**Severity:** info · **Kind:** risk · **Area:** NeuralNet initialisation · **Status:** Open

- **Where:** `C.H.E.S.S/modules/neural_network.cpp:292-302`
- **Problem:** Weights are drawn as `(rand()/RAND_MAX - 0.5)*2*xavier_factor` and nothing in modules/, SConstruct or godot-cpp calls srand, so unless the engine seeds libc rand every process produces the same initial networks (white and black differ only by consuming consecutive draws). The range is +/-sqrt(2/(in+out)), narrower than Xavier-uniform sqrt(6/(in+out)) although the comment says Xavier.
- **Evidence:** grep for srand across the repo and godot-cpp; neural_network.cpp:301. Runtime (Godot 4.7.2 headless): two [4,3,1] relu nets created in one process gave predict([1,2,3,4]) = 0.44793060421944 and 0.49951159954071, and each of two separate launches printed exactly those two values, so the engine did not seed libc rand differently per launch. Other Godot versions were not checked.
- **Impact:** Training runs are reproducible only by accident; no way for a script to seed or vary initialisation.
- **Reachable from:** CvC with LOAD_MODELS_ON_START=false (computer_vs_computer.gd:163, 167).
- **Proposed:** Use Godot's RandomNumberGenerator (seedable) or expose a seed argument.
- **Verification:** 1 of 1 reviewer vote upheld info (medium confidence on the engine-side premise, since confirmed for Godot 4.7.2 by the runtime check above).

<a id="ki-074"></a>
### KI-074 — Model files: models/ is not gitignored, res:// is read-only in exports with no user:// fallback, and include_filter would not ship .nn files

**Severity:** info · **Kind:** risk · **Area:** Model persistence / export presets · **Status:** Open

- **Where:** `.gitignore:1-50`, `C.H.E.S.S/modules/neural_network.cpp:475-500`, `C.H.E.S.S/export_presets.cfg:13-15`, `C.H.E.S.S/export_presets.cfg:88-90`, `C.H.E.S.S/export_presets.cfg:138-140`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:20-21`
- **Problem:** save_network writes `res://models/<name>.nn` (creating the directory); .gitignore has no `models/` or `*.nn` rule, so a successful save leaves roughly 0.93 MB untracked-but-not-ignored files per agent ([781,256,128,1]: 932,932 bytes: 233,217 floats x 4 bytes plus a 40-byte header and 24 bytes of per-layer count fields, confirmed by the headless save in Evidence) that are easy to commit (the `/commit` skill added after the audited commit, in c6edbcc, says to leave `*.nn` uncommitted). In an exported build res:// is the read-only PCK so saving fails, and all presets use export_filter=all_resources with an empty include_filter, which by Godot's documented behaviour does not pack non-resource files such as .nn, so a shipped model would be missing. Today no scene writes or loads a .nn with its shipped constants ([KI-006](#ki-006)); a script calling save_network with a bare name does write one (see Evidence), nothing in a shipped path needs one, and neither models/ nor assets/models/ exists.
- **Evidence:** git check-ignore returned not-ignored; preset text read; Godot export-filter behaviour from docs, not run-tested. Runtime (Godot 4.7.2 headless on a scratch copy of the project): `initialize_neural_network([781,256,128,1], "relu")` then `save_network("sz_probe")` returned true and wrote a 932,932-byte file to `res://models/` (`FileAccess.get_length()` and `ls -l`).
- **Impact:** Latent: accidental commits of large binaries once [KI-006](#ki-006) is fixed, and no way to ship or save models in released builds.
- **Reachable from:** CvC after a game ends; once [KI-006](#ki-006) is fixed.
- **Proposed:** Gitignore or deliberately track `models/`, add `*.nn` to include_filter if a default model should ship, and save to user://models/.
- **Verification:** Consolidated from 3 reports; severity set to info (dormant; the gitignore report had 2 of 3 reviewer votes at minor).

<a id="ki-075"></a>
### KI-075 — PvC, CvC and Perft draw the board at the viewport's top-left with a 1px art/grid offset and no background; input and layout have drifted from PvP

**Severity:** info · **Kind:** tech-debt · **Area:** Per-scene drift vs PvP · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.tscn:9`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.tscn:9`, `C.H.E.S.S/scenes/perft_analysis/perft_analysis.tscn:9`, `C.H.E.S.S/scenes/player_vs_computer/player_vs_computer.gd:248`, `C.H.E.S.S/scenes/computer_vs_computer/computer_vs_computer.gd:571-573`
- **Problem:** The three scenes use a root Node2D with a centred 480x270 Board0 sprite at (64,64) whose opaque board art occupies x176-303, y72-199 of the texture, so the art lands at screen x0-127, y1-128 while pieces and highlights sit on a 0-127 grid (1px lower art). The board sits in the top-left corner with no background layer. PvP instead centres a 128x128 board0 TextureRect over a full-screen background, parents pieces to it and reads clicks with get_local_mouse_position(); PvC/Perft use global event.position. Only PvP has aura, animated highlights and seasonal sprites; CvC has no _input or promotion UI. CvC carries unused helpers (pixel_to_grid, is_on_board) and variables (training_positions/targets).
- **Evidence:** Decoded board0.png opaque bounds (176..303 x 72..199) and traced Sprite2D centring; the 1px offset is arithmetic, not observed in the engine.
- **Impact:** Cosmetic and maintenance cost: a layout or input fix in PvP does not propagate to the other three scenes.
- **Reachable from:** Any of the scenes launched directly.
- **Proposed:** Extract a shared board-view scene or helper (rendering, coordinate conversion, input).
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-076"></a>
### KI-076 — Dead and orphaned code, assets and scene nodes in the live PvP area

**Severity:** info · **Kind:** tech-debt · **Area:** player_vs_player.gd, window_dpi.gd, PvP scene, assets · **Status:** Open

- **Where:** `C.H.E.S.S/scenes/player_vs_player/player_vs_player.gd:3-4`, `C.H.E.S.S/scenes/player_vs_player/player_vs_player.gd:33-51`, `C.H.E.S.S/window_dpi.gd:3`, `C.H.E.S.S/scenes/player_vs_player/player_vs_player.tscn:105-153`
- **Problem:** player_vs_player.gd is referenced by no scene or script and preloads 18 files that do not exist (`assets/sprites/highlights/*.png` and `pieces/{p,n,b,r,q,k}{0,1}.png`, plus santa kings; they were deleted when the board_sheet atlas replaced them on the pre-squash branches); it uses the old 64px TILE_SIZE and is a near-duplicate of board_0.gd. window_dpi.gd (512x512 base, forces content scale and window size) is referenced by no autoload, scene or script. The PvP scene carries two hidden dead nodes (TextureButton with an empty AtlasTexture, BGStensil with an embedded 480x270 WebP). Unreferenced assets: `backgroundBGLayer_.png`, `board0.json`, and SheepyK4.ttc (used only by the disabled menu). window_dpi.gd forces size only on screen/scale changes, not every frame. The main menu and main.gd are bypassed.
- **Evidence:** grep over gd/tscn/godot/cfg for each uid and path; shell loop reporting all 18 preloaded paths MISSING; git history of the deleted assets.
- **Impact:** Confusing duplicates and a broken-by-construction script for contributors; no runtime effect.
- **Reachable from:** Not reachable from any live scene.
- **Proposed:** Delete the orphaned scripts and unused nodes/assets or mark them as legacy.
- **Verification:** 1 of 1 reviewer vote upheld info; its claim 'never existed in git history' was corrected (existed on pre-squash branches).

<a id="ki-077"></a>
### KI-077 — Asset and export pipelines depend on editor plugins that are not in the repo (Aseprite Wizard, Itch.io export options)

**Severity:** info · **Kind:** tech-debt · **Area:** Project config / asset pipeline · **Status:** Open

- **Where:** `.gitignore:41`, `C.H.E.S.S/project.godot:28-30`, `C.H.E.S.S/scenes/player_vs_player/player_vs_player.tscn:38-62`, `C.H.E.S.S/export_presets.cfg:77-80`
- **Problem:** board_sheet.png/json and the PvP background and board textures are generated from the committed `C.H.E.S.S/aseprite/*.aseprite` sources (hidden by a .gdignore) by the Aseprite Wizard plugin, recorded in the scene's `_aseprite_wizard_config_` metadata. The plugin is not in the repo (C.H.E.S.S/addons/ is gitignored, none exists, editor_plugins enabled is empty). The export presets also carry `Itch.io/*` options from another addon that is not in the repo; CI publishes via butler instead. A fresh clone can render the committed outputs but cannot regenerate the art or use those options without sourcing the plugins.
- **Evidence:** ls C.H.E.S.S shows no addons/; project.godot:30; scene metadata and preset text read.
- **Impact:** The art pipeline is not reproducible from the repo alone; needs documenting for contributors.
- **Reachable from:** N/A (build and tooling).
- **Proposed:** Document the required plugins and versions in README.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-078"></a>
### KI-078 — SConstruct/manifest output-name contract: several scons options and ARM hosts produce unloadable names

**Severity:** info · **Kind:** build · **Area:** SConstruct / gdexample.gdextension · **Status:** Open

- **Where:** `SConstruct:7-10`, `SConstruct:31-34`, `C.H.E.S.S/bin/gdexample.gdextension:8-13`, `godot-cpp/tools/godotcpp.py:410-432`, `godot-cpp/tools/godotcpp.py:480-507`
- **Problem:** Output is C.H.E.S.S/bin/libkCC_modules + godot-cpp's suffix (.platform.target plus .dev, .double, .arch, .nothreads) + SHLIBSUFFIX (forced .so on macOS). The manifest lists only linux/windows x86_64 debug+release and macos universal .so, so dev_build, precision=double, threads=no, target=editor, any non-x86_64 arch on Linux/Windows (including an ARM host's auto-detected arm64) and non-universal macOS archs yield names the manifest does not list, and Godot then fails to load the extension. macOS arch accepts only universal, arm64 and x86_64. NDEBUG is defined for non-dev builds (both template targets) and exceptions are disabled by default, as CLAUDE.md says. Objects are per target so debug and release do not collide. SConstruct comments at lines 27 and 30 are stale. Local binaries exist for linux and windows debug/release only.
- **Evidence:** godotcpp.py suffix and arch code, ls of C.H.E.S.S/bin, manifest; not rebuilt.
- **Impact:** Explains an extension that 'fails to load' after a flag change; informational.
- **Reachable from:** Any scons build.
- **Proposed:** Mention in the build docs; optionally add manifest entries for arm64.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-079"></a>
### KI-079 — No PR-time CI, tests, issue/PR templates, CONTRIBUTING or dependency automation; orphan and template files are tracked

**Severity:** info · **Kind:** missing-feature · **Area:** Repo hygiene · **Status:** Open

- **Where:** `.github/workflows/deploy.yml:3-6`, `.github/workflows/discord-commits.yml:3-11`, `C.H.E.S.S/bin/gdexample.gdextension`, `C.H.E.S.S/.gitattributes`, `C.H.E.S.S/.editorconfig`
- **Problem:** The only workflows are the release pipeline (CHANGELOGS push) and the Discord notifier; nothing compiles the C++ or runs a perft check on pull requests, and there is no test directory, linter config, issue or PR template, CODEOWNERS, SECURITY file, dependabot.yml or CONTRIBUTING.md (README has a short section). lfs: true in the checkout has no LFS filters (both .gitattributes are just `* text=auto eol=lf`). Tracked but unreferenced: window_dpi.gd and player_vs_player.gd (with uids); the manifest keeps the template name gdexample.gdextension. The nested .gitattributes and .editorconfig duplicate the root ones, and .editorconfig has no indent rules.
- **Evidence:** ls .github; git ls-files filters; uid greps; diff of the duplicated config files.
- **Impact:** Regressions are not caught before merge; the release pipeline is the only automation.
- **Reachable from:** N/A (repo).
- **Proposed:** Add a PR workflow (scons build plus perft script) and basic templates; clean up orphans.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-080"></a>
### KI-080 — CLAUDE.md 'No Board call is read-only' is overbroad: only legal-move queries mutate; the real hazard is data races from a worker thread

**Severity:** info · **Kind:** stale-doc · **Area:** Documentation accuracy / thread safety · **Status:** Open at `cdb5f3b`; corrected only in the uncommitted working-tree CLAUDE.md (2026-11-27)

- **Where:** `C.H.E.S.S/modules/board.cpp:877-913`, `C.H.E.S.S/modules/board.cpp:494-520`, `C.H.E.S.S/modules/board.cpp:1485-1505`, `C.H.E.S.S/modules/board.cpp:1497-1499`
- **Problem:** would_be_in_check_after_move temporarily writes squares[] and the king cache, has_legal_moves is const but const_casts and runs make/unmake, and get_legal_moves_for_piece, get_all_possible_moves, is_stalemate (when not in check) and is_checkmate (when in check) reach those. But get_turn, get_piece_on_square, get_fen, get_moves, is_check/is_king_in_check and the coordinate and algebraic helpers are genuine const reads, and is_checkmate/is_stalemate return before mutating in the other case. The operational rule (do not call any Board method on the main thread while ai_thinking/is_analyzing) is still correct, because even pure getters read squares[] that the worker mutates, with no locking. At `cdb5f3b` the overbroad bullet is CLAUDE.md:55 ('No Board call is read-only'); the corrected wording exists only in the uncommitted working-tree CLAUDE.md read during the audit, and the correction is not committed yet.
- **Evidence:** board.cpp:1497-1499 is_check is a const read; board.cpp:1485-1489 is_checkmate returns false before get_all_possible_moves when not in check.
- **Impact:** Documentation precision only.
- **Reachable from:** N/A (documentation).
- **Proposed:** Reword the CLAUDE.md bullet: list the mutating entry points and state that all calls are unsafe concurrently with a worker.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-081"></a>
### KI-081 — Doc and comment drift around Agent: evaluate_material 'color arg', TT size, sort comment, tt_age semantics

**Severity:** info · **Kind:** stale-doc · **Area:** Documentation / agent.h / agent.cpp · **Status:** Open

- **Where:** `CLAUDE.md:63`, `C.H.E.S.S/modules/agent.h:56-67`, `C.H.E.S.S/modules/agent.h:162-167`, `C.H.E.S.S/modules/agent.cpp:306-332`, `C.H.E.S.S/modules/agent.cpp:179-190`, `C.H.E.S.S/modules/agent.cpp:505-520`
- **Problem:** (1) CLAUDE.md:63 at `cdb5f3b` says evaluate_material() 'ignores its color arg'; it takes no arguments (bound without params); it is Agent::evaluate(color) whose material branch ignores color. Item 1 is corrected in the uncommitted working-tree CLAUDE.md but not in the committed copy; items 2-4 are source comments and remain open (agent.h:56, agent.h:162-164, agent.cpp:307). (2) agent.h:56 says the TT is '~24MB'; sizeof(TTEntry) is 16 so it is 16 MiB. (3) agent.h:162-164 says evaluate() returns a score from the given colour's perspective, but the material fallback is white-centric. (4) agent.cpp:307 describes a 'counting sort' while the code is an insertion sort (< 10 moves) or std::sort. (5) The docs should add that tt_age is used only by tt_store's replacement test (tt_probe ignores it) and that the int16 wrap inverts the sign of mate scores.
- **Evidence:** Direct reads of the cited lines; int16 figures via ctypes.
- **Impact:** Misleads readers and future edits; no runtime effect.
- **Reachable from:** N/A (documentation).
- **Proposed:** Correct the comments and the CLAUDE.md sentences.
- **Verification:** Consolidated from 2 reports; 2 of 2 reviewer votes upheld info.

<a id="ki-082"></a>
### KI-082 — An uncommitted CLAUDE.md revision said the 16px-tile board is 144px wide; it is 128px (8 x 16)

**Severity:** info · **Kind:** stale-doc · **Area:** Documentation accuracy · **Status:** Fixed in the uncommitted working tree only (corrected 2026-11-27); the wrong text was never committed

- **Where:** the uncommitted working-tree CLAUDE.md read during the audit (not present at `cdb5f3b`, where CLAUDE.md:79 is the WindowDpi bullet), `C.H.E.S.S/scenes/player_vs_player/board_0.gd:4-5`, `C.H.E.S.S/scenes/player_vs_player/board_0.gd:404-408`, `C.H.E.S.S/scenes/player_vs_player/player_vs_player.tscn:12`, `C.H.E.S.S/scenes/player_vs_player/player_vs_player.tscn:71-74`
- **Problem:** The uncommitted working-tree CLAUDE.md read during the audit said every live scene draws with TILE_SIZE = 16 and BOARD_OFFSET = (8, 8), 'so the board is 144px'. The committed `cdb5f3b` copy has no such sentence, and `git log -S'144px' -- CLAUDE.md` finds no commit that ever contained it. The constants are right but 8 tiles x 16 = 128px; BOARD_OFFSET is half a tile used to centre Sprite2Ds, not a margin (pixel_to_grid divides by 16 with no offset). PvP's board0 TextureRect spans offset -64..64 horizontally and -63..65 vertically and uses atlas region Rect2(176,72,128,128); the opaque art measures 128x128, at viewport x 176..304, y 72..200 in the 480x270 viewport.
- **Evidence:** Decoded board0.png bounds (176..303 x 72..199); scene offsets and atlas region.
- **Impact:** Anyone computing board geometry from the doc is off by 16 px.
- **Reachable from:** N/A (documentation).
- **Proposed:** State the board as 128px and BOARD_OFFSET as the half-tile centring offset.
- **Verification:** Consolidated from 2 reports; 2 of 2 reviewer votes upheld info.

<a id="ki-083"></a>
### KI-083 — CLAUDE.md cites commit 7e857b4, which is not in HEAD's history

**Severity:** info · **Kind:** stale-doc · **Area:** Documentation accuracy · **Status:** Open at `cdb5f3b`; corrected only in the uncommitted working-tree CLAUDE.md (2026-11-27)

- **Where:** `CLAUDE.md:56`
- **Problem:** The piece-list rule says 'see commit 7e857b4'. That commit exists locally but is not an ancestor of HEAD or main (history was squashed to ac23f27); it is reachable only from backup/main-pre-squash, backup/we're-back-pre-squash and dev/macos-setup (and origin/dev/macos-setup, so some clones still resolve it). The fix itself is present: every make/unmake path calls add_piece_to_list and remove_piece_from_list. The `cdb5f3b` copy of CLAUDE.md still cites the hash; the correction exists only in the uncommitted working-tree CLAUDE.md and is not committed yet.
- **Evidence:** git merge-base --is-ancestor 7e857b4 HEAD is false; git branch -a --contains lists the branches above.
- **Impact:** A reader running git show works only in clones that kept those branches.
- **Reachable from:** N/A (documentation).
- **Proposed:** Describe the invariant (every persistent squares[] write must update the piece lists) instead of citing the hash.
- **Verification:** 1 of 1 reviewer vote upheld info.

<a id="ki-084"></a>
### KI-084 — TRAINING_GUIDE .nn format description omits count fields and per-layer structure

**Severity:** info · **Kind:** stale-doc · **Area:** TRAINING_GUIDE.md file format · **Status:** Open

- **Where:** `TRAINING_GUIDE.md:254-263`, `C.H.E.S.S/modules/neural_network.cpp:502-555`
- **Problem:** The guide lists magic, version, 'Layer Sizes: [num_layers] x 4 bytes', 'Activation Functions: [num_hidden] x 4 bytes' and 'Weights & Biases: Float arrays'. The real layout is: 4-byte magic NNWB, u32 version (1), u32 num_layers, num_layers x i32 sizes, u32 num_hidden, num_hidden x i32 activation ids (0 linear, 1 relu, 2 sigmoid, 3 tanh), then for each weight layer u32 num_weights, floats (row-major [neuron][input]), u32 num_biases, floats. Little-endian via Godot FileAccess, no checksum or trailing data; the output layer's sigmoid is implicit and not stored. A file built from the guide would fail the load's count checks.
- **Evidence:** save_network 516-555 and load_network 584-658 read side by side.
- **Impact:** Anyone writing an external converter from the guide would produce unreadable files.
- **Reachable from:** N/A (documentation).
- **Proposed:** Replace the section with the exact layout above.
- **Verification:** 1 of 1 reviewer vote upheld info.

