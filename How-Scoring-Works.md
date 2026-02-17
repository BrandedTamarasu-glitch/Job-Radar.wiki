# How Scoring Works

Every job listing gets a score from 1.0 to 5.0 based on 6 criteria. Each criterion is weighted differently depending on how important it is for finding a good match.

## The 6 Scoring Criteria

| Criteria | Weight | What It Measures |
|----------|--------|------------------|
| Skill Match | **25%** | Do your skills appear in the job listing? |
| Response Likelihood | **20%** | How likely are you to hear back? |
| Title Relevance | **15%** | Does the job title match what you're looking for? |
| Seniority Alignment | **15%** | Is the experience level right for you? |
| Location Fit | **15%** | Does the work arrangement and location work? |
| Domain Relevance | **10%** | Is the job in an industry you know? |

The final score is a weighted average of all 6, with possible adjustments for salary and parse quality.

---

## Skill Match (25%)

This is the biggest factor. Job Radar looks at the job title, description, and company name for mentions of your skills.

- **Core skills** (from your profile) count fully
- **Secondary skills** count at half weight

The more of your skills that appear in a listing, the higher the score.

**Example:** If you have 5 core skills and 3 of them plus 2 secondary skills appear in a listing, the match ratio would be (3 + 2 x 0.5) / 5 = 80%, which translates to about a 4.2 score for this criterion.

Job Radar is smart about matching — it recognizes common variations:
- "Node.js" also matches "nodejs" and "node js"
- "C#" also matches "csharp" and "c sharp"
- "PostgreSQL" also matches "postgres"
- Short terms like "Go", "AI", and "QA" use careful matching to avoid false hits

---

## Response Likelihood (20%)

This estimates how likely you are to actually hear back if you apply. Some signals matter:

- **Staffing firms** get a boost — they're paid to place candidates, so they respond more
- **Direct email apply** is a strong signal — if a listing includes an email address, someone is reading it
- **Hacker News Hiring** posts tend to be small teams with real humans reviewing applications
- **Small team/startup keywords** (like "small team", "early stage", "founding") get a boost
- **Large enterprise keywords** (like "Fortune 500") get a slight penalty since response rates are typically lower

---

## Title Relevance (15%)

How well does the job title match your `target_titles`?

- **Exact match** — Your target title and the job title are the same. Score: 5.0
- **Close match** — One contains the other (e.g., your target is "Software Engineer" and the job is "Senior Software Engineer"). Score: 4.5
- **Good word overlap** — 60% or more of the words match. Score: 4.0
- **Partial overlap** — 30-60% of words match. Score: 3.0
- **No match** — The title has nothing in common with your targets. Score: 1.5

---

## Seniority Alignment (15%)

Job Radar looks at the job title for level keywords and compares them to your `level` setting.

It detects levels like:
- **Junior:** "junior", "jr.", "entry level"
- **Mid:** "mid", "level 2"
- **Senior:** "senior", "sr.", "lead", "staff", "principal"

If the job requires specific years of experience (like "5+ years"), that's also factored in. Having more experience than required is a small bonus. Having less is a penalty.

| Your Level vs. Job Level | Score |
|--------------------------|-------|
| Same level | 5.0 |
| One level apart | 3.5 |
| Two or more levels apart | 1.5 |
| Job level unclear | 3.5 (benefit of the doubt) |

---

## Location Fit (15%)

This checks whether the work arrangement (remote, hybrid, onsite) matches what you want, and whether the location is near you.

| Situation | Score |
|-----------|-------|
| Remote job and you want remote | 5.0 |
| Hybrid job in your target area and you want hybrid | 5.0 |
| Hybrid job but wrong city | 2.5 |
| Onsite in your area and you're open to onsite | 4.0 |
| Onsite in your area but you prefer remote | 2.0 |
| Onsite in the wrong city | 1.0 |
| Arrangement unclear but location says "remote" | 4.5 |
| Arrangement completely unclear | 3.0 |

---

## Domain Relevance (10%)

If you listed industries in `domain_expertise`, Job Radar checks whether the listing mentions any of them. This is the lowest-weighted criterion since it's a nice-to-have, not a dealbreaker.

- No domain expertise set in your profile: neutral 3.0
- Some domains match: 3.0 to 5.0 depending on how many
- No overlap: neutral 3.0 (no penalty)

---

## Score Adjustments

After the 6 criteria are calculated, a few adjustments can modify the final score:

### Compensation Floor

If you set a `comp_floor` in your profile and the job lists a salary below it:

| Gap Size | Penalty |
|----------|---------|
| Less than 15% below your floor | -0.5 points |
| 15-30% below your floor | -1.0 points |
| More than 30% below your floor | -1.5 points |

Jobs that don't list a salary are not penalized.

### Parse Confidence

Some job listings (especially freeform Hacker News posts) are harder to parse accurately. If Job Radar isn't confident it extracted the right title, company, or location, the job gets a -0.3 penalty. This prevents badly parsed data from getting artificially high scores.

### Cross-Source Richness Scoring (v2.2.0+)

When the same job appears from multiple sources (e.g., via JSearch and Adzuna), Job Radar keeps the version with the richest data instead of simply using whichever was seen first. Richness is determined by factors like description length, salary data presence, and structured metadata completeness.

### Dealbreakers

If a job's title, description, or company name contains any of your `dealbreakers` keywords, it's immediately excluded from results. No score is calculated — it just doesn't show up.

---

## How Scores Appear in the Report

The HTML report uses a visual tier system to help you scan results quickly:

| Score Range | Rating | Visual Treatment |
|-------------|--------|------------------|
| **4.0+** | Strong Recommend | Green styling. Appears in the Hero Jobs section at the top of the report with a "Top Match" badge and elevated card design. |
| **3.5 - 3.9** | Recommend | Cyan styling. Listed in the recommended section with full detail breakdowns. |
| **2.8 - 3.4** | Worth Reviewing | Indigo styling. Listed in the all-results table. |
| **Below 2.8** | Excluded | Not shown in the report by default. |

The color system also uses non-color indicators (border thickness, badges) so colorblind users can distinguish tiers. See [Understanding Your Results](Understanding-Your-Results) for more on reading the report.

---

## How to Improve Your Scores

If you're not getting the results you want:

- **Too many low scores?** Make sure your `core_skills` match what's actually used in job descriptions. Check a few real listings to see what terms employers use. Run `--edit-profile` or `--update-skills` to refine your skills list.
- **Great jobs scoring low?** You might need to add the right skills to your profile, or your `target_titles` might not match how employers phrase the role. Use `--edit-profile` to adjust titles and skills interactively.
- **Too much noise?** Add `dealbreakers` for keywords you never want to see. Tighten your `target_titles` to be more specific.
- **Everything scoring 3.0?** Your profile might be too generic. More specific skills and titles produce more differentiated scores.
- **Want to raise the bar?** Use `--set-min-score 3.5` to persist a higher threshold so only recommended and strong matches appear in future reports. You can also pass `--min-score 3.5` for a one-time override.
