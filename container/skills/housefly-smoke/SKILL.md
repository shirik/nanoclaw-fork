---
name: housefly-smoke
description: Run housefly's Playwright smoke suite against the live deployment. Triggered when the user asks for "smoke tests", "smoke", "smoketest", "qa run", "test prod", or asks to verify housefly is up.
allowed-tools: Bash(git:*), Bash(npm:*), Bash(npx:*), Bash(cd:*), Bash(cp:*), Bash(test:*), Bash(touch:*), Bash(mkdir:*), Bash(ls:*), Bash(cat:*), Bash(grep:*), Bash(rm:*)
---

# Run the housefly Playwright smoke suite

This skill clones (or refreshes) `shirik/housefly`, drops the host-provided smoke credentials into the location Playwright expects, and runs the suite. Each run targets the live deployment named in `HOUSEFLY_SMOKE_URL`.

## Prerequisites (already wired by the host)

- `/workspace/extra/housefly-smoke-vars.txt` — dotenv file mounted from the host with `HOUSEFLY_SMOKE_URL`, `_EMAIL`, `_PASSWORD`, `_WIZARD_ID` (and optional `_WIZARD_FIELD`). `_WIZARD_ID` can be any **published** wizard on the deployment — the suite fills it schema-driven via `/fake-fill`.
- OneCLI gateway injects a GitHub PAT on requests to `github.com`, so `git clone https://github.com/shirik/housefly.git` works without credentials in the URL.

If the smoke vars file is missing, stop and tell the user: "Smoke creds aren't mounted — the housefly-qa agent group needs an `additional_mounts` entry for the host-side `housefly-smoke-vars.txt`." Don't try to proceed.

If the vars file contains a placeholder (`REPLACE_ME` or an empty value), stop and tell the user which variable needs filling in the host-side file. Don't run the suite — a placeholder wizard id surfaces as a confusing 404 on older suite versions.

## Procedure

```bash
set -euo pipefail
REPO=/workspace/housefly
VARS=/workspace/extra/housefly-smoke-vars.txt

# 0. Guards: creds mounted, no placeholders left (ignore comment lines).
test -f "$VARS"
! grep -vE '^\s*#' "$VARS" | grep -qE '=(REPLACE_ME)?\s*$'

# 1. Pull latest main. If a previous run left a copy without .git (e.g. a
# tarball download while GitHub connectivity was broken), wipe it first —
# `git clone` refuses a non-empty directory.
if [ -d "$REPO" ] && [ ! -d "$REPO/.git" ]; then
  rm -rf "$REPO"
fi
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
cp "$VARS" tests/smoke/.env.smoke

# 3. Install deps if package-lock changed or node_modules is missing.
# Cached install stamp avoids re-running npm ci on every smoke invocation.
if [ ! -d node_modules ] || [ package-lock.json -nt node_modules/.install-stamp ]; then
  npm ci --include=dev
  touch node_modules/.install-stamp
fi

# 4. Browser: the smoke config honors PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH
# (set in this image, points at the system Chromium), so normally nothing to
# install. If the cloned config predates that support, install the pinned
# Playwright browser into the workspace so it persists across containers.
export PLAYWRIGHT_BROWSERS_PATH="$REPO/.pw-browsers"
if ! grep -q PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH playwright.smoke.config.ts; then
  npx playwright install chromium
fi

# 5. Run smoke.
npm run smoke:prod
```

## Reporting back

After the run completes (or fails), summarize for the user:

- **Pass:** one line — number of specs passed, total run duration, and the `HOUSEFLY_SMOKE_URL` that was hit. Don't paste the full output.
- **Fail:** the failing spec name(s), the assertion that failed, and the absolute path to the trace: `tests/smoke/report/`. Offer to read the trace if the user wants more detail.
  - A **423** on session create means the smoke wizard is locked by an open editor session — tell the user to close the wizard editor (or point `HOUSEFLY_SMOKE_WIZARD_ID` at another published wizard) and re-run; this is not a deployment failure.
- **Setup error** (clone failed, npm ci failed, no creds, placeholder vars): identify the failing step and surface the relevant log lines. Don't retry blindly — these usually indicate the host wiring is wrong, not a transient issue.

Do not commit, push, or otherwise modify the housefly repo. The clone is local to this container's workspace and exists only to run tests.
