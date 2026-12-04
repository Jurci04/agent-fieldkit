---
name: mr-review
description: Review a GitLab merge request for correctness, security, maintainability, and deployment impact. Use when given a GitLab MR URL or project and IID.
---

# Review a GitLab merge request end-to-end

Review only; do not edit or post comments unless asked. Start with the diff, then trace changed behavior through relevant callers, helpers, tests, CI, deployments, and docs—far enough to establish real effects, trust boundaries, and architectural direction, without auditing unrelated code.

## Input

Use the MR URL or the GitLab host, project path, and MR IID. On self-managed GitLab, authenticate `glab` against that host and pass it explicitly with `glab api --hostname`.

## Token budget

You have a strict token budget. Every tool call costs tokens. Prioritize:

- Reading the diff and MR description (essential)
- Checking relevant callers, specs, metadata, patches, CI/deployments, and docs (high value)
- Bot comments (medium value — only if they exist)
- Conflict checking, external upstream verification (only when warranted)

Write the raw diff to a temporary file and read only the hunks you need.

Do NOT pretty-print JSON with `python3 -m json.tool`. Use `jq` with targeted selectors to extract only the fields you need.

When searching for evidence, include the exact commit SHA, CVE ID, or package version. Filter by site when you know the source.

## Process

### 1. Gather context

Run these in parallel:

```bash
diff_file=$(mktemp)
glab mr diff <iid> --repo <project> --raw > "$diff_file"
```

```bash
# MR description and labels
glab mr view <iid> --repo <project>
```

```bash
# Bot/human comments — extract only non-system notes with body text
glab api "projects/$(echo '<project>' | sed 's|/|%2F|g')/merge_requests/<iid>/notes?per_page=100&sort=asc" \
  | jq -r '[.[] | select(.system != true and (.body | length) > 10)] | .[] | "--- \(.author.username) ---\n\(.body)\n"'
```

**Important**: `glab mr diff --raw` gives the actual unified diff — do NOT use the `/diffs` API endpoint (bloated JSON). Write it to a file so the diff never enters context until you deliberately read a file's hunks.

Read linked issues or design notes when they help establish intended behavior and you have access to them.

### 2. Triage files before deep review

Get a compact file list with added/deleted line counts — a handful of lines, not the diff:

```bash
git apply --numstat < "$diff_file"
```

Categorize each file:

- **Review carefully:** source, tests, packaging rules, and CI, deployment, or policy changes that affect behavior.
- **Skim generated files** unless their effective parameters, policy, or deployment behavior are in scope.
- **Skip bulk lockfiles and vendored content** unless a version, checksum, or another part of the generated output is needed to verify a claim.

Read hunks only for files that warrant review, including relevant generated entries:

```bash
# locate the hunk for one file, then read just that range
grep -n '^diff --git' "$diff_file"
sed -n '<START>,<END>p' "$diff_file"
```

**Line-number accuracy**: Findings must cite line numbers from the MR's source
branch HEAD, not the local checkout (which may be on the target branch). Get the
MR SHA and verify each cited location against that revision:

```bash
sha=$(glab api "projects/<encoded-project>/merge_requests/<iid>" | jq -r '.sha')
glab api "projects/<encoded-project>/repository/files/<url-encoded-file-path>/raw?ref=$sha" \
  | nl -ba | sed -n '<START>,<END>p'
```

For changed lines, use the new-file line numbers in the diff hunk header
(`+START,COUNT`) and confirm them in the source-branch file. For unchanged
callers or context, still verify the location at the same MR SHA. Never cite
line numbers copied from a local file unless its revision matches the MR SHA.

**Duplicate/mirrored variants**: When an MR adds multiple similar things (e.g., same image for streams 3.6 and 3.7, or same package for different arches), review ONE variant thoroughly, then confirm the other follows the same pattern. Don't repeat the full review for each copy. Note differences only (e.g., "3.7 adds `latest` tag, otherwise identical to 3.6").

### 3. Trace changed behavior and analyze substantive files

Read relevant callers, callees, tests, and the closest established implementation of the same concern in the repository. For build/release or deployed behavior, follow CI, manifests, and runbooks, including staging versus production. Check existing guards, policies, and deployment conditions outside the diff. Prefer the strongest existing pattern, not merely the nearest similar code.

Review each substantive file. Focus areas by type:

- **Spec files (.spec)**: Release convention (`N.M%{?dist}`), patch wiring, macro usage, BuildRequires, Source entries, `%autochangelog`
- **Metadata**: required fields and consistency with the artifacts it describes
- **Patches (.patch)**: upstream commit reference in header, correct diff format
- **Code (any language)**: reuse existing logic (DRY), readable and documented behavior, appropriate validation and specific error handling, injection risks, redundant work or network/database calls. Check whether responsibilities belong in the changed layer or have leaked into a framework hook, CLI wrapper, or unrelated module. Apply the language's established project conventions rather than Python-specific expectations.
- **Database / Alembic**: trace models, migration revisions, the initializer, and runtime callers. When ORM models own the schema, require `target_metadata` and an autogenerate/model-drift path (for example, `alembic check`). Keep Alembic `env.py` limited to offline/online migration configuration; flag application bootstrap, credential handling, roles/grants, or other runtime policy embedded there. Prefer database-layer code to own connections, locks, and provisioning, with a thin initializer/CLI orchestration layer. If atomic migration plus provisioning is needed, use one application-owned transaction and pass its connection through `Config.attributes["connection"]` to Alembic.
- **YAML / CI / deployments**: valid structure and references; effective auth, IAM/secret scope, network exposure, production gates, and backup/recovery behavior
- **RPMs / containers / CVE changes**: source and dependency authenticity, signing, exact pinned artifacts, release policies, and whether the fix reaches the published image or advisory. Do not mistake a published RPM for an already-updated container.

Be defensive at trust boundaries and where failure could lose data; do not demand speculative guards, duplicated helpers, excessive comments, or tests that only mirror implementation. Prefer the smallest clear fix that follows project conventions. Assess whether the change improves or erodes the system's direction: clear ownership boundaries, standard framework use, testable policy, and bounded operational cost. Check documentation for claims that the code or deployment does not actually support.

Only comment on files where there is something substantive to say.

### 4. Verify claims (selective — only for non-trivial MRs)

Skip external verification for straightforward rebuilds or metadata-only changes without substantive claims. CI and policy changes can warrant verification when they affect credentials, production deployments, or release controls.

Only verify when the MR makes specific claims that could be wrong:

- A patch claims to be from a specific upstream commit — spot-check ONE, not all
- A CVE fix claims to address a specific CVE — confirm the fix is relevant to the affected artifact and flows through the intended release path
- A version bump claims compatibility — check upstream release notes
- A security or deployment claim depends on runtime state — establish what the repository proves, and mark live permissions, reachability, and deployed configuration as unverified unless checked

Keep external fetches focused. Before reporting a finding, try to disprove it against adjacent code, docs, tests, and existing controls. Distinguish confirmed defects from conditional risks and deliberate policy tradeoffs; never assert production exposure based on a template alone.

### 5. Check bot comments (from step 1 output)

Only if the notes output from step 1 contained bot comments:

- Note valid findings briefly
- Flag false positives with reason
- Note anything bots missed

Do not repeat bot findings verbatim.

### 6. Check for conflicts (only when warranted)

Skip this step unless there is a known conflict or the MR changes files that are frequently edited in parallel, such as shared CI config.

If needed:

```bash
glab api "projects/$(echo '<project>' | sed 's|/|%2F|g')/merge_requests?state=opened&per_page=20" \
  | jq -r '.[] | "!\(.iid) \(.title)"'
```

### 7. Explain the change before judging it

Understand the component the MR is touching and briefly explain that in your
review as well (short text, diagram...).

Lead with an evidence-backed, plain-language overview so a reader can understand
the behavior without knowing the implementation language. Cover what problem
the MR addresses, what changes before → after, which components produce,
process, store, and consume the data, and the important identities/invariants
(for example, what defines an entity, a grouping, or a successful operation).
Call out related MRs, rollout dependencies, and out-of-scope work when relevant.

For non-trivial flows, include a small Mermaid or text diagram showing the
inspected behavior. Choose the diagram for the risk: pipeline/data flow for
producers, queues, consumers, and storage; sequence diagrams for ordering,
retries, acknowledgments, or concurrency; state diagrams for lifecycle changes.
Show before/after only when it clarifies the change. Do not require a diagram
for straightforward changes, and never draw a flow based only on the MR claim.

Support key behavior with concise evidence: source locations at the reviewed
HEAD, tests/CI actually observed, or docs/API references actually checked. Keep
author claims, verified behavior, inference, and unknown runtime state distinct.
When useful, use a compact behavior/evidence/verification table. Explain only
the unfamiliar language details that affect behavior; review the contract,
state transitions, data flow, and failure semantics rather than syntax or style.

Then present findings. For each substantive finding, explain the concrete input,
failure, ordering, or deployment scenario that triggers it; the resulting user
or operational impact; the relevant changed and downstream evidence; safeguards
checked and why they do not prevent it; the smallest fix; and a regression test
or verification that would establish the fix. Separate defects from deliberate
tradeoffs, optional simplifications, and rollout requirements. Do not turn
subjective unfamiliarity into a finding. If there are no findings, say so after
the overview and evidence rather than omitting the behavioral explanation.

## Output format

Keep the output compact and put the overview/evidence before findings. Omit
sections that are empty. Use the short form for simple MRs; include the diagram
and evidence table only when they help explain non-trivial behavior.

```markdown
## Overview
<Problem, before → after, scope, relevant components, and important invariant.>

## Relevant behavior
<Small Mermaid/text diagram for a non-trivial flow; otherwise omit.>

## Evidence
<Concise behavior → source/verification map; distinguish observed from inferred or unverified.>

## Findings
- [blocker/suggestion/nit] `path:line` (or `path:start-end`) — <trigger, impact, evidence/counterevidence, minimal fix, and regression test>

## Verdict
<approve | approve-with-notes | request-changes>

## Verification and limits
<What was run/checked and what remains unknown; include bot findings only when useful.>
```

Omit `Relevant behavior`, `Evidence`, or `Findings` when empty. When there are
no findings, state “No actionable findings” after the evidence and before the
verdict.

## Rules

- Be clear and concise. Do not merely restate the MR description: explain the actual behavior and evidence. No filler or praise.
- Per-file notes: short fragments with file path. "ok" or "clean" files get no entry.
- Don't flag style preferences unless they violate project conventions.
- Look at the repo's AGENTS.md or CLAUDE.md for conventions rather than assuming generic rules.
- For RPM repos: `%autochangelog` generates changelog from git — flagging missing `%changelog` entries is a false positive.
- Distinguish blockers (must fix) from suggestions (improve) from nits (optional).
- Keep investigation proportional to the MR, but do not stop before checking the callers or deployment path needed to validate a finding.
