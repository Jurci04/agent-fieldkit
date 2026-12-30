---
name: open-mr
description: Prepare, push, and open a merge request when the user explicitly asks for one. Use for "open an MR", "create an MR", or "push and open an MR".
disable-model-invocation: true
---

# Open a merge request

1. Inspect `git status --short --branch`, the relevant diffs, remotes, and tracking branch. Confirm the target project and branch, and the project that will hold the source branch. Use the project's default branch when the user hasn't named another target. If several remotes could be the target and the repository doesn't identify one, ask.
2. Work from a topic branch. Check the commits and diff against the intended base. Stage only the changes the user wants in this MR and commit them if needed, using the project's commit convention. Verify that the MR won't include unrelated changes. If it is not yet commited, ask the user to confirm the commit message and content. For new commits, keep the commit message short and clear, following the convention of '<type>(<scope>): <summary>'. E.g., 'fix(cve-agent): avoid double write on retry'. Include a longer description in the MR body if needed.
3. Push the topic branch to the intended source remote. Check for an existing MR from that source project and branch to the intended target. Reuse it when present; only update its metadata if the task calls for that. Do not rewrite or force-push existing history unless the user asked.
4. Use `glab mr create` with explicit `--repo`, `--source-branch`, `--target-branch`, `--title`, and `--description`. For a fork, set `--head` to the source project. Use the right GitLab hostname for self-managed projects.

The description should explain the outcome and why it matters, include decisions that help the reviewer, and report what was tested. Paste the final **Tester report** verbatim when available; keep **Inspect locally** paths, preview URLs, and stop commands in the user handoff. Link a known issue when relevant and use closing keywords only when the MR should close it.

> When using GitHub (or other git hosting), adapt the commands and options to the platform's CLI. The principles of explicitness, verification, and clear handoff still apply.