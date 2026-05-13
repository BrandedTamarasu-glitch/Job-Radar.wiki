# Job Radar Wiki

Job Radar is a standalone desktop GUI application and CLI tool that searches multiple job boards for you, scores each listing against your profile, and gives you a ranked HTML report of the best matches. Instead of manually checking Dice, LinkedIn, Indeed, and others every day, you launch the app and get back only the jobs worth looking at.

**No Python installation required** — download the executable for your platform, double-click `job-radar-gui` to open the desktop window, or use `job-radar` from the terminal for CLI access.

It searches jobs posted in the last 24-48 hours by default, so you always see fresh listings.

## What It Does

1. **Desktop GUI application** — double-click `job-radar-gui` to launch a window with profile setup, search controls, per-source progress, and an Open Report button (no terminal needed)
2. **Full CLI access** — run `job-radar` from the terminal with any flags for scripted or advanced workflows
3. **Searches 11 API sources + 4 manual URLs** — Dice, HN Hiring, RemoteOK, We Work Remotely, Adzuna, Authentic Jobs, JSearch, USAJobs, SerpAPI, Jobicy, hiring.cafe (APIs) + Wellfound, Indeed, LinkedIn, Glassdoor (manual search URLs)
4. **PDF resume import** — upload your resume during setup to auto-extract name, skills, titles, and experience (GUI file dialog or CLI wizard prompt)
5. **GUI profile form** — create or edit your profile with a visual form, field validation, and PDF upload button
6. **Profile management** — view, edit interactively, or quick-update your profile from the command line without re-running the wizard
7. **Scores every listing 1.0 to 5.0** based on how well it matches your skills, preferred titles, seniority level, location preferences, and more
8. **Cross-source deduplication** — automatically detects and merges duplicate listings across different job boards
9. **Tracks what you've already seen** so repeat runs only highlight new jobs
10. **Generates dual-format reports** — Bootstrap-styled HTML (auto-opens in browser) and Markdown
11. **Manual search links** — includes Wellfound, Indeed, and LinkedIn search URLs for each query

## Getting Started

If you're new, follow these pages in order:

1. **[Installation](Installation)** — Download the standalone executable for your platform
2. **[Setting Up Your Profile](Setting-Up-Your-Profile)** — Create your profile using the GUI form or CLI wizard
3. **[Running Your First Search](Running-Your-First-Search)** — Launch the app, run a search, view your results
4. **[Understanding Your Results](Understanding-Your-Results)** — How to read the report and what the scores mean

## Reference

- **[FAQ](FAQ)** — Common questions about sources, scoring, staffing firms, and profile limits
- **[How Scoring Works](How-Scoring-Works)** — Detailed breakdown of how jobs get scored
- **[Command Reference](Command-Reference)** — Every flag and option explained
- **[Troubleshooting](Troubleshooting)** — Common problems and how to fix them
- **[Uninstalling](Uninstalling)** — Complete removal instructions for all platforms
- **[For Developers](For-Developers)** — Running from source, tests, contributing
- **[Refinement Sprint Plan](Refinement-Sprint-Plan)** — Current cleanup and roadmap plan

## What's New in v2.2.0

- **In-app auto-update** — detect new releases, preview changelog, download with progress bar and SHA256 verification, launch installer, skip-version support
- **hiring.cafe integration** — new free job source (tech job aggregator, no API key required)
- **Cross-source dedup richness scoring** — when duplicates are found across sources, the richest version (most complete data) is kept
- **11 API sources** — Dice, HN Hiring, RemoteOK, We Work Remotely, Adzuna, Authentic Jobs, JSearch, USAJobs, SerpAPI, Jobicy, hiring.cafe
- **675 automated tests** — comprehensive coverage across 23 test files including auto-update, hiring.cafe, metadata, and cache behavior
