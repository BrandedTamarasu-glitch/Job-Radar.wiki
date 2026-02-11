# Setting Up Your Profile

Your profile tells Job Radar what kind of jobs you're looking for. It's used to decide which boards to search, what queries to run, and how to score the results.

**New in v1.1:** The interactive setup wizard walks you through creating your profile — no manual file editing required!

**New in v1.2.0:** Upload your PDF resume to auto-extract name, skills, titles, and years of experience!

## First-Run Wizard

When you launch Job Radar for the first time, you'll see an interactive wizard that guides you through each field with examples and validation.

### Step 1: Choose Your Setup Method

The wizard first asks how you'd like to provide your information:

- **Upload PDF resume** (recommended) — Automatically extracts name, skills, job titles, and years of experience from your resume
- **Fill manually** — Guided prompts for each field with examples

**PDF upload advantages:**
- Faster setup (no manual typing)
- Reduces typos and errors
- Pre-fills fields you can edit before saving
- Supports international names with UTF-8 (accents, non-English characters)

**What gets extracted from your PDF:**
- Name (from header)
- Years of experience (calculated from work history dates)
- Job titles (from work experience section)
- Skills (from technical skills, tools, languages sections)

> **Note:** PDF extraction is a best-effort process. The wizard shows you what was extracted and lets you edit any field before saving. Always review the extracted data!

If you don't have a PDF resume or prefer manual entry, choose "Fill manually" and skip to the field reference below.

### What You'll Be Asked

#### 1. Your Name
Used in the report header.

**Example:** "Jane Smith"

#### 2. Core Skills
Your top 5-7 skills. These are the most important factor in scoring — jobs get scored higher when they mention these. Only list what you're strongest in.

**Example:** "Python, JavaScript, React, AWS, PostgreSQL"

**Tips:**
- List your strongest skills first
- Use common industry names (e.g., "JavaScript" not "JS", "AWS" not "Amazon Web Services")
- 5-7 skills is the sweet spot

#### 3. Target Job Titles
The job titles you're searching for. Put your top choice first. The first 4 are used as search queries on Dice. The first 2 are also searched on RemoteOK and We Work Remotely.

**Example:** "Software Engineer, Full Stack Developer, Backend Engineer"

**Tips:**
- Put your primary target first
- Include variations (e.g., "Data Analyst" and "Business Analyst")
- 3-5 titles typically covers most use cases

#### 4. Location Preference
Where you want to work or if you're open to remote. This affects scoring but doesn't filter results (you'll still see all jobs).

**Example:** "Remote" or "San Francisco" or "Hybrid (Boston area)"

**Tips:**
- "Remote" works for fully remote roles
- Specify a city if you have geographic constraints
- Can say "Remote or NYC" for multiple options

#### 5. Dealbreakers
Requirements that automatically disqualify a job. Common examples include:
- "relocation required"
- "on-site only"
- "No sponsorship" (if you need sponsorship)
- "Must have security clearance"

**Example:** "relocation required, on-site only"

**Tips:**
- Use exact phrases from job postings
- Lowercase is fine
- Separate multiple dealbreakers with commas

#### 6. Minimum Score
The minimum match score (1.0-5.0) for jobs to appear in your report. Default is 2.8.

**Example:** 2.8 or 3.0

**Tips:**
- 2.8 = "worth reviewing" threshold (default)
- 3.5 = "recommended" - only strong matches
- 4.0 = "highly recommended" - only excellent matches

#### 7. New-Only Mode
Whether to show only new (unseen) jobs or include jobs from previous searches.

**Example:** Yes (default)

**Tips:**
- "Yes" is recommended for daily searches
- "No" is useful when searching a new date range

### Where Your Profile Is Saved

The wizard creates two files:

- **Profile:** `~/.job-radar/profile.json` (your skills, titles, preferences)
- **Config:** `~/.job-radar/config.json` (search preferences like min score)

On macOS/Linux, `~` means your home directory.
On Windows, it's typically `C:\Users\YourName\.job-radar\`

### Editing Your Profile Later

To update your profile:

1. Delete or rename `~/.job-radar/profile.json`
2. Run Job Radar again
3. The wizard will run and let you enter new values

Or, if you're comfortable with JSON, edit `~/.job-radar/profile.json` directly in a text editor.

## Manual Profile Creation (Advanced)

If you prefer to create profiles manually or need multiple profiles:

1. Copy the template from the repository:
   ```bash
   cp profiles/_template.json my-profile.json
   ```

2. Edit the JSON file with your information

3. Use it with the `--profile` flag:
   ```bash
   job-radar --profile my-profile.json
   ```

See the [Command Reference](Command-Reference) for all available profile fields and options.

## What's Next

Head to **[Running Your First Search](Running-Your-First-Search)** to see how to launch a search and view your results.
