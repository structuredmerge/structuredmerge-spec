# Slice 1067 — The line a node opens with

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting TOML onto the walk met a grammar with no body node. A table is its
header and its pairs, all siblings: `[`, the key, `]`, then each pair. A
profile steps from a node to the node whose children are the members, and
here there is nothing to step to. The key in the header was read as the
first member. It does not begin its line, so the table was not a group at
all, and every table merged as lines.

## Contract changes

- `The merge tree`: a profile MAY name kinds of children that are part of
  the line a node opens with. Such a child is not a member of the group. Its
  line is text above the members.

## Consequences

- A TOML table is an unordered group of its pairs, keyed by the header's
  key. A document is an unordered group of its own pairs and its tables.
- The declaration is the profile's. No rule of the walk changes, and no
  other family's tree changes.
- A profile ranks a document's pairs above its tables: a pair written below
  a table header would belong to that table. This uses the order policy of
  slice 1061 and adds nothing to it.

## Not in this slice

- A table and the dotted keys that name the same value (`[a]` with `b = 1`,
  and `a.b = 1`) are different keys.
- A key written quoted and the same key written bare are different keys.
