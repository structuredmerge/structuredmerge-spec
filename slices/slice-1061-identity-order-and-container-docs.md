# Slice 1061 — Order by identity, container documentation, floating comments

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting Rust onto the walk showed four things the contract did not say.

1. A keyed child that moved was matched as removed and added. Reorders on both
   sides then took whichever order the line matching happened to find.
2. Documentation of the container (`//!`) was glued to the first child, so
   adding a child above it moved the documentation.
3. Every comment above a child travelled with it, however far above.
4. Blank lines at the end of a group, and above the first child, were treated
   as children.

## Contract changes

- `The walk` gains `Keyed children whose order carries no meaning`: stretches,
  whose order wins, where one-sided children go.
- `Layout and comments` gains gap rules 7 and 8, the three comment rules
  (attached, floating, trailing) and container documentation.

## Decided by rulings and data

- A blank line one side wrote is kept. Expectations that dropped it were a
  guard against doubled blank lines from earlier ownership bugs (ruled
  2026-12-26).
- 1,199 two-sided Go files from 677 real merges give the same results before
  and after: 1,142 equal to the committed merge, 15 clean but different, 42
  conflicts, 0 errors.

## Shared examples

`polyglot/typed-core/rust_merge3_*` and `rust_syn_crate_doc_*` in the fixtures
repository.

## Not in this slice

- Ordered groups: a moved child is still removed and added there.
- Unordered groups that hold an unkeyed child.
- Dependency checks for what a two-way merge adds.
