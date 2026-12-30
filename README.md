# SMFTools

Reusable build tooling and audit checklists for SMF 2.1 mod development.

## Repository Structure

```text
├── README.md
├── builds/
│   ├── Makefile
│   └── Makefile.local.example
├── docs/
│   ├── conventions.md
│   ├── makefile.md
│   ├── prompts.md
│   ├── requirements.md
│   └── templates.md
├── prompts/
│   ├── ci-audit/
│   │   └── guide.md
│   ├── compat-verification/
│   │   └── guide.md
│   ├── release-checklist/
│   │   └── guide.md
│   └── security-audit/
│       └── guide.md
└── templates/
    ├── .gitignore
    ├── .github/
    │   └── workflows/
    │       └── ci.yml
    ├── composer.json
    ├── package-info.xml
    ├── phpstan.neon.dist
    ├── phpunit.xml.dist
    ├── stubs/
    │   └── smf.php
    └── tests/
        └── bootstrap.php
```

## Quick Start

### Generic `Makefile` (`builds/`)

Copy `builds/Makefile` into the root of your mod:

```bash
curl -fsSL https://raw.githubusercontent.com/MissAllSunday/SMFTools/main/builds/Makefile -o Makefile
```

Run `make help` to list available targets. For per-mod overrides (like `PHP_FLOOR`, `PKG_DIRS`, or `SMF_DIR`), create a `Makefile.local` file in your mod root using `builds/Makefile.local.example` as a reference.

### Audit & Checklist Guides (`prompts/`)

1. Review [`docs/requirements.md`](docs/requirements.md) for required CLI tools and LLM context window (`num_ctx`) tiers.
2. Copy the desired `prompts/<guide-name>/guide.md` into an untracked folder in your mod (e.g., `tmp/`).
3. Fill in the **Parameters** block and run it with a local coding agent or manually.

## Documentation

- [`docs/makefile.md`](docs/makefile.md): Full command reference, configurable variables, and `Makefile.local` overrides.
- [`docs/prompts.md`](docs/prompts.md): Available guides and how to run them.
- [`docs/requirements.md`](docs/requirements.md): Human-facing CLI and local LLM context requirements.
- [`docs/templates.md`](docs/templates.md): Starter boilerplate files (`package-info.xml`, `composer.json`, CI workflow, and optional PHPStan/PHPUnit configs).
- [`docs/conventions.md`](docs/conventions.md): Naming rules and sensible defaults.

## License

MIT License. See [LICENSE](LICENSE) for details.