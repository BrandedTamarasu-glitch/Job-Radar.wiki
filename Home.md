# Job Radar Wiki

Job Radar is a standalone application that searches multiple job boards for you, scores each listing against your profile, and gives you a ranked HTML report of the best matches. Instead of manually checking Dice, LinkedIn, Indeed, and others every day, you run one command and get back only the jobs worth looking at.

**No Python installation required** — download the executable for your platform and run it.

It searches jobs posted in the last 24-48 hours by default, so you always see fresh listings.

## What It Does

1. **Searches 6 API sources + 4 manual URLs** — Dice, Hacker News Hiring, RemoteOK, We Work Remotely, Adzuna, Authentic Jobs (APIs) + Wellfound, Indeed, LinkedIn, Glassdoor (manual search URLs)
2. **PDF resume import** — upload your resume during setup to auto-extract name, skills, titles, and experience
3. **Interactive setup wizard** — walks you through creating your profile on first run with optional PDF upload (no manual file editing)
4. **Profile management** — view, edit interactively, or quick-update your profile from the command line without re-running the wizard
5. **Scores every listing 1.0 to 5.0** based on how well it matches your skills, preferred titles, seniority level, location preferences, and more
6. **Cross-source deduplication** — automatically detects and merges duplicate listings across different job boards
7. **Tracks what you've already seen** so repeat runs only highlight new jobs
8. **Generates dual-format reports** — Bootstrap-styled HTML (auto-opens in browser) and Markdown
9. **Manual search links** — includes Wellfound, Indeed, and LinkedIn search URLs for each query

## Getting Started

If you're new, follow these pages in order:

1. **[Installation](Installation)** — Download the standalone executable for your platform
2. **[Running Your First Search](Running-Your-First-Search)** — Launch the app, complete the wizard, view your results
3. **[Understanding Your Results](Understanding-Your-Results)** — How to read the report and what the scores mean

## Reference

- **[How Scoring Works](How-Scoring-Works)** — Detailed breakdown of how jobs get scored
- **[Command Reference](Command-Reference)** — Every flag and option explained
- **[Troubleshooting](Troubleshooting)** — Common problems and how to fix them
- **[Uninstalling](Uninstalling)** — Complete removal instructions for all platforms
- **[For Developers](For-Developers)** — Running from source, tests, contributing

## What's New in v1.5.0

- **Profile management** — `--view-profile`, `--edit-profile`, and CLI quick-update flags (`--update-skills`, `--set-min-score`, `--set-titles`) for managing your profile without re-running the wizard
- **Interactive profile editor** — Categorized field menu with before/after diff preview and "Apply this change? (y/N)" confirmation
- **Atomic writes with automatic backups** — Profile saves use temp file + fsync + rename to prevent corruption; 10 most recent backups kept; legacy profiles auto-migrate via schema versioning
- **Hero jobs section** — Top matches (4.0+) appear in an elevated section with visual hierarchy and "Top Match" badges
- **Color-coded score tiers** — Green (4.0+), Cyan (3.5-3.9), Indigo (2.8-3.4) with colorblind-safe indicators
- **Responsive design** — Desktop (11 columns) to tablet (7 columns) to mobile (stacked cards)
- **CSV export, status filtering, print stylesheet** — Download results as a spreadsheet, hide jobs by application status, print-friendly output with preserved tier colors
- **450+ tests** — comprehensive test coverage including profile management, accessibility, and report features
