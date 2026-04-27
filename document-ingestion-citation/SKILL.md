---
name: document-ingestion-citation
description: >
  Use this skill when the user provides source documents and wants output grounded in
  their content with traceable citations. Trigger when the user says "read this and cite
  your sources", "extract key passages", "build a cited summary", "every claim needs a
  source", "create an evidence map", "trace everything back to the document", "ingest
  these files", "don't make things up — link to the source", or provides a document and
  asks for analysis, a report, or a summary. Also trigger proactively when the user has
  uploaded documents and the task requires factual accuracy or auditability.
  Do NOT trigger for general Q&A where no source document is involved.
allowed-tools: Read Bash
---

# Document Ingestion & Citation

## Dependencies
- None required — this skill uses only Claude's built-in `Read` and `Bash` tools

## When to Use This Skill
✅ "Read this PDF and cite your sources"
✅ "Build a cited summary of these documents"
✅ "Every recommendation needs to trace back to the source"
✅ "Create an evidence map from these files"
✅ "Don't make anything up — link every claim to the document"
✅ User uploads a file and asks for analysis, a report, or an audit
❌ "What is APA citation style?" (just answer directly, no skill needed)
❌ General Q&A with no source document provided

---

## Step 1 — Ingest: Read the Document(s)

Use `Read` on each file. Identify the document's structure before extracting anything.

| Source type | Anchor format | What to note |
|---|---|---|
| PDF | `p.N` (page number) | Page count, section headers if visible |
| Markdown / text | `§ Heading > Subheading` | Full heading path |
| Plain text | `¶N` (paragraph number) | Total paragraph count |
| Multi-file | `[filename] p.N` or `[filename] §Section` | Track per-file |

**Decision rules:**
- If the document is >50 pages → read intro, all headings, and sections relevant to the task; skip the rest; note what was skipped
- If structure is ambiguous (no headings, no page breaks) → assign paragraph numbers sequentially
- If multiple files → ingest each separately, then treat them as a unified corpus

Output of this step: a structural outline (section titles + anchors) held in your working context. Do not show it to the user unless asked.

---

## Step 2 — Extract: Tag Key Passages

Pull excerpts for every claim you intend to make. Assign each a sequential tag `[EN]`.

**What to extract:**
- Specific claims, statistics, findings, or conclusions you will repeat
- Definitions or constraints that shape how other content is interpreted
- Any statement where being wrong would matter

**What to skip:**
- Filler, transitions, boilerplate
- Passages that are purely structural (e.g., "This section covers...")

**Extraction rules:**
- Prefer verbatim quotes; if paraphrasing, prefix with `~`: `~"paraphrase"`
- Keep each excerpt to 1–2 sentences max
- If two sources say the same thing, link both: `Source: a.pdf p.3, b.pdf p.7`
- If sources conflict: `⚠ Conflict: a.pdf p.3 says X; b.pdf p.7 says Y`

---

## Step 3 — Build the Evidence Map

Before writing any output, construct the evidence map. Write it as a fenced block:

```
Evidence Map — [document name(s)] — ingested [YYYY-MM-DD]
[E1] "exact or near-verbatim quote" — Source: filename, p.N
[E2] ~"paraphrase of passage" — Source: filename, §Section > Subsection
[E3] "quote" — Source: a.pdf p.3, b.pdf p.7  (corroborated)
[E4] ⚠ Conflict — a.pdf p.5: "X"; b.pdf p.2: "Y"
```

Rules:
- One entry per distinct claim
- Every entry must have a source anchor
- Do not include passages you will not cite in the output
- Surface conflicts in the map — do not silently pick one side

Show the evidence map to the user before or alongside the output (not hidden).

---

## Step 4 — Produce Cited Output

Write the output (summary, report, analysis, answer) with inline citation tags after every factual claim:

> "The system handles 10,000 requests per second [E1] and supports horizontal scaling via sharding [E2, E3]."

**Rules:**
- Every factual claim carries one or more `[EN]` tags
- Syntheses across multiple passages cite all contributing entries: `[E1, E3]`
- If no source supports a claim → do not make it; write "no source found for this"
- Conflicting sources → surface the conflict inline: "Source A says X [E4a]; Source B says Y [E4b]"
- Opinion, framing, headings, and transitions do not need citation tags

**If the user asks for a specific output format** (bullet list, table, executive summary, etc.): preserve the format and embed `[EN]` tags naturally within it.

---

## Step 5 — Self-Check Before Delivering

Before sending, verify:

- [ ] Every factual claim in the output has at least one `[EN]` tag
- [ ] Every `[EN]` tag resolves to an entry in the evidence map
- [ ] No evidence map entry is unused — remove any that are
- [ ] All conflicts flagged in the map are surfaced in the output

Then deliver: **output first**, **evidence map appended below**.

---

## Decision Rules

| Situation | Action |
|---|---|
| User asks to "summarize" without mentioning citations | Still build the evidence map; include it; explain it ensures accuracy |
| Document has no page numbers or headers | Use `¶N` paragraph numbering |
| User provides a URL instead of a file | Fetch the page, treat headings as section anchors |
| Only one source | Evidence map still required — traceability applies |
| User says "skip the citations" | Acknowledge, but warn that output cannot be verified; proceed if confirmed |

---

## References

- `references/citation-formats.md` — Read when the source type is unusual (slides, spreadsheets, codebases, legal docs) or when the user asks about citation style
