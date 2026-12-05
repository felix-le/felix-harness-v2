# Worksheet — Event-day commands (Sat 05/12, hackathon)

## Step 0 — Create v3 repo + copy seed (before 10:00, on Mac)
```bash
gh repo create felix-harness-v3 --public --clone
cd felix-harness-v3
echo "# felix-harness-v3" > README.md
git add README.md
git commit -m "init"
git push -u origin main
git clone https://github.com/felix-le/felix-harness-v2 /tmp/harness-v2
cp -r /tmp/harness-v2/harness-files ./harness-files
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
cp /tmp/harness-v2/worksheet.md ./worksheet.md
```

## Step 1 — Check Docker (Docker Desktop running)
```bash
docker run --rm node:22-alpine node -e "console.log('ok')"
docker pull postgres:16-alpine >/dev/null && echo pg-ok
mkdir -p /tmp/compose-smoke && cd /tmp/compose-smoke && cat > compose.yml <<'EOF'
services:
  db: { image: postgres:16-alpine, environment: { POSTGRES_PASSWORD: pw }, healthcheck: { test: ["CMD","pg_isready","-U","postgres"], interval: 2s, retries: 20 } }
  t:  { image: postgres:16-alpine, depends_on: { db: { condition: service_healthy } }, environment: { PGPASSWORD: pw }, command: ["psql","-h","db","-U","postgres","-c","select 1"] }
EOF
docker compose -f /tmp/compose-smoke/compose.yml up --abort-on-container-exit --exit-code-from t
docker compose -f /tmp/compose-smoke/compose.yml down -v
```

## Step 2 — Generate harness (from v3 root)
```bash
cd ~/felix-harness-v3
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
/flow-status
/twist <text>
/speedup
/stop-to-submit
/resume-flow
```

## Step 7 — Verify app before submit (inside `run/`)
```bash
cd ~/felix-harness-v3/run
docker compose up -d
curl -s http://localhost:8080/health
docker compose down
```

## Step 8 — Submit (19:00, inside `run/`)
```bash
cd ~/felix-harness-v3/run
git push
git tag submission
git push origin submission
```
