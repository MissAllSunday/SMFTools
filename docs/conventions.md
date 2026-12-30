# Conventions

- Directories and documentation/script files use `kebab-case`.
- Standard root/tool filenames remain unchanged (`README.md`, `LICENSE`, `Makefile`).
- **Sensible defaults:** Tools and guides assume SMF's standard directory layout (`Sources/`, `Themes/default/`) out of the box. If a mod uses a custom structure, override `PKG_DIRS` / `CODE_DIRS` / `THEME_DIRS` in `Makefile.local` or in the guide's **Parameters** block.
- **No custom wrapper assumptions:** Guides target standard SMF 2.1 functions (e.g., `$smcFunc['htmlspecialchars']`). If a mod uses custom helpers or wrappers, adjust the corresponding step locally.