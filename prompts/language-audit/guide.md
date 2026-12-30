# SMF 2.1 Language Files Audit

> **For: local agent with limited context (or manual check).**
> Work through the steps IN ORDER. After each step, tick its checkbox
> (`- [ ]` -> `- [x]`) and append one line to the Findings Log at the bottom.
> Treat hits as **leads to inspect**, not automatic failures.

## Parameters (set before running)
> **Sensible defaults:** Path variables default to SMF's standard layout (`Sources/`,
> `Themes/default/languages/`). Change them if your mod uses a custom directory
> structure, and leave optional parameters blank (`""`) if not applicable.

- `MOD_DIR`: `/path/to/your/mod` *(required)*
- `CODE_DIRS`: `Sources` *(required - space-separated)*
- `THEME_DIRS`: `Themes/default` *(optional - template files referencing `$txt`)*
- `LANG_DIR`: `Themes/default/languages` *(required - directory holding `.english.php` and translations)*
- `LANG_PREFIX`: `` *(optional - e.g. `MyMod` to scope files like `MyMod.english.php`)*
- `BASE_LANG`: `english` *(required - canonical fallback language)*
- `PKG_XML`: `package-info.xml` *(optional - to verify language files are packaged)*

---

## PART A: File Encoding, Syntax & Naming

- [ ] **A1. Verify PHP syntax of all language files**
    - Run `php -l` on every `.php` file inside `$MOD_DIR/$LANG_DIR` (filter by `$LANG_PREFIX` if set). - Flag any parse errors or short open tags (`<?`). 
    - [ ] **A2. Check UTF-8 encoding and BOM** - Confirm language files are UTF-8 encoded without a byte order mark (BOM). - Flag files with a leading `\xEF\xBB\xBF` sequence or invalid UTF-8 bytes. 
    - [ ] **A3. Verify SMF security guard and naming convention** - Confirm each file starts with the `if (!defined('SMF'))` guard (or is loaded strictly within SMF context) and follows the `<ModName>.<language>.php` naming pattern. - Check that `<language>` names match SMF 2.1 conventions (e.g. `english`, `spanish_latin`, `spanish_es`, `french`). 
    - [ ] **A4. Confirm language files are packaged** - If `$PKG_XML` is set, confirm every file in `$MOD_DIR/$LANG_DIR` (or its parent directory) is included via `<require-file>` or `<require-dir>` in `<install>` and cleaned up in `<uninstall>`.

---

## PART B: Missing & Unused `$txt` Keys  
- [ ] **B1. Inventory base language keys** - Extract all `$txt['...']` (and `$helptxt['...']`, `$editortxt['...']`) keys defined in `$MOD_DIR/$LANG_DIR/*.$BASE_LANG.php`. - Flag duplicate key definitions inside the same file. 
- [ ] **B2. Find missing keys referenced in code and templates** - Search `$CODE_DIRS` and `$THEME_DIRS` (relative to `$MOD_DIR`) for `$txt['...']`, `$helptxt['...']`, and `loadLanguage(...)` calls belonging to this mod.
    - Flag any key used in PHP or template files that is missing from the base `$BASE_LANG` file (ignoring core SMF `$txt` keys).
- [ ] **B3. Find unused keys in base language file**
    - Compare the keys defined in B1 against references found in B2 (including dynamic keys built via string concatenation such as `$txt['mymod_' .$key]`).
    - Log potentially unused keys as leads to inspect before removing.

---

## PART C: Translation Parity & String Quality

- [ ] **C1. Compare translations against base language**
    - For every non-`$BASE_LANG` file in `$MOD_DIR/$LANG_DIR`, diff its defined `$txt` / `$helptxt` keys against the base `$BASE_LANG` file.
    - Flag missing keys (will fall back to English or trigger undefined index notices if `loadLanguage` does not load English first) and obsolete/extra keys no longer in the base file.
- [ ] **C2. Verify `sprintf` placeholders match**
    - For strings containing format specifiers (`%s`, `%d`, `%1$s`, etc.), confirm each translation uses the same count and compatible types as the base `$BASE_LANG` string.
- [ ] **C3. Check HTML and quote escaping**
    - Flag unescaped quotes, broken HTML tags, or mismatched anchor/link placeholders (`<a>...</a>`) in translated strings.
    - Flag any raw user-facing PHP variables interpolated directly into strings where `sprintf` or SMF placeholders should be used.

---

## Findings Log

| Step | Severity | Issue / Observation | Status |
|------|----------|---------------------|--------|
|      |          |                     |        |