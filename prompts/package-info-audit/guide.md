# SMF 2.1 `package-info.xml` Audit

> **For: local agent with limited context (or manual check).**
> Work through the steps IN ORDER. After each step, tick its checkbox
> (`- [ ]` -> `- [x]`) and append one line to the Findings Log at the bottom.
> Treat hits as **leads to inspect**, not automatic failures.

## Parameters (set before running)
> **Sensible defaults:** Path variables default to SMF's standard layout (`Sources/`,
> `Themes/default/`). Change them if your mod uses a custom directory structure, and
> leave optional parameters blank (`""`) if not applicable.

- `MOD_DIR`: `/path/to/your/mod`  *(required)*
- `PKG_XML`: `package-info.xml` *(required - path relative to `MOD_DIR`)*
- `CODE_DIRS`: `Sources` *(required - space-separated)*
- `THEME_DIRS`: `Themes/default` *(optional)*
- `SMF_RANGE`: `2.1 - 2.1.99` *(required - expected `for="..."` version range)*
- `COMPOSER_JSON`: `composer.json` *(optional - for version parity check)*
- `README_FILE`: `readme.md` *(optional - e.g. `readme.txt` or `readme.md`; leave blank if none)*
- `CHANGELOG_FILE`: `` *(optional - leave blank if changelog lives inside `README_FILE` or is omitted)*

---

## PART A: XML Syntax & Metadata

- [ ] **A1. Validate XML syntax**
  - Run `xmllint --noout "$MOD_DIR/$PKG_XML"` (or `make -C "$MOD_DIR" validate-xml` if the repo uses `SMFTools`'s `Makefile`).
  - If `xmllint` is unavailable, inspect `$MOD_DIR/$PKG_XML` for unclosed tags, unescaped `&`, `<`, or `>` characters, and valid UTF-8 encoding.
- [ ] **A2. Verify required header elements**
  - Confirm `<id>`, `<name>`, `<type>`, and `<version>` are present and non-empty.
  - Confirm `<id>` follows the `Author:ModName` convention and `<type>` is `modification` (unless it is a theme or language pack).
- [ ] **A3. Version parity check**
  - Compare `<version>` in `$MOD_DIR/$PKG_XML` against:
    - `$MOD_DIR/$COMPOSER_JSON` `"version"` (if set; or run `make -C "$MOD_DIR" version-check`).
    - Any version constant inside `$CODE_DIRS` (e.g. `const VERSION`, `$_version`, `$mod_version`).
    - The latest git tag or top changelog entry in `$MOD_DIR/$CHANGELOG_FILE` (or the changelog section inside `$MOD_DIR/$README_FILE` if `CHANGELOG_FILE` is blank or absent).
  - Flag any mismatch.
  - Flag outdated ranges (e.g. `2.0`, `2.0.x`) or overly broad wildcards unless the mod explicitly supports them.
- [ ] **B2. Check `<upgrade>` blocks (if present)**
  - Confirm each `<upgrade from="...">` uses valid version patterns and matches actual prior releases.
  - Confirm upgrade blocks do not reference deleted scripts or removed files.
- [ ] **B3. Check `<readme>` tags**
  - Confirm every file referenced by `<readme>` exists inside `$MOD_DIR` (e.g. `readme.txt`, `readme.md`).
  - Confirm `parsebbc="true"` is set when using BBCode (common for `readme.txt`), and omitted or `false` for plain Markdown (`readme.md`).

---

## PART C: File & Directory References

- [ ] **C1. Verify `<require-file>` and `<require-dir>` sources**
  - For every `<require-file name="...">` and `<require-dir name="...">`, confirm the source path exists under `$MOD_DIR`. - Confirm destinations use valid SMF placeholders (`$sourcedir`, `$themedir`, `$languagedir`, `$boarddir`, etc.). - [ ] **C2. Check `<remove-file>` and `<remove-dir>` symmetry** - Every directory or file added via `<require-dir>` / `<require-file>` in `<install>` should have a matching `<remove-dir>` / `<remove-file>` in `<uninstall>`. - Flag any accidental over-deletion (for example, removing `$sourcedir` or `$themedir` instead of the mod's own subfolder). - [ ] **C3. Verify `<code>`, `<database>`, and `<redirect>` scripts** - Confirm every script referenced by `<code>`, `<database>`, or `<redirect>` exists under `$MOD_DIR`.
  - Confirm `<install>` database/code scripts have matching cleanup logic (or documented intentional retention) in `<uninstall>`.

---

## PART D: Hooks & Modifications

- [ ] **D1. Audit `<hook>` symmetry**
  - List every `<hook ...>` in `<install>` and confirm an identical `<hook reverse="true" ...>` exists in `<uninstall>`.
  - Confirm the `hook`, `function`, and `file` attributes match exactly between install and uninstall.
- [ ] **D2. Verify hook targets exist in code**
  - For each `<hook>`, confirm the referenced `file` exists under the mapped destination path in `$MOD_DIR` (`$CODE_DIRS` / `$THEME_DIRS`) and that the declared `function` (or `Class::method`) actually exists in that file. - [ ] **D3. Check `<modification>` files (if any)** - Confirm any referenced XML modification file exists under `$MOD_DIR` and passes `xmllint --noout`.
  - Note whether a core edit can be replaced by a hook (preferred for SMF 2.1).

---

## Findings Log

| Step | Severity | Issue / Observation | Status |
|------|----------|---------------------|--------|
|      |          |                     |        |