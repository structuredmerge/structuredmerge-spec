# Slice 1057 — Recursive merge report and conflict review

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Slice 1056 defined the walk and left open how an operation reports it and how
a scoped conflict is shown. Without that, an implementation can run the walk
beside an older engine: take the walk's output when it is clean and the older
engine's conflict report when it is not. The scoped conflicts are then lost,
and two engines decide one merge.

## Contract changes

`RECURSIVE_MERGE_CONTRACT.md`:

1. **Conflicts name three sides.** Each conflict carries what base, ours and
   theirs hold there as exact byte ranges, or absence.
2. **A conflict is never smaller than a line.** Tokens merge inside a line
   when they can; otherwise the line is the conflict.
3. **Both sides adding one keyed child is one child**, wherever each side put
   it.
4. **Ordered insert/insert holds both sides' additions.**
5. **The conflict review.** The merged text with one marker block per
   conflict, in place; everything outside the blocks is merged.
6. **Reporting an operation.** Clean and conflict results come from the walk
   alone. No second engine, no family guard over the walk's result.
7. Acceptance check 3 is stated as what it tests: no keyed child that neither
   side has.

## Shared examples

`text/slice-1056-recursive-merge/text-recursive-merge.json` and
`go/slice-1056-recursive-merge/go-recursive-merge.json` in the fixtures
repository: every conflict case now gives `base`, `ours` and `theirs` as the
exact text each revision holds (`null` when absent) and `review`, the exact
review text. `same-token-conflict` and `same-statement-conflict-is-scoped`
report level `lines`.

`polyglot/typed-core/go_merge3_conflict.json`: `rust_host` is the scoped
review.

## Replaces

For a family whose three-way operation runs the walk, the declaration-level
classifier report (`owner_classification`), the membership guard conflict
(`go.membership_with_owner_edit`) and the owner-level review with
`outside_conflicts: ours-not-partially-merged` are not produced.
