---
name: blast-radius
description: Find what a proposed change could break beyond the diff and verify the assumptions that make it safe. Use for "blast radius", "what could this break", or a change that looks small but touches a shared contract.
disable-model-invocation: true
---

# Blast radius

1. Read the scoped change and identify what callers or operators will observe differently.
2. Name the one or two assumptions that safety depends on. Trace relevant callers and less visible dependencies, such as stored data, wire formats, pinned libraries, feature flags, and retry or rollout ordering.
3. Try to disprove each assumption with the cheapest real check: an existing regression test, a small local probe through the affected entry point, or a check against the exact shipped dependency. Run it and record the result. If you can only verify the claim from source, say so. Mark any assumption you couldn't verify as unproven.
4. Report confirmed risks with a trigger, impact, and source location. Name what you ruled out and give the smallest remaining check, if one is needed.

Keep the review scoped to what the change could break. Don't apply fixes during the review unless asked.
