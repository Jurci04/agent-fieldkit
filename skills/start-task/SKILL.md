---
name: start-task
description: Scope a non-trivial coding task, map the relevant behavior, and agree on any material design decisions before implementation.
---

# Starting a Task

After getting the description, plan out the task execution:

1. Locate the relevant files and logic. Use an exploration agent if one is available and delegation is authorized; otherwise search directly.
2. Before proposing implementation, build a compact behavior map from the
   relevant code and docs:
   - State the current behavior, requested outcome, and the boundary of the task.
   - Trace the relevant actors/components, inputs, outputs, state or storage,
     and downstream consumers. Follow one normal path and any material failure,
     retry, ordering, or rollout path that could change the design.
   - Cite the key files/symbols or docs supporting the map. Separate verified
     behavior from inference and unknowns; don't present the ticket or MR claim
     as evidence by itself.
   - Draw a small Mermaid or text flow/sequence/state diagram when multiple
     components, async work, lifecycle transitions, or migrations make the
     behavior easier to understand. Show before → after when useful. Skip
     diagrams for routine, local changes.

   Present the overview/map and any useful diagram in the plan or task handoff
   before implementation, so the user can correct a misunderstanding. Keep the
   investigation scoped to the task; do not create a separate plan/diagram file
   unless asked.
3. Before coding, identify any material design decisions and draft a Design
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

4. Keep implementation minimal, simple, efficient, focused. Reuse existing
   logic and follow existing patterns where they are sound (don't propagate
   bad ones). No speculative abstractions or single-use helpers; prefer
   compact, readable code.
5. Verify with the project's documented test/lint commands before presenting.
6. Provide a compact outcome and behavior overview, the useful diagram/map,
   why the chosen approach fits, the agreed DDR handoff (or why none was
   needed), and assumptions or verification limits.
7. Wait for user to review and start discussion.

When further decisions on implementation come up, immediately ask the user.
