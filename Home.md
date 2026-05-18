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
10. **Generates dual-format reports** — Bootstrap-styled HTML (auto-opens in browser) and Markdown with shortlist state, compact/detail review, keyboard navigation, and mobile-friendly controls
11. **Application follow-through** — track statuses, notes, next actions, and export application pipeline data to CSV
12. **Performance diagnostics** — source timing, cache counters, source health history, source strategy recommendations, and slowest-source diagnostics help explain search speed and source reliability
13. **Privacy-safe feedback diagnostics** — Settings can copy a redacted diagnostics summary for issue reports without exposing profile, search, tracker, or local path contents
14. **Manual search links** — includes Wellfound, Indeed, and LinkedIn search URLs for each query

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

## What's New

- **v2.8.0 architecture cleanup** — HTML and Markdown report rendering now delegates focused behavior to report cards, result rows, tables, controls, safety, source warnings, profile/tracker summaries, and Markdown sections while preserving generated report behavior.
- **Source architecture cleanup** — source metadata, source progress, manual-link generation, API dispatch, and shared search orchestration are split into smaller modules that keep current CLI and GUI behavior stable.
- **GUI maintenance cleanup** — maintenance and dashboard helpers now delegate view-model work into focused modules while preserving existing user-facing flows.
- **Source health clarity** — source health labels are named consistently across settings, strategy diagnostics, and search recommendations.
- **1188 automated checks** — the latest v2.8.0 regression sweep passed 1180 tests with 8 skipped.
