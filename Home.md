# Job Radar Wiki

Job Radar is a standalone application that searches multiple job boards for you, scores each listing against your profile, and gives you a ranked HTML report of the best matches. Instead of manually checking Dice, LinkedIn, Indeed, and others every day, you run one command and get back only the jobs worth looking at.

**No Python installation required** — download the executable for your platform and run it.

It searches jobs posted in the last 24-48 hours by default, so you always see fresh listings.

## What It Does

1. **Searches 6 API sources + 3 manual URLs** — Dice, Hacker News Hiring, RemoteOK, We Work Remotely, Adzuna, Authentic Jobs (APIs) + Wellfound, Indeed, LinkedIn (manual search URLs)
2. **PDF resume import** — upload your resume during setup to auto-extract name, skills, titles, and experience
3. **Interactive setup wizard** — walks you through creating your profile on first run with optional PDF upload (no manual file editing)
4. **Scores every listing 1.0 to 5.0** based on how well it matches your skills, preferred titles, seniority level, location preferences, and more
5. **Cross-source deduplication** — automatically detects and merges duplicate listings across different job boards
6. **Tracks what you've already seen** so repeat runs only highlight new jobs
7. **Generates dual-format reports** — Bootstrap-styled HTML (auto-opens in browser) and Markdown
8. **Manual search links** — includes Wellfound, Indeed, and LinkedIn search URLs for each query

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

## What's New in v1.2.0

- **6 API sources** — Adzuna and Authentic Jobs integration with optional API keys
- **PDF resume import** — upload your resume during wizard setup to auto-extract profile fields
- **Cross-source deduplication** — automatically merges duplicate listings across job boards (85% similarity threshold)
- **Wellfound manual URLs** — startup-focused search links with remote/location support
- **Secure credential management** — API keys stored in `.env` file (gitignored)
- **SQLite rate limiting** — prevents API bans with cross-restart persistence
- **284 tests** — comprehensive test coverage for all features
