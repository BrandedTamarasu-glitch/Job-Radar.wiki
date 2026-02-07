# Troubleshooting

Common issues and how to fix them.

## Installation Problems

### "command not found: python3"

Python isn't installed or isn't in your system PATH.

**Fix:** Install Python from [python.org/downloads](https://www.python.org/downloads/). On Windows, make sure to check "Add Python to PATH" during installation. After installing, close your terminal and open a new one.

### "command not found: job-radar"

Job Radar isn't installed, or your virtual environment isn't activated.

**Fix:**
1. Make sure you're in the Job-Radar folder
2. Activate your virtual environment:
   - Mac/Linux: `source .venv/bin/activate`
   - Windows: `.venv\Scripts\activate`
3. If you haven't installed yet: `pip install -e .`

### "externally-managed-environment" error during pip install

Your system Python is protected (common on newer Mac and Linux). This is why we use a virtual environment.

**Fix:** Make sure you created and activated a virtual environment before running `pip install -e .`. See the [Installation guide](Installation#step-4-create-a-virtual-environment).

## Profile Problems

### "Error: Profile not found: profiles/your_name.json"

The file path is wrong or the file doesn't exist.

**Fix:** Check that:
1. You're running the command from the Job-Radar folder
2. You actually created the profile file (`cp profiles/_template.json profiles/your_name.json`)
3. The filename in your command matches the actual file name (including capitalization)

### "Error: Profile missing required field: target_titles"

Your profile JSON is missing one of the three required fields.

**Fix:** Open your profile and make sure it has `name`, `target_titles`, and `core_skills`. All three are required.

### JSON syntax error

The profile file has a formatting mistake.

**Fix:** Common JSON mistakes:
- Missing comma between fields
- Extra comma after the last item in a list
- Forgetting to close a bracket `]` or brace `}`
- Using single quotes `'` instead of double quotes `"`

If you're not sure where the error is, paste your profile into [jsonlint.com](https://jsonlint.com/) to check it.

## Search Problems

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

## General Tips

- **Always run from the Job-Radar folder** — File paths for profiles and results are relative to where you run the command
- **Activate your virtual environment first** — If `job-radar` isn't found, this is usually why
- **Use --dry-run to test profile changes** — Before doing a full search, verify your queries look right
- **Check the report, not just the terminal** — The terminal summary shows highlights, but the full report has detailed scoring breakdowns and manual-check URLs
