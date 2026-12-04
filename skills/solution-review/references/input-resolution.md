# Input resolution

Resolve what to review once. Fill a **Review brief** for the rest of the run.

When invocation and obvious chat context (open files, paths, linked PR, pasted proposal) do not pin the input, stop and ask. Do not guess.

## Artifact kinds

| Kind | Resolution |
| ---- | ---------- |
| **Pasted or attached text** | Proposal in the user message or a named file path; read entire text. |
| **Document file(s)** | One or more paths (markdown or other readable formats). Bounded set; ask if unclear. |
| **Worktree** | Staged only, unstaged only, or both per user wording. Default both when unspecified. |
| **Branch or PR** | Named branch or PR. Check out when needed. Stash only after user confirms if checkout blocks. Diff against default base. |
| **Path-scoped code** | File, module or feature folder, or user-listed paths. Ask if ambiguous. |
| **Feature or use case** | Entry points and touched files from the description (routes, handlers, UI flows). Ask if file set cannot be bounded. |
| **Service or app** | Subtree root (e.g. `apps/api/`). Ask which one if several match. |
| **Mixed** | Document path(s) plus code scope; single proposed solution. |

## Document-only

No git. **Repository path:** `none, document only`. Problem inference leans on the doc and user message. Optional: spot-check paths or APIs the doc names when the workspace contains the repo.

## Default base branch

When git applies: `origin/HEAD`, then `main`, then `master`.

## Priority when signals conflict

1. User-named document(s), pasted text, paths, module, feature, or service scope
2. User-named branch or PR
3. Worktree (staged, unstaged, or both)
4. Branch diverged from default: `git diff <default>...HEAD`

## Large code scope

When more than 20 files are in scope, ask for full review vs a focus area before a deep read. If the user narrows scope, update the brief to those paths only.

## Context (required when discoverable)

From ticket, PR, issue, document, or user message:

- **Stated goal.** One short paragraph.
- **Acceptance criteria.** Bullets when present; else `none supplied`.
- **Out of scope.** Stated items when present; else `not stated`.

Put links, ticket ids, and excerpts (PR body, RFC background, and similar) in **Notes**.

### PR and issue discovery

When the target is a branch or PR, the user did not supply ticket or acceptance criteria in chat, and `gh` works for the repo, try once. Pull PR text and linkable GitHub issues into the brief. Put other ticket ids or URLs in **Notes** unless the user gave another tool. On failure, continue with PR or git text. Per skill **Guardrails** (**No invented requirements**). Do not block on unreachable external tickets.

## Review brief template

Internal working set for the run (not necessarily pasted verbatim into the user report):

```text
Repository path: <absolute path to git root, or "none, document only">
Artifact kind: <document | code | mixed>
Paths or scope: <document paths, path list, or diff mode>
Base branch: <branch or PR diff only; omit for document-only>
Staged or unstaged: <worktree kind only>

Stated goal: <from user, PR, ticket, or document>
Acceptance criteria:
- <item>
- or: none supplied
Out of scope: <items or "not stated">

Notes: <PR link, ticket, constraints, copied snippets>
```

## Diff modes (code)

- **branch changes:** merge-base with default branch, plus working tree when the kind requires it.
- **uncommitted changes:** staged, unstaged, or both per brief.
- **path-scoped:** read and diff listed paths only; read sibling modules at the same tree level when needed to judge approach.

## Empty or missing input

Ask for a proposal (paste, document path, files, patch, or branch). Do not assess until the brief is complete.
