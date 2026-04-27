---
name: cv-optimizer
description: |
  Use this skill when you want to optimize and reformat your CV to match specific job opportunities.
  Trigger when the user says: "optimize my CV", "tailor my CV for this job", "reformat my CV for a position", "make my CV fit this role", "update my CV to match this job description".
  Also use when the user wants to restructure their CV for a target experience level, industry, or company type. Works with existing CVs to emphasize relevant skills and experience.
---

## Dependencies
- `python-docx` — used to create and format Microsoft Word (.docx) documents: `pip install python-docx`
- `document-ingestion-citation` skill — optional, used to analyze long job descriptions or CVs

## When to Use This Skill

✅ "Tailor my CV for this senior backend engineer role. Here's the job description."
✅ "Optimize my CV to match this startup job — I want to emphasize my growth mindset."
✅ "Reformat my CV for a mid-level position. I'm currently senior and want to downplay leadership to seem like a better fit."
✅ "Make my CV ATS-friendly and emphasize the skills from this job posting."
✅ "Update my CV to transition into a new domain. Here's the job I'm targeting."

❌ "Write me a CV from scratch" (use skills-builder or formater-maili, not this skill)
❌ "Review my cover letter" (use formater-maili instead)
❌ "What should my CV contain?" (answer directly, no skill needed)

---

## Workflow: Tailor Your CV to a Job Opportunity

This is a **judgment-based workflow** — the process adapts based on the job, your experience, and your goals. Here's the decision framework:

### Phase 1: Understand the Target

**Input you provide:**
- Your current CV (text, document, or description)
- The job description (or description of the role you're targeting)
- Your goal (land this exact job, transition to a new domain, appear more junior/senior, etc.)

**What Claude does:**
1. **Analyze the job description** — Extract key requirements, must-haves, nice-to-haves, company culture signals, level expectations
2. **Analyze your CV** — Identify your core strengths, relevant experience, potential gaps, and how your background maps to the job
3. **Assess the gap** — Where does your experience align? Where might there be red flags (overqualified, underqualified, experience mismatch)?
4. **Identify the strategy** — Based on the gap, decide what to emphasize, downplay, or reframe

### Phase 2: Decide What to Change

Use these **decision rules** to prioritize what to optimize:

**Rule 1: Relevance First**
- Emphasize experiences and skills directly mentioned in the job description
- Move relevant achievements to the top of each bullet point
- De-emphasize unrelated experience (but don't remove it)

**Rule 2: Address the Gap**
- If you're **overqualified**: Reframe your experience to show steady growth rather than executive jumps. Emphasize learning and collaboration, not leadership.
- If you're **underqualified**: Highlight transferable skills, adjacent experience, and your ability to learn quickly. Add context showing why you can succeed.
- If you're **transitioning domains**: Lead with transferable skills. Show how your current expertise applies to the new domain.

**Rule 3: Language Matching**
- Use the same terminology from the job description (keywords, tech stack names, methodologies)
- This helps both human recruiters and ATS (Applicant Tracking Systems) recognize fit
- Don't fake skills, but do translate your experience into their language

**Rule 4: Structure for Scanning**
- Put your strongest, most relevant experience first (recent or impactful — context-dependent)
- Use formatting (bold, sections) to guide the reader's eye to key qualifications
- Keep descriptions concise but specific (see `references/rewriting-guide.md`)

### Phase 3: Rewrite and Restructure

**Based on the strategy, decide which sections to modify:**

- **Professional Summary** — If present, rewrite to speak directly to the job. Otherwise, skip (modern CVs often don't need this).
- **Experience** — Reorder if needed (relevance vs. chronological). Rewrite bullet points to match job language and emphasize fit.
- **Skills** — Reorganize by relevance to the job. Highlight skills directly from the job description.
- **Education** — Usually stays in place. Add relevant coursework or certifications if they strengthen fit.
- **Projects / Portfolio** — Add if you have relevant projects. Emphasize those that demonstrate skills the job values.

**Don't remove** legitimate experience, but do **reframe it** to connect to the target role.

### Phase 4: Format and Output

- Apply professional CV formatting (see `references/cv-formatting.md`)
- Ensure ATS compatibility (simple formatting, no graphics, standard fonts)
- Output as Microsoft Word (.docx) for easy editing and submission
- Include a version note (e.g., "Tailored for [Company/Role]") as a comment in the document

---

## Decision Framework: When to Do What

### Should I reorder my experience sections?
- **Yes, if:** The most relevant job/project is not at the top, OR the job heavily weights recent skills over deep expertise
- **No, if:** Your most recent role IS your strongest fit, OR the job values tenure and stability

### Should I remove or downplay a job?
- **Remove only if:** It's a very short stint (< 3 months) unrelated to the target role AND you have space constraints
- **Downplay if:** It's not directly relevant but explains a gap or shows diverse experience. Mention it briefly.
- **Keep everything if:** Each role shows progression, learning, or transferable skills

### How much should I emphasize the "soft" side?
- **Heavy emphasis on soft skills** (leadership, communication, collaboration) if the job description uses these terms
- **Heavy emphasis on technical skills** if the job is hands-on technical work
- **Balance both** for senior roles, product management, or cross-functional positions

### Should I add a professional summary?
- **Yes, if:** You're transitioning domains and need to immediately explain why you're a fit
- **Yes, if:** Your CV alone doesn't tell the story of why you're targeting this role
- **No, if:** Your experience section speaks for itself and your CV is concise

---

## Tips for Best Results

1. **Provide the full job description** — The more detail, the more precisely I can tailor your CV
2. **Tell me your goal** — Are you trying to land this exact role, or explore a domain shift? Context changes the strategy.
3. **Include any CV constraints** — Length limits, required sections, company/industry-specific formats
4. **Mention red flags you're aware of** — E.g., "I've been in startups and this is a big corp; how do I frame that?" This helps me reframe proactively.
5. **Plan to review and edit** — I'll optimize for fit, but you know nuances I don't. Review the output and adjust as needed.

---

## Example Prompts

- "Tailor my CV for this senior data engineer role at Google. Here's my CV: [CV text]. Here's the job posting: [job text]."
- "Reformat my CV to transition from backend engineering to product management. Here's the role I'm targeting: [job description]."
- "I'm overqualified for this mid-level role but really want it. Make my CV emphasize learning and collaboration rather than leadership. Here's my CV and the job posting."
- "Optimize my CV for ATS and for this specific role. Make sure the formatting works with resume scanners. Here's what I'm applying to: [job details]."

---

## References

- `references/cv-formatting.md` — Read when preparing the final Word document. Contains formatting guidelines, ATS-safe practices, and section structure templates.
- `references/rewriting-guide.md` — Read when rewriting bullet points and descriptions. Contains principles for translating your experience into job-relevant language without overstating.
