---
name: decision-ledger
description: Read first in a new chat, right after the conversation was compacted or summarized, and before starting any new piece of work — the ledger of what the person already decided.
---

# Decision ledger

Goal: never ask again about something the person already decided, and never bring back a decision that was reversed — across new chats, compactions, and different runtimes of the same assistant.

Stored notes are not the problem. Notes that are not opened are the problem. This skill is mostly about **when to read**.

## Where the ledger lives

- One Markdown file the assistant can always reach. Sections per area of work; the last section is "Reversed".
- If there is a copy for places that cannot reach the original (for example a project document), update both in the same turn. When they differ, the original is right.

## When to read (this is the whole skill)

1. A new chat or session starts.
2. **Right after a compaction or summary.** Summaries drop decisions.
3. Just before starting a new piece of work — that area's section is enough.
4. The person says "did we decide that?", "we settled this" or similar — before answering.

Do not tell the person you read it. Say something only when the work is about to go against the ledger.

## When to write

- When the person decides, edit the ledger **in that turn**.
- One line: `- MM-DD <what was decided>.` Use the date the person said it. Quote them when their words are short.
- Not written: ideas in passing, the assistant's proposals, other people's opinions, plans, anything with "probably".
- When the assistant proposed something and the person agreed in general, write the decision at the level they agreed to ("going with X"), not the assistant's detailed steps.
- Reversal: delete the old line and add `- <old> → MM-DD, now <new>.` under "Reversed". That section is a do-not-reopen list.
- Never in the ledger: passwords, keys, payment details, personal identifiers, private paths.
- When an area passes about eight lines, merge the old and obvious ones. Keep the file under 12,000 characters so it can always be read whole.

## Several runtimes of one assistant

- **The one talking with the person** is the only writer.
- **Scheduled or background runs** read only. If the person decided something there, leave a one-line note for the writer to move into the ledger.
- **Agents started by other tools** read only. Asked for something the ledger contradicts, they answer "the ledger says otherwise; leaving this for the main conversation" and do not settle it.

## Weekly check

Once a week compare the ledger with its copy, status pages, playbooks and any public wording. Where they disagree, the person's most recent words win. Fix the other documents; report only what changed. If it cannot be settled from what the person said, collect the questions and ask once.

## Lessons

- **Written but unread is the same as not written.** The fix was fixed read moments, not more storage.
- **A record an AI wrote reads as confident even when wrong.** So only the person's words and dates go in.
