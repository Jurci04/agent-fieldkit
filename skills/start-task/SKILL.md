---
name: start-task
description: Scope a non-trivial coding task, map the relevant behavior, and agree on any material design decisions before implementation.
---

# Starting a Task

After getting the description, plan out the task execution:

1. Reuse the task context you already have. Search for missing facts by exact file or symbol. If delegation is authorized and an exploration agent is available, ask for a short summary with file and line references; read the source needed to verify it.
2. Map the current behavior from relevant code and docs. Follow one normal path
   from input to result and any failure, retry, ordering, or rollout path that
   could change the design. Cite key files or docs and distinguish verified
   behavior from claims, inferences, and unknowns.
3. Present the plan to the user before implementation, in this order:
   - **Overview:** Always start with two or three plain-language sentences:
     what happens today, what the user wants to change, and why it matters.
   - **Diagram:** Put a small text or Mermaid diagram immediately after the
     overview when the task spans components, changes data flow or state, or
     depends on ordering or retries. A one-line flow is enough for a linear
     path. Show before and after only if it clarifies the change. Skip the
     diagram for a routine local change.
   - **Plan:** State the scope, the proposed steps, and how you will verify the
     result. Flag any behavior you have not confirmed.

   Keep the plan and diagram in the handoff unless the user asks for a file.
4. Before coding, identify any material design decisions and draft a Design
   Decision Record (DDR) with the user. Follow the project's format when it has one; otherwise use:

   ```markdown
   ### DDR: <decision title>

   **Decision**: <chosen approach>

   **Context**: <problem or constraints that make this decision relevant>

   **Alternatives**: <credible alternatives considered>

   **Rationale**: <why the chosen approach fits>
   ```

   Propose a recommended choice and ask the user to review or adjust it;
   iterate until they agree before implementing. Record only decisions with
   meaningful alternatives or lasting design impact—don't manufacture a DDR
   for routine implementation details. If no DDR is warranted, say so and
   briefly explain why. Include the agreed DDR (or the explicit no-DDR note)
   in the task handoff so `open-mr` can use it.

5. Keep implementation minimal, simple, efficient, focused. Reuse existing
   logic and follow existing patterns where they are sound (don't propagate
   bad ones). No speculative abstractions or single-use helpers; prefer
   compact, readable code.
6. Verify with the project's documented test/lint commands before presenting.
7. In the final handoff, lead with the outcome. Include the diagram if it helps
   explain the delivered behavior, the agreed DDR (or why none was needed), and
   what was verified or remains unknown.
8. Wait for user to review and start discussion.

When further decisions on implementation come up, immediately ask the user.
