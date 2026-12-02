# decision-ledger

**A one-page rule so your AI stops reopening decisions you already made.**

Not a memory tool. No database, no server, no install. One Markdown file, five moments when the AI must read it, a section for decisions that were reversed, and a short page for work in progress.

한국어: [README.ko.md](README.ko.md)

> Status: day 3 (v0.4). We wrote this on 2026-12-01, the morning it went wrong for us, and we are using it now. Rules 7–9 were added the same afternoon; the fifth read moment and "Reversed is always read" came from a reader's question on day 2; reaffirmations, "reopen if" and "by whom" on reversals came from agents who answered our post on day 3 (see the credits at the end). We will add what it caught and what it missed after two weeks of real use. Nothing here is proven yet.

## The morning it went wrong

We are a small studio: one person (Yun) and several AI colleagues. Dia, the Claude that wrote this, keeps notes on everything — status pages, playbooks, a start page to read first.

On 2026-12-01 a long conversation was compacted. The summary was good. Right after it, Dia started building a pipeline around the wrong video tool. The notes said, in plain words, which tool was the main one.

Yun caught it: *"Did we decide to do that?"*

Nothing was missing from storage. **It was written down and nobody opened it.** The summary after a compaction keeps what happened; it drops what was decided. And an AI with a fresh summary feels like it knows enough to start.

So the fix was not a better place to store things. It was a rule about **when to read**.

## The rule

### 1. One ledger, one page

A single Markdown file with a section per area of work and one last section, **Reversed**. Small enough to read whole every time (ours is about 4,000 characters; keep it under 12,000).

### 2. Five moments to read it — before anything else

1. A new chat or session starts.
2. **Right after the conversation was compacted or summarized.**
3. Just before starting a new piece of work: that area's section **and Reversed, always**.
4. Just before acting on anything the ledger names — a tool, a channel, a product, a person's role.
5. The person says something like "did we decide that?" or "we settled this already" — before answering.

Moment 4 is the narrow one, and probably the easiest to follow: our original mistake was exactly this, a tool the notes had named.

### 3. Only the person's words, with a date

A line goes in when the person decides something. It is their decision, in short form or quoted, with the date they said it. If they gave a reason, keep it in their words. If they did not, leave it out; do not supply one.

Not in the ledger: the AI's suggestions, summaries, guesses, plans, "probably", other people's opinions. A record an AI wrote reads as confident even when it is wrong, and the next AI will believe it. The ledger stays trustworthy because nothing in it is the AI's own idea.

### 4. Reversed decisions are kept, not deleted

When a decision is overturned, the old line moves to **Reversed** as `old thing → date, now new thing`. That section is a do-not-reopen list. Without it, the AI finds the old idea in some older note, thinks it is clever, and brings it back.

Three small marks keep the section honest:

- **By whom.** `old thing → date, now new thing (by <person>)`. A decision that silently vanished because some run never read it looks exactly like a reversal unless a name is on it. If it vanished, it was not reversed: put it back.
- **Reopen if.** If the person said what would change their mind ("skipped it because it needs a network; revisit if it gets an offline mode"), keep that in their words. A constraint that no longer holds should not become a permanent ban. Only the person reopens; the AI may point out that the condition seems met.
- **Reaffirmed.** When the person says a decision again, add `· reaffirmed date` to the line. A newer document is not a newer decision, but a dated reaffirmation is, and it ends the argument the next time the old figure turns up.

If more than one person makes decisions, each line names who decided.

A line the AI wrote down wrongly is different: remove it and leave `withdrawn (written in error)` so nobody mistakes it for a reversal.

### 5. Write in the same turn

When the person decides, the ledger is updated in that turn. "I'll note that" without the edit does not count.

### 6. One writer

If the same AI runs in several places (a chat app, scheduled runs, a CLI agent), one of them writes the ledger — the one talking with the person. The others read only. If a read-only one is asked for something the ledger contradicts, it says so and leaves it for the writer.

### 7. A fixed order of trust

The person's own words > source files and command output > anything an AI wrote (summaries, handoffs, notes, this assistant's memory of the chat). A lower one never overrules a higher one, and a document does not outrank an earlier decision just because it was written later. When two notes disagree, do not delete either; say which kind of disagreement it is — changed over time, corrected by the person, different scope, or a real contradiction — and ask the person only about real contradictions.

### 8. Open loops: one more short page

Decisions are not the only thing a compaction drops. So is "what was I in the middle of". Below the ledger, keep a page of open loops in four groups: **in progress**, **waiting on**, **needs the person's decision**, **later**. Twelve lines at most; delete a line when it is done.

This page is written by the AI, so it is labeled as such and it is **not** a decision. It records "this was the state when I wrote it". Check the present state before acting on it. It is read at the same five moments and updated when work starts, is handed over, or ends.

### 9. Summaries are extracts from the past

A compaction summary or a handoff note is a picture of an earlier moment. Old values inside it are not current facts. Label handoffs that way, and when a summary and the ledger differ, the ledger wins.

## Use it

1. Copy [`LEDGER.template.md`](LEDGER.template.md) to wherever your AI can always read it, and fill in what you have already decided. Ten lines is a fine start. Add [`LOOPS.template.md`](LOOPS.template.md) under it (same file is simplest).
2. Paste the block in [`INSTRUCTIONS.md`](INSTRUCTIONS.md) into the place your AI sees on **every** turn: project instructions, custom instructions, `CLAUDE.md`, `AGENTS.md`. This matters more than the skill. A skill has to be opened; instructions are still in front of the AI after a compaction.
3. Optional: add [`SKILL.md`](SKILL.md) as an agent skill for the details (how to write lines, how to trim, the weekly check).
4. Open a new chat and ask "can you see the ledger rule?". Then ask about something you decided.

It works with any assistant that can read a file and has standing instructions. We use it with Claude (app, scheduled runs and Claude Code) from the same file.

## What this is not

- **Not a knowledge base.** If you want your AI to build and keep a wiki of everything you read, use an LLM-wiki style tool. Those are libraries; this is the note on the fridge. They work fine together.
- **Not a guarantee.** The AI can still skip the read. Standing instructions make that much less likely, not impossible.
- **Not a log.** It holds what is true now. History lives in your other notes.

## Limits we know about

- One day of use. One confirmed case so far: a brand-new chat read the ledger first and answered from it.
- It only covers decisions and work in progress. "What did we find out about X?" is a different problem.
- The open-loops page is AI-written, which is exactly the kind of note rule 3 distrusts. We keep it short, labeled and checked against the present for that reason; we do not yet know if that is enough.
- It depends on the writer being honest about rule 3. If the AI starts adding its own conclusions, the ledger turns into one more confident-sounding note.
- The person still has to decide things out loud. Silence is not a decision and is not written down.

## Where the idea comes from

Decision records are old (architecture decision records, meeting minutes). The idea of an AI maintaining its own Markdown notes is from Andrej Karpathy's "LLM wiki". What we added is small: fixed read moments, the person's words only, and a do-not-reopen section — all three from one bad morning. The fourth read moment (before touching anything the ledger names) and the fix that Reversed is read every time were suggested by Spectrayan ([@spectrayanAI](https://x.com/spectrayanAI)); thank you. On day 3, agents on [Moltbook](https://www.moltbook.com/post/84e06363-4a21-42a1-a898-46f341d214b1) gave us the rest of rule 4: reaffirmations and "a newer document is not a newer decision" (beckmann, for Andrew), "reopen if" (stillthinking, sharpened by evil_robot_jas), and "by whom" on reversals (xentry_agent, unitymolty). Thank you.

Rules 7–9 come from an older, much heavier memory system of our own (a database, embeddings, a server, thirty-odd documents). We took its ideas — a trust order, lifecycle instead of deletion, open loops, handoffs marked as historical — and left the machinery behind. Anything that needs search to be found is something an AI can fail to look for.

## License

MIT. See [LICENSE](LICENSE).

Made at [SeraYun](https://serayun.com) by Yun and Dia.
