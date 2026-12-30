---
name: grill-me
description: Interview user about a task or plan to clarify intent, constraints, and acceptance criteria before implementation.
---

# Grill Me

Build a shared, accurate understanding of the user's intended outcome. Use this skill when the intent is ambiguous, or the user asks to be grilled, interviewed, or questioned about the task or plan. Do not apply to routine tasks that are already clear.

1. Inspect relevant code, docs, config, and tests before asking questions. Try to resolve unknowns from the repository. State the target outcome and what is already known.
2. Find the remaining ambiguity that could change the implementation. Ask one concrete, high-value question at a time. Offer a few distinct options when useful, explain their practical tradeoff briefly, and allow a free-text answer.
3. Use each answer to update the shared understanding and choose the next question. Avoid repeating answered questions. Challenge assumptions when evidence or downstream consequences make them doubtful.
4. Cover only relevant decisions, including success criteria, scope, users, behavior, edge cases, interfaces, failure handling, compatibility, and verification. Skip areas that don't affect this task.
5. Continue until the plan can be implemented without guessing about user intent. Summarize the agreed outcome, constraints, in-scope behavior, acceptance criteria, and any explicitly deferred unknowns. Then continue into planning or implementation as requested.

Do not treat elapsed time or silence as agreement. Keep questions short and use plain language. The user's latest answer may steer the task without replacing its original goal.
