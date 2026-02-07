# Command Reference

Every option available when running Job Radar.

## Basic Usage

```bash
job-radar --profile profiles/your_name.json
```

You can also run it as a Python module:

```bash
python -m job_radar --profile profiles/your_name.json
```

## All Options

### --profile PATH (required)

Path to your profile JSON file. This is the only required option.

```bash
job-radar --profile profiles/jane.json
```

### --dry-run

Shows what search queries would be run without actually fetching anything. Use this to test your profile setup.

```bash
job-radar --profile profiles/jane.json --dry-run
```

### --open

Automatically opens the report in your default application after it's generated.

```bash
job-radar --profile profiles/jane.json --open
```

### --from and --to

Filter results by date range. Format: YYYY-MM-DD.

By default, Job Radar shows jobs from the last 48 hours. Use these to search a specific range:

```bash
job-radar --profile profiles/jane.json --from 2026-02-01 --to 2026-02-06
```

### --new-only

Only show jobs you haven't seen in previous runs. Hides everything marked as "previously seen."

```bash
job-radar --profile profiles/jane.json --new-only
```

This is useful for daily searches where you only want to see what's changed.

### --min-score N

Set a minimum score threshold. Only jobs scoring at or above this number appear in the report. Default is 2.8.

```bash
# Only show recommended matches (3.5+)
job-radar --profile profiles/jane.json --min-score 3.5

# Only show strong matches (4.0+)
job-radar --profile profiles/jane.json --min-score 4.0
```

### --no-cache

Forces fresh data from every job board, ignoring cached responses.

By default, Job Radar caches responses for 4 hours so that running it multiple times in quick succession doesn't hammer the job boards. Use this flag when you want guaranteed fresh data.

```bash
job-radar --profile profiles/jane.json --no-cache
```

### --verbose or -v

Turns on detailed debug logging. Shows HTTP requests, cache hits/misses, and scoring details. Useful if something seems off and you want to see what's happening under the hood.

```bash
job-radar --profile profiles/jane.json -v
```

### --output DIR

Change where the report is saved. Default is `results/`.

```bash
job-radar --profile profiles/jane.json --output my-reports/
```

## Common Combinations

```bash
# Daily morning search — only new, strong matches, auto-open
job-radar --profile profiles/jane.json --new-only --min-score 3.5 --open

# First-time search — fresh data, see everything
job-radar --profile profiles/jane.json --no-cache

# Quick check — what would be searched
job-radar --profile profiles/jane.json --dry-run

# Specific date range with debug info
job-radar --profile profiles/jane.json --from 2026-02-01 --to 2026-02-03 -v
```
