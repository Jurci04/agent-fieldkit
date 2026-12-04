---
name: minimal-comments
description: Clean up redundant comments and clearly dead commented-out code in a named file or diff. Use when asked for a comment cleanup pass.
disable-model-invocation: true
---

# Minimal comments

Use the requested files or diff. If no scope is given, review the current staged and unstaged changes; if there are none, ask what to review.

1. Read each comment next to the code it describes. Remove narration, decorative banners, and clearly abandoned commented-out code. Preserve examples and snippets meant for readers.
2. Keep public API contracts, required notices and tool directives, and explanations of real constraints that the code cannot convey. Shorten a useful comment only if it keeps the reason and necessary context. If the reason is unclear, verify it from nearby code, specs, or history before deciding.
3. Flag unclear code where a better name, type, or structure could replace a comment. Leave application logic and lint suppressions in place.
4. Review the final diff for comment-only changes and report what was removed and any follow-up worth doing.
