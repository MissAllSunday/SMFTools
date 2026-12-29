# SMFTools

Generic development, packaging (`Makefile`), and PHP/DB compatibility verification tools for **SMF 2.1** modifications.

Designed to be reusable across mods without modifying the core templates: copy what you need into a repository, set a few parameters, and run.

## Repository Structure

```text
SMFTools/
├── builds/
│   ├── Makefile                 # Generic dev, lint, test, sync & packaging helper
│   └── Makefile.local.example   # Per-mod overrides template
├── prompts/
│   └── compat-verification/
│       ├── guide.md             # Generic PHP & DB compatibility checklist
│       └── requirements.md      # Tooling & local agent context requirements
├── LICENSE
└── README.md
```

## Quick Start

### 1. Generic `Makefile` (`builds/`)

Copy `builds/Makefile` into the root of your mod:

```bash
curl -fsSL [https://raw.githubusercontent.com/MissAllSunday/SMFTools/main/builds/Makefile.local.example](https://raw.githubusercontent.com/MissAllSunday/SMFTools/main/builds/Makefile) -o Makefile.local.example
```

Metadata (`PKG_ID`, `VERSION`, `ZIP_NAME`) is read directly from `package-info.xml`. Composer, PHPStan, and PHPUnit targets are optional and skip cleanly if not configured.

If a mod uses a non-default layout or a different PHP floor, create a `Makefile.local` file in the mod root (see `builds/Makefile.local.example`):

```makefile
PHP_FLOOR := 8.2
PKG_DIRS  := Sources/MyMod Themes/default
```

Common commands:

```bash
make help
make install
make lint
make test
make package
make sync SMF_DIR=/path/to/smf
```

### 2. Compatibility Verification Guide (`prompts/compat-verification/`)

A parameterized checklist to verify that an SMF 2.1 mod complies with its declared **PHP floor** and SMF 2.1's minimum database requirements (**MySQL >= 5.6**, **MariaDB >= 10**, **PostgreSQL >= 9.6**).

1. Check [`prompts/compat-verification/requirements.md`](prompts/compat-verification/requirements.md) for CLI tools and optional dependencies (Docker, Composer, Git).
2. Copy `guide.md` into an untracked folder in your mod (e.g., `tmp/compat-verification-guide.md`).
3. Fill in the **Parameters** block (`MOD_DIR`, `PHP_FLOOR`, `SMF_CORE`, `CODE_DIRS`, `SQL_SURFACE`). Leave optional parameters blank (`""`) to skip them.
4. Run the guide step by step with a local coding agent (recommended: `32k` minimum context window, `64k` recommended) or manually.

## Conventions

- Directories and documentation/script files use `kebab-case`.
- Standard root/tool filenames remain unchanged (`README.md`, `LICENSE`, `Makefile`).

## License

MIT