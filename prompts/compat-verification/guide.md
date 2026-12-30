# SMF 2.1 PHP & Database Compatibility Verification

> **For: local agent with limited context (or manual check).**
> Work through the steps IN ORDER. After each step, tick its checkbox
> (`- [ ]` -> `- [x]`) and append one line to the Findings Log at the bottom.
> Treat hits as **leads to inspect**, not automatic failures.

## Parameters (set before running)
> **Sensible defaults:** Path variables default to SMF's standard layout (`Sources/`,
> `Themes/default/`). Change them if your mod uses a custom directory structure, and
> leave optional parameters blank (`""`) if not applicable.

- `MOD_DIR`: `/path/to/your/mod`  *(required)*
- `PHP_FLOOR`: `7.4`  *(required — minimum PHP version supported by the mod)*
- `CODE_DIRS`: `Sources`  *(required — space-separated)*
- `THEME_DIRS`: `Themes/default`  *(optional)*
- `INSTALL_FILES`: `install.php installCheck.php uninstall.php`  *(optional)*
- `SMF_CORE`: ``  *(optional — path to a local SMF 2.1 install for cross-checks)*
- `SQL_SURFACE`: ``  *(optional — path or file listing raw SQL queries, if separate)*

---

## PART A — PHP Floor & Syntax Compatibility

### A1. PHP lint (`php -l`) across all mod files `- [ ]`
```bash
cd "${MOD_DIR}"
find ${CODE_DIRS} ${THEME_DIRS} ${INSTALL_FILES} -type f -name '*.php' 2>/dev/null \
  | xargs -r -n1 php -l
```
PASS if every PHP file exits with `No syntax errors detected`. If you have a container or binary for `${PHP_FLOOR}`, run `php -l` with that exact version as well.

### A2. Declared PHP version consistency `- [ ]`
```bash
[ -f composer.json ] && grep -n '"php"' composer.json || echo "No composer.json (skipped)"
grep -rn "version_compare.*PHP_VERSION" ${INSTALL_FILES} ${CODE_DIRS} 2>/dev/null || echo "No runtime PHP check found"
```
Verify that `composer.json` (if present) and any `installCheck.php` / runtime check match `${PHP_FLOOR}`.

### A3. Syntax & features newer than `PHP_FLOOR` `- [ ]`
```bash
grep -rnE "\b(readonly|enum|match\s*\(|str_contains|str_starts_with|str_ends_with|array_is_list)\b|\?->" ${CODE_DIRS} ${THEME_DIRS} ${INSTALL_FILES} 2>/dev/null || echo "Clean"
```
Check any hits against `${PHP_FLOOR}`:
- **PHP 7.4 floor:** Flag `match()`, `?->`, `union types`, `readonly`, `enum`, `str_contains`/`str_starts_with`/`str_ends_with`, named arguments, constructor property promotion.
- **PHP 8.0 floor:** Flag `readonly`, `enum`, `fibers`, `array_is_list`, intersection types.
- **PHP 8.1+ floor:** Adjust manually for newer features (`readonly class`, DNF types, typed class constants, etc.).

### A4. Deprecated PHP functions / patterns `- [ ]`
```bash
grep -rnE "\b(each|create_function|utf8_encode|utf8_decode|strftime|gmstrftime)\s*\(" ${CODE_DIRS} ${THEME_DIRS} ${INSTALL_FILES} 2>/dev/null || echo "Clean"
```
PASS if none are present, or flag for replacement to stay clean on PHP 8.1–8.4.

---

## PART B — Database Compatibility (MySQL >= 5.6, MariaDB >= 10, PostgreSQL >= 9.6)

### B1. Inventory DB schema and query calls `- [ ]`
```bash
grep -rnE "db_create_table|db_add_column|db_change_column|db_query|db_insert" ${INSTALL_FILES} ${CODE_DIRS} ${SQL_SURFACE} 2>/dev/null || echo "No DB calls found"
```
Use the output to review every table definition and raw SQL query in B2 and B3.

### B2. Engine-specific SQL & syntax traps `- [ ]`
```bash
grep -rnE "GROUP_CONCAT|FIND_IN_SET|IFNULL|LIMIT\s+[0-9]+\s*,\s*[0-9]+|BACKTICK|\`" ${INSTALL_FILES} ${CODE_DIRS} ${SQL_SURFACE} 2>/dev/null || echo "Clean"
```
Check for portability issues across MySQL, MariaDB, and PostgreSQL:
- Avoid backticks `` ` `` in raw queries (PostgreSQL rejects them).
- Avoid `LIMIT offset, count` (use `LIMIT count OFFSET offset` or SMF's placeholders).
- Avoid MySQL-only functions (`IFNULL`, `GROUP_CONCAT`, `FIND_IN_SET`) unless guarded by `$smcFunc['db_title']` / engine checks.

### B3. Schema types & reserved keywords `- [ ]`
Inspect every `db_create_table` / `db_add_column` definition from B1:
- Use SMF's abstract column types (`int`, `varchar`, `text`, `tinyint`, etc.) rather than raw engine-specific SQL.
- Verify column and index names do not collide with PostgreSQL/MySQL reserved words (e.g., `order`, `group`, `user`, `key`, `value`).
- On `GROUP BY` queries, verify all non-aggregated `SELECT` columns are included (for MySQL `ONLY_FULL_GROUP_BY` and PostgreSQL compatibility).

---

## PART C — Optional SMF Core Cross-Check

### C1. Check against local `SMF_CORE` (if set) `- [ ]`
```bash
if [ -n "${SMF_CORE}" ] && [ -d "${SMF_CORE}" ]; then
  echo "SMF_CORE configured at ${SMF_CORE}"
  grep -rnE "call_integration_hook|add_integration_function" "${SMF_CORE}/Sources" 2>/dev/null | head -n 5
else
  echo "SMF_CORE not set (skipped)"
fi
```
If `SMF_CORE` is set, verify any SMF core functions or hooks your mod calls still exist with matching signatures in SMF 2.1.

---

## Findings Log
| Step | Result | Evidence |
|------|--------|----------|
| A1 | | |
| A2 | | |
| A3 | | |
| A4 | | |
| B1 | | |
| B2 | | |
| B3 | | |
| C1 | | |