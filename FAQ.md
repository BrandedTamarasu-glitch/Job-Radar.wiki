# Frequently Asked Questions

## Profile & Setup

### Is there a limit to how many job titles and skills I can add?

No hard limit, but there are practical considerations:

**Titles:**
- The first 4 titles generate search queries on Dice
- The first 2 are also searched on RemoteOK and We Work Remotely
- The first 3 generate manual search URLs for LinkedIn, Indeed, Glassdoor, Wellfound, and We Work Remotely
- All titles (regardless of count) are used for **scoring** — a job mentioning any of your titles gets a higher title relevance score

**Skills:**
- All skills are used for scoring against every job listing
- 5-10 core skills gives the best signal-to-noise ratio
- Too many skills dilutes the score differentiation between good and mediocre matches
- You can also add secondary skills which carry less weight than core skills

**Bottom line:** 3-5 titles and 5-10 core skills is the sweet spot. Adding more won't break anything, but the extra titles beyond the first few won't generate additional search queries.

### Can I change my profile after the initial setup?

Yes, several ways:

- **GUI:** Click the Profile tab and use the edit form
- **CLI interactive:** `job-radar --edit-profile` opens a field-by-field editor with diff preview
- **CLI quick updates:** `job-radar --update-skills "python,react"`, `job-radar --set-min-score 3.5`, `job-radar --set-titles "Backend Developer,SRE"`
- **View current profile:** `job-radar --view-profile`

All changes are saved atomically with automatic backups.

### Where is my profile stored?

- **macOS/Linux:** `~/.job-radar/profile.json`
- **Windows:** `C:\Users\YourName\.job-radar\profile.json`

A config file (`config.json`) in the same directory stores search preferences like minimum score and new-only mode.

## Sources & Results

### Which job boards does Job Radar actually search?

Job Radar has two types of sources:

| Type | Sources | How It Works |
|------|---------|--------------|
| **Automated** (results appear in report) | Dice, HN Hiring, RemoteOK, We Work Remotely, Jobicy, hiring.cafe, Adzuna*, Authentic Jobs*, JSearch*, USAJobs*, SerpAPI* | Fetched automatically, scored, and ranked in your report |
| **Manual URLs** (clickable links in report) | LinkedIn, Indeed, Glassdoor, Wellfound, We Work Remotely | Pre-built search URLs you click to open in your browser |

*Adzuna, Authentic Jobs, JSearch, USAJobs, and SerpAPI require free API keys — run `job-radar --setup-apis` to configure them.

### Why am I mostly seeing results from Dice?

Dice tends to dominate automated results because:
1. It has the highest volume of tech job postings among the scrapable sources
2. It doesn't aggressively block automated access
3. It generates the most search queries (first 4 titles, each with your location)

**To get more diverse results:**
- **Set up Adzuna API keys** (`job-radar --setup-apis`) — Adzuna aggregates from company career pages and job boards, significantly increasing result volume and variety
- **Check the manual URL links** at the bottom of your report — LinkedIn, Indeed, Glassdoor, Wellfound, and We Work Remotely searches are pre-built for you
- RemoteOK and HN Hiring results also appear automatically but tend to have lower volume

### Why doesn't Job Radar scrape LinkedIn or Indeed directly?

LinkedIn and Indeed aggressively block automated scraping — they detect bot traffic, require login for most results, and ban IP addresses. Any scraper built against them breaks within days.

Instead, Job Radar generates **pre-built search URLs** with your titles and location already filled in. These appear in the "Manual Check URLs" section of your report. Click them to open the searches in your browser where you're already logged in.

This approach is more reliable long-term and respects the platforms' terms of service.

### I'm mostly seeing staffing/consulting firm jobs. Can I see more direct-hire roles?

Staffing firms are heavy users of Dice, which is why they appear frequently. A few things to know:

**How staffing firms affect scoring:**
Job Radar detects known staffing firms and gives them a slightly higher "response likelihood" score (4.5/5.0 for that component, weighted at 20%) because recruiters are incentivized to place candidates quickly. This can push staffing firm postings higher in your rankings.

**To see more direct-hire roles:**
1. **Set up Adzuna API keys** — Adzuna aggregates from company career pages, which tend to be direct-hire
2. **Use the manual URL links** — LinkedIn and Indeed have more direct-company postings than Dice
3. **Add dealbreakers** — If you want to exclude specific firms, add their names as dealbreakers in your profile (e.g., "Robert Half, Randstad")
4. **Check RemoteOK and HN Hiring results** — These sources skew toward direct-hire startups and tech companies

## Scoring

### How does scoring work?

Every job is scored 1.0 to 5.0 using 6 weighted components:

| Component | Weight | What It Measures |
|-----------|--------|------------------|
| Skills match | 25% | Core and secondary skills found in the title, company, and description |
| Title relevance | 15% | How closely the job title matches your target titles |
| Seniority alignment | 15% | Whether the role's level matches your years of experience |
| Location/arrangement fit | 15% | Remote, hybrid, onsite, and location preferences |
| Domain relevance | 10% | Domain expertise keywords from your profile |
| Response likelihood | 20% | Source quality, directness, staffing signals, and listing quality |

Jobs with dealbreaker keywords are automatically excluded (score 0). Jobs below your minimum score threshold (default 2.8) are excluded from the report.

### What do the score tiers mean?

| Score | Tier | Meaning |
|-------|------|---------|
| 4.0+ | Strong Recommend | Excellent match — apply immediately |
| 3.5-3.9 | Recommend | Good match — worth applying |
| 2.8-3.4 | Worth Reviewing | Decent match — read the full posting first |
| < 2.8 | Excluded | Not shown in report |

### Why did a job score higher/lower than I expected?

The most common reasons:
- **Staffing firms get a response likelihood boost** (4.5/5.0 on that 20% component)
- **Missing skills in the listing** — If the posting doesn't mention your skills by name, skill match will be low even if you're qualified
- **Title mismatch** — "Software Engineer" and "Developer" are different titles; add both to your profile for better matching
- **Fuzzy matching** helps with variants (NodeJS = node.js, k8s = kubernetes) but can't catch everything

## Daily Usage

### How often should I run Job Radar?

Once daily is the recommended workflow. By default, it searches jobs posted in the last 48 hours, so running daily ensures you see fresh listings with some overlap for safety.

### What does "new only" mode do?

Job Radar tracks every job you've seen across runs. With `--new-only` (or the "New only" toggle in the GUI), only jobs you haven't seen before appear in the report. This is ideal for daily use — you skip re-reading yesterday's listings.

### Can I search a custom date range?

Yes:
- **GUI:** Check the date filter checkbox and set From/To dates
- **CLI:** `job-radar --from 2026-02-01 --to 2026-02-07`

### Does Job Radar store my data anywhere online?

No. Job Radar is completely offline and local. Your profile, search history, and reports are stored only on your machine. No data is sent to any server beyond the job board API requests themselves.
