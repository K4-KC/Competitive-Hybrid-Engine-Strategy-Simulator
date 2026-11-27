# Release and CI

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of `deploy.yml`, `discord-commits.yml`, `export_presets.cfg`, `CHANGELOGS.md`, `.gitignore` and saved copies of the upstream export action; local emulation of the changelog-parse, Discord-payload and expression-interpolation steps (bash `-eo pipefail`, `curl` stubbed); headless Godot 4.7.2 import and export probes on scratch copies of the project; git history and branch-tree inspection; GitHub release and run listings captured on 2026-11-27. No workflow was run on GitHub and no export was run on Godot 4.5. **Audience:** contributors and maintainers.

## Summary

- Two workflows exist. `deploy.yml` (workflow name `Build and Release`) is the release pipeline. `discord-commits.yml` (`Notify Discord on key GitHub events`) announces repository activity. Nothing builds the C++ extension or runs a check on pull requests ([KI-079](../known-issues.md#ki-079)).
- A release starts when a push to **any branch** changes `C.H.E.S.S/CHANGELOGS.md`. There is no manual trigger, branch filter, approval gate or concurrency group ([KI-010](../known-issues.md#ki-010)). The version, prerelease flag and release notes all come from that file.
- On `main` and `fix/we're-back`, which track no native library, the pipeline cannot publish anything. The checkout contains no library, so the Godot export fails at the first preset in every job and the publish steps are skipped ([KI-009](../known-issues.md#ki-009)). This was reproduced on Godot 4.7.2 and traced statically for 4.5; it has not been run on 4.5 in CI. `origin/dev/macos-setup` tracks all six libraries and carries its own `deploy.yml`, so a changelog push there could reach the publish steps ([Branches that track the libraries](#branches-that-track-the-libraries)).
- Behind that failure sit three more defects that would surface once libraries are staged: the macOS artifact lands outside `exports/` ([KI-011](../known-issues.md#ki-011)), Windows and Linux artifacts are double-zipped ([KI-012](../known-issues.md#ki-012)), and every job exports all three presets ([KI-045](../known-issues.md#ki-045)).
- The only release in the 2026-11-27 listing, `v0.1.0-pre-alpha` (December 2025), predates the current preset layout and the removal of tracked binaries.
- No manual release route is documented in the repository. A proposed one is in [Proposed: manual release until CI is fixed](#proposed-manual-release-until-ci-is-fixed).
- Because the trigger is live and the file is a single point of control, read [Safe procedure for editing CHANGELOGS.md](#safe-procedure-for-editing-changelogsmd) before touching it.

## Files and secrets

| Path | Role |
|---|---|
| `.github/workflows/deploy.yml` | Release pipeline. The only other file under `.github/` is `discord-commits.yml`: no Dependabot config, templates or CODEOWNERS ([KI-079](../known-issues.md#ki-079)). |
| `.github/workflows/discord-commits.yml` | Discord notifier for pushes, branch creation and deletion, and pull requests opened or closed. |
| `C.H.E.S.S/CHANGELOGS.md` | Release trigger and sole source of tag, version, prerelease flag and notes. |
| `C.H.E.S.S/export_presets.cfg` | Three presets named `windows`, `linux`, `macos`. |
| `C.H.E.S.S/bin/gdexample.gdextension` | Manifest naming six libraries (debug and release for three platforms). A release export reads only the matching `template_release` library; see [Native libraries at export time](#native-libraries-at-export-time) and [build-system.md](build-system.md) for how they are built and named. |
| `.gitignore` | Ignores the libraries (`C.H.E.S.S/bin/*` except the manifest), `*.zip`, `*.pck`, `*.exe`, `C.H.E.S.S/exports/` and `C.H.E.S.S/.godot/`. Nothing a local build produces reaches a CI checkout. |
| `README.md` | Line 5 carries a hand-maintained second copy of the version ("Current Stable Version"). Nothing reads it: no workflow or build script references `README.md`. The register records other stale README claims ([KI-059](../known-issues.md#ki-059)), not this duplication. |

Secrets, by name only:

| Secret | Used by | Purpose | Known state |
|---|---|---|---|
| `BUTLER_API_KEY` | `deploy.yml`, step `Publish to Itch.io` (passed to the third-party action as `BUTLER_CREDENTIALS`) | itch.io upload credential | Unknown whether it is configured or valid. |
| `DISCORD_WEBHOOK` | `deploy.yml` (release announcement) and every job in `discord-commits.yml` | Discord channel webhook | Inferred set: the `create` and `delete` Discord runs observed on 2026-05-10 and 2026-11-10 concluded success, and a bare `curl` with an empty URL exits 2. A wrong URL would also pass, because `curl` exits 0 on HTTP errors without `-f`. |
| `GITHUB_TOKEN` (automatic) | `deploy.yml` (`permissions: contents: write` at workflow level) and `actions/github-script` in `discord-commits.yml` | Release creation; reading a commit's file list | `discord-commits.yml` has no `permissions:` block, so the repository default applies. Unknown what that default is. |

Repository settings (Actions retention, default token permissions, branch protection, which secrets exist) cannot be read from the repo and are Unknown here.

Third-party actions and external downloads used by the two workflows:

| Dependency | Pinned to | Receives |
|---|---|---|
| `actions/checkout` | `v4` | Token (persisted in `.git/config`; see [KI-046](../known-issues.md#ki-046)) |
| `firebelley/godot-export` | `v5.2.1` | Nothing secret |
| `yeslayla/butler-publish-itchio-action` | `@master` (moving branch; Docker-based per [KI-046](../known-issues.md#ki-046), the action source was not re-read for this document) | `BUTLER_API_KEY` |
| `softprops/action-gh-release` | `v2` | Job token (see the release step below) |
| `actions/github-script` | `v7` | Job token |
| `Sniddl/discord-commits` | `v1.6` | `DISCORD_WEBHOOK` |
| Godot `4.5-stable` Linux binary and export templates | Downloaded from the Godot GitHub releases by URL; the `wget` step does no checksum check | Nothing |

## Release trigger and blast radius

```yaml
on:
  push:
    paths:
      - 'C.H.E.S.S/CHANGELOGS.md'
```

The path is an exact file path. Edits to `README.md`, `docs/`, `deploy.yml` or `export_presets.cfg` do not start the release workflow, which also means the pipeline cannot be tested without touching the changelog.

| Event | Starts `deploy.yml`? |
|---|---|
| Push to any branch whose changes include `C.H.E.S.S/CHANGELOGS.md` | Yes, by the `on:` block (GitHub's path-filter matching is documented behaviour, not probed). No `branches` filter. |
| Merge of a pull request whose diff includes the file | Yes (Inferred: the merge is a push to the target branch). |
| Push that changes other files only | No. Observed: the pushes of 2026-11-26 to `main` and `fix/we're-back` started only the Discord workflow. |
| Pull request opened or updated | No. There is no `pull_request` trigger, so a changelog edit is not exercised before merge. |
| Manual run | Not possible. There is no `workflow_dispatch`. |
| Push of a tag | Unknown. The `on.push` block sets `paths` and neither `branches` nor `tags`. Whether path filters apply to tag pushes was not verified; treat a tag push as a possible trigger until confirmed. |
| First push of a new branch whose history contains an unpushed changelog commit | Unknown how GitHub computes the diff. Treat as a trigger. |
| Force-push that rewrites history but leaves the file's content unchanged | Observed no `Build and Release` run around 2026-11-10, when `main` was rewritten to the squashed `ac23f27`. Inferred: that was a force-push (`backup/main-pre-squash` is not an ancestor of `origin/main`; the push itself was not observed). `CHANGELOGS.md` is byte-identical between `backup/main-pre-squash` and `origin/main`. Consistent with a net-diff filter, but one data point; do not rely on it. |

What a run does when it gets through (blast radius, per [KI-010](../known-issues.md#ki-010)):

- It publishes to itch.io, creates or updates a GitHub release and posts to Discord, all public, from whichever branch was pushed. GitHub runs the workflow definition found in the pushed commit (documented GitHub behaviour, not probed here), so a branch carries its own copy: `origin/dev/macos-setup` has a `deploy.yml` that differs from main's (game title, thumbnail URL) and tracks all six prebuilt libraries, so the missing-library half of [KI-009](../known-issues.md#ki-009) does not apply to that branch (see [Branches that track the libraries](#branches-that-track-the-libraries)).
- `softprops/action-gh-release` receives no `target_commitish`. A **new** tag therefore lands on the default branch tip, not on the pushed commit. An **existing** tag is not moved: the release notes and assets are overwritten with the pushed branch's build. `v0.1.0-pre-alpha` exists already, so editing the notes without changing the header republishes onto that release.
- The three matrix legs run the release step in parallel against the same tag.
- Any edit, including a typo fix, re-runs everything and re-posts to Discord. The git history holds 23 commits titled `version test`, `version test N` or `version testing N` from 2025-12-25 and 2025-12-26 (`git log --all`); 13 of them touch the changelog and 10 do not. Inferred: the trigger was being exercised repeatedly during development (the register says the commits exercise the trigger, [KI-010](../known-issues.md#ki-010)). Their run outcomes are Unknown: they are not in the run listing described below.
- The workflow token has `contents: write` for the whole job.

### Version and prerelease parsing

The `Parse Changelog` step runs under `bash -eo pipefail` and writes four outputs: `TAG`, `VERSION`, `PRERELEASE`, `BODY`.

| Output | Rule | Consumed by |
|---|---|---|
| `TAG` | First line starting with `## ` (two hashes and a space): every `## ` substring on that line is deleted, then `xargs` trims and re-joins the words. | GitHub release `tag_name`, release name suffix, Discord title and release URL |
| `VERSION` | `TAG` with one leading lowercase `v` removed. | itch.io `VERSION` input |
| `PRERELEASE` | `true` if `TAG` contains a `-` anywhere, otherwise `false`. | GitHub release `prerelease` flag |
| `BODY` | Lines after that first `## ` line up to, not including, the next `## ` line. Trailing newlines are trimmed; a leading blank line is kept. | GitHub release body, Discord "Release Notes" field |

Consequences. Each bullet is tagged **(probe)** when the step's script was run against test files under `bash -eo pipefail` with GNU `xargs`, `sed`, `awk` and `echo`, and **(read)** when it comes from reading the workflow only. The `ubuntu-latest` runner image itself was not probed.

- **(probe)** `grep -m 1 "^## "` finds the first match anywhere in the file, so text before it (a `# Changelog` title, an intro paragraph) is ignored. `#` and `###` headings, an indented `##` and `##v1` (no space) do not match. With no match the step fails.
- **(probe)** `xargs` interprets quotes and backslashes: matched quotes are dropped, a trailing backslash is dropped, and an unmatched quote makes the step fail. A backslash that follows a space (`## v1 \`) leaves a trailing space in `TAG` and `VERSION`.
- **(probe)** `xargs` with no command runs `echo` on the header words, so leading words that look like `echo` options are consumed by `echo`: `## -n` gives an empty `TAG`, `## -e v1` gives `v1`, and `## --help` makes `TAG` the multi-line `echo` usage text with `PRERELEASE=true`. Only leading words are affected; `## v0.2.0 -n` is kept whole.
- **(probe)** The prerelease test is a bare substring test. A date with hyphens in the header marks the release as a prerelease.
- **(probe)** Nothing validates the result as a version or as a legal tag name. `git check-ref-format` rejects `refs/tags/v 0.2.0` and `refs/tags/[0.2.0] - 2026-12-01` (a space or `[` is not allowed in a ref); GitHub's behaviour for such a header was not tested. The itch.io publish step runs before the GitHub release step, so such a header would reach itch.io first (Inferred from step order).
- **(probe)** Only `##` ends the body. A `## ` line inside a fenced code block ends it too and leaves the fence unclosed; `###` subheadings stay in the body.
- **(probe, then register)** A body line consisting exactly of `EOF` leaves the `BODY<<EOF` output block malformed (reproduced); the runner's rejection of it, which fails the step, is as recorded in [KI-047](../known-issues.md#ki-047) and was not run here.
- **(read)** All values reach later steps through `env:` or `with:`, never through `${{ }}` inside a `run:` script, so changelog text is not an injection vector in `deploy.yml`. The only `${{ }}` expressions inside `run:` scripts there expand constants: four `env.GODOT_VERSION` in `Setup and Import Godot`, and two `matrix.platform` and one `env.GAME_TITLE` in `Rename Exported File`.

Probe results (TAG / VERSION / PRERELEASE):

| Header line | TAG | VERSION | PRERELEASE | Note |
|---|---|---|---|---|
| `## v0.2.0` | `v0.2.0` | `0.2.0` | `false` | Normal stable release. |
| `## 0.2.0` | `0.2.0` | `0.2.0` | `false` | Tag without `v`. |
| `## v0.2.0-rc.1` | `v0.2.0-rc.1` | `0.2.0-rc.1` | `true` | Normal prerelease. |
| `## v0.2.0+build.5` | `v0.2.0+build.5` | `0.2.0+build.5` | `false` | `+` does not mark a prerelease. |
| `## V0.2.0` | `V0.2.0` | `V0.2.0` | `false` | Capital `V` is not stripped. |
| `## v 0.2.0` | `v 0.2.0` | ` 0.2.0` | `false` | Leading space in VERSION; tag not a valid ref. |
| `## [0.2.0] - 2026-12-01` | `[0.2.0] - 2026-12-01` | same | `true` | Keep-a-Changelog style: flagged prerelease by the date's hyphen; not a valid ref. |
| `## v0.2.0 (2026-12-01)` | `v0.2.0 (2026-12-01)` | `0.2.0 (2026-12-01)` | `true` | Same hazard. |
| `## Unreleased` | `Unreleased` | `Unreleased` | `false` | `git check-ref-format` accepts `refs/tags/Unreleased`. The parse step yields `PRERELEASE=false`, so Inferred: the release steps would publish a **non-prerelease** public release tagged `Unreleased`; not run against GitHub or the actions. |
| `## v0.2.0 "quoted" tag` | `v0.2.0 quoted tag` | `0.2.0 quoted tag` | `false` | Quotes silently dropped. |
| `## v0.2.0 it's` | step fails | | | `xargs: unmatched single quote`. |
| `## "v0.2.0` | step fails | | | `xargs: unmatched double quote`. |
| `## -n` | empty | empty | `false` | `xargs` passes `-n` to `echo`, which treats it as an option. Parse step passes. |
| `## -e v1` | `v1` | `1` | `false` | `echo` consumes `-e`. |
| `## --help` | multi-line `echo` usage text | same | `true` | Usage text contains `-`; the value spans many lines of the output file. |
| `## v1 \` | `v1 ` (trailing space) | `1 ` | `false` | Backslash dropped, space kept. |
| `## ` (nothing after) | empty | empty | `false` | Parse step passes. What butler and the release step do with an empty tag was not verified: Unknown. |
| `##v0.2.0` as the only `##` line, or no `## ` line | step fails | | | `grep` exits 1. |
| Header line ending in CR (raw CRLF file) | ends with a CR byte | same | | `.gitattributes` (`* text=auto eol=lf`) normalises text files, so this should not arise from a normal commit. |

The current file parses to `TAG=v0.1.0-pre-alpha`, `VERSION=0.1.0-pre-alpha`, `PRERELEASE=true`, and a 455-character body.

No consumer writes the version into the game: `project.godot` has no `config/version`, the export presets leave version fields empty ([KI-052](../known-issues.md#ki-052)), and the `README.md` line is edited by hand. The changelog header, the `README.md` line and the exported app metadata (placeholder `1.0.0`) are three unlinked version strings.

## `deploy.yml` step by step

Job `build-and-deploy` runs on `ubuntu-latest` with matrix `platform: [windows, linux, macos]` and `fail-fast: false`, so the three legs run independently and a failure in one does not cancel the others. All three run on Linux, including macOS. The workflow-level `env` sets `GODOT_VERSION: "4.5"`, `ITCH_USER: "K4-KC"`, `ITCH_GAME: "chess"` and `GAME_TITLE: "Competitive Hybrid Engine Strategy Simulator"`.

| Step | What it really does | Notes |
|---|---|---|
| `Checkout` | `actions/checkout@v4` with `lfs: true`. | No LFS filters exist, so `lfs` does nothing ([KI-079](../known-issues.md#ki-079)). No `persist-credentials: false` ([KI-046](../known-issues.md#ki-046)). |
| `Parse Changelog` | Writes `TAG`, `VERSION`, `PRERELEASE`, `BODY` as described above. | Fails loudly on missing or malformed headers. |
| `Setup and Import Godot (Ignore Crash)` | Downloads `Godot_v4.5-stable_linux.x86_64.zip` with `wget -q`, unzips it, renames and `chmod`s the binary, then runs `timeout 1m ./godot --headless --path ./C.H.E.S.S --editor --quit \|\| true`. The step runs under `bash -eo pipefail`, so a failed `wget`, `unzip`, `mv` or `chmod` fails it; after the Godot run it fails if `C.H.E.S.S/.godot` does not exist. | Only the Godot run is shielded: editor failures in this step are swallowed by `\|\| true`; the import that `godot-export` runs itself (see the `Godot Export` row) is not. Reproduced on 4.7.2 on 2026-11-27 with a fresh copy of the project (no `.godot/`): with the four prebuilt Linux and Windows libraries present, three of three first runs finished loading the editor and then aborted (exit 134, `Aborted (core dumped)`), leaving `.godot/` in place, and a second run on the warm copy exited 0; with the libraries removed, which is the state of a CI checkout on `main`, three of three first runs exited 0. Not observed on 4.5. 4.5 opening a project saved by 4.7 logs preset errors ([KI-050](../known-issues.md#ki-050)). |
| `Prepare Export Directory` | `rm -rf C.H.E.S.S/exports && mkdir -p C.H.E.S.S/exports`. | |
| `Godot Export` | `firebelley/godot-export@v5.2.1` with `archive_output: true`, `use_preset_export_path: true`, `cache: false`. It downloads its own Godot 4.5 and export templates, then runs its own headless import (`godot <project>/project.godot --headless -e --quit`, called through `@actions/exec` without `ignoreReturnCode`, so a non-zero exit there throws and fails the action; the `\|\| true` protection exists only in the earlier Setup step), then loops over **every** preset in `export_presets.cfg`: `godot <project>/project.godot --headless --export-release <preset> <temp path>`, aborting the whole action on the first non-zero exit with `1 or more exports failed`. For each preset it runs `7z a <preset>.zip` over the output and copies the archive to `<project>/<dirname(export_path)>`. | `export_preset` and `additional_args` are not inputs of this version and are ignored with a warning ([KI-045](../known-issues.md#ki-045)). Archives are named after the preset, which is why preset names are load-bearing. Inferred: because `Setup and Import Godot` has already created `.godot/`, this second import is the warm case (exit 0 in the second 4.7.2 run above); not observed on 4.5. Release exports pack only the release library ([Native libraries at export time](#native-libraries-at-export-time)). |
| `Rename Exported File` | Requires `C.H.E.S.S/exports/<platform>.zip`, renames it to `(win) Competitive Hybrid Engine Strategy Simulator.zip`, `(linux) Competitive Hybrid Engine Strategy Simulator.zip` or `(mac) Competitive Hybrid Engine Strategy Simulator.zip` (the parentheses are part of the file name) and stores the path in `GAME_PACKAGE_PATH`. | Fails the leg if the file is missing; for macOS the archive is elsewhere ([KI-011](../known-issues.md#ki-011)). The "cleanup other platform files" comment has no code. |
| `Publish to Itch.io` | `yeslayla/butler-publish-itchio-action@master` with `BUTLER_CREDENTIALS`, `CHANNEL` (the platform), `ITCH_GAME`, `ITCH_USER`, `PACKAGE` (the renamed zip) and `VERSION` (the parsed version without `v`). | Runs before the GitHub release. The action's internals, and butler's handling of a zip file (the single-zip unwrapping cited in [KI-012](../known-issues.md#ki-012)), are taken from the register ([KI-046](../known-issues.md#ki-046)); no copy of their source was available to re-check them here, and only the `env` inputs listed here are verified from `deploy.yml`. The target page is `https://K4-KC.itch.io/chess`. The archive is a zip inside a zip ([KI-012](../known-issues.md#ki-012)). |
| `GitHub Release` | `softprops/action-gh-release@v2`: `tag_name` = `TAG`, `name` = title plus `TAG`, `body` = `BODY`, `prerelease` = `PRERELEASE`, `files` = the renamed zip. | No `token` input, so the action's default applies (Inferred: the job token). No `target_commitish`, so a new tag lands on the default branch tip ([KI-010](../known-issues.md#ki-010)). Whether the parentheses in the file name are accepted by the action's file matching is Unknown: no run in the 2026-11-27 listing has reached this step, and the outcome of the December 2025 runs is Unknown ([Observed on 2026-11-27](#observed-on-2026-11-27-github-listings-saved-during-the-audit)). |
| `Notify Discord of Release` | Windows leg only. Builds a JSON embed in bash with `sed`, then `curl -d` to `DISCORD_WEBHOOK`. Title is `TAG`, release notes are `BODY`, links point at the itch.io page and the release tag. | Skipped if any earlier step failed. Newlines and double quotes are escaped; backslashes and tabs are not, so those produce invalid JSON (reproduced). A body of 1760 characters produced a field value longer than 1024 characters, the per-field limit that [KI-047](../known-issues.md#ki-047) cites from Discord's API documentation (not tested against Discord). `curl` has no `-f`, so a rejected post leaves the step green. The thumbnail URL uses the old repository name `K4-KC/chess-ai`. All in [KI-047](../known-issues.md#ki-047). |

Data flow of one push:

```text
push touching C.H.E.S.S/CHANGELOGS.md (any branch)
 |
 +-- 3 independent jobs: windows | linux | macos
      |
      +-- parse first "## " header -> TAG / VERSION / PRERELEASE / BODY
      +-- download Godot 4.5, headless import (crash ignored, .godot/ must exist)
      +-- godot-export: for EVERY preset (windows, linux, macos):
      |       godot --export-release <preset>  -> zip written by Godot
      |       7z a <preset>.zip over that output -> copy to <project>/<dirname(export_path)>
      +-- rename exports/<platform>.zip -> "(win) <title>.zip", "(linux) <title>.zip" or "(mac) <title>.zip"
      +-- itch.io action, inputs: CHANNEL=<platform>, ITCH_USER, ITCH_GAME, PACKAGE=<renamed zip>, VERSION
      +-- gh release <TAG> + attach zip           (3 legs race on one tag)
      +-- windows leg only: Discord embed with BODY
```

## `discord-commits.yml`

Triggers: `push` on any branch, `create` and `delete`, and `pull_request` with types `opened` and `closed`. The file also sets `branches: ["**"]` under `create` and `delete`; those runs fired on 2026-05-10 and 2026-11-10 (runs 152, 154 and 158 in the listing), so the keys did not block them. What GitHub does with a `branches` filter on those two events is not verified here. Tag creation does not post (the jobs check `ref_type == 'branch'`), and a tag push falls outside the `branches` filter (GitHub's documented behaviour, not probed). A push that creates a branch fires both `push` and `create`: observed on 2026-11-10, two runs one second apart.

| Job | Event | Posts | How |
|---|---|---|---|
| `commit_notify` | push with a head commit | Branch name, author name and GitHub avatar link, commit title and description, commit URL, file list | `actions/github-script@v7` fetches the head commit's files, then `Sniddl/discord-commits@v1.6` posts an embed per pushed commit using that one file list ([KI-049](../known-issues.md#ki-049)). |
| `branch_create_notify` | create (branch) | Branch name | `curl` in a `run:` script |
| `branch_delete_notify` | delete (branch) | Branch name | `curl` in a `run:` script |
| `pr_open_notify` | PR opened | Number, title, author login | `curl` in a `run:` script |
| `pr_closed_notify` | PR closed | "closed without merge" with number, or "merged" with number and merger login | Two steps guarded by `github.event.pull_request.merged` |

All posts go to the channel behind `DISCORD_WEBHOOK`. Assume that branch names, PR titles, commit messages, author names and changed file paths are visible there.

### Expression-injection hazard ([KI-048](../known-issues.md#ki-048))

`${{ github.event.ref }}` (branch create and delete jobs) and `${{ github.event.pull_request.title }}` (PR opened job) are expanded by GitHub before bash parses the script, inside a double-quoted `curl -d` string. Backticks, `$(...)`, `$VAR` and unbalanced double quotes in a branch name or PR title are therefore interpreted by bash on the runner. Reproduced locally with a harmless `echo`: a title of ``Fix `echo Board` crash`` posts as `Fix Board crash`, and `$(echo SUBST)` is replaced by its output. Git permits these characters in branch names. The PR number and the merger login interpolated by the closed jobs are integers and GitHub logins and are not injectable.

Practical effects: mangled or dropped Discord messages for ordinary titles; command execution on the runner for anyone who can push a branch or open a same-repository PR (not a privilege escalation, since such a user can already edit workflows). The expansion of the PR title is identical for a PR from a fork, so a `$(...)` or backtick in a fork PR title is also evaluated by bash before `curl` runs. Reproduced locally with the webhook argument empty: the substitution ran, then `curl` exited 2 (`no URL specified`). Fork PRs receive no secrets (documented GitHub behaviour, not probed), so the webhook argument expands to nothing and the job fails red; the commands that run have no access to the webhook secret. Proposed fix (the register's fix direction): pass values through `env:` and reference them quoted, or build the payload with `jq`. Proposed: until then, avoid shell metacharacters in branch names and PR titles.

## Export presets

The file was last written by Godot 4.7. It begins with a `[runnable_presets]` section (`"Windows Desktop"="windows"`, `Linux="linux"`, `macOS="macos"`), which 4.7 uses in place of the per-preset `runnable=` lines that 4.5 expects. 4.5 logs a missing-key error for each preset and treats all as not runnable; harmless for `--export-release` ([KI-050](../known-issues.md#ki-050)). Saving presets from a 4.5 editor would rewrite them as not runnable.

| | `windows` | `linux` | `macos` |
|---|---|---|---|
| `platform` | `Windows Desktop` | `Linux` | `macOS` |
| `export_path` | `exports/C.H.E.S.S. - Competitive Hybrid Engine Strategy Simulator (Win).zip` | `exports/... (Linux).zip` | `./C.H.E.S.S. - ... (macOS).zip` |
| Architecture | `x86_64` | `x86_64` | `universal` |
| PCK | `embed_pck=false`: separate file beside the exe | `embed_pck=false` | Inside the `.app` bundle |
| Signing | `codesign/enable=false`: unsigned exe | None configured | `codesign/codesign=0` and `notarization/notarization=0`: unsigned and not notarised |
| Identity fields | Company, product name, description, file and product version all empty | n/a | `application/bundle_identifier="com.keyChanChess.game"`, `application/version` and `short_version` empty |

All three share `export_filter="all_resources"` with empty include and exclude filters, which matters for non-resource files such as models ([KI-074](../known-issues.md#ki-074)). None enables SSH deploy (`ssh_remote_deploy/enabled=false`). Each also carries `Itch.io/*` options (`Upload to Itch.io=false`, and `Channel` set to the preset name). They belong to an editor addon that is not in the repo; CI never reads them and publishes through butler instead ([KI-077](../known-issues.md#ki-077)).

### Names and paths that must not change

- **Preset names `windows`, `linux`, `macos`.** Three things must stay equal: the preset name, the matrix value and the archive name that `Rename Exported File` expects. godot-export names the archive after the preset (`sanitize(preset.name).zip`), and the rename step requires `C.H.E.S.S/exports/<matrix.platform>.zip`. Renaming a preset alone therefore fails the rename step, and the later steps of that leg are skipped. The itch.io channel comes from the matrix (`CHANNEL: ${{ matrix.platform }}` in `Publish to Itch.io`), not from the preset name, so channels change only if the matrix values are renamed too. The `Itch.io/Channel` option in the presets is not read by CI ([KI-077](../known-issues.md#ki-077)).
- **Export path directory.** godot-export copies the archive to `<project>/<dirname(export_path)>`. Windows and Linux use `exports/`, which is gitignored and which `Prepare Export Directory` recreates. macOS uses `./` and therefore lands in `C.H.E.S.S/` itself ([KI-011](../known-issues.md#ki-011)). `.gitignore` carries a comment acknowledging the project-root output; `*.zip` ignores the file.
- **Zip suffix on `export_path`.** Godot itself writes a zip when the path ends in `.zip`; godot-export then zips again ([KI-012](../known-issues.md#ki-012)). Observed on 4.7.2 with libraries present: `--export-release linux` to a `.zip` path produced one zip containing the executable, the `.pck` and `libkCC_modules.linux.template_release.x86_64.so`, with nothing nested.

### Native libraries at export time

The manifest lists debug and release libraries for Windows, Linux and macOS, but a release export packs only the matching release library. Probed on Godot 4.7.2 against a scratch copy with the libraries deleted:

| Preset | Exit code | Result |
|---|---|---|
| `windows` | 1 | `GDExtension: Failed to copy shared object ...windows.template_release...dll`, then `Project export for preset "windows" failed`. No zip written. |
| `linux` | 1 | Same error for `...linux.template_release...so`. No zip written. |
| `macos` | 0 | Logs `Failed to open ...macos.template_release.universal.so` but still writes a zip. The `.app` inside has no library. |

In this worktree `C.H.E.S.S/bin/` holds only the four Linux and Windows libraries (untracked). All six libraries are tracked only on `origin/dev/macos-setup` and at the old release tag `v0.1.0-pre-alpha`. See [KI-009](../known-issues.md#ki-009) for the 4.5 source trace behind the same behaviour.

### Signing and metadata

- Windows: unsigned; version fields fall back to `1.0.0.0` ([KI-052](../known-issues.md#ki-052)).
- macOS: unsigned, not notarised. Gatekeeper blocks the app until the user overrides it. The `.so` extension library would not be signed even with signing on; enabling Developer ID signing needs a `.dylib` or `.framework` and `disable_library_validation=true` ([KI-051](../known-issues.md#ki-051)).
- Linux: nothing to sign. Locally built Linux libraries import glibc 2.38 and will not load on older distributions ([KI-053](../known-issues.md#ki-053)).
- Models: per Godot's documented export-filter behaviour (not run here), `export_filter="all_resources"` with empty `include_filter` would not pack `.nn` files, and `res://` is read-only in an export ([KI-074](../known-issues.md#ki-074), [neural-network.md](../architecture/neural-network.md)).

## What actually happens on a `CHANGELOGS.md` push today

### Predicted outcome per leg

This prediction is for a branch whose tree tracks no native library: `main` and `fix/we're-back` at the audited commit. For a branch that tracks them, see the next subsection.

| Step | Result | Basis |
|---|---|---|
| `Checkout`, `Parse Changelog` | Succeed. | Parse emulated against the current file. |
| `Setup and Import Godot` | Succeeds if the download works and `.godot/` appears. | Locally reproduced on 4.7.2 only. |
| `Godot Export` | **Fails at the `windows` preset in all three legs**, because the checkout has no native library. godot-export throws `1 or more exports failed`. | 4.7.2 probe above; static trace of 4.5 in [KI-009](../known-issues.md#ki-009). Not observed in CI. |
| `Rename`, `Publish to Itch.io`, `GitHub Release`, `Notify Discord` | Skipped. | Default `success()` condition on each step. |

Net effect on such a branch: three failed legs, nothing published, and no release announcement (no step reports a failed run). The push itself still starts `discord-commits.yml`, whose `commit_notify` job posts the commit and a changed-file list taken from the head commit only ([KI-049](../known-issues.md#ki-049)), so `C.H.E.S.S/CHANGELOGS.md` appears in that post only if the head commit of the push touches it; every push in the 2026-11-27 run listing produced a successful run of that workflow. The trigger is live; on these branches the release pipeline cannot currently publish.

### Branches that track the libraries

`origin/dev/macos-setup` (tip `d5d4c46`, commit date 2026-05-10 +0530) tracks all six libraries under `C.H.E.S.S/bin/` and carries its own copy of `deploy.yml`. That copy differs from `main`'s only in `GAME_TITLE` (prefixed `C.H.E.S.S. - `) and the Discord thumbnail URL. The missing-library failure of [KI-009](../known-issues.md#ki-009) therefore does not apply there. Its `macos` preset still exports to `./` ([KI-011](../known-issues.md#ki-011)).

| Leg | Predicted result on that branch | Basis |
|---|---|---|
| `macos` | Fails in `Rename Exported File`: the archive lands in `C.H.E.S.S/`, not `C.H.E.S.S/exports/`. | Static trace ([KI-011](../known-issues.md#ki-011)); not run. |
| `windows`, `linux` | Could pass export and rename and reach `Publish to Itch.io` and `GitHub Release`; the Windows leg could then post to Discord. The assets would be double-zipped. | Inferred from [KI-011](../known-issues.md#ki-011) and [KI-012](../known-issues.md#ki-012). |

Unknown: whether Godot 4.5 can export that branch's project (its `config/features` lists 4.6), whether `BUTLER_API_KEY` is valid, and whether the publish steps would succeed. Treat a changelog push on any branch that tracks the libraries, or that re-adds them, as a live publish path.

### Defects hidden behind the first failure

Fixing the library problem alone does not give a working release:

| Defect | Where it bites once libraries exist |
|---|---|
| [KI-011](../known-issues.md#ki-011) | macOS leg fails in `Rename Exported File`: the archive is at `C.H.E.S.S/macos.zip`. Windows and Linux legs continue. |
| [KI-012](../known-issues.md#ki-012) | Windows and Linux assets are a zip containing the Godot-made zip. |
| [KI-045](../known-issues.md#ki-045) | Each leg exports all three presets, so one failing preset fails every leg. |
| [KI-050](../known-issues.md#ki-050) | CI exports with 4.5, development uses 4.7; the combination has never run in CI. |
| [KI-053](../known-issues.md#ki-053) | A Linux build made on a recent distribution will not load on older ones. |
| [KI-051](../known-issues.md#ki-051), [KI-052](../known-issues.md#ki-052) | Unsigned macOS app, placeholder metadata. |
| [KI-047](../known-issues.md#ki-047) | The Discord post can be invalid or rejected without any failure. |
| [KI-046](../known-issues.md#ki-046) | Secret-bearing third-party actions are pinned to mutable refs. |

### Observed on 2026-11-27 (GitHub listings saved during the audit)

These are observations from one capture, not guarantees.

| Item | Observation |
|---|---|
| Releases | One: `v0.1.0-pre-alpha`, prerelease, `target_commitish` `main`, created 2025-12-25T19:45:00Z by `github-actions[bot]`, last updated 2026-05-10. |
| Release assets | Two, both uploaded under the user account `K4-KC`, not the workflow bot: `win.Competitive.Hybrid.Engine.Strategy.Simulator.zip` (2025-12-25) and `C.H.E.S.S.pre-alpha.-.MacOS.zip` (2026-05-10). No Linux asset. The Windows name is consistent with the current rename pattern after GitHub's name sanitising (Inferred); the macOS name matches no CI pattern. |
| Tag | `v0.1.0-pre-alpha` points at `e680255`. After the 2026-11-10 history squash that commit is no longer reachable from `main`; it is still reachable from `origin/dev/macos-setup`. |
| Workflow runs | 11 runs listed, all of `Notify Discord on key GitHub events` (8 push, 2 create, 1 delete), all `success`, from 2026-05-10T04:46:17Z to 2026-11-26T21:31:41Z. None is a `Build and Release` run. |
| Listing completeness | The oldest listed run is run number 152 of its workflow, so earlier runs, including any from December 2025, are not in the listing. Whether they expired or were deleted is Unknown. |

The register's claim that no `Build and Release` run exists therefore holds for the listed window only. What the December 2025 runs did is Unknown. The release's bot authorship suggests the workflow once got as far as creating a release (Inferred); the pre-squash tree tracked the libraries at that tag ([KI-009](../known-issues.md#ki-009)) and used a different macOS export path ([KI-011](../known-issues.md#ki-011)).

## Safe procedure for editing `CHANGELOGS.md`

Goal: never push a commit that touches `C.H.E.S.S/CHANGELOGS.md` unless you mean to cut a release.

1. **Do not edit the file outside a release.** Draft release notes in a pull request description or a scratch file. Corrections to wording that is already public go in the GitHub Release body in the web UI. `deploy.yml` listens only to `push` (verified in the file), so by its `on:` block a release edit is not a trigger; GitHub's behaviour for release edits was not probed.
2. **Check before committing.** An empty result means the file is not staged:

   ```bash
   git diff --cached --name-only | grep -Fx 'C.H.E.S.S/CHANGELOGS.md'
   ```

3. **Check before pushing.** List the commits that would be sent and that touch the file. Any output means the push may start a release:

   ```bash
   git log --oneline '@{upstream}..HEAD' -- C.H.E.S.S/CHANGELOGS.md   # branch already on origin
   git log --oneline origin/main..HEAD -- C.H.E.S.S/CHANGELOGS.md     # new branch
   ```

4. **Check pull requests before merging.** If the PR file list includes the changelog, the merge is a release push to the target branch. Merging a long-lived branch into `main` carries every changelog commit on it.
5. **Do not rely on cancelling an edit inside one push.** Reverting the change in a later commit of the same push may or may not cancel the trigger: see the net-diff row above. Keep the file out of the push instead.
6. **Do not rely on `[skip ci]`-style commit markers.** GitHub's documentation describes such markers (not checked here), but they were not tested for this workflow and would also silence the Discord notifier. If you need to test them, do it on a fork, which does not receive this repository's secrets (documented GitHub behaviour, not probed), never on this repository.
7. **Do not push tags casually.** The trigger table lists a tag push as a possible trigger (Unknown). Push a tag deliberately, one at a time (`git push origin <tag>`), and avoid `git push --tags` and `git push --follow-tags`.
8. **Web UI edits are pushes.** Inferred: a commit made by editing a file in the GitHub web UI is a push to that branch and starts the workflow like any other. No local check or hook covers it, so do not edit the changelog in the web UI outside a release.
9. **If an edit has to happen** (for example, correcting the PvC and Perft notes, [KI-043](../known-issues.md#ki-043)), Proposed routes, in order of preference:
   - Land the trigger restriction first ([change 1](#required-for-a-first-working-release)). A commit that touches `deploy.yml` and not the changelog starts no release run (trigger table above). Push it on its own, merge it into the branch that will carry the edit, and only then push the changelog edit. GitHub runs the workflow definition found in the pushed commit (documented behaviour, not probed), so the restricted definition would apply to the later push.
   - Accept the consequences. On `main` and `fix/we're-back` the run is predicted to fail at export before any publish step, and the Discord commit notifier posts regardless. On a branch that tracks the libraries it may publish ([Branches that track the libraries](#branches-that-track-the-libraries)). With the header unchanged it targets the existing `v0.1.0-pre-alpha` release, so do step 10 first.
   - Rehearse on a fork.
10. **Back up before any push that could republish `v0.1.0-pre-alpha`.** Proposed: download both release assets and copy the release page text first. Observed on 2026-11-27: the release has two assets, both uploaded under the user account `K4-KC`, not by the workflow, and no other release exists.
11. **If a release push happened by mistake:** cancel the run in the Actions tab at once. Steps before `Publish to Itch.io` have no external effect. After that point cancelling does not undo what already ran.
    - For a release and tag created by that run, a maintainer must delete the GitHub release and its tag and clean up itch.io and Discord by hand.
    - For the existing `v0.1.0-pre-alpha`, do not delete the release or its tag: it is the only public release in the 2026-11-27 listing. Proposed: restore the original assets and body from the step 10 backup instead. Inferred: a re-run could replace the existing Windows asset, because its name matches what the Windows leg would upload after GitHub's name sanitising and [KI-010](../known-issues.md#ki-010) records that assets of an existing tag are overwritten.
    - On `main` and `fix/we're-back` the run is predicted to fail at export, so cancelling mainly saves runner time. On a branch that tracks the libraries the Windows and Linux legs could reach the publish steps, so cancel at once and check the release and the itch.io channels.

Proposed: install a local `pre-push` hook that refuses such pushes. Hooks are not tracked by git, so each clone must install it. Tested in a scratch repository: it blocks a new branch and an existing branch that carry a changelog commit, and the override passes. It fails open, with a git error, when `origin/main` does not exist. It inspects only the commits a push adds, so it does not cover web UI commits, and by its range logic a tag that points at a commit already on `origin/main` yields an empty range and passes (tag case not tested).

```bash
#!/bin/sh
# .git/hooks/pre-push: refuse pushes that touch the changelog unless ALLOW_RELEASE_PUSH=1
zero=0000000000000000000000000000000000000000
f='C.H.E.S.S/CHANGELOGS.md'
while read -r local_ref local_sha remote_ref remote_sha; do
    [ "$local_sha" = "$zero" ] && continue
    if [ "$remote_sha" = "$zero" ]; then range="origin/main..$local_sha"
    else range="$remote_sha..$local_sha"; fi
    if [ -n "$(git log --format=%h "$range" -- "$f")" ] && [ -z "$ALLOW_RELEASE_PUSH" ]; then
        echo "pre-push: $local_ref touches $f; this starts the release workflow." >&2
        exit 1
    fi
done
exit 0
```

## Proposed: cutting a release deliberately

Proposed, and not to be followed until items 1 to 4 of [Required for a first working release](#required-for-a-first-working-release) are done. Until then a changelog push from `main` publishes nothing and only spends runner time, and one from a branch that tracks the libraries could publish broken assets ([Branches that track the libraries](#branches-that-track-the-libraries)).

1. Choose the version. Put a new `## vX.Y.Z` header (or `-pre-alpha`, `-rc.N` for a prerelease) at the **top** of the file, above older sections. Use a plain `v`-prefixed semantic version with no spaces, quotes, brackets or dates, and not `v0.1.0-pre-alpha`, which would republish onto the existing release. Keep the file to LF line endings.
2. Make the notes true. The current notes list PvC and Perft as available modes, but the menu cannot reach them and PvC is unplayable ([KI-043](../known-issues.md#ki-043), [KI-001](../known-issues.md#ki-001)).
3. Update the version line in `README.md` by hand, and the project version once one exists ([KI-052](../known-issues.md#ki-052)).
4. Rehearse locally in a scratch copy, never in the repo. Needs export templates matching your editor version:

   ```bash
   cp -a C.H.E.S.S /tmp/export-probe && mkdir -p /tmp/export-probe/out
   godot --headless --path /tmp/export-probe --editor --quit
   godot --headless --path /tmp/export-probe --export-release linux /tmp/export-probe/out/linux.zip
   unzip -l /tmp/export-probe/out/linux.zip   # expect the executable, the .pck and the release .so
   ```

   Build the libraries first ([build-system.md](build-system.md)). Repeat for each preset.
5. Land the changelog edit alone in its own commit, on the branch the workflow is meant to release from, then push once.
6. Watch the run; check the itch.io channels, the GitHub release (tag target, assets, prerelease flag) and the Discord post. Download one asset and run it.

## Proposed: manual release until CI is fixed

No manual release procedure is documented in the repository, and how the two existing assets of `v0.1.0-pre-alpha` were built and uploaded is Unknown. The following route avoids the broken pipeline and does not need `CHANGELOGS.md` to change in order to publish. It is Proposed, not tested end to end.

1. Build the three `template_release` libraries with the exact output names the manifest expects ([build-system.md](build-system.md)).
2. Export each preset from a scratch copy as in step 4 above, not from the repo.
3. Check every archive with `unzip -l`: the executable, the `.pck` and the release library are present and no zip is nested. For macOS, check the `.app` for the library, because a macOS export without it still exits 0 (probe table above).
4. Upload each build to the matching itch.io channel (`windows`, `linux`, `macos` of `K4-KC/chess`, the names the workflow uses) with `butler`. The command line is not documented here; see butler's own documentation.
5. Create the GitHub release in the web UI: new tag, notes, prerelease flag, the zips as assets. Unknown: whether creating the tag there starts `deploy.yml` (tag-push row above).
6. Record the release in `CHANGELOGS.md` afterwards, through the safe procedure. On a branch without tracked libraries the resulting run is predicted to fail at export.

## Proposed: what must change for a release to work end to end

Derived from the register; severities are the register's. Ordering: item 1 first, because it stops accidental publishes while the rest is fixed; item 4 after item 3; items 10 and 11 after item 2. [roadmap.md](../roadmap.md) owns phases, sequencing, exit criteria and the open decisions (which branch releases, tag or changelog as trigger, Godot version policy, macOS distribution, whether a model ships). The "Release check" column only says how to verify the pipeline change itself.

### Required for a first working release

Items 1 to 4 are the register's major release-pipeline defects. Item 5 is only minor: it wastes time and couples failures between legs but does not stop a release, so it is listed with the hardening items.

| # | Change | Fixes | Severity | Release check |
|---|---|---|---|---|
| 1 | Restrict the trigger (`branches: [main]` or a tag trigger), add `workflow_dispatch` with a dry-run input that skips publishing, set `target_commitish` to the pushed SHA, add a `concurrency` group. | [KI-010](../known-issues.md#ki-010) | major | A push to a feature branch touching the changelog starts no run; a manual dry run exports and publishes nothing. |
| 2 | Build the extension in CI per platform and stage the outputs in `C.H.E.S.S/bin/` before export: Linux in an older-glibc container, Windows with MinGW, macOS with osxcross or a macOS runner. Only the release libraries are needed for a release export. Output names must match the manifest ([KI-078](../known-issues.md#ki-078)). | [KI-009](../known-issues.md#ki-009) (major), [KI-053](../known-issues.md#ki-053) (minor) | major | `unzip -l` of every artifact lists its release library; a headless run of the exported Linux build loads `Board`. |
| 3 | Give the macOS preset an `exports/` path, or make the rename step look in `C.H.E.S.S/`. | [KI-011](../known-issues.md#ki-011) | major | The macOS leg reaches `Publish to Itch.io`. |
| 4 | Stop double-zipping: set `export_path` to the executable or `.app` form and let godot-export zip it, or drop `archive_output`. | [KI-012](../known-issues.md#ki-012) | major | `unzip -l` on each published asset shows the game, not another zip. |

Item 2 is the largest piece of work (Inferred: it needs three toolchains). Unknown: which macOS route, osxcross or a macOS runner, is available to this repository, and how long a CI build takes.

### Hardening and decisions

| # | Change | Fixes | Severity | Release check |
|---|---|---|---|---|
| 5 | Export only the matrix preset (upgrade to a godot-export version with `presets_to_export`, or loop once) and delete the dead inputs. | [KI-045](../known-issues.md#ki-045) | minor | One export per leg in the log. |
| 6 | Align the Godot version in `deploy.yml` (version and template URLs) with the project, or pin the project back. | [KI-050](../known-issues.md#ki-050) | minor | Import step logs no preset errors. |
| 7 | Pin third-party actions to commit SHAs, enable Dependabot for `github-actions`, set `persist-credentials: false`. | [KI-046](../known-issues.md#ki-046) | minor | No `@master` or tag-only `uses:` left. |
| 8 | Build Discord payloads with `jq`, use `curl --fail`, use a random heredoc delimiter, pass branch names and PR titles through `env:`, truncate or reduce file lists. | [KI-047](../known-issues.md#ki-047), [KI-048](../known-issues.md#ki-048), [KI-049](../known-issues.md#ki-049) | minor | A body with backslashes, tabs or 2000 characters still posts or fails the job visibly. |
| 9 | Set a numeric `application/config/version` and fill the Windows company, product and description fields. A single source of truth for the version, fed to the preset, the changelog check and `README.md` (the hand-edited `README.md` version line has no register entry of its own). | [KI-052](../known-issues.md#ki-052) | minor | Exe properties and tag agree. |
| 10 | Add a pull-request workflow: `scons` build plus the perft check from [testing-and-validation.md](testing-and-validation.md), and a non-publishing export job that verifies archive layout. | [KI-079](../known-issues.md#ki-079) | info | A PR that breaks the build or the export is red before merge. |
| 11 | Decide macOS distribution: Developer ID signing and notarisation need the library built as `.dylib` or `.framework`. Apple Developer account: Unknown whether one exists. | [KI-051](../known-issues.md#ki-051) | minor | Decision recorded in [roadmap.md](../roadmap.md). |
| 12 | Decide whether a trained model ships; if so add `*.nn` to `include_filter`, save to `user://`, and gitignore or track `models/` on purpose. See [neural-network.md](../architecture/neural-network.md). | [KI-074](../known-issues.md#ki-074) | info | A fresh export contains the model; saving works in the exported build. |
| 13 | Add a `LICENSE` file before distributing binaries more widely. | [KI-055](../known-issues.md#ki-055) | minor | File present; asset licences stated. |

Proposed shape of the repaired pipeline:

```text
workflow_dispatch (dry-run flag) or version tag on main
 |
 +-- build-extension  matrix: linux (old-glibc container) | windows (MinGW) | macos
 |       -> upload bin/libkCC_modules.<platform>.template_release.*  as artifacts
 +-- export           matrix: platform
 |       -> download artifact into C.H.E.S.S/bin, export ONE preset, check unzip -l
 +-- publish          needs: export, protected environment, skipped on dry run
         -> butler push, GitHub release (target = pushed SHA), Discord (jq, --fail)
```

## Unknowns

- Whether `BUTLER_API_KEY` and `DISCORD_WEBHOOK` exist and are valid, and the repository's Actions settings.
- The behaviour of the export on Godot 4.5 in CI. Only a static trace and a 4.7.2 probe exist.
- How GitHub applies `paths` to tag pushes, first pushes of a branch and rewritten history.
- What the December 2025 `Build and Release` runs did, and whether they were deleted or expired.
- Behaviour of the butler action and `softprops/action-gh-release` for an empty tag, a tag containing spaces, and file names with parentheses. The butler action's own command line was not read for this document; only its `env` inputs in `deploy.yml` are verified.
- Whether a changelog push on a branch that tracks the libraries (`origin/dev/macos-setup`) would succeed under Godot 4.5, and whether creating a tag through the GitHub release form starts `deploy.yml`.
- How the two assets of `v0.1.0-pre-alpha` were built and uploaded, and which macOS build route (osxcross or a macOS runner) is available to CI.
- Whether the itch.io app can launch a build whose archive is a zip inside a zip ([KI-012](../known-issues.md#ki-012) marks this unverified).

See also: [getting-started.md](getting-started.md) for the local build and run, [troubleshooting.md](troubleshooting.md) for build and load symptoms, [conventions.md](conventions.md) for repository conventions, and [../known-issues.md](../known-issues.md) for the full register.
