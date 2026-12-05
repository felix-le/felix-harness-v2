# plan_final.md — v2 harness upgrade: executable plan (debated)

> **Status:** FINAL v2, Fri 2026-12-04 evening (ET). Replaces the first cut (`bd0e3aa`).
> **Built by:** a 3-round debate (round 3 = red team; Gemini unavailable, HTTP 402) between Claude (orchestrator), Muse (`muse-spark-1.3`) and
> Gemini (`gemini-4-neon`). Every disputed fact was checked on the real repo by Claude
> (tier `ran` / `read`, see §9). Muse and Gemini gave advice only; Claude decided.
> **For:** any AI agent (Claude Code, Codex, Gemini CLI, …) that Felix asks to upgrade
> this harness. **This file is self-contained.** `PLAN.md` is the reference for *how* each
> B-item is done (steps, evidence, file blocks). Where they disagree on **order, scope,
> commands, branch or recording location, this file wins.**

---

## 0. Read this first (60 seconds)

- Repo: `felix-harness-v2` (local: `~/Downloads/git/felix-harness-v2`). Reference repo (read-only,
  never edit): `~/Downloads/git/felix-harness-v1` (HEAD `21b614a`).
- **The root of this repo is the harness *source*.** Everything outside `harness-files/`,
  `improvement/`, `.git`, `.env` is *generated* by `python3 harness-files/generate.py`.
  **Never hand-edit a generated file.** Edit the source block in `harness-files/*.md`,
  regenerate, copy back.
- Sources: `harness-files/generated-code.md` (23 file blocks), `harness-files/generated-templates.md`
  (47 blocks), plus `harness-files/*.md` docs, `TARGET-TREE.md`, `BUILD-HARNESS.md`, `SHA256SUMS`.
- Machine: Felix's Mac. Node v24 (runs `.ts` directly), Docker 29 up, `sha256sum` present.
- Today's baseline (ran): `generate.py --out <scratch>` → `generated 72 files · version 2.0.0 · SHA PASS`,
  and all 7 baseline checks (§4) PASS **on the generated output**. The repo root is broken only
  because `.claude/` (32 files), `.dockerignore`, `.env.example` were never committed.

## 1. Hard rules for every executing agent

1. **Branch:** all work on `improvement/v2-upgrade` (from `main`). Never commit to `main`.
   Never `git push --force`. Felix merges at the end (fast-forward).
2. **One writer at a time** on the generator sources (`harness-files/generated-*.md`,
   `TARGET-TREE.md`, `BUILD-HARNESS.md`, `SHA256SUMS`). Batches 0→4 run **strictly in order**.
3. **Never read, print or commit `.env`.** Never overwrite `.gitignore` with a generated one.
4. **Stage explicit paths only** (`git add <paths>`), never `git add -A` / `.`.
5. **Evidence or nothing.** Save full command output to `improvement/evidence/batch-<N>.txt`.
   A check that did not run is `NOT RUN`, never PASS.
6. **Stop and ask Felix** (one message, ≤ 5 lines) when: an acceptance check fails twice,
   a command in this file does not exist, or a diff touches a file the batch does not list.
7. No new npm package. No change to `.claude/settings.json` or `.claude/hooks/` tonight.
8. `PLAN.md` L2906 forbids tags — **overridden**: the two rollback tags in Batch 0 are required.

## 2. The standard cycle (used by every batch that edits sources)

```bash
cd ~/Downloads/git/felix-harness-v2
N=<batch number>
mkdir -p improvement/evidence   # run every command below as: <cmd> 2>&1 | tee -a improvement/evidence/batch-$N.txt
# 1. edit ONLY the source blocks the batch lists (skip --freeze in batches with no source edits)
# 2. regenerate + freeze (expect: SHA FAIL before freeze is normal mid-batch; ignore it)
rm -rf /tmp/v2-b$N /tmp/v2-b$N-v
python3 harness-files/generate.py --out /tmp/v2-b$N --freeze
# 3. clean regen MUST pass the SHA check
python3 harness-files/generate.py --out /tmp/v2-b$N-v      # expect: "... SHA PASS"
# 4. review what changes at the root (must be only the batch's files)
diff -rq /tmp/v2-b$N-v . --exclude=.git --exclude=improvement --exclude=.env \
  --exclude=.DS_Store --exclude=.gitignore --exclude=debate --exclude=brain --exclude='run*' \
  --exclude=node_modules
# if a source file was DELETED in this batch, rsync will not remove it: rm it by hand and say so in HANDOVER
# 5. copy back (never --delete; never .gitignore; harness-files/ is already the source)
rsync -a --exclude='.gitignore' --exclude='harness-files/' /tmp/v2-b$N-v/ ./
# 6. run §4 baseline + the batch acceptance; save output
# 7. git add <explicit paths>; git commit -m "harness: batch-$N <items>"
# 8. append one row to improvement/HANDOVER.md (batch, HEAD sha, MANIFEST lines, PASS/FAIL)
```

**Root SHA check** (root `.gitignore` is the harness-repo version on purpose, so it is skipped):
```bash
grep -v ' \.gitignore$' MANIFEST.sha256 | sha256sum -c - | grep -vc ': OK$'   # expect 0
```

**File-count rule:** expected `generated N files` = previous N + new file blocks added in the
batch. Record the real number in HANDOVER; if it differs from the formula, stop (rule 6).

## 3. Entry gate (every agent, before touching anything)

```bash
git status --porcelain --untracked-files=no   # expect empty
git rev-parse --abbrev-ref HEAD   # expect improvement/v2-upgrade (Batch 0 creates it; skip this line before Batch 0)
test -f improvement/HANDOVER.md && tail -1 improvement/HANDOVER.md || echo no-handover-yet
# the last row's sha must equal: git rev-parse --short HEAD
```
Mismatch → stop and ask.

## 4. Baseline checks (after every batch; all must PASS)

```bash
bash .claude/hooks/selftest.sh                 # last lines PASS, 11/11
node breaker-tests/helpers.selftest.ts         # 13/13 PASS
python3 tools/check-layout.py --selftest       # PASS
python3 tools/make-harness-page.py --check     # PASS
python3 tools/make-beginning.py --check        # PASS
python3 tools/make-ending.py --check           # PASS
python3 tools/export-chat-logs.py --selftest   # PASS
git check-ignore -q .env && echo env-ignored   # env-ignored (one path per call: -q rejects several)
```

---

## 5. Batches (execution order)

Order rationale (debate result): restore first (nothing runs without `.claude/`); then the
**submit-blocking layout items** (cheap, and without them even a partial upgrade fails G3);
then the **breaker kit** (most v1 time lost); then preflight safety; then contingency commands;
then verification. After **any** green batch the repo is shippable (go/no-go, §6).

### Batch 0 — Restore (≈10 min, no source edits)
Items: **B1** (copy-back only — the generator already emits the files).
```bash
git rev-parse -q --verify pre-upgrade >/dev/null || git tag pre-upgrade 5534eea
git switch improvement/v2-upgrade 2>/dev/null || git switch -c improvement/v2-upgrade
N=0; mkdir -p improvement/evidence   # append each command's output: 2>&1 | tee -a improvement/evidence/batch-0.txt
rm -rf /tmp/v2-b0 && python3 harness-files/generate.py --out /tmp/v2-b0    # SHA PASS, 72 files
rsync -a /tmp/v2-b0/.claude/ ./.claude/ && cp /tmp/v2-b0/.dockerignore /tmp/v2-b0/.env.example .
cp /tmp/v2-b0/BUILD-REPORT.md /tmp/v2-b0/MANIFEST.sha256 .
```
**`.gitignore` — the root `.gitignore` is NOT tracked in git today** (`git ls-files .gitignore` → empty;
found by the Batch 0 dry run): a fresh clone ignores nothing, not even `.env`. Write it with exactly
this content (union of Felix's local file + the generated one), then `git add .gitignore`:
```
.DS_Store
node_modules/
.env
/.env.example
/harness/
brain/**
!brain/*/
!brain/*/FINAL-PLAN.md
.claude/commands/brain-combat.md
debate/
run*/
run-*.tgz
dist
.claude/settings.local.json
.claude/worktrees/
*.key
```
Never `cp` the generated `.gitignore`; de-duplicate lines. **This overrides PLAN.md B1**, which says copy.
Do **not** change the generated `.gitignore` block in `generated-code.md`.
Record *why* `init` lacked `.claude/` in `improvement/HANDOVER.md` (NOT `docs/DECISIONS.md` —
that file is generated into the event repo). Quick check: `git show 5534eea --stat | grep -c '\.claude/'` (expect 0).

**Acceptance:**
```bash
find .claude -type f ! -name .DS_Store | wc -l  # 32
test -f .dockerignore && test -f .env.example && echo ok
for p in .env run/x debate/x node_modules/x; do git check-ignore -q "$p" && echo "ignored $p"; done   # 4 lines
git ls-files .gitignore                         # .gitignore (tracked after this commit)
# Root SHA check → 0 failures; §4 baseline → all PASS
```
Commit (`.claude/ .dockerignore .env.example .gitignore BUILD-REPORT.md MANIFEST.sha256
improvement/HANDOVER.md improvement/evidence/batch-0.txt`), then `git tag restored-v2.0.0`.

### Batch 1 — Submit-blocking layout + generator files (≈30 min, one freeze)
Items: **B13** (allow-list `reports/`), **B14** (require `docs/FINAL-REPORT.md` @g3),
**B10** (ship `tools/gen-openapi.ts`; copy from v1, generalise, `TODO(J7)` marker, fails loud
on empty ERRORS), **B11** with fix F4 (below).
- **B11 rule:** PLAN.md B11 puts `LICENSE` as a root block — **ignore that part**; use F4.
- **F4 (LICENSE):** put the MIT text (copy bytes from `../felix-harness-v1/LICENSE`, set
  copyright "Felix Le, 2026") in a template block `work/templates/LICENSE`; `/start` copies it to
  the root. Add `R work/templates/INDEX.md` and `R work/templates/LICENSE` to `TARGET-TREE.md`
  and to `BUILD-HARNESS.md` §1. Root `LICENSE` stays expected-missing on the scaffold.
- The command files in the plan must also use the empty-safe form `pids=$(lsof -ti tcp:$P || true); [ -n "$pids" ] && kill $pids` (macOS `xargs` has no `-r`).
- Expected count: 72 + 1 (gen-openapi.ts) + 2 (INDEX.md, LICENSE) = **75** (+1 if B11 adds
  `work/jobs/.gitkeep` as a block — record which).

**Acceptance:**
```bash
test -f tools/gen-openapi.ts && grep -q 'TODO(J7)' tools/gen-openapi.ts && echo ok
test -f work/templates/INDEX.md && test -f work/templates/LICENSE && echo ok
grep -nE '^(R tools/gen-openapi\.ts|R work/templates/(INDEX\.md|LICENSE))' harness-files/TARGET-TREE.md   # 3 lines
grep -n 'reports' harness-files/TARGET-TREE.md        # allow-list line present
grep -n 'FINAL-REPORT' harness-files/TARGET-TREE.md   # @g3 required line present
python3 tools/check-layout.py --selftest              # PASS (incl. new cases)
# Fixture: on a copy of v1, --phase submit drops from 47 problems to ≤ 1 (only D-33 jsonl remains, B15 deferred)
rm -rf /tmp/v1fx && cp -R ~/Downloads/git/felix-harness-v1 /tmp/v1fx
cp tools/check-layout.py /tmp/v1fx/tools/ && cp harness-files/TARGET-TREE.md /tmp/v1fx/harness-files/
(cd /tmp/v1fx && python3 tools/check-layout.py --phase submit)   # before upgrade: 47 problems; now ≤ 1
```
(`--root`/`--tree` exist but are documented as selftest-only, so run it inside the copy as above.)

### Batch 2 — Breaker kit (≈50 min, one freeze)
Items: **B4** (malformed-id status from CONTRACT, never hard-coded 404), **B5** (`idRoute` not
forced to an auth route → `authIdRoute`), **B6** (exactly one `PROFILE` + collection smoke),
**B7** (pre-create tokens, never mint inside the contention probe), **B8** (NUL-byte test:
explicit timeout, runs before contention), **B9** (exact vitest commands; forbid bare runs),
plus **V1** (debate add-on): in `harness-files/08-stack-scaffold.md`, the J1 root
`vitest.config.ts` recipe uses `include: ['tests/**/*.test.ts']` (do **not** use a bare
`exclude:` — it drops Vitest's default excludes).

**Acceptance:**
```bash
grep -c '^export const PROFILE' breaker-tests/routes.ts                     # 1
grep -q malformedIdStatus breaker-tests/framework.test.ts && echo ok
grep -q authIdRoute breaker-tests/framework.test.ts && echo ok
! grep -nE 'expectError\(a, 404\)|\?\? P\.idRoute' breaker-tests/framework.test.ts && echo ok
a=$(grep -nE "^\s*(it|test)\(.*NUL" breaker-tests/framework.test.ts | head -1 | cut -d: -f1)
b=$(grep -nE "^\s*(it|test|describe)\(.*[Cc]ontend|[Cc]ontention" breaker-tests/framework.test.ts | head -1 | cut -d: -f1)
[ -n "$a" ] && [ -n "$b" ] && [ "$a" -lt "$b" ] && echo order-ok          # NUL test defined before contention
grep -nE "include: *\[['\"]tests/\*\*/\*\.test\.ts['\"]" harness-files/08-stack-scaffold.md   # ≥1
npm --prefix breaker-tests ci && (cd breaker-tests && npx vitest list >/dev/null) && echo list-ok
node breaker-tests/helpers.selftest.ts                                       # 13/13
```
Live kit run against an app = `NOT RUN (no app in v2)` tonight unless the agent builds the
optional mock in §7. Expected count unchanged (75).

### Batch 3 — Event-day safety (≈35 min, one freeze)
Items: **B3** (preflight runs a real `docker run --rm`; FAIL not READY if it cannot; DB
re-provision step), **B12** (kill the listener by port: macOS `lsof -ti tcp:$P | xargs kill`,
Linux `ss -ltnp` fallback; then `curl` must be refused), **B2** (BUILD-REPORT describes the real
tree: "Generated into:" line, real source commit).

**Acceptance:**
```bash
grep -q 'docker run --rm' .claude/commands/preflight.md && echo ok
grep -l 'lsof -ti' .claude/skills/flow/VERIFY.md work/templates/job.md .claude/commands/preflight.md | wc -l   # 3
grep -q 'Generated into:' BUILD-REPORT.md && echo ok
grep 'From: harness-files commit' BUILD-REPORT.md    # shows the real HEAD at generation
# B12 live proof (Mac):
P=18089; python3 -m http.server $P >/dev/null 2>&1 & sleep 1
pids=$(lsof -ti tcp:$P || true); [ -n "$pids" ] && kill $pids; sleep 1
curl -s -m 2 localhost:$P >/dev/null && echo STILL-UP || echo killed
```
(If a listed file path does not exist in the tree, rule 6.) Count unchanged (75).

### Batch 4 — Contingency commands (≈20 min, one freeze)
Items: **B17** `/speedup` → `.claude/commands/speedup.md` (cuts T3 then T2 scope; *never cut*:
spec, gates, green commit, push); pointer in flow `SKILL.md`.
**B18-slim** — implement this, **not** PLAN.md B18 (no tool, no `settings.json`, no `stop-report.html`) — `/stop-to-submit` → `.claude/commands/stop-to-submit.md` only: writes a DONE /
NOT DONE summary into `work/STATUS.md`, runs `check-layout.py --phase submit`, commits, pushes,
tags `submission` on the last green commit. **No** `tools/make-stop-report.py`, no `settings.json`.
Add only the 2 `R .claude/commands/…` lines to `TARGET-TREE.md`; update `BUILD-HARNESS.md`
counts. Expected: **77** files, `.claude/` **34**.

**Acceptance:**
```bash
find .claude -type f | wc -l                                     # 34
wc -l < MANIFEST.sha256                                           # 77
grep -q 'never cut' .claude/commands/speedup.md && grep -q 'NOT DONE' .claude/commands/stop-to-submit.md && echo ok
grep -q speedup harness.html && grep -q stop-to-submit harness.html && echo ok
diff /tmp/v2-b0/.claude/settings.json .claude/settings.json && echo settings-unchanged
! grep -n '72 files\|71 files' harness-files/BUILD-HARNESS.md && echo no-stale-count
```

### Batch 5 — Verification on the Mac (≈20 min, no edits)
```bash
# 1. clean generate — the event-day command, into a throwaway place
rm -rf /tmp/clean && python3 harness-files/generate.py --out /tmp/clean     # 77 files, SHA PASS
test ! -e /tmp/clean/improvement && test ! -e /tmp/clean/debate && echo no-leak
(cd /tmp/clean && sha256sum -c MANIFEST.sha256 | grep -vc ': OK$')         # 0
(cd /tmp/clean && python3 tools/check-layout.py --phase step8) | grep -i unexpected | wc -l   # 0
# "missing" lines are expected on a fresh scaffold (PLAN.md §C2.4 list); only "unexpected" lines fail
# 2. all §4 baseline checks inside /tmp/clean
# 3. Docker readiness
docker run --rm node:22-alpine node -e "console.log('ok')"                 # ok
docker pull postgres:16-alpine >/dev/null && echo pg-ok
# 4. compose smoke (proves Postgres + Node wiring like event day)
mkdir -p /tmp/compose-smoke && cd /tmp/compose-smoke && cat > compose.yml <<'EOF'
services:
  db: { image: postgres:16-alpine, environment: { POSTGRES_PASSWORD: pw }, healthcheck: { test: ["CMD","pg_isready","-U","postgres"], interval: 2s, retries: 20 } }
  t:  { image: postgres:16-alpine, depends_on: { db: { condition: service_healthy } }, environment: { PGPASSWORD: pw }, command: ["psql","-h","db","-U","postgres","-c","select 1"] }
EOF
docker compose -f /tmp/compose-smoke/compose.yml up --abort-on-container-exit --exit-code-from t   # "1 row", exit 0
docker compose -f /tmp/compose-smoke/compose.yml down -v
```
Then Felix (only he, in a real Claude Code session) runs `/preflight` in a scratch
`generate.py --out run-dry` folder → expect READY. Slash commands are **not** run by
non-Claude agents.

## 6. Go / no-go

| Time (ET) | If not green | Ship |
|---|---|---|
| 22:30 | Batch 1 not green | `restored-v2.0.0` (Batch 0) + note in HANDOVER |
| 23:30 | Batch 3 not green | last green batch tag; skip Batch 4, still run Batch 5 |
| 00:30 | anything still red | stop, revert branch to last green, sleep |

After the last green batch: `git tag upgrade-batch-<N>`; Felix runs
`git switch main && git merge --ff-only improvement/v2-upgrade && git push && git push --tags`
(print `gh auth status` first — account `felix-le`).

## 7. Splitting the work across several AIs

Only **one** AI writes at a time (sources are single files). Safe parallel jobs:

| Lane | Who | When | Touches |
|---|---|---|---|
| A — builder | 1 agent | Batches 0→4 in order | branch `improvement/v2-upgrade` |
| B — Docker prep | 1 agent | any time | `/tmp` only: Batch 5 steps 3–4 |
| C — kit mock (optional) | 1 agent | after Batch 2 commit | `/tmp/mock-api` only: a ≤40-line Node `http` server (`/health`, `POST /users`, `GET /items/:id` with owner check) to run `npm --prefix breaker-tests test` with `API_URL` — result goes to HANDOVER as `ran` |
| D — reviewer | Muse/Gemini via `tools/*-review.sh` | after each batch | reads the batch diff, advice only |

Handoff between agents = the HANDOVER row + a clean `git status`. A new agent starts at §3.

### Prompt to give each builder agent (copy-paste)

```
You are upgrading the hackathon harness in ~/Downloads/git/felix-harness-v2.
Read improvement/plan_final.md fully, then do ONLY Batch <N> (§5), following §1 rules,
§2 cycle, §3 entry gate and §4 baseline. Use improvement/PLAN.md item B<x> for the detailed
steps of each item, but plan_final.md wins on any conflict. Never edit generated files
directly, never touch .env, never commit to main, never push --force.
Done = every acceptance command of Batch <N> printed the expected result, evidence saved to
improvement/evidence/batch-<N>.txt, one commit, one HANDOVER row. If anything fails twice or a
path is missing, stop and report in ≤5 lines.
```

## 8. Deferred (not tonight) — with the reason it is safe

| Item | Why safe to defer | Event-day fallback |
|---|---|---|
| B15 jsonl manual-export | Real Claude Code on the Mac writes `.jsonl` | if missing at G3: the one allowed docs fix job |
| B16 remaining-time line | Orchestrator prints from `date` | — |
| B18 `make-stop-report.py` | slim command covers the flow | — |
| B19 / B20 README outline, Pages links | presentation; Felix pastes at step 8 | — |
| B21 merge HARNESS-OVERVIEW → HARNESS | highest regression risk (91.5 KB `make-harness-page.py`), zero run value | — |
| B22 / B23 wording, Live-status, `--tag` | did not block G3 in v1 | — |
| B25 contingency section in `harness.html` | presentation | — |
| B24 | out of scope in PLAN.md | — |

## 9. Debate record — what changed and why

| # | Point | Raised by | Decision | Check |
|---|---|---|---|---|
| 1 | Full plan (5.5–8.25 h) cannot fit tonight | Muse, Gemini | Cut to ≈2.5 h core | — |
| 2 | B1 is a copy-back, not a rebuild | Claude | Batch 0 ≈10 min | `ran`: generate → 72 files, `.claude/` 32, SHA PASS |
| 3 | Overwriting `.gitignore` drops harness-repo rules | Claude, Muse | Union at root; template untouched | `ran`: diff of both files |
| 4 | Root MANIFEST fails on `.gitignore` after union | Gemini | Root SHA check skips `.gitignore` | `ran`: `.gitignore: FAILED` already today |
| 5 | Recording B1 cause in `docs/DECISIONS.md` leaks into event repo | Gemini | HANDOVER.md | `read` PLAN L758–762 |
| 6 | Per-item diff lacks excludes | Gemini | §2 exclude list | `read` PLAN L2773 |
| 7 | SHA PASS demanded before freeze | Gemini | Only post-freeze regen must pass | `read` PLAN L698–704 |
| 8 | LICENSE as root block contradicts `/start` copy | Gemini | F4 + TARGET-TREE lines | `read` PLAN L1572–1580 |
| 9 | Kit before allow-list leaves partial upgrade failing G3 | Muse | Layout items moved to Batch 1 | — |
| 10 | Bare vitest `exclude` drops defaults | Gemini (vs Muse "wrong home") | Recipe line with `include:` in scaffold doc; kit untouched | — |
| 11 | `/preflight` cannot be run by non-Claude agents | Gemini | Felix runs it after Batch 5 | — |
| 12 | Counts after cuts: 77 files / `.claude` 34 | Muse, Gemini | File-count rule §2 | — |
| 13 | "macOS lacks sha256sum" | Gemini | Rejected | `ran`: `/sbin/sha256sum` |
| 14 | "gemini-review.sh still on 2.5-flash" | Gemini | Rejected | `read`: default `gemini-4-neon` |
| 15 | B12 needs Linux fallback | Muse | `ss -ltnp` fallback kept | — |
| 16 | v1 repo path unknown to executors | Gemini | Stated in §0 | `ran`: `../felix-harness-v1` HEAD `21b614a` |
| 17 | All 7 baseline checks valid on generated tree | Claude | §4 | `ran`: 7/7 PASS on generated output |
| 18 | `git check-ignore -q` with several paths | Muse (R3) | one path per call | `ran`: exit 128 "--quiet is only valid with a single pathname" |
| 19 | `npx --prefix … vitest list` uses root config | Muse (R3) | `cd breaker-tests` first | — |
| 20 | `git diff pre-upgrade -- settings.json` never 0 | Muse (R3) | diff vs generated copy | — |
| 21 | Empty `lsof` → `xargs kill` errors (no `-r` on macOS) | Muse (R3) | empty-safe form | — |
| 22 | Reruns of tag / branch / cp nest or fail | Muse (R3) | idempotent commands | — |
| 23 | Evidence file never created | Muse (R3) | `tee` in §2 / Batch 0 | — |
| 24 | PLAN.md B1/B11/B18 contradict this file | Muse (R3) | explicit "overrides PLAN.md" notes | — |
| 25 | Root `.gitignore` untracked in git → fresh clone does not ignore `.env` | Claude (Batch 0 dry run) | full content given in Batch 0, committed | `ran`: `git ls-files .gitignore` empty; clone showed `?? .gitignore` |
| 26 | Batch 0 commands end-to-end | Claude | proven | `ran` in a throwaway clone: 72 files SHA PASS, `.claude` 32, root SHA 0 failures, hooks 11 PASS, helpers 13/13, 5 Python checks PASS |
| — | Rejected R3: `settings.local.json` not tracked | Muse | not generated, nothing to add | `ran`: absent from output |
| — | Gemini round 3 | — | NOT RUN: first try timed out, retry HTTP 402 (quota) | `ran` |
