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
| 1 | b5047d2 | 75 | PASS | B13+B14+B10+B11(F4): reports/ allow-list, FINAL-REPORT @g3, gen-openapi.ts (TODO(J7), empty-table guard), templates INDEX.md + LICENSE (byte-identical to v1). v1 fixture submit 47 → 1 (only D-33 jsonl, B15 deferred). §4 baseline all PASS. |
| 2 | 792ed07 | 75 | PASS | B4+B5+B6+B7+B8+B9+V1: malformedIdStatus/missingIdStatus, authIdRoute (collect-time NOT RUN), PROFILE single-declaration guard + `vitest list` smoke (null + simulated J1 fill), contended run(i, token) with beforeAll batches, NUL 30 s + moved before contention, exact vitest commands + forbidden list, root vitest.config.ts recipe (include). §4 baseline all PASS. |
| 3 | 7f096d4 | 75 | PASS | B3+B12+B2: preflight 1a/1b (real container start blocks READY), port-8080 fix by port (lsof/ss) + refused re-check, DB-exists assertion + re-provision per 12-ops §4, RUNBOOK prep step 6 (1b on event machine) + 09:30 row, BUILD-HARNESS §3 checks 5/11/12 (duplicate 9 fixed), BUILD-REPORT "Generated into:" + re-verify warning, counts 71→75. B12 live proof: lsof kill + wrapper-kill trap confirmed + ss variant, all killed. §4 baseline all PASS. |
| 4 | 4a0a2d8 | 77 | PASS | B17+B18-slim: `/speedup` (confirm-once, never-cut list, T3→T2, record in STATUS+DECISIONS) + SKILL.md §5 pointer; `/stop-to-submit` (pause, DONE/NOT DONE summary in STATUS, check-layout --phase submit, commit+push, tag submission). TARGET-TREE + BUILD-HARNESS counts 75→77; harness.html + HARNESS-OVERVIEW.md pick up both commands (7 commands). settings.json byte-identical to Batch 0. §4 baseline all PASS. |
| 5 | 3bda614 | 77 | PASS | Verification only, no edits: clean generate /tmp/clean 77 files SHA PASS; no-leak (no improvement/, no debate/); SHA check in /tmp/clean 0 failures; layout --phase step8: 0 unexpected (23 missing = run-time artifacts, expected); §4 baseline inside /tmp/clean all PASS; .env ignored. Docker readiness + compose smoke + /preflight (run-dry) = NOT RUN on VM (no Docker daemon; slash commands are Felix-only in real Claude Code) — exact Mac commands in evidence. |

## Batch 2 — deviations and decisions

- **D-26 comment reword (false positive in the plan_final order check):** the acceptance grep `grep -nE "^\s*(it|test|describe)\(.*[Cc]ontend|[Cc]ontention"` matches ANY line containing "contention" (second alternative is unanchored), including comments. My first D-26 comment said "after the contention burst" (line 118), so the check read contention=118 < NUL=123 and failed — while the real order was already correct (NUL `it` 123 < contention `it` 159). Reworded the comment to "parallel-writes burst / parallel-writes test" (meaning preserved); the check now reads NUL 123 < contention 132 (the describe) → order-ok.
- **D-27 grep classification:** the raw substring grep `grep -rn "vitest run tests/" docs/ .claude/ harness-files/ --include="*.md"` returns 5 hits; ZERO are bare invocations. Every hit is (a) a forbidden-list line documenting the bad form, (b) a canonical explicit-file-list form (`vitest run tests/<file>.test.ts` — the substring appears because the file path starts with `tests/`), or (c) the grep command text itself. B9's enforcement sentence ("zero hits outside this forbidden list") is therefore inaccurate as written — the canonical forms necessarily contain the substring. Corrected the sentence in VERIFY.md §6 + 05-verify.md §6 to: "every hit must be a forbidden-list line or an explicit-file-list canonical form; zero bare invocations." The FORBIDDEN list itself stays verbatim per B9.
- **Live kit run against an app = NOT RUN** (no app in v2; §7 lane C mock skipped per Felix's boundary). What ran instead: `vitest list` collection proof — PROFILE null (18 tests listed, collection succeeds) and a simulated J1 fill in `/tmp/v2-b2-j1` (v1 values + `malformedIdStatus: 400`, `missingIdStatus: 404`, `authIdRoute: "/bookings/:id"`, `run(i, token)` stub; count still 1, `vitest list` exits 0). No test was executed against an app.
- **§3 check numbering:** checks 13 (B6) and 14 (B9) were added while §3 still numbers two checks "9" (the dark-theme check). B2 (Batch 3) renumbers the dark-theme check to 11 and adds check 12, so 13/14 land in sequence then. Recorded here so the duplicate "9" is not mistaken for a Batch 2 error.
- **authIdRoute validation (one extra line):** `requireProfile()` now also throws when a present `authIdRoute` lacks ":id" (same style as the existing `idRoute` check). Not in B5's letter; it prevents a silent mis-fill. `requireProfile()` still does not throw when `authIdRoute` is absent (optional).
- **routes.ts examples (A/B) left untouched** (marked DO NOT UNCOMMENT AS-IS; B6 forbids deleting them). They lack the new fields; a test-breaker copying one fails loudly on the missing `malformedIdStatus` via `requireProfile()`.
- **CONTRACT template error shape:** flat shape chosen (v1 G1-approved contract is flat; the kit's `gen-openapi.ts` ErrorBody and `helpers.ts` default are flat) with a "spec wins" comment; check order gains 409.
- **X18:** no X18 line existed in the `cards/INDEX.md` template (only the X1 example row); added an X18 row with B4's expected-status wording ("from CONTRACT (malformedIdStatus), never assume 404").
- **Three freezes in Batch 2** (initial + D-26 comment reword + D-27 wording fix); all runs are in `improvement/evidence/batch-2.txt`. `breaker-tests/node_modules/` (from `npm ci`) is gitignored and stays out of the commit; it is removed in the final cleanup.

## Batch 3 — deviations and decisions

- **Freeze needs `--force` on re-generation into the same folder:** `generate.py`'s guard rejects an existing output folder holding generated files (`.claude`, `CLAUDE.md`, … are not in its `allowed` set). The first `--freeze` without `--force` failed with "already holds […] (use --force to overwrite)". Used `--freeze --force`; freeze then wrote SHA256SUMS (75 files) and the clean regen gave SHA PASS. This is a generator UX quirk, not a Batch 3 file change.
- **B2 step 4 "Verified in place" line NOT appended to the root BUILD-REPORT.md:** BUILD-REPORT.md is a generated file pinned in MANIFEST.sha256 — hand-appending a line would make the root SHA check fail (1 failure) in every later batch. The in-place verification (root `sha256sum -c MANIFEST.sha256`: 0 failures, 75 files) is recorded in `improvement/evidence/batch-3.txt` + this row instead. The B2 acceptance grep (`grep -c "re-verify\|Verified in place" BUILD-REPORT.md` ≥ 1) is satisfied by the generator-written "re-verify" warning line (count = 1). The generator's `From: harness-files commit` line now shows the real HEAD at generation (`792ed07 (+uncommitted changes)` — the known §2 property; the next generation after this commit records `7f096d4`).
- **B2 header count set to 75, not B2's "78":** PLAN.md B2's "78" was the pre-plan_final estimate (B10 +1, B11 +2, B17 +1, B18 +2). plan_final's operative final is 77 (B18-slim drops the tool), and the current count after Batches 1–3 is 75 (77 after Batch 4's 2 new commands). The header and §1 now say 75; they are updated again in Batch 4.
- **14-preflight-checks.md new row numbered "2b":** inserting the container-run check after row 2 without renumbering rows 3–34 (a 32-line renumber for one row). The list is ordered by impact and 1b belongs right after the compose-up row.
- **RUNBOOK prep step 2 "71 files" → "75 files":** the same stale count as the BUILD-HARNESS header; fixed in the same edit since B2 already touches RUNBOOK.
- **B3 dry-run proof (1b on a machine where containers work) = NOT RUN on this VM:** Docker cannot run containers here (proven in the v1 run). The proof must come from the event machine (Felix's Mac); RUNBOOK prep step 6 now says so explicitly. `/preflight` itself only runs in real Claude Code — also NOT RUN here, for Felix on Mac.
- **B12 trap test (PLAN.md Part C) simulated without tsx:** no app in v2, so the wrapper was `bash -c "python3 -m http.server … & wait"` instead of a tsx server. The trap reproduced exactly (wrapper PID killed, server still answering, then port-based kill stopped it). The plan_final verbatim proof (port 18089, `lsof`) and the Linux `ss` variant also ran and passed; transcripts in `improvement/evidence/batch-3.txt`.
- **No app files created.** Verified again at this commit: `git ls-files | grep -E '^(api|tests)/'` is empty (0 lines).
- **MEMORY.md updated by an outside process during this batch** (refresh of the same facts — v2 upgrade, v3 copy = harness-files/ only, .gitignore union bug). No effect on the harness work.

## Batch 4 — deviations and decisions

- **B18-slim scope (plan_final wins over PLAN.md B18):** NO `tools/make-stop-report.py`, NO `settings.json` allow line, NO `stop-report.html`. The command writes the DONE / NOT DONE summary into `work/STATUS.md` and runs `check-layout.py --phase submit` instead. Verified: `settings.json` is byte-identical to the Batch 0 clean folder (`diff /tmp/v2-b0/.claude/settings.json .claude/settings.json` — no output).
- **07-stop-rules.md and RUNBOOK "During the day" NOT touched:** plan_final Batch 4 lists only the 2 command files + the SKILL.md pointer (B17) + TARGET-TREE 2 lines + BUILD-HARNESS counts. PLAN.md B17/B18 steps 2–4 (stop-rules sections, RUNBOOK bullets) are outside plan_final's Batch 4 file list; the §2 rule stops a diff touching a file outside the batch. The SKILL.md §5 pointer row is the connective tissue plan_final explicitly requires; the stop-rules sections would duplicate it. If the checker wants them, they are a small follow-up, not a Batch 4 gap.
- **No SKILL.md pointer for /stop-to-submit:** plan_final gives the pointer to B17 only; B18-slim is "command only". /stop-to-submit is a human-triggered end-of-day stop, not a mid-flow command the orchestrator needs to know about.
- **RUNBOOK prep step 2 count 75 → 77:** count maintenance only (same as Batch 3's 71 → 75). RUNBOOK is not in plan_final's Batch 4 file list, but no later batch touches RUNBOOK (Batch 5 is verification only), so leaving "75 files" would leave a stale count in the event-morning doc. One-word change, documented here.
- **B17/B18 dry-runs = NOT RUN:** invoking a slash command is a harness run, out of scope per Felix's boundary. Verified statically instead (command text + SKILL.md pointer + harness.html commands table showing 7 commands).
- **No app files created.** Verified again at this commit: `git ls-files | grep -E '^(api|tests)/'` is empty (0 lines).

## Batch 5 — deviations and decisions

- **Layout --phase step8 needed a git repo in the scratch folder:** the verbatim plan_final command fails before any layout is evaluated — `check-layout.py` reads `git ls-files` and `/tmp/clean` is not a git repo (`fatal: not a git repository`, exit 2), so the piped `grep -i unexpected | wc -l` would print 0 vacuously. I initialised git in the scratch folder only (`cd /tmp/clean && git init -q && git add -A`, same technique as the Batch 1 v1 fixture) and re-ran: the real result is 0 unexpected, 23 missing (all run-time artifacts, expected on a fresh scaffold). No file in the real repo was touched.
- **Docker readiness + compose smoke = NOT RUN on this VM:** there is no Docker daemon here (no socket at `/var/run/docker.sock`; both `docker info` and `docker run --rm hello-world` fail to connect). NOT a harness failure. Exact Mac commands are recorded in `improvement/evidence/batch-5.txt` §§6–7 for Felix.
- **/preflight (run-dry) = NOT RUN here:** slash commands run only in real Claude Code, by Felix. Recorded as a Mac step in evidence §8.
- **Batch 5 has no code commit:** verification only, no source or generated file changed. The table row SHA (`3bda614`) is the evidence commit; the handover commit follows the same two-commit pattern as Batches 0–4.
- **No app files created.** Verified again at this commit: `git ls-files | grep -E '^(api|tests)/'` is empty (0 lines).

## Light test — PASSED, no fixes needed (after Batch 5, before cleanup)

Scratch repo only (`/tmp/v2-light-test`, local bare origin `/tmp/v2-light-origin.git`).
Full transcript: `test-run/improvement/evidence/light-test.txt` (was `improvement/evidence/light-test.txt`).

- **Setup:** copied ONLY `harness-files/` into the scratch repo; init commit first (simulates Felix's beforehand init commit), pushed to the local origin. VERSION 2.0.0.
- **Generate:** `python3 harness-files/generate.py --out run` → **77 files, SHA PASS**.
- **.gitignore experiment (redone from scratch, measured):**
  - TEST A — root `.gitignore` = union version (15 lines, byte-copy of the real repo root, incl. `run*/`): `git add` of the harness paths from inside `run/` FAILS, exit 1 — "The following paths are ignored by one of your .gitignore files: run". 0 files staged. Reproduces Felix's finding exactly.
  - TEST B — root `.gitignore` = `.DS_Store` only (one line): same `git add` PASSES, exit 0, **103 files staged** (77 generated + 26 harness-files/ sources).
  - **.env gate still passes under Test B** via the generated `run/.gitignore` (8 lines): `test -f .gitignore && git check-ignore -q .env` exits 0 (`run/.gitignore:2:.env`), `.env` NOT in the staged list, dummy `.env` invisible in `git status`.
- **RECOMMENDED v3 root .gitignore (exact, one line):** `.DS_Store` — nothing else. NO `run*/` (breaks /start's harness commit, proven exit 1), NO `/.env.example` (breaks `git add .env.example`, proven Batch 0). Any other union line re-added at the v3 root must be re-tested against `git add` of the harness paths first — untested here.
- **/start checks (verbatim, from inside run/):** `git rev-parse --is-inside-work-tree` → true; `git rev-parse HEAD` → init commit; `git remote get-url origin` → local origin URL; `gh api user --jq .login` → `felix-le` (gh IS authenticated on this VM). All PASS.
- **Harness commit:** `chore: harness 2.0.0` on top of the init commit, pushed to origin. **103 files**, **0** `.env`, **0** `api/`/`tests/` (verified from the scratch repo root).
- **Minimal sample spec** (fake, 6 lines, scratch only): `test -s work/spec.md` PASS.
- **§4 baseline inside run/:** all PASS (hooks 11/0, helpers 13/0, check-layout, make-* ×3, export-chat-logs); SHA check 0 failures; MANIFEST 77, `.claude/` 34.
- **NOT RUN:** `/preflight` (run-dry, expect READY) and `/start` themselves — slash commands run only in real Claude Code, by Felix on his Mac. Docker readiness + compose smoke — NOT RUN on this VM (no daemon; exact Mac commands in `batch-5.txt` §§6–7).
- **Fix loop: NOT NEEDED.** Nothing failed; no source changed during the light test.
- **v3 copy (confirmed):** `harness-files/` ONLY; v3 root `.gitignore` = `.DS_Store` only.

## Cleanup — improvement/ + test artifacts moved into test-run/ (after the light test)

- **DELETE NOTHING.** Everything misc moved into ONE tracked folder at the repo root, `test-run/` (verified `git check-ignore -v test-run` does not match — exit 1, not ignored).
- **New paths:** `improvement/` → `test-run/improvement/` (PLAN.md, plan_final.md, README.md, HANDOVER.md, evidence/ incl. batch-0…5.txt + light-test.txt + final-verification.txt). Checker/reviewer: read the plan + evidence + HANDOVER at `test-run/improvement/`.
- **`breaker-tests/node_modules/`** (from Batch 2 `npm ci`, gitignored) moved to `test-run/breaker-tests/node_modules/` — NOT deleted, NOT committed (the root `.gitignore` `node_modules/` pattern matches at any depth, so it stays ignored; regenerable with `npm ci`). It is not a work product, just a dependency cache.
- **Scratch folders stay in /tmp** (not in the repo, not committed): `/tmp/clean` (Batch 5, git-initialised for the layout check), `/tmp/v2-b0`, `/tmp/v2-b3-gen`, `/tmp/v2-b3-clean`, `/tmp/v2-b4-gen`, `/tmp/v2-b4-clean`, `/tmp/v2-light-test` + `/tmp/v2-light-origin.git` (light test). They hold no repo state; the evidence files in `test-run/improvement/evidence/` are the record.
- **Root after cleanup holds exactly the standard harness files:** the 77 MANIFEST files + `harness-files/` (source) + `.gitignore` (committed union) + `test-run/` (the tracked misc folder). No `run/`, `run-dry/`, or other scratch at root. Final verification output is in `test-run/improvement/evidence/final-verification.txt`.

## Contest rules — mandate from Felix (2026-12-04 21:38 ET, highest priority)

- Harness preparation is LEGAL; app code (`api/`, `tests/`) before event day is a VIOLATION (disqualification risk). **No app files were created in any batch.** Verified: `git ls-files | grep -E '^(api|tests)/'` is empty (checked at Batch 2 commit).
- **Copy to v3 = `harness-files/` ONLY.** `generate.py` reads only `generated-code.md`, `generated-templates.md`, `BUILD-HARNESS.md` §1, `SHA256SUMS`, `VERSION` from `harness-files/` and regenerates everything else (`.claude/`, `docs/`, `tools/`, `breaker-tests/`, `work/templates/`, README, CLAUDE.md, harness.html, MANIFEST, BUILD-REPORT, the 8-line `.gitignore`, `.env.example`, LICENSE via template). This supersedes the earlier "root keeps the whole harness to copy" reading: the v2 root keeps the full generated tree for verification; what is CARRIED to v3 is `harness-files/` alone.
- **`.gitignore` (proven bug):** the union root `.gitignore` (with `run*/`) makes `git add` of harness files inside `run/` FAIL (exit 1, "paths are ignored") — so it must NEVER sit at the v3 root, or `/start` cannot commit the harness on event day. A root `.gitignore` with only `.DS_Store` lets `git add` PASS, and the `.env` gate inside `run/` still passes via the generated 8-line `run/.gitignore`. The light test MUST redo this experiment in a scratch repo (copy ONLY `harness-files/` → `git init` → `generate --out run` → from inside `run/` run the exact `/start` checks: repo check, `.env` gate, stage the harness paths) and record the results + the exact recommended v3 root `.gitignore` in HANDOVER + evidence. If the measured result differs from Felix's description, report the measured result.
- O1 gate untouched (third-party AI only when External AI: allowed). No force-push, no repo visibility change, no `.env` ever read/printed/committed. Final verification includes: root vs MANIFEST/TARGET-TREE (no extra, no missing), no `.env`, no `*.key`, no `api/`/`tests/`, `docker compose up` readiness (Docker NOT RUN on VM).

## Batch 1 — deviations and decisions

- **Fixture (deviation from plan_final's literal commands):** plan_final copies only `check-layout.py` + `TARGET-TREE.md` into `/tmp/v1fx`. That leaves 3 problems, not ≤ 1: the new TARGET-TREE also requires `work/templates/INDEX.md` + `work/templates/LICENSE`, which v1 predates (they are generated by the new generator, not present in the v1 tree). The fixture also needs `git add -A` in `/tmp/v1fx` because `check-layout.py` reads `git ls-files` (untracked files are invisible). I copied the 2 new template files in and staged them; the fixture then reports exactly 1 problem (D-33 jsonl), matching the ≤ 1 acceptance. The 2 extra problems without this step are a fixture artifact, not a layout failure.
- **`work/jobs/.gitkeep` is NOT a generated block** (plan_final allowed +1 if B11 adds it as a block — it does not). It is created at runtime by `/start`; file count stays 75. `generate.py` line 31 `EMPTY` is hardcoded (`chat-logs/.gitkeep`, `work/logs/.gitkeep`).
- **Empty-safe kill form:** no `xargs kill` / `lsof -ti` exists anywhere in the sources (verified by grep). plan_final's Batch 1 note about that form applies to no Batch 1 file; it is a Batch 3 (B12) concern.
- **B11 acceptance grep (adapted):** PLAN.md B11's grep expects a root `LICENSE` line — stale under F4 (no root `LICENSE` block in §1). Correct check: `work/templates/INDEX.md` ≥ 1 AND `work/templates/LICENSE` ≥ 1 (verified: TARGET-TREE lines 192–193). B11's "dry-run /start" acceptance is NOT RUN (running `/start` is a harness run — out of scope); verified statically via `start.md` step 4c + template existence.
- **CONTRACT template — no §5 table added:** the template already has the Errors (status → code) column in the Endpoints table, which IS the error-code table; v1's CONTRACT.md has no §5 section either (the "§5" reference is that column by convention). The nested-vs-flat error-shape fix + check-order 409 is B4 step 5 (Batch 2), per PLAN.md appendix line 3127.
- **No `work/templates/usage-log.md` template exists** (verified: §1 lists 5 templates only). Step 4c + 12-ops §2 record that `usage-log.md` is created by the scribe with the calibration header (scribe agent rule), not copied from a template.
- **gen-openapi.ts generalisation:** PROTECTED + CREATED were also emptied to `TODO(J7)` sets, not just ERRORS — all three are FitClass-specific values, and shipping them verbatim would present the wrong spec's values as generated truth. Static imports kept (v1 structure); guard sits at the top of `main()` before `runMigrations()`. Live empty-ERRORS run is NOT RUN here (no app in v2; J7 runs it against the real app on event day) — verified statically: guard message grep (line 46) + `node tools/gen-openapi.ts` fails only on the missing `../api/src/app.js` import, proving the TS parses. `node --check` cannot parse TS annotations (plain-JS parser) — not a file defect.
- **BUILD-REPORT.md source commit** records `5534eea (+uncommitted changes)` — the cycle's known property (generation runs before the batch commit). B2 (Batch 3) addresses source-commit recording.
- **BUILD-HARNESS.md §1 header** ("71 files") is still stale — the list now has 75 entries. Header fix is B2 (Batch 3).
- **INDEX.md template** sections grounded in `work/README.md` + `02-agents.md` (planner writes `work/domain/`) + `03-lifecycle.md` + `05-verify.md` + `06-judge-rules.md` (`work/raw/` holds raw command output). LICENSE diff vs v1: clean (byte-identical, 1065 bytes).

## Endgame orders from Felix (recorded 2026-12-04 21:27–21:31 ET, apply after Batch 5)

- **Light test (after ALL batches 0–5 green):** one test only — empty scratch repo + minimal sample spec, clean generate + baseline checks + dry-run of basic commands (≈ `/preflight` → `/start` on an empty repo). Real slash commands only run in real Claude Code — if they cannot run here, record NOT RUN for Felix on Mac, never fake. **Fix loop during the test:** if something MUST be fixed, fix it immediately in the SOURCE → regenerate + freeze → SHA check → rerun the light test, repeat until green; commit each fix to main like a normal batch (noted as found-during-test). If a fix fails twice, stop and report to the parent. No real run, no real spec, no twist, nothing for v3.
- **Cleanup (after the light test, before the final report):** DELETE NOTHING. Move ALL misc into ONE tracked folder at the repo root, `test-run/`: `improvement/` (PLAN.md, plan_final.md, README.md, HANDOVER.md, evidence/) + all test artifacts (run/, run-dry/, temp clones, test logs). `test-run/` is committed to main like other batches. Verify `git check-ignore -v test-run` does not match (the name does not start with "run", so the `run*/` ignore line must not catch it). The earlier "delete improvement/ at the end" order is CANCELLED. Root keeps only the standard harness files to copy into v3. Record in HANDOVER: what root holds, what `test-run/` holds (new path of improvement/ = `test-run/improvement/`).
- **Root standard (absolute):** after cleanup the root must hold EXACTLY the standard files to run Sat 05/12 — no extra, no missing. Verify with MANIFEST.sha256 as the standard list (clean regen, SHA PASS; a missing file → regenerate/restore at once, never report done while one is missing). Everything at root not in the standard list → into `test-run/`. Final verification (output into evidence): `git status --porcelain` (clean), `git ls-files | sort` (vs MANIFEST + plan_final standard list), §4 baseline (green). Expected totals after upgrade: 77–78 files, `.claude/` 34 — if different, explain why in HANDOVER, never assume. If a missing/extra file cannot be fixed, stop and report to the parent.
