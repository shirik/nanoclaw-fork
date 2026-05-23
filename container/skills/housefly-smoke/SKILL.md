---
name: housefly-smoke
description: Run housefly's Playwright smoke suite against the live deployment. Triggered when the user asks for "smoke tests", "smoke", "smoketest", "qa run", "test prod", or asks to verify housefly is up.
allowed-tools: Bash(git:*), Bash(npm:*), Bash(npx:*), Bash(cd:*), Bash(cp:*), Bash(test:*), Bash(touch:*), Bash(mkdir:*), Bash(ls:*), Bash(cat:*)
---

# Run the housefly Playwright smoke suite

This skill clones (or refreshes) `shirik/housefly`, drops the host-provided smoke credentials into the location Playwright expects, and runs the suite. Each run targets the live deployment named in `HOUSEFLY_SMOKE_URL`.

## Prerequisites (already wired by the host)

- `/workspace/extra/housefly-smoke-vars.txt` — dotenv file mounted from the host with `HOUSEFLY_SMOKE_URL`, `_EMAIL`, `_PASSWORD`, `_WIZARD_ID` (and optional `_WIZARD_FIELD`).
- OneCLI gateway injects a GitHub PAT on requests to `github.com`, so `git clone https://github.com/shirik/housefly.git` works without credentials in the URL.

If the smoke vars file is missing, stop and tell the user: "Smoke creds aren't mounted — the housefly-qa agent group needs an `additional_mounts` entry for the host-side `housefly-smoke-vars.txt`." Don't try to proceed.

## Procedure

```bash
set -euo pipefail
REPO=/workspace/housefly

# 1. Pull latest main
if [ ! -d "$REPO/.git" ]; then
  git clone https://github.com/shirik/housefly.git "$REPO"
else
  git -C "$REPO" fetch origin main
  git -C "$REPO" reset --hard origin/main
fi

cd "$REPO"

# 2. Drop the host-provided smoke creds into the location dotenv expects.
# playwright.smoke.config.ts calls dotenv.config({ path: 'tests/smoke/.env.smoke' })
mkdir -p tests/smoke
cp /workspace/extra/housefly-smoke-vars.txt tests/smoke/.env.smoke

# 3. Install deps if package-lock changed or node_modules is missing.
# Cached install stamp avoids re-running npm ci on every smoke invocation.
if [ ! -d node_modules ] || [ package-lock.json -nt node_modules/.install-stamp ]; then
  npm ci --include=dev
  touch node_modules/.install-stamp
fi

# 4. Run smoke. Container image already has Chromium + Playwright globally;
# housefly's own pinned Playwright (installed via npm ci) takes precedence.
npm run smoke:prod
```

## Reporting back

After the run completes (or fails), summarize for the user:

- **Pass:** one line — number of specs passed, total run duration, and the `HOUSEFLY_SMOKE_URL` that was hit. Don't paste the full output.
- **Fail:** the failing spec name(s), the assertion that failed, and the absolute path to the trace: `tests/smoke/report/`. Offer to read the trace if the user wants more detail.
- **Setup error** (clone failed, npm ci failed, no creds): identify the failing step and surface the relevant log lines. Don't retry blindly — these usually indicate the host wiring is wrong, not a transient issue.

Do not commit, push, or otherwise modify the housefly repo. The clone is local to this container's workspace and exists only to run tests.
