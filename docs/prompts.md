# Audit & Checklist Guides (`prompts/`)

Parameterized, agent-friendly checklists for SMF 2.1 mods. You can run them with a local coding agent or manually.

Before starting a run, check [`docs/requirements.md`](requirements.md) for CLI tools, optional dependencies (Docker, Composer, Git), and minimum LLM context window (`num_ctx`) tiers. Keep `requirements.md` as human-facing reference; only pass the chosen `guide.md` to the local agent.

## Available Guides

| Guide | Path | Purpose |
|-------|------|---------|
| **Compatibility Verification** | `prompts/compat-verification/guide.md` | Verifies declared PHP floor, deprecated functions, and MySQL >= 5.6 / MariaDB >= 10 / PostgreSQL >= 9.6 compatibility. |
| **Security Audit** | `prompts/security-audit/guide.md` | Audits SQL safety, CSRF tokens, permissions, XSS/superglobals, dangerous functions, and file hygiene. |
| **CI/CD Audit** | `prompts/ci-audit/guide.md` | Reviews GitHub Actions triggers, action versions, PHP matrices, Composer, optional Node/npm lockfiles, and caching. |
| **Release Checklist** | `prompts/release-checklist/guide.md` | Pre-release verification steps before tagging and packaging a mod. |
| **Package Info Audit** | `prompts/package-info-audit/guide.md` | Validates `package-info.xml` syntax, version parity, SMF 2.1 version ranges, file/directory references, and `install`/`uninstall` hook symmetry. |
| **Language Audit** | `prompts/language-audit/guide.md` | Audits language files for PHP syntax, UTF-8/BOM issues, packaging, missing or unused `$txt` keys, translation parity, and `sprintf` placeholder mismatches. |

## How to Run a Guide

1. Copy the desired `guide.md` into an untracked folder in your mod (e.g., `tmp/compat-verification-guide.md`).
2. Fill in the **Parameters** block at the top of the file (e.g., `MOD_DIR`, `PHP_FLOOR`, `CODE_DIRS`). Leave optional parameters blank (`""`) to skip them.
3. Pass only that `guide.md` to your local coding agent (or follow the steps manually). The agent will tick checkboxes (`- [ ]` -> `- [x]`) and populate the **Findings Log** at the bottom.