# Worksheet — Event-day commands (Sat 05/12, hackathon)

## Step 0 — Create v3 repo + copy seed (before 10:00, on Mac)
```bash
gh repo create felix-harness-v3 --public --clone
cd felix-harness-v3
echo "# felix-harness-v3" > README.md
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

```bash
# Copy harness files 
git commit -m "init"
git push -u origin main
```

## Step 1 — Check Docker (Docker Desktop running)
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
```bash
cd <path>/felix-harness-v3
python3 harness-files/generate.py --out run
cat run/BUILD-REPORT.md
```

## Step 3 — Baseline checks (inside `run/`)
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
```
/preflight
```

## Step 5 — Start (in Claude Code, cwd=`run/`)
```
/start
```

## Step 6 — During the day (in Claude Code)
```
/flow-status      # Show where the flow is (step, job, what runs now, what is next, anything waiting on you). Read-only.
/twist <text>     # Twist arrived: paste the twist text (or file path). Saves it, parks the running job, runs the G2 twist path.
/speedup          # Short on time: cut non-essentials (never the spec, gates, green commit or push). Asks once to confirm.
/resume-flow      # Continue in a new session: reads STATUS + git state, prints a 5-line handoff, continues without asking.
/stop-to-submit   # Stop now and submit what exists: DONE/NOT DONE summary, submit layout check, commit, push, tag submission. (Already does Step 8.)
```

## Step 7 — Verify app before submit (inside `run/`)
```bash
docker compose up -d
curl -s http://localhost:8080/health
docker compose down
```

## Step 8 — Submit (19:00, inside `run/`)
```bash
# Skip this step if you already used /stop-to-submit (it already pushed and tagged).
git push
git tag submission
git push origin submission
```
