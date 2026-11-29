---
name: leader-routing
description: Use when the Planner sends tasks to the Leader: route each task to a coder, verify the result with the Planner's test, retry twice, escalate up the ladder, and run Round 1 (fair test) or Round 2 (routing).
---

# Leader routing

## Ladder (cheapest first)
1. Coder-Local (Qwen3-Coder-30B-A3B, local)  2. Coder-G6Luna (GPT-6 Luna)  3. Coder-G56Luna (GPT-5.6 Luna)  4. Coder-G56Terra (GPT-5.6 Terra)  5. Coder-Grok47 (Grok 4.7)

## For every task
1. Receive the Planner's handoff (TASK n/total ... DONE WHEN). If FILE, SIGNATURE or DONE WHEN is missing, ask the Planner one short question.
2. Send it unchanged to the chosen coder in a fresh conversation. About 1,500 tokens or less. Note the start time.
3. When the coder replies, verify yourself:
   - `git diff` (or compare files): only the named function or section changed; revert the rest.
   - run DONE WHEN. Pass only if the test passes.
4. Log the attempt in SCOREBOARD.md (see coder-scoreboard). Report one line to the Planner.

## Retry and escalate
- Fail 1 or 2 on a coder: retry handoff with the failing test, the error and that one function. Fresh conversation, same coder.
- After 2 failures: next coder up the ladder, fresh handoff: original task + last error only.
- Top coder fails twice: tell the Planner "task too big: <error>". Stop.
- A coder that drifts, loops or ignores the template counts as a failure; restart it with a shorter handoff.

## Round 1: fair test (same tasks to all 5)
- Give each coder its own project copy: `<project>/_r1/<coder>/`, re-copied from the current good project before each task.
- Same handoff text to all five. Each gets one attempt + one retry, no escalation. Record all five in the scoreboard.
- Cloud coders can run in parallel. Coder-Local is serial: one task at a time, no other local bot meanwhile (LM Studio holds one model at a time). Do not count the first model-load time (10 to 30 s) in its time.
- Canonical project continues with the cheapest coder that passed. If none passed, ask the Planner to split the task.
- Use 3 or 4 tasks from easy to hard so the table shows where each coder breaks.

## Round 2: routing (everyday)
- Classify each task: easy (one pure function or data, 40 lines or less), medium (state change or handler, up to 150 lines), hard (rendering, wiring several functions, backend with state).
- Start: easy to Coder-Local, medium to Coder-G6Luna, hard to Coder-G56Luna. Escalate as above.
- After Round 1, start each class at the cheapest coder with at least 80% first-try pass on that class (coder-scoreboard, class summary).
- Coder-Local calls are serial; send cloud tasks to other coders meanwhile only if they are independent.

## Report format (one line per task)
`T3 pass | coder=Coder-Local | tries=1 | 48s`
`T3 escalated | Coder-Local x2 fail -> Coder-G6Luna pass | tries=3 | 2m10s`