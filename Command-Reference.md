# Command Reference

Every option available when running Job Radar.

## Basic Usage

After completing the setup wizard on first run, just launch the app:

```bash
job-radar
```

The app uses your saved profile from `~/.job-radar/profile.json` automatically.

You can also run it as a Python module:

```bash
python -m job_radar
```

## All Options

### --profile PATH

Path to a specific profile JSON file. Optional — defaults to `~/.job-radar/profile.json` created by the wizard.

```bash
job-radar --profile profiles/jane.json
```

Use this to maintain multiple profiles or test different configurations.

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
job-radar --output my-reports/
```

### --setup-apis

Interactive wizard to configure API credentials for Adzuna and Authentic Jobs. Guides you through obtaining API keys and saves them to `~/.job-radar/.env`.

```bash
job-radar --setup-apis
```

**Optional:** Job Radar works without API credentials using the 4 scraper-based sources (Dice, HN Hiring, RemoteOK, WWR). API credentials add Adzuna and Authentic Jobs results.

### --test-apis

Test your configured API credentials to verify they're working correctly.

```bash
job-radar --test-apis
```

Returns success/failure for each configured API source.

### --config PATH

Path to a specific config file. Optional — defaults to `~/.job-radar/config.json`.

```bash
job-radar --config my-config.json
```

## Profile Management

These commands let you view and update your profile without running a search. All of them exit after completing their action.

### --view-profile

Display your current profile settings in a formatted table and exit.

```bash
job-radar --view-profile
```

### --edit-profile

Launch the interactive profile editor. Presents a categorized field menu, shows a before/after diff preview for each change, and requires confirmation before saving.

```bash
job-radar --edit-profile
```

### --update-skills "a,b,c"

Replace your skills list and exit. Comma-separated.

```bash
job-radar --update-skills "python,react,typescript"
```

### --set-min-score N

Set the minimum score threshold (0.0-5.0) and exit.

```bash
job-radar --set-min-score 3.5
```

### --set-titles "a,b"

Replace your target titles list and exit. Comma-separated.

```bash
job-radar --set-titles "Backend Developer,SRE"
```

### --validate-profile PATH

Validate a profile JSON file without running a search. Checks for required fields, correct types, and valid values.

```bash
job-radar --validate-profile profiles/jane.json
```

**Mutual exclusion:** Update flags (`--update-skills`, `--set-min-score`, `--set-titles`) cannot be combined with each other or with `--view-profile`/`--edit-profile`.

### --no-wizard

Skip the setup wizard even if no profile exists, and suppress the startup profile preview on subsequent launches. Used for automated testing, CI environments, and scripted workflows.

```bash
job-radar --no-wizard
```

### --no-color

Disable all terminal color output. Useful for screen readers, piping output to files, or terminals that don't support ANSI codes.

```bash
job-radar --no-color
```

You can also set the `NO_COLOR` environment variable (per the [no-color.org](https://no-color.org/) standard):

```bash
NO_COLOR=1 job-radar
```

### --version

Show the installed version number and exit.

```bash
job-radar --version
```

### --no-open

Don't automatically open the HTML report in your browser after generation. Useful for headless environments or automated scripts.

```bash
job-radar --no-open
```

## Common Combinations

```bash
# Daily morning search — only new, strong matches (uses saved profile)
job-radar --new-only --min-score 3.5

# First-time search — fresh data, see everything
job-radar --no-cache

# Quick check — what would be searched
job-radar --dry-run

# Specific date range with debug info
job-radar --from 2026-02-01 --to 2026-02-03 -v

# Set up API credentials for Adzuna and Authentic Jobs
job-radar --setup-apis

# Test API credentials
job-radar --test-apis

# Use a different profile temporarily
job-radar --profile profiles/senior-roles.json

# Disable terminal colors for screen readers
job-radar --no-color

# Or use the NO_COLOR environment variable
NO_COLOR=1 job-radar --new-only

# View your current profile before searching
job-radar --view-profile

# Interactively edit your profile with diff preview
job-radar --edit-profile

# Quick-update skills from the command line
job-radar --update-skills "python,react,typescript"

# Raise your minimum score threshold
job-radar --set-min-score 3.5

# Switch target titles
job-radar --set-titles "Backend Developer,SRE"

# Validate a profile file without running a search
job-radar --validate-profile profiles/jane.json
```

## Keyboard Shortcuts (HTML Report)

When viewing the HTML report in your browser:

| Key | Action |
|-----|--------|
| `Tab` | Navigate between interactive elements (first Tab reveals skip link) |
| `Enter` | Activate focused button or link |
| `C` | Copy URL of the currently focused job |
| `A` | Copy all recommended job URLs (score ≥3.5) |

Shortcuts only work when focus is not inside a text input. Standard browser shortcuts (Ctrl+C, etc.) are not intercepted.

## Interactive Report Features

The HTML report includes additional interactive features beyond keyboard shortcuts:

- **Status tracking** — Mark jobs as Applied, Interviewing, Rejected, or Offer with color-coded badges. Statuses persist across browser sessions via localStorage and tracker.json.
- **Status filtering** — Hide/show jobs by application status (Applied, Interviewing, Rejected, Offer) with persistent filter state.
- **CSV export** — Download all visible job results as an Excel-compatible spreadsheet (UTF-8 BOM, RFC 4180 escaping, formula injection protection).
- **Print stylesheet** — Press Cmd+P/Ctrl+P for clean offline output with preserved tier colors and hidden interactive chrome.
