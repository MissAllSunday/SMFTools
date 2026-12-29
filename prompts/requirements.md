# Requirements — SMF 2.1 Compatibility Verification Guide

Keep this file separate from the verification guide so the local agent doesn't waste context loading setup instructions during execution.

## 1. System & CLI Tools
- **Unix-like shell** (`bash` / `sh`) with standard utilities: `grep` (supporting `-E`), `find`, and `head`.
  - *Linux / macOS:* Included by default.
  - *Windows:* Use Git Bash or WSL.
- **Docker** *(optional, recommended)*: Needed only for **A2** (syntax linting against a real `php:${PHP_FLOOR}-cli` container) and **B9** (empirical testing against MySQL 5.6, MariaDB 10, and PostgreSQL 9.6). If unavailable, the guide falls back to **A3** and static `grep` checks.
- **PHP CLI & Composer** *(optional)*: Needed for **A3** (`PHPCompatibility`), **A4** (`composer.lock` inspection), and **A6** (`phpunit` / `phpstan`). Skipped automatically if the mod does not use Composer.
- **Git** *(optional)*: Used to revert `composer.json` / `composer.lock` after **A3** (`git checkout -- ...`) and keep the guide untracked.
- **Local SMF 2.1 copy** *(read-only, optional)*: Referenced only if the agent needs to inspect core driver behavior (`SMF_DB_PG`, `SMF_PKG_MYSQL`, `SMF_INSTALL`).
- **Node.js & npm** *(optional)*: Only needed if the mod includes a frontend build step (`package.json`).

## 2. Local LLM / Agent Requirements
- **Tooling:** Must support **terminal command execution** and **file editing** (to tick `- [ ]` -> `- [x]` checkboxes and update the `Findings Log`).
- **Context window (`num_ctx`):**
  - **Minimum:** `32768` (32k) — sufficient for small/medium mods, or when splitting Part A and Part B into separate sessions.
  - **Recommended:** `65536` (64k) — allows running the full guide in a single session with headroom for larger `grep`, `phpcs`, or `phpstan` outputs.

## 3. Sharing / Usage Tip
1. Place both files in the same folder or share them together.
2. Only pass the **verification guide** to the local agent; keep this `requirements.md` as human-facing documentation before starting the run.