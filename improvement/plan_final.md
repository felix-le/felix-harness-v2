# plan_final.md — Tonight's cut of the v2 upgrade plan

> Status: FINAL execution order for Fri 2026-12-04 evening.
> Source: `PLAN.md` (unchanged, still the reference for each B-item's steps),
> reviewed in one fast round by **Muse** (`muse-spark-1.3`) and **Gemini**
> (`gemini-4-neon`) with a plan-review prompt; merged by Claude (orchestrator).
> Where this file and `PLAN.md` disagree on **order, scope or recording
> location**, this file wins. For **how** to do an item, `PLAN.md` wins.

## 1. Verdict

Both reviewers: **NO-GO as written** — 5.5–8.25 h of strictly sequential
work (PLAN C3) does not fit one evening before a 09:30 preflight.
Decision: run a **~2.5 h core cut** (runtime-critical items only), freeze,
verify on the Mac, sleep. Everything else is deferred.

## 2. Fixes to PLAN.md traps (apply before starting)

| # | Trap (PLAN.md line) | Fix | Source | Checked |
|---|---|---|---|---|
| F1 | B1 step 1 (L758–762) records init forensics in `docs/DECISIONS.md` — a generated template; breaks MANIFEST SHA and leaks upgrade notes into the event repo | Record in `improvement/HANDOVER.md` instead | Gemini | `read` |
| F2 | C2.3 diff (L2773) has no `--exclude=improvement` → every per-item diff fails on PLAN/evidence files | Add `--exclude=improvement` | Gemini | `read` |
| F3 | "How to apply" (L698–704) says confirm `SHA PASS` on regen **before** `--freeze`; after any source edit that fails and trips Stop Rule 5 | Expect SHA FAIL mid-batch; only the post-`--freeze` regen must say `SHA check: PASS` | Gemini | `read` |
| F4 | B11 puts `LICENSE` in `generated-templates.md` (L1572–1574) yet says it is created at `/start`; conflicts with C2.4 expected-missing list | Keep template under `work/templates/`; `/start` copies it to root | Gemini | `read` (L1572 only) |
| F5 | No rollback point | `git tag pre-upgrade 5534eea` now; `git tag restored-v2.0.0` right after B1 | Both | — |
| F6 | `.env` guard | Restore `.gitignore` first in B1; stage explicit files only | Muse | — |

Rejected reviewer points (checked, not true here):
- "macOS lacks `sha256sum`" — `/sbin/sha256sum` exists on this Mac (`ran`).
- "`gemini-review.sh` still on `gemini-2.5-flash`" — script defaults to
  `gemini-4-neon` (`read`); no B-item needed.

## 3. Tonight's order (one `--freeze` per batch)

**Batch 0 — Unblock (≈30 min, alone, BLOCKING)**
- **B1** restore `.claude/` (32 files) + 3 dotfiles, with F1/F5/F6.
- **B2** BUILD-REPORT describes the real tree.
- Smoke: `generate.py --out <scratch>` → SHA PASS → `/preflight` + `/start`
  dry on scratch. If this fails, stop and ask Felix.

**Batch 1 — Breaker kit (≈60 min, one `generated-code.md` pass, one freeze)**
- **B4, B5, B6, B7, B8, B9** (kit failures burned the most v1 time).
- Add-on (Gemini, accepted): in `08-stack-scaffold.md` J1 root
  `vitest.config.ts`, add `exclude: ['breaker-tests/**']` — structural fix for D-27
  instead of prompt discipline only.

**Batch 2 — Event-day safety (≈45 min, one freeze)**
- **B3** preflight runs a real container + DB re-provision.
- **B12** kill listener by port (`lsof`), never wrapper PID.
- **B10** ship `tools/gen-openapi.ts`; **B11** `/start` record files + LICENSE (F4).
- **B13, B14** layout allow-list `reports/` + require `FINAL-REPORT.md` (small, submit-blockers).

**Batch 3 — Light contingency (≈20 min, one freeze)**
- **B17** `/speedup` (markdown command).
- **B18 slim**: `/stop-to-submit` as markdown command only (commit STATUS + push).
  **No** `tools/make-stop-report.py`, **no** `settings.json` edit tonight.

**Batch 4 — Verify on Felix's Mac (≈20 min)**
- Baseline selftests (PLAN C2.2).
- Mac-only: `docker run --rm`, pull `node:22-alpine` + `postgres:16-alpine`,
  `docker compose run --build --rm test` on a fixture, clean `generate.py --out`.
- Skip the 90-min `/twist` VM simulation.

**Go/no-go:** if Batch 2 is not green by **23:30 ET**, ship Batch 0+1 only
(tag `restored-v2.0.0` / last green freeze) and stop.

## 4. Deferred (not tonight)

| Item | Why |
|---|---|
| B21 merge HARNESS-OVERVIEW → HARNESS | Highest regression risk (91.5 KB `make-harness-page.py`, 10+ files); zero run-day value — both reviewers |
| B25 contingency section in `harness.html` | Same tool, presentation only |
| B19, B20 README outline / Pages links | Felix pastes at step 8 in minutes; Pages can't be verified on a private repo tonight |
| B22, B23 wording + Live-status / `--tag` | Did not block G3 in v1 (keep only `--tag` sequencing if trivial) |
| B15 `--log-mode` jsonl exception | Real Claude Code `.jsonl` on the Mac tomorrow |
| B16 remaining-time line | Orchestrator can print it by hand from `date` |
| B18 Python report tool | See Batch 3 |
| B24 | Already out of scope in PLAN |

## 5. Open items for Felix (morning)

1. Who runs Mac-only checks if Batch 4 slips — Felix at 09:00 before preflight.
2. Organizer questions O1–O7 (PLAN NG6, L503–507): default = spec wins, no
   3rd-party AI unless `External AI: allowed`, no frontend unless spec asks.
3. `improvement/` stays on `main` but is never copied by `generate.py`
   into the event repo (check in Batch 4 clean-generate diff).

## 6. Evidence

- Raw reviews: produced by `tools/muse-review.sh` / `tools/gemini-review.sh`
  run on a scratch copy with a one-off plan-review prompt;
  `tools/muse-prompt.md` was **not** changed.
- Muse and Gemini are advice only; every adopted point above was checked
  against `PLAN.md` (`read`) or the machine (`ran`) where marked.
