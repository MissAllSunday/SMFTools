# Generic SMF 2.1 mod - development & packaging helper.
#
# Run `make` (or `make help`) to list available targets.
# Override defaults via CLI or a local `Makefile.local` file.

SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
.DEFAULT_GOAL := help

# ── Optional per-mod overrides (kept out of the shared Makefile) ──────────────
-include Makefile.local

# ── Metadata read straight from package-info.xml ──────────────────────────────
PKG_XML  ?= package-info.xml
PKG_ID   := $(shell [ -f "$(PKG_XML)" ] && sed -n 's:^[[:space:]]*<id>\(.*\)</id>.*:\1:p' "$(PKG_XML)" | head -1 || echo "unknown:mod")
VERSION  := $(shell [ -f "$(PKG_XML)" ] && sed -n 's:^[[:space:]]*<version>\(.*\)</version>.*:\1:p' "$(PKG_XML)" | head -1 || echo "0.0.0")
PKG_NAME := $(lastword $(subst :, ,$(PKG_ID)))
ZIP_NAME := $(PKG_NAME)-$(VERSION).zip

# ── Paths & configurable inputs ───────────────────────────────────────────────
BUILD_DIR  ?= build/package
DIST_DIR   ?= dist
VENDOR_DIR ?= vendor
PHP_FLOOR  ?= 8.2

# Files and dirs to include in the package zip (override in Makefile.local if needed)
PKG_FILES  ?= $(wildcard package-info.xml readme.md readme.txt install.php installCheck.php)
PKG_DIRS   ?= $(wildcard Sources Themes)

# Optional: local SMF 2.1 install used by `make sync` (make sync SMF_DIR=/path/to/smf)
SMF_DIR    ?=

.PHONY: help install update lint test coverage package sync clean distclean validate-xml cs cs-fix version-check ui-install ui-build ci

## Show this help
help:
	@echo "SMF Mod: $(PKG_ID) v$(VERSION)"
	@echo ""
	@awk '/^## / { desc = substr($$0, 4); next } \
		/^[a-zA-Z_-]+:/ && desc != "" { target = $$1; sub(/:$$/, "", target); \
		printf "  make %-15s %s\n", target, desc; desc = "" }' $(MAKEFILE_LIST)
	@echo ""
	@echo "Variables: PHP_FLOOR=$(PHP_FLOOR) SMF_DIR=$(SMF_DIR)"
	@echo "Package:   $(ZIP_NAME)"

## Install composer dependencies (skipped if no composer.json)
install:
	@php -r 'exit(version_compare(PHP_VERSION, "$(PHP_FLOOR)", "<") ? 1 : 0);' \
		|| { echo "Error: PHP $(PHP_FLOOR) or greater is required."; exit 1; }
	@if [ -f composer.json ]; then \
		echo "==> Installing composer dependencies..."; \
		composer install --no-interaction --prefer-dist --no-progress; \
	else \
		echo "==> No composer.json found (skipped)."; \
	fi

## Refresh composer.lock from declared constraints
update:
	@if [ -f composer.json ]; then \
		composer update --no-interaction; \
	else \
		echo "==> No composer.json found (skipped)."; \
	fi

## Static analysis (PHPStan, if configured in composer.json)
lint:
	@if [ -f composer.json ] && grep -q '"phpstan"' composer.json; then \
		echo "==> Running PHPStan..."; \
		composer phpstan; \
	else \
		echo "==> PHPStan not configured (skipped)."; \
	fi

## Unit tests (PHPUnit, if configured in composer.json)
test:
	@if [ -f composer.json ] && grep -q '"phpunit"' composer.json; then \
		echo "==> Running PHPUnit..."; \
		composer phpunit; \
	else \
		echo "==> PHPUnit not configured (skipped)."; \
	fi

## HTML coverage report in build/coverage
coverage:
	@if [ -f "$(VENDOR_DIR)/bin/phpunit" ] && [ -f phpunit.xml.dist ]; then \
		echo "==> Generating coverage report..."; \
		$(VENDOR_DIR)/bin/phpunit -c phpunit.xml.dist --coverage-html build/coverage; \
		echo "==> build/coverage/index.html"; \
	else \
		echo "==> PHPUnit or phpunit.xml.dist not found (skipped)."; \
	fi

## Build the installable SMF zip in $(DIST_DIR) (runs validate-xml, version-check, lint, test)
package: validate-xml version-check lint test
	@echo "==> Building $(ZIP_NAME)..."
	@rm -rf "$(BUILD_DIR)" && mkdir -p "$(BUILD_DIR)" "$(DIST_DIR)"
	@if [ -n "$(PKG_FILES)" ]; then cp -a $(PKG_FILES) "$(BUILD_DIR)/"; fi
	@for dir in $(PKG_DIRS); do \
		if [ -d "$$dir" ]; then \
			mkdir -p "$(BUILD_DIR)/$$dir"; \
			cp -a "$$dir/." "$(BUILD_DIR)/$$dir/"; \
		fi; \
	done
	@echo "==> Syntax checking packaged PHP files..."
	@find "$(BUILD_DIR)" -name '*.php' -print0 | xargs -0 -n1 php -l > /dev/null
	@rm -f "$(DIST_DIR)/$(ZIP_NAME)"
	@cd "$(BUILD_DIR)" && zip -r -X -9 "$(CURDIR)/$(DIST_DIR)/$(ZIP_NAME)" $(PKG_FILES) $(PKG_DIRS) > /dev/null
	@echo "==> Created $(DIST_DIR)/$(ZIP_NAME) ($$(du -h "$(DIST_DIR)/$(ZIP_NAME)" | cut -f1))"
	@unzip -l "$(DIST_DIR)/$(ZIP_NAME)" | tail -n +4 | head -n -2

## Copy packaged directories into a local SMF install (set SMF_DIR=/path/to/smf)
sync:
	@if [ -z "$(SMF_DIR)" ]; then echo "Error: set SMF_DIR, e.g. make sync SMF_DIR=/var/www/smf"; exit 1; fi
	@if [ ! -f "$(SMF_DIR)/index.php" ]; then echo "Error: $(SMF_DIR) does not look like an SMF install."; exit 1; fi
	@echo "==> Syncing $(PKG_DIRS) to $(SMF_DIR)..."
	@for dir in $(PKG_DIRS); do \
		if [ -d "$$dir" ]; then \
			mkdir -p "$(SMF_DIR)/$$dir"; \
			cp -a "$$dir/." "$(SMF_DIR)/$$dir/"; \
		fi; \
	done
	@echo "==> Synced $(PKG_DIRS) for local debugging. Remember to update hooks or DB schema manually if changed."

## Remove build artifacts (keeps vendor/)
clean:
	@echo "==> Cleaning build/, dist/ and .phpunit.cache..."
	@rm -rf build dist .phpunit.cache

## Remove build artifacts and composer dependencies
distclean: clean
	@echo "==> Removing $(VENDOR_DIR)/..."
	@rm -rf $(VENDOR_DIR)

## Validate package-info.xml syntax (requires xmllint)
validate-xml:
	@if [ ! -f "$(PKG_XML)" ]; then \
		echo "==> $(PKG_XML) not found (skipped)."; \
	elif command -v xmllint > /dev/null 2>&1; then \
		echo "==> Validating $(PKG_XML)..."; \
		xmllint --noout "$(PKG_XML)"; \
		echo "==> $(PKG_XML) is valid."; \
	else \
		echo "==> xmllint not installed (skipped)."; \
	fi

## Code style check (phpcs or php-cs-fixer, if configured in composer.json)
cs:
	@if [ -f composer.json ] && grep -q '"phpcs"' composer.json; then \
		echo "==> Running PHPCS..."; \
		composer phpcs; \
	elif [ -f composer.json ] && grep -q '"cs-check"' composer.json; then \
		echo "==> Running cs-check..."; \
		composer cs-check; \
	else \
		echo "==> Code style check not configured (skipped)."; \
	fi

## Auto-fix code style (php-cs-fixer / phpcbf, if configured in composer.json)
cs-fix:
	@if [ -f composer.json ] && grep -q '"cs-fix"' composer.json; then \
		echo "==> Fixing code style..."; \
		composer cs-fix; \
	elif [ -f composer.json ] && grep -q '"phpcbf"' composer.json; then \
		echo "==> Running PHPCBF..."; \
		composer phpcbf; \
	else \
		echo "==> Code style fixer not configured (skipped)."; \
	fi

## Compare version in package-info.xml with composer.json (if set)
version-check:
	@if [ -f composer.json ]; then \
		COMP_VER=$$(php -r '$$d = json_decode(file_get_contents("composer.json"), true); echo $$d["version"] ?? "";'); \
		if [ -n "$$COMP_VER" ] && [ "$$COMP_VER" != "$(VERSION)" ]; then \
			echo "Error: version mismatch (package-info.xml=$(VERSION), composer.json=$$COMP_VER)"; \
			exit 1; \
		fi; \
	fi
	@echo "==> Version OK: $(VERSION)"

## Install frontend dependencies (skipped if no package.json)
ui-install:
	@if [ -f package.json ]; then \
		echo "==> Installing frontend dependencies..."; \
		npm ci; \
	else \
		echo "==> No package.json found (skipped)."; \
	fi

## Build frontend assets (skipped if no package.json)
ui-build:
	@if [ -f package.json ]; then \
		echo "==> Building frontend assets..."; \
		npm run build; \
	else \
		echo "==> No package.json found (skipped)."; \
	fi

## Run all local CI checks (validate-xml, version-check, lint, cs, test)
ci: validate-xml version-check lint cs test