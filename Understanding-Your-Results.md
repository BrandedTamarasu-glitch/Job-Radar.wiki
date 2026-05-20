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

You can change the minimum score threshold with `--min-score`. For example, `--min-score 3.5` only shows recommended and strong matches. To persist the threshold for all future runs, use `--set-min-score 3.5`.

## The Report Sections

### Summary Header

At the top of every report you'll see:
- How many total results were found
- How many are new (not seen in previous runs)
- How many scored 3.5+ (recommended)
- Sources that were searched
- Date range that was filtered

### Visual Hierarchy & Color Coding

Reports use a semantic color system to help you scan results quickly:

| Score Range | Tier Color | Visual Treatment |
|-------------|------------|------------------|
| **4.0 - 5.0** | Green | Hero section at top with elevated cards, multi-layer shadows, and "Top Match" badges |
| **3.5 - 3.9** | Cyan | Standard cards in recommended section |
| **2.8 - 3.4** | Indigo | Listed in results table |
| **Below 2.8** | Gray | Filtered out (not shown by default) |

**Hero Jobs (4.0+)** appear in a special section at the top of your report with:
- Distinct visual elevation (borders and shadows)
- Prominent "Top Match" badge
- Full job details visible immediately

The color system also uses non-color indicators (border thickness, icons) so colorblind users can distinguish tiers.

### Recommended Roles

Jobs scoring 3.5 or above get a detailed breakdown:

- **Why this matched:** A concise summary of the main match signals, including core skill ratio, title rationale, seniority fit, and response likelihood
- **Posted:** When the job was listed
- **Rate/Salary:** Compensation if listed
- **Location:** Where the job is and whether it's remote/hybrid/onsite
- **Stack match:** Which of your core skills were found in the listing
- **Missing must-have skills:** Core profile skills that were not found in the listing
- **Nice-to-have matches / missing nice-to-have skills:** Secondary skills that help explain fit without being treated as hard requirements
- **Title match:** How closely the job title matches your target titles
- **Seniority:** Whether the level matches yours
- **Response likelihood:** How likely you are to hear back (higher for staffing firms, direct email apply, and small companies)
- **Talking points:** If you added highlights to your profile, relevant ones show up here as cover letter suggestions

### Shortlist and Review Modes

Reports now support a separate **Shortlist** state that is independent from application status. Use it to mark jobs you want to review later without implying that you applied, interviewed, or received a response.

- Click **Shortlist** on any job card or table row to toggle the state
- Use **Show Shortlist** in the filter controls to focus only on shortlisted jobs
- Shortlist state persists in browser localStorage under a separate report key
- Use **Compact View** to hide secondary details while scanning, then switch back to **Detail View** when you need the full breakdown

Keyboard shortcuts:

- `J` / `ArrowDown` — focus the next visible job
- `K` / `ArrowUp` — focus the previous visible job
- `C` — copy the currently focused job URL
- `A` — copy all recommended URLs

### Copying Job URLs

Every job listing has a **Copy URL** button for quick clipboard access. You can also:

- Click **Copy All Recommended URLs** above the recommended section to batch-copy all high-scoring job URLs (separated by newlines)
- Press `J` / `K` or arrow keys to move through visible jobs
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

Generated reports work offline after they are created. Known application statuses are embedded in the HTML when the report is generated, and report-side changes persist across browser refreshes via localStorage.

Use the **Export Status Updates** button to download pending report-side status changes as JSON, then use **Applications → Import Status JSON** in the desktop app to merge those updates into the app tracker.

### Filtering Results

Use the filter controls at the top of your report to hide jobs by application status:

- **Hide Applied** — Hide jobs you've already applied to
- **Hide Rejected** — Hide jobs that declined your application
- **Hide Interviewing** — Hide jobs currently in the interview process
- **Hide Offer** — Hide jobs where you received an offer
- **Show Shortlist** — Show only jobs you explicitly shortlisted
- **Show All** — Clear all filters and show everything

Filter state persists across browser sessions, and the visible job count updates with screen reader announcements. Only visible jobs are included when you export to CSV.

### Exporting to CSV

Click the **Export CSV** button to download all visible job results as a spreadsheet file. The CSV export:

- Includes all 11 columns (Rank, Score, New, Status, Title, Company, Salary, Type, Location, Snippet, URL)
- Uses UTF-8 encoding with BOM for Excel compatibility on Windows
- Properly escapes commas and quotes (RFC 4180 compliant)
- Protects against formula injection attacks
- Respects your current filter state (only exports visible jobs)

Use this to track applications in Excel, Google Sheets, or import into your ATS/CRM.

### All Results Table

Below the detailed section is a table of every result, sorted by score. This gives you a quick scan of everything found. Columns include score, new/seen status, title, company, salary, type, location, status, and a link to the listing.

### Responsive Design

Reports adapt to your screen size:

**Desktop (≥992px):** Full 11-column table with all job data visible

**Tablet (<992px):** Reduced to 7 core columns (Rank, Score, Title, Company, Location, Status, Link) for easier reading on smaller screens

**Mobile (<768px):** Stacked card layout showing all 11 columns in a vertical format with labeled fields, sticky filter controls, full-width action buttons, and larger tap targets. ARIA roles are restored via JavaScript so screen readers still announce table structure.

All interactive elements (copy buttons, status dropdowns, filter controls) remain accessible on mobile devices with appropriate touch target sizing.

### Printing Your Report

Reports include a print-optimized stylesheet for offline review:

- Press Cmd+P (macOS) or Ctrl+P (Windows/Linux) to open print preview
- Score tier colors are preserved in print output (green/cyan/indigo)
- Interactive elements (buttons, filters, dropdowns) are hidden in print
- Hero job shadows are removed for cleaner appearance
- Job entries won't split across page breaks

Print the report to PDF for sharing with recruiters or keeping offline records.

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
- **Refine your profile** — If you're getting too many weak matches, tighten up your `core_skills` and `target_titles`. If you're getting too few, broaden them. Use `--edit-profile` for interactive changes with diff preview, or `--update-skills` for quick scripted updates.
- **Use dealbreakers** — Getting spammed with jobs requiring a security clearance or a skill you don't have? Add it to `dealbreakers`.
- **Check manual URLs** — Indeed and LinkedIn have the largest job databases but block automated searches. The manual URLs in your report are pre-filled with your search criteria — just click and browse.
- **Use --min-score 3.5** — If you're overwhelmed by results, only look at recommended matches. Use `--set-min-score 3.5` to persist this threshold for all future runs.

## Accessibility

HTML reports are WCAG 2.1 Level AA compliant:

- **Skip navigation** — Press Tab once to reveal a "Skip to main content" link
- **Screen reader support** — ARIA landmarks, accessible tables, and contextual badge text (scores read as "Score 4.2 out of 5.0")
- **Keyboard navigation** — Every interactive element has a visible focus indicator
- **High contrast** — All text meets 4.5:1 minimum contrast ratio

## What's Next

- **[How Scoring Works](How-Scoring-Works)** — Learn exactly what goes into each score
- **[Command Reference](Command-Reference)** — See all available options
