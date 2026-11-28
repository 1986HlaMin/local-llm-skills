# local-llm-skills

Skills for a planner that turns a coding request into small, testable tasks for a local coding model.

Import a skill in OpenMausBot with that folder's SKILL.md URL.

| Skill | Use it to |
| --- | --- |
| [request-to-spec](request-to-spec/SKILL.md) | Turn a request into a short spec and a testable acceptance checklist |
| [local-llm-task-split](local-llm-task-split/SKILL.md) | Split work into atomic tasks and write a short handoff for the local coder |
| [verify-and-retry](verify-and-retry/SKILL.md) | Verify each result with a test, retry twice, then replan |
| [app-test-checklist](app-test-checklist/SKILL.md) | Add "when X then Y" tests: General always, plus Web UI, Backend/API, or CLI as the job needs |

Each skill is a folder with a single `SKILL.md`.
| [coder-output-format](coder-output-format/SKILL.md) | For the local coder: one task, edit only the named function, reply in 3 English lines |
