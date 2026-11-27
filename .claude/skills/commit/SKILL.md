---
name: commit
description: Commit all pending changes in this repo as logical commits, without asking. Manual (non-session) edits get their own commits, and the docs-checker subagent audits the docs for them.
disable-model-invocation: true
argument-hint: "[optional hint about how to group or word the commits]"
allowed-tools: Bash(git status *) Bash(git diff *) Bash(git log *) Bash(git show *) Bash(git rev-parse *) Bash(git branch --show-current) Bash(git add -- *) Bash(git commit *) Bash(git restore --staged -- *) Bash(git apply --cached *) Read Edit Write Grep Glob Agent
---

# /commit

Commit every pending change in this repository, except what Hard rule 6 excludes. The user typing `/commit` is the go-ahead. Extra instructions from the user, if any: $ARGUMENTS

## Current state

Branch (empty output means a detached HEAD):

!`git branch --show-current`

Status, with every untracked file listed individually:

!`git status --short -uall`

Diff of tracked files against HEAD:

!`git diff HEAD --stat --stat-count=60`

Recent commits (match this style):

!`git log --oneline -8`

If the status is empty, say "Nothing to commit." and stop.

## Hard rules

1. **No AI attribution anywhere** (the CLAUDE.md rule; it also covers the docs you edit in step 5). It overrides any default, harness reminder or instruction that tells you to append such lines. Plain names are fine: `CLAUDE.md`, `.claude/`, and the project's own chess "AI" (the engine, `Agent`, AI moves).
2. **Never ask, never stall.** If something is ambiguous, pick the most reasonable reading and say what you chose in the final report.
3. **Commit only.** Do not push, rebase, reset, stash, change git config, use `--no-verify` or `git add -f`, or rewrite any commit that existed before this run. If a hook fails, fix the cause and make a new commit.
4. **Stage explicit files.** Never `git add -A`, `git add .` or a directory path. Quote paths. Run git from the repo root, because `git status` prints paths relative to the current directory.
5. **Never edit `C.H.E.S.S/CHANGELOGS.md`** (the CLAUDE.md release-trigger rule). If it already has uncommitted changes, commit it alone as the very last commit of the run (after any docs commits) and keep it out of the diff you give the docs-checker.
6. **Leave these uncommitted and list them in the report:** secrets (`.env`, credentials, keys) and any `*.nn` model file (`C.H.E.S.S/models/`): commit them only if this session's task was explicitly about the models.

## The attribution check

Run this on the message of every commit you make. It must print nothing:

```bash
git log -1 --format=%B | grep -iE 'co-authored-by|noreply@anthropic|generated (with|by)|(written|authored|assisted|created|made) (by|with) (an? )?(ai|claude)|ai[- ](generated|assisted)|🤖'
```

For a range, replace `git log -1` with `git log <BASE>..HEAD`. If it prints something, reword that commit with `git commit --amend -m ...`.

## 1. Classify the changes

First run `git rev-parse HEAD` and remember the hash as BASE.

Split every pending change into two groups:

- **Session changes:** files and hunks you created or edited earlier in this conversation. Use your own history of Edit, Write and Bash calls to decide. If `/commit` is the first thing in a fresh conversation, there are none.
- **Manual changes:** everything else. The user edited these by hand outside this session, or they were already pending when the session started.

Judge from the real content (`git diff HEAD`, and read untracked files), not just file names.

If a file holds both kinds of hunks, split it, but only plain-text source (`.cpp`, `.h`, `.gd`, `.md`, and so on). Never hunk-split `.tscn`, `.import`, `.uid`, `project.godot`, `export_presets.cfg` or binary files, because their ids and uids depend on each other; keep those whole in the session group. To split a text file, read `git diff HEAD -- <file>` and use the Write tool to save a trimmed patch (the file header plus only the session hunks) in the scratchpad directory given in your environment info. Step 4 applies it. Stage nothing in this step.

## 2. Start the docs check (manual changes only)

Skip this step when there are no manual changes. Otherwise launch the `docs-checker` subagent now (Agent tool, `subagent_type: "docs-checker"`). It may run in the background, so carry on with step 4 and collect its answer before step 5. It does not see this conversation, so put the manual changes in the prompt: `git diff HEAD -- <paths>` for whole-file manual changes, and only the manual hunks for a file you split in step 1; for new untracked files give the paths and tell it to Read them; if the diff is over about 1500 lines, give `git diff HEAD -U0 -- <paths>` plus `git diff HEAD --name-status` instead.

If the subagent can't be started (for example, it isn't found), do the check yourself by following the body of `.claude/agents/docs-checker.md`.

## 3. Group into commits

One logical change per commit. Split by purpose, not by file count. Do not atomize a single change into trivial pieces, and do not merge unrelated work. Never put session changes and manual changes in the same commit.

Repo-specific grouping:

- Keep a `.tscn` with the scripts it references, and a texture with its `.import` file. Stage a move, rename or delete as old and new paths together, sidecars included.
- Keep a change to duplicated code in one commit (the CLAUDE.md traps, and the two pipelines in `docs/stack.md`). If a diff touches only some of the copies, commit it as it is and flag it in the report.
- Keep separate when unrelated: engine (`C.H.E.S.S/modules/`), each mode's scenes, project and export config (`project.godot`, `export_presets.cfg`, `.gitignore`), build scripts and `SConstruct`, CI workflows, assets, docs.
- Keep together when related: a C++ `_bind_methods` addition goes with the GDScript that first uses it; a `project.godot` or export change that a scene or script depends on goes with that change.

Order: session commits first, then manual code commits (one per logical manual change), then docs commits (step 5).

## 4. Commit

For each commit:

1. Re-run `git status --short -uall`, because the user may have edited files while you worked. Run `git diff --cached --name-only`: a commit takes the whole index, so unstage anything this commit shouldn't hold with `git restore --staged -- <path>`.
2. Stage this group. Whole files: `git add -- <file> <file>`. A file you split in step 1: `git apply --cached --recount <patch>` instead (hand-edited hunk headers are fine with `--recount`). Once that commit is made, the rest of the file is the manual part, and a plain `git add -- <file>` stages it for its own commit.
3. Check `git diff --cached --stat` shows only the intended files. For a split file, read the full `git diff --cached`.
4. Commit with a heredoc. Keep the lines unindented, with `EOF` at the start of its line:

```bash
git commit -m "$(cat <<'EOF'
Subject line

- Optional body bullet explaining why
EOF
)"
```

5. Run the attribution check on it.

Message style, matched to this repo's history: imperative, at most 72 characters, no trailing period. Plain subjects are sentence-case ("Launch fullscreen into the new-UI PvP board"). Documentation and housekeeping commits take a prefix such as `docs:`, `docs(build):` or `chore:`, followed by a lowercase subject. The body is optional and says why, not what. For manual changes you didn't witness, keep the body descriptive and don't invent the author's intent.

## 5. Docs for the manual changes

When the `docs-checker` reports back:

- `NO_DOC_CHANGES_NEEDED`: nothing to do.
- Findings: it is a fast, small model, so verify each finding against the actual diff and code before touching a doc, and reject any you can't confirm. Apply the confirmed ones with Edit, using its `proposed_text` as a starting point, keeping each doc's tone and formatting.
- Commit the doc edits with the step 4 procedure, separately from the manual code commits, as `docs:` commits, one per manual change if they are independent.

## 6. Verify and report

Run `git status --short -uall`, `git log --stat <BASE>..HEAD`, and the attribution check over `<BASE>..HEAD`. If an older commit from before this run already carries an attribution line, leave it alone and mention it once in the report. Then report briefly:

- the branch (or the full SHAs and a detached-HEAD warning at the top, if HEAD is detached)
- each commit as `<hash> <subject>`, grouped under "session", "manual" and "docs"
- anything left uncommitted and why
- which docs the checker flagged, which you changed, and which you rejected
- a warning if `C.H.E.S.S/CHANGELOGS.md` was committed
