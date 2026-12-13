# Changelog

All notable changes to LMSpeedTest are documented here.

## [0.4.5] - 2026-12-12

### Changed
- Released dev's `0.4.5-beta.0` version bump into `main` and finalized it as `0.4.5`
- Dependencies: `github.com/charmbracelet/lipgloss` 1.0.0 → 1.1.1 (pulls in `termenv` 0.16.0 and `x/cellbuf` 0.0.15, the latter bumped explicitly because the pinned pre-release was incompatible with `x/ansi` 0.11.6)
- GitHub Actions: `actions/setup-go` v6 → v7 (with `check-latest: true`), `actions/checkout` v6 → v7, `actions/upload-artifact` v4 → v7 (supersedes Dependabot PRs #1–#4)
- Minimum Go raised from 1.25.8 to 1.26.0 (Go 1.25 is out of support; required by the updated `golang.org/x/sys`)

### Security
- `golang.org/x/sys` 0.42.0 → 0.51.0, fixing GO-2026-5024 (`x/sys/windows`, Windows only; fixed in 0.44.0). `govulncheck` now reports no findings.

### Fixed
- CI/release/security workflows now use `go-version: 'stable'` (with `check-latest: true`) instead of `go-version-file: go.mod`, which installed exactly Go 1.26.0 and made `govulncheck` report 31 standard-library vulnerabilities. The `go 1.26.0` directive remains the minimum language version.

### Added
- CI workflow (`.github/workflows/ci.yml`) running build, vet, `go test -race` and `govulncheck` on pushes to `main` and on pull requests

---

## [0.4.4] - 2026-06-18

### Added
- Token count shown in each epoch result line (e.g., `42.3 tokens/sec · 312 tokens`) — gives confidence in the measurement
- Delta vs last run shown in per-model summary (`▲ +3.2 vs last` / `▼ -1.1 vs last`) — immediately see if a config change helped
- LM Studio now runs a warmup inference after loading the model, before the measured benchmark — results are now comparable to Ollama
- `prune` command — removes stored results for models no longer present on the active server

---

## [0.4.1] - 2026-06-17

### Added
- `--think` flag for `test` command — sends `"think": true` to Ollama and LM Studio to enable thinking/reasoning mode. Warmup runs always suppress thinking regardless of the flag.
- LM Studio benchmark requests now include `"think": false` by default (was missing previously)
- Context size badge (`32k`, `64k`, etc.) shown on chart bars in the web dashboard — both initial server render and live JS updates
- `compare` now does partial/fuzzy matching — `compare qwen` matches all models whose name contains "qwen"
- 1-second settling delay after warmup before the first measured epoch (allows model cache to stabilize)
- `dashboard` CLI command accepts an optional name filter argument (e.g., `dashboard qwen`)

### Fixed
- Duplicate `→ X.XX tokens/sec` lines no longer appear — stream progress line is correctly overwritten by the epoch result
- Table row font size in web dashboard now matches the rest of the UI (was inheriting browser default ~16px)
- Hover tooltips (TTFT, ITL, Prompt TPS, Tokens/sec) now use a JS fixed-position div appended to `<body>` — immune to `border-collapse: collapse` stacking context clipping that broke the CSS `::after` approach

### Changed
- Connect interactive menu options 2 (switch active) and 4 (set default) now use a TUI list picker instead of text input
- Model multi-select screen has a "Quit" option to cancel without benchmarking
- Web dashboard stat cards, Benchmark Results table container, and table header styling updated to match Generation Speed Comparison gradient-border style
- `compare` no longer requires an exact model name — partial match is now the default behavior

---

## [0.4.0] - 2026-06-10

### Added
- Multi-server support — manage and switch between multiple Ollama/LM Studio server profiles with named configurations
- Web dashboard (`serve` command) with sortable table, expandable rows, bar chart, dark/light theme, CSV/JSON export
- `doctor` command with specific exit codes for programmatic use
- `completions` command for bash, zsh, and fish shell completion scripts
- `--version` flag and `version` subcommand
- `update` command to check for new releases
- `--json` flag on `models`, `dashboard`, `info`, and `compare` for machine-readable output
- `export` command with csv, json, benchstat, and markdown formats

### Changed
- Benchmark results now track server name, host, and provider per result
- `test` command shows epoch progress inline with `\r` overwrite for clean terminal output

---

## [0.3.x] - Earlier

Initial releases with basic Ollama benchmarking, TUI model selection, multi-epoch support, and prompt templates.
