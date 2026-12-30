# Generic `Makefile` (`builds/`)

A reusable `Makefile` for SMF 2.1 mods. Metadata (`PKG_ID`, `VERSION`, `PKG_NAME`, `ZIP_NAME`) is read directly from `package-info.xml`. Composer, PHPStan, PHPCS, PHPUnit, and frontend targets are optional and skip cleanly if not configured.

## Installation

Copy `builds/Makefile` into the root of your mod:

```bash
curl -fsSL [https://raw.githubusercontent.com/MissAllSunday/SMFTools/main/builds/Makefile](https://raw.githubusercontent.com/MissAllSunday/SMFTools/main/builds/Makefile) -o Makefile
```

## Customization (`Makefile.local`)

The shared `Makefile` includes an optional `Makefile.local` file from the mod root (`-include Makefile.local`). Use it to keep per-mod overrides out of the shared `Makefile` so you can update `Makefile` without losing local settings.

1. Create `Makefile.local` in the root of your mod (see `builds/Makefile.local.example`).
2. Override only the variables your mod needs:

```makefile
PHP_FLOOR := 8.2
PKG_DIRS  := Sources/MyMod Themes/default
PKG_FILES := package-info.xml readme.md install.php installCheck.php
SMF_DIR   := /var/www/smf
```

You can also override any variable directly from the CLI for a single run:

```bash
make sync SMF_DIR=/var/www/smf
make package PHP_FLOOR=8.2
```

### Configurable Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PKG_XML` | `package-info.xml` | Path to the SMF package manifest used to extract `PKG_ID`, `VERSION`, and `ZIP_NAME`. |
| `BUILD_DIR` | `build/package` | Staging directory where packaged files are copied and syntax-checked before zipping. |
| `DIST_DIR` | `dist` | Output directory where the final `.zip` archive is written. |
| `VENDOR_DIR` | `vendor` | Composer vendor directory (used by `coverage` and removed by `distclean`). |
| `PHP_FLOOR` | `7.4` | Minimum PHP version enforced by `make install`. |
| `PKG_FILES` | `$(wildcard package-info.xml readme.md readme.txt install.php installCheck.php)` \vert{} Root-level files copied into the package archive. \vert{} \vert{} `PKG_DIRS` \vert{} `$(wildcard Sources Themes)` | Directories copied into both the package archive and `make sync`. |
| `SMF_DIR` | *(empty)* | Path to a local SMF 2.1 installation used by `make sync`. |

## Commands

| Command | Description |
|---------|-------------|
| `make help` | Default target. Lists all available targets parsed from `##` comments, plus current `PKG_ID`, `VERSION`, `PHP_FLOOR`, `SMF_DIR`, and `ZIP_NAME`. |
| `make install` | Verifies the active PHP version meets `PHP_FLOOR`, then runs `composer install --no-interaction --prefer-dist --no-progress`. Skips cleanly if no `composer.json` exists. |
| `make update` | Runs `composer update --no-interaction` to refresh `composer.lock` from declared constraints. Skips cleanly if no `composer.json` exists. |
| `make validate-xml` | Validates `$(PKG_XML)` syntax using `xmllint --noout`. Skips cleanly if `package-info.xml` or `xmllint` is missing. |
| `make version-check` | Compares `<version>` in `package-info.xml` against `"version"` in `composer.json` (if present and set). Fails if they do not match. |
| `make lint` | Runs `composer phpstan` if `"phpstan"` is present in `composer.json`. Skips cleanly if not configured. |
| `make cs` | Runs `composer phpcs` or `composer cs-check` if configured in `composer.json`. Skips cleanly if not configured. |
| `make cs-fix` | Auto-fixes code style using `composer cs-fix` or `composer phpcbf` if configured in `composer.json`. Skips cleanly if not configured. |
| `make test` | Runs `composer phpunit` if `"phpunit"` is present in `composer.json`. Skips cleanly if not configured. |
| `make coverage` | Runs `$(VENDOR_DIR)/bin/phpunit -c phpunit.xml.dist --coverage-html build/coverage` and outputs the HTML report to `build/coverage/index.html`. Skips cleanly if PHPUnit or `phpunit.xml.dist` is missing. |
| `make ui-install` | Runs `npm ci` if `package.json` exists. Skips cleanly for PHP-only mods. |
| `make ui-build` | Runs `npm run build` if `package.json` exists. Skips cleanly for PHP-only mods. |
| `make ci` | Composite target that runs `validate-xml`, `version-check`, `lint`, `cs`, and `test` in sequence to mirror CI locally. |
| `make package` | Runs `validate-xml`, `version-check`, `lint`, and `test` first, copies `PKG_FILES` and `PKG_DIRS` into `$(BUILD_DIR)`, runs `php -l` on every packaged `.php` file, builds `$(DIST_DIR)/$(ZIP_NAME)` with `zip -r -X -9`, prints the archive size, and lists its contents. |
| `make sync SMF_DIR=/path/to/smf` | Intended for local development and debugging. Quickly copies `PKG_DIRS` (e.g., `Sources/`, `Themes/`) straight into an existing SMF 2.1 installation so you can iterate without rebuilding the `.zip`. Requires the mod to already be installed and to mirror SMF's directory layout. Does **not** copy `PKG_FILES` (`package-info.xml`, `install.php`, etc.), register hooks, or run database changes; remember to update hooks and DB schema manually if your changes affect them. |
| `make clean` | Removes `build/`, `dist/`, and `.phpunit.cache` while keeping `$(VENDOR_DIR)/`. |
| `make distclean` | Runs `clean` and also removes `$(VENDOR_DIR)/`. |