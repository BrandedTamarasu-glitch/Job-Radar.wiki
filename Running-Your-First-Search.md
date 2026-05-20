# Running Your First Search

Once you've [installed Job Radar](Installation) and [set up your profile](Setting-Up-Your-Profile), you're ready to run your first search.

## GUI Search (Recommended)

If you're using the desktop GUI (`job-radar-gui`), running a search is straightforward:

### 1. Configure Search Settings

The search controls panel lets you adjust:

- **Date range** — how far back to search for job postings (default: last 48 hours)
- **Minimum score** — the minimum match score for jobs to appear in your report (default: 2.8)
- **New-only mode** — whether to show only new (unseen) jobs or include previously seen listings

### 2. Click Run Search

Click the **Run Search** button to start. The GUI shows real-time per-source progress as each job board is queried, with job counts updating as results come in. You can see which sources have completed and how many jobs were found from each.

### 3. View Your Results

When the search finishes, the GUI displays a results summary with the total number of jobs found. Click the **Open Report** button to open the HTML report in your default browser.

The report is the same whether you use the GUI or CLI — a Bootstrap-styled HTML page with scored, ranked results.

## CLI Search

If you prefer the terminal, the CLI provides the same search functionality with additional flags for scripted workflows.

### Start With a Dry Run

Before fetching real data, run a dry run to make sure your profile generates sensible search queries:

```bash
job-radar --dry-run
```

If you need to use a profile other than the default `~/.job-radar/profile.json`, pass it with `--profile`:

```bash
job-radar --profile profiles/your_name.json --dry-run
```

You'll see something like:

```
============================================================
  Job Search — Jane Smith
  Date range: 2026-02-04 to 2026-02-06
  Platform: macOS (arm64)
============================================================

Dry run — 11 queries would be executed:

   1. [DICE] Business Analyst (location: Chicago, IL)
   2. [DICE] Senior Business Analyst (location: Chicago, IL)
   3. [DICE] Product Analyst (location: Chicago, IL)
   4. [DICE] Requirements Analyst (location: Chicago, IL)
   5. [HN_HIRING] python
   6. [HN_HIRING] agile
   7. [REMOTEOK] Business Analyst
   8. [REMOTEOK] Senior Business Analyst
   9. [WEWORKREMOTELY] Business Analyst
  10. [WEWORKREMOTELY] Senior Business Analyst

Manual check URLs would also be generated for: Business Analyst, Senior Business Analyst, Product Analyst
```

This shows you exactly which job boards will be searched and what queries will be used. If something looks off, go back and adjust your profile.

### Run the Real Search

When you're happy with the queries, run it for real:

```bash
job-radar
```

The search takes about 15-30 seconds depending on your internet connection. You'll see progress as it goes through 5 steps:

### What's Happening

**Step 1: Fetching** — Job Radar searches all 11 automated sources at the same time (in parallel): Dice, HN Hiring, RemoteOK, We Work Remotely, Jobicy, hiring.cafe, Adzuna, Authentic Jobs, JSearch, USAJobs, and SerpAPI. (Adzuna, Authentic Jobs, JSearch, USAJobs, and SerpAPI require API keys — run `job-radar --setup-apis` to configure them.) You'll also get pre-built search URLs for 5 manual sources (Wellfound, Indeed, LinkedIn, Glassdoor, and We Work Remotely). You'll see a progress counter as each query finishes.

**Step 2: Date Filtering** — Results are filtered to only include jobs posted in the last 48 hours (by default). This is how you avoid scrolling through stale listings.

**Step 3: Scoring** — Every remaining job gets scored 1.0 to 5.0 based on how well it matches your profile. Jobs that hit a dealbreaker keyword are removed entirely.

**Step 4: Tracking** — Job Radar checks which jobs you've seen before (from previous runs) and marks new ones. This is what makes daily searches useful — you only look at what's new.

**Step 5: Report** — An HTML report is generated in the `results/` folder with everything ranked and auto-opens in your default browser. A Markdown version is also saved alongside it.

### Example Output

```
Step 1: Fetching job listings...
  Fetching... 11/11 queries complete

Step 2: Filtering by date range (2026-02-04 to 2026-02-06)...
  85 results after date filtering (from 190 total)

Step 3: Scoring results against profile...
  3 results filtered by dealbreakers

Step 4: Tracking new vs. seen results...
  82 new, 0 previously seen

Step 5: Generating report...

============================================================
  SEARCH COMPLETE — Jane Smith
============================================================
  Total results:      82
  New this run:       82
  Recommended (3.5+): 8
  Strong (4.0+):      2
  Dealbreakers:       3
  Report saved to:    results/jane_smith_2026-02-06.html

  Top results:
    [4.1/5.0] Senior Business Analyst — Acme Corp (Remote) [NEW]
    [4.0/5.0] Business Analyst — StartupCo (Chicago, IL) [NEW]
    [3.8/5.0] Product Analyst — TechFirm (Remote) [NEW]

  Manual check URLs generated: 12
  Opening report in browser...
```

## Opening the Report

The HTML report auto-opens in your default browser after every search. To suppress this (e.g., for headless or scripted environments), use:

```bash
job-radar --no-open
```

A Markdown version of the report is also saved in the same directory for offline reference or piping to other tools.

The HTML report includes interactive features to help you work through your results:

- **Hero jobs section** — Top matches (4.0+) appear in an elevated section at the top with "Top Match" badges
- **Copy buttons** — Copy a single job URL or batch-copy all recommended URLs
- **Status tracking** — Mark jobs as Applied, Interviewing, Rejected, or Offer (persists across sessions)
- **Status filtering** — Hide jobs by application status
- **CSV export** — Download visible results as a spreadsheet
- **Keyboard shortcuts** — `C` to copy focused URL, `A` to copy all recommended

## Running It Again Tomorrow

Job Radar remembers what you've already seen. New listings show up as `[NEW]` and previously seen ones are marked accordingly.

**GUI:** Launch `job-radar-gui` and click Run Search. The new-only checkbox in the search controls filters to unseen jobs only.

**CLI:** The next time you run `job-radar`, it shows a profile preview with your current settings before the search begins (use `--no-wizard` to suppress this). To only see new jobs:

```bash
job-radar --new-only
```

## What's Next

Head to **[Understanding Your Results](Understanding-Your-Results)** to learn how to read the report and what the scores mean.
