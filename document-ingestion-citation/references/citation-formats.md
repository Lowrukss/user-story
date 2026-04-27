# Citation Formats by Source Type

Reference for unusual or non-standard source types. Read only when the default PDF/Markdown/plain-text anchors don't apply.

---

## Standard types (handled in SKILL.md)

| Type | Anchor |
|---|---|
| PDF | `p.N` |
| Markdown | `§ Heading > Subheading` |
| Plain text | `¶N` |
| Multi-file | `[filename] p.N` |

---

## Slides (PowerPoint, Google Slides, Keynote)

Anchor: `slide N` or `slide N — "Slide Title"`

```
[E1] "Revenue grew 40% YoY" — Source: deck.pptx, slide 7 — "FY Results"
```

- If no title on a slide, use slide number only
- Speaker notes count as source material; cite as `slide N (notes)`

---

## Spreadsheets (Excel, CSV, Google Sheets)

Anchor: `Sheet "Name", row N` or `Sheet "Name", cell A1`

```
[E1] "Q3 revenue: $4.2M" — Source: financials.xlsx, Sheet "Summary", row 12
```

- For aggregates/calculations cite the cell range: `Sheet "Data", B2:B48`
- If single-sheet file, omit sheet name

---

## Codebases

Anchor: `filename:line` or `filename:function`

```
[E1] "Rate limit is enforced at 1000 req/min" — Source: api/middleware.py:42
[E2] ~"Auth tokens expire after 24h" — Source: auth/config.go, func TokenTTL
```

- For config values, cite the file and key: `config.yaml, key: rate_limit`
- For comments, cite as `filename:line (comment)`

---

## Legal / Regulatory Documents

Anchor: `§ Article/Section/Clause N` — use the document's own numbering

```
[E1] "Controller must respond within 30 days" — Source: GDPR, Art. 12(3)
[E2] "..." — Source: Contract dated 2024-01-15, §4.2(b)
```

- Preserve the exact section numbering from the source
- For contracts: include the document date to disambiguate versions

---

## Web Pages

Anchor: `URL, §Heading` (use the heading path visible on the page)

```
[E1] "Claude supports up to 200K context tokens" — Source: anthropic.com/claude, §Model Specs > Context Window
```

- If the page has no headings, use `URL, ¶N`
- Note retrieval date if content may change: `(fetched 2025-04-11)`

---

## Transcripts / Interview Notes

Anchor: speaker + timestamp or line number

```
[E1] "We had three outages in Q1" — Source: interview-notes.txt, ¶4 (Sarah Chen)
[E2] "..." — Source: meeting-transcript.txt, 00:14:32, Alex Kim
```

---

## Multi-version / Conflicting Versions of the Same Document

When the user provides multiple versions of the same document:

- Tag each version: `[doc-v1]`, `[doc-v2]`, etc.
- For conflicts: `⚠ Conflict — [doc-v1] §3.1: "X"; [doc-v2] §3.1: "Y"`
- Always cite the version, never just the document name

---

## Citation Style Note

This skill uses functional inline tags `[EN]` for traceability, not academic citation styles (APA, MLA, Chicago). If the user explicitly requests academic-style citations, convert the evidence map entries to the requested format and replace `[EN]` tags with numbered footnotes or author-date references.
