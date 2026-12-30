# SMF 2.1 Security Audit

> **For: local agent with limited context (or manual pre-review pass).**
> Work through the steps IN ORDER. After each step, tick its checkbox
> (`- [ ]` -> `- [x]`) and append one line to the Findings Log at the bottom.
> Treat grep hits as **leads to inspect**, not automatic failures.

## Parameters (set before running)
> **Sensible defaults:** Path variables default to SMF's standard layout (`Sources/`,
> `Themes/default/`). Change them if your mod uses a custom directory structure, and
> leave optional parameters blank (`""`) if not applicable.

- `MOD_DIR`: `/path/to/your/mod`  *(required)*
- `CODE_DIRS`: `Sources`  *(required — space-separated)*
- `THEME_DIRS`: `Themes/default`  *(optional)*
- `INSTALL_FILES`: `install.php installCheck.php uninstall.php`  *(optional)*

---

## PART A — SQL & Database Safety

### A1. Direct variable interpolation in SQL queries `- [ ]`
```bash
cd "${MOD_DIR}"
grep -rnE "db_query|db_insert|db_query_callback" ${CODE_DIRS} ${INSTALL_FILES} 2>/dev/null || true
```
Inspect every `$smcFunc['db_query']` call manually:
- PASS if all dynamic values use SMF placeholders (`{int:...}`, `{string:...}`, `{array_int:...}`, `{array_string:...}`, `{identifier:...}`, etc.).
- FAIL if any user-controlled variable is concatenated or interpolated directly inside the SQL string (e.g., `'$var'`, `{$var}`, `. $_POST[...]`).

### A2. Raw `mysql_*` / `mysqli_*` / `pg_*` calls `- [ ]`
```bash
grep -rnE "\b(mysql_|mysqli_|pg_query|pg_exec|PDO)\b" ${CODE_DIRS} ${INSTALL_FILES} 2>/dev/null || echo "Clean"
```
PASS if database access goes through `$smcFunc` rather than raw driver calls (or document an intentional exception).

---

## PART B — Access Control & CSRF

### B1. State-changing actions check session (CSRF) `- [ ]`
```bash
grep -rnE "checkSession|validateToken" ${CODE_DIRS} 2>/dev/null || true
grep -rnE "\\\$_POST\b|\\\$_REQUEST\b" ${CODE_DIRS} 2>/dev/null || true
```
For every handler that writes to the DB, updates settings, deletes data, or modifies files on a POST/GET action:
- PASS if `checkSession()` (and/or `validateToken()`) runs before the mutation.
- FAIL if a state-changing endpoint accepts input without CSRF protection.

### B2. Permission checks (`isAllowedTo` / `allowedTo`) `- [ ]`
```bash
grep -rnE "isAllowedTo|allowedTo|is_admin" ${CODE_DIRS} 2>/dev/null || true
```
Verify that:
- Admin areas/actions enforce `isAllowedTo('admin_forum')` or a dedicated mod permission.
- User-facing destructive or privileged actions verify ownership or permission server-side (never rely on hiding buttons in the template).

---

## PART C — Input Handling & Output Escaping (XSS)

### C1. Raw superglobals (`$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`) `- [ ]`
```bash
grep -rnE "\\\$_(GET|POST|REQUEST|COOKIE|SERVER)\[" ${CODE_DIRS} ${THEME_DIRS} 2>/dev/null || echo "Clean"
```
Inspect each hit:
- Verify values are cast (`(int)`), validated against an allowlist, or sanitized via `$smcFunc['htmlspecialchars']` before storage or output. - **Note:** This check assumes SMF's standard `$smcFunc['htmlspecialchars']`. If your mod uses a custom wrapper or helper for escaping/sanitization, adjust this step accordingly.
- Flag any raw `$_GET`/`$_POST` echoed straight into HTML or passed into redirects/includes.

### C2. Unescaped template / AJAX output `- [ ]`
```bash
grep -rnE "echo\s+\\\$|print\s+\\\$" ${THEME_DIRS} 2>/dev/null || true
grep -rnE "innerHTML|document\.write|dangerouslySetInnerHTML" ${THEME_DIRS} 2>/dev/null || echo "Clean"
```
Spot-check dynamic output in templates and JS:
- PASS if user-supplied text is escaped for its context (HTML, attribute, or JSON via `json_encode`).
- Note: SMF's `parse_bbc()` output is safe only for intentionally formatted BBC content.

---

## PART D — Dangerous Functions & File Hygiene

### D1. Code execution & risky PHP functions `- [ ]`
```bash
grep -rnE "\b(eval|exec|shell_exec|system|passthru|proc_open|popen|unserialize|create_function|extract)\s*\(" ${CODE_DIRS} ${THEME_DIRS} ${INSTALL_FILES} 2>/dev/null || echo "Clean"
```
PASS if none are present, or each hit is strictly justified and receives no untrusted input.

### D2. Dynamic `include` / `require` paths `- [ ]`
```bash
grep -rnE "\b(include|include_once|require|require_once)\s*\(?.*\\\$" ${CODE_DIRS} ${THEME_DIRS} ${INSTALL_FILES} 2>/dev/null || echo "Clean"
```
Verify any dynamic path uses SMF path constants (`$sourcedir`, `$themedir`, `$boarddir`) and never unvalidated user input (path traversal / LFI).

### D3. Direct-access guard in procedural PHP files (optional) `- [ ]`
```bash
grep -rL "defined('SMF')" ${CODE_DIRS} ${THEME_DIRS} 2>/dev/null | grep '\.php$' || echo "All PHP files guarded"
```
**Note:** Class-based / namespaced files (PSR-4) and pure language files do **not** require `if (!defined('SMF')) die('No direct access...');` because they have no top-level side effects when accessed directly. Flag only procedural entry-point scripts that execute code on load. If your mod intentionally omits this guard on class files, mark `N/A` or `PASS`.

---

## Findings Log
| Step | Result | Evidence |
|------|--------|----------|
| A1 | | |
| A2 | | |
| B1 | | |
| B2 | | |
| C1 | | |
| C2 | | |
| D1 | | |
| D2 | | |
| D3 | | |