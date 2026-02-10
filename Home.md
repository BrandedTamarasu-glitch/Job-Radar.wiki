# Job Radar Wiki

Job Radar is a standalone application that searches multiple job boards for you, scores each listing against your profile, and gives you a ranked HTML report of the best matches. Instead of manually checking Dice, LinkedIn, Indeed, and others every day, you run one command and get back only the jobs worth looking at.

**No Python installation required** — download the executable for your platform and run it.

It searches jobs posted in the last 24-48 hours by default, so you always see fresh listings.

## What It Does

1. **Searches 4 job boards at once** — Dice, Hacker News Hiring, RemoteOK, and We Work Remotely
2. **Interactive setup wizard** — walks you through creating your profile on first run (no manual file editing)
3. **Scores every listing 1.0 to 5.0** based on how well it matches your skills, preferred titles, seniority level, location preferences, and more
4. **Tracks what you've already seen** so repeat runs only highlight new jobs
5. **Generates dual-format reports** — Bootstrap-styled HTML (auto-opens in browser) and Markdown
6. **Manual search links** — includes links to check Indeed, LinkedIn, and Glassdoor for each query

## Getting Started

If you're new, follow these pages in order:

1. **[Installation](Installation)** — Download the standalone executable for your platform
2. **[Running Your First Search](Running-Your-First-Search)** — Launch the app, complete the wizard, view your results
3. **[Understanding Your Results](Understanding-Your-Results)** — How to read the report and what the scores mean

## Reference

- **[How Scoring Works](How-Scoring-Works)** — Detailed breakdown of how jobs get scored
- **[Command Reference](Command-Reference)** — Every flag and option explained
- **[Troubleshooting](Troubleshooting)** — Common problems and how to fix them
- **[For Developers](For-Developers)** — Running from source, tests, contributing

## What's New in v1.1

- **Standalone executables** for Windows, macOS, and Linux (no Python installation required)
- **Interactive setup wizard** guides you through profile creation with examples and validation
- **HTML reports with Bootstrap 5** styling and dark mode support
- **Auto-open in browser** after search completes (configurable)
- **Friendly UX** with progress indicators, helpful error messages, and graceful Ctrl+C handling
- **Automated distribution** via GitHub Actions (tag-triggered builds for all platforms)
