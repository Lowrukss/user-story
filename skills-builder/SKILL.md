---
name: skill-builder
description: Use this skill to create new Claude skills from scratch. Trigger whenever the user says "create a skill", "build a skill", "make a new skill", "I want a skill for X", or describes a repeatable workflow they want Claude to follow in the future. This skill guides Claude through interviewing the user, deciding on file structure, and producing a complete, ready-to-install skill package.
---

# Skill Builder

Guides Claude through creating complete, well-structured skills — from a quick interview to a ready-to-install file set.

---

## Phase 1 — Interview (ask only the essentials)

Ask the user these questions **in a single message**, as a short numbered list. Do not ask them one at a time.

1. **Topic** — What should this skill help Claude do? (one sentence is fine)
2. **Libraries / tools** — Are there any specific tools, packages, or APIs this skill depends on? (e.g. `python-docx`, `playwright`, a specific MCP server). Say "none" if not sure.
3. **Workflow clarity** — Is the task mostly a fixed sequence of steps, or more of a judgment call each time?
   - *Fixed sequence* → skill will include a step-by-step guide
   - *Judgment call* → skill will include general principles + decision rules

Infer everything else (output format, triggering phrases, file structure) from the answers and context. Do **not** ask about things you can figure out yourself.

---

## Phase 2 — Assess Complexity & Decide Structure

Before writing anything, decide which structure fits:

| Complexity | Structure | Rule of thumb |
|---|---|---|
| Simple | `SKILL.md` only | Single domain, <300 lines of guidance |
| Medium | `SKILL.md` + `references/` files | Multiple domains, tools, or sub-workflows |
| High | Suggest splitting into 2+ skills | >2 unrelated domains, or the skill would exceed ~500 lines |

→ See `references/structure-guide.md` for detailed rules and examples on when to split vs. reference.

**If the skill is too complex:** Tell the user clearly — "This is broad enough that it would work better as two skills: [Skill A] and [Skill B]. Want me to build them separately?" Only proceed if they agree or narrow the scope.

---

## Phase 3 — Write the Skill

### Every SKILL.md must include:

**1. YAML frontmatter**
```yaml
---
name: skill-name          # kebab-case identifier
description: |            # THIS IS THE TRIGGER MECHANISM
  Use this skill when...  # be specific about contexts + phrases
  Also use when...        # err toward being "pushy" to avoid undertriggering
---
```
> Good descriptions are slightly aggressive about when to trigger. Vague descriptions cause the skill to be ignored.

**2. Libraries / Dependencies** (always include, even if "none")
```markdown
## Dependencies
- `package-name` — what it's used for, how to install: `pip install package-name`
- None required — this skill uses only Claude's built-in tools
```

**3. Triggering Examples** (always include)
```markdown
## When to Use This Skill
✅ "Create a weekly report in Excel"
✅ "Build a dashboard from this CSV"  
❌ "What is Excel?" (just answer directly, no skill needed)
```

**4. Core Guidance** — choose the right format:
- **Fixed workflow** → numbered steps, each with a clear action and output
- **Judgment-based** → principles + decision rules, no rigid sequence
- → See `references/writing-guide.md` for how to write each type well

**5. Reference pointers** (only if you created reference files)
```markdown
## References
- `references/aws.md` — Read this when the user targets AWS deployment
- `references/gcp.md` — Read this when the user targets GCP
```
Tell Claude *when* to read each file — do not just list them.

---

## Phase 4 — Produce Files

### Simple skill (SKILL.md only)
Write the complete `SKILL.md` and present it to the user.

### Medium skill (with references)
1. Write `SKILL.md` — keep it under 400 lines, offload detail to references
2. Write each `references/*.md` — one file per domain/sub-workflow
3. If reference files are long (>300 lines), add a table of contents at the top
4. Present all files; explain what each one is for in one sentence

### After producing files
Always close with:
- A one-sentence summary of what the skill does
- One example prompt that would trigger it
- Optional: flag anything you inferred that the user might want to change

---

## Cost-Efficiency Rules

Apply these throughout — they keep skills lean and fast to load:

- **Metadata only in description** — all "when to use" info lives in the frontmatter, not duplicated in the body
- **Reference files for bulk content** — anything >100 lines of reference material belongs in `references/`, not inline
- **Scripts over prose for repetitive tasks** — if the skill runs the same bash/python commands every time, put them in `scripts/` so they execute without being read into context
- **No filler** — omit "Introduction", "Overview", "About this skill" sections; start with what Claude should *do*
- **Conditional loading** — tell Claude exactly when to read each reference file; it should never load all of them by default

---

## References

- `references/structure-guide.md` — Read when deciding how many files to create, or whether to suggest splitting the skill
- `references/writing-guide.md` — Read when drafting the core guidance section (step-by-step vs. judgment-based styles, good/bad examples)
