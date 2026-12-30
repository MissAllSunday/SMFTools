# Requirements: SMFTools Prompt Guides

Keep this file separate from the guides in `prompts/` so the local agent does not waste context loading setup instructions during execution.

## 1. System & CLI Tools
- **Unix-like shell** (`bash` / `sh`) with standard utilities: `grep` (supporting `-E`), `find`, and `head`.
  - *Linux / macOS:* Included by default.
  - *Windows:* Use Git Bash or WSL.
- **Docker** *(optional, recommended)*: Needed only for guides that run checks against specific PHP versions or real database containers (MySQL 5.6, MariaDB 10, PostgreSQL 9.6). If unavailable, guides fall back to static checks.
- **PHP CLI & Composer** *(optional)*: Needed for syntax linting (`php -l`), `composer.lock` inspection, `PHPCompatibility`, `phpcs`, `phpstan`, or `phpunit`. Skipped automatically if the mod does not use Composer.
- **Git** *(optional)*: Useful for inspecting diffs, reverting temporary changes, and keeping copied guides untracked.
- **Local SMF 2.1 copy** *(read-only, optional)*: Referenced only when a guide needs to verify core hooks, functions, or database driver behavior directly.
- **Node.js & npm** *(optional)*: Only needed if the mod includes a frontend build step (`package.json`).
- **`xmllint`** *(optional)*: Used by `make validate-xml` and the `package-info-audit` guide to validate XML syntax.
- Ubuntu / Debian / Linux Mint: `sudo apt install libxml2-utils`
- macOS: pre-installed (or `brew install libxml2` for a newer version)

## 2. Local LLM / Agent Requirements
- **Tooling:** Must support **terminal command execution** and **file editing** (to tick `- [ ]` -> `- [x]` checkboxes and update the `Findings Log`).
- **Context window (`num_ctx`):** Benchmarks below assume running a **full guide in a single session** with `0%` cache hit. Splitting a guide by sections into separate sessions lowers these thresholds.
  - **Small mods (no DB / few files):** Minimum `32768` (`32k`). Handles `compat-verification` (`~12.9k` peak) and `security-audit` (`~26.9k` peak on `OharaYouTubeEmbed`).
  - **Medium mods (CRUD / DB footprint):** Minimum `65536` (`64k`). Handles `compat-verification` (`~17.3k` peak) and `security-audit` (`~50.2k` peak on `FAQ`) in a single session with headroom for `grep`, `phpcs`, or `phpstan` outputs.
  - **Large mods (full backend/frontend, 100+ PHP files):** Minimum `98304` (`96k`) to `131072` (`128k`). Required to run `security-audit` in a single session without truncation (`~71k` peak / `2.3m` total tokens on `Breeze`).

## 3. Usage Tip
Keep this `requirements.md` as human-facing reference before starting a run. Only pass the chosen `prompts/<guide-name>/guide.md` to the local agent.