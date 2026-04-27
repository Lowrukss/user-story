---
name: meeting-summarize
description: |
  Use this skill to summarize meeting notes into a structured .md file.
  Trigger when the user says "summarize these meeting notes", "turn this into meeting notes",
  "create a meeting summary", "format my meeting notes", "write up the meeting",
  "extract action items from meeting", or pastes raw meeting notes and asks for a summary.
  Also trigger when the user shares a block of text that looks like meeting notes or a transcript.
---

## Dependencies
- None required — this skill uses only Claude's built-in tools and the Write tool to produce a `.md` file.

---

## Fixed Pipeline

Always produce the output as a `.md` file using the Write tool, saved to the current working directory as `meeting-summary-YYYY-MM-DD.md` (use today's date, or the meeting date if mentioned in the notes. If there was specifc name for this meeting, include it in a file nmae). Deviate from this structure only if the user explicitly requests a different format. 

---

## Output Structure

Produce the summary in exactly this order:

### 1. Attendees

List every person mentioned in the notes as being present. For each person:
- Full name (as written in the notes)
- Position / title — only if mentioned
- Responsibilities / role in this Project or meeting  — only if mentioned

Format as a bullet list:
```
- **Name Surname** — Position (if known) — Responsible for: X (if mentioned)
```
If no attendee details beyond names are given, list names only. Do not invent or infer positions.

---

### 2. Meeting Overview

One short paragraph (2–4 sentences) describing:
- What the meeting was about
- Its main purpose or goal

---

### 3. Discussion & Outcomes

A structured prose or bullet summary covering:
- Key topics discussed
- Decisions made or conclusions reached
- Anything formally agreed upon or established

Group by topic if there are multiple distinct threads. Keep it factual — summarize what happened, not your interpretation of it.

---

### 4. Action Items

A numbered list of concrete tasks to be done after the meeting:
```
1. [Task description] — **Owner: Name** (if assigned) — **Due: date** (if mentioned)
```
If no owner or deadline was mentioned, omit those fields. Do not invent owners or deadlines.

---

### 5. Post-Meeting Tasks

Any other follow-ups, reminders, or next steps that are not direct action items — e.g., scheduling a follow-up meeting, sharing materials, waiting on external input. Use the same format as Action Items.

If there are no post-meeting tasks, omit this section entirely.

---

## Handling Ambiguity

- **Missing info** — Never invent names, positions, dates, or owners. If something is unclear, flag it with `[unclear]` inline.
- **Unstructured notes** — If the notes are very freeform or stream-of-consciousness, do your best to extract signal. Note at the top of the file: `> Note: source notes were unstructured; some details may be approximate.`
- **Multiple meetings in one paste** — Ask the user to confirm before splitting into separate files.

---

## Example Trigger Prompts

✅ "Here are my notes from today's standup, can you summarize them?"
✅ "Summarize these meeting notes into a structured doc"
✅ "Turn this transcript into a meeting summary"
✅ "Extract the action items from this meeting"
❌ "What is a good meeting structure?" (just answer directly, no skill needed)
