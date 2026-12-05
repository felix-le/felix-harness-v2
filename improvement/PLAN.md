# Harness v2 Upgrade Plan — FINAL

> **Status:** FINAL merged plan. Assembled 2026-12-04 (Fri evening) from three
> independently written draft parts (A: context, B: work items, C: execution
> guide) plus two independent reviews (architecture; overall overview). Every
> MUST-FIX, SHOULD-FIX and NIT from both reviews is folded into this file;
> Appendix 2 lists each review finding and where it was applied.
>
> **Language:** English throughout — the agents that will execute this plan
> work in English. All evidence quoted is from English-language source files.
>
> **Target repo:** `felix-le/felix-harness-v2`, branch `main`, sole commit
> `5534eea "init"` (2026-12-04 17:15:51 -0500). The upgrade happens on
> Friday 2026-12-04 evening, before the hackathon on Saturday 2026-12-05,
> 10:00–19:00 ET, 214 King St W.
>
> **Reference repo (read-only, never edit):** `felix-le/felix-harness-v1`,
> branch `main`, HEAD `21b614a`, tag `submission` at `36cb103`. Its evidence
> lives in `reports/` (22 files, all English, every number traced to a source
> file + commit SHA — see `reports/README.md`).
>
> **How to use this file:** read Part A first (context + numbers), then work
> through Part B items in the order Part C gives, verifying each item as Part C
> §2 requires. If this file and a Part B item disagree on a file path or a
> command, stop and ask Felix (Part C §4). **Part A owns every v1/v2 number
> in this plan** — Parts B and C cite Part A rather than restating values;
> Appendix 3 is the canonical numbers box. A number that cannot be traced to
> Part A (or Appendix 3) is not trusted.
>
> **Read-only rule for the upgrade agents:** `felix-harness-v1` is the frozen
> reference repo. Never edit, push, or re-run anything in it. Read it only.

---

# Part A — Context & Baseline

## A1. Purpose, audience, timing

### A1.1 What this plan is for

This plan upgrades the **harness** (the maker/breaker agent system that builds
an app on event day) from version 2.0.0 — as tested in the v1 rehearsal run —
to a fixed version ready for the real hackathon. It fixes the defects the v1
test run exposed, restores files that are missing from the v2 repo, and folds
in the contingency plans Felix ordered during the v1 run.

### A1.2 Who uses this plan

- **Felix Le** (repo owner, "Felix" in the sources) — approves the plan,
  answers organizer questions, and runs the event day.
- **Upgrade agents** (other AIs, not the agents that ran v1) — execute Part B
  work items against `felix-harness-v2`, following Part C.
- **Reviewer agents** (one architecture reviewer, one overall-overview
  reviewer) — checked the draft plan; their findings are applied here
  (Appendix 2).

### A1.3 When this plan applies — and when it does NOT

- **Applies:** before the hackathon, **Saturday 2026-12-05, 10:00–19:00 ET**,
  at 214 King St W (see `harness-files/00-event.md` in v2). All upgrade work
  happens on **Friday 2026-12-04 evening**, before the event.
- **Does NOT apply to the event day itself.** This plan never runs `/start`,
  never runs jobs J1–J7, never opens gates, never writes app code. The event
  day follows the harness's own runbook (`harness-files/RUNBOOK.md`) once the
  upgrade is done.
- **Does NOT apply to v1.** v1 is evidence only. Its HEAD is `21b614a`
  ("docs: additional.md — README outline block, HTML as GitHub Pages, merge
  HARNESS docs"); its submission tag is `submission` at `36cb103`.

### A1.4 The one-sentence summary for a stranger

> v1 proved the harness can drive a full app build to submission in 105
> minutes of job time, but the test exposed 10 harness defects, 4 layout
> failures, and a v2 repo that is missing its entire executable `.claude/`
> layer; this plan fixes all of that before Saturday, without changing the
> harness's design, rules, or stack.

---

## A2. Evidence baseline: the v1 test run

Everything in this section is a **fact from the v1 run**, not a claim. Each
number carries its trace: source file + commit SHA in
`felix-le/felix-harness-v1` (branch `main`, HEAD `21b614a`). **Part A is the
single owner of every v1/v2 number in this plan** — if Parts B or C state a
number differently, Part A wins and the discrepancy must be fixed in B/C, not
in A. (This rule exists because the draft's number errors propagated through
repetition; see Appendix 2, overview N4.)

### A2.1 What the v1 run was

| Fact | Value | Source |
|---|---|---|
| Repo | `felix-le/felix-harness-v1`, `main` | — |
| Run date | Fri 2026-12-04, 17:17 → ~20:10 ET | `docs/FINAL-REPORT.md` §6; `docs/TIMELINE.md` |
| Run mode | **Simulation** on a Muse VM. Agents were role-played, not real Claude Code. No Docker containers could run; native run (local PostgreSQL 16 + Node 24) was approved by Felix (option 1) | `docs/FINAL-REPORT.md` §5.2; `reports/preflight.md` |
| Harness under test | `felix-le/antler-medina-harness`, branch `harness/layout-v2`, version 2.0.0 | `docs/FINAL-REPORT.md` header; `harness-files/VERSION` = `2.0.0` |
| Spec | **Rehearsal spec, NOT the real exam spec.** FitClass Booking API: register/login, view gym classes, book, manage bookings. SHA-256 `4d7074e1d3f37449632ffd4e917a4ec8f5c33a35d3b690445ae17cade4f3ef99` | `work/spec.md` (v1); `docs/FINAL-REPORT.md` header |
| Twist (received 18:56 ET, after base spec was green) | (1) Waitlist: `POST /classes/:id/waitlist`, `GET`, `DELETE`, auto-promotion on cancel. (2) 60-min cancellation window: cancel only up to 60 min before `starts_at`, else `409 CANCELLATION_CLOSED` | `docs/TWIST-LOG.md`; `reports/TWIST-LOG.md`; `work/twist-delta-1.md` |
| Stack of the built app | Fastify 5 + TypeScript + PostgreSQL 16, JWT HS256 (24 h), argon2id, `pg` pool 20, port 8080 | `package.json` (v1); `docs/FINAL-REPORT.md` |

**Do not mistake simulation limits for harness defects.** Token/cost accounting
is `n/a` in this run (no Claude Code usage API). `docker compose up`,
clean-clone compose check, and `manual/db-stop.test.ts` were never run here.
Chat-log export was manual (no `~/.claude/projects` on the VM). These are
recorded in `docs/FINAL-REPORT.md` §5.2 and `reports/README.md`
("Known limitations") — they will not occur the same way on the event machine
(Felix's Mac).

### A2.2 Headline numbers (with trace)

| Number | Value | Trace (file + commit) |
|---|---|---|
| Total **job time** | **105 minutes** | `docs/FINAL-REPORT.md` §6; `reports/README.md` ("Job runtimes") |
| Total **wall clock** | **~173 minutes** (17:17 → ~20:10 ET) | Same §6. The 68-minute gap is status reports to Felix, his replies/questions, and the close-out tail — not job time |
| G1 design gate | **PASS**, 1 challenge, 0 escalations | `work/gates/gate-G1.md`, commit `9837147` |
| G2 twist gate | **PASS**, 0 escalations | `work/gates/gate-G2.md`, commit `25e886b` |
| G3 submit gate | **SUBMIT** (with layout exceptions D-29/D-30/D-32/D-33 documented) | `work/gates/gate-G3.md`; tag `submission` = `36cb103` |
| Maker suite | **62/62 green** (final re-run on submit head `88016bc`) | `work/raw/g3-final-maker.txt`; also 62/62 pre-G3 on `ab84ba0` (`work/raw/g3pre-maker.txt`) |
| Base spec close | **46/46 green** | Fix F1 section of `work/logs/20261204-1719_2.0.0_s1.md`, commit `60c74a8` |
| Load suite | **5/5 green** | `work/raw/g3-load.txt` + `work/raw/g3-load-argon2.txt` (load tests written at G3) |
| Sustained load | 20 RPS × 60 s: p50 4.1 ms, **p95 6.9 ms**, max 24.0 ms, 0×5xx | `work/raw/g3-load.txt`; `docs/CAPACITY.md` §4 |
| Spike load | 50 RPS × 10 s: p50 3.2 ms, **p95 5.5 ms**, max 12.8 ms, 0×5xx | Same |
| Race | **1×201 + 49×409 `CLASS_FULL`**, drain 269 ms, hot-row hold h = 5.39 ms/write (end-to-end; 10× the 0.5 ms DB-only assumption — D-31), `confirmed_count` 1, 0×5xx | Same; `docs/DECISIONS.md` D-31 |
| Argon2 | Register 4.9–5.0 hashes/s (100/100); login 4.7–5.0 hashes/s (82–83/100, rest 503 pool-wait or 401 — never 500). Hypothesis "≥ 5 hashes/s" was marginal, within noise — not a spec requirement | Same; `docs/CAPACITY.md` §4 |
| Framework kit (step 7) | **11 passed / 6 failed** (17 tests, DB `app_step7b`, commit `78fe028`) | `work/raw/step7-kit-run1.txt`, `step7-kit-run2.txt`; `work/breaks/break-step7.md` |
| Layout check `--phase submit` | **FAIL — 47 problems, 4 root causes** (see §A2.4) | `work/raw/g3-layout-submit-final.txt`; `work/gates/gate-G3.md` |
| Jobs | 11 jobs (10× T1, 1× T2, 0× T3); 11 breaker rounds (one per job) + step-7 full break; 0 escalations; 1 timebox overrun (J7, +1 min) | `docs/FINAL-REPORT.md` §6; `docs/METRICS.md` |

### A2.3 Job runtimes (actual, ET — from `docs/FINAL-REPORT.md` §6)

Sources: `work/logs/20261204-1719_2.0.0_s1.md`, `docs/TIMELINE.md`,
`docs/METRICS.md`, `git log` commit timestamps (UTC converted to ET, −5 h).

| Job | Start | End | Min |
|---|---|---|---|
| Preflight | 17:17 | 17:18 | 1 |
| G1 design gate | 17:21 | 17:28 | 7 |
| J1 scaffold (T1) | 17:29 | 17:34 | 5 |
| J2 auth (T1) | 17:34 | 17:38 | 4 |
| J3 classes (T1) | 17:38 | 17:41 | 3 |
| J4 book (T1) | 17:48 | 17:52 | 4 |
| J5 bookings (T1) | 17:56 | 18:00 | 4 |
| J6 framework/edge (T1) | 18:09 | 18:15 | 6 |
| J7 openapi + docs (T2) | 18:24 | 18:35 | 11 |
| Fix F1 cancelled_at | 18:35 | 18:40 | 5 |
| G2 twist gate (delta + review + gate) | 18:56 | 19:03 | 7 |
| TW1 waitlist (T1) | 19:03 | 19:08 | 5 |
| TW2 cancel window + promotion (T1) | 19:08 | 19:14 | 6 |
| Twist records | 19:14 | 19:16 | 2 |
| Fix D-24 PROFILE dup | 19:19 | 19:20 | 1 |
| Step 7 full break | 19:22 | 19:24 | 2 |
| Step 8 docs | 19:28 | 19:42 | 14 |
| G3 submit gate | 19:44 | 20:02 | 18 |
| **Total job time (incl. G3)** | | | **105** |

Why this matters for the upgrade: the build itself is fast (J1–J7 = 37 min).
The expensive parts are the gates (G1+G2+G3 = 32 min) and docs (step 8 =
14 min). Any upgrade that adds gate/doc burden must pay for it out of the
~7-hour event day (10:45–19:00 build window); any upgrade that removes a
manual step or a re-run saves wall-clock time, which is the scarce resource
(the 68-minute gap above is all human waiting).

### A2.4 What failed in v1 — and what it means

**Layout check FAIL (47 problems, 4 root causes — all harness/template or
simulation-only, NOT app defects):**

| Root cause | Problems | Meaning |
|---|---|---|
| D-29: `tools/gen-openapi.ts` not in TARGET-TREE tools allow-list | 1 | Template staleness |
| D-30: `reports/` folder (created on Felix's order at 18:35) not in root allow-list | **44 of 47** (22× "unexpected top-level entry: reports" + 22× "unexpected file: reports/*") | Explicit user order vs. stale allow-list |
| D-32: `docs/FINAL-REPORT.md` not in docs allow-list | 1 | Template staleness |
| D-33: `chat-logs/**/*.jsonl` group missing | 1 | Simulation-only: no real Claude Code, so no `.jsonl` files exist |

44 + 1 + 1 + 1 = 47. Do not confuse the two phases: at the **g3 phase** the
count was 42 problems (40 of them `reports/` — the folder held 20 files at
that point); at the **submit phase** it is 47 problems (44 of them `reports/`
— two more files, `gate-G3.md` + `METRICS.md` copies, joined `reports/` before
the submit re-run, 20 → 22 files). Part B B13's acceptance test uses the
submit-phase numbers (47 → 3).

**Framework kit 11/17 — all 6 failures are harness-side:**

| Failure | Count | Meaning |
|---|---|---|
| Malformed uuid → kit expects 404, app returns 400 (spec mandates 400) | 4 tests | Harness error D-21/D-23. Kit hard-codes 404. SPEC wins, app correct |
| Contention probe 503s on pool-wait during token setup | 1 test | Harness error D-25. Probe design flaw, not an app defect |
| NUL-byte test timeout flake (passes in 492 ms in isolation) | 1 test | Harness error D-26. Timing flake at the 10 s vitest timeout |

**Real app defects found and fixed (0 open at submit):**

| Defect | Fix commit | Found by |
|---|---|---|
| F1: `cancelled_at` missing (spec §2/§4.8; migration 004 had no column) | `60c74a8` (new migration 005; 004 untouched) | Doc review, J7 |
| X15: `text/plain` body → 400 instead of 415 (Fastify 5 parses unknown types as raw string) | `e06f3f5` | J6 edge tests |
| D-24: duplicate `PROFILE` in `breaker-tests/routes.ts` — kit files could never even be collected by vitest before the fix; the J1 "18 failed" line was a collection error, not test failures | `78fe028` | Breaker, twist records |
| D-28: docs said `201 {booking}`, app returns the booking flat | `0a55d37` (docs only) | Doc review, step 8 |

### A2.5 The 10 harness errors to fix (from `docs/FINAL-REPORT.md` §5.1)

These are the core input to Part B. Each is a proven defect in the harness
itself (not in the app, not simulation-only):

1. **Preflight never runs a container (check 1).** `docker info` version
   PASSes while no container can start (overlay/vfs/privileged/seccomp all
   fail; runc `setns: operation not permitted`). Preflight must add a real
   run check (`docker run --rm hello-world` or equivalent). After the 19:10
   VM service restart wiped the data directory, a **DB re-provision step**
   is also needed (run state lives in git; the DB does not survive a restart).
2. **Kit assumes 404 for malformed uuids; the spec says 400 (D-21/D-23).**
   Fix: kit reads the expected status for malformed ids from
   PROFILE/CONTRACT instead of hard-coding 404.
3. **Kit PROFILE forces an auth-required idRoute (D-21).** Fix: kit uses any
   id route and skips the token cases when none is auth-required.
4. **Duplicate `PROFILE` in generated `breaker-tests/routes.ts` (D-24).**
   Fix: generator emits exactly one PROFILE; add a collection smoke check —
   its single home is BUILD-HARNESS §3 check 13 (Part B B6), invoked at
   generation time and again at J1 after PROFILE is filled.
5. **Contention probe design (D-25).** The probe calls `getToken()` per
   parallel write (50 fresh argon2 register+login in parallel) and 503s on
   pool-wait during setup. Fix: pre-create tokens once, then run the
   contended writes.
6. **NUL-byte test timeout (D-26).** Fix: raise the timeout for that test,
   or run it before the contention test.
7. **Combined-run substring match (D-27).** `npx vitest run tests/`
   substring-matches `breaker-tests/`, so a bare run also picks up the kit +
   `manual/db-stop.test.ts` (forbidden combined run happened once at step 7:
   80 tests, 7 failed). Fix: docs name the exact commands, or configs
   exclude each other's directories.
8. **TARGET-TREE omits `tools/gen-openapi.ts` (D-29).** Fix: one
   `R tools/gen-openapi.ts` line in the harness repo.
9. **Layout files created too late.** `work/checks.md`, `work/jobs/*.md`,
   `work/INDEX.md`, `work/usage-log.md`, `LICENSE` did not exist until
   step 8. Fix: create them at `/start` (even empty), not at step 8.
10. **Leftover-server EADDRINUSE.** A fix-job server outlived its `kill`
    (only the tsx wrapper died) and kept port 8080; all kit runs up to
    step 7 actually hit that leftover server. Fix: kill the *listening* node
    PID (via `ss -ltnp`), never just the wrapper; add a pre-run port check
    to the breaker workflow.

### A2.6 Felix's orders from the v1 run that are still open (input to Part B)

From `reports/additional.md` (ordered 19:14 ET, 19:15 ET, 20:16 ET Fri
2026-12-04) — these are **orders, not suggestions**:

- **Remaining-time updates after each step.** After every step, one line
  (`"4h until done"`). Uses fixed event-day times + actual time spent; an
  overrun is stated plainly, never silently absorbed.
- **`/speedup`.** Felix types `/speedup` → Claude asks **once** to confirm →
  on confirmation, cuts non-essentials / reduces later steps. **What to cut
  is decided by the AI at runtime** (Felix, 19:15 ET) — there is no fixed
  protected list. Priority order: never cut spec acceptance criteria, any
  gate verdict, the final green commit, or the push; cut first second
  doc-review rounds, extra doc polish, walkthrough re-runs, load-test
  repetitions beyond the first green run; cut next the architect review on
  later gates (keep G1's), the security-breaker on T2/T3 jobs, the full-break
  second run; cut last twist jobs (never cut a started twist job halfway).
  After cutting, one line states what was cut + the new expected finish time.
- **`/stop-to-submit`.** Pause all build work immediately; build an HTML
  report (done vs. not-done, last green commit, test counts, open defects);
  commit everything; push to GitHub; report back in one line. Never starts
  new work; a half-finished job is left uncommitted and listed as NOT DONE.
- **README "Built by" block** — written as an **outline** (bulleted list),
  not one continuous sentence — linking the overview pages
  (`docs/HARNESS-OVERVIEW.md`, `harness.html`, `beginning.html`,
  `docs/agents.html`, `docs/flow.html`) and the details page
  (`docs/HARNESS.md`).
- **All HTML links must open as rendered GitHub Pages**, not the raw file
  view on GitHub.
- **Merge the two duplicate harness docs into one canonical file:
  `docs/HARNESS.md`.** `docs/HARNESS-OVERVIEW.md` merges into it, then is
  removed. Cut duplicates, update what changed, delete what is outdated.
  (Commit `21b614a` on v1 did only the additional.md/README-outline part of
  this order; the merge itself is still undone.)
- **Contingency plans belong in `harness.html`** so the judges see them
  (`reports/additional.md` header; `docs/FINAL-REPORT.md` §8 item 6) — see
  Part B B25.

### A2.7 Known quirks in the v1 record (do not copy them into v2)

- `README.md` "Live status" still says last green commit `ab84ba0` and
  "Step 8 docs round 1 done" — **stale** vs. `STATUS.md` (`88016bc`, G3
  SUBMIT). Its "How this was built" table still says "(pending)" on the G3 row.
- `ending.html` says "no submission tag" although the tag `submission`
  (`36cb103`) exists — it was generated before the tag.
- `docs/HARNESS.md` §4b lists 10 defects, while METRICS once said 2 and was
  corrected to 3 (finding 4, step-8 doc-review).
- `work/checks.md` did not exist before step 7 (created only at step 7);
  its db-stop row carries Exit "—" (deliberate exception).
- Gemini: model `gemini-2.5-flash` `generateContent` returns 404; must use
  `gemini-flash-latest` (D-N6). First Gemini call at G2 timed out at 120 s
  on the network; retry succeeded.
- Session 1 (16:52–17:14) is **dropped work** (harness-repo edits: README →
  `00-introduction.md`, removing event content). Felix cancelled it. **Do not
  revive it** unless Felix orders so.

---

## A3. Current state of v2 (the upgrade target)

Repo: `felix-le/felix-harness-v2`, branch `main`.

### A3.1 Identity (verified by `git log` / `git ls-tree`)

- **Exactly one commit:** `5534eea "init"` — author Viet Anh Le,
  2026-12-04 17:15:51 -0500. 75 files, 14,758 lines added, 0 deleted.
  Working tree clean.
- **Harness version:** `2.0.0` (`harness-files/VERSION` contains `2.0.0`).
- **Total size:** ~1.6 MB.

### A3.2 What IS present (75 files)

| Group | Contents |
|---|---|
| Root (5 files) | `README.md` (7,269 B — template, placeholders like `<App name>`, `<201/200>`, empty API table; filled at step 8), `CLAUDE.md` (5,627 B — the 13 orchestrator hard rules), `BUILD-REPORT.md` (398 B), `MANIFEST.sha256` (6,623 B, 72 lines), `harness.html` (20,297 B, static overview) |
| `harness-files/` (32 files, ~500 KB) | The **complete source of the harness**: `00-event.md` … `16-progress-display.md`, `cards/C1–C4` + `cards/INDEX.md`, `generate.py` (239 lines, stdlib-only), `generated-code.md` (241,339 B — byte-exact source of every non-md file), `generated-templates.md` (190,501 B — verbatim source of every md file), `SHA256SUMS` (6,623 B), `TARGET-TREE.md` (7,478 B — single source of truth for the submission layout), `QUESTIONS.md` (Part A: 7 organizer questions O1–O7; Part B: 16 spec-override traps Q1–Q16), `RUNBOOK.md` (6,574 B — the one page Felix opens on event day), `BUILD-HARNESS.md` (14,963 B — authoritative generator spec), `INDEX.md`, `VERSION` |
| `docs/` (13 files) | `HARNESS-OVERVIEW.md` (13,755 B), `HARNESS.md` (6,031 B — judge-facing, §4b defects table still empty), `CAPACITY.md` (7,225 B — full template, **all value cells empty**), `CONTRACT.md` (420 B — frame only), `DECISIONS.md` (456 B — frame only), `BEYOND-SPEC.md`, `TRACEABILITY.md`, `TWIST-LOG.md`, `TIMELINE.md`, `METRICS.md` (templates, empty), `agents.html` (45,223 B), `flow.html` (29,128 B), `adr/0000-template.md` |
| `breaker-tests/` (8 files) | `framework.test.ts`, `helpers.ts`, `routes.ts` (**`PROFILE = null`** — the job-1 test-breaker must fill it from CONTRACT on event day), `helpers.selftest.ts`, `manual/db-stop.test.ts`, `package.json`, `package-lock.json`, `vitest.config.ts` |
| `tools/` (9 files) | `make-harness-page.py` (91,519 B), `export-chat-logs.py`, `check-layout.py`, `make-ending.py`, `usage-report.py`, `make-beginning.py`, `muse-review.sh`, `gemini-review.sh`, `muse-prompt.md` |
| `work/` (7 files — frames only) | `README.md`, `templates/STATUS.md`, `templates/job.md`, `templates/checks.md`, `templates/break.md`, `templates/decision-card.md`, `logs/.gitkeep` |
| `chat-logs/` | `.gitkeep` only (empty; real export happens at end of event day) |

### A3.3 What is missing BY DESIGN (created on event day — not a defect)

- The entire app: `api/`, `tests/`, `Dockerfile`, `docker-compose.yml`,
  `package.json`, `tsconfig.json`, `vitest.config.ts`, `LICENSE` (maker
  writes these in job J1 from the scaffold recipe in
  `harness-files/08-stack-scaffold.md` §4b — the recipe is md only, by
  decision 30/11 kept 02/12, because the organizers had not answered whether
  a code template is allowed).
- `beginning.html` (generated at `/preflight`), `ending.html` (generated at
  G3), `docs/openapi.json` (generated at G3).
- All run records: `work/STATUS.md`, `spec.md`, `requirements.md`,
  `plan.md`, `checks.md`, `usage-log.md`, `INDEX.md`, `domain/`, `jobs/`,
  `gates/`, `reviews/`, `breaks/`, `raw/`, real chat logs.
- Optional: `docs/landing.html` (only if Felix agrees at step 8),
  `kit/debate.md` (optional prep-only).

### A3.4 What is missing ABNORMALLY — the single most serious v2 problem

**The `.claude/` directory does not exist at all in the committed tree,
and neither do three root dotfiles.**

Verified directly (not inferred): `git ls-tree -r --name-only HEAD | grep -c
'^\.claude/'` returns **0**; `git ls-tree -r --name-only HEAD | grep -E
'^\.(gitignore|dockerignore|env\.example)$'` returns **nothing**.

| Missing | Expected (per MANIFEST.sha256 / TARGET-TREE / CLAUDE.md) |
|---|---|
| `.claude/` — **all 32 files** | 10 agent files, 5 command files (`/start`, `/twist`, `/preflight`, `/resume-flow`, `/flow-status`), 3 hooks (`guard-breaker-tests.py`, `compact-handoff.py`, `selftest.sh`), `settings.json`, 8 skill files under `.claude/skills/flow/`, 5 card files — 10+5+3+1+8+5 = **32** (28 `.md` files + 4 non-md files: the 3 hooks + `settings.json`) |
| `.gitignore` | Listed in MANIFEST with a hash |
| `.dockerignore` | Listed in MANIFEST with a hash |
| `.env.example` | Listed in MANIFEST with a hash |

Total missing: **35 files** (32 under `.claude/` + 3 dotfiles). A diagnostic
run during review confirms the rest of the tree is intact: every file that is
present hashes correctly against MANIFEST (0 mismatches) — the committed tree
is missing exactly those 35 files, nothing is corrupted.

**Consequence:** as committed, the harness **cannot run**. `/start`,
`/preflight`, the hooks, and the flow skill all live in `.claude/`. There is
no way to start the event-day flow from this tree. The missing `.gitignore`
is a live risk on its own: without it, a `.env` file can be committed by
accident.

**The recovery source is intact.** Every missing file still exists as a
fenced block inside `harness-files/generated-code.md` (non-md files) and
`harness-files/generated-templates.md` (md files). The correct recovery path
is the designed one: run `python3 harness-files/generate.py --out run`
(never generate into the repo root), then verify SHA-256 against
`harness-files/SHA256SUMS` / `MANIFEST.sha256`, then run the checks listed in
BUILD-REPORT (`bash .claude/hooks/selftest.sh` expecting 11/11,
`node breaker-tests/helpers.selftest.ts` expecting 13/13,
`make-beginning.py --check`, `make-ending.py --check`). Part B must include
a work item for this recovery **and** for finding out why the `init` commit
dropped these files (check the actual generate/copy invocation; do not guess).

### A3.5 The BUILD-REPORT contradiction — stated plainly

`BUILD-REPORT.md` says:

> Generated: 2026-12-04T16:56:07-05:00 · From: harness-files commit
> `8d2504a` · Version: 2.0.0 · Files: 72 · SHA check vs
> `harness-files/SHA256SUMS`: PASS

That statement is **true of the generate output at generation time** and
**false as a claim about the committed repo**. The committed tree has 75
files but lacks exactly the `.claude/*` + 3 dotfiles that `MANIFEST.sha256`
(72 lines — byte-identical in its first lines to `harness-files/SHA256SUMS`)
hashes. In other words: the SHA check passed for a `run/` output folder that
was never fully copied into the commit. **No agent working from this plan
may treat "SHA PASS" in BUILD-REPORT as proof that v2 is complete.** Part B
must re-run the SHA verification against the committed tree after recovery,
and Part C must make that check a merge gate: no upgrade work is "done"
until the tree hashes match the manifest.

---

## A4. Foundational principles (unchanged by this upgrade)

These come from `CLAUDE.md` (v1/v2, identical file, SHA
`59527f2854590801bdbc75ef8d3270f78748524e`) and `docs/HARNESS.md`. The upgrade
**fixes implementation defects; it does not change these rules.** If a work
item in Part B appears to conflict with a rule below, the rule wins and the
work item must be re-scoped — do not silently "fix" the rule.

1. **Spec wins.** The spec (and later the twist) beats every core default.
   This is JUDGE-RULES priority #1. The kit must read expected behaviour
   from CONTRACT/PROFILE, never hard-code it (§A2.5 items 2–3 are violations
   of this principle in code form).
2. **Evidence tiers: `ran` / `read` / `hypothesis`.** Every check is a row in
   `work/checks.md` with its command, exit code, and tier. A claim without a
   `ran` row is not evidence. Raw logs live in `work/raw/`; `work/` and
   `work/logs/` are kept unedited as the record.
3. **Makers make, breakers break, judge approves.** No agent grades its own
   work. Makers never test their own output; breakers never read why the
   code was built that way; the architect advises only (the judge never
   reads the architect's review); the judge decides gates from fixed written
   rules and escalates at most 3 lines per gate to the human.
4. **`main` is always green.** One job = one branch `job/J<n>-<slug>` + its
   own worktree (+ own DB `app_j<n>`, own port `808<n>` in native runs).
   Squash-merge only when the breaker passes. RED → GREEN → new failures
   only → commit.
5. **The orchestrator never edits app code.** (Written rule only — no hook
   enforces it. Do not weaken it.)
6. **Contract changes only at gates.** Each change gets a DECISIONS or
   TWIST-LOG row.
7. **Only breaker agents write `breaker-tests/`** (PreToolUse hook
   `guard-breaker-tests.py`; proven 11/11 by `selftest.sh` and by end-to-end
   runs with real subagents 30/11–01/12). Known limit, stated honestly: the
   hook guards Write/Edit tools only; a shell redirect can still write there.
8. **Numbers are integers; money is cents (BIGINT).** No floats for money or
   counts. Time comes from `date`, never from the model's clock.
9. **No reading `.env`; no force push; no `rm -rf`.** Deny rules in
   `.claude/settings.json`; `.env` in `.gitignore`; `/start` stops if `.env`
   is staged. No agent edits `.claude/settings.json` or `.claude/hooks/`.
10. **No new packages without approval; parameterised SQL only; atomic
    contention** (conditional write / row lock, never read-then-write).
11. **Guard proof:** for jobs touching auth, ownership, balances, or
    concurrency, the breaker breaks the protected code in a temporary copy
    and confirms the test fails.
12. **Stack is fixed** (decision 30/11, kept 02/12): Fastify (TS) +
    PostgreSQL 16 + `pg` + SQL migrations (no ORM), TypeBox (coerceTypes
    off), argon2 + `@fastify/jwt` HS256, Vitest. See
    `harness-files/08-stack-scaffold.md`. The Dockerfile/compose/skeleton
    ship as a **recipe in md only**, not as runnable files, because the
    organizers had not answered whether a code template is allowed.
13. **External AI is off by default.** The architect may use an outside
    model (Muse/Gemini) only if the organizers allow it (QUESTIONS.md Part A
    O1). Gemini via the connector, `gemini-flash-latest` (not
    `gemini-2.5-flash`, which 404s — D-N6).

---

## A5. Goals and non-goals of this upgrade

### A5.1 Goals (outcomes — the "what", not the "how"; the "how" is Part B)

- **G1.** v2 is **runnable**: `.claude/` (32 files) + the 3 dotfiles are
  restored from the generator, SHA-verified against the manifest, and the
  BUILD-REPORT checks (`selftest.sh` 11/11, helpers selftest 13/13,
  `--check` × 3) all pass on the committed tree.
- **G2.** All **10 harness errors** from §A2.5 are fixed in the harness
  source (`harness-files/` + generated output), each with a proving test or
  a documented check — not fixed by editing the generated output alone
  (the generator is the source of truth; a fix that is not in
  `harness-files/` will be lost at the next regenerate).
- **G3.** All **4 layout root causes** (D-29, D-30, D-32, D-33) are fixed so
  that `tools/check-layout.py --phase submit` passes with 0 problems on a
  submission-shaped fixture tree (the v1 tree with the fixes applied, or the
  Part C Phase 6 dry-run tree), and so that on the bare v2 scaffold tree the
  check lists **only** the documented expected-missing event-day files and
  **zero** unexpected files (see Part C §C2.4 for the per-tree definition).
- **G4.** Felix's **open orders** from §A2.6 are implemented: remaining-time
  updates, `/speedup`, `/stop-to-submit`, contingency section in
  `harness.html`, README "Built by" outline block, GitHub Pages links for
  all HTML, and the single canonical `docs/HARNESS.md`.
- **G5.** The upgrade is **provable**: every fix cites its v1 evidence
  (decision id, raw log, commit), every fix is re-verified by running the
  relevant check (not by reading the diff), and the final tree passes the
  same gates a fresh generate would pass (SHA check, selftests, layout
  check per the per-tree definition in Part C §C2.4).
- **G6.** The **event-day runbook stays usable by Felix alone**: one page,
  no new manual steps added without removing an old one, no new jargon
  without a glossary entry.

### A5.2 Non-goals (explicitly OUT of scope — do not do these)

- **NG1. Do not write the event-day app.** No `api/`, no `tests/`, no
  Dockerfile/compose as runnable files. The app is written on event day by
  the harness itself.
- **NG2. Do not run the event-day flow.** No `/start`, no jobs, no gates, no
  twist simulation as part of this upgrade. A dry-run of preflight on a
  scratch repo is allowed only if Part C explicitly permits it, and it must
  not touch `main` of v2.
- **NG3. Do not touch v1.** `felix-harness-v1` is frozen evidence. No edits,
  no pushes, no re-runs.
- **NG4. Do not change the rehearsal spec or invent a new spec.** The v1
  spec was a rehearsal spec; the real spec arrives on event day.
- **NG5. Do not change the harness design, agent roster, gate structure,
  job tiers, or stack.** Fix defects inside the design; do not redesign.
- **NG6. Do not answer the organizer questions (QUESTIONS.md Part A,
  O1–O7).** Those need the organizers' answers (third-party AI? CORS?
  frontend? how is the submission run? twist timing/format? when does the
  repo go public? internet/external API?). If an answer arrives during the
  upgrade, record it in QUESTIONS.md and apply only the part Felix confirms.
- **NG7. Do not spend money.** No paid services, no paid exams, no paid API
  keys. (The official Cloud Digital Leader exam, $99 USD + tax, is a
  separate matter and is not part of this plan.)
- **NG8. Do not revive dropped work.** Session 1 of the v1 run (16:52–17:14,
  harness-repo edits) was cancelled by Felix. Do not revive it.
- **NG9. Do not "fix" the simulation-only limits by pretending they were
  harness defects.** Docker-not-running-on-the-VM, no real Claude Code, and
  manual chat-log export are properties of the rehearsal environment, not of
  the harness. Record them as known limits; fix only what is fixable in the
  harness (e.g. the preflight real-container check, the DB re-provision step).

### A5.3 Success criteria (how Felix knows the upgrade is done)

1. `git ls-tree` on v2 `main` shows `.claude/` (32 files) + `.gitignore` +
   `.dockerignore` + `.env.example` (35 restored files in total), and
   `sha256sum -c MANIFEST.sha256` passes on the committed tree.
2. `bash .claude/hooks/selftest.sh` → 11/11; helpers selftest → 13/13;
   `make-beginning.py --check`, `make-ending.py --check`,
   `make-harness-page.py --check` → PASS.
3. Layout: `--phase submit` passes with 0 problems on a submission-shaped
   fixture tree (v1 tree with the fixes applied, or the Phase 6 dry-run
   tree); on the bare v2 scaffold tree the layout run lists **only** the
   documented expected-missing event-day files (Part C §C2.4) and **zero**
   unexpected files. No silent exceptions anywhere.
4. Each of the 10 §A2.5 items has a fix commit + a proving check named in
   Part B and ticked off in Part C.
5. `docs/HARNESS.md` is the single canonical harness doc;
   `docs/HARNESS-OVERVIEW.md` no longer exists; README's "Built by" block
   is an outline and every HTML link points at a GitHub Pages URL.
6. A fresh `generate.py --out run` from the upgraded `harness-files/`
   reproduces the committed tree (SHA match) — i.e. no fix lives only in
   generated output. Post-upgrade counts: BUILD-HARNESS §1 lists **78**
   files, MANIFEST has **78** lines, `.claude/` has **34** files (32 + the
   two new command files from B17/B18).

---

## A6. Glossary (for an AI that has never seen this harness)

| Term | Meaning |
|---|---|
| Harness | The pre-prepared agent system (agents, commands, hooks, skills, breaker kit, tools, docs) that builds the app on event day. Version 2.0.0. Lives in `felix-le/antler-medina-harness` (source) and is generated into the event repo (`felix-harness-v2`). |
| Maker | An agent that writes app code for exactly one job, then stops. A fresh maker per job. |
| Breaker (test-breaker / security-breaker) | An agent that black-box tests the running app and writes break reports. Only breakers write `breaker-tests/`. |
| Judge | An agent that approves or denies a gate by fixed written rules, reading options without the reasoning column. |
| Architect | An agent that reviews the plan/delta and advises only; the judge never reads its review. |
| Orchestrator | The main session that coordinates everything, writes `work/STATUS.md`, and never edits app code. |
| Gate (G1 / G2 / G3) | Judge decisions: G1 design, G2 twist, G3 submission. SUBMIT / PASS / DENIED. |
| Job (J1–J7, TW1–TW2) | One unit of build work. Tier T1 = 25 min, T2 = 10 min, T3 = 10 min (batchable). Each job has its own branch, worktree, DB, and port. |
| Twist | A mid-day spec change from the organizers (in v1: waitlist + 60-min cancel window). Handled at G2; only affected parts are rebuilt. |
| Domain pack | Three files the planner writes at G1: `contract-decisions.md` (D1…), `invariants.md` (I1… with check SQL + proving test), `attack-cases.md` (X1…). |
| PROFILE | The filled API profile in `breaker-tests/routes.ts` (prefix, id type, auth mode, id route…). `PROFILE = null` until the job-1 test-breaker fills it from CONTRACT. |
| TARGET-TREE.md | Single source of truth for the submission repo layout; `tools/check-layout.py` reads its fenced `layout` block. |
| Guard proof | The breaker temporarily breaks protected code and confirms the test fails — proving the test actually guards the code. |
| Evidence tiers | `ran` (command executed, output kept), `read` (file read, line cited), `hypothesis` (unverified guess — must be labelled as such). |
| Native run | Running the app + Postgres directly on the machine (no Docker). Approved deviation in the v1 simulation because containers could not run on that VM. |
| Timebox | The fixed minutes allowed for a job/gate (T1 25, T2 10, T3 10). Overrun must be stated, not absorbed. |
| Escalation | A line the judge cannot decide by rule and sends to the human (max 3 per gate). |
| Simulation | The v1 rehearsal: role-played agents on a VM, not real Claude Code, not the event machine. |
| `reports/` | In v1, a handover folder of COPIES of all reports (22 files), so Felix can feed them to an AI to reverse-engineer/upgrade the harness. Originals stay in place. |

---

## A7. Reference list (every source this part rests on)

### A7.1 Reference repo — `felix-le/felix-harness-v1` (branch `main`, HEAD `21b614a`)

| # | Path in v1 | Commit / tag | What it proves |
|---|---|---|---|
| R1 | `docs/FINAL-REPORT.md` | HEAD `21b614a` | Verdict, §5 harness-vs-simulation errors, §6 job runtimes, §8 recommendations |
| R2 | `reports/FINAL-REPORT.md` | copy of R1 | Same content, handover copy |
| R3 | `reports/README.md` | HEAD `21b614a` | Handover index; every number traced to source file + commit + exact evidence |
| R4 | `reports/additional.md` | HEAD `21b614a` | Contingency plans (`/speedup`, `/stop-to-submit`, remaining-time) + README/HARNESS-doc orders (Felix 19:14 / 19:15 / 20:16 ET 2026-12-04) |
| R5 | `docs/TIMELINE.md` | HEAD `21b614a` | Step-by-step times, merge commits J1–J7/TW1/TW2 |
| R6 | `docs/HARNESS.md` | HEAD `21b614a` | Harness explanation, §4 enforcement table, §4b defects table |
| R7 | `docs/DECISIONS.md` | HEAD `21b614a` | Decisions D-A1…D-33 (incl. D-21…D-31 harness findings) |
| R8 | `docs/CAPACITY.md` | HEAD `21b614a` | §1–3 assumptions + §4 measured load numbers |
| R9 | `docs/METRICS.md` | HEAD `21b614a` | Run metrics; token/cost n/a in simulation |
| R10 | `docs/TRACEABILITY.md` | HEAD `21b614a` | R1–R25 requirement → code → test trace |
| R11 | `docs/CONTRACT.md` | HEAD `21b614a` | 13 endpoints, flat error shape, rule orders |
| R12 | `docs/TWIST-LOG.md` | HEAD `21b614a` | Twist 1 log + 19:10 DB-restart incident |
| R13 | `work/gates/gate-G1.md` | `9837147` | G1 PASS, 1 challenge, 0 escalations |
| R14 | `work/gates/gate-G2.md` | `25e886b` | G2 PASS, 0 escalations |
| R15 | `work/gates/gate-G3.md` | tag `submission` `36cb103` | G3 SUBMIT + layout exceptions |
| R16 | `work/logs/20261204-1719_2.0.0_s1.md` | HEAD `21b614a` | Session log; source of the §6 runtime table |
| R17 | `work/logs/20261204-1718_preflight.md` | HEAD `21b614a` | Preflight READY (native-run deviation); hook selftest 11/11 |
| R18 | `work/raw/g3-final-maker.txt` | `88016bc` | Maker 62/62 on submit head |
| R19 | `work/raw/g3-load.txt`, `work/raw/g3-load-argon2.txt` | after `b7a449e` | Load 5/5: p95 6.9 / 5.5 ms, race, argon2 |
| R20 | `work/raw/step7-kit-run1.txt`, `step7-kit-run2.txt` | `78fe028` | Kit 11/17 step 7 |
| R21 | `work/raw/g3-layout-submit-final.txt` | HEAD `21b614a` | Layout FAIL 47 problems / 4 root causes |
| R22 | `work/breaks/break-step7.md` | HEAD `21b614a` | Step 7 full-break record |
| R23 | `work/reviews/doc-review-J7.md` | HEAD `21b614a` | J7 doc review PASS + finding F1 |
| R24 | `work/reviews/doc-review-step8.md` | HEAD `21b614a` | Step 8 doc review, 7 findings round 1, round 2 PASS |
| R25 | `chat-logs/all-dialogue.md`, `chat-logs/session-index.md` | HEAD `21b614a` | Full dialogue, Felix verbatim; session 1 = dropped work |
| R26 | `reports/session-log.md`, `reports/session-index.md` | copies of R25 | Handover copies |

Key merge commits cited in §A2: J1 `f6ab6f4`, J2 `e4a9bd6`, J3 `4b71291`,
J4 `7feeec1`, J5 `1a1d9b2`, J6 `e06f3f5`, J7 `546904e`, F1 fix `60c74a8`,
TW1 `47d072f`, TW2 `643d2f8`, D-24 fix `78fe028`, last green `88016bc`.

### A7.2 Target repo — `felix-le/felix-harness-v2` (branch `main`, sole commit `5534eea "init"`)

| # | Path in v2 | What it is |
|---|---|---|
| S1 | `harness-files/` (32 files) | Complete harness source: `00-event.md` … `16-progress-display.md`, `cards/`, `generate.py`, `generated-code.md`, `generated-templates.md`, `SHA256SUMS`, `TARGET-TREE.md`, `QUESTIONS.md`, `RUNBOOK.md`, `BUILD-HARNESS.md`, `INDEX.md`, `VERSION` (`2.0.0`) |
| S2 | `CLAUDE.md` | 13 orchestrator hard rules (identical file to v1, SHA `59527f2854590801bdbc75ef8d3270f78748524e`) |
| S3 | `README.md` | Template README for the event-day app (placeholders; filled at step 8) |
| S4 | `MANIFEST.sha256` (72 lines) | Expected SHA-256 of generated files — **includes the missing `.claude/*` + dotfiles** |
| S5 | `BUILD-REPORT.md` | "Generated 2026-12-04T16:56:07-05:00, from harness-files commit `8d2504a`, Files: 72, SHA check PASS" — describes the generate output, NOT the committed tree (§A3.5) |
| S6 | `harness.html` | Static harness overview page |
| S7 | `docs/` (13 files) | `HARNESS.md`, `HARNESS-OVERVIEW.md` (duplicates — merge ordered), `CAPACITY.md` / `CONTRACT.md` / `DECISIONS.md` / `BEYOND-SPEC.md` / `TRACEABILITY.md` / `TWIST-LOG.md` / `TIMELINE.md` / `METRICS.md` (empty templates), `agents.html`, `flow.html`, `adr/0000-template.md` |
| S8 | `breaker-tests/` (8 files) | Kit; `routes.ts` has `PROFILE = null` |
| S9 | `tools/` (9 files) | `make-harness-page.py`, `export-chat-logs.py`, `check-layout.py`, `make-ending.py`, `usage-report.py`, `make-beginning.py`, `muse-review.sh`, `gemini-review.sh`, `muse-prompt.md` |
| S10 | `work/` (templates only) + `chat-logs/.gitkeep` | Frames only; run records are created on event day |
| S11 | **ABSENT: `.claude/` (32 files), `.gitignore`, `.dockerignore`, `.env.example`** | Verified: `git ls-tree -r --name-only HEAD` returns 0 `.claude/` entries and no such dotfiles (§A3.4) |

### A7.3 Local reading notes (not part of either repo)

- `~/workspace/harness-v2-read-notes/v1-read-summary.md` — reader's notes on
  the v1 repo (reports, numbers, quirks). Background only; the repos above
  are the authority when they disagree with the notes.

---

## A8. How to use Parts A, B, C together

1. **Read this Part A first.** Do not start work from Part B alone — Part B's
   items cite decisions and evidence defined here.
2. **Part B** lists every work item with: the v1 evidence it fixes (decision
   id + raw log + commit), the exact files to change (harness source first,
   generated output second — never generated output alone), the proving
   check, and its done-criteria.
3. **Part C** is the execution guide: order of work, branching/commit rules
   (one approval per task, batched commits — Felix's standing rule: batch
   all files into ONE push/commit per task, max one approval per task),
   verification gates (SHA check, selftests, layout check, regenerate
   round-trip), and what to do when a check fails (stop, report, do not
   silently work around it).
4. **Assembled plan location:** `improvement/` in `felix-harness-v2`
   (per Felix's order, Fri 2026-12-04 20:26 ET). The merged file must be
   self-contained: an AI that has never seen v1 or v2 must be able to
   execute it from the plan + the two repos alone.

---

# Part B — Upgrade work items (harness v2)

> **Plan:** Upgrade of `felix-le/felix-harness-v2` (target repo), using the
> completed test run of `felix-le/felix-harness-v1` (reference repo) as evidence.
> Read Part A first.
>
> **Language:** English everywhere in the plan and in every file it produces.
>
> **Evidence base (all verified by reading the files, not from memory):**
> - Reference run: v1, `main` HEAD `21b614a`, tag `submission` at `36cb103`,
>   run Fri 2026-12-04 17:17–~20:10 ET. Job time **105 min**, wall clock
>   **~173 min**. G1 PASS, G2 PASS, G3 SUBMIT. Maker suite 62/62, load 5/5,
>   framework kit 11/17. Layout `--phase submit` FAIL, 47 problems, 4 root causes.
> - Key v1 sources: `reports/FINAL-REPORT.md` (§5.1 ten harness errors, §6 job
>   runtimes, §8 recommendations), `reports/DECISIONS.md` (D-21…D-33),
>   `reports/gate-G3.md`, `reports/additional.md` (contingency plans, ordered by
>   Felix 19:14 and 20:16 ET 2026-12-04), `docs/TIMELINE.md`.
> - Target state: v2, single commit `5534eea "init"` (2026-12-04 17:15:51 -0500),
>   75 files. The harness source (`harness-files/`, version `2.0.0`) is intact;
>   the generated runnable harness at the repo root is incomplete (see B1).
>
> **Paths in this file are relative to the v2 repo root unless stated otherwise.**
> The v2 repo is the harness repo (same role as `felix-le/antler-medina-harness`).
> The app repo for event day is created separately by `generate.py --out run`.
>
> **Phase ownership:** every item below belongs to exactly one phase (Part C
> §C1; the single authoritative table is Appendix 1). The phase is named at
> the top of each item.

## How to apply any item in this part (read before starting)

1. **Two-layer rule (from `harness-files/BUILD-HARNESS.md §0`).** The `.md` files
   in `harness-files/` (rules `00`–`16`, `cards/`, `BUILD-HARNESS.md`,
   `TARGET-TREE.md`, `RUNBOOK.md`, `QUESTIONS.md`) are authoritative. Generated
   files come from two sources only: `harness-files/generated-code.md` (every
   non-`.md` file, byte-exact) and `harness-files/generated-templates.md` (every
   `.md` file, verbatim). **Never hand-edit a generated copy in the repo root**
   (`.claude/*`, `breaker-tests/*`, `tools/*`, `docs/*.md`, `README.md`,
   `CLAUDE.md`): the next regeneration overwrites it and the fix is lost.
   Every item below therefore lists **(a)** the source-of-truth edit and
   **(b)** the regeneration + copy-back step. If an item's file list names only
   a generated copy, that is a mistake in this plan — fix the source instead.
2. **Regenerate, don't patch.** After editing any source, run from a scratch
   directory (never into the repo root — `generate.py` refuses, and generating
   into the root would replace the project README):
   `python3 harness-files/generate.py --out /tmp/v2-gen-check` (or `run-dry/`),
   confirm `SHA PASS`, diff the output against the repo root, copy back **only
   the files the item changed**, then verify in place (see each item's
   acceptance criteria). After all source edits in a batch, run
   `python3 harness-files/generate.py --out /tmp/v2-freeze --freeze` to rewrite
   `harness-files/SHA256SUMS`, then regenerate once more in a clean folder and
   confirm `SHA check: PASS` (BUILD-HARNESS.md §0).
3. **One commit per item** (or per batch as Part C directs); never mix an item's
   files with another item's files in one commit. Commit message form:
   `harness: B<n> <short summary>`.
4. **Acceptance criteria are commands, not opinions.** An item is done only when
   every command in its acceptance criteria prints the expected output. If a
   criterion cannot be run here (needs Docker, a live Claude Code session, or
   the event machine), the item says so explicitly and names the dry-run check
   in Part C that closes it.
5. **Never fabricate evidence.** A check that was not run is recorded as
   NOT RUN with the reason, never as PASS. This rule is the point of the v1 run.

---

## B1 — Restore `.claude/` (32 files) + 3 dotfiles in v2; find out why `init` lacks them

**Phase:** 0 (blocking, first, alone).

**Problem.** The v2 `init` commit (`5534eea`, 75 files) contains no `.claude/`
directory at all and is missing `.gitignore`, `.dockerignore`, `.env.example`
— 35 files that the harness needs in order to run. Verified:
`git ls-tree -r --name-only HEAD | grep -c '^\.claude/'` returns `0`, and none
of the three dotfiles appears in `git ls-tree -r --name-only HEAD`. Without
`.claude/`, there are no agents, no `/start` / `/preflight` / `/twist`
commands, no skill `SKILL.md`, no hooks — the harness cannot run. Without
`.gitignore`, a `.env` created on event day would not be ignored.

**Evidence (v1).** The v1 repo at the same harness version has all 32
`.claude/` files (10 agents, 5 commands, 3 hooks, `settings.json`, 8 skill
files, 5 cards) plus the 3 dotfiles, and its run worked. The v2
`BUILD-REPORT.md` (generated 2026-12-04T16:56:07-05:00, from harness-files
commit `8d2504a`, version 2.0.0) claims "Files: 72 — SHA check vs
harness-files/SHA256SUMS: PASS", which describes the generation output folder,
not the tree that was actually committed — see B2 for the process fix.

**Files to change.**
- Source (already intact — verify, do not rewrite): `harness-files/generated-code.md`
  (4 non-`.md` `.claude/` files: `.claude/settings.json`,
  `.claude/hooks/compact-handoff.py`, `.claude/hooks/guard-breaker-tests.py`,
  `.claude/hooks/selftest.sh`) and `harness-files/generated-templates.md`
  (28 `.md` `.claude/` files: 10 agents, 5 commands, 8 skill files, 5 cards,
  plus the 3 dotfiles `.gitignore`, `.dockerignore`, `.env.example`).
- Destination (repo root, currently missing): `.claude/**` (32 files),
  `.gitignore`, `.dockerignore`, `.env.example`.
- Process doc: `harness-files/RUNBOOK.md` (prep step 2 — add the copy-back +
  verify step, see below).

**Steps.**
0. **Verify the present tree against MANIFEST before regenerating.** Run
   `sha256sum -c MANIFEST.sha256` in the repo root and record the result
   (which files are missing vs. mismatched). Missing-only → proceed with the
   restore. Any mismatch → STOP and report the drift before regenerating.
   (Diagnostic run during review: all present files hash correctly,
   0 mismatches — so the restore is expected to work, but the agent must
   establish this itself, not trust the review.)
1. Investigate first, restore second. Determine why `init` lacks the files.
   Check, in order, and record the finding in `docs/DECISIONS.md` (new row —
   this is the single durable recording location; the commit message body and
   the handover report reference that row, they do not duplicate it):
   a. `git show --stat 5534eea` — confirm the 35 files are absent from the
      commit itself (not just from the working tree).
   b. Look for the generation output the commit was made from: a `run/`
      directory, a `run-<version>.tgz` backup, or a scratch folder on the
      machine that made the commit. If one exists, diff it against the commit
      to see exactly what was copied and what was left behind.
   c. Check whether any `.gitignore` (in the source folder or the machine's
      global git config) excludes `.claude/` or dotfiles. Note: the committed
      tree has no `.gitignore` at all, so a repo-level ignore cannot be the
      cause — but a global `core.excludesFile` or an explicit `git add` of a
      partial file list can. `git log --diff-filter=A --name-only 5534eea`
      shows what was actually added.
   d. Most likely hypothesis (to confirm, not assume): the harness was
      generated into `run/` and only part of it was copied to the repo root
      by hand. If the investigation cannot determine the cause, record
      "cause unknown" honestly and rely on the B2 process fix to prevent a
      recurrence — do not invent a cause.
2. Restore from the v2 sources, never by copying from v1 (v1's generated
   copies may carry run-specific drift; v2's own `harness-files/` is the
   source of truth). In a scratch directory outside the repo:
   `python3 harness-files/generate.py --out /tmp/v2-restore` — expect
   `generated 72 files … SHA PASS`.
3. Copy back into the v2 repo root **only** the 35 missing files (32 under
   `.claude/` + the 3 dotfiles). Do not copy anything else from the scratch
   output in this item — other files are owned by other items.
4. Run the BUILD-HARNESS §3 checks that prove the restored harness is runnable:
   `bash .claude/hooks/selftest.sh`, `node breaker-tests/helpers.selftest.ts`,
   `python3 tools/make-beginning.py --check`,
   `python3 tools/make-ending.py --check`,
   `python3 tools/make-harness-page.py --check`,
   `python3 tools/check-layout.py --selftest`,
   `python3 tools/export-chat-logs.py --selftest`.
5. Commit the 35 files as one commit: `harness: B1 restore .claude/ + dotfiles`.

**Acceptance criteria.**
- `git ls-tree -r --name-only HEAD | grep -c '^\.claude/'` returns `32`.
- `ls -a` at the repo root shows `.gitignore`, `.dockerignore`, `.env.example`.
- `sha256sum -c MANIFEST.sha256` in the repo root exits 0 (every file OK).
  If any file differs, the restore is wrong — stop, do not proceed.
- `bash .claude/hooks/selftest.sh` prints `11/11 PASS`.
- `node breaker-tests/helpers.selftest.ts` prints `13/13 PASS`.
- `make-beginning.py`, `make-ending.py`, `make-harness-page.py` `--check`
  each print PASS; `check-layout.py --selftest` prints PASS;
  `export-chat-logs.py --selftest` prints PASS.
- The cause (or "cause unknown") is recorded in `docs/DECISIONS.md`.

**Risk if done wrong.** Restoring from v1 instead of regenerating from v2's
own sources silently imports v1's run-specific edits. Copying the whole
scratch output instead of only the 35 files smuggles in unrelated changes and
makes the commit unreviewable. Skipping the SHA check leaves a harness that
looks restored but differs from its manifest — the exact failure B2 exists
to prevent.

---

## B2 — BUILD-REPORT must describe the real tree, not the generation output

**Phase:** 0/1 boundary (generator edit lands in the Phase 1 pass; the
in-place verification line is appended right after B1).

**Problem.** v2's `BUILD-REPORT.md` claims "Files: 72 — SHA check vs
harness-files/SHA256SUMS: PASS" while the committed tree is missing 35 of
those files (see B1). The report is not lying about the generation — it is
describing the wrong directory: `generate.py` writes BUILD-REPORT into the
`--out` folder, and the file was copied to the repo root without the files it
describes. Any later reader (human or agent) trusts the report and believes
the harness is complete. The same staleness lives in `BUILD-HARNESS.md`
itself: its header says "→ 71 files" and §1 says "hashes of the 71 §1 files",
while the §1 list has 72 entries — that stale header is where the wrong
number in the draft plan came from.

**Evidence (v1).** Same trap, opposite direction, in v1: `README.md` "Live
status" still said last green commit `ab84ba0` after the run had moved on to
`88016bc`, and `ending.html` said "no submission tag" after the tag existed —
generated records that were not re-verified against the real state they claim
to describe (`reports/FINAL-REPORT.md` §7 quirks; `reports/gate-G3.md` §"Missed").

**Files to change.**
- `harness-files/generate.py` — function `harness()`: the BUILD-REPORT text
  it writes.
- `harness-files/BUILD-HARNESS.md` §3 — add a check (new check 12, and fix
  the existing duplicate numbering while here: the file numbers two checks
  "9" — the second one, the dark-theme check, becomes 11).
- `harness-files/BUILD-HARNESS.md` header (line 5, "→ 71 files") and §1
  ("hashes of the 71 §1 files") — correct both to the §1 count: 72 now,
  78 after the plan's additions land (B10 +1, B11 +2, B17 +1, B18 +2).
- `harness-files/RUNBOOK.md` prep step 2 — add the verify-after-copy step.
- `BUILD-REPORT.md` (repo root) — rewritten only after B1 is verified in place.

**Steps.**
1. In `generate.py`, extend the BUILD-REPORT text with two lines that are
   already known at generation time: the absolute `--out` path the report
   describes (`Generated into: <resolved out path>`), and a warning line:
   `This report describes the generation output folder only. After copying
   files elsewhere, re-verify with: sha256sum -c MANIFEST.sha256 (in the
   destination) — do not trust this report for any other directory.`
2. Add BUILD-HARNESS §3 check 12: "BUILD-REPORT honesty — after any copy of
   generated files to their destination (repo root, app repo, `run/`), run
   `sha256sum -c MANIFEST.sha256` **in the destination directory** and record
   the result (PASS + date + path, or FAIL + the differing files) in the
   destination's BUILD-REPORT.md. A BUILD-REPORT that has never been
   re-verified in place must say so."
3. In RUNBOOK prep step 2, append: "Copy-back: copy the generated files to
   their destination, then `cd <destination> && sha256sum -c MANIFEST.sha256`
   — all OK — and append the verification line to BUILD-REPORT.md. If any
   file differs or is missing, the copy is incomplete: stop and fix the copy,
   never the manifest."
4. Apply the process to v2 itself: after B1, append to the root
   `BUILD-REPORT.md`: `Verified in place: <repo root path>, <date>, sha256sum
   -c MANIFEST.sha256: PASS (72 files)` — only when the command actually passes.
   (After the plan's additions land, the count in this line becomes 78 files;
   update the line when the count changes — never hand-edit the count without
   running the command.)

**Acceptance criteria.**
- `python3 harness-files/generate.py --out /tmp/v2-gen-check` writes a
  BUILD-REPORT containing a `Generated into:` line naming the out path and the
  re-verify warning.
- `grep -c "re-verify\|Verified in place" BUILD-REPORT.md` in the repo root is
  ≥ 1 after the B1 verification line is appended.
- `sha256sum -c MANIFEST.sha256` in the repo root exits 0.
- BUILD-HARNESS §3 check numbering has no duplicate numbers.
- `grep -n "71 files\|71 §1" harness-files/BUILD-HARNESS.md` returns nothing.

**Risk if done wrong.** Editing the root BUILD-REPORT.md by hand without
running the verification makes the lie worse (a hand-written PASS). The fix
must be a process + generator change, not a nicer report file.

---

## B3 — Preflight must run a real container; add a DB re-provision step

**Phase:** 3.

**Problem.** Preflight check 1 runs `docker info --format '{{.ServerVersion}}'`
and passes when the daemon answers — even when no container can start. On the
v1 VM every container start failed (runc `setns: operation not permitted`
under overlay, vfs, `--privileged`, `seccomp=unconfined`; `docker network
create` also failed), yet preflight reported READY. Separately, a VM service
restart at 19:10 ET wiped the PostgreSQL data directory; all 22 `app*`
databases had to be recreated by hand (`ALTER USER postgres PASSWORD 'dev'` +
`createdb` + migrations). Run state lives in git; the database does not survive
a restart, and nothing in the harness re-provisions it.

**Evidence (v1).** `reports/FINAL-REPORT.md` §5.1.1; `reports/DECISIONS.md`
D-N1, D-N2; `reports/preflight.md` (check 1 Docker version PASS, check 1b
containers FAIL); `reports/TWIST-LOG.md` (19:10 incident).

**Files to change.**
- `harness-files/generated-templates.md`, block
  `## \`.claude/commands/preflight.md\`` — the preflight check table (check 1
  today is the `docker info` version check; v1's table is identical, lines
  480–482 of the generated file).
- `harness-files/14-preflight-checks.md` — amend the container-run row.
- `harness-files/12-ops.md` §4 (incident row "Machine or Docker failure") —
  the DB-exists assertion and the re-provision procedure live here, NOT in
  preflight (see step 2: at `/preflight` time there is no compose stack and
  no run database yet, so preflight cannot assert either).
- `harness-files/generated-templates.md`, block `## \`work/templates/job.md\``
  — the J1 scaffold checklist gains the DB-exists assertion (the DB is
  created by J1, so J1 is the first place that can assert it exists).
- `harness-files/RUNBOOK.md` prep step 6 and event-morning 09:30 row.
- `harness-files/BUILD-HARNESS.md` §3 — check 5 (`/preflight` writes the log)
  must now include the new checks.

**Steps.**
1. Replace preflight check 1 with two checks:
   - `1a Docker daemon answers`: `docker info --format '{{.ServerVersion}}'`
     (unchanged).
   - `1b A container really starts`: `docker run --rm hello-world` (or, if
     the event machine has no network for the image pull,
     `docker run --rm node:22-alpine node -e "console.log('ok')"` using the
     image warmed in prep (verified by check 2)). Expected output: the
     container's `Hello from Docker!` / `ok`, exit 0. **If 1b fails, preflight
     is FAIL, not READY** — even if 1a passes. The failure message must name
     the cause (daemon up, containers cannot start) and the fix (start Docker
     Desktop / fix the driver), never a bare FAIL.
2. **Preflight checks runtime readiness only.** At `/preflight` (09:30) the
   compose file and the `db` service do not exist yet — they are created by
   the J1 scaffold maker from the recipe (`08-stack-scaffold.md` §4b);
   `/start` only verifies the repo and commits the harness (`12-ops.md` §2).
   In native mode `pg_isready` can check the *server*, but the `app` /
   `app_j<n>` databases are likewise created by J1. So preflight asserts:
   (a) the container check 1b, (b) the postgres image cached (existing check
   2), (c) native mode only: `pg_isready` against the server — and **no
   database-existence assertion**. The "expected databases exist" assertion
   and the re-provision procedure move to the J1 scaffold checklist
   (`work/templates/job.md`) and to the `12-ops.md` §4 incident row
   ("Machine or Docker failure"), where they can actually execute.
3. Write the re-provision procedure into `12-ops.md` §4:
   - Compose mode: `docker compose up -d db`, wait for health, then run
     migrations (`api/migrations/*.sql` in order). Reserve
     `docker compose down -v` for a corrupt volume only, with an explicit
     warning — it destroys data unconditionally and must never be the
     default recovery step.
   - Native mode: recreate each database (`createdb app`, `createdb app_j<n>`
     as needed) and run migrations; record the exact commands used in
     `work/logs/*_preflight.md`.
   - State the rule once: **run state lives in git; the DB does not survive a
     restart. Any restart of the machine, the daemon, or the DB service
     triggers a re-provision + a preflight re-run before any job resumes.**
4. RUNBOOK: prep step 6 dry-run must run the new 1b check on the **event
   machine** (Felix's Mac — Docker works there; the v1 VM is not the event
   machine and its container failure is a known deviation, not the target).
   Event-morning 09:30 row: add "if the DB check fails, re-provision per
   12-ops.md §4, then re-run `/preflight`".

**Acceptance criteria.**
- Regenerated `.claude/commands/preflight.md` contains a `docker run --rm`
  check whose failure blocks READY (the text says FAIL, not READY, when the
  container cannot start).
- `14-preflight-checks.md` has a row for the container-run check, with
  How / Where-to-fix / Result columns.
- The J1 scaffold checklist (`work/templates/job.md`) contains the
  DB-exists assertion and the re-provision pointer to `12-ops.md` §4.
- Dry-run on a machine where containers work: `/preflight` prints READY and
  the log contains a PASS row for 1b. (On this VM containers cannot start, so
  the dry-run proof must come from the event machine or a machine with
  working Docker — record which machine, and do not mark it PASS from this VM.)
- `grep -n "docker run --rm" .claude/commands/preflight.md` returns ≥ 1 line.

**Risk if done wrong.** A version-only check that still passes while containers
fail repeats the v1 false READY on event day, and the failure is discovered at
the first job instead of at 09:30. A re-provision procedure written for one
mode only (compose) leaves the native deviation with no recovery path. A
preflight DB-existence check that cannot execute at preflight time fails every
healthy run.

---

## B4 — Kit: read the malformed-id status from CONTRACT, never hard-code 404 (D-21/D-23)

**Phase:** 2 (kit batch).

**Problem.** The framework kit assumes a wrong-format id returns 404. The v1
spec mandates 400 for malformed uuids, so 4 kit tests failed against a
spec-correct app — and the failures looked like app defects until the judge
ruled SPEC wins. The same wrong assumption also lives in attack case X18
(15,000-char id → 404).

**Evidence (v1).** `reports/DECISIONS.md` D-21 (kit enumeration + long-id tests
expect 404; spec mandates 400; 4 kit tests will fail at G3) and D-23 (X18,
same root cause); `reports/FINAL-REPORT.md` §5.1.2; `reports/gate-G3.md`
(kit 11/17: 4 × D-21/D-23); `reports/break-step7.md`. In v2 the hard-coded
expectations are in `breaker-tests/framework.test.ts` lines 68–75 (long-id
test), 87–93 (enumeration test), and in `harness-files/generated-code.md`
lines 335, 345 (the same tests at the source).

**Files to change.**
- `harness-files/generated-code.md`, block `## \`breaker-tests/routes.ts\`` —
  extend the `ApiProfile` type.
- `harness-files/generated-code.md`, block
  `## \`breaker-tests/framework.test.ts\`` — enumeration, long-id,
  idRouteMethods, and 20,000-char tests.
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/cards/INDEX.md\`` — domain-pack attack-case
  template (X18 wording: expected status comes from CONTRACT).
- `harness-files/05-verify.md` §5b — kit rule: no expected status is
  hard-coded; every expected status comes from PROFILE/CONTRACT.
- `harness-files/QUESTIONS.md` Part B Q6 (id routes) — the reader must record
  the malformed-id status explicitly (see step 2).
- `harness-files/06-judge-rules.md` (§3 defaults table or §8) + the generated
  mirror `.claude/skills/flow/JUDGE-RULES.md` — the G1 blocking rule
  (see step 4).
- `harness-files/generated-templates.md`, block `## \`docs/CONTRACT.md\`` —
  the template's error-shape line and check-order line (see step 5).

**Steps.**
1. Add to `ApiProfile` in `breaker-tests/routes.ts`:
   `malformedIdStatus: number;` with the comment: "Status the CONTRACT
   assigns to a wrong-format id (e.g. 400 when the spec mandates 400 for
   malformed uuids). Filled by the job-1 test-breaker from docs/CONTRACT.md.
   Never default to 404." Add it to the `requireProfile()` missing-field list.
   Also add `missingIdStatus?: number` (default 404) for symmetry, so the
   missing-id expectation is explicit too rather than assumed.
2. In `framework.test.ts`, change the four tests:
   - Enumeration test: split into two assertions — missing id (right format,
     does not exist) → `P.missingIdStatus ?? 404` with the CONTRACT error
     code; wrong-format id → `P.malformedIdStatus` with the CONTRACT error
     code. The two cases must **not** be asserted equal to each other.
   - Long-id test: wrong-format long id → `P.malformedIdStatus` (not 404).
   - `idRouteMethods` test: already accepts `[400, 404, 422]` — keep, but add
     a comment that the accepted set comes from CONTRACT, and use
     `P.malformedIdStatus` for the wrong-format leg.
   - 20,000-char test (`framework.test.ts:80-84`,
     `expect(P.auth !== "none" ? [401, 404, 431] : [404, 431])`): the 404 leg
     becomes `P.malformedIdStatus`; the 431 leg stays untouched (it is Node's
     header limit, not app behaviour) — with a comment saying so.
3. In `QUESTIONS.md` Part B Q6, add: the reader's answer must state the
   malformed-id status **and** the missing-id status as two separate values,
   and the planner copies both into CONTRACT. If the spec is silent, the
   reader states the default explicitly and records it as a decision:
   malformed id = 400 (a validation error — same rule as D-4/D-5 in v1:
   invalid values are validation errors), missing id = 404.
4. In `06-judge-rules.md` (§3 defaults table or §8) and the generated
   `JUDGE-RULES.md` mirror, add one row: CONTRACT must state **both** the
   malformed-id status and the missing-id status; missing → the G1 judge
   blocks the gate (reject). Without this row the blocking behaviour in step 3
   has no rule to enforce it.
5. Verify the CONTRACT template's error-shape line and fix it in the same
   item. The v2 template states a **nested** error body
   (`{ "error": { "code": "<code>", "message": "<text>" } }`) and a check
   order `401 → 400 → 404 → 422` (no 409) — while the v1 G1-approved contract
   is the **flat** shape (`{ "error": "<CODE>", "message": "<text>" }`, the
   spec's shape) with check order `401 → 400 → 404 → 409 / 422`. Decide
   explicitly: either mark the template line as the fall-back shape the reader
   replaces from the spec (with that wording in the template), or correct it
   to the flat shape with a comment that the spec wins. Do not leave it
   silent — a stranger agent copying the template line as the rule would ship
   the wrong contract. Add 409 to the check-order line either way.
6. In the domain-pack attack-case template (cards/INDEX.md), change the X18
   template line to: "expected status: from CONTRACT (`malformedIdStatus`),
   never assume 404".

**Acceptance criteria.**
- `grep -n "malformedIdStatus" breaker-tests/routes.ts breaker-tests/framework.test.ts`
  returns ≥ 1 line in each file, and `grep -n "expectError(a, 404)" breaker-tests/framework.test.ts`
  returns nothing (the enumeration test no longer hard-codes 404 for the
  wrong-format leg).
- `node breaker-tests/helpers.selftest.ts` still prints `13/13 PASS`
  (the helper selftest does not depend on PROFILE).
- A spec that mandates 400 for malformed uuids (the v1 spec) run against the
  fixed kit: the enumeration and long-id tests pass — verified in the Part C
  dry-run against the v1 spec, not by reasoning.
- `grep -rn "404" breaker-tests/framework.test.ts` shows no remaining
  hard-coded 404 for a wrong-format id (404 remains only for missing ids and
  unknown routes, each with a comment citing CONTRACT). The 431 leg of the
  20,000-char test is unchanged.
- The CONTRACT template states explicitly whether its error-shape line is a
  fall-back or the flat shape, and its check-order line includes 409.

**Risk if done wrong.** Adding the field but leaving one test hard-coded
repeats the v1 failure on exactly that test. Defaulting the field to 404
"when the spec is silent" without recording the decision reintroduces the
assumption through the back door — the default must be stated in CONTRACT and
visible to the judge.

---

## B5 — Kit: PROFILE `idRoute` must not be forced to an auth-required route

**Phase:** 2 (kit batch).

**Problem.** The kit's token cases need an auth-required id route, so in v1
the job-1 test-breaker changed PROFILE `idRoute` from `/classes/:id` to
`/bookings/:id` purely to satisfy the kit (D-21). A spec whose only id routes
are public would break the kit the same way — the kit dictates the profile
instead of describing the spec.

**Evidence (v1).** `reports/DECISIONS.md` D-21; `reports/FINAL-REPORT.md`
§5.1.3. In v2, `breaker-tests/routes.ts` documents `idRoute` as "A GET route
template with ':id' (auth applies if auth is not 'none')" — the auth
assumption is baked into the field's meaning.

**Files to change.**
- `harness-files/generated-code.md`, blocks `## \`breaker-tests/routes.ts\``
  and `## \`breaker-tests/framework.test.ts\``.
- `harness-files/05-verify.md` §5b — kit rule for token cases.

**Steps.**
1. In `ApiProfile`, add optional `authIdRoute?: string` — "An id route that
   requires auth (for the token cases). Omit when no id route requires auth;
   the token cases are then NOT RUN with that reason, never FAIL."
2. In `framework.test.ts`, rewrite the token cases with **no fallback**:
   the token cases run **only** when `P.authIdRoute` is present — that
   presence is itself the signal that an auth-required id route exists. When
   `authIdRoute` is absent, the token cases take the collect-time NOT RUN
   branch: `console.info('[NOT RUN] no auth-required id route in CONTRACT')`
   and **no `describe` block is registered** for them. Do NOT write
   `P.authIdRoute ?? P.idRoute`: the `??` fallback evaluates to `idRoute`
   precisely when `authIdRoute` is absent — i.e. it would run the token cases
   against the public route in exactly the case that must NOT RUN. There is
   no PROFILE field that says whether `idRoute` requires auth, so "only when
   that route actually requires auth" has no implementable test other than
   the presence of `authIdRoute`. **Collect-time gating is explicit:** the
   token cases are gated at collect time (`framework.test.ts:125`:
   `const AUTH_MODE = (PROFILE as ApiProfile | null)?.auth;` — the
   `describe("framework: tokens …")` block is registered only when auth is
   bearer), so a runtime skip inside the test body cannot express NOT RUN;
   the skip must also be collect-time.
3. Add a comment on `idRoute` in `routes.ts`: "May be public. Never change
   `idRoute` to force auth coverage — use `authIdRoute`, or record NOT RUN."
4. In `05-verify.md` §5b, add the rule: "The kit never requires the profile
   to have an auth-required id route. Token cases without one are NOT RUN."

**Acceptance criteria.**
- `grep -n "authIdRoute" breaker-tests/routes.ts breaker-tests/framework.test.ts`
  returns ≥ 1 line in each file.
- `grep -n "?? P.idRoute" breaker-tests/framework.test.ts` returns nothing
  (no fallback to the public route).
- Dry-run case A (spec with an auth-required id route): token cases run
  against `authIdRoute` and pass.
- Dry-run case B (spec whose only id routes are public): the kit suite
  passes with the token cases reported NOT RUN + reason; `idRoute` is
  unchanged from the CONTRACT value.
- `requireProfile()` does not throw when `authIdRoute` is absent.

**Risk if done wrong.** Making `authIdRoute` required instead of optional
recreates the v1 failure for public-only specs. Making token cases silently
skip (no reason) hides a coverage gap — the NOT RUN reason is mandatory. A
`??` fallback runs the token tests against exactly the public route that
must NOT RUN.

---

## B6 — Generator: emit exactly one PROFILE; add a collection smoke check (D-24)

**Phase:** 2 (kit batch — its fix is a guard + instruction, not a generator
rewrite).

**Problem.** The v1 scaffold shipped two top-level `export const PROFILE`
declarations in `breaker-tests/routes.ts` — the filled one (line 42) and a
stale `= null` (line 116) — since J1 (`f6ab6f4`). Vitest/esbuild could not
collect the kit files at all, so the framework kit **never ran** on the VM
before the fix, and the J1 "18 failed" line was a collection error, not test
failures. The 4 known D-21/D-23 kit failures were therefore unverified until
the fix commit `78fe028` deleted the stale declaration.

**Evidence (v1).** `reports/DECISIONS.md` D-24 (evidence:
`git show f6ab6f4:breaker-tests/routes.ts` shows both declarations;
`npx vitest run` fails the 2 kit files at collection with
"PROFILE has already been declared"); `reports/FINAL-REPORT.md` §5.1.4;
`reports/TWIST-LOG.md` (fix D-24, 19:19–19:20).
In v2 the generator source is currently correct: `generated-code.md` line 2404
holds the single `export const PROFILE: ApiProfile | null = null;` and lines
2442/2455 are the same declaration inside commented-out examples — so the
duplicate was introduced when the job-1 test-breaker filled PROFILE by
**appending** a second declaration instead of editing the existing one in
place. The fix is therefore a guard + an instruction, not a generator rewrite.

**Files to change.**
- `harness-files/generated-code.md`, block `## \`breaker-tests/routes.ts\`` —
  strengthen the header comment (step 1).
- `harness-files/BUILD-HARNESS.md` §3 — new check 13, the **single home** of
  the collection smoke check (see step 3). Other places that need the check
  (generation time, J1) invoke this same check 13 — they are not separate
  homes, and no other item may invent a second one.
- `harness-files/05-verify.md` §5b — job-1 rule for filling PROFILE.
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/VERIFY.md\`` — same rule in the generated skill
  (VERIFY.md is generated from generated-templates.md; the core rule lives in
  `05-verify.md` — keep both in sync).
- `harness-files/generated-templates.md`, block
  `## \`work/templates/job.md\`` — job-1 checklist line.

**Steps.**
1. In the `routes.ts` header comment, add in plain words: "Fill PROFILE by
   editing the `= null` declaration in place. NEVER append a second
   `export const PROFILE`. The file must contain exactly one."
2. In `05-verify.md` §5b and the generated VERIFY.md, add the job-1 rule:
   "After filling PROFILE, the test-breaker runs the collection smoke check
   before any test: `grep -c '^export const PROFILE' breaker-tests/routes.ts`
   must print `1`, and the kit must collect (see step 3). A second declaration
   is a harness defect in the job file, fixed before any test runs."
3. Add BUILD-HARNESS §3 check 13 (renumber per B2): "Kit collection smoke —
   in the generated folder, `npx --prefix breaker-tests vitest list`
   (Vitest 3.2.7 — that version has a `list` subcommand and no `--collect`
   or `--list` flag; if the version changes, re-verify the command first)
   exits 0 and lists the framework tests. Run at generation time (with
   PROFILE still null — collection must succeed even though the tests fail
   loudly on the missing profile) and again at J1 after PROFILE is filled."
   Note the distinction the check proves: **collection** (files load) vs
   **passing** (tests green). The v1 failure was a collection failure
   misread as test failures.
4. In `work/templates/job.md`, add to the J1 (scaffold) checklist: "PROFILE
   filled in place; `grep -c '^export const PROFILE' breaker-tests/routes.ts`
   → 1; kit collects."

**Acceptance criteria.**
- `grep -c '^export const PROFILE' breaker-tests/routes.ts` in the regenerated
  v2 tree prints `1`.
- `grep -c '^export const PROFILE' harness-files/generated-code.md` prints
  `1` on the source too: the commented examples carry a leading ` * `, so
  the `^` anchor excludes them — the source count is 1, not 3. (Do not "fix"
  the source by deleting the examples; they are marked DO NOT UNCOMMENT AS-IS.)
- The collection smoke command exits 0 on the regenerated tree with PROFILE
  null (tests fail loudly on the missing profile, but collection succeeds —
  record the exact output).
- After a simulated J1 fill (edit the null declaration in place in a scratch
  copy, using the v1 spec's values), the smoke command still exits 0 and the
  count is still `1`.

**Risk if done wrong.** "Fixing" this by deleting the commented examples
removes documentation without fixing the real cause (appending instead of
editing). A smoke check that runs the tests instead of listing them conflates
collection with passing and cannot catch the next duplicate early.

---

## B7 — Contention probe: pre-create tokens, never mint them inside the probe (D-25)

**Phase:** 2 (kit batch).

**Problem.** The kit's contention probe calls `getToken()` per parallel write
— 50 fresh register+login (argon2id) in parallel. On the v1 VM (1.5 shared
CPUs, pool 20, pool-wait 5 s → 503 per CAPACITY §3) several registers 503'd
during **setup**, so the probe failed before any book call ran. The 503 is the
designed graceful overload response (never a 500); the spec's own race (50
parallel BOOK calls with pre-made tokens, X1) passes. The probe conflates
setup load with contended-write load — a kit-design issue, not a spec violation.

**Evidence (v1).** `reports/DECISIONS.md` D-25 (reproduced 4×: 2 fix-job runs
+ step-7 run 1 + run 2; server log 7× 503, responseTime 5.9–9.4 s;
`getToken: register -> 503`); `reports/FINAL-REPORT.md` §5.1.5;
`reports/break-step7.md` (kit 11/17: 1 × D-25).
In v2, `breaker-tests/routes.ts` documents `contended.run(i)` as sending "the
i-th of n parallel writes" and `getToken` as "a valid token / credential for a
fresh random user" — nothing says the tokens must exist before the probe starts.

**Files to change.**
- `harness-files/generated-code.md`, blocks `## \`breaker-tests/routes.ts\``
  and `## \`breaker-tests/framework.test.ts\`` (the contention test).
- `harness-files/05-verify.md` §5b — contention-probe rule.

**Steps.**
1. In `routes.ts`, change the `contended` contract to the **single** shape
   `run(i, token)` — the test passes a pre-created token for write `i`; the
   probe body never mints a token. (Do not offer the `tokens?: string[]`
   alternative: it relies on `run()` reading the field, while `run(i, token)`
   is enforceable from the test side.) Update the type comment: "Tokens are
   created ONCE in beforeAll (in small batches — see step 2), never inside
   run(). The probe measures contended writes only."
2. In `framework.test.ts`, restructure the contention test: a `beforeAll`
   creates the `n` tokens in **small batches (e.g. 5 concurrent)**, with a
   comment citing D-25 and the pool-wait arithmetic (50 parallel argon2
   registers × ~200 ms each on a small machine exceeds the pool-wait budget;
   sequential creation of 50 tokens at ~400 ms each is ≈ 20 s against the
   config's `hookTimeout: 30_000`, so neither sequential nor fully parallel
   creation is acceptable — small batches are the shape). If token creation
   itself 503s in `beforeAll`, the test fails with "setup could not mint
   tokens" — a setup failure, never reported as a contention failure. If
   small batches are not used, raise the contention `beforeAll` timeout
   explicitly instead — pick one, and state which in the comment.
3. In `05-verify.md` §5b, add: "Contention probes pre-create all credentials
   before the measured burst. Minting credentials inside the burst is a
   probe-design defect, not an app defect. Do not widen the pool or weaken
   argon2 to satisfy a probe (SPEC wins)."

**Acceptance criteria.**
- The `contended` type contract in `breaker-tests/routes.ts` is `run(i, token)`
  (grep for `run(i, token)`), and the contention probe body contains no
  `getToken()` call inside the parallel write loop.
- Dry-run review of a filled PROFILE: a PROFILE whose `run` implementation
  mints a token must FAIL the dry-run review; a PROFILE whose `run` uses the
  passed token must pass. (The old acceptance — "the probe body contains no
  `getToken()` call" — is vacuous: `framework.test.ts` contains zero
  `getToken()` calls today; the minting happens inside `PROFILE.contended.run(i)`,
  which the J1 test-breaker writes at runtime. The type contract + the
  dry-run PROFILE review are the real checks.)
- Dry-run against the v1 spec/app shape: the contention test passes on a
  small machine (the Part C dry-run replays the v1 race: 50 parallel writes,
  pre-made tokens).
- The old failure mode is gone by construction: a probe run that 503s during
  token creation reports "setup" failure, and a probe run that 503s during
  writes reports the writes — the two are distinguishable in the output.

**Risk if done wrong.** Pre-creating tokens in parallel batches (instead of
small batches) reintroduces the same 503 during setup. Widening the pool or
weakening argon2 to make the old probe pass changes the app to satisfy a
broken probe — explicitly forbidden (SPEC wins).

---

## B8 — NUL-byte test: explicit timeout + run before the contention test (D-26)

**Phase:** 2 (kit batch).

**Problem.** The kit NUL-byte test is marginal at the 10 s vitest timeout:
passed at 9,814 ms, timed out at 10,006 ms (step-7 run 1) and 10,081 ms
(combined run), passes in 492 ms in isolation on a quiet machine. The ~10 s
is token setup (register+login, argon2) after the contention test saturates
the CPU — not the NUL response itself (400 immediate). Flake per 05-verify.md
§6: recorded once, no full re-run triggered.

**Evidence (v1).** `reports/DECISIONS.md` D-26 (isolation run 19:23 ET:
`npx vitest run framework.test.ts -t "NUL byte"` → 1 passed in 492 ms);
`reports/FINAL-REPORT.md` §5.1.6; `reports/break-step7.md`.

**Files to change.**
- `harness-files/generated-code.md`, block
  `## \`breaker-tests/framework.test.ts\`` (NUL test + test order).
- `harness-files/generated-code.md`, block
  `## \`breaker-tests/vitest.config.ts\`` — the kit config (30 s).
- `harness-files/05-verify.md` §6 (flake rule) — the NUL case is the worked
  example.

**Steps.**
1. Name the proven source of the 10 s cliff: the **root** `vitest.config.ts`
   (`testTimeout: 10000`) — not the kit config, which sets 30 s. The NUL test
   timed out at 10,006 / 10,081 ms because the kit was collected/run from the
   repo root (the combined-run path, D-27), under the root config. Add a
   guard: the kit must never be collectable under the root config's 10 s
   timeout — the per-test timeout in step 2 plus the exact-commands rule from
   B9 are the guard. Note: v2 has no root `vitest.config.ts` yet — it arrives
   with the J1 scaffold — so the guard must live in the kit/generator, not in
   a file that does not exist yet.
2. Give the NUL test an explicit per-test timeout of 30 s
   (`it("...", { timeout: 30000 }, ...)` or the equivalent for the installed
   Vitest version) with a comment citing D-26.
3. Order the NUL test **before** the contention test in the file, so its token
   setup never runs on a CPU just saturated by the contention burst. (B7's
   pre-created tokens also remove most of this setup cost; both fixes apply —
   neither alone is sufficient: ordering protects the test even if a future
   probe reintroduces setup work.)
4. Note explicitly (one line in the test comment): after B7, the NUL test
   still mints its own token via `authOpts(P)` → `getToken()` (≈ 400 ms, two
   argon2 hashes — fine in isolation, and the reorder + 30 s timeout cover
   it). B7 did not remove all setup minting; a later reader must not assume
   it did.
5. In `05-verify.md` §6, add the NUL case as the worked example of the flake
   rule: "A test that passes in isolation in < 1 s and times out only after a
   saturating test is a scheduling flake, not an app defect: raise its timeout
   and/or move it earlier; record once, no full re-run."

**Acceptance criteria.**
- `grep -n "timeout" breaker-tests/vitest.config.ts breaker-tests/framework.test.ts`
  shows an explicit 30 s (config and/or per-test) for the NUL test.
- The NUL test appears before the contention test in `framework.test.ts`
  (line number of the NUL `it(` < line number of the contention `it(`).
- Dry-run: the full kit suite passes 3 consecutive times on a small machine
  (the v1 failure needed 3 runs to show: 9,814 ms pass, 10,006 ms timeout,
  10,081 ms timeout — one green run proves nothing).

**Risk if done wrong.** Raising the global timeout without ordering leaves the
test slow-but-passing and hides the next scheduling flake. Reordering without
the timeout leaves a 10 s cliff for the next slow machine.

---

## B9 — Vitest: name the exact commands; forbid bare runs (D-27)

**Phase:** 2 (kit batch — its verification is the `vitest list` proof that
belongs with the kit work).

**Problem.** `npx vitest run tests/` substring-matches `breaker-tests/`
(vitest filename filters are substrings), so a bare run also picks up
`framework.test.ts` + `manual/db-stop.test.ts` — the forbidden combined run
(05-verify.md §6). Step 7 first ran combined by mistake: 80 tests, 7 failed
(5 kit + NUL timeout + db-stop docker failure). The combined raw log was
overwritten by the isolated maker re-run; its numbers survive only in D-27
and `work/breaks/break-step7.md`.

**Evidence (v1).** `reports/DECISIONS.md` D-27 (terminal output: 7 failed /
73 passed / 80 tests; isolated re-runs: maker 62/62, kit 11/6);
`reports/FINAL-REPORT.md` §5.1.7. In v2, `05-verify.md` already contains the
rule "A bare `vitest` run that also picks up `manual/` tests is forbidden; the
command is a row in `checks.md`" — the rule existed and the run still did it,
so the fix must make the wrong command hard to type, not just forbidden.

**What the draft got wrong (fixed here):** the draft's step 1 said "replace
every bare vitest invocation in the sources with the two exact commands" —
but there is **no** bare invocation to replace: `grep -rn "vitest run"
harness-files/generated-templates.md` returns zero hits, and
`generated-code.md` contains only the kit's own `package.json` scripts. The
v1 failure was an agent *typing* the bare command at runtime, not following
a written instruction. The draft's acceptance greps were therefore vacuous
(they pass before the fix too), and its "exact" maker command listed 7
FitClass test files — a spec-agnostic template cannot contain spec-specific
filenames. This item is rewritten around the real levers.

**Files to change.**
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/VERIFY.md\`` — the exact-commands section
  (source rule lives in `harness-files/05-verify.md` §6 — keep both in sync).
- `harness-files/05-verify.md` §6.
- `harness-files/generated-templates.md`, block `## \`work/templates/job.md\``
  — a mandatory "Test command (exact):" line in the job template.
- `harness-files/generated-templates.md`, blocks
  `## \`.claude/agents/maker.md\`` and `## \`.claude/agents/test-breaker.md\``
  — the two canonical command *forms* each agent runs.
- `harness-files/BUILD-HARNESS.md` §3 — new check 14 (see step 3).

**Steps.**
1. `work/templates/job.md` gains a mandatory line the maker fills for that
   job: `Test command (exact):` followed by the explicit file list for the
   job (no directory prefix, no bare form). The template states the *form*;
   the job file states the *list* — which is exactly what 05-verify §6
   already requires ("the command is a row in `checks.md`").
2. The maker and test-breaker agent prompts name the two canonical command
   *forms*:
   - Maker suite (from the repo root, explicit file list):
     `npx vitest run tests/<file1>.test.ts tests/<file2>.test.ts …`
     (the job file names its files; the point is an explicit list, never a
     directory prefix). Worked example, labelled **"v1 FitClass shape"**
     (not a template default): the 7 v1 files
     `tests/auth.test.ts tests/book.test.ts tests/bookings.test.ts
     tests/classes.test.ts tests/edge.test.ts tests/smoke.test.ts
     tests/waitlist.test.ts`.
   - Kit suite (from inside `breaker-tests/`):
     `npm --prefix breaker-tests test` (runs `vitest run` with the kit's own
     config, whose `include` is `**/*.test.ts` under that directory).
   - Manual db-stop test, only when Docker runs:
     `npm --prefix breaker-tests run test:dbstop` (never part of a suite run).
3. Add BUILD-HARNESS §3 check 14: "Exact vitest commands — `work/templates/job.md`
   contains the mandatory `Test command (exact):` line; the dry-run proves by
   `vitest list` that the documented maker command collects nothing under
   `breaker-tests/` and the kit command collects nothing under `tests/`."
4. Add the forbidden list to VERIFY.md §6, verbatim: FORBIDDEN —
   `npx vitest run tests/`, `npx vitest run`, bare `vitest`. Each forbidden
   form gets one line saying what it wrongly picks up. The D-27 grep that
   enforces this (in VERIFY.md and in Part C §C2.3) is the unified form:
   `grep -rn "vitest run tests/" docs/ .claude/ harness-files/ --include="*.md"`
   — whole `harness-files/` (so `generated-templates.md` and
   `generated-code.md` are covered), excluding only the forbidden-list lines
   in VERIFY.md itself; the exclusion is stated in both places.

**Acceptance criteria.**
- `grep -n "Test command (exact):" work/templates/job.md` returns ≥ 1 line.
- Dry-run proof by `vitest list`: running the documented maker command
  collects nothing under `breaker-tests/`; running the kit command collects
  nothing under `tests/`. (Record the `vitest list` output, not a claim.)
- The unified D-27 grep returns zero bare invocations outside the VERIFY.md
  forbidden list.
- `work/checks.md` rows from the dry-run show the exact commands (no bare forms).

**Risk if done wrong.** Documenting the exact commands in one file while a
maker/test-breaker agent prompt still shows a bare form leaves the trap open
exactly where the run types it. The grep must cover the agent prompts, not
just VERIFY.md. A template carrying spec-specific filenames ships the wrong
file list to the next spec.

---

## B10 — Ship `tools/gen-openapi.ts` in the generator + TARGET-TREE (D-29)

**Phase:** 1 (allow-list entries).

**Problem.** The J7 generator tool `tools/gen-openapi.ts` (created at J7,
commit `546904e`) regenerates `docs/openapi.json` deterministically from
CONTRACT — but it is in neither the generator sources nor the TARGET-TREE
tools allow-list, so `check-layout.py --phase step8` fails on it. The file
stays (deleting it breaks the docs pipeline); the template is stale.

**Evidence (v1).** `reports/DECISIONS.md` D-29 (step-8 check: 5 problems, 4
fixed by creating LICENSE / `work/INDEX.md` / `work/usage-log.md` /
`work/jobs/*.md`, 1 remaining: `unexpected file: tools/gen-openapi.ts`);
`reports/FINAL-REPORT.md` §5.1.8. v1's file header: "Regenerate
docs/openapi.json from the running app's swagger plugin. … Everything else
(Bearer auth, the flat error shape, the per-endpoint error codes) is added
here deterministically from docs/CONTRACT.md — never by hand."

**Files to change.**
- `harness-files/generated-code.md` — new block `## \`tools/gen-openapi.ts\``.
- `harness-files/BUILD-HARNESS.md` §1 — add `tools/gen-openapi.ts` to the
  file list (and §2.3, next to `make-beginning.py` / `make-ending.py`).
- `harness-files/TARGET-TREE.md` — add `R tools/gen-openapi.ts` to the tools
  section.
- `harness-files/11-docs-evidence.md` — openapi.json rule: regenerated only
  via this tool, never hand-edited (the section that defines `docs/openapi.json`).
- `harness-files/generated-templates.md`, block `## \`docs/CONTRACT.md\`` — no
  change needed; the tool reads CONTRACT §5. (If CONTRACT's template lacks a
  §5 error-code table, add it — the tool cannot invent error codes.)

**Steps.**
1. Write the generator version of the tool from v1's `tools/gen-openapi.ts`,
   generalised: keep the structure (swagger plugin output + deterministic
   CONTRACT overlay for auth, flat error shape, per-endpoint error codes) and
   replace v1's FitClass-specific `ERRORS` table with a clearly marked
   template section: `// TODO(J7): fill from docs/CONTRACT.md §5 — one row per
   operation: [status, code, description]. Never invent a code the CONTRACT
   does not state.` The tool must fail loudly (non-zero exit, named missing
   rows) if the table is empty when run.
2. Add it to BUILD-HARNESS §1 and to TARGET-TREE (`R tools/gen-openapi.ts`).
3. In `11-docs-evidence.md`, add: "`docs/openapi.json` is generated only by
   `tools/gen-openapi.ts` (J7, then re-run at step 8 after any CONTRACT
   change). Never hand-edit `openapi.json`; a hand edit is overwritten without
   warning and the diff is a docs defect."
4. Regenerate with `--freeze` (updates `harness-files/SHA256SUMS`), then
   verify the tool exists in the generated tree and the layout check passes
   on it (see acceptance).

**Acceptance criteria.**
- `ls tools/gen-openapi.ts` exists in the regenerated tree; `grep -n "TODO(J7)" tools/gen-openapi.ts`
  returns ≥ 1 line (the CONTRACT table is a fill-in, not v1's spec values).
- `grep -c "gen-openapi" harness-files/TARGET-TREE.md` ≥ 1 and
  `grep -c "gen-openapi" harness-files/BUILD-HARNESS.md` ≥ 1.
- `python3 tools/check-layout.py --phase step8` on a regenerated tree that
  also contains the B11 files does not list `tools/gen-openapi.ts` as a problem.
- Running the tool with an empty ERRORS table exits non-zero (proves it
  cannot silently ship an empty spec).

**Risk if done wrong.** Copying v1's file verbatim ships FitClass error codes
into the next spec's docs — a wrong spec presented as generated truth. Forgetting
the `--freeze` leaves SHA256SUMS stale and the next generation reports FAIL.

---

## B11 — `/start` creates the record files + LICENSE (never step 8) (§5.1.9)

**Phase:** 1 (allow-list entries — this item also adds TARGET-TREE lines).

**Problem.** `work/checks.md`, `work/jobs/*.md`, `work/INDEX.md`,
`work/usage-log.md` and `LICENSE` did not exist until step 8, so the
check-layout step-8 run failed on 5 problems, 4 of which were files the
harness should have created at `/start` or step 1. Records that the run is
supposed to accumulate from the first job cannot start existing at the last step.

**Evidence (v1).** `reports/FINAL-REPORT.md` §5.1.9;
`reports/DECISIONS.md` D-29 (the 4 fixable items). TARGET-TREE already
requires all of them (`R work/INDEX.md`, `R work/checks.md`,
`R work/usage-log.md`, `G work/jobs/*.md`, `R LICENSE`) — the template is
right; the `/start` behaviour is wrong.

**Files to change.**
- `harness-files/generated-templates.md`, block `## \`.claude/commands/start.md\``
  — the `/start` file-creation steps.
- `harness-files/generated-templates.md` — new block
  `## \`work/templates/INDEX.md\`` (the index template; the templates folder
  today has STATUS, job, checks, break, decision-card — no INDEX template).
- `harness-files/generated-templates.md` — new block `## \`LICENSE\`` (MIT
  license text — copy it from v1's `LICENSE` file, do not retype from memory;
  copyright Felix Le, 2026).
- `harness-files/BUILD-HARNESS.md` §1 — add `work/templates/INDEX.md` and
  `LICENSE` to the file list.
- `harness-files/TARGET-TREE.md` — add `R work/templates/INDEX.md` (next to
  the existing `R work/templates/…` lines) and `A work/jobs/.gitkeep` (see
  step 3 note). Without the TARGET-TREE line, the new template file would
  itself be reported as an unexpected file at the next layout check — the
  file B11 creates to fix a layout failure must not fail layout itself.
- `harness-files/12-ops.md` §2 (`/start` intake) — the scribe's creation list.

**Steps.**
1. In `/start`, after the harness commit and before the first job, the scribe
   creates from templates (copy, never hand-write): `work/checks.md` (header
   + column-order note from `work/templates/checks.md`), `work/usage-log.md`
   (header with the token-proxy calibration from 12-ops.md §4),
   `work/INDEX.md` (from the new template: map of `work/` files + their
   owners), and `LICENSE` (from the new template). Each creation is one line
   in STATUS.
2. Add the `work/templates/INDEX.md` template (sections: STATUS, spec,
   requirements, plan, checks, usage-log, domain/, jobs/, gates/, reviews/,
   breaks/, logs/, raw/, templates/ — each with one line saying what lives
   there and who writes it) and the `LICENSE` template.
3. `work/jobs/` group: the first job file (J1) satisfies `G work/jobs/*.md`.
   `/start` creates the directory with a `.gitkeep` so the path exists from
   the start; add `A work/jobs/.gitkeep` to TARGET-TREE so the placeholder is
   allowed (and removed or left — allowed either way — once job files land).
   Note the early-stop case: if the run stops before J1, the jobs group is
   empty and the step-8 layout check records it as NOT RUN per the early-stop
   rule in TARGET-TREE notes — recorded, not hidden, and not "fixed" by
   weakening the group.
4. Regenerate with `--freeze` (SHA256SUMS gains the new files).

**Acceptance criteria.**
- After a dry-run `/start` (Part C) and before J1, `ls work/` shows
  `checks.md`, `usage-log.md`, `INDEX.md`, and `ls LICENSE` exists.
- `python3 tools/check-layout.py --phase step8` on that tree does not list
  `work/checks.md`, `work/INDEX.md`, `work/usage-log.md`, or `LICENSE` as
  missing.
- `grep -c "work/templates/INDEX.md\|^LICENSE$" harness-files/BUILD-HARNESS.md` ≥ 2
  (both new files are in the §1 list).
- `grep -n "^R work/templates/INDEX.md$" harness-files/TARGET-TREE.md` returns 1 line.
- The LICENSE text is byte-identical to v1's `LICENSE` apart from the year if
  the year changed (`diff` the two files and record the diff, if any).

**Risk if done wrong.** Creating the files with hand-written content instead
of from templates produces four dialects of the same record. Creating them at
step 8 again repeats the v1 failure exactly.

---

## B12 — Kill the listening process by port, never the wrapper PID (§5.1.10)

**Phase:** 3 (preflight batch — the preflight port row is touched by both
B3 and B12).

**Problem.** A fix-job server outlived its `kill` — only the tsx wrapper died
— and kept port 8080, so every later server restart failed with EADDRINUSE
while `/health` still answered 200 from the old server. All kit runs up to
step 7 actually hit that leftover server.

**Evidence (v1).** `reports/FINAL-REPORT.md` §5.1.10;
`reports/break-step7.md` (correction: kit run 1 hit the leftover server, PID
23351; run 2 confirmed the same result on the right server).

**Files to change.**
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/VERIFY.md\`` — guard-proof + breaker server
  lifecycle (source rule in `harness-files/05-verify.md` §4 — keep both in
  sync).
- `harness-files/05-verify.md` §4.
- `harness-files/generated-templates.md`, block `## \`work/templates/job.md\``
  — server start/stop checklist in the job template.
- `harness-files/generated-templates.md`, block
  `## \`.claude/commands/preflight.md\`` — the preflight command table,
  row 3 ("Port 8080 free"): that row's fix column is where the port-based
  kill is written. (The draft cited `14-preflight-checks.md` row #3 for this;
  that file's row #3 is "`test` service runs on the `app` DB" — there is no
  port row in that file at all. Do not edit the wrong file.)

**Steps.**
1. Write the rule once, in VERIFY.md §4 and the job template, for **both**
   operating systems (the event machine is macOS; the v1 run was Linux):
   - Before starting a server on port P: `curl -s http://localhost:P/health`
     must fail with connection refused. If it answers, a leftover server
     holds the port — do not start another one.
   - To stop a server: find the listener **by port** and kill that PID, then
     re-verify the port is refused:
     - macOS: `lsof -ti tcp:<port> | xargs kill` then
       `curl -s http://localhost:<port>/health` (expect connection refused).
     - Linux: `ss -ltnp` to find the listening PID, `kill <pid>`, then the
       same curl check.
   - Never `kill` a tsx wrapper PID and assume the server is down; never
     trust "the process exited" without the port check.
2. Add the same port check to the breaker guard-proof procedure (VERIFY.md
   §4): the proof worktree server is started only after the port-refused
   check, and torn down with the port-based kill + refused re-check.
3. In the preflight command table (row 3, "Port 8080 free"), rewrite the fix
   column to read: "Print what holds the port, kill the listener by port
   (macOS `lsof -ti`, Linux `ss -ltnp`), re-check refused" — the current text
   already prints the holder; add the kill-by-port + re-check.

**Acceptance criteria.**
- `grep -n "lsof -ti\|ss -ltnp" .claude/skills/flow/VERIFY.md work/templates/job.md`
  returns ≥ 1 line in each file, and neither file contains a bare
  "kill the tsx" / "kill <wrapper>" instruction.
- `grep -n "lsof -ti\|ss -ltnp" .claude/commands/preflight.md` returns ≥ 1 line
  (the preflight row-3 fix column).
- Dry-run trap test (Part C): start a server via tsx, kill only the wrapper
  PID, show `/health` still answers 200; apply the documented port-based kill,
  show `curl` now fails with connection refused. Record the transcript in
  `work/raw/` of the dry-run.
- The guard-proof section of VERIFY.md contains the port-refused check before
  start and after stop.

**Risk if done wrong.** A Linux-only command (`ss`) on the macOS event machine
fails with "command not found" at the exact moment a leftover server blocks
the run. A kill-by-PID rule without the re-check repeats the v1 silent
leftover.

---

## B13 — Layout: allow-list the user-ordered `reports/` folder (D-30)

**Phase:** 1 (allow-list entries). **Decision (decided, not open):** option
(a) — add `reports/` to the TARGET-TREE allow-list — is the default, because
Felix's standing order is that the `reports/` folder *stays* (18:35 ET order,
Part A §A2.6) and allow-listing is the only disposition consistent with it.
Escalate to Felix only if option (b) (the handover folder lives elsewhere) is
proposed. Do not re-open this decision in Part C stop rules.

**Problem.** The user-ordered `reports/` handover folder at the repo root
(copies of all necessary reports + an index README linking every number to its
source file + commit SHA, ordered 18:35 ET Fri 2026-12-04 so Felix can feed it
to an AI to reverse-engineer/upgrade his old harness) is not in TARGET-TREE's
root allow-list, so `check-layout.py --phase submit` failed on it: 44 of the
47 submit-phase problems (22× "unexpected top-level entry: reports" + 22×
"unexpected file: reports/*"). The folder stays — it is an explicit user
order, and deleting it would break the handover.

**Evidence (v1).** `reports/DECISIONS.md` D-30 (order recorded in
`work/logs/20261204-1835_handover-order.md`); `reports/gate-G3.md` (layout
exceptions: at the g3 phase, 40 of 42 problems are this one folder);
`reports/FINAL-REPORT.md` §6 (the folder is 22 files, all English).

**Files to change.**
- `harness-files/TARGET-TREE.md` — root allow-list + a group entry.
- `harness-files/generated-code.md`, block `## \`tools/check-layout.py\`` —
  selftest: add a case (reports present → pass; reports absent → still pass).

**Steps.**
1. In the layout block, add `ROOT reports` to the root allow-list and
   `A reports/**` (allowed group, **not** required — the folder exists only
   when the human orders the handover; a run without the order must still pass).
   Place both lines with a comment citing D-30 and the 18:35 ET order.
2. In `check-layout.py` selftest, add two cases: a tree with `reports/README.md`
   + `reports/FINAL-REPORT.md` passes `--phase submit`; the same tree without
   `reports/` also passes.
3. Do not touch the `reports/` content rules: the folder's index README must
   still map every number to its source file + commit SHA (that rule lives in
   Part A / the handover order, not in the layout file).

**Acceptance criteria.**
- `grep -n "^ROOT reports\|^A reports/" harness-files/TARGET-TREE.md` returns
  2 lines.
- `python3 tools/check-layout.py --selftest` prints PASS (including the new cases).
- On the v1 tree (as a regression fixture): the submit-phase problem count
  drops by exactly 44 (47 → 3) when checked against the fixed TARGET-TREE —
  the remaining problems must be exactly D-29, D-32, D-33 (fixed by B10, B14,
  B15) plus nothing else. If the count drops by any other number, the
  allow-list change is too broad or too narrow.

**Risk if done wrong.** Using `R reports/**` (required) instead of `A` makes
every run without a handover order fail layout. Using a bare `ROOT reports`
without the group entry still flags every file inside as unexpected.

---

## B14 — Layout: require `docs/FINAL-REPORT.md` (D-32)

**Phase:** 1 (allow-list entries).

**Problem.** TARGET-TREE's docs allow-list has no `docs/FINAL-REPORT.md`, yet
the task (and the run's own docs) require the final report at exactly that
path. `check-layout.py --phase g3` and `--phase submit` both flag it as
`unexpected file`. The file stays — the task's path is explicit.

**Evidence (v1).** `reports/DECISIONS.md` D-32 (evidence:
`work/raw/g3-layout-g3.txt` + `g3-layout-submit.txt`; TARGET-TREE docs lines
139–155 list no FINAL-REPORT.md); `reports/gate-G3.md` (layout exceptions).

**Files to change.**
- `harness-files/TARGET-TREE.md` — docs section, one line.
- `harness-files/generated-code.md`, block `## \`tools/check-layout.py\`` —
  selftest: add the FINAL-REPORT case (present → pass; absent at g3 → fail).

**Steps.**
1. Add `R docs/FINAL-REPORT.md @g3` to the docs section of the layout block.
   The `@g3` tag is required: an untagged `R` entry is required from step8,
   and the bare v2 scaffold tree cannot contain an event-day file — the
   untagged form makes the scaffold check fail on a file that cannot exist
   yet. Record the entry in the scaffold's expected-missing set (Part C
   §C2.4) with the reason "created at step 8 / G3; required from g3". The
   step-8 visibility this gives up is covered by the B23 doc-reviewer
   Live-status check, which verifies the final report exists at step 8.
2. Add the selftest case.

**Acceptance criteria.**
- `grep -n "^R docs/FINAL-REPORT.md @g3$" harness-files/TARGET-TREE.md` returns 1 line.
- `python3 tools/check-layout.py --selftest` prints PASS.
- On the v1 tree as a regression fixture, the FINAL-REPORT problem disappears
  from the g3/submit outputs (counted in the B13 acceptance run).

**Risk if done wrong.** An untagged `R` breaks the scaffold layout check on
a file that cannot exist before the event day. Tagging it `@g3` without the
expected-missing-set record hides the file from the scaffold check silently —
the record is what makes the tag honest.

---

## B15 — Layout: manual-export exception for the `chat-logs/**/*.jsonl` group (D-33)

**Phase:** 1 (allow-list entries).

**Problem.** `check-layout.py --phase submit` requires the group
`chat-logs/**/*.jsonl`, but no `.jsonl` session files exist when no real
Claude Code ran — on the v1 VM `~/.claude/projects` does not exist and the log
export is manual (`.md` only, which already satisfies
`R chat-logs/all-dialogue.md` + `R chat-logs/session-index.md @submit`). On
the event machine the jsonl files will exist. The template needs a
manual-export exception for the group when no Claude Code sessions exist.
**Never fake `.jsonl` files** to satisfy the check.

**Evidence (v1).** `reports/DECISIONS.md` D-33 (evidence:
`work/raw/g3-layout-submit.txt`: `missing required group: chat-logs/**/*.jsonl`;
`chat-logs/all-dialogue.md` header, manual-export note);
`reports/FINAL-REPORT.md` §5.2 (chat-log export is manual).

**Files to change.**
- `harness-files/generated-code.md`, block `## \`tools/check-layout.py\`` —
  new `--log-mode` flag + selftest cases.
- `harness-files/TARGET-TREE.md` — comment on the jsonl group line (no
  marker change: the group stays required by default).
- `harness-files/11-docs-evidence.md` §4 (chat-log export) — when manual
  mode applies and what it requires instead.
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/SKILL.md\`` (step-9 row) — the submit invocation
  must pass the mode (see step 1). The `--phase submit` invocation lives in
  the flow skill, SKILL.md step 9 ("Before the tag, after `make-ending.py`
  and the chat-log export, run `python3 tools/check-layout.py --phase
  submit`"); without this change the flag would exist in the tool and never
  be passed at the gate.

**Steps.**
1. Add `--log-mode {claude,manual}` to `check-layout.py` (default `claude`).
   The orchestrator decides the mode **before** the step-9 invocation — at
   G3 preparation, when it can test `~/.claude/projects` for session files
   of this run: if the directory exists and holds session files for this run
   → `claude`; otherwise → `manual`. Record the chosen mode + the evidence
   for it in **one place only: `work/STATUS.md`** (the judge-readable record).
   Do NOT decide the mode "at cleanup" — cleanup (`12-ops.md` §6) runs after
   the tag, while the submit check runs before the tag; a mode picked at
   cleanup is too late for the check it governs. Do not record the mode in a
   second location.
   - `claude` mode: the jsonl group is required, unchanged.
   - `manual` mode: the jsonl group is waived, **but** `R chat-logs/all-dialogue.md`
     and `R chat-logs/session-index.md` (already required at submit) must both
     exist, and `all-dialogue.md` must carry the manual-export header note
     (the note v1's file already has). Waiving the group without the two
     `.md` files is a failure.
2. In the SKILL.md step-9 row, change the invocation to
   `python3 tools/check-layout.py --phase submit --log-mode <mode>`, where
   `<mode>` is read from `work/STATUS.md` (the single recording location
   from step 1).
3. Document in `11-docs-evidence.md` §4: manual mode applies only when no
   Claude Code sessions exist (simulation / non-Claude-Code run). It is never
   a convenience opt-out on the event machine.
4. Add selftest cases: manual + no jsonl + both `.md` present → PASS; manual
   + no jsonl + a `.md` missing → FAIL; claude + no jsonl → FAIL; claude +
   jsonl present → PASS.
5. TARGET-TREE: append a comment to the `G chat-logs/**/*.jsonl @submit` line
   naming the `--log-mode manual` exception and the file that defines it.

**Acceptance criteria.**
- `python3 tools/check-layout.py --selftest` prints PASS (including the 4 new cases).
- `check-layout.py --phase submit --log-mode manual` on the v1 tree reports
  no jsonl problem; `--log-mode claude` (default) on the same tree still
  reports `missing required group: chat-logs/**/*.jsonl` (the exception must
  be explicit, never silent).
- The dry-run's step-9 invocation passes the mode recorded in
  `work/STATUS.md` (not just that the tool accepts the flag — the recorded
  mode and the passed mode must match).
- `grep -rn "log-mode" tools/check-layout.py harness-files/11-docs-evidence.md`
  returns ≥ 1 line in each file, and
  `grep -n "log-mode" .claude/skills/flow/SKILL.md` returns the step-9
  invocation.

**Risk if done wrong.** Weakening the group to `A` (allowed) instead of a
flagged exception lets a real event run submit with no session logs at all.
Auto-detecting the mode inside the tool (instead of the orchestrator recording
it) hides the decision from the checks record. Deciding the mode after the
check it governs has already run is no decision at all.

---

## B16 — Remaining-time update after every step (additional.md §1)

**Phase:** 5 (contingency features).

**Problem.** During the v1 run Felix repeatedly had to ask where the day stood
("kịp giờ thi ko", 18:39 ET). Nothing in the harness prints the remaining time
after a step finishes. The additional.md order (19:14 ET) fixes this: after
every step, one line stating the remaining time, computed from the fixed
event-day times and the actual time spent — never a fresh guess, and an
overrun stated plainly instead of silently absorbed.

**Evidence (v1).** `reports/additional.md` §1 (format `"<X>h until done"`,
worked examples: after `/start` + preflight "7h30 until done", after G1 "7h
until done", after the build loop "2h30 until done", after the full break
"1h30 until done", after docs "45 min until done"; overrun example: "J7 ran 1
min over its 10-min box; 45 min until done"). Note the status line in
`harness-files/16-progress-display.md` §1 already shows time-to-freeze
(`2h10 to freeze 16:30`) — this item adds time-to-**done**, a different number;
keep both.

**Files to change.**
- `harness-files/16-progress-display.md` §1a (DONE block) — the new line.
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/DISPLAY.md\`` — same line (DISPLAY.md is generated
  from generated-templates.md; the rule lives in `16-progress-display.md` —
  keep both in sync).
- `harness-files/RUNBOOK.md` ("During the day") — one bullet.
- `harness-files/generated-templates.md`, block
  `## \`.claude/commands/flow-status.md\`` — `/flow-status` prints it too.

**Steps.**
1. In `16-progress-display.md` §1a, add after the `NEXT:` line of the DONE
   block: `REMAINING: <X>h until done` (or `<X> min until done` under an
   hour). Rules, verbatim from additional.md §1:
   - Computed from the fixed event times (scaffold 10:45–11:15, build loop
     11:15–16:30, full break 16:30–17:30, docs-only after 18:15, time up
     19:00) and the actual elapsed time from `date` + `run_start` in STATUS
     (the same one-line `date` computation the DONE block already uses).
   - If a step overran its timebox, the line says so plainly
     ("J7 ran 1 min over its 10-min box; 45 min until done").
   - One line, no paragraph. The human must see it without scrollback.
2. Mirror the rule in generated DISPLAY.md and in the `/flow-status` command
   (which prints the flow map + remaining line on demand).
3. RUNBOOK "During the day": add "After every step the orchestrator prints
   the remaining-time line — you always know where the day stands."

**Acceptance criteria.**
- `grep -n "until done" harness-files/16-progress-display.md .claude/skills/flow/DISPLAY.md`
  returns ≥ 1 line in each file, with the overrun wording present.
- Dry-run: after G1 and after the build loop, the DONE block contains a
  REMAINING line whose arithmetic matches `19:00 − now` within the minute
  (check two steps by hand from the dry-run log).
- The status line's time-to-freeze is unchanged (both numbers present, not
  one replacing the other).

**Risk if done wrong.** Computing the remainder from a fresh estimate each
time (instead of fixed event times minus actual elapsed) lets overruns vanish
into re-estimates — the exact behaviour the order forbids.

---

## B17 — New command: `/speedup` (additional.md §2)

**Phase:** 5 (contingency features; commands batch with B18).

**Problem.** There is no defined way to trade scope for time when the day runs
short. Felix's order (19:14–19:15 ET): typing `/speedup` asks **once** to
confirm, and only on confirmation cuts non-essentials / reduces later steps.
**What to cut is decided by the AI at runtime** — there is no fixed protected
list. The cut priority is ordered, and after cutting the orchestrator states
in one line what was cut and the new expected finish time.

**Evidence (v1).** `reports/additional.md` §2 (confirm-once wording: "Are you
sure you want to speed up? This cuts non-essentials and reduces later steps.";
cut order: (1) never cut the spec's acceptance criteria, any gate verdict,
the final green commit, the push; (2) cut first: second doc-review rounds,
extra docs polish, the walkthrough re-run, load-test repetitions beyond the
first green run; (3) cut next: the architect review on later gates — keep
G1's — the security-breaker on T2/T3 jobs, the full-break second run;
(4) cut last: twist jobs — only if the twist itself is unfinished, never cut a
started twist job halfway; finish it or drop it whole, and say which.
After-cut line: "Cut: doc-review round 2 + load re-run. New finish ~18:40.").

**Files to change.**
- `harness-files/generated-templates.md` — new block
  `## \`.claude/commands/speedup.md\`` (the command file).
- `harness-files/TARGET-TREE.md` — add `R .claude/commands/speedup.md` to the
  `.claude` section (it is a required command file from the next generation on).
- `harness-files/BUILD-HARNESS.md` §1 — add `.claude/commands/speedup.md`
  (it is a `.md` file, so it also needs a block in `generated-templates.md` —
  that is this item's step 1).
- `harness-files/07-stop-rules.md` — new section for `/speedup` (the rule
  lives with the other stop/switch rules).
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/SKILL.md\`` (stop-rules part) — one line pointing
  at the new command, so the orchestrator (which reads SKILL.md before every
  step) is told it exists. (Slash-command discovery works from the command
  file alone — `make-harness-page.py` globs `.claude/commands/*.md` — but the
  pointer is what connects the command to the flow skill; without it the two
  disagree about where the command lives.)
- `harness-files/RUNBOOK.md` ("During the day") — one bullet: when to type it.
- `harness.html` — no code change: `tools/make-harness-page.py` reads
  `.claude/commands/*`, so the new command appears in the commands table
  automatically (verify in acceptance). The contingency-plans *section* of
  `harness.html` is B25, not this item.

**Steps.**
1. Write `.claude/commands/speedup.md`: trigger (human types `/speedup`,
   human-only — the orchestrator never self-triggers it); confirm-once flow
   (ask exactly once, proceed only on confirmation, a "no" ends the command
   with no change); the cut priority list, copied from additional.md §2 in
   full (do not summarise it — the order matters); the after-cut one-liner
   (what was cut + new expected finish time); the record (append the cut list
   + new finish to `work/STATUS.md` and `docs/DECISIONS.md` as a decision row,
   so a later reader knows what was dropped and why).
2. Add the `07-stop-rules.md` section pointing at the command file (rule
   lives in the core file; the command file holds the wording).
3. Add the one-line SKILL.md pointer (stop-rules part) to the command.
4. RUNBOOK bullet: "Running short? Type `/speedup` once — it asks once, then
   cuts non-essentials. The AI decides what to cut at runtime; gates, the
   green commit and the push are never cut."

**Acceptance criteria.**
- Regenerated tree contains `.claude/commands/speedup.md`; `grep -c "speedup" harness-files/TARGET-TREE.md`
  ≥ 1 and `grep -c "speedup" harness-files/BUILD-HARNESS.md` ≥ 1.
- Regenerated `harness.html` contains "speedup" in its commands table
  (grep, no hand edit to the HTML).
- `grep -n "never cut" .claude/commands/speedup.md` returns the never-cut
  list (spec acceptance criteria, gate verdicts, final green commit, push).
- `grep -n "speedup" .claude/skills/flow/SKILL.md` returns the pointer line.
- Dry-run: invoke `/speedup` in a scratch run, decline at the confirm step —
  nothing changes (STATUS identical); invoke again, confirm — the cut list +
  new finish appear in STATUS and DECISIONS, and no gate verdict is touched.

**Risk if done wrong.** A fixed protected list (instead of runtime AI
decision) disobeys the explicit 19:15 ET order and will cut the wrong things
on a different spec. A `/speedup` that proceeds without confirmation can drop
work the human wanted kept.

---

## B18 — New command: `/stop-to-submit` + `tools/make-stop-report.py` (additional.md §3)

**Phase:** 5 (contingency features; commands batch with B17).

**Problem.** There is no defined way to stop mid-day and submit what exists.
Felix's order (19:14 ET): `/stop-to-submit` pauses all build work
immediately, builds an HTML done/not-done report, commits everything on the
current branch, pushes so the judges have the repo link, and reports back in
one line. It never starts new work and never waits for a running job to
finish cleanly — a half-finished job stays uncommitted on its branch and is
listed as NOT DONE.

**Evidence (v1).** `reports/additional.md` §3 (4 steps: HTML report →
commit → push → one-line report; the report lists each job/gate DONE /
NOT DONE, the last green commit, current test counts, any known open defect).

**Files to change.**
- `harness-files/generated-templates.md` — new block
  `## \`.claude/commands/stop-to-submit.md\``.
- `harness-files/generated-code.md` — new block
  `## \`tools/make-stop-report.py\`` (stdlib only, like the other `tools/*.py`).
- `harness-files/generated-code.md`, block `## \`.claude/settings.json\`` —
  one allow line: `Bash(python3 tools/make-stop-report.py:*)`. `settings.json`
  allows Bash per tool, one entry each; without this line the orchestrator
  cannot run the new tool under the settings — the command's report step
  would be denied or prompt.
- `harness-files/BUILD-HARNESS.md` §1 — add `tools/make-stop-report.py`;
  §2 (settings description) — describe the new allow line; §2.3 — add the
  new tool to the `tools/make-*.py` generator list.
- `harness-files/TARGET-TREE.md` — add `R tools/make-stop-report.py`,
  `O stop-report.html`, `ROOT stop-report.html` (the report exists only when
  the command is used — allowed, not required).
- `harness-files/07-stop-rules.md` — new section for `/stop-to-submit`.
- `harness-files/generated-templates.md`, block
  `## \`.claude/skills/flow/SKILL.md\`` (stop-rules part) — one line pointing
  at the new command (same reason as B17 step 3).
- `harness-files/RUNBOOK.md` ("During the day") — one bullet.

**Steps.**
1. Write `tools/make-stop-report.py`: inputs `work/STATUS.md`, `git log`,
   `work/checks.md` (test counts), `docs/DECISIONS.md` (open defects — read
   from the **"Not done, and why" section** of `docs/DECISIONS.md`, which is
   the existing convention; define this source precisely in the tool's
   docstring — the DECISIONS table itself has no "fix" column, so "rows with
   no fix" is not an implementable source). Output: static `stop-report.html`
   at the repo root, dark card theme (`#0b0f14`, same as `beginning.html` /
   `ending.html`), no network. Content: one row per job/gate with DONE /
   NOT DONE, last green commit, current test counts (maker + kit, with the
   raw-file links), open defects. Every number links to its source file.
   `--check` mode: static, zero network (mirror the `make-beginning.py` /
   `make-ending.py` checks).
2. Write `.claude/commands/stop-to-submit.md`: trigger (human-only); steps in
   order — (a) pause all build work immediately, (b) run
   `tools/make-stop-report.py`, (c) commit everything on the current branch
   (no new code; docs-only commit if needed for the report), (d) push,
   (e) one-line report: what was submitted, what is not done, the repo link.
   State explicitly: never wait for a running job; a half-finished job is
   left uncommitted on its branch and listed NOT DONE.
3. Add the `07-stop-rules.md` section + the SKILL.md pointer + RUNBOOK bullet
   ("Must stop now? Type `/stop-to-submit` — it pauses everything, builds the
   done/not-done page, commits and pushes. A half-finished job is listed NOT
   DONE, never finished in a hurry.").

**Acceptance criteria.**
- Regenerated tree contains `tools/make-stop-report.py` and
  `.claude/commands/stop-to-submit.md`; TARGET-TREE contains all three new
  lines (`R tools/make-stop-report.py`, `O stop-report.html`,
  `ROOT stop-report.html`).
- `python3 tools/make-stop-report.py --check` prints PASS (static, zero network).
- `grep -n "make-stop-report" .claude/settings.json` returns the allow line.
- Dry-run: mid-run, invoke `/stop-to-submit` with one job half-finished on
  its branch — `stop-report.html` lists that job NOT DONE, the last green
  commit is the pre-job commit, the report is committed + pushed, and no new
  code commit appears after the invocation.
- `grep -rn "stop-report" harness-files/TARGET-TREE.md harness-files/BUILD-HARNESS.md`
  returns ≥ 1 line in each file.

**Risk if done wrong.** Waiting for the running job "to finish cleanly"
before stopping defeats the command's purpose and burns the time it was
meant to save. Committing the half-finished job to make the report look green
falsifies the submission record.

---

## B19 — README "Built by" block as an outline, not prose (additional.md §4.1)

**Phase:** 4 (layout + docs merge; README/docs-links batch with B20/B21).

**Problem.** The README already has a "Built by" block — but as one run-on
sentence, which Felix called hard to read (20:16 ET order): "Write the whole
block as an **outline** (bulleted list), not as one continuous sentence."

**Evidence (v1).** `reports/additional.md` §4.1 (the block states the app was
built by Claude Code agents under a maker/breaker harness, harness 2.0.0,
with overview links `docs/HARNESS-OVERVIEW.md`, `harness.html`,
`beginning.html`, `docs/agents.html`, `docs/flow.html`, and details
`docs/HARNESS.md`). In v2 the run-on sentence is live in two places:
`README.md` line 14 and `harness-files/generated-templates.md` line 1829 —
identical text, because the root README is generated from the template.
Note: the `docs/HARNESS-OVERVIEW.md` link in that list is removed by B21
(the file ceases to exist); B19 and B21 must land together so the block never
links to a deleted file.

**Files to change.**
- `harness-files/generated-templates.md`, block `## \`README.md\`` — the
  "Built by" block (line ~1829). This is the source; the root README.md is
  regenerated from it.
- `README.md` (repo root) — regenerated copy; verify, do not hand-edit.
- `harness-files/BUILD-HARNESS.md` §2 (README content rule) — one line:
  the block is an outline.

**Steps.**
1. Replace the single-sentence block with the outline (exact wording below;
   adjust only the harness version via the existing `<harness-version>`
   placeholder, and the HARNESS-OVERVIEW link per B21):
   ```markdown
   Built by Claude Code agents under a maker/breaker harness (harness <harness-version>):
   - Overview — flow diagram and every agent:
     - [harness.html](https://<pages-base>/harness.html)
     - [beginning.html](https://<pages-base>/beginning.html)
     - [docs/agents.html](https://<pages-base>/docs/agents.html)
     - [docs/flow.html](https://<pages-base>/docs/flow.html)
   - Details:
     - [docs/HARNESS.md](docs/HARNESS.md)
   ```
   (The `https://<pages-base>/` form is defined by B20; B19 and B20 land
   together. The `docs/HARNESS.md` link stays relative — it is a `.md` file,
   rendered by GitHub, not an HTML page.)
2. Regenerate and confirm the root README.md carries the outline, not the
   sentence.

**Acceptance criteria.**
- `grep -n "Built by Claude Code agents" README.md` shows the block, and the
  block's overview links are bullet lines (no line holds more than one link).
- `grep -c "HARNESS-OVERVIEW" README.md harness-files/generated-templates.md`
  returns `0` after B21 lands (the overview link is gone, not dangling).
- The block is identical in the template and the regenerated root README
  (diff the two regions).

**Risk if done wrong.** Editing only the root README.md leaves the template
sentence in place; the next regeneration restores the run-on form. Landing
B19 without B21 leaves a link to a file B21 deletes.

---

## B20 — Every `.html` link opens the rendered GitHub Page, never raw view (additional.md §4.2)

**Phase:** 4 (layout + docs merge; README/docs-links batch with B19/B21).

**Problem.** Links to `.html` files in the README (and anywhere else) point
at relative paths, which on GitHub open the raw file view — unreadable. Every
such link must open the rendered GitHub Page. The catch: the Pages base URL
depends on the app repo name, which is known only at `/start` (Felix creates
the repo beforehand). The template therefore cannot contain the final URL.

**Evidence (v1).** `reports/additional.md` §4.2; v2's `README.md` lines 14
and 63 link `harness.html`, `beginning.html`, `docs/agents.html`,
`docs/flow.html`, `ending.html` as relative paths. (The same fix was already
applied once for `felix-le/antler-medina-harness`, where GitHub Pages was
enabled and both documentation pages load — the mechanism is proven, it just
isn't in this harness's template.)

**Files to change.**
- `harness-files/generated-templates.md`, block `## \`README.md\`` — all
  `.html` links (lines ~14, ~63 and any others).
- `harness-files/generated-templates.md`, block
  `## \`.claude/commands/start.md\`` — the substitution step (see step 2).
- `harness-files/generate.py` — no code change needed (it only substitutes
  `<harness-version>`; the new placeholder survives generation untouched —
  verify this in acceptance, do not assume it).
- `harness-files/RUNBOOK.md` — event-morning `/start` row + end-of-day table
  (enable Pages).
- `harness-files/BUILD-HARNESS.md` §2 (README content rule) — one line.

**Steps.**
1. In the README template, write every `.html` link as
   `https://<pages-base>/harness.html` (etc.), where `<pages-base>` is a
   literal placeholder. `.md` links stay relative (GitHub renders them).
   Audit the whole template for other `.html` links (`docs/HARNESS.md` and
   any docs template that links an HTML page) and apply the same form.
2. In `/start`, add a step after the repo is known: substitute `<pages-base>`
   with `felix-le.github.io/<app-repo>` (repo name from the git remote) in
   `README.md` and every `.md` file under `docs/` that contains the
   placeholder; record the substitution in `docs/DECISIONS.md` (one row:
   Pages base URL set at /start). The substitution is a plain string
   replacement over the two file sets — never a regeneration (regeneration
   would restore the placeholder).
3. Add a doc-review step-8 check: `grep -rn "<pages-base>" README.md docs/`
   must return nothing (a surviving placeholder means the substitution never
   ran). Put this check in the doc-reviewer agent prompt
   (`generated-templates.md`, `## \`.claude/agents/doc-reviewer.md\``) and in
   `11-docs-evidence.md`.
4. RUNBOOK: event-morning `/start` row — "enable GitHub Pages for the repo
   (Settings → Pages, branch main, root) so the links render"; end-of-day —
   verify one Pages link opens rendered (not raw) before submitting the repo
   link.

**Acceptance criteria.**
- After the fix, no relative `.html` link remains in the README/docs
  templates: `grep -rnE "\]\((harness|beginning|ending)\.html|docs/(agents|flow)\.html\)" README.md docs/ harness-files/generated-templates.md`
  returns `0` lines (the pre-fix form is gone).
- Pages URLs are present: `grep -rn "https://<pages-base>/" README.md docs/`
  in the generated template returns ≥ 1 line (placeholder present before
  `/start`), and `0` lines after a dry-run `/start` (substitution ran).
- Regeneration does not touch the placeholder: generate twice, `grep -c "<pages-base>"`
  is unchanged across runs.
- Dry-run: one Pages URL from the substituted README opens the rendered page
  (needs Pages enabled on the dry-run repo — Part C).

**Risk if done wrong.** Substituting the placeholder at generation time with
a guessed repo name produces links to a repo that does not exist. Forgetting
the step-8 grep lets an unsubstituted placeholder ship to the judges.

---

## B21 — Merge `docs/HARNESS-OVERVIEW.md` into `docs/HARNESS.md`: one canonical doc (additional.md §4.3)

**Phase:** 4 (layout + docs merge; README/docs-links batch with B19/B20).

**Problem.** `docs/HARNESS-OVERVIEW.md` and `docs/HARNESS.md` duplicate each
other. The 20:16 ET order merges them into **one canonical file:
`docs/HARNESS.md`** (`docs/HARNESS-OVERVIEW.md` merges into it, then is
removed): cut duplicated sections (keep one copy), update anything that
changed since the run, delete anything outdated. The final state has exactly
one harness doc. The v1 commit `21b614a` did only the additional.md/README
outline part of this order — the merge itself is still undone.

**Evidence (v1).** `reports/additional.md` §4.3; v1 `docs/HARNESS.md` +
`docs/HARNESS-OVERVIEW.md` both present and overlapping. In v2 the duplicate
is structural: `tools/make-harness-page.py` line 302 writes
`docs/HARNESS-OVERVIEW.md` on every generation, `generate.py` prints
"harness.html + docs/HARNESS-OVERVIEW.md … written", TARGET-TREE requires
both files, and `HARNESS-OVERVIEW` is referenced in `BUILD-HARNESS.md`,
`INDEX.md`, `RUNBOOK.md`, `TARGET-TREE.md`, `generate.py`,
`generated-code.md`, `generated-templates.md` (lines 539, 1829, 1943),
`tools/make-harness-page.py`, `README.md`, and `docs/HARNESS-OVERVIEW.md`
itself.

**Files to change.**
- `harness-files/generated-templates.md`, block `## \`docs/HARNESS.md\`` —
  becomes the merged canonical doc (step 1).
- `harness-files/generated-code.md`, block `## \`tools/make-harness-page.py\``
  — writes the overview into `docs/HARNESS.md` via a marked region (step 2),
  never a second file.
- `harness-files/generate.py` — print message ("harness.html +
  docs/HARNESS.md … written").
- `harness-files/TARGET-TREE.md` — delete `R docs/HARNESS-OVERVIEW.md`.
- `harness-files/BUILD-HARNESS.md` §2.3 — the generator's outputs.
- `harness-files/INDEX.md`, `harness-files/RUNBOOK.md` — references.
- `harness-files/generated-templates.md` — every remaining `HARNESS-OVERVIEW`
  reference (start.md staging list line ~539, README block line ~1829, doc
  index line ~1943).
- `docs/HARNESS-OVERVIEW.md` (repo root) — deleted.
- `docs/HARNESS.md` (repo root) — regenerated merged copy.

**Steps.**
1. Write the merged `docs/HARNESS.md` in `generated-templates.md`: start from
   the current `docs/HARNESS.md` (judge-facing: makers/breakers/judge, flow +
   3 gates, evidence tiers, enforcement table, known limits, §4b defects
   table — still empty in v2, filled by the run) and fold in the overview
   content (flow of the day, work sheet, agents table, commands, safety rules,
   trigger cards) from `docs/HARNESS-OVERVIEW.md`, keeping one copy of each
   section. Mark the generated-overview region with HTML comments:
   `<!-- BEGIN GENERATED OVERVIEW -->` … `<!-- END GENERATED OVERVIEW -->`.
   Delete anything outdated while merging (e.g. any 1.x-only wording); update
   anything that changed since the v1 run (the B1–B20 changes that touch the
   doc: the new commands, the new preflight checks, the new TARGET-TREE lines).
2. Change `make-harness-page.py`: instead of writing `docs/HARNESS-OVERVIEW.md`,
   it refreshes the marked region inside `docs/HARNESS.md` (read the file,
   replace the region, write it back). If the markers are missing, the tool
   FAILs loudly — it must never silently recreate `HARNESS-OVERVIEW.md`.
   Update its docstring, `--check` (asserts `docs/HARNESS.md` exists and
   contains the region + the Mermaid flow; asserts `docs/HARNESS-OVERVIEW.md`
   does **not** exist), and its print message.
3. Update `generate.py`'s print message, `BUILD-HARNESS.md` §2.3, `INDEX.md`,
   `RUNBOOK.md`, and every `HARNESS-OVERVIEW` reference in
   `generated-templates.md` to `docs/HARNESS.md`.
4. Delete `R docs/HARNESS-OVERVIEW.md` from TARGET-TREE and delete
   `docs/HARNESS-OVERVIEW.md` from the v2 root.
5. Regenerate with `--freeze` (the tool changed, so SHA256SUMS changes too).

**Acceptance criteria.**
- `grep -rn "HARNESS-OVERVIEW" --exclude-dir=.git .` in the v2 repo returns
  nothing (historical mentions inside v1's `reports/` are a different repo
  and out of scope).
- `ls docs/` shows `HARNESS.md` and no `HARNESS-OVERVIEW.md`.
- Regenerated `docs/HARNESS.md` contains both the judge-facing sections and
  the Mermaid flow diagram, and contains the `BEGIN GENERATED OVERVIEW`
  markers.
- `python3 tools/make-harness-page.py --check` prints PASS; running the tool
  twice produces identical `docs/HARNESS.md` (idempotent).
- `python3 tools/check-layout.py --phase step8` on the regenerated tree
  passes (no missing/extra HARNESS file).
- The README "Built by" outline (B19) links the merged doc and nothing else
  for details.

**Risk if done wrong.** Deleting the overview file without changing
`make-harness-page.py` resurrects it on the next generation. Merging by
concatenation (instead of de-duplication) ships a doc that contradicts itself
in two sections — worse than two files.

---

## B22 — Small docs corrections from the run: CAPACITY `h` note (D-31) + G3 checklist #9 wording

**Phase:** 4 (docs-only, no generator risk — can land any time after B1).

**Problem (a).** The planner's hot-row hold assumption `h ≈ 0.5 ms` counted
only the DB hold; the G3 measurement is end-to-end drain per write
(5.39 ms = 269 ms race drain ÷ 50 writes), 10× the assumption. Implied
one-row ceiling ≈ 185 writes/s end-to-end vs ≈ 2,000/s DB-only. The race
still finished in 269 ms, far under the 5 s budget, so no app change follows —
but the §2 ceiling estimate does not survive measurement.

**Problem (b).** G3 checklist #9 (503 paths) was FAIL (partial) in v1:
pool-wait 503 proved live twice (kit contention 7×503; argon2 login bursts
17–19×503; never 500), but lock/statement timeout paths were never exercised
live because no API path runs a > 5 s query — every query is one indexed
lookup (~5 ms). The judge accepted it with reason. The checklist as written
will fail the same way on every future run and be re-argued at every G3.

**Evidence (v1).** `reports/DECISIONS.md` D-31; `docs/CAPACITY.md` §4 (race
row + h row); `work/raw/g3-load.txt`
(`[race] statuses=[[409,49],[201,1]] drainMs=269`); `reports/gate-G3.md`
(check #9 FAIL partial + challenge 1; challenge 3: h = 5.39 ms accepted).

**Files to change.**
- `harness-files/generated-templates.md`, block `## \`docs/CAPACITY.md\`` —
  §2 note + §4 measured columns (the template already has §4 assumed-vs-
  measured; add the sentence that measured replaces assumed).
- `harness-files/10-load.md` — the load procedure records both numbers.
- `harness-files/06-judge-rules.md` §10 (check #9) — the rewording
  (generated `JUDGE-RULES.md` mirrors it; keep both in sync).

**Steps.**
1. CAPACITY template §2: add one line next to the `h` assumption: "h counts
   the DB hold only. The measured value (§4) is end-to-end drain per write
   (client fetch + JWT + transaction) and replaces this assumption; do not
   compare them as if they were the same quantity."
2. `10-load.md`: the race procedure records both the drain-derived
   end-to-end `h` and the DB-only estimate, labelled, in CAPACITY §4.
3. Judge-rules §10 check #9: reword the expected evidence to "pool-wait 503
   proved live (≥ 1 occurrence, never 500) + lock/statement timeout paths
   code-reviewed in `api/src/errors.ts` + the coverage gap recorded in
   `gate-G3.md` with the reason (no API path can run a > 5 s query: every
   query is one indexed lookup)". The check passes on that evidence; it no
   longer demands a live slow query that the app cannot produce.

**Acceptance criteria.**
- `grep -n "end-to-end" docs/CAPACITY.md harness-files/10-load.md` returns
  ≥ 1 line in each file.
- `grep -n "code-reviewed" .claude/skills/flow/JUDGE-RULES.md` returns the
  reworded check #9.
- A reader who has only the template can state, without asking, why a
  measured h of ~5 ms does not contradict an assumed h of ~0.5 ms.

**Risk if done wrong.** Rewording #9 into a blanket PASS hides a real gap on
a future spec that *does* have slow queries — the rewording is conditional on
the "one indexed lookup" reason, and the judge must still verify that reason
holds for the day's spec.

---

## B23 — Small correctness fixes: README Live-status freshness + `ending.html` tag wording

**Phase:** 4 (docs-only, no generator risk — can land any time after B1).

**Problem (a).** v1's `README.md` Live status went stale mid-run (said last
green commit `ab84ba0` after the run had moved to `88016bc`, and the "How this
was built" table still showed G3 as "(pending)"). The Live-status rule
already exists (BUILD-HARNESS §2: updated in real time at every job/gate
boundary, scribe rhythm, same as STATUS) — but nothing checks it.

**Problem (b).** v1's `ending.html` said "no submission tag" although the tag
existed — it was generated before the tag was created, and never regenerated.

**Evidence (v1).** `reports/FINAL-REPORT.md` §7 quirks (README stale,
ending.html tag line); `reports/gate-G3.md` §"Missed".

**Files to change.**
- `harness-files/generated-templates.md`, block
  `## \`.claude/agents/doc-reviewer.md\`` — add the Live-status check to the
  doc-review checklist.
- `harness-files/11-docs-evidence.md` §6 — the ending-page rules.
- `harness-files/generated-code.md`, block `## \`tools/make-ending.py\`` — tag
  wording (read the tag if present, else "pending") + a `--tag` input
  (see step 2).
- `harness-files/RUNBOOK.md` end-of-day table — order: generate with tag,
  then commit, then tag, then push.

**Steps.**
1. Doc-reviewer checklist gains: "README Live status line matches
   `work/STATUS.md` (step + last green commit) and `git log` HEAD. A stale
   Live status is a doc-review finding, not a nit."
2. `make-ending.py`: replace the tag line logic — read
   `git tag --points-at HEAD`; if a tag exists print it; else print
   `tag: pending (applied after G3 SUBMIT, before push)`. Never print "no
   submission tag" as a final statement. Add a `--tag` input: the tool
   accepts the tag name as an argument (`--tag submission`, defaulting to
   reading git), so `ending.html` can be generated *with* the tag before the
   tag exists. This resolves the sequencing paradox: the old order (tag →
   regenerate → the file changes → it needs a commit → the tag is no longer
   on HEAD) is not executable. The fixed order is: (1) run
   `python3 tools/make-ending.py --tag submission`, (2) verify `ending.html`
   shows the tag, (3) commit, (4) tag the final commit, (5) push.
3. RUNBOOK end-of-day: reorder to the fixed order in step 2.

**Acceptance criteria.**
- `grep -n "Live status" .claude/agents/doc-reviewer.md` returns the new
  checklist line.
- `grep -n "pending (applied after G3" tools/make-ending.py` returns ≥ 1 line,
  and `grep -n "no submission tag" tools/make-ending.py` returns nothing.
- Dry-run: run `make-ending.py --tag submission` before tagging a scratch
  commit — `ending.html` names the tag; then commit, tag the final commit,
  and confirm the tag points at the commit whose tree contains that
  `ending.html`.

**Risk if done wrong.** A Live-status check that only runs at step 8 catches
staleness after the run instead of at the boundary where it happened — the
check belongs in the doc-review rounds, not only at the end. A tag order that
regenerates after tagging leaves either an uncommitted file or a tag that no
longer marks the final commit.

---

## B24 — Explicitly NOT in this round (simulation-only items)

**Phase:** — (not done; this item is a fence, not work).

These v1 findings are real, but they belong to the simulation, not to the
harness upgrade. Do **not** spend upgrade effort on them; do not let any
other item silently absorb them. If a later agent proposes one, point here.

| # | Item | Why not |
|---|---|---|
| 1 | Docker containers cannot start on this VM (runc `setns` blocked under every driver/flag) | The event machine is Felix's Mac, where Docker works. The VM deviation is documented (D-N1) and covered by the B3 preflight check, which must be proven on the event machine. "Fixing" the VM's container runtime is out of scope. |
| 2 | `manual/db-stop.test.ts` never ran on the VM | Needs Docker to stop the DB container. It runs on the event machine (Part C dry-run, prep step 6). No harness change. |
| 3 | Token/cost accounting (`tools/usage-report.py`, U0/U3/UX) in simulation | No Claude Code usage API exists on this VM; the values are n/a by design. The proxy calibration stays a hypothesis until a real run measures it (RUNBOOK known risks). No code change. |
| 4 | `docker compose up` clean-clone check on the VM | Same as #1. The compose files ship unmodified from the J1 scaffold recipe; the check runs on the event machine (G3 checklist #6). |
| 5 | Faking `chat-logs/**/*.jsonl` files to satisfy layout | Forbidden. The honest fix is the B15 manual-export exception. A fabricated log file is worse than a missing one. |
| 6 | Lock/statement timeout 503 paths exercised live | No API path can run a > 5 s query (one indexed lookup, ~5 ms). Covered by the B22 checklist rewording, not by new code or a test-only slow route (test-only routes are forbidden). |
| 7 | The v1 run's wall-clock gaps (68 min of the 173 min wall clock: status reports to Felix, his replies, the 19:16–19:19 wait, close-out tail) | Human waiting time, not harness time. B16 (remaining-time line) reduces the questions; it does not and cannot remove the waits. |

---

## B25 — Contingency-plans section in `harness.html` (additional.md header + FINAL-REPORT §8.6)

**Phase:** 5 (contingency features).

**Problem.** `reports/additional.md` opens with "These can go into
`harness.html` so the judges see the contingency plans", and FINAL-REPORT §8
item 6 repeats it — but no Part B item implements it. B17 notes only that the
`/speedup` command "appears in the commands table automatically" via
`make-harness-page.py`; B16 (remaining-time) and B18 (`/stop-to-submit`) never
mention `harness.html`. A commands-table listing is not the same as the
contingency-plans section (the §§1–3 prose: the remaining-time rule, the cut
priority, the stop procedure). Without this item the requirement is asserted
in Part C Phase 5 and owned by nobody.

**Evidence (v1).** `reports/additional.md` header; `reports/FINAL-REPORT.md`
§8 item 6.

**Files to change.**
- `harness-files/generated-code.md`, block `## \`tools/make-harness-page.py\``
  — the generator gains a contingency section (see step 1). Never hand-edit
  `harness.html`: it is written by this tool on every generation.
- `harness-files/BUILD-HARNESS.md` §2.3 — the generator's outputs (note the
  new section).

**Steps.**
1. In `make-harness-page.py`, add a "Contingency plans" section to the
   generated `harness.html`, condensing additional.md §§1–3: the
   remaining-time rule (one line after every step, fixed event times minus
   actual elapsed, overruns stated plainly), the `/speedup` cut priority
   (never cut: spec acceptance criteria, gate verdicts, final green commit,
   push; cut first/second/next/last per additional.md §2), and the
   `/stop-to-submit` procedure (pause, HTML done/not-done report, commit,
   push, one-line report; half-finished job listed NOT DONE). The section
   text lives in the generator; the commands table and this section are
   generated together, so they cannot drift apart.
2. Regenerate and confirm the section appears in `harness.html`.

**Acceptance criteria.**
- `grep -n "Contingency" harness.html` returns the section in the
  regenerated `harness.html` (no hand edit to the HTML).
- `python3 tools/make-harness-page.py --check` still prints PASS, and
  running the tool twice produces identical `harness.html` (idempotent).
- The section names all three mechanisms (remaining-time, `/speedup`,
  `/stop-to-submit`) with their one-line rules.

**Risk if done wrong.** Hand-editing `harness.html` is erased by the next
generation. A section that duplicates the command files' wording instead of
condensing it will drift from them — the section must stay short and point at
the command files for the full wording.

---

## Item map (mirrors Appendix 1 — the single phase-ownership table)

- **Unblocks everything:** B1 (restore) → B2 (honest BUILD-REPORT). Nothing
  else can be verified before B1 lands.
- **TARGET-TREE batch (Phase 1 only for the allow-list entries):** B10
  (gen-openapi) + B13 (reports/) + B14 (FINAL-REPORT.md) + B15 (jsonl
  exception — tool + comment). All touch `harness-files/TARGET-TREE.md`
  and/or `BUILD-HARNESS.md` §1; batching them avoids repeated `--freeze`
  churn. The check-layout selftest must be extended once for all of them,
  not once per item. (TARGET-TREE is also edited by B11 in Phase 1, by B21
  in Phase 4 — deletion of the HARNESS-OVERVIEW line — and by B17/B18 in
  Phase 5 — the two new command lines. Those edits are sequential, one per
  phase, never in parallel; each item owns its own lines.)
- **README/docs-links batch (Phase 4):** B19 (outline) + B20 (Pages links) +
  B21 (merge) — all touch the README template and the docs links; land
  together so no link ever points at a deleted file or a raw view.
- **Kit batch (Phase 2, breaker-tests):** B4 + B5 + B6 + B7 + B8 + B9 — all
  touch `breaker-tests/routes.ts` / `framework.test.ts` at the source
  (`generated-code.md`) and `05-verify.md` §5b; verify together with three
  consecutive kit runs (B8's flake rule) and the two dry-run spec shapes
  (B4's 400-spec, B5's public-only spec).
- **Commands batch (Phase 5):** B17 (`/speedup`) + B18 (`/stop-to-submit`) —
  new command files + `07-stop-rules.md` sections + SKILL.md pointers +
  RUNBOOK bullets; verify together in the dry-run (decline-confirm + confirm
  paths for `/speedup`; mid-run invocation for `/stop-to-submit`). B16
  (remaining-time) and B25 (`harness.html` contingency section) land in the
  same phase.
- **Preflight batch (Phase 3):** B3 (container check + DB re-provision) +
  B12 (port-based kill — the preflight port row is touched by both).
- **Docs-only, no generator risk (Phase 4):** B22, B23 — template wording
  only; can land any time after B1.
- **Order note for the implementing agents:** B1 → B2 → (kit batch Phase 2,
  TARGET-TREE batch Phase 1, commands batch Phase 5, preflight batch Phase 3
  — in phase order, not in parallel across phases that share a source file)
  → (README/docs batch Phase 4) → B22/B23 → Part C dry-run + final freeze.
  Part C owns the final sequence and the gates; this part only states the
  dependencies.

---

# Part C — Execution guide for the AI agents that will upgrade harness v2

**Audience:** any AI agent that picks up this plan later. You do not need to have read the v1 reports first — everything you need to execute is in this file, plus the work items in Part B and the context in Part A. If this file and Part B disagree on a file path or a command, stop and ask Felix (see §C4).

**Target repo:** `felix-le/felix-harness-v2`, branch `main`, single commit `5534eea "init"` (2026-12-04). Local read-only reference copy: `~/workspace/felix-harness-v2-read`. Do your upgrade work in a fresh clone / worktree of that repo, never in the read-only copy.

**Reference repo (read-only, never edit):** `felix-le/felix-harness-v1`, HEAD `21b614a`, tag `submission` at `36cb103`. Its evidence lives in `reports/` (22 files, all English, every number traced to a source file + commit SHA — see `reports/README.md`).

**Source of truth for the v1 evidence cited here:**

| Claim | Source |
|---|---|
| Total job time 105 min; wall clock ~173 min (17:17 → ~20:10 ET, 2026-12-04) | v1 `reports/FINAL-REPORT.md` §6, `docs/TIMELINE.md` |
| 10 harness errors to fix (FINAL-REPORT §5.1, items 1–10) | v1 `reports/FINAL-REPORT.md` §5.1 |
| Recommendations in priority order (§8) | v1 `reports/FINAL-REPORT.md` §8 |
| Contingency plans (remaining-time, `/speedup`, `/stop-to-submit`, README outline, GitHub Pages links, merge HARNESS docs, contingency section in `harness.html`) | v1 `reports/additional.md` |
| Gates G1 PASS (17:28), G2 PASS (19:06), G3 SUBMIT (20:02), 0 escalations | v1 `reports/gate-G1.md`, `gate-G2.md`, `gate-G3.md` |
| Maker suite 62/62; load 5/5 (sustained p95 6.9 ms, spike p95 5.5 ms, race 1×201 + 49×409); kit 11/17 | v1 `reports/FINAL-REPORT.md` §7, `reports/gate-G3.md` |
| Layout `--phase submit` FAIL, 47 problems, 4 root causes D-29/D-30/D-32/D-33 | v1 `reports/gate-G3.md` ("Layout exceptions") |
| Generator rules, file list (§1), checks (§3) | v2 `harness-files/BUILD-HARNESS.md` |
| Operator flow: generate → re-check → dry-run → event day | v2 `harness-files/RUNBOOK.md` |

**The single most important fact about v2's current state (verified by `git ls-tree -r --name-only HEAD`):** the committed tree has 75 files and **zero files under `.claude/`**, and is also missing `.gitignore`, `.dockerignore`, `.env.example` — even though `MANIFEST.sha256` (72 lines) and `harness-files/SHA256SUMS` list all of them. The harness as committed **cannot run**: `/start`, `/preflight`, the hooks and the flow skill all live in `.claude/`. The generation source is intact (`harness-files/generated-code.md` + `generated-templates.md`), so the files can be regenerated — that is Phase 0 below, and it comes before everything else.

**Second important fact:** v2's `BUILD-REPORT.md` says "Files: 72 — SHA check vs harness-files/SHA256SUMS: PASS". That describes the output of the generate run on 2026-12-04T16:56:07-05:00, **not** the tree that was actually committed. Never trust the report over the tree. Every verification in §C2 checks the committed tree.

---

## C1. Execution order, dependencies, and what can run in parallel

Work items are defined in Part B, identified by their v1 finding IDs (D-21 … D-33, plus FINAL-REPORT §5.1 items 1–10). The phases below are the only sanctioned order. Do not reorder phases without asking Felix. Every B-item belongs to exactly one phase — the single authoritative table is Appendix 1; this section states the same assignment in prose.

### Phase 0 — Restore `.claude/` + the 3 missing dotfiles (BLOCKING, first, alone)

**Items:** B1. (B2's generator edit lands in the Phase 1 pass; its in-place
verification line is appended right after B1 — B2 sits on the Phase 0/1
boundary.)

**Why first:** nothing else can be verified without it. The hook selftest, the preflight command, the flow skill, and the layout check all live in `.claude/` or depend on it. Any kit/generator fix made before this phase cannot be tested.

**What to do (exact procedure — do not improvise):**

1. Find out why the files are missing. Run `git show --stat 5534eea` and check whether any `.gitignore` that existed at commit time could have excluded `.claude/`. Record the finding in `docs/DECISIONS.md` — the single durable recording location; the phase-0 commit message body and the handover report (§C6) reference that row, they do not duplicate it. If the cause cannot be determined from the repo, write "cause unknown — restored by regeneration, see step 2" and move on; do not spend more than 15 minutes on this.
2. Regenerate into a scratch directory **outside** the repo (the generator refuses to generate into the repo root — that refusal is by design, do not work around it):
   ```bash
   python3 harness-files/generate.py --out /tmp/v2-regen
   ```
3. Verify the regenerated tree against the manifest before copying anything (see §C2.1). If the SHA check fails, STOP — do not copy, ask Felix (§C4).
4. Copy **only the missing files** from `/tmp/v2-regen/` into the repo root: the whole `.claude/` tree (32 files), `.gitignore`, `.dockerignore`, `.env.example`. Do not copy anything else; do not overwrite any file that already exists in v2.
5. Run the full verification set in §C2.2. All of it must pass before Phase 0 is declared done.
6. Commit as one commit: `fix: restore missing .claude/ + dotfiles (regenerated from harness-files, SHA verified)`.

**Parallelism:** none. Phase 0 is strictly sequential and blocks all other phases.

### Phase 1 — Generator-source fixes (sequential, one pass)

**Items:** B2 (boundary — generator edit here), B10, B11, B13, B14, B15.

**Scope (from FINAL-REPORT §5.1 + §8):** B10 (add `tools/gen-openapi.ts` to
the TARGET-TREE tools allow-list), B13 (add `reports/` to the TARGET-TREE
allow-list — option (a) is the decided default; escalate only if option (b)
is proposed, see §C4), B14 (add `docs/FINAL-REPORT.md @g3` to the docs
allow-list), B15 (the `--log-mode` exception for the jsonl group, including
the SKILL.md step-9 invocation), B11 (create `work/checks.md`,
`work/jobs/*.md`, `work/INDEX.md`, `work/usage-log.md`, `LICENSE` at `/start`,
not at step 8), B2 (BUILD-REPORT honesty: generator text, check 12, duplicate
"9" renumbering, header correction). **All allow-list entries (B10/B13/B14/
B15) are done in this phase only — not in Phase 4, not in both.**

**The rule that governs this whole phase — read it twice:**

> **All fixes to generated files are made in the generation source, never in the generated copy.** The source is `harness-files/generated-code.md` (non-md files, byte-exact, one fenced block per file) and `harness-files/generated-templates.md` (md files, verbatim). Edit the fenced block for the file you are fixing, then regenerate and verify. Never hand-edit a file under `.claude/`, `breaker-tests/`, `tools/`, or a generated doc and call it done — the next regeneration would silently erase your fix, and that is exactly how D-24 happened.

Concretely, for each fix:

1. Edit the fenced block in `generated-code.md` or `generated-templates.md` (and `harness-files/TARGET-TREE.md` for allow-list fixes — TARGET-TREE is itself a source file, read by `tools/check-layout.py`).
2. Regenerate to a scratch dir: `python3 harness-files/generate.py --out /tmp/v2-regen-<item>`.
3. Diff the regenerated dir against the current repo tree. The diff must show **only** your intended change. Any other diff is a regression — stop and investigate.
4. Copy the changed generated files into the repo, run the verification for that item (§C2.3), commit one commit per item.

**Why Phase 1 before Phase 2:** the breaker-kit fixes in Phase 2 also live in `generated-code.md` (the kit is generated). Phases 1 and 2 edit the same source file, so they must **not** run in parallel on the same checkout. Run them sequentially in one pass, or split them only by fenced-block ownership with a merge step that re-runs the full verification. Sequential is the default; do not parallelise to save time.

### Phase 2 — Breaker-kit fixes (after Phase 1, sequential)

**Items:** B4, B5, B6, B7, B8, B9.

**Scope:** D-21/D-23 (kit must read the expected status for malformed ids from PROFILE/CONTRACT instead of hard-coding 404), D-21 PROFILE (kit must work with any id route and skip token cases when no id route is auth-required), D-24 (generator must emit exactly one `PROFILE` in `breaker-tests/routes.ts` — the fix is the guard + instruction + collection smoke check, BUILD-HARNESS §3 check 13, per B6), D-25 (contention probe must pre-create tokens once, then run the contended writes — never 50 fresh argon2 register+login in parallel during setup), D-26 (NUL-byte test: raise its timeout and/or run it before the contention test), D-27 (docs must name the exact vitest commands; never a bare `vitest run tests/` that substring-matches `breaker-tests/`).

**Constraints:**

- All kit code changes go into `generated-code.md` first (same rule as Phase 1), then regenerate. The kit files in `breaker-tests/` at the repo root are generated output.
- Kit fixes must stay **spec-agnostic**: the kit may not hard-code any route, status, or id format from the v1 FitClass rehearsal spec. Every spec-dependent value comes from `breaker-tests/routes.ts` PROFILE or from CONTRACT at run time. If a fix only works for the FitClass spec, it is the wrong fix — stop and rethink.
- The D-25 fix changes probe behaviour, not app behaviour. Do not touch any app code (there is no app in v2 yet — see §C5).
- Verify each kit fix with the helpers selftest and a kit collection check (see §C2.3), not only by reading the code. A kit that does not collect is the D-24 failure mode.

### Phase 3 — Preflight hardening (after Phase 2; can overlap Phase 4's docs-only work)

**Items:** B3, B12.

**Scope:** FINAL-REPORT §5.1 item 1 (preflight must run a real container — e.g. `docker run --rm hello-world` — a `docker info` version check alone is a false PASS) and the DB re-provision step (after the 19:10 VM service restart wiped the data directory in v1, the run state lived in git but the DB did not survive — the DB-exists assertion and the re-provision procedure live in the J1 scaffold checklist and in `12-ops.md` §4, per B3); item 4's collection smoke check — its single home is BUILD-HARNESS §3 check 13 (B6), invoked at generation time and again at J1 after PROFILE is filled; item 10 (kill the *listening* node PID via `ss -ltnp`, never just the tsx wrapper; add a pre-run port check to the breaker workflow).

**Constraints:**

- Preflight changes live in `.claude/commands/preflight.md`, which is generated from `generated-templates.md` — same source-first rule as Phase 1. Edit the template, regenerate, verify.
- **VM vs Mac:** this VM cannot run Docker containers (daemon runs only with `--iptables=false --bridge=none`; overlay/vfs fail in runc). A real-container preflight check **cannot PASS on this VM**. That is expected, not a failure of your fix. Record it as `NOT RUN (VM cannot run containers — Mac-only check)` with the evidence tier `hypothesis`/`NOT RUN`, never as PASS. The check must be proven on Felix's Mac (the event machine) — see §C6 handover and §C7.
- **Parallelism:** Phase 3's code changes are in `generated-templates.md` (preflight command) and in the kit/docs (kill-listener rule). The docs part may run in parallel with Phase 4. The preflight-command part must not run in parallel with Phase 1/2 edits to the same source file.

### Phase 4 — Layout allow-list is DONE in Phase 1; this phase is docs merge + README + Pages links + docs corrections

**Items:** B19, B20, B21, B22, B23.

**Scope:** the additional.md §4.3 merge (`docs/HARNESS-OVERVIEW.md` merges into `docs/HARNESS.md` as the single canonical harness doc — cut duplicates, update what changed, delete what is outdated; the final state has exactly one harness doc), additional.md §4.1 (README "Built by Claude Code agents under a maker/breaker harness (harness 2.0.0)" block written as an **outline**, not prose), additional.md §4.2 (every link to an `.html` file must point at the rendered **GitHub Pages** URL, never the raw file view), B22 (CAPACITY `h` note + G3 checklist #9 rewording), B23 (README Live-status freshness check + `ending.html` tag wording with `--tag`).

**Constraints:**

- The HARNESS merge is a template change: `docs/HARNESS.md` and `docs/HARNESS-OVERVIEW.md` are generated from `generated-templates.md`, and `docs/HARNESS-OVERVIEW.md` is also written by `tools/make-harness-page.py`. Decide and document in the commit message which generator owns the merged doc, and update the other one so it does not resurrect the deleted file on the next regeneration. After your change, regenerate to a scratch dir and confirm `docs/HARNESS-OVERVIEW.md` is **not** regenerated.
- The README "Built by" block is also a template change (`README.md` is generated). Same source-first rule.
- Layout verification for this phase follows the per-tree definition in §C2.4 (not a blanket "0 problems on the repo tree").

### Phase 5 — Contingency features (last; after Phases 1–4)

**Items:** B16, B17, B18, B25.

**Scope (from v1 `reports/additional.md` §§1–3, ordered by Felix):**

1. **Remaining-time updates after each step** — after every step the orchestrator updates the remaining time in one line (`"<X>h until done"`, minutes when under an hour), computed from the event-day fixed times (scaffold 10:45–11:15, build loop 11:15–16:30, full break 16:30–17:30, docs-only after 18:15, time up 19:00) and actual time spent so far. An overrun is stated plainly ("J7 ran 1 min over its 10-min box; 45 min until done"), never silently absorbed.
2. **`/speedup`** — on Felix typing `/speedup`, ask **once** to confirm, then cut non-essentials / reduce later steps. **What to cut is decided by the AI at runtime** (Felix, 19:15 ET) — there is no fixed protected list. Priority order for cutting: (a) never cut the spec's own acceptance criteria, any gate verdict, the final green commit, the push; (b) cut first: second doc-review rounds, extra docs polish, walkthrough re-runs, load-test repetitions beyond the first green run; (c) cut next: architect review on later gates (keep G1's), security-breaker on T2/T3 jobs, full-break second run; (d) cut last: twist jobs (only if unfinished — never cut a started twist job halfway; finish it or drop it whole, and say which). After cutting, state in one line what was cut and the new expected finish time.
3. **`/stop-to-submit`** — pause all build work immediately; build an HTML report (`harness.html` or standalone `stop-report.html`) listing done vs not-done items, last green commit, current test counts, open defects; commit everything on the current branch; push to GitHub; report back in one line. Never starts new work, never waits for a running job to finish cleanly — a half-finished job stays uncommitted on its branch and is listed as NOT DONE.
4. **Contingency section in `harness.html`** (B25) — the §§1–3 prose (remaining-time rule, cut priority, stop procedure) in the generated `harness.html`, so the judges see it.

**Where these live:** the two commands live in `.claude/commands/` (`speedup.md`, `stop-to-submit.md`) + `07-stop-rules.md` sections + a one-line pointer in the stop-rules part of `.claude/skills/flow/SKILL.md` (so the orchestrator, which reads SKILL.md before every step, is told they exist). The remaining-time rule lives in `16-progress-display.md` / generated `DISPLAY.md`. The contingency section lives in `harness.html` via `tools/make-harness-page.py` (B25).

**Why last:** these are new behaviour, not fixes. They must be built on top of the fixed generator/kit/preflight, and their verification (dry-run, §C2.5) needs everything else green first.

### Phase 6 — Full dry-run verification (last, after all phases)

**Items:** (verification only — no new B-item).

Run the RUNBOOK prep step 6 dry-run in a scratch folder made the same way (`python3 harness-files/generate.py --out run-dry`): `/preflight`, `/start` with an **empty private test repo** + a sample spec (never the real event spec — there is none yet — and never the v1 FitClass spec as if it were the real one; a clearly-labelled sample spec only), `/twist` with text and with a path. Expectations: READY, pushed to the test repo, Part 2 only in `work/`. See §C2.5.

### Parallelism summary

| Work | May run in parallel with | Must NOT run in parallel with |
|---|---|---|
| Phase 0 restore | nothing | everything |
| Phase 1 generator fixes | nothing (single pass) | Phase 2, Phase 3 command edits, Phase 4 template edits (all touch `generated-*.md`) |
| Phase 2 kit fixes | nothing on the same checkout | Phase 1 (same source file) |
| Phase 3 preflight command | Phase 4 docs-only prose | Phase 1/2 (same source file) |
| Phase 4 docs merge / README | Phase 3 docs-only parts | Phase 1/2 (template source) |
| Phase 5 contingency | nothing | all earlier phases (builds on them) |
| Phase 6 dry-run | nothing | all earlier phases |

Rule of thumb: **if two items edit the same source file (`generated-code.md` or `generated-templates.md`), they are sequential. If they edit different files, they may run in parallel.** When in doubt, run sequentially — a bad merge in the generator source costs more than the time saved.

---

## C2. Verification after every item

**General rule (from CLAUDE.md hard rule 3): every claim carries an evidence tier — `ran`, `read`, or `hypothesis`. A check that did not run is `NOT RUN`, never "pass".** Paste the actual command output into the verification record (§C2.6); never summarise a check from memory.

### C2.1 Phase 0 verification — regenerate + SHA check

Run from the repo root, before copying anything:

```bash
python3 harness-files/generate.py --out /tmp/v2-regen
```

Expected output (per RUNBOOK prep step 2): `generated 72 files … SHA PASS` plus `harness.html + docs/HARNESS-OVERVIEW.md: written` and `harness-files/` copied into the output dir. (After B21 lands, the print message and the written file change to `docs/HARNESS.md` — this expectation describes the pre-B21 tree.) If the output says anything else, stop and investigate. Express the expectation as "equals the BUILD-HARNESS §1 count" with the concrete values alongside: **72 files** at restore time; **78 files, MANIFEST 78 lines, `.claude/` 34 files** after the plan's additions land (B10 +1, B11 +2, B17 +1, B18 +2).

Then verify the regenerated tree against the manifest:

```bash
cd /tmp/v2-regen && sha256sum -c MANIFEST.sha256
```

Expected: every listed file reports `OK`, zero `FAILED`. Also confirm the count: `wc -l MANIFEST.sha256` must be 72 (78 after the plan's additions), and `find .claude -type f | wc -l` must be 32 (34 after B17/B18 add the two new command files). Evidence to keep: the full `sha256sum -c` output saved per §C2.6.

After copying the missing files into the repo, run the §C2.2 set.

### C2.2 Baseline checks — run after Phase 0 and after EVERY later phase

These are the BUILD-HARNESS §3 checks that can run without a live session or Docker — named here by name, not by bare number, because the numbering changes during this upgrade (B2 renumbers the duplicated second "9" to 11 and adds check 12; B6 adds check 13; B9 adds check 14; before B2 lands, "check 9" is ambiguous — it means the `export-chat-logs.py --selftest` one). Run them from the repo root, in this order, and record all outputs:

```bash
bash .claude/hooks/selftest.sh
# Expected: 11/11 PASS

node breaker-tests/helpers.selftest.ts
# Expected: 13/13 PASS

python3 tools/make-beginning.py --check
# Expected: PASS make-beginning.py --check (… zero network)

python3 tools/make-ending.py --check
# Expected: PASS make-ending.py --check (… zero network, verdict fixture 4/4, ET time)

python3 tools/make-harness-page.py --check
# Expected: PASS make-harness-page.py --check (agents=…, commands=…, steps=…, zero network)
# Note: --check builds in memory and writes nothing.

python3 tools/check-layout.py --selftest
# Expected: PASS check-layout.py --selftest

python3 tools/export-chat-logs.py --selftest
# Expected: PASS (including the dialogue selftest: multi-session, session switch, redact, one-line summary)
```

**Pass bar:** all seven must PASS. A single FAIL blocks the phase — do not commit, do not move on. If a check fails only because Docker cannot run on this VM, that is not a PASS; record it as `NOT RUN (VM cannot run containers — Mac-only)` and keep it open in the handover report.

### C2.3 Per-item verification (Phases 1–3)

For every item, in addition to §C2.2:

1. **Regeneration diff check (mandatory for any generator-source edit):**
   ```bash
   python3 harness-files/generate.py --out /tmp/v2-regen-<item>
   diff -r /tmp/v2-regen-<item> <repo-root> --exclude=.git --exclude=run --exclude=run-dry --exclude=run-*.tgz
   ```
   Expected: the diff shows **only** the files your item intended to change, and within them only the intended lines. Any other diff is a regression — stop.
2. **Item-specific check:**
   - D-24 (single PROFILE): `grep -c '^export const PROFILE' breaker-tests/routes.ts` must print `1` (anchored — the unanchored form also matches the two commented example declarations and prints 3). Also run a kit collection check — `npx --prefix breaker-tests vitest list` (Vitest 3.2.7 — that version has a `list` subcommand and no `--collect` or `--list` flag; if the version changes, re-verify the command first) from the repo root must list the kit files without a collection error. In v1 the duplicate PROFILE meant the kit **never ran** before the fix and the J1 "18 failed" line was a collection error, not test failures — a collection check is the regression test for this item.
   - D-21/D-23 (malformed-id status from CONTRACT): add or run a probe that sets PROFILE's malformed-id expectation to 400 and confirms the kit expects 400, then to 404 and confirms the kit expects 404. The kit must not contain a hard-coded `404` for malformed ids — `grep -rn "404" breaker-tests/framework.test.ts` must show no malformed-id expectation that is not read from PROFILE. The 431 leg of the 20,000-char test stays untouched.
   - D-25 (contention probe): the probe has exactly one token-creation call **site**, in `beforeAll`, and zero `getToken()` calls inside the parallel write loop. Verify by reading the code (`read` tier) and by the dry-run PROFILE review (a PROFILE whose `run` mints a token fails the review; one whose `run` uses the passed token passes). If no app is available, record the `ran` part as NOT RUN with the reason.
   - D-26 (NUL-byte test): confirm the test's timeout value in code and its position relative to the contention test (before it, or with a raised timeout). Record both.
   - D-27 (exact vitest commands): the unified grep `grep -rn "vitest run tests/" docs/ .claude/ harness-files/ --include="*.md"` must return zero bare invocations outside the forbidden-list lines in VERIFY.md itself (the exclusion is stated here and in B9); every vitest command named in docs must name exact files or run from `breaker-tests/`.
   - D-29/D-32 (allow-list): after the fix, `python3 tools/check-layout.py --phase step8` must not list `tools/gen-openapi.ts` or `docs/FINAL-REPORT.md` as a problem on a tree that contains them (see §C2.4 for the per-tree rule).
   - Preflight real-container check: confirm the check exists in the generated `.claude/commands/preflight.md` (regenerated copy), and record it as NOT RUN on this VM with the Mac-only note (§C1 Phase 3).
   - Kill-listener rule: confirm the rule text exists in the breaker workflow docs and names `ss -ltnp` explicitly (and `lsof -ti` for macOS).
3. **Commit only after 1 + 2 pass.** Commit message format: `<type>: <finding-id> <subject>` (e.g. `fix: D-24 generator emits exactly one PROFILE`). Stage explicit files only (`git add <paths>`, never `git add -A`).

### C2.4 Layout verification (Phase 4 and final) — per-tree definition

The layout check means different things on different trees. Do not apply a
blanket "0 problems" bar to a tree that cannot satisfy it.

- **On the bare v2 scaffold tree** (pre-event: no `api/`, no `tests/`, no run
  records, no event-day files): the layout run must list **only** entries
  from the expected-missing set below, and **zero** unexpected-file problems
  and **zero** problems for the fixed items (`tools/gen-openapi.ts`,
  `docs/FINAL-REPORT.md`, `reports/`, the jsonl group in manual mode, the
  `work/` record files). Expected-missing set (event-day-only files, all
  documented, none a defect): `Dockerfile`, `docker-compose.yml`,
  `package.json`, `package-lock.json`, `tsconfig.json`, `beginning.html`,
  `LICENSE`, `G api/src/**/*.ts`, `G tests/**/*.test.ts`, `R work/STATUS.md`,
  `R work/spec.md`, `R work/requirements.md`, `R work/plan.md`,
  `R work/checks.md`, `R work/usage-log.md`, `R work/INDEX.md`,
  `G work/domain/*.md`, `G work/jobs/*.md`, `G work/gates/*.md`,
  `G work/reviews/*.md`, `G work/breaks/*.md`, `G work/raw/*`,
  `R docs/openapi.json`, `R docs/FINAL-REPORT.md` (tagged `@g3` per B14 —
  recorded here with the reason "created at step 8 / G3; required from g3").
- **Full 0-problem PASS** is proven only on a **submission-shaped fixture
  tree**: the v1 tree with the B10/B13/B14/B15 fixes applied (the plan
  already uses the v1 tree as a regression fixture in B13/B14/B15), or the
  Phase 6 dry-run tree. On that tree:

```bash
python3 tools/check-layout.py --phase step8
# Expected: PASS check-layout.py --phase step8 (spec-public=…)

python3 tools/check-layout.py --phase g3 --clean-clone
# Expected: PASS (pre-G3 checklist form; run at the end, §C2.5)

python3 tools/check-layout.py --phase submit
# Expected: PASS check-layout.py --phase submit, 0 problems
```

Reference point: v1's `--phase submit` FAILED with 47 problems from 4 root causes (D-29, D-30, D-32, D-33). The target for the fixture tree is **0 problems**. The only acceptable exception is a file/folder Felix explicitly ordered to keep that cannot be allow-listed — and then it must be (a) allow-listed if at all possible, or (b) recorded as a documented layout exception in the handover report with the order that created it, never silently waived.

Note: `--phase submit` in v1 also surfaced D-33 (`chat-logs/**/*.jsonl` group missing — simulation-only, no real Claude Code sessions). In v2, do not invent fake `.jsonl` files to satisfy the check. If the check requires the group and no real sessions exist yet, use the B15 `--log-mode manual` exception with the mode recorded in `work/STATUS.md`, not as a PASS.

### C2.5 Dry-run verification (Phase 6)

Follow RUNBOOK prep step 6 exactly, in a scratch folder (`run-dry/`, made the same way as `run/`):

```bash
python3 harness-files/generate.py --out run-dry
```

Then, in `run-dry/`: `/preflight` → expect `PREFLIGHT: READY` (+ `beginning.html` written); `/start` with an **empty private test repo** + a clearly-labelled **sample spec** → expect the harness committed on top of the init commit, spec saved to `work/spec.md`, and the brief confirmation; `/twist` with text and then with a path → expect Part 2 only saved in `work/` (Part 3 grading hints must never land in `work/`).

Record: the preflight log (`work/logs/*_preflight.md`), the `/start` commit SHA, and the twist delta file. Any deviation from the expected outputs is a defect in the upgrade — log it, fix it, re-run the dry-run step that failed. Do not declare Phase 6 done on a partial dry-run.

Also re-run the BUILD-HARNESS §3 checks that need a live session (checks 2, 4, 5, 6, 7) during this dry-run and record which ones passed, which are NOT RUN on this VM (Docker), and which need the Mac. Also confirm the B25 contingency section is present in the regenerated `harness.html` and that `make-harness-page.py --check` still passes.

### C2.6 Evidence — what to save, and where

For every phase and every item, save:

- The exact commands run and their full output (paste, do not summarise) in `improvement/evidence/<phase>-<item>/` inside v2 (create the folder in the upgrade branch, not in `main` until the batch merge — see §C4). One file per check, named after the check (e.g. `selftest-11-11.txt`, `sha-check.txt`, `check-layout-step8.txt`, `check-layout-submit.txt`, `helpers-selftest-13-13.txt`).
- The commit SHA for every item commit, listed in the handover report (§C6) next to the item.
- For anything marked NOT RUN: the reason, the machine it needs (VM vs Mac), and the evidence tier (`NOT RUN`, never "pass").

Do not save evidence only in chat. Chat is not the record; the `improvement/evidence/` folder is.

---

## C3. Suggested timeboxes (estimates — read the caveat)

**Caveat, stated once so it is not mistaken for a measurement:** the v1 runtimes (total job time 105 min; G3 18 min; step 8 docs 14 min; build loop J1–J7 37 min — FINAL-REPORT §6) describe a **test run of the harness**, not a harness upgrade. Upgrading the harness is different work: it is generator-template surgery plus verification, not writing an app. The numbers below are planning estimates for that different work, not measurements. If an item runs over its box by more than 50%, stop, record why, and re-estimate before continuing — do not silently absorb overruns (additional.md §1 rule, applied here too).

| Phase | Suggested box (agent work time) | What dominates the time |
|---|---|---|
| Phase 0 — restore `.claude/` + dotfiles | 30–45 min | Regeneration + SHA verification + baseline checks; the copy itself is minutes |
| Phase 1 — generator-source fixes | 60–90 min | One regeneration + diff review per item; the TARGET-TREE / `reports/` work is decided (option (a) default, §C4) |
| Phase 2 — breaker-kit fixes | 60–90 min | D-25/D-26 need careful probe redesign; D-21/D-23 need the PROFILE-reading plumbing |
| Phase 3 — preflight hardening | 30–60 min | Writing the real-container + DB re-provision checks; the Docker part can only be verified on the Mac |
| Phase 4 — layout + docs merge | 45–60 min | The HARNESS merge (cut duplicates, update, delete outdated) is the slow part; the README outline is quick |
| Phase 5 — contingency features | 45–60 min | `/speedup` and `/stop-to-submit` need precise command/skill wording; `harness.html` generator update |
| Phase 6 — full dry-run | 60–90 min | The `/preflight → /start → /twist` walkthrough plus recording evidence |
| **Total** | **~5.5–8.25 hours of agent work (330–495 min)** | Wall clock will be longer: approvals, Felix's replies, and any Mac-only verification are not in this total |

If the whole upgrade must fit one session, do Phases 0–2 first (the harness must run and the kit must be correct); Phases 4–5 can be deferred to a second session, but Phase 6 must run after whatever the last completed phase is. Never skip Phase 6.

---

## C4. Stop rules — when to stop and ask Felix, when to decide alone

### STOP and ask Felix (do not proceed, do not guess)

1. **Any push to `main`, and any merge.** No upgrade work lands on `main` without Felix's explicit go-ahead, given once for the whole batch (see "Approvals" below). Work on a branch; ask once at the end.
2. **The D-30 `reports/` decision — decided, with a narrow escalation.** Option (a) — add `reports/` to the TARGET-TREE allow-list — is the **default**, because Felix's standing order is that the `reports/` folder *stays* (18:35 ET order, Part A §A2.6). Implement (a) without asking. Escalate to Felix **only if** option (b) (the handover folder lives elsewhere) is proposed. No agent may silently delete the folder.
3. **Any change to the locked rules:** spec-wins, evidence tiers (`ran`/`read`/`hypothesis`), the 9-step flow, the 3 gates (G1/G2/G3), the maker/breaker separation, "main stays green", no rate limiting, no new npm package outside the approved list. If a fix seems to require changing one of these, stop — the fix is wrong or the rule needs Felix to change it.
4. **Anything involving secrets or API keys** (`.env`, `MUSE_AI_API`, `GEMINI_AI_API`, tokens). Never read, print, paste, or commit them. If a verification step needs a key, stop and ask Felix to provide it through the normal secure flow.
5. **A regeneration diff that shows unintended changes** (§C2.3 step 1), or a SHA check that fails after regeneration. Do not copy, do not "fix" the manifest by hand.
6. **A scope question the plan does not answer** — e.g. whether a new file belongs in the allow-list, whether a v1 number should be re-measured, whether to revive any dropped work. (See §C5: dropped work stays dropped.)
7. **Docker on the Mac vs this VM.** If a check needs a real container and you are on this VM, record NOT RUN and ask Felix to run it on the Mac — do not claim it, do not fake it, do not "verify" it by reading the code alone.

### Decide alone (do not ask — asking wastes Felix's time)

- Typo and formatting fixes inside a file you already own in this upgrade.
- The exact order of items *within* a phase, and which scratch directory name to use (`/tmp/v2-regen-<item>`).
- Splitting a phase's verification into smaller commands, and re-running a failed check after a fix.
- Wording of commit messages (following the `<type>: <finding-id> <subject>` format) and of evidence file names.
- Anything Part B already specifies exactly (file, line, expected behaviour) — execute it, verify it, record it.

### Approvals — one batch, not one card per action (Felix's standing rule)

Felix's rule, reinforced 2026-12-03 ("mỗi lần allow mệt lắm" / "ko hỏi lắt nhắt"): **actions are approved once, not per-action.** For this upgrade that means:

- **During the work: zero approval requests.** Do all reading, editing, regenerating, and verifying on the upgrade branch without asking. (Reading and local verification need no approval.)
- **At the end: one single approval request** covering the whole batch — push the upgrade branch + merge to `main` (or open the PR, whichever Felix prefers — ask this once, in the same request, as a single choice). List in that request: every commit (SHA + subject), the verification summary (which checks passed, which are NOT RUN and why), and anything still open.
- **Never** ask for approval per file, per commit, or per push. If the tooling forces a per-action card, batch the actions so only one card is needed, and say so in the handover report.
- If Felix declines or defers the batch, the branch stays as-is. Do not push, do not merge, do not re-request. Record the decision in the handover report.

### Commit / push rules

- One commit per work item, on a branch named `improvement/<short-slug>` (e.g. `improvement/restore-claude`, or a single `improvement/v2-upgrade` branch with one commit per item — either is fine, but pick one and use it for the whole upgrade).
- Message format: `<type>: <finding-id> <subject>`, e.g. `fix: D-24 generator emits exactly one PROFILE`. Body: what changed, where the source edit lives (generated-*.md block), and the verification command + result.
- Stage explicit files only. Never `git add -A`. Never commit `.env`, keys, tokens, `node_modules/`, `dist/`, `run*/`, or any `run-*.tgz` (TARGET-TREE forbids these).
- Never `git push --force`. Never push straight to `main`. Never tag anything (`submission` is a G3 action on event day, not part of this upgrade).

---

## C5. What NOT to change

1. **Do not write, modify, or "improve" any app code.** v2 has no app (`api/`, `tests/`, `Dockerfile`, `docker-compose.yml`, `package.json` do not exist yet and must not be created by this upgrade). The app is written on event day by the makers, from the spec. If you find yourself writing app code, you are doing the wrong task — stop.
2. **Do not change the locked rules:** spec wins over every default; evidence tiers `ran` / `read` / `hypothesis`; the 9-step flow (0 preflight → 9 G3); the 3 gates G1/G2/G3; makers make / breakers break / no agent grades its own work; `main` stays green; no rate limiting; integers stay integers; money in cents.
3. **Do not change v1's numbers.** The v1 measurements (62/62, p95 6.9 ms, race 1×201 + 49×409, 105 min job time, 47 layout problems) are historical evidence from the 2026-12-04 run. Quote them, do not edit them. If a re-measurement in v2 disagrees, record both numbers with their sources and dates — never overwrite the v1 figure.
4. **Do not revive dropped work.** v1 session 1 (16:52–17:14, harness-repo edits: README → `00-introduction.md`, removing event content) was dropped by Felix's order and is recorded in `reports/session-index.md` as "dropped work, do not revive unless Felix orders it". It stays dropped.
5. **Do not "fix" simulation-only gaps by faking evidence.** D-33 (no `chat-logs/**/*.jsonl` because no real Claude Code ran), the clean-clone compose check, and `manual/db-stop.test.ts` were NOT RUN in v1 because the VM cannot run containers and no real Claude Code session existed. Do not invent `.jsonl` files, do not write fake load numbers, do not mark a Docker check PASS on this VM. Record NOT RUN with the reason.
6. **Do not change the event-day schedule or the stack.** Event: Sat 2026-12-05, 10:00–19:00 ET, 214 King St W; stack Fastify (TS) + PostgreSQL 16 + `pg` + SQL migrations (no ORM), TypeBox (coerceTypes off), argon2 + `@fastify/jwt` HS256, Vitest. These are decided; the upgrade does not revisit them.
7. **Do not edit the v1 repo.** v1 is the frozen reference. Read it, quote it, link to it. Never commit to it.
8. **Do not generate into the repo root.** `generate.py` refuses; that refusal is a safety feature. Generate into `run/`, `run-dry/`, or a `/tmp` scratch dir, then copy only what the plan says to copy.

---

## C6. Definition of done + handover report

### Definition of done for the whole upgrade

All of the following must be true before the batch approval request (§C4) is sent:

- [ ] Phase 0: `.claude/` (32 files) + `.gitignore` + `.dockerignore` + `.env.example` present in the committed tree; SHA check PASS; baseline checks (§C2.2) all PASS.
- [ ] Phases 1–2: every Part B work item done, one commit per item, each with its §C2.3 verification recorded. `grep -c '^export const PROFILE' breaker-tests/routes.ts` = 1. No hard-coded malformed-id 404 in the kit. Zero bare `vitest run tests/` invocations in docs (outside the VERIFY.md forbidden list).
- [ ] Phase 3: preflight contains a real-container check + a DB re-provision step (in the J1 checklist and `12-ops.md` §4) + the kit-collection smoke check (BUILD-HARNESS §3 check 13); the kill-listener rule (`ss -ltnp`, `lsof -ti`) is in the breaker docs. VM-unverifiable parts are recorded NOT RUN (Mac-only), not PASS.
- [ ] Phase 4: exactly one canonical harness doc (`docs/HARNESS.md`); README "Built by" block is an outline; all `.html` links point at GitHub Pages URLs. Layout per §C2.4: 0 problems on the submission-shaped fixture tree; on the scaffold tree only the documented expected-missing entries and zero unexpected files (or documented exceptions per §C2.4).
- [ ] Phase 5: remaining-time updates, `/speedup` (confirm-once, AI decides cuts at runtime), `/stop-to-submit`, and the contingency section in `harness.html` (B25) are in place.
- [ ] Phase 6: dry-run (`/preflight` READY → `/start` on empty private test repo + sample spec → `/twist` text + path, Part 2 only) completed, evidence saved.
- [ ] Every check in §C2.2 passes on the final tree, or is recorded NOT RUN with a reason and a machine (VM vs Mac).
- [ ] No commit on `main` from this upgrade; all work on the improvement branch; the batch approval request lists every commit + verification summary.
- [ ] Nothing in §C5 was changed.

### Handover report (write this when the work is done — template)

The agent that finishes the upgrade must write `improvement/HANDOVER.md` in v2 (on the improvement branch) with exactly these sections, filled in, no section left blank (write "none" or "n/a — reason" rather than leaving it empty):

```markdown
# Handover — harness v2 upgrade (date, agent/session id)

## 1. Items done
| Item (finding ID) | Commit SHA | Verification (command + result) | Evidence file |
|---|---|---|---|
| … | … | … | `improvement/evidence/…` |

## 2. Verification summary
- Baseline checks (§C2.2): list each, PASS / NOT RUN + reason.
- Layout: `--phase step8` result, `--phase submit` result, problem count, and which tree each was run on (fixture vs scaffold, per §C2.4).
- Dry-run: preflight / start / twist results, test repo URL (private test repo only), sample spec used.

## 3. NOT RUN / still open
| Check | Why not run | Needs (VM / Mac / Felix decision) |
|---|---|---|

## 4. Decisions made without Felix (and why)
- … (anything from §C4 "Decide alone" that a later reader might question)

## 5. Decisions waiting on Felix
- … (batch merge approval, anything from §C4 "STOP and ask" — the D-30 reports/ decision is already made in this plan (option (a) default) and does not belong here unless option (b) is proposed)

## 6. What was NOT changed (§C5 confirmation)
- App: none (no app exists in v2). Locked rules: unchanged. v1 numbers: unchanged (list any re-measurements separately). Dropped work: not revived.

## 7. Risks still open (from §C7)
- … with the mitigation status of each.
```

Report in the handover in the same style as the v1 evidence: every number traced to a file + commit SHA. A later AI must be able to verify every claim in this report without asking you anything.

---

## C7. Biggest risks and how to avoid them

| # | Risk | Why it bites | Mitigation (do this) |
|---|---|---|---|
| R1 | **Regeneration overwrites a hand edit** — the classic v2 failure mode. Someone "fixes" a generated file in place; the next `generate.py` run erases it silently. This is how D-24 (duplicate PROFILE) was born. | The fix disappears, the bug returns on event day, and nobody notices until the kit fails to collect mid-run. | **Source-first rule (§C1 Phase 1):** every fix lands in `generated-code.md` / `generated-templates.md` / `TARGET-TREE.md` first. After every regeneration, run the diff check (§C2.3 step 1) and confirm only intended changes appear. Never edit a generated copy and stop there. |
| R2 | **`.claude/` goes missing again.** It is missing in the `init` commit with no recorded cause. If the cause is a bad `.gitignore`, a bad copy step, or a bad generate invocation, the same step can delete it again — on the day before the event. | The harness cannot run at all; `/start` and `/preflight` do not exist. | Phase 0 records the cause (or "unknown") in `docs/DECISIONS.md`. Add a guard: after every future generate/copy step, run `find .claude -type f \| wc -l` (expect 32; 34 after B17/B18) and `sha256sum -c MANIFEST.sha256` before committing. Also verify from the pushed tree (`git ls-tree -r --name-only HEAD \| grep -c '^\.claude/'` must be 32), not just the working copy — the v1 lesson is that the report can say PASS while the committed tree differs. |
| R3 | **Docker on the Mac vs this VM.** This VM cannot run containers; the event machine (Felix's Mac) can. Any check "verified" on this VM by reading code is not verified. | A false PASS on preflight or on the clean-clone compose check fails live on event day, in front of the judges, with no time to fix it. | Mark every container-dependent check NOT RUN on this VM with the Mac-only note (§C2.2). Keep a Mac-only checklist in the handover (§C6 §3) and get Felix to run it on the Mac before the event. Never write PASS for a check that did not execute. |
| R4 | **Fixing the kit for the wrong spec.** The v1 kit failures were spec-specific (FitClass mandates 400 for malformed uuids). A fix that hard-codes 400 is just as wrong as one that hard-codes 404 — it will fail the real event spec if that spec says 404. | Kit failures on event day that are not app defects, burning gate time and trust. | Kit fixes must read expectations from PROFILE/CONTRACT at run time (§C1 Phase 2). Verify with both values (400 and 404) where the expectation is configurable (§C2.3). |
| R5 | **Layout check passes locally, fails at submit.** v1 passed step-8 layout, then failed submit with 47 problems because files created late (`reports/`, `FINAL-REPORT.md`, `gen-openapi.ts`) were never in the allow-list, and the `chat-logs/**/*.jsonl` group only exists with real sessions. | The G3 judge has to overrule its own NO-SUBMIT rule — exactly what happened in v1. | Run `--phase submit` (not just `--phase step8`) after Phase 4, on the fixture tree per §C2.4, and again after Phase 6. Treat any problem as a defect until it is allow-listed or documented as an exception with Felix's order behind it. |
| R6 | **Timebox overrun on event day, repeated in the upgrade.** v1's only overrun was J7 (+1 min over its T2 box); the wall-clock gap was 68 min of waiting on Felix. The upgrade has the same shape: verification + waiting on one batch approval. | The upgrade is unfinished the night before the event. | Use the §C3 timeboxes; if any item exceeds its box by >50%, stop, record why, re-estimate. Send the batch approval request as soon as the definition of done (§C6) is met — do not polish afterwards. |
| R7 | **Secrets in the repo.** `.env` was missing from v2's tree along with `.gitignore` — the file that keeps `.env` out of git. A careless `git add -A` during the restore could stage a real `.env` if one exists on the machine. | Leaked API keys; the event repo would have to be rotated and re-created. | Restore `.gitignore` first, verify it lists `.env`, and stage explicit files only (never `git add -A`). Never read, print, or paste `.env` contents. If you see a key on screen, stop and tell Felix. |

---

## Appendix — Quick reference (copy-paste)

```bash
# Regenerate to scratch (never into the repo root)
python3 harness-files/generate.py --out /tmp/v2-regen

# SHA check (expect: all OK; MANIFEST must have 72 lines now, 78 after the plan's additions)
cd /tmp/v2-regen && sha256sum -c MANIFEST.sha256
wc -l MANIFEST.sha256
find .claude -type f | wc -l        # expect 32 (34 after B17/B18)

# Baseline checks (expect: 11/11, 13/13, PASS x3, PASS, PASS)
bash .claude/hooks/selftest.sh
node breaker-tests/helpers.selftest.ts
python3 tools/make-beginning.py --check
python3 tools/make-ending.py --check
python3 tools/make-harness-page.py --check
python3 tools/check-layout.py --selftest
python3 tools/export-chat-logs.py --selftest

# Layout (expect: PASS, 0 problems — on the submission-shaped fixture tree, per §C2.4)
python3 tools/check-layout.py --phase step8
python3 tools/check-layout.py --phase g3 --clean-clone
python3 tools/check-layout.py --phase submit

# Single-PROFILE regression check (expect: 1; anchored — the unanchored form prints 3)
grep -c '^export const PROFILE' breaker-tests/routes.ts

# Kit collection check (Vitest 3.2.7; expect: exit 0, kit files listed)
npx --prefix breaker-tests vitest list

# No bare vitest invocation in docs (expect: no output outside the VERIFY.md forbidden list)
grep -rn "vitest run tests/" docs/ .claude/ harness-files/ --include="*.md"

# Committed-tree check (expect: 32)
git ls-tree -r --name-only HEAD | grep -c '^\.claude/'
```

---

# Appendix 1 — Phase ownership (single authoritative table)

Every Part B item belongs to exactly one phase. If Part B's item map or
Part C §C1 prose ever disagrees with this table, **this table wins**.

| Item | Phase | One-line scope |
|---|---|---|
| B1 — Restore `.claude/` + dotfiles | **0** | Regenerate from v2 sources, verify SHA, commit 35 files |
| B2 — BUILD-REPORT honesty | **0/1 boundary** | Generator edit lands in the Phase 1 pass; in-place verification line appended right after B1 |
| B3 — Preflight real container + DB re-provision | **3** | Preflight runtime-readiness checks; DB-exists + re-provision in J1 checklist + `12-ops.md` §4 |
| B4 — Kit malformed-id status from CONTRACT | **2** | PROFILE `malformedIdStatus`, 4 tests, judge rule, CONTRACT template note |
| B5 — Kit `authIdRoute`, no forced auth route | **2** | Collect-time NOT RUN when no auth-required id route |
| B6 — One PROFILE + collection smoke check 13 | **2** | Guard + instruction; check 13 is the single home of the smoke check |
| B7 — Contention probe pre-creates tokens | **2** | `run(i, token)` shape, small-batch creation |
| B8 — NUL-byte test timeout + order | **2** | 30 s per-test timeout, runs before contention test |
| B9 — Exact vitest commands, forbid bare runs | **2** | Job-template "Test command (exact):" line, check 14, `vitest list` proof |
| B10 — Ship `tools/gen-openapi.ts` | **1** | Generator block + TARGET-TREE + BUILD-HARNESS §1 |
| B11 — `/start` creates record files + LICENSE | **1** | `/start` creation list, INDEX.md + LICENSE templates, TARGET-TREE lines |
| B12 — Kill listener by port | **3** | VERIFY.md §4 + job template + preflight row-3 fix column |
| B13 — Allow-list `reports/` (D-30, option (a)) | **1** | `ROOT reports` + `A reports/**`, selftest cases |
| B14 — Require `docs/FINAL-REPORT.md @g3` (D-32) | **1** | TARGET-TREE line + expected-missing-set record |
| B15 — `--log-mode` exception for jsonl (D-33) | **1** | Tool flag + SKILL.md step-9 invocation + STATUS.md recording |
| B16 — Remaining-time updates | **5** | `REMAINING:` line in DONE block + DISPLAY.md + `/flow-status` |
| B17 — New command `/speedup` | **5** | Command file + `07-stop-rules.md` + SKILL.md pointer + TARGET-TREE line |
| B18 — New command `/stop-to-submit` + tool | **5** | Command file + `make-stop-report.py` + settings.json allow line |
| B19 — README "Built by" outline | **4** | Template block rewrite (with B20/B21) |
| B20 — HTML links as GitHub Pages URLs | **4** | `<pages-base>` placeholder + `/start` substitution + step-8 grep |
| B21 — Merge HARNESS docs into one | **4** | Merged `docs/HARNESS.md`, marked region, delete overview file |
| B22 — CAPACITY `h` note + G3 #9 wording | **4** | Template wording only |
| B23 — README Live-status + `ending.html` tag | **4** | Doc-review check + `--tag` sequencing fix |
| B24 — NOT in this round (simulation-only) | **—** | Fence only; no work |
| B25 — Contingency section in `harness.html` | **5** | `make-harness-page.py` section, no hand edit |

Notes:
- TARGET-TREE.md is edited in Phases 1 (B10/B11/B13/B14/B15), 4 (B21 deletion
  of the HARNESS-OVERVIEW line), and 5 (B17/B18 command lines) — sequentially,
  one item at a time, never in parallel. Each item owns only its own lines.
- `generated-code.md` / `generated-templates.md` are edited in Phases 1–5,
  always sequentially per the §C1 parallelism table.

---

# Appendix 2 — Fixes applied from the two independent reviews

The draft plan (Parts A + B + C) was checked by two independent reviewers
before this merge: **#1 architecture** (verdict APPROVE WITH FIXES: 8
MUST-FIX F1–F8, 9 SHOULD-FIX S1–S9, 6 NIT N1–N6) and **#2 overall overview**
(verdict APPROVE WITH FIXES: 5 MUST-FIX M1–M5, 10 SHOULD-FIX S1–S10, 4 NIT
N1–N4). Every finding below was applied in this file. "Was X → corrected to
Y" records the draft error so a later reader can tell the correction from a
new claim.

## A2.1 Architecture review findings

| ID | Finding (one line) | Applied in this plan |
|---|---|---|
| F1 | `.claude/` count was 37 → corrected to 32; restore was 40 → corrected to 35; §1 count was 71 → corrected to 72; post-upgrade §1 is 78, `.claude/` 34 | All counts corrected everywhere (Part A §A3.4, §A5.1/§A5.3; B1; Part C §C2.1, §C6, §C7 R2, quick ref). BUILD-HARNESS header corrected in B2. Post-upgrade values (78 / 78 lines / 34) stated in §A5.3, §C2.1 |
| F2 | B13 acceptance: reports/ is 44 of 47, target "47 → 3" (the draft's target was wrong) | Part A §A2.4 (44 of 47, g3 vs submit phases stated); B13; Part C §C2.4 |
| F3 | B15 `--log-mode` never wired to the gate; "at cleanup" is after the check it governs | B15 rewritten: SKILL.md step-9 invocation, mode decided at G3 prep, recorded only in `work/STATUS.md`, "at cleanup" deleted |
| F4 | B5 `??` fallback runs token cases against exactly the public route that must NOT RUN | B5 step 2 rewritten: no fallback, `authIdRoute` presence is the signal, collect-time NOT RUN branch, collect-time gating stated |
| F5 | B11 omits the TARGET-TREE line for new `work/templates/INDEX.md` | B11 files-to-change + acceptance grep for `R work/templates/INDEX.md` |
| F6 | B3 preflight DB check cannot execute at preflight (no compose file/DB yet) | B3 restructured: preflight checks runtime readiness only; DB-exists + re-provision moved to J1 checklist + `12-ops.md` §4; compose re-provision softened (`up -d db`, `down -v` only for corrupt volume + warning) |
| F7 | B12 cites the wrong file (14-preflight-checks.md row #3 is the test-service row) | B12 files-to-change: preflight command block in `generated-templates.md`, row 3 ("Port 8080 free") fix column |
| F8 | Layout PASS cannot pass on the scaffold tree | Part A §A5.1 G3 + §A5.3 criterion 3 and Part C §C2.4 rewritten with the per-tree definition (fixture tree 0 problems; scaffold: expected-missing set + 0 unexpected) |
| S1 | B9 unexecutable (no bare invocation exists to replace); acceptance greps vacuous; 7-file list is spec-specific | B9 rewritten around the real levers: job-template "Test command (exact):" line, canonical command forms, `vitest list` proof; 7-file list kept only as labelled "v1 FitClass shape" example |
| S2 | B4 misses the 431 test; "G1 judge blocks" has no enforcement file | B4 step 2 adds the 20,000-char test (404 leg → `malformedIdStatus`, 431 leg stays + comment); step 4 adds `06-judge-rules.md` + `JUDGE-RULES.md` mirror |
| S3 | B7 acceptance vacuous (zero `getToken()` calls today); two shapes offered; sequential 50-token creation tight vs 30 s hook | B7: single shape `run(i, token)`, alternative deleted; acceptance checks the type contract + dry-run PROFILE review; small-batch creation (5 concurrent) with arithmetic, or explicit `beforeAll` timeout raise |
| S4 | B18 tool not in `settings.json` allow-list; "open defects" source undefined | B18: settings.json allow line + BUILD-HARNESS §2 description; open-defect source defined as the "Not done, and why" section of `docs/DECISIONS.md`, named in the tool docstring |
| S5 | B23 tag sequencing paradox (tag → regenerate → commit → tag no longer on HEAD) | B23: tool accepts `--tag submission` (default read git); order is generate-with-tag → commit → tag final commit → push |
| S6 | D-30 decided in Part B, undecided in Part C | One rule everywhere: option (a) allow-list is the default; escalate only if option (b) is proposed (B13 header, Part C §C4 stop rule 2) |
| S7 | `vitest run --collect` / `vitest run --list` do not exist in Vitest 3.2.7; only `vitest list` does | Pinned everywhere to `npx --prefix breaker-tests vitest list` (Vitest 3.2.7); `--collect` / `run --list` spellings deleted (B6, Part C §C2.3, quick ref) |
| S8 | B1 verifies the regenerated tree but never the present files first | B1 step 0 added: `sha256sum -c MANIFEST.sha256` on the committed tree first; missing-only → proceed, mismatch → stop and report drift |
| S9 | Part C Phase 5 and Part B disagree on where `/speedup` and `/stop-to-submit` live | Decided: commands live in `.claude/commands/` + `07-stop-rules.md` + one-line SKILL.md pointer (stop-rules part); added to B17/B18 and Part C §C1 Phase 5 |
| N1 | B9's new BUILD-HARNESS §3 check has no number | Assigned check **14** explicitly (B9 step 3) |
| N2 | B3 fallback wording: image cached by check 2 (wrong order — prep warms it) | Reworded to "the image warmed in prep (verified by check 2)" (B3 step 1) |
| N3 | B6 parenthetical: source grep "includes the commented examples" (wrong — `^` anchor excludes them) | Corrected: source count is 1 (examples carry leading ` * `) (B6 acceptance) |
| N4 | B8 leaves the NUL test's own token mint in place — say so | One line added in B8 step 4 |
| N5 | B18's new tool should also be noted in BUILD-HARNESS §2.3 | Added to B18 files-to-change (§2.3 generator list) |
| N6 | B2 should also correct the BUILD-HARNESS header "71 files" line | Folded into B2 (header line 5 and §1 "71 §1 files" → the §1 count, 72 now / 78 after additions) |

## A2.2 Overall-overview review findings

| ID | Finding (one line) | Applied in this plan |
|---|---|---|
| M1 | `.claude/` count was 37 → corrected to 32 (breakdown 10+5+3+1+8+5 = 32; 28 md + 4 non-md); post-upgrade 34 | Same correction as arch F1; breakdown stated next to the number in Part A §A3.4; post-upgrade 34 stated in §A5.3/§C2.1 |
| M2 | D-30 submit-phase count is 44, not 40; B13 "47 → 3" | Same correction as arch F2; both phases stated in Part A §A2.4 |
| M3 | Part C PROFILE grep unanchored, counts 3 not 1 | Anchored `grep -c '^export const PROFILE'` in Part C §C2.3, §C6, quick ref — matching B6 |
| M4 | "Layout PASS 0 problems on the scaffold tree" unachievable; B14 untagged `R` breaks the scaffold check | Same correction as arch F8; B14 now tags `R docs/FINAL-REPORT.md @g3` and records it in the scaffold expected-missing set |
| M5 | File count in the "generated … files" expectation was 71 → corrected to 72 | Corrected in B1 step 2 and Part C §C2.1; §1's 72-entry list cited as the source |
| S1 | Timebox total "~5–7 hours" does not match the phase boxes (330–495 min) | Total corrected to "**~5.5–8.25 hours** (330–495 min)" (Part C §C3) |
| S2 | Part A §3.2 off-by-one: root 6 → 5, breaker-tests 7 → 8 | Corrected in Part A §A3.2 (root 5 files; `harness-files/VERSION` moved to the `harness-files/` row; breaker-tests 8 files) |
| S3 | Phase ownership contradictory/missing (B6, allow-list entries, B2, B15) | Single phase-ownership table (Appendix 1) is authoritative; B6 → Phase 2; allow-list entries (B10/B13/B14/B15) → Phase 1 only; B2 → Phase 0/1 boundary; B15 → Phase 1; Part B item map mirrors the table |
| S4 | Collection smoke check triple-homed (preflight vs J1 vs generation time) | Single home: BUILD-HARNESS §3 check 13 (B6); generation-time and J1 are invocations of that same check (Part A §A2.5 item 4, B6, Part C §C1 Phase 3) |
| S5 | Contingency plans in `harness.html` asserted but unowned | New item **B25** (contingency section via `make-harness-page.py`); Part C Phase 5 lists it; acceptance greps the regenerated `harness.html` |
| S6 | B8 misattributes the 10 s timeout (proven source is the root `vitest.config.ts` `testTimeout: 10000`) | B8 step 1 names the root config as the proven source; guard added (kit never collectable under the root 10 s timeout; guard lives in kit/generator since v2 has no root config yet) |
| S7 | D-27 grep scopes differ between Part B and Part C | Unified on the Part C form (whole `harness-files/` with `--include="*.md"`), excluding only the VERIFY.md forbidden-list lines, stated in both places (B9, Part C §C2.3) |
| S8 | CONTRACT template error shape contradicts the v1 evidence; plan was silent | B4 step 5: verify the template line, decide default-vs-example explicitly in the template (recommended: fall-back shape or flat shape + "spec wins" comment); check-order line gains 409 |
| S9 | B1 and Part C disagree on where the missing-files cause is recorded | Single durable location: `docs/DECISIONS.md`; commit message + handover reference it (B1 step 1, Part C §C1 Phase 0 step 1); "or in Part A" hedge deleted |
| S10 | Part C §C2.2 cites check numbers ambiguous until B2 lands (duplicate "9") | Checks named by name in §C2.2, with the pre-B2 numbering note (duplicate 9; B2 renumbers to 11, adds 12; B6 adds 13; B9 adds 14) |
| N1 | B20 acceptance grep vacuous (pre-fix form is relative links, not `github.com/.../blob/...` URLs) | B20 acceptance rewritten: relative `.html` links expect 0 after the fix; Pages URLs expect ≥ 1 |
| N2 | "11 breaker rounds per job" reads as 11 rounds per job | Corrected to "11 breaker rounds (one per job) + step-7 full break" (Part A §A2.2) |
| N3 | "Exactly one token-creation call" vs B7's loop (one call *site*, n calls) | Corrected to "exactly one token-creation call **site**, in `beforeAll`, and zero `getToken()` calls inside the parallel write loop" (Part C §C2.3) |
| N4 | Numbers restated in all three parts with no single owner | Part A declared the single owner of every v1/v2 number (plan header, Part A §A2 intro); Appendix 3 is the canonical numbers box |

---

# Appendix 3 — Numbers box (canonical values)

**Part A owns every number in this plan.** This box is the quick reference;
Part A §A2–§A3 is the authority with full traces. If any other section of
this plan states a number differently, Part A (and this box) win.

## A3.1 v1 run numbers (Fri 2026-12-04, 17:17 → ~20:10 ET)

| Number | Value |
|---|---|
| Total job time | **105 min** |
| Total wall clock | **~173 min** (68 min gap = human waiting) |
| Build loop J1–J7 | 37 min (J7 11 min — the only timebox overrun, +1 min over T2) |
| Gates G1+G2+G3 | 32 min (7 + 7 + 18) |
| Maker suite | 62/62 green (46/46 at base-spec close) |
| Load suite | 5/5 green; sustained p95 6.9 ms; spike p95 5.5 ms |
| Race (50-way) | 1×201 + 49×409 `CLASS_FULL`; drain 269 ms; h = 5.39 ms/write end-to-end |
| Argon2 | Register 4.9–5.0 hashes/s; login 4.7–5.0 hashes/s (marginal vs ≥ 5 hypothesis, within noise) |
| Framework kit (step 7) | 11 passed / 6 failed (17 tests) |
| Layout `--phase submit` | FAIL, **47 problems, 4 root causes** (D-29: 1, D-30: 44, D-32: 1, D-33: 1) |
| Layout `--phase g3` | FAIL, 42 problems (40 of them `reports/`) |
| Jobs | 11 jobs (10× T1, 1× T2, 0× T3); 11 breaker rounds (one per job) + step-7 full break; 0 escalations |
| Harness errors (FINAL-REPORT §5.1) | 10 |
| Real app defects found & fixed | 3 (F1 `cancelled_at`, X15 `text/plain` → 415, D-24 duplicate PROFILE — harness-side) |
| `reports/` handover folder | 22 files, all English |

## A3.2 v2 repo numbers (sole commit `5534eea "init"`)

| Number | Value |
|---|---|
| Total files in committed tree | 75 |
| `.claude/` files (expected per MANIFEST) | **32** (10 agents + 5 commands + 3 hooks + 1 `settings.json` + 8 skill files + 5 cards = 32; 28 `.md` + 4 non-md) |
| Missing files (abnormal) | **35** (32 under `.claude/` + `.gitignore` + `.dockerignore` + `.env.example`) |
| MANIFEST.sha256 lines | 72 |
| BUILD-HARNESS §1 file list | 72 entries |
| `breaker-tests/` files | 8 |
| Root files | 5 |
| `harness-files/` files | 32 |

## A3.3 Post-upgrade numbers (after B1–B25 land)

| Number | Value |
|---|---|
| BUILD-HARNESS §1 file list | **78** files (72 + B10 +1, B11 +2, B17 +1, B18 +2) |
| MANIFEST.sha256 lines | **78** |
| `.claude/` files | **34** (32 + `.claude/commands/speedup.md` + `.claude/commands/stop-to-submit.md`) |
| BUILD-HARNESS §3 checks | 14 (11 after B2 renumbering + check 12 (B2) + check 13 (B6) + check 14 (B9)) |
| Upgrade timeboxes (Part C §C3) | **~5.5–8.25 hours** of agent work (330–495 min); wall clock longer |

---

*End of plan. Executing agents: start at Part A §A1, work Part B items in
Part C phase order, verify per Part C §C2, and hand over per Part C §C6.*
