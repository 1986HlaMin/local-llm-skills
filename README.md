# local-llm-skills

Skills for a coding team: a Planner turns a request into small, testable tasks, a Leader routes them to coders (a local model and cloud models) and verifies the results.

Import a skill in OpenMausBot with that folder's SKILL.md URL.

| Skill | Bot | Use it to |
| --- | --- | --- |
| [request-to-spec](request-to-spec/SKILL.md) | Planner | Turn a request into a short spec and a testable acceptance checklist |
| [local-llm-task-split](local-llm-task-split/SKILL.md) | Planner | Split work into atomic tasks and write a short handoff for the coders |
| [verify-and-retry](verify-and-retry/SKILL.md) | Planner | Verify each result with a test, retry twice, then replan (Planner final pass) |
| [app-test-checklist](app-test-checklist/SKILL.md) | Planner | Add "when X then Y" tests: General always, plus Web UI, Backend/API, or CLI as the job needs |
| [leader-routing](leader-routing/SKILL.md) | Leader | Route tasks to coders, verify, retry twice, escalate up the ladder, Round 1 fair test and Round 2 routing |
| [coder-scoreboard](coder-scoreboard/SKILL.md) | Leader | Keep a scoreboard: first-try pass, retries, time and tokens per coder |
| [coder-output-format](coder-output-format/SKILL.md) | every Coder | One task, edit only the named function, reply in 3 English lines |

Each skill is a folder with a single `SKILL.md`.