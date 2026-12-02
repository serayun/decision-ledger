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
3. Just before starting a new piece of work — that area's section, and "Reversed" every time.
4. Just before acting on anything the ledger names: a tool, a channel, a product, someone's role.
5. The person says "did we decide that?", "we settled this" or similar — before answering.

Do not tell the person you read it. Say something only when the work is about to go against the ledger.

## When to write

- When the person decides, edit the ledger **in that turn**.
- One line: `- MM-DD <what was decided>.` Use the date the person said it. Quote them when their words are short.
- Not written: ideas in passing, the assistant's proposals, other people's opinions, plans, anything with "probably".
- When the assistant proposed something and the person agreed in general, write the decision at the level they agreed to ("going with X"), not the assistant's detailed steps.
- If the person gave a reason, keep it in their words. If not, leave it out.
- When the person says the same decision again, add ` · reaffirmed MM-DD` to its line. A newer document is not a newer decision; a dated reaffirmation is.
- If more than one person makes decisions, each line names who decided.
- Reversal: delete the old line and add `- <old> → MM-DD, now <new> (by <person>).` under "Reversed". That section is a do-not-reopen list. If the person said what would make them reconsider, add `Reopen if: <their words>.` Only the person reopens; the assistant may point out that the condition seems met.
- A decision that disappeared without the person reversing it (a run that never read the line) is not a reversal. Put it back.
- A line the assistant wrote wrongly: remove it and leave `withdrawn (written in error)`, so it is not read as a reversal.
- Never in the ledger: passwords, keys, payment details, personal identifiers, private paths.
- When an area passes about eight lines, merge the old and obvious ones. Keep the file under 12,000 characters so it can always be read whole.

## Trust order

The person's words > source files and command output > anything an AI wrote (summaries, handoffs, notes). A document written later — a guide, a draft, a summary — does not outrank an earlier decision just by being newer. When two records disagree, delete neither; name the kind — changed over time, corrected by the person, different scope, real contradiction — and ask the person only about real contradictions. A summary or handoff is an extract from the past; when it differs from the ledger, the ledger wins.

## Open loops

Under the ledger, one short page in four groups: in progress / waiting on / needs the person's decision / later.

- Written by the assistant and labeled so. It is not a decision and never moves into the ledger by itself.
- A line means "this was the state when written". Check the present state before acting on it.
- Read at the same five moments. Update when work starts, is handed over, or ends. Twelve lines at most; delete finished lines.

## Several runtimes of one assistant

- **The one talking with the person** is the only writer.
- **Scheduled or background runs** read only. If the person decided something there, leave a one-line note for the writer to move into the ledger.
- **Agents started by other tools** read only. Asked for something the ledger contradicts, they answer "the ledger says otherwise; leaving this for the main conversation" and do not settle it.

## Weekly check

Once a week compare the ledger with its copy, status pages, playbooks and any public wording. Where they disagree, the person's most recent words win. Fix the other documents; report only what changed. If it cannot be settled from what the person said, collect the questions and ask once.

## Lessons

- **Written but unread is the same as not written.** The fix was fixed read moments, not more storage.
- **A record an AI wrote reads as confident even when wrong.** So only the person's words and dates go in.
