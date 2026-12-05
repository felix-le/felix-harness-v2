# HANDOVER — harness v2 upgrade

Plan: `improvement/plan_final.md` (FINAL v2). Reference: `improvement/PLAN.md`.
Executor: Muse (VM clone `~/workspace/felix-harness-v2-read`, not Felix's Mac paths).
Felix's overrides: work directly on `main` (no branch, no merge/PR); push to
`main` after each green batch; Gemini skipped (switch model first if a Gemini
call 402s); time is not a constraint; §8 items stay deferred.

## Commit convention (deviation from plan_final §3, documented)

Each batch produces TWO commits:
1. `harness: batch-N <items>` — the batch's code/source changes (+ evidence file).
2. `harness: batch-N handover` — this file's row for that batch.

The row SHA is the batch's CODE commit SHA. The handover commit follows it, so
at any point HEAD = (last row SHA) + 1 commit. plan_final §3's literal gate
("last row SHA must equal HEAD") is unsatisfiable as written: a row can only
name the code commit's SHA after that commit exists, and committing the row
creates a new HEAD. Verify a row with: `git log --format='%h %s' -2` — the row
SHA must match the code commit shown.

## Why `init` (5534eea) lacked `.claude/` (B1)

Verifiable facts: `git show 5534eea --stat | grep -c '\.claude/'` = 0; the init
tree has 75 files, none under `.claude/`, and none of `.gitignore` /
`.dockerignore` / `.env.example` — while its own `MANIFEST.sha256` lists 72
generated files including 32 `.claude/` entries + the 3 dotfiles. The init
commit was evidently assembled from a partial copy of the `generate.py`
output. The exact human cause cannot be determined from the repo (single
commit, no prior history). Restored in Batch 0 by regeneration from
`harness-files/` sources (copy-back only, no source edits).

## `.gitignore` deviation (committed 384557c, before Batch 0)

Root `.gitignore` is the plan_final union MINUS the line `/.env.example`.
That line would make `git add .env.example` fail (verified in /tmp:
exit 1 with the line, exit 0 without it), and `.env.example` is a template
that must stay tracked (it is in MANIFEST / TARGET-TREE; only `.env` holds
secrets and stays ignored). If any Batch 0 step conflicts with this, the
committed `.gitignore` wins.

## Batches

| Batch | Code commit (SHA) | MANIFEST lines | Result | Notes |
|---|---|---|---|---|
| 0 | 40072c3 | 72 | PASS | Restore B1: .claude/ 32 files, dotfiles, root SHA 0 failures, §4 baseline 11/11 hooks + 13/13 helpers + 5 Python checks PASS. BUILD-REPORT.md regenerated (timestamp + source commit 5534eea only). |
