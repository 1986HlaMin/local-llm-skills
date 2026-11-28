---
name: local-llm-task-split
description: Use when preparing work for the local coder (Qwen3-Coder 30B-A3B, 32k context): split into atomic tasks and write each handoff in the fixed short template.
---

# Split work for the local coder

Why: the model has about 3B active parameters. It writes a clear small function well, but loses track across a long file, forgets earlier fixes, and 32k context overflows after a few rounds.

## Sizing rules
- One task = one function or one file section. At most 150 lines of output. One file.
- Handoff size 1,500 tokens or less. Include only the code the task touches, plus the signatures it calls.
- Nothing left to decide: names, signatures, inputs, outputs and edge cases are given.
- Each task is testable alone. Order: data and constants, pure rules, state changes, input handlers, rendering, wiring.
- New file skeleton first (empty functions with signatures and comments), then fill one function per task.
- Never mix refactor and feature. Never ask for "improve", "make robust", "fix all bugs".
- Fresh conversation per task and per bug. Never rely on the coder remembering earlier turns.
- Give a known-good example of the style when it matters (3 to 6 lines).

## Handoff template (keep fixed, fill in)
TASK <n>/<total>: <title>
FILE: <path> (edit only <function or section>)
GOAL: <one sentence>
SIGNATURE: <exact signature>
INPUT/OUTPUT: <types and meaning>
RULES:
- <exact rule or edge case>
CONTEXT: <only the code it needs, in a code block>
DO NOT: change other functions, rename anything, add libraries, explain.
DONE WHEN: <the exact test, command or assertion>
REPLY: edit the file in place, then at most 3 lines: files changed, test result, blockers. If you cannot edit files, reply with the new function in one code block and nothing else.

## Retry handoff (after a failure)
TASK <n> RETRY <k>/2: <title>
FILE / FUNCTION: <path, name>
FAILED TEST: <test>
ERROR: <message or actual vs expected>
CURRENT FUNCTION: <code block>
FIX ONLY THIS FUNCTION. Same REPLY format.
