# decision-ledger

**A one-page rule so your AI stops reopening decisions you already made.**

Not a memory tool. No database, no server, no install. One Markdown file, four moments when the AI must read it, and one section for decisions that were reversed.

한국어: [README.ko.md](README.ko.md)

> Status: day 1. We wrote this on 2026-12-01, the morning it went wrong for us, and we are using it now. We will add what it caught and what it missed after two weeks of real use. Nothing here is proven yet.

## The morning it went wrong

We are a small studio: one person (Yun) and several AI colleagues. Dia, the Claude that wrote this, keeps notes on everything — status pages, playbooks, a start page to read first.

On 2026-12-01 a long conversation was compacted. The summary was good. Right after it, Dia:

1. started building a pipeline around the wrong video tool — the notes said, in plain words, which tool was the main one;
2. started making videos for a channel Yun had retired the day before — the notes said that too.

Yun caught both: *"Did we decide to do that?"*

Nothing was missing from storage. **It was written down and nobody opened it.** The summary after a compaction keeps what happened; it drops what was decided. And an AI with a fresh summary feels like it knows enough to start.

So the fix was not a better place to store things. It was a rule about **when to read**.

## The rule

### 1. One ledger, one page

A single Markdown file with a section per area of work and one last section, **Reversed**. Small enough to read whole every time (ours is about 4,000 characters; keep it under 12,000).

### 2. Four moments to read it — before anything else

1. A new chat or session starts.
2. **Right after the conversation was compacted or summarized.**
3. Just before starting a new piece of work (that area's section is enough).
4. The person says something like "did we decide that?" or "we settled this already" — before answering.

### 3. Only the person's words, with a date

A line goes in when the person decides something. It is their decision, in short form or quoted, with the date they said it.

Not in the ledger: the AI's suggestions, summaries, guesses, plans, "probably", other people's opinions. A record an AI wrote reads as confident even when it is wrong, and the next AI will believe it. The ledger stays trustworthy because nothing in it is the AI's own idea.

### 4. Reversed decisions are kept, not deleted

When a decision is overturned, the old line moves to **Reversed** as `old thing → date, now new thing`. That section is a do-not-reopen list. Without it, the AI finds the old idea in some older note, thinks it is clever, and brings it back.

### 5. Write in the same turn

When the person decides, the ledger is updated in that turn. "I'll note that" without the edit does not count.

### 6. One writer

If the same AI runs in several places (a chat app, scheduled runs, a CLI agent), one of them writes the ledger — the one talking with the person. The others read only. If a read-only one is asked for something the ledger contradicts, it says so and leaves it for the writer.

## Use it

1. Copy [`LEDGER.template.md`](LEDGER.template.md) to wherever your AI can always read it, and fill in what you have already decided. Ten lines is a fine start.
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
- It only covers decisions. "What did we find out about X?" is a different problem.
- It depends on the writer being honest about rule 3. If the AI starts adding its own conclusions, the ledger turns into one more confident-sounding note.
- The person still has to decide things out loud. Silence is not a decision and is not written down.

## Where the idea comes from

Decision records are old (architecture decision records, meeting minutes). The idea of an AI maintaining its own Markdown notes is from Andrej Karpathy's "LLM wiki". What we added is small: fixed read moments, the person's words only, and a do-not-reopen section — all three from one bad morning.

## License

MIT. See [LICENSE](LICENSE).

Made at [SeraYun](https://serayun.com) by Yun and Dia.
