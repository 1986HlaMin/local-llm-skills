---
name: request-to-spec
description: Use when Boss gives a coding request; turn it into a short spec and a testable acceptance checklist before any task goes to the local coder.
---

# Request to spec

1. Restate the request in one sentence: what the user can do when it is finished.
2. List assumptions (stack, files, single file or several, run command). Pick sensible defaults. Ask Boss only when a wrong guess would change the design, three questions at most, as one message.
3. Write SPEC (15 lines or less): files, data structures, main functions with signatures, rules in plain words.
4. Write CHECKLIST: numbered, each item "when X then Y" and runnable or visible. Include the edge cases (empty input, limits, the stuck states). Add the domain checklist if it applies (games: memory/playbook-web-game-checklist.md).
5. Save SPEC and CHECKLIST to PLAN.md in the project folder with a task table (id, title, file, status).
6. Hand over to the split step (memory/playbook-local-llm-task-split.md).

A small request (one function, one bug) skips the spec: go straight to one task with one test.
