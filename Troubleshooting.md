# Troubleshooting

Common issues and how to fix them.

## Installation Problems

### Windows SmartScreen warning

Windows blocks unsigned executables by default. This is normal for open-source tools distributed as standalone applications.

**Fix:** Click "More info" then click "Run anyway". The source code is publicly available in the repository for inspection.

### macOS Gatekeeper blocks the app

macOS quarantines unsigned applications downloaded from the internet.

**Fix:** Remove the quarantine attribute:
```bash
xattr -d com.apple.quarantine /Applications/JobRadar.app
```

### Linux "Permission denied"

The executable doesn't have the execute permission after extraction.

**Fix:**
```bash
chmod +x job-radar/job-radar
```

### Antivirus false positives

Antivirus software may flag the executable as suspicious. This is a common false positive with PyInstaller-packaged applications — the tool bundles a Python interpreter and dependencies into a single binary, which triggers heuristic detections.

**Fix:** Add an exception for the `job-radar` executable in your antivirus software. The source code is publicly available for inspection.

### For Developers (Running from Source)

If you're running from source rather than the standalone executable, these issues may apply.

#### "command not found: python3"

Python isn't installed or isn't in your system PATH.

**Fix:** Install Python from [python.org/downloads](https://www.python.org/downloads/). On Windows, make sure to check "Add Python to PATH" during installation. After installing, close your terminal and open a new one.

#### "command not found: job-radar"

Job Radar isn't installed, or your virtual environment isn't activated.

**Fix:**
1. Make sure you're in the Job-Radar folder
2. Activate your virtual environment:
   - Mac/Linux: `source .venv/bin/activate`
   - Windows: `.venv\Scripts\activate`
3. If you haven't installed yet: `pip install -e .`

#### "externally-managed-environment" error during pip install

Your system Python is protected (common on newer Mac and Linux). This is why we use a virtual environment.

**Fix:** Make sure you created and activated a virtual environment before running `pip install -e .`. See the [Installation guide](Installation#step-4-create-a-virtual-environment).

## Profile Problems

### "Error: Profile not found" or missing profile

Job Radar stores your profile at `~/.job-radar/profile.json`. This file is created automatically by the setup wizard on first launch.

**Fix:**
1. Run `job-radar` to launch the setup wizard, which creates the profile for you
2. If the file exists but isn't being found, run `job-radar --view-profile` to check whether Job Radar can locate it
3. If you used `--profile PATH` to point to a custom file, verify that file exists at the specified path

### "Error: Profile missing required field: target_titles"

Your profile JSON is missing one of the three required fields.

**Fix:** Run `job-radar --view-profile` to see what's currently set. Use `job-radar --edit-profile` to add the missing field interactively. The three required fields are `name`, `target_titles`, and `core_skills`.

### JSON syntax error

The profile file has a formatting mistake.

**Fix:** Rather than editing the JSON file directly, use the interactive editor:
```bash
job-radar --edit-profile
```

If you need to check the raw file, it's located at `~/.job-radar/profile.json`. Common JSON mistakes include missing commas between fields, extra commas after the last item in a list, unclosed brackets, and using single quotes instead of double quotes. You can paste the file into [jsonlint.com](https://jsonlint.com/) to find syntax errors.

## API Credential Problems

### Setting up API keys

Adzuna and Authentic Jobs require API credentials. If you haven't configured them, those sources are simply skipped.

**Fix:** Run the API setup wizard:
```bash
job-radar --setup-apis
```

The wizard guides you through obtaining and configuring credentials. API keys are stored in `~/.job-radar/.env`.

### Adzuna or Authentic Jobs failures

If an API source returns errors after initial setup:

- **401/403 errors** — Your API key may be invalid or expired. Re-run `job-radar --setup-apis` to update your credentials.
- **Rate limiting (429 errors)** — Job Radar uses a SQLite-backed rate limiter to stay within API quotas. If you hit rate limits, wait a few minutes and try again. The limiter persists across restarts so it won't immediately re-hit the limit.
- **Timeouts** — The API provider may be experiencing downtime. Job Radar retries each request up to 3 times with increasing wait times. The other sources still work while an API source is down.

## PDF Resume Parser Problems

### Image-only PDFs

If your resume PDF contains only scanned images (no selectable text), the parser cannot extract content from it.

**Fix:** Use a PDF with selectable text, or choose the "Fill manually" option in the setup wizard instead of uploading a PDF.

### Encrypted PDFs

Password-protected or encrypted PDFs cannot be parsed.

**Fix:** Remove the password protection from your PDF before uploading, or choose the "Fill manually" option in the wizard.

### File too large

Very large PDFs may take a long time to process or fail.

**Fix:** Use a concise resume PDF (1-3 pages). If your file is unusually large due to embedded images or graphics, try re-exporting it with reduced image quality.

## Profile Management

### Checking your current settings

If results seem off, start by reviewing your profile:

```bash
job-radar --view-profile
```

This displays all your current settings (name, skills, titles, experience, location, preferences, filters) in a formatted table without running a search.

### Editing your profile

Use the interactive editor to make changes:

```bash
job-radar --edit-profile
```

The editor shows a categorized field menu, pre-fills current values, and displays a before/after diff before saving. You can also use the quick CLI flags:

```bash
job-radar --update-skills "python,react,typescript"
job-radar --set-min-score 3.5
job-radar --set-titles "Backend Developer,SRE"
```

### Recovering from a bad edit

All profile updates create automatic timestamped backups in `~/.job-radar/`. If you need to restore a previous version, look for backup files like `profile.json.2026-02-12T...bak` in that directory. Copy the backup over `profile.json` to restore it.

## Search Problems

### Source recommendations are warning about a source

Settings and the Search tab can show source strategy guidance when recent runs suggest a source is failing, low-yield, or especially useful.

**Fix:** Treat these as advisory. Temporarily uncheck unreliable or low-yield sources in Search > Sources, rerun the search, and re-enable them later if you need their coverage. Job Radar does not disable sources automatically.

### "Fetch failed" warnings

A job board didn't respond or timed out.

**What's happening:** Job Radar tries each request up to 3 times with increasing wait times between attempts. If all 3 fail, it logs a warning and moves on. The other sources still work.

**Fix:** Usually temporary — try again in a few minutes. If it keeps happening:
- Check your internet connection
- The job board might be down
- Try `--no-cache` to force fresh requests

### "Cloudflare protection detected" for We Work Remotely

We Work Remotely uses bot protection that blocks automated access.

**What's happening:** This is expected. WWR blocks most automated tools. Job Radar detects this and skips gracefully.

**Fix:** No fix needed — use the manual WWR URLs at the bottom of your report instead. They open directly in your browser where Cloudflare won't block you.

### Getting 0 results

**Possible causes:**
1. **Date range too narrow** — The default is 48 hours. If there are no recent postings matching your criteria, you'll get 0 results. Try a wider range: `--from 2026-01-01 --to 2026-02-06`
2. **Dealbreakers too aggressive** — If you have many dealbreakers, they might be excluding everything. Remove some temporarily to check.
3. **Very niche target titles** — If your target titles are very specific, fewer listings will match. Try broader titles.

### Same results every run

**What's happening:** Job Radar caches HTTP responses for 4 hours. If you run it twice within that window, you'll get the same raw data.

**Fix:** Use `--no-cache` to force fresh fetches, or just wait 4 hours between runs.

## Report Problems

### Report file is empty or missing

The `results/` directory might not have been created.

**Fix:** Job Radar creates the `results/` folder automatically, but if permissions are wrong it might fail silently. Check that you can create files in the Job-Radar folder. Try running with `--verbose` to see detailed output.

### Scores seem wrong

If a job you expected to score high came in low (or vice versa):

- Run with `--verbose` to see scoring breakdowns
- Check that your `core_skills` match what's in the job description. Employers sometimes use different terminology.
- Check that your `level` and `years_experience` are set correctly
- Short or vague job descriptions score lower because there's less data to match against

See [How Scoring Works](How-Scoring-Works) for the full breakdown.

## Feedback Diagnostics

### Sharing a privacy-safe issue report

Settings includes **Feedback Diagnostics**, a redacted summary designed for issue reports. It includes app version, operating system, aggregate workflow counts, cache file count, and maintenance signals.

**Fix:** Click **Copy Feedback Diagnostics** in Settings and paste it into your issue report. Do not include API keys, resume/profile contents, saved search names, application notes, tracker records, or local filesystem paths. Screenshots should be redacted before sharing.

## Auto-Update Problems

### Update check fails or times out

The auto-update check connects to GitHub Releases on startup. If it fails:

**Fix:**
1. Check your internet connection
2. GitHub may be experiencing downtime — try again later
3. The app continues to work normally even if the update check fails

### Downloaded update won't install

If the installer download completes but won't launch:

**Fix:**
1. Check that the download completed successfully (SHA256 verification should pass)
2. On Windows: the `.exe` installer may be blocked by SmartScreen — click "More info" then "Run anyway"
3. On macOS: the `.dmg` may need quarantine removal — `xattr -d com.apple.quarantine <path-to-dmg>`
4. Try downloading the update manually from the [Releases page](https://github.com/BrandedTamarasu-glitch/Job-Radar/releases/latest)

### I skipped a version and want it back

If you used "Skip this version" and want to reconsider, the next release will still trigger an update notification. Skipping only applies to the specific version you dismissed.

## General Tips

- **Use `--view-profile` to check your settings** — Before debugging anything else, verify your profile looks correct
- **Use `--edit-profile` to make changes** — The interactive editor is safer than manual JSON editing and shows a diff before saving
- **Use --dry-run to test profile changes** — Before doing a full search, verify your queries look right
- **Check the report, not just the terminal** — The terminal summary shows highlights, but the full report has detailed scoring breakdowns and manual-check URLs
