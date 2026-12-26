# Slice 1063 — Children that share a line

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting Bash onto the walk met `x=1; y=2`: two keyed children on one line. The
implementation made the whole container text when that happened, so one such
line anywhere in a file turned off structural merging for the file, and a
two-way merge added nothing from a template that had one.

## Contract changes

- `The merge tree`: children of a group that share a line are one text child
  that holds each child's identity. The rest of the group keeps its structure.
- The rule on declared names (slice 1062) applies to held identities: without
  a base, a template-only child is not added when the destination holds its
  identity on a shared line, and a shared template line is not added when the
  destination has one of its children. A result that brings a shared line
  together with one of its children under its own key is not accepted.

## Not in this slice

- Splitting a line. A child on a shared line cannot be added, removed or
  moved apart from the line. The line is merged by word.
