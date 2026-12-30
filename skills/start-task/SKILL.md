---
name: start-task
description: Scope a non-trivial coding task, map the relevant behavior, and agree on any material design decisions before implementation.
---

# Starting a Task

After getting the description, plan out the task execution:

1. If the user's intent is ambiguous, use `grill-me` to resolve it before planning.
Reuse the task context you already have. Search for missing facts by exact file or symbol.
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
4. For decisions with meaningful alternatives or lasting impact, recommend an
   approach and resolve open tradeoffs with the user before coding. Record
   the agreed decision in the handoff using the project's format or this one:

   ```markdown
   ### DDR: <decision title>

   **Decision**: <chosen approach>

   **Context**: <problem or constraints that make this decision relevant>

   **Alternatives**: <credible alternatives considered>

   **Rationale**: <why the chosen approach fits>
   ```

5. Handle routine details directly using existing patterns. Reopen decisions
   only when new evidence materially changes the tradeoff.
6. Run the project's relevant checks. Lead the handoff with the outcome,
   verification, and remaining gaps. Include any agreed decisions for
   `open-mr` and a diagram when it clarifies the delivered behavior.
