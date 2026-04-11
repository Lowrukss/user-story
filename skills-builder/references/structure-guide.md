# Structure Guide

When to use each file layout, and when to suggest splitting.

---

## Single SKILL.md

Use when:
- The skill covers one clear domain or tool
- The full guidance fits in under ~300 lines
- There are no large reference tables, API docs, or multi-branch workflows

Examples: "create a docx report", "format Python code", "summarize a PDF"

---

## SKILL.md + references/

Use when any of these are true:
- The skill has 2–4 sub-workflows that are conditionally used (e.g., different cloud providers, different file types)
- There are large lookup tables, API schemas, or config examples that only matter sometimes
- The SKILL.md body would exceed ~300 lines without offloading

Structure:
```
skill-name/
├── SKILL.md              ← workflow + decision logic + pointers
└── references/
    ├── topic-a.md        ← read only when X condition is true
    └── topic-b.md        ← read only when Y condition is true
```

**Key rule:** SKILL.md must tell Claude *when* to read each reference. Never "load all references".

---

## SKILL.md + references/ + scripts/

Use when the skill runs deterministic commands (bash, Python) every time.

Put reusable scripts in `scripts/` — Claude can execute them without reading them into context, saving tokens.

```
skill-name/
├── SKILL.md
├── scripts/
│   └── run_task.py       ← executed via bash, not read
└── references/
    └── config-options.md
```

---

## When to suggest splitting into 2+ skills

Suggest splitting when:
- The skill spans 2+ genuinely unrelated domains (e.g., "create Excel files AND deploy to AWS")
- Following all branches would require >500 lines in SKILL.md
- The triggering description would need to cover 5+ distinct user intents — making it vague and hard to trigger correctly

How to tell the user:
> "This covers two separate concerns — [A] and [B]. I'd recommend two skills: one for each. That keeps them focused and easier to trigger correctly. Want me to build them one at a time?"

Do **not** split just because a skill is long. Split when concerns are genuinely unrelated.

---

## Decision tree

```
Is the task one clear domain?
├── Yes → Is guidance < 300 lines?
│         ├── Yes → SKILL.md only
│         └── No  → SKILL.md + references/
└── No  → Are the domains related?
          ├── Yes → SKILL.md + references/ (one per domain)
          └── No  → Suggest splitting into separate skills
```
