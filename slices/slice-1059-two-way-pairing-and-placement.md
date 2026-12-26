# Slice 1059 — Two-way pairing and placement

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Slice 1056 said a two-way merge is the same walk with a preference, and that a
one-sided child "follows the configured policy". It did not say which children
are the same child without a base, or where a template-only child goes. An
implementation that pairs by common subsequence alone drops a template-only
child whenever the destination has children of its own in the same stretch.

## Contract changes

`RECURSIVE_MERGE_CONTRACT.md`, `Without a base`:

1. Keyed children pair by identity wherever each side has them; the
   destination's order is kept.
2. Unkeyed children that differ are paired in order when each side has as
   many, and are otherwise the preferred side's run.
3. A template-only child follows the paired template sibling before it, once
   the destination has reached that sibling and every paired sibling before
   it.
4. A line is never mixed from two sides.
5. An added child begins its own line.
6. A profile may rank the kinds of a group; a ranked template-only child is
   placed within the ranks of the destination's children.

Rules 1 and 3 are `Ast::Merge::TrailingGroups` of the Ruby implementation,
without its rule that holds children after the last paired sibling until the
end. That rule was a stopgap (ruled 2026-12-25) and is not carried over. A
language that needs more declares an order policy in its profile.

## Shared examples

`polyglot/typed-core/go_merge2_import_added.json` (was
`go_merge2_import_rejected.json`) and `go/slice-112-merge/module-merge.json`.

## Not in this slice

- A rejected input in a two-way merge (slice 1058 covers three-way only).
- Order policies other than a rank per kind.
