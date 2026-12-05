# Worksheet — Event-day commands (Sat 05/12, hackathon)

## Step 0 — Create v3 repo + copy seed (before 10:00, on Mac)
Replace felix-harness-v by any repo name you want.
- `gh repo create <felix-harness-v> --public --clone` — Create the v3 repo on GitHub (public) and clone it locally.
- `cd <felix-harness-v>` — Enter the new repo.
- `echo "# <felix-harness-v>" > README.md` — Seed README so the first commit is not empty.
- `git add README.md` — Stage the README.
- `cat > .gitignore <<'EOF'` — Write the consolidated .gitignore (14 lines; never add run*/ or /.env.example).
```bash
gh repo create <felix-harness-v> --public --clone
cd <felix-harness-v>
echo "# <felix-harness-v>" > README.md
git add README.md
cat > .gitignore <<'EOF'
.DS_Store
node_modules/
.env
/harness/
brain/**
!brain/*/
!brain/*/FINAL-PLAN.md
.claude/commands/brain-combat.md
debate/
run-*.tgz
dist
.claude/settings.local.json
.claude/worktrees/
*.key
EOF
```
> Clone harness
- `git commit -m "init"` — First commit (README + .gitignore + the harness files you copied).
- `git push -u origin main` — Push the seed to GitHub and set upstream.
```bash
git commit -m "init"
git push -u origin main
```

## Step 1 — Check Docker (Docker Desktop running)
- `docker run --rm node:22-alpine node -e "console.log('ok')"` — Docker works and can run images (expect: ok).
- `docker pull postgres:16-alpine` — Postgres image is available (expect: pg-ok).
- `mkdir -p /tmp/compose-smoke && cat > /tmp/compose-smoke/compose.yml <<'EOF'` — Write a tiny compose file to smoke-test compose + the Postgres healthcheck.
- `docker compose ... up --abort-on-container-exit --exit-code-from t` — Run the smoke test: db must become healthy, test container runs select 1 (expect: "1 row", exit 0).
- `docker compose ... down -v` — Tear the smoke test down and remove its volumes.
```bash
docker run --rm node:22-alpine node -e "console.log('ok')"
docker pull postgres:16-alpine >/dev/null && echo pg-ok
mkdir -p /tmp/compose-smoke && cat > /tmp/compose-smoke/compose.yml <<'EOF'
services:
  db: { image: postgres:16-alpine, environment: { POSTGRES_PASSWORD: pw }, healthcheck: { test: ["CMD","pg_isready","-U","postgres"], interval: 2s, retries: 20 } }
  t:  { image: postgres:16-alpine, depends_on: { db: { condition: service_healthy } }, environment: { PGPASSWORD: pw }, command: ["psql","-h","db","-U","postgres","-c","select 1"] }
EOF
docker compose -f /tmp/compose-smoke/compose.yml up --abort-on-container-exit --exit-code-from t
docker compose -f /tmp/compose-smoke/compose.yml down -v
```

## Step 2 — Generate harness (from v3 root)
- `cd <path>/felix-harness-v` — Go to the v3 repo (replace <path> with your directory).
- `python3 harness-files/generate.py --out run` — Generate the harness into run/ (expect: 77 files, SHA PASS).
- `cat run/BUILD-REPORT.md` — Read the build report to confirm the generate succeeded.
```bash
cd <path>/felix-harness-v
python3 harness-files/generate.py --out run
cat run/BUILD-REPORT.md
```

## Step 3 — Baseline checks (inside `run/`)
- `cd run` — Enter the generated harness.
- `bash .claude/hooks/selftest.sh` — Hooks self-test (expect: 11/11 pass).
- `node breaker-tests/helpers.selftest.ts` — Breaker-test helpers self-test (expect: 13/13 pass).
- `python3 tools/check-layout.py --selftest` — Layout checker self-test.
- `python3 tools/make-harness-page.py --check` — Harness page generator check.
- `python3 tools/make-beginning.py --check` — Beginning-page generator check.
- `python3 tools/make-ending.py --check` — Ending-page generator check.
- `python3 tools/export-chat-logs.py --selftest` — Chat-log exporter self-test.
- `sha256sum -c MANIFEST.sha256 | grep -vc ': OK$'` — Verify every generated file against its hash (expect: 0 = no mismatches).
```bash
cd run
bash .claude/hooks/selftest.sh
node breaker-tests/helpers.selftest.ts
python3 tools/check-layout.py --selftest
python3 tools/make-harness-page.py --check
python3 tools/make-beginning.py --check
python3 tools/make-ending.py --check
python3 tools/export-chat-logs.py --selftest
sha256sum -c MANIFEST.sha256 | grep -vc ': OK$'
```

## Step 4 — Preflight (in Claude Code, cwd=`run/`)
- `/preflight` — Readiness check (repo, Docker, keys, git state). Must read READY before /start.
```
/preflight
```

## Step 5 — Start (in Claude Code, cwd=`run/`)
- `/start` — Start the run (harness commit, then the flow). Needs /preflight READY first.
```
/start
```

## Step 6 — During the day (in Claude Code)
- `/flow-status` — Show where the flow is (step, job, what runs now, what is next, anything waiting on you). Read-only.
- `/twist <text>` — Twist arrived: paste the twist text (or file path). Saves it, parks the running job, runs the G2 twist path.
- `/speedup` — Short on time: cut non-essentials (never the spec, gates, green commit or push). Asks once to confirm.
- `/resume-flow` — Continue in a new session: reads STATUS + git state, prints a 5-line handoff, continues without asking.
- `/stop-to-submit` — Stop now and submit what exists: DONE/NOT DONE summary, submit layout check, commit, push, tag submission. (Already does Step 8.)
```
/flow-status
/twist <text>
/speedup
/resume-flow
/stop-to-submit
```

## Step 7 — Verify app before submit (inside `run/`)
- `docker compose up -d` — Start the app (database + app) in the background.
- `curl -s http://localhost:8080/health` — Check the app answers on /health.
- `docker compose down` — Stop the app.
```bash
docker compose up -d
curl -s http://localhost:8080/health
docker compose down
```

## Step 8 — Submit (19:00, inside `run/`)
Skip this step if you already used /stop-to-submit (it already pushed and tagged).
- `git push` — Push the final code.
- `git tag submission` — Tag the submitted commit.
- `git push origin submission` — Push the tag so the judges see the submission.
```bash
git push
git tag submission
git push origin submission
```
