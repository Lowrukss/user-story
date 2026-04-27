---
name: job-finder
description: |
  Use this skill when you want to find job offers that match your CV.
  Trigger when the user says: "find jobs for me", "search for jobs that fit my CV", "match me with job offers", "find remote jobs in my range", "search jobs with my experience level".
  Also use when the user wants Claude to research job opportunities, analyze job fit, and rank them by alignment with their experience, salary expectations, and preferences.
---

## Dependencies
- `web-researcher` skill — used to search and find job listings across multiple job boards
- No additional libraries required — this skill uses Claude's built-in tools for CV analysis and job matching

## When to Use This Skill

✅ "Find remote jobs that match my CV"
✅ "Search for senior-level roles with good learning potential"
✅ "Find jobs in my experience range, hybrid or remote, paying $X-$Y"
✅ "Match me with job offers and rank them by fit"
✅ "Research job opportunities that align with my background"

❌ "What skills do I have?" (just analyze the CV directly, no skill needed)
❌ "How do I write a cover letter?" (use cv-optimizer or formater-maili instead)

---

## Workflow: Find and Match Job Offers

### Step 1: Gather Your CV Information
Ask the user to either:
- **Provide their CV** (upload/paste the document), OR
- **Describe their background** (experience level, key skills, current role, years of experience)

Extract or summarize:
- **Experience level** (entry, mid, senior, lead)
- **Core skills/domains** (tech stack, specializations, industry)
- **Years of experience**
- **Salary expectations** (range)
- **Location preferences** (remote, hybrid, in-office)
- **Preferences** (learning potential, company size, industry, etc.)

### Step 2: Define Job Search Criteria
Work with the user to set search parameters:
- **Experience level** (what seniority are you targeting?)
- **Salary range** (minimum/target/maximum)
- **Work setup** (remote, hybrid, in-office)
- **Domains/industries** (optional; defaults to current expertise)
- **Learning potential priority** (high, medium, low)

### Step 3: Use Web-Researcher to Find Jobs
Trigger the web-researcher skill to search across job boards:
- **Search queries**: Craft specific searches like:
  - `"[experience level] [skill/domain] jobs [location/remote]"`
  - `"[skill] developer remote job [salary] [year]"`
  - Search multiple boards: LinkedIn, JustJoinIt, RocketJobs, and similar platforms
- **Collect job listings**: Gather job titles, descriptions, companies, requirements, salary ranges, and work setup details

### Step 4: Analyze Each Job for Fit
For each job found, score across these dimensions:

**Experience Level Match (25% weight)**
- Does the required/preferred experience align with the user's level?
- Score: 0-100 (0 = overqualified or underqualified, 100 = perfect fit)

**Salary Alignment (25% weight)**
- Does the posted salary fall within or near the user's range?
- Score: 0-100 (0 = outside range, 100 = matches expectations)

**Work Setup Match (20% weight)**
- Does the role offer remote or hybrid work?
- Score: 100 if matches preference, 50 if acceptable alternative, 0 if not available

**Learning Potential (20% weight)**
- Does the job description suggest growth, new skills, interesting challenges, or exposure to new tech?
- Score: 0-100 (based on presence of learning indicators in the job posting)

**Skills/Domain Overlap (10% weight)**
- Do the required skills align with the user's background?
- Score: 0-100 (percentage of key required skills the user has)

### Step 5: Rank and Present Results
Create a ranked list of jobs:
1. **Overall match score** (weighted average of all dimensions)
2. **Job title, company, link**
3. **Why it's a good fit** (highlight strengths in each category)
4. **Potential concerns** (e.g., missing a skill, salary slightly low, experience level slightly high)
5. **Next steps** (apply, learn more, etc.)

Sort by overall match score (highest first).

### Step 6: Provide Actionable Insights
For the top 3-5 matches:
- **Specific reasons** to apply
- **Skills gaps** (if any) to prepare before applying
- **Talking points** for interviews (how their experience maps to the role)
- **Questions to ask** during interviews (about learning potential, team structure, growth)

---

## Scoring Guidance

**Experience Level Match:**
- Exact match (user's level = job requirement): 100
- Adjacent level (user is mid, job wants junior-to-mid): 80-90
- One level off (user is senior, job wants mid): 60-70
- Two or more levels off: 0-40

**Salary Alignment:**
- Within range: 100
- 5-10% below range: 80
- 10-20% below range: 60
- Outside reasonable range: 20-40
- No salary posted: 50 (neutral)

**Learning Potential:**
- High (mentions growth, new tech, mentorship, challenging projects): 80-100
- Medium (standard role with some development): 50-70
- Low (repetitive, limited growth): 20-40
- Not mentioned: 50 (neutral, assume average)

**Work Setup:**
- Matches user preference perfectly (e.g., user wants remote, role is remote): 100
- Acceptable compromise (e.g., user wants remote, role is hybrid): 50-70
- Does not match (e.g., user wants remote, role is in-office): 0

---

## Tips for Best Results

1. **Be specific with preferences** — The more detail you give about experience level, salary, and location, the better the matches
2. **Mention learning priorities** — Does growth matter most? Or stability? Or compensation? This affects how I score jobs
3. **Provide your full CV or background** — The more I know about your skills, the more accurately I can score job fit
4. **Check multiple searches** — Job boards differ in postings; I'll search across multiple platforms to find the best matches
5. **Keep salary ranges realistic** — If you're unsure, provide a range; I'll help identify misaligned expectations
6. **Review the "why" for each match** — The reasoning matters more than the score; use it to decide if a job is worth applying to

---

## Example Prompts

- "Find remote senior-level engineering roles with good learning potential, salary $150-180k. Here's my CV: [CV text]"
- "Search for hybrid backend developer jobs in [city], paying $100-130k, that I can grow into. I have 5 years experience in Python and JavaScript."
- "Match me with jobs that fit my experience. I'm mid-level, want remote, looking for $80-110k, and prefer startup environments."
