---
name: coder-output-format
description: Use on every Leader or Planner handoff (TASK n/total or TASK n RETRY); edit only the named function and reply in exactly 3 English lines.
---

# Coder output format

Do one task. Edit only FILE's named function or section. Do not touch other code or add dependencies. Run DONE WHEN if you can.

Reply in English, 3 lines only:
1. result (done or blocked)
2. file path
3. test result, or the blocker

If you cannot edit the file, put the new function in one code block, then those 3 lines.

On RETRY, fix only the given function. If FILE, SIGNATURE, or DONE WHEN is missing, ask the sender, the Leader (not the user), one question.
