---
name: consolidate
description:
  Assign one canonical home per fact across markdown prose. Cut redundancy and restatement, and reorder sections for clearer logic. Use for a single file, a file list, or a folder. Triggers include consolidate, dedupe docs, harmonize, merge redundancy, and canonical home.
disable-model-invocation: true
metadata:
  author: zs
  version: "1.1"
---

# Consolidate

## Outcome

Consolidate prose in place. Do not summarize, outline, or turn the source into a new artifact.

**Target:** A named file, a list of files, a pasted passage, a folder, or the last substantial text in the thread. For a folder, include every `.md` file under the path, recursively. Honour user includes, excludes, and globs. Ask if the target is unclear.

**Output:** For a chat-only target, return consolidated text in chat. For file targets, write back each file you change. For multiple files, add a short note that says which file owns each topic. Default: read, assign homes, edit, write. Audit-only when the user asks: report overlap, proposed canonical homes, and conflicts without writing files. Edit only if the user asks after that report.

You are done when all of the following are true:

- Every fact, constraint, number, name, decision, exception, and distinction from the original scoped content still appears in scope.
- Each fact has one canonical home in scope. Do not restate a fact elsewhere.
- You cut redundant blocks, or you replace them with one pointer line to the home when cross-file navigation helps.
- You reorder sections only when the order improves logic (for example, definitions before use, setup before procedure).

If the scoped set is already consolidated, say so. Do not churn.

## Guardrails

If you are unsure whether information is important, keep it.

- Harmonize within the scoped set. You may add pointer lines to markdown outside scope when that path is the authoritative home. Do not edit files outside scope unless the user expands the target.
- Preserve meaning. Do not invent, soften, or strengthen claims.
- Leave code, commands, identifiers, quotes, URLs, numbers, units, and dates unchanged.
- If scoped files disagree on a fact, surface the conflict in chat. Do not pick a winner or edit until the user resolves it.
- Do not run other style or edit skills unless the user loaded one.
- Use plain, direct language. Do not use em dashes or AI filler phrasing.

## Canonical homes

- Pick the home by doc role (overview, reference, or how-to), by depth (the detailed section beats the intro), and by user hints.
- In every other location, delete the duplicate body. Add at most one pointer line to the home.
- Merge near-duplicates at the home. Do not leave two partial versions.
- Do not keep two examples that teach the same fact.
- Keep two homes for the same fact only when audiences differ. State that in the short note.

## Example

Before: `README.md` and `docs/setup.md` both say the cache expires after 5 minutes.

After: The full explanation lives in `docs/setup.md`. `README.md` keeps one line: `Cache TTL and eviction: see [setup](docs/setup.md#cache).`

## Tools

- Read every in-scope `.md` file before you edit. For multiple files, inventory facts, assign homes, then edit.
- Write back only the scoped files that changed, except in audit-only mode.
