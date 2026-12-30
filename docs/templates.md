# Boilerplate Templates (`templates/`)

Starter configuration files for SMF 2.1 mods. They align with [`builds/Makefile`](makefile.md), the `ci-audit` guide, and modern PHP defaults (**PHP `>=8.2`**, **MPL-2.0** license) so new mods can adopt static analysis, unit testing, and CI without starting from scratch.

## Directory Layout

```text
templates/
├── .github/
│   └── workflows/
│       └── ci.yml
├── stubs/
│   └── smf.php
├── tests/
│   └── bootstrap.php
├── composer.json
├── package-info.xml
├── phpstan.neon.dist
└── phpunit.xml.dist
```

## Included Files

| File | Required? | Purpose |
|------|-----------|---------|
| `package-info.xml` | Yes | Minimal SMF 2.1 package manifest with `<id>`, `<name>`, `<type>`, `<version>`, `<install for="2.1 - 2.1.99">`, and matching `<uninstall for="2.1 - 2.1.99">` blocks. Includes commented examples for `<require-dir>`, `<database>`, and `<hook>`. |
| `composer.json` | Optional | Declares `php: >=8.2`, `MPL-2.0` license, PSR-4 autoloading (`Sources/ModName/` and `tests/`), and `phpstan` / `phpunit` scripts wired to match `make lint` and `make test`. |
| `.github/workflows/ci.yml` | Optional | GitHub Actions workflow testing PHP `8.2`, `8.3`, and `8.4` with Composer validation, dependency caching, `php -l` syntax linting, `composer phpstan`, and `composer phpunit`. |
| `phpstan.neon.dist` | Optional | Starter PHPStan configuration at level `5` pointing at `Sources/ModName` and loading `stubs/smf.php` via `stubFiles`. |
| `phpunit.xml.dist` | Optional | Starter PHPUnit configuration pointing at `tests/bootstrap.php` and the `tests/` directory. |
| `stubs/smf.php` | Optional | Typed stubs for common SMF 2.1 core functions so PHPStan and standalone PHPUnit runs do not fail on undefined functions. |
| `tests/bootstrap.php` | Optional | Defines `SMF` (`1`) if missing, then loads `vendor/autoload.php` and `stubs/smf.php` for PHPUnit. |
| `.gitignore` | Optional | Ignores `Makefile` build artifacts (`build/`, `dist/`), `Makefile.local`, `vendor/`, `node_modules/`, PHPUnit caches, and common editor/OS files. |

## How to Use

1. Copy the files you want from `templates/` into the root of your mod.
2. Replace the placeholder values:
   - `Author:ModName` / `Mod Display Name` in `package-info.xml`.
   - `author/mod-name` and `ModName\\` namespaces in `composer.json`.
   - `Sources/ModName` paths in `phpstan.neon.dist` and `phpunit.xml.dist`.
3. Adjust the PHP floor if your mod supports a version other than `8.2`:
   - `require.php` in `composer.json`.
   - `strategy.matrix.php` in `.github/workflows/ci.yml`.
   - `PHP_FLOOR` in `Makefile.local` (see [`docs/makefile.md`](makefile.md)).
4. Update `stubs/smf.php` to include or trim SMF core function signatures as needed by your mod.
5. Run `make install`, `make lint`, and `make test` to verify everything works locally.

## Notes

- **Optional tooling:** If you omit `composer.json`, `phpstan.neon.dist`, or `phpunit.xml.dist`, `builds/Makefile` skips `install`, `lint`, `test`, and `coverage` cleanly.
- **Isolated stubs:** `stubs/smf.php` declares global functions without `function_exists()` guards. It is intended for standalone PHPStan analysis and isolated PHPUnit runs where SMF core is not loaded.
- **Local `Makefile` overrides:** For per-mod `Makefile` variables (`PHP_FLOOR`, `PKG_DIRS`, `SMF_DIR`), copy `builds/Makefile.local.example` instead of modifying the shared `Makefile`.