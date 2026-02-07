# Setting Up Your Profile

Your profile is a JSON file that tells Job Radar what kind of jobs you're looking for. It uses this to decide which boards to search, what queries to run, and how to score the results.

## Creating Your Profile

From the Job-Radar folder, copy the template:

```bash
cp profiles/_template.json profiles/your_name.json
```

Then open `profiles/your_name.json` in any text editor (Notepad, TextEdit, VS Code — whatever you have) and fill it in.

## Required Fields

These three fields are required. Job Radar won't run without them.

### name

Your name. Used in the report header.

```json
"name": "Jane Smith"
```

### target_titles

The job titles you're searching for. Put your top choice first. The first 4 are used as search queries on Dice. The first 2 are also searched on RemoteOK and We Work Remotely.

```json
"target_titles": [
    "Business Analyst",
    "Senior Business Analyst",
    "Product Analyst",
    "Requirements Analyst"
]
```

### core_skills

Your top 5-7 skills. These are the most important factor in scoring — jobs get scored higher when they mention these. Only list what you're strongest in.

```json
"core_skills": [
    "SQL",
    "Jira",
    "Agile",
    "Requirements Elicitation",
    "UAT"
]
```

## Recommended Fields

These aren't required but they make scoring much more accurate.

### level

Your career level. Options: `"junior"`, `"mid"`, `"senior"`, `"principal"`.

```json
"level": "senior"
```

### years_experience

How many years you've been working professionally.

```json
"years_experience": 8
```

### secondary_skills

Skills you know but aren't your main focus. These count at half weight in scoring.

```json
"secondary_skills": [
    "Python",
    "Tableau",
    "Confluence",
    "Power BI",
    "Scrum"
]
```

### location

Where you're based. Used to check if hybrid/onsite jobs are near you.

```json
"location": "Chicago, IL"
```

### arrangement

What work setups you'd accept. Options: `"remote"`, `"hybrid"`, `"onsite"`.

```json
"arrangement": ["remote", "hybrid"]
```

### target_market

The geographic area you're searching in. Used for location matching on job listings.

```json
"target_market": "Chicago, IL"
```

### domain_expertise

Industries you have experience in. Jobs in these industries get a small scoring boost.

```json
"domain_expertise": [
    "healthcare",
    "finance",
    "insurance"
]
```

### certifications

Any professional certifications you hold. Stored in your profile for reference.

```json
"certifications": ["PMP", "CBAP"]
```

## Filtering Fields

These help cut out jobs you'd never want.

### comp_floor

The lowest annual salary you'd accept, in dollars. Jobs that list a salary below this get penalized in scoring. Set to `null` to skip salary filtering.

```json
"comp_floor": 90000
```

### dealbreakers

Keywords that automatically disqualify a job. If any of these appear in a job's title, description, or company name, that job is removed from results entirely. Case-insensitive.

```json
"dealbreakers": [
    "clearance required",
    "C++",
    "onsite only"
]
```

Be specific — `"C++"` will exclude any listing that mentions C++.

## Optional Fields

### highlights

Your 2-3 best accomplishments. When a top-scoring job matches skills mentioned in your highlights, they show up as suggested talking points in the report.

```json
"highlights": [
    "Led UAT for a $2M ERP migration covering 12 business units",
    "Reduced requirements gathering cycle time by 35% using structured templates"
]
```

### languages

Spoken languages.

```json
"languages": ["English", "Spanish"]
```

## Complete Example

Here's a filled-out profile for a business analyst:

```json
{
    "name": "Jane Smith",
    "level": "senior",
    "years_experience": 8,
    "target_titles": [
        "Business Analyst",
        "Senior Business Analyst",
        "Product Analyst",
        "Requirements Analyst"
    ],
    "core_skills": [
        "SQL",
        "Jira",
        "Agile",
        "Requirements Elicitation",
        "UAT"
    ],
    "secondary_skills": [
        "Python",
        "Tableau",
        "Confluence",
        "Power BI",
        "Scrum"
    ],
    "certifications": ["CBAP"],
    "domain_expertise": [
        "healthcare",
        "finance"
    ],
    "location": "Chicago, IL",
    "arrangement": ["remote", "hybrid"],
    "target_market": "Chicago, IL",
    "comp_floor": 90000,
    "dealbreakers": ["clearance required"],
    "languages": ["English"],
    "highlights": [
        "Led UAT for a $2M ERP migration covering 12 business units",
        "Reduced requirements gathering cycle time by 35% using structured templates"
    ]
}
```

## Tips

- **core_skills** — Less is more. 5-7 focused skills score better than 15 generic ones.
- **target_titles** — Put your ideal title first. The order matters for search queries.
- **dealbreakers** — Start with none and add them after your first run if you're seeing a lot of irrelevant results.
- **comp_floor** — If you're not sure, leave it as `null`. You can always add it later.

## What's Next

Head to **[Running Your First Search](Running-Your-First-Search)** to try it out.
