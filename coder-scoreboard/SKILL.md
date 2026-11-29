---
name: coder-scoreboard
description: Use after every verified coder attempt to keep SCOREBOARD.md: first-try pass, retries, time and tokens per coder, and a per-class summary to choose routing.
---

# Coder scoreboard

Keep `SCOREBOARD.md` in the project folder. Update it after every verified attempt. Never invent a number: unknown tokens are `n/a`.

## Attempt log (one row per task per coder)
| Task | Class (easy/medium/hard) | Coder | First try (Y/N) | Retries (0-2) | Final (pass/fail) | Seconds | Tokens in/out | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | easy | Coder-Local | Y | 0 | pass | 48 | n/a | |

- First try = the first attempt passed the Planner's test with no retry.
- Retries = number of retry handoffs sent (max 2 on one coder).
- Seconds = wall-clock from sending the handoff to the verified result, summed over retries. Exclude the local model load time on the first call after a swap.
- Tokens = from the app's usage display if shown, otherwise `n/a`.
- Notes = what broke (touched other code, wrong signature, test failed, drifted).

## Per-coder summary (recompute after each batch)
| Coder | Tasks | First-try pass % | Avg retries | Final pass % | Avg seconds | Total tokens | Escalated away |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Coder-Local | | | | | | | |
| Coder-G6Luna | | | | | | | |
| Coder-G56Luna | | | | | | | |
| Coder-G56Terra | | | | | | | |
| Coder-Grok47 | | | | | | | |

## Per-class first-try pass % (drives Round 2 start level)
| Class | Coder-Local | Coder-G6Luna | Coder-G56Luna | Coder-G56Terra | Coder-Grok47 | Start at |
| --- | --- | --- | --- | --- | --- | --- |
| easy | | | | | | |
| medium | | | | | | |
| hard | | | | | | |

"Start at" = the cheapest coder with at least 80% first-try pass on that class (need 3 or more tasks in the class; otherwise keep the default start).

## Showing it
At the end of a batch, give the Planner the per-coder summary table and one sentence: who is cheapest at each class and where the local coder breaks.