# Running Your First Search

Once you've [installed Job Radar](Installation) and [set up your profile](Setting-Up-Your-Profile), you're ready to run your first search.

## Start With a Dry Run

Before fetching real data, run a dry run to make sure your profile generates sensible search queries:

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

## Run the Real Search

When you're happy with the queries, run it for real:

```bash
job-radar --profile profiles/your_name.json
```

The search takes about 15-30 seconds depending on your internet connection. You'll see progress as it goes through 5 steps:

### What's Happening

**Step 1: Fetching** — Job Radar searches all 4 job boards at the same time (in parallel). You'll see a progress counter as each query finishes.

**Step 2: Date Filtering** — Results are filtered to only include jobs posted in the last 48 hours (by default). This is how you avoid scrolling through stale listings.

**Step 3: Scoring** — Every remaining job gets scored 1.0 to 5.0 based on how well it matches your profile. Jobs that hit a dealbreaker keyword are removed entirely.

**Step 4: Tracking** — Job Radar checks which jobs you've seen before (from previous runs) and marks new ones. This is what makes daily searches useful — you only look at what's new.

**Step 5: Report** — A Markdown report is generated in the `results/` folder with everything ranked.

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
  Report saved to:    results/jane_smith_2026-02-06.md

  Top results:
    [4.1/5.0] Senior Business Analyst — Acme Corp (Remote) [NEW]
    [4.0/5.0] Business Analyst — StartupCo (Chicago, IL) [NEW]
    [3.8/5.0] Product Analyst — TechFirm (Remote) [NEW]

  Manual check URLs generated: 12
  Open the report for full details: results/jane_smith_2026-02-06.md
```

## Opening the Report

The report is saved as a Markdown file. You can open it in any text editor, or if you want it to open automatically:

```bash
job-radar --profile profiles/your_name.json --open
```

The `--open` flag opens the report in your default application right after it's generated.

## Running It Again Tomorrow

The next time you run the same command, Job Radar remembers what you've already seen. New listings show up as `[NEW]` and previously seen ones are marked accordingly.

To only see new jobs and skip everything you've already reviewed:

```bash
job-radar --profile profiles/your_name.json --new-only
```

## What's Next

Head to **[Understanding Your Results](Understanding-Your-Results)** to learn how to read the report and what the scores mean.
