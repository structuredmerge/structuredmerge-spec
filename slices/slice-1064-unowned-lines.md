# Slice 1064 — Lines the parser gave to no node

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting Python onto the walk met a parser (LibCST, as projected) that reports
no comment nodes. The layout rules recognised a comment only by its node, so a
comment above a statement belonged to nothing, and an added statement was
placed between a statement and its comment. A byte order mark before the first
statement made the whole file text.

## Contract changes

- `Layout and comments`: a line between children on which no node begins or
  ends is layout and is owned as a comment line is. The rule reads the tree,
  not the text of the line.
- A byte order mark is not part of the first child's line.

## Not in this slice

- Requiring parsers to report comments. A provider that does is still read by
  its comment nodes first.
