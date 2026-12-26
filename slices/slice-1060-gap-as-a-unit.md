# Slice 1060 — The gap above a child is a unit of its own

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Slice 1056 said the layout ownership rules assign every blank-line gap to an
owner, and did not say how the walk applies them. An implementation that makes
the blank lines above a child part of that child cannot merge a change to the
gap with a change to the child, loses the gap between two children added
before the same sibling, and drops a gap a removed child did not control.

## Contract changes

`RECURSIVE_MERGE_CONTRACT.md`, `Layout and comments`: the blank lines directly
above a keyed child are a gap, merged apart from the child, with six rules
(which side's gap is kept, a removed child's gap, a gap held by the sibling
above, an added child's following gap, unkeyed children, and merges without a
base).

These are the gap rules of `Ast::Merge::Layout` in the Ruby implementation,
with one difference decided by data. There, a gap above a leading comment is
taken from the revision chosen for the sibling above it, so a gap only one
side wrote can be dropped. Here the gap is merged three ways like any other
unit. In 1,199 two-sided Go files from 677 real merges, placing that gap by
its controller alone lost a blank line the committed merge kept
(prometheus `c4deef472ea6`, `tsdb/head_test.go`); merging it as a unit did not.

## Shared examples

`go-merge` `the_gap_above_a_declaration_is_merged_apart_from_it`.

## Not in this slice

- Comments that are not attached to a child (floating comments), and inner
  documentation of a container (`//!` in Rust).
- Trailing comments on a child's last line.
