# Agent Fieldkit

Skills, agents, and working rules I use in day to day work. The principle is:

- start with a short explanation of the behavior,
- make the smallest useful change,
- check the result through a real entry point.

| Use | Skill |
| --- | --- |
| Scope a task and record design decisions | [`start-task`](skills/start-task/SKILL.md) |
| Clarify a task with focused questions | [`grill-me`](skills/grill-me/SKILL.md) |
| Trace why a decision was made | [`why`](skills/why/SKILL.md) |
| Review local changes, a branch, or a GitLab merge request | [`mr-review`](skills/mr-review/SKILL.md) |
| Verify what a change could break | [`blast-radius`](skills/blast-radius/SKILL.md) |
| Check whether a measured speedup is real | [`benchmark-checklist`](skills/benchmark-checklist/SKILL.md) |
| Clean up comments in a diff (explicit only) | [`minimal-comments`](skills/minimal-comments/SKILL.md) |
| Push a branch and open a GitLab merge request (explicit only) | [`open-mr`](skills/open-mr/SKILL.md) |

## Why I use it

I want to understand the change before I judge the code. A short overview and a small diagram give me something I can check quickly. From there, I want the smallest change that solves the problem and a focused check that proves it works.

I pick one skill for the task and add another when it answers a different question. Use `grill-me` when the request needs focused questions to clarify intent before implementation. Then use `start-task` to map the behavior and present the plan. For example, on a worker MR, `mr-review` explains what changes for callers, `blast-radius` checks whether a retried job can write twice, and `why` traces the original decision if an old workaround turns out to matter.

## Install what you want

From the repo root, link each skill you want into the shared OpenCode and Codex skill directory. Link the whole folder so the Codex invocation policy travels with it. Copy the folder for a local variant.

```sh
dest="$HOME/.agents/skills"
mkdir -p "$dest"
ln -s "$PWD/skills/why" "$dest/why"
```

Select `minimal-comments` and `open-mr` by name. Other skills can be selected automatically. Local review uses Git alone. GitLab workflows need authenticated `glab` and `jq`.

## Agents

| Role | Use when |
| --- | --- |
| `fetcher` | An independent lookup needs a specific fact with a source. |
| `explore` | A question needs a call flow and relevant symbols. This overrides OpenCode's built-in role of the same name. |
| `researcher` | A decision depends on upstream changes, advisories, or patch provenance. |
| `tester` | A changed behavior needs a check through the public entry point and a text report. |

For OpenCode:

```sh
mkdir -p ~/.config/opencode/agents
ln -s "$PWD/agents/tester.md" ~/.config/opencode/agents/tester.md
```

For codex:

```sh
mkdir -p ~/.codex/agents
ln -s "$PWD/.codex/agents/tester.toml" ~/.codex/agents/tester.toml
```

For a project-only install, use the destination project's `.opencode/agents/` or `.codex/agents/` directory instead

Symlink or merge the [working rules](AGENTS.md) into your existing instructions if you want. Keep both agent formats in sync when changing a role.

See [third-party notices](THIRD_PARTY_NOTICES.md) for upstream sources and licensing.

## Skills I use alongside these

- [Context7's `find-docs`](https://github.com/upstash/context7/tree/master/skills/find-docs) for current library and CLI documentation
- [Ponytail](https://github.com/DietrichGebert/ponytail)
- `interview-the-plan` for a deeper design discussion when installed
- `pyright-review` for targeted Python type checks when installed

and I run [opencode](https://opencode.ai/) harness for anyone interested.
