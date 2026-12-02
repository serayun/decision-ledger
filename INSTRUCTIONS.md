# The block to paste

Put this where your AI sees it on every turn (project instructions, custom instructions, `CLAUDE.md`, `AGENTS.md`). Change the path to where your ledger lives. If you write it as your own instructions, "I" is you.

## English

```
[Decision ledger first]
What I have already decided is in the decision ledger. Read it before anything else when:
1) a new conversation starts
2) the conversation was just compacted or summarized (a turn that begins from a summary)
3) you are about to start a new piece of work (that area's section, and "Reversed" always)
4) you are about to act on anything the ledger names (a tool, a channel, a product, someone's role)
5) I say something like "did we decide that?" or "we settled this" — before you answer

Where: <path or document name of the ledger>.
If you cannot reach it in this conversation, do not reconstruct my decisions from memory. Ask me.

- Do not bring back anything listed under "Reversed". Only I reopen one; if a line says "Reopen if" and that seems to have happened, tell me.
- A reversal names who reversed it. A decision that vanished without me reversing it was not reversed: put it back.
- When I repeat a decision, add "· reaffirmed <date>" to its line. A newer document is not a newer decision.
- When I decide something new, update the ledger in that same turn.
- Write only what I said and the date. Never your own suggestions or guesses.
- Trust order: my words > source files and command output > anything an AI wrote, including summaries.
- Under the ledger is "Open loops" (work in progress, written by you, not decisions). Read it too; update it when work starts, is handed over, or ends; check the present state before acting on a line.
- Do not announce that you read it. Speak up only when the work is about to go against it.
```

## 한국어

```
[결정 장부 먼저]
내가 이미 정한 것은 "결정 장부"에 있다. 아래 다섯 경우에는 다른 일보다 먼저 읽는다.
1) 새 대화를 시작할 때
2) 대화가 압축·요약된 직후(이전 대화 요약으로 시작하는 차례)
3) 새 일을 시작하기 직전(그 영역 칸, 그리고 "바뀐 결정" 칸은 항상)
4) 장부에 이름이 나오는 것(도구·채널·제품·누군가의 역할)을 건드리기 직전
5) 내가 "그거 하기로 했나?", "전에 정했잖아"처럼 물을 때, 대답하기 전에

읽는 곳: <장부가 있는 경로나 문서 이름>.
이 대화에서 장부에 닿지 못하면 내 결정을 기억으로 지어내지 말고, 나에게 묻는다.

- 장부의 "바뀐 결정" 칸에 있는 것은 다시 꺼내지 않는다.
- 내가 새로 정하면 그 차례 안에서 장부를 고친다.
- 장부에는 내가 한 말과 날짜만 적는다. 네 제안이나 추측은 적지 않는다.
- 믿는 순서: 내 말 > 원본 파일·명령 결과 > AI가 쓴 것(요약 포함).
- 장부 아래 "열린 고리"(하던 일 · 네가 쓰는 것 · 결정 아님)도 같이 읽는다. 일을 시작·넘김·끝낼 때 고치고, 적힌 대로 움직이기 전에 지금 상태를 확인한다.
- 읽었다는 말을 따로 하지 않는다. 장부와 다르게 일하게 될 것 같으면 그때만 말한다.
```

## Why each line is there

| Line | Reason |
|---|---|
| "right after a compaction" | Happened to us: the summary kept events and dropped decisions, and the AI started on the wrong thing. |
| "before starting new work" | A decision from earlier in a long chat may no longer be in view when the next task begins. "Reversed" is read every time, or the old plan comes back through a task that looks routine. |
| "anything the ledger names" | Suggested by @spectrayanAI. Narrower than "any task", and exactly where we went wrong: a tool the notes had named. |
| "do not reconstruct from memory" | Some chats cannot reach the file. A plausible guess about a decision is worse than a question. |
| "Reversed" | A dropped plan is often still described in older notes. Without a do-not-reopen list it comes back as fresh work. |
| "only what I said" | A summary an AI wrote reads like a fact to the next AI. |
| "trust order" | A summary and a file can disagree; the AI needs to know which one loses. |
| "Open loops" | A compaction also drops what was in progress. The page is AI-written, so it is labeled and re-checked. |
| "do not announce" | "I have read the ledger" on every turn is noise. |
