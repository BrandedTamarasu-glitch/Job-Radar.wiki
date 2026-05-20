# For Developers

This page covers running Job Radar from source, the test suite, building standalone executables, project structure, and customization points.

## Running from Source

Clone the repository and install in development mode:

```bash
git clone https://github.com/BrandedTamarasu-glitch/Job-Radar.git
cd Job-Radar
pip install -e .[dev]

# Launch the desktop GUI (no arguments = GUI mode)
python -m job_radar

# Run the CLI (any flag triggers CLI mode)
python -m job_radar --help
```

**Requirements:** Python 3.10+ (macOS, Linux, or Windows)

The `-e` flag installs the package in editable mode, so changes to source files take effect immediately without reinstalling.

## Dependencies

Key runtime dependencies (defined in `pyproject.toml`):

| Package | Purpose |
|---|---|
| `requests` | HTTP requests to job board APIs and scrapers |
| `beautifulsoup4` | HTML parsing for Dice, HN Hiring, and WWR scrapers |
| `questionary` | Interactive terminal prompts for the setup wizard and profile editor |
| `tabulate` | Formatted table output for profile display and terminal reports |
| `pdfplumber` | PDF resume parsing for skill and title extraction |
| `rapidfuzz` | Fuzzy string matching for cross-source deduplication |
| `customtkinter` | Desktop GUI framework (CustomTkinter with system theme support) |
| `pyrate-limiter` | Rate limiting for API sources (Adzuna, Authentic Jobs) |
| `python-dotenv` | Environment variable loading for API credentials |

Dev dependencies:

| Package | Purpose |
|---|---|
| `pytest` | Test runner |
| `pytest-mock` | Mock/patch utilities for unit tests |

## Running Tests

The project includes 1213 automated checks, with 1205 passing tests plus 8 skipped platform/environment-specific checks in the v2.9.0 full regression sweep. The v2.9.0 GitHub Actions Release workflow also passed tests, platform builds, installer builds, and release publishing.

| Test File | Count | What It Covers |
|---|---|---|
| Scoring functions | 37 | All `_score_*` functions with parametrized edge cases |
| Scoring config | 25 | Scoring weights, staffing preference, normalization, live preview |
| Tracker functions | 11 | Deduplication and stats aggregation with tmp_path isolation |
| Config module | 23 | Config file parsing, CLI override, defaults, validation |
| Wizard | 38 | Setup flow, PDF integration, navigation, error handling |
| API integration | 61 | All 11 automated sources, mappers, rate limiting, deduplication |
| API config | 18 | API key storage, validation, GUI integration, quota tracking |
| Rate limits | 16 | Rate limiter cleanup, shared backends, config loading, quota queries |
| PDF parser | 34 | Extraction, validation, Unicode support, error handling |
| Report generation and renderers | 137 | HTML/Markdown output, extracted renderer modules, clipboard UI, status tracking, accessibility, safe URL handling, empty states, large-report caps |
| UX polish | 68 | Banner, help text, progress messages, error handling |
| Profile manager | 22 | Atomic writes, backups, rotation, schema migration, validation |
| Profile display | 16 | Formatted output, field filtering, NO_COLOR compliance |
| Profile editor | 23 | Field menu, diff preview, editing, validator reuse |
| CLI update flags | 40 | Validators, handlers, mutual exclusion, integration |
| Uninstaller | 14 | Backup creation, path enumeration, cleanup scripts, platform detection |
| Deduplication | 28 | Exact-match URL dedup, richness scoring, multi-source mapping |
| Entry integration | 46 | GUI/CLI entry points, wizard flow, error handling |
| Auto-update | 42 | Detection, download, SHA256 verification, installer launch, skip version |
| Browser | 12 | Report opening, platform detection, error handling |
| Paths | 16 | Config directory resolution, platform compatibility |
| Cache | 2 | App-data cache path and cache cleanup behavior |
| Metadata | 6 | Runtime/package metadata, release build metadata, workflow action runtimes, and public source-count documentation |

### Commands

```bash
# Install dev dependencies
pip install -e .[dev]

# Run all tests
pytest tests/

# Latest Sprint 4 sweep
# 1205 passed, 8 skipped

# Run with verbose output
pytest tests/ -v

# Run a specific test file
pytest tests/test_scoring.py
```

### Validation Checklist

Before opening a PR or cutting a release:

```bash
# Confirm runtime metadata
python -m job_radar --version

# Run all tests
pytest tests/

# Smoke-test CLI help
python -m job_radar --help
```

For release builds, also run the platform build script, verify the generated checksum manifest, and smoke-test the generated `job-radar --version` executable from `dist/`.

## Building Executables

For standalone distribution (no Python required on the target machine):

```bash
# Windows
scripts\build.bat

# macOS and Linux
./scripts/build.sh
```

Build artifacts are created in the `dist/` directory. See the [Installation](Installation) page for details on how end users install the resulting executables.

Current local Linux artifact verification produced `job-radar-v2.8.1-linux.tar.gz` and `job-radar-v2.8.1-linux.sha256`; release artifact naming is checked by `job_radar.release_verification`.

## Project Structure

```
Job-Radar/
├── job_radar/              # Python package
│   ├── __init__.py         # Package version
│   ├── __main__.py         # python -m job_radar entry point
│   ├── search.py           # CLI entry point (job-radar command)
│   ├── gui/                # Desktop GUI application (CustomTkinter)
│   │   ├── __init__.py     # GUI package init
│   │   ├── main_window.py  # MainWindow class and launch_gui() entry point
│   │   ├── profile_form.py # ProfileForm widget (create/edit profile, PDF upload)
│   │   ├── search_controls.py # SearchControls widget (date range, min score, new-only)
│   │   ├── tag_chip_widget.py # TagChipWidget for skills and title input
│   │   └── worker_thread.py   # MockSearchWorker and SearchWorker for background search
│   ├── sources.py          # Dice + HN Hiring + RemoteOK + WWR fetchers
│   ├── scoring.py          # Weighted scoring engine with word-boundary matching
│   ├── report.py           # HTML + Markdown report orchestration
│   ├── report_cards.py     # Hero/recommended report cards and sections
│   ├── report_markdown.py  # Markdown report sections and rows
│   ├── report_results.py   # HTML result table sections and caps
│   ├── report_result_rows.py # HTML all-results row rendering
│   ├── tracker.py          # Cross-run dedup, stats, application tracking
│   ├── cache.py            # HTTP caching and retry-with-backoff layer
│   ├── config.py           # Config file loading (~/.job-radar/config.json)
│   ├── wizard.py           # Interactive first-run setup wizard (CLI)
│   ├── profile_manager.py  # Centralized profile I/O (atomic writes, backups, validation)
│   ├── profile_display.py  # Formatted profile preview (tabulate tables)
│   ├── profile_editor.py   # Interactive profile field editor (CLI)
│   ├── paths.py            # Path resolution for data, backup, and config dirs
│   ├── pdf_parser.py       # PDF resume parser (pdfplumber)
│   ├── deduplication.py    # Cross-source fuzzy deduplication and richness scoring
│   ├── rate_limits.py      # SQLite-backed API rate limiting
│   ├── deps.py             # OS detection utility
│   └── staffing_firms.py   # Known staffing firm list for response scoring
├── tests/                  # 1188 automated checks
├── scripts/                # Build scripts for standalone executables
├── pyproject.toml          # Package metadata and dependencies
├── README.md               # Quick-start guide and command reference
├── CHANGELOG.md            # Version history and release notes
└── WORKFLOW.md             # Full documentation and workflow details
```

## Customization

### Adding Skill Variants

If your skills have abbreviations or alternate names (for example, "P2P" for "Procure-to-Pay"), add them to the `_SKILL_VARIANTS` dict in `job_radar/scoring.py` to improve matching. Short skills (2 characters or fewer) and known ambiguous terms automatically use word-boundary matching to prevent false positives.

### Adding Staffing Firms

Add known staffing and consulting firm names to the list in `job_radar/staffing_firms.py`. Staffing firms receive a response likelihood boost during scoring because they are incentivized to place candidates quickly.

### Adding HN Hiring Technology Slugs

HN Hiring uses specific lowercase slugs for technology filters. If your skills are not being searched on HN Hiring, add mappings to the `_HN_SKILL_SLUGS` dict in `job_radar/sources.py`. Each key should be the skill name as it appears in your profile, and the value should be the slug used by hnhiring.com.
