# Understanding Your Results

After running a search, Job Radar generates an HTML report (auto-opens in your browser) and a Markdown report in the `results/` folder. Here's how to read them.

## Score Ratings

Every job gets a score from 1.0 to 5.0. Here's what the ranges mean:

| Score | Rating | What To Do |
|-------|--------|------------|
| **4.0 - 5.0** | Strong Recommend | This is a great match. Apply as soon as you can. |
| **3.5 - 3.9** | Recommend | Good match. Worth putting in an application. |
| **2.8 - 3.4** | Worth Reviewing | Might be a fit. Read the full listing before deciding. |
| **Below 2.8** | Not shown | Filtered out by default. These are weak matches. |

You can change the minimum score threshold with `--min-score`. For example, `--min-score 3.5` only shows recommended and strong matches.

## The Report Sections

### Summary Header

At the top of every report you'll see:
- How many total results were found
- How many are new (not seen in previous runs)
- How many scored 3.5+ (recommended)
- Sources that were searched
- Date range that was filtered

### Recommended Roles

Jobs scoring 3.5 or above get a detailed breakdown:

- **Posted:** When the job was listed
- **Rate/Salary:** Compensation if listed
- **Location:** Where the job is and whether it's remote/hybrid/onsite
- **Stack match:** Which of your core skills were found in the listing
- **Title match:** How closely the job title matches your target titles
- **Seniority:** Whether the level matches yours
- **Response likelihood:** How likely you are to hear back (higher for staffing firms, direct email apply, and small companies)
- **Talking points:** If you added highlights to your profile, relevant ones show up here as cover letter suggestions

### Copying Job URLs

Every job listing has a **Copy URL** button for quick clipboard access. You can also:

- Click **Copy All Recommended URLs** above the recommended section to batch-copy all high-scoring job URLs (separated by newlines)
- Press `C` to copy the URL of the currently focused job
- Press `A` to copy all recommended URLs at once

A toast notification confirms each copy action. These shortcuts work with both the `file://` protocol (local HTML files) and web servers.

### Application Status Tracking

Each job card and table row has a **status dropdown** where you can mark jobs as:

| Status | Badge Color | Meaning |
|--------|-------------|---------|
| Applied | Green | You've submitted an application |
| Interviewing | Blue | You're in the interview process |
| Rejected | Red | Application was declined |
| Offer | Yellow | You received an offer |

Statuses persist across browser refreshes via localStorage. When you generate a new report, previously tracked statuses are embedded in the HTML so they appear automatically.

Use the **Export Status Updates** button to download your application statuses as a JSON file for external tracking tools.

### All Results Table

Below the detailed section is a table of every result, sorted by score. This gives you a quick scan of everything found. Columns include score, new/seen status, title, company, salary, type, location, status, and a link to the listing.

### Manual Check URLs

At the bottom of the report are pre-built search links for sites that block automated access:

- **Indeed** — Filtered by your target titles and location, sorted by date
- **LinkedIn** — Filtered by your target titles, last 7 days
- **Glassdoor** — Filtered by your target titles and location, last 3 days
- **We Work Remotely** — Searched by your target titles

Click these to check those sites manually. They're set up with your search criteria so you don't have to type anything.

## New vs. Seen

Job Radar tracks every job it finds across all your runs.

- **[NEW]** — This job hasn't appeared in any of your previous searches. Focus on these.
- No tag — You've seen this job before. It's still in the report for reference but it's not new.

Use `--new-only` to hide previously seen jobs entirely.

## Lifetime Stats

If you've run Job Radar more than once, the report header shows lifetime stats:

> Lifetime: 342 unique jobs seen across 12 runs | Avg 28 new/run (last 7)

This helps you track how productive your daily searches are.

## Tips for Getting Better Results

- **Run it daily** — New jobs are posted every day. Running once in the morning catches fresh listings.
- **Refine your profile** — If you're getting too many weak matches, tighten up your `core_skills` and `target_titles`. If you're getting too few, broaden them.
- **Use dealbreakers** — Getting spammed with jobs requiring a security clearance or a skill you don't have? Add it to `dealbreakers`.
- **Check manual URLs** — Indeed and LinkedIn have the largest job databases but block automated searches. The manual URLs in your report are pre-filled with your search criteria — just click and browse.
- **Use --min-score 3.5** — If you're overwhelmed by results, only look at recommended matches.

## Accessibility

HTML reports are WCAG 2.1 Level AA compliant:

- **Skip navigation** — Press Tab once to reveal a "Skip to main content" link
- **Screen reader support** — ARIA landmarks, accessible tables, and contextual badge text (scores read as "Score 4.2 out of 5.0")
- **Keyboard navigation** — Every interactive element has a visible focus indicator
- **High contrast** — All text meets 4.5:1 minimum contrast ratio

## What's Next

- **[How Scoring Works](How-Scoring-Works)** — Learn exactly what goes into each score
- **[Command Reference](Command-Reference)** — See all available options
