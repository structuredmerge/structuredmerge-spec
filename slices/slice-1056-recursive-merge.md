# Slice 1056 — Recursive merge

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md` (new)

## Problem

The three-way source merge compares whole top-level owners and stops. It does
not descend, it rejects repeated owner identities, and it has no declared
floor. Measured on 1,199 files from real two-parent merges in six Go
repositories, the kernel reproduced the committed result for 53% of files; a
text merge reproduced 94%.

The two-way template merge does descend, but each family implements the
descent against its own backend's tree. Slices 978, 980, 982, 992 and 994
describe child groups, intra-owner merges, ordered duplicate pairing and a
never-worse floor, and are proven only as two-way Ruby reports.

## Contract changes

Adds `RECURSIVE_MERGE_CONTRACT.md`:

1. One walk for two-way and three-way merges, over the TreeHaver normalized
   tree read through a declarative merge profile.
2. Text is a profile and the floor of the recursion: lines, then tokens.
3. Children pair by key, by occurrence for a repeated key, or by content.
4. Order is declared per child group: ordered, unordered, or policy-ordered.
5. A conflict is scoped to the node where it was decided.
6. A structured result that is worse than the text-profile baseline is
   replaced by it.

Slices 978, 980, 982, 992 and 994 become cases of this contract. Their Ruby
fixtures stay valid.

## Shared examples

In the fixtures repository, each three-way case records what `git merge-file`
does with the same inputs:

- `text/slice-1056-recursive-merge/text-recursive-merge.json` — 6 three-way
  and 2 two-way cases. Clean where the text baseline conflicts:
  `adjacent-lines`, `same-line-different-tokens`.
- `go/slice-1056-recursive-merge/go-recursive-merge.json` — 8 three-way cases
  and 1 two-way case. Clean where the text baseline conflicts:
  `same-function-adjacent-statements`,
  `unordered-group-insertions-at-one-position`,
  `independent-additions-keep-their-gaps`.

No runtime support is claimed by this slice.
