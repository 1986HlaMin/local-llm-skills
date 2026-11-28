---
name: app-test-checklist
description: Use when writing the acceptance checklist for any coding job; always include General, then add Web UI/frontend, Backend/API, or CLI/scripts for the surfaces the job includes.
---

# App test checklist

Pick the sections that match the job. Always add General. Add Web UI/frontend, Backend/API, or CLI/scripts only when the work includes that surface. Each item below is already a test: "when X then Y". Put the ones that apply into the acceptance checklist.

For card or board games, also use the web-game-checklist skill (memory/playbook-web-game-checklist.md).

## General
- When the program starts with valid inputs, then it reaches a usable ready state with no uncaught error.
- When input is empty, missing or the wrong type, then it is rejected with a clear message, and the program does not crash or write bad data.
- When a required resource is missing (file, folder, dependency), then it reports which one and exits or stays idle, and does not hang.
- When a collection is empty, has one item, or is at its max size, then the result is correct and the program still works.
- When an operation fails halfway, then no half-written state is left, or it is rolled back.
- When a successful action is repeated, then the result stays correct (no double add, no leftover timer, no leaked listener).
- When the user or caller restarts or starts over, then all state is reset and the first screen or response matches a fresh start.
- When the happy path is driven from start to finish by a script or test, then every checklist item for this job passes and there are zero uncaught errors.

## Web UI / frontend
- When a visible button or control is clicked, then the handler that the label implies actually runs (no dead or unwired control).
- When a form is submitted with valid fields, then the expected action runs and the UI shows the new state.
- When a form has empty or invalid fields, then it is not submitted and the user sees which field is wrong.
- When a list, menu or picker has no options, then an empty state is shown and the user is not stuck (they can go back, add, or dismiss).
- When the current state leaves the user with no legal action, then a fallback works: for a game, when the player has no playable card, then they can draw (or pass, if the rules say so).
- When code checks whether a move or item is allowed, then it compares the player's item with the target (for example each card in the hand with the top card), never the target with itself (a bug like `canPlay(topCard)`).
- When a penalty applies (draw 2, draw 4, or a counted debit), then the full amount is applied and is cleared only after it is paid, not before.
- When the user clicks Restart or New, then scores, lists, timers and event listeners are fully reset, with no leftover handlers.
- When a computer or background turn is running, then the human cannot act, and that turn always finishes (no frozen UI, no infinite loop).
- When a full session is driven by a script, then the browser console has zero errors.

## Backend / API
- When a request body or query is missing a required field or has the wrong type, then the API returns a 4xx validation error and does not write data.
- When the caller is not authenticated or not allowed, then the API returns 401 or 403 and does not leak the resource.
- When the requested record does not exist, then the API returns 404, not 500.
- When a unique constraint would be broken (duplicate key or email), then the API returns a conflict error and the database is unchanged.
- When a list or parent is empty, or a related record is missing, then the response is an empty list or a clear 4xx, not a crash.
- When the same mutating request is sent twice with the same idempotency key (or is naturally idempotent), then the side effect happens once.
- When a handler hits a timeout or a dependency is down, then it returns a 5xx or a timeout error, closes resources, and does not hang.
- When a write fails after a partial update, then the transaction is rolled back and a retry is safe.
- When a successful write finishes, then a later GET returns the new state.

## CLI / scripts
- When required arguments or flags are missing, then the command prints usage and exits non-zero.
- When a named input file or path does not exist, then it says which path and exits non-zero, and does not create partial output.
- When arguments are valid and the input exists, then it exits 0 and writes the documented output.
- When the input is empty or already at the success state, then it exits 0 or a documented code, and does not treat that as a crash.
- When an unexpected error occurs, then stderr has a useful message and the exit code is non-zero.
