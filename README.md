# Agent Fieldkit

Portable skills, agents, and working rules for efficient I use daily. The skills are mostly aimed at doing the minimal efficient implementation of a problem, trying to catch any potential issues LLMs do when coding. I like to get everything visualized first, and that is what I try to aim at in the skills (see [`start-task`](skills/start-task/SKILL.md) or [`mr-review`](skills/mr-review/SKILL.md)).

| Use | Skill |
| --- | --- |
| Scope a task and record design decisions | [`start-task`](skills/start-task/SKILL.md) |
| Trace why a decision was made | [`why`](skills/why/SKILL.md) |
| Review a GitLab merge request (using glab, swap for gh if you use that) | [`mr-review`](skills/mr-review/SKILL.md) |
| Verify what a change could break | [`blast-radius`](skills/blast-radius/SKILL.md) |
| Check whether a measured speedup is real | [`benchmark-checklist`](skills/benchmark-checklist/SKILL.md) |
| Clean up comments in a diff | [`minimal-comments`](skills/minimal-comments/SKILL.md) |
| Push a branch and open a merge request (again, swap for gh if you use that) | [`open-mr`](skills/open-mr/SKILL.md) |

## Why I use it

I want to understand the change before I judge the code. A short overview and a small diagram give me something I can check quickly. From there, I want the smallest change that solves the problem and a focused check that proves it works.

I pick one skill for the task and add another when it answers a different question. For example, on a worker MR, `mr-review` explains what changes for callers, `blast-radius` checks whether a retried job can write twice, and `why` traces the original decision if an old workaround turns out to matter.

## Install what you want

From a clone at a stable path, you can symlink individual skill directories, or copy the skills you want to use in the applicable directories for your harness, for example for OpenCode and Codex read `~/.agents/skills`, Claude Code reads `~/.claude/skills`...

```sh
dest="$HOME/.agents/skills"
mkdir -p "$dest"
ln -s "$PWD/skills/why" "$dest/why"
```

## Some notes

Run that from the repo root and repeat for the skills you want. If an identically named skill is already installed, choose one copy. The GitLab skills use an authenticated `glab` CLI, and for GitHub you might want to checkout the `gh` CLI/

A symlink follows edits in the checkout. Copy a skill when you want to maintain a local variant. For an OpenCode-only install, `~/.config/opencode/skills/` works too.

The [agents](agents/) use OpenCode V2 configuration. Link the `.md` files you want into your harness. They inherit your model selection and set the models u wish to use.

For example, install [`tester`](agents/tester.md) to exercise completed changes through a real browser, CLI, or other public entry point using disposable local state:

```sh
mkdir -p ~/.config/opencode/agents
ln -s "$PWD/agents/tester.md" ~/.config/opencode/agents/tester.md
```

Merge the shared [working rules](AGENTS.md) into your harness's existing instructions, or link them if you want these rules as your baseline.

See [third-party notices](THIRD_PARTY_NOTICES.md) for upstream sources and licensing.

## Skills I use alongside these

- [Context7's `find-docs`](https://github.com/upstash/context7/tree/master/skills/find-docs) for current library and CLI documentation. Get it directly from Context7
- [Ponytail](https://github.com/DietrichGebert/ponytail)

and I run [opencode](https://opencode.ai/) harness
