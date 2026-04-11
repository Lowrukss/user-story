# Writing Guide

How to write the core guidance section of a skill, depending on workflow type.

---

## Step-by-step (fixed sequence)

Use when the task has a clear order of operations that rarely changes.

### Format
```markdown
## Workflow

1. **Step name** — what to do, what tool/command to use
   - Output: what this step produces
   - Only if: any condition that gates this step

2. **Next step** — ...
```

### Rules
- Each step has one clear action
- State the expected output so Claude knows when the step is done
- Use "Only if:" to mark conditional steps — don't describe every branch inline
- Keep each step to 2–4 lines; offload details to references if longer

### Good example
```markdown
1. **Read the file** — use `view` on the uploaded path from `/mnt/user-data/uploads/`
   - Output: file contents in context

2. **Extract data** — identify rows matching the user's criteria
   - Output: filtered list

3. **Write output** — create file in `/mnt/user-data/outputs/`
   - Output: downloadable file presented via `present_files`
```

### Bad example
```markdown
1. First, you should read the file that the user has uploaded. Make sure to check if it exists first. 
   The file will be in the uploads directory. Use the view tool or the bash tool depending on file type...
```
Too verbose. One action per step, no rambling.

---

## Judgment-based (principles + decision rules)

Use when the task varies significantly by context and rigid steps would be wrong.

### Format
```markdown
## Approach

**Core principle** — one sentence on the main goal.

**Decision rules:**
- If [condition] → do [X]
- If [condition] → do [Y]
- When uncertain → [default behavior]

**What to always do:**
- ...

**What to never do:**
- ...
```

### Rules
- Lead with the principle, not the procedure
- Decision rules use If/Then format — scannable and unambiguous
- "Always / Never" lists keep behavior consistent across edge cases
- Avoid long prose paragraphs — Claude scans, it doesn't read

### Good example
```markdown
## Approach

**Goal:** Produce a clear, honest summary — not a promotional rewrite.

**Decision rules:**
- If the document has an executive summary → use it as the skeleton, compress
- If there is no summary → identify the 3 most-repeated themes yourself
- If the document is >50 pages → read only the intro, section headers, and conclusion

**Always:** State confidence level when inferring intent
**Never:** Add information not present in the source document
```

---

## Hybrid (steps + judgment)

Use when there's a fixed outer structure but judgment calls inside steps.

```markdown
## Workflow

1. **Assess input** — [decision rule for what kind of input this is]
2. **Process** — [step if type A] OR [step if type B]  
3. **Output** — always the same regardless of path
```

Keep the numbered steps for the outer flow, use decision rules inside steps where needed.

---

## Common mistakes to avoid

| Mistake | Fix |
|---|---|
| Restating the description in the body | Cut it — the frontmatter already says when to use the skill |
| "Introduction" or "About" section | Start with the first action or principle directly |
| Listing every edge case inline | Put edge cases in a `references/` file, link conditionally |
| Vague verbs ("handle", "process", "deal with") | Use specific verbs ("read", "extract", "write", "call", "return") |
| Wall of prose | Break into steps, bullets, or decision rules |
