# SMF 2.1 CI/CD Workflow Audit

> **For: local agent with limited context (or manual review).**
> Work through the steps IN ORDER. After each step, tick its checkbox
> (`- [ ]` -> `- [x]`) and append one line to the Findings Log at the bottom.
> Treat hits as **leads to inspect**, not automatic failures.

## Parameters (set before running)
> **Sensible defaults:** Paths default to standard GitHub Actions and Composer/npm
> locations. Change them if your mod uses a custom layout, and leave optional
> parameters blank (`""`) if not applicable.

- `MOD_DIR`: `/path/to/your/mod`  *(required)*
- `WORKFLOW_DIR`: `.github/workflows`  *(required)*
- `PHP_FLOOR`: `7.4`  *(required — minimum supported PHP version)*
- `UI_DIR`: ``  *(optional — set if the mod has a `package.json` frontend build)*

---

## PART A — Workflow Inventory & Hygiene

### A1. List workflow files and triggers `- [ ]`
```bash
cd "${MOD_DIR}"
ls -la "${WORKFLOW_DIR}"
grep -rnE "^(on:|  push:|  pull_request:|  workflow_dispatch:|  schedule:)" "${WORKFLOW_DIR}" 2>/dev/null || true
```
Check that:
- Triggers match the repo's actual default/active branches (e.g., `main` vs `develop`).
- Tags (e.g., `v*`) only trigger release workflows when intended.

### A2. Outdated GitHub Actions versions `- [ ]`
```bash
grep -rn "uses:" "${WORKFLOW_DIR}" 2>/dev/null || true
```
Flag any actions pinned to deprecated Node runtimes or very old major versions (e.g., `actions/checkout@v2`, `actions/setup-node@v2`, `actions/upload-artifact@v3`). Prefer current major tags or commit SHAs.

### A3. Permissions & secret handling `- [ ]`
```bash
grep -rnE "permissions:|secrets\." "${WORKFLOW_DIR}" 2>/dev/null || echo "None declared"
```
Verify:
- Workflows follow least-privilege `permissions:` (especially release jobs with `contents: write`).
- No secrets are printed, echoed, or passed unsafely in `pull_request` jobs from forks.

---

## PART B — PHP & Composer Checks

### B1. PHP version matrix covers `PHP_FLOOR` `- [ ]`
```bash
grep -rnE "php-version|shivammathur/setup-php" "${WORKFLOW_DIR}" 2>/dev/null || echo "No PHP setup found"
```
PASS if the workflow matrix includes `${PHP_FLOOR}` (and optionally the latest supported PHP version for SMF 2.1).

### B2. Composer lockfile & install command `- [ ]`
```bash
[ -f composer.json ] && ls -la composer.json composer.lock 2>/dev/null || echo "No composer.json (skipped)"
grep -rn "composer " "${WORKFLOW_DIR}" 2>/dev/null || echo "No composer step"
```
Check that:
- If `composer.lock` is committed, CI runs `composer validate` or `composer install --no-interaction --prefer-dist` consistently.
- If `composer.json` has scripts for lint/test/phpstan, CI invokes the same commands defined in `Makefile` or `composer.json`.

---

## PART C — Frontend / Node.js Checks (optional)

### C1. `package-lock.json` sync with `npm ci` `- [ ]`
```bash
UI_PATH="${UI_DIR:-.}"
if [ -f "${UI_PATH}/package.json" ]; then
  ls -la "${UI_PATH}/package.json" "${UI_PATH}/package-lock.json" 2>/dev/null || true
  grep -rnE "npm (ci|install|run)" "${WORKFLOW_DIR}" 2>/dev/null || echo "No npm step"
else
  echo "No package.json (skipped)"
fi
```
PASS if:
- Whenever CI uses `npm ci`, a matching `package-lock.json` is committed and in sync with `package.json`.
- Node version is pinned explicitly (via `actions/setup-node` or `.nvmrc`).

---

## PART D — Caching & Artifacts

### D1. Dependency caching & artifact cleanup `- [ ]`
```bash
grep -rnE "actions/cache|cache:|upload-artifact|download-artifact" "${WORKFLOW_DIR}" 2>/dev/null || echo "None"
```
Verify:
- Cache keys tie properly to lockfiles (`composer.lock`, `package-lock.json`).
- Release artifacts exclude dev files (`.git/`, `tests/`, `node_modules/`, `tmp/`, `.idea/`).

---

## Findings Log
| Step | Result | Evidence |
|------|--------|----------|
| A1 | | |
| A2 | | |
| A3 | | |
| B1 | | |
| B2 | | |
| C1 | | |
| D1 | | |