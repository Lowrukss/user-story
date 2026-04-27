---
name: formater-maili
description: |
  Use this skill when the user wants to write, draft, format, or polish any written communication.
  Trigger when the user says "write an email", "draft a message", "Slack message", "compose a reply",
  "formal letter", "write to [person/institution]", "help me respond to", "pismo do",
  "napisz maila", "sformatuj wiadomość", "odpowiedz na", "wiadomość na Slacka".
  Also trigger when the user pastes text and asks to "rewrite", "make it more formal/casual",
  "fix the tone", or "clean this up".
---

## Dependencies

None required — this skill uses only Claude's built-in tools.

## When to Use This Skill

- "Write an email to the client about the delay"
- "Draft a Slack message to the team about Friday's demo"
- "Napisz pismo do ZUS w sprawie zaświadczenia"
- "Help me respond to this — make it more professional"
- "Rewrite this in a casual tone for Slack"

## Approach

**Goal:** Produce a message that matches the audience, channel, and intent — ready to send with minimal editing.

**Decision rules:**

- If the user specifies a recipient type or institution → select the matching tone reference
- If the user says "formal", "official", or names a government/corporate institution → read `references/formal.md`
- If the user says "casual", "Slack", "team chat", or the recipient is a close colleague → read `references/casual.md`
- If the user says "professional" or the recipient is a client, partner, or external contact → read `references/professional.md`
- If the user says "institutional", "urzędowy", or names a public body (ZUS, PCPR, urząd, ministerstwo) → read `references/institutional.md`
- If the tone is unclear → ask the user: "Who is this for and what channel?" before drafting
- If the user provides an existing message to rewrite → preserve the core content, apply the selected tone

**What to always do:**

- Ask for missing context before drafting: recipient, purpose, any key points to include
- Write in the same language the user uses (Polish if they write in Polish, English if English)
- Keep messages concise — default to the shortest version that conveys the full meaning
- End with a clear call to action or next step when appropriate
- Present the draft in a copy-friendly format (no markdown formatting artifacts)

**What to never do:**

- Add filler phrases ("I hope this email finds you well", "Na wstępie pragnę...") unless the tone guide specifically calls for them
- Change the user's intent or add information they didn't provide
- Over-format with bullets/headers when a plain paragraph is more natural for the channel
- Mix tones — if the user wants casual, don't slip into formal mid-message

## References

- `references/formal.md` — Read when the user needs a professional business email (clients, partners, management)
- `references/casual.md` — Read when writing for Slack, team chat, or close colleagues
- `references/professional.md` — Read when the tone should be polished but warm (external contacts, cross-team communication)
- `references/institutional.md` — Read when addressing government bodies, public institutions, or writing official correspondence (pisma urzędowe)
