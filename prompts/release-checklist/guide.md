# SMF 2.1 Release Checklist

> **For: local agent with limited context (or manual pre-release pass).**
> Work through the steps IN ORDER. After each step, tick its checkbox
> (`- [ ]` -> `- [x]`) and append one line to the Findings Log at the bottom.
> Stop and report any FAIL before creating a Git tag or uploading to the SMF Mod Site.

## Parameters (set before running)
> **Optional parameters:** Leave blank (`""`) if the mod does not use them.

- `MOD_DIR`: `/path/to/your/mod`  *(required)*
- `VERSION`: `1.0.0`  *(required — target release version)*
- `CODE_DIRS`: `Sources`  *(required — expects standard SMF layout: `Sources/`, `Themes/default/`)*
- `THEME_DIRS`: `Themes/default`  *(optional)*
- `INSTALL_FILES`: `install.php installCheck.php uninstall.php`  *(optional)*
- `PACKAGE_XML`: `package-info.xml`  *(required)*
- `UI_DIR`: ``  *(optional — set if the mod has a `package.json` frontend build)*

---

## PART A — Version & metadata sync

### A1. Clean working tree `- [ ]`
```bash
cd "${MOD_DIR}"
git status --short
```
PASS if no unintended uncommitted or untracked files are present.

### A2. Version consistency across manifests `- [ ]`
```bash
grep -n "<version>" "${PACKAGE_XML}"
[ -f composer.json ] && grep -n '"version"' composer.json || echo "No composer.json version (ok)"
[ -f "${UI_DIR:+$UI_DIR/}package.json" ] && grep -n '"version"' "${UI_DIR:+$UI_DIR/}package.json" || echo "No package.json (skipped)"
```
PASS if every declared version matches `${VERSION}`.

### A3. `package-info.xml` sanity check `- [ ]`
```bash
grep -nE "<id>|<name>|<version>|<type>|<install|<uninstall|<require-dir|<require-file" "${PACKAGE_XML}"
```
Check that:
- `for="..."` version constraints include the target SMF 2.1 branch.
- Every `<require-dir>` and `<require-file>` points to an existing path in the repo.
- Both `<install>` and `<uninstall>` sections are present and symmetric.

---

## PART B — Package hygiene & hooks

### B1. Direct-access guard in procedural PHP files (optional) `- [ ]`
```bash
grep -rL "defined('SMF')" ${CODE_DIRS} ${THEME_DIRS} 2>/dev/null | grep '\.php$' || echo "All PHP files guarded"
```
**Note:** Class-based / namespaced files (PSR-4) and pure language files do **not** require `if (!defined('SMF')) die('No direct access...');` because they have no top-level side effects when accessed directly. Flag only procedural entry-point scripts that execute code on load. If your mod intentionally omits this guard on class files, mark `N/A` or `PASS`.

### B2. Hook registration & cleanup `- [ ]`
```bash
grep -rn "<hook " "${PACKAGE_XML}" 2>/dev/null || true
grep -rn "add_integration_function" ${INSTALL_FILES} ${CODE_DIRS} 2>/dev/null || true
grep -rn "remove_integration_function" ${INSTALL_FILES} ${CODE_DIRS} 2>/dev/null || true
```
**Note:** Every `<hook ... />` declared in `<install>` inside `package-info.xml` should have a matching entry with `reverse="true"` in `<uninstall>`, and every `add_integration_function` call should have a matching `remove_integration_function`. If your mod registers or removes hooks via direct database inserts/deletes or another mechanism, verify those manually.

### B3. Debug leftovers check `- [ ]`
```bash
grep -rnE "\b(var_dump|print_r|dd|dump|console\.log|debugger)\b" ${CODE_DIRS}${THEME_DIRS} 2>/dev/null || echo "Clean"
```
PASS if no unintended debug calls remain.

---

## PART C — Build & final artifact

### C1. Frontend build (if applicable) `- [ ]`
```bash
if [ -n "${UI_DIR}" ] && [ -f "${UI_DIR}/package.json" ]; then
  (cd "${UI_DIR}" && npm ci && npm run build)
elif [ -f package.json ]; then
  npm ci && npm run build
else
  echo "No package.json (skipped)"
fi
```

### C2. Lint, test & package `- [ ]`
```bash
make package
```
Verify the generated archive inside `dist/` (`.zip` by default, or `.tar.gz`/`.tgz` if customized):
- Contains only release files (no `.git/`, `tests/`, `node_modules/`, `tmp/`, `Makefile.local`, or `.idea/`).
- Archive layout matches every `<require-dir>` and `<require-file>` path declared in `package-info.xml`.

### C3. Generate SHA-256 checksum `- [ ]`
```bash
sha256sum dist/*.{zip,tar.gz,tgz} 2>/dev/null || true
```

---

## Findings Log
| Step | Result | Evidence |
|------|--------|----------|
| A1 | | |
| A2 | | |
| A3 | | |
| B1 | | |
| B2 | | |
| B3 | | |
| C1 | | |
| C2 | | |
| C3 | | |