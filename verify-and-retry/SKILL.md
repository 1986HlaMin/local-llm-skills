---
name: verify-and-retry
description: Use after every reply from the local coder: verify by running a test, send only the error on failure, replan after two failed retries.
---

# Verify and retry

## After each coder reply
1. Look at the diff of the one function it was meant to change. Anything else changed? Revert that part and say so.
2. Run the task's test. Pick the cheapest real check:
   - syntax: `node --check file.js`, or `python -m py_compile file.py`
   - logic: put the rules in a pure function (no DOM) and test it with a small node or python script with assertions you wrote
   - HTML/JS app: run it in a headless browser (Playwright or Puppeteer if installed) and read console errors and the page state; otherwise a jsdom script
3. Mark the task in PLAN.md: pass, fail 1, fail 2.

## On failure
- Send only the retry handoff: failing test, error, the one function. Never the whole file.
- Fail 1 and 2: retry with the error. Fail 3: stop retrying. Split the task into two smaller ones, or write the function yourself (40 lines or less), then continue.
- If the coder drifts, loops or ignores the template: end that conversation and start a fresh one with a shorter handoff.

## Final pass
Run every CHECKLIST item from the spec, plus the domain checklist. Report each item pass or fail with how you checked it. If anything failed, say so first.
