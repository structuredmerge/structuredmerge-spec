# Slice 1065 — A key and its value as one child

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting YAML onto the walk met a parser (Psych) with no node for a mapping
entry: a mapping's children are key, value, key, value. Each key and each
value would have been a child of its own, two to a line, so every mapping was
text. Psych also ends a nested mapping where the next key begins, so the
mapping ran into its sibling's line.

## Contract changes

- `The merge tree`: a profile may name the key edge and the value edge of
  such a parser. A key and the value after it are one child, spanning both,
  identified by the key's text and shaped by the value.
- `The merge tree`: trailing space in a node's span is not the node's.

## Consequences

- A YAML block mapping is a group of entries whose order carries no meaning,
  at every depth, through Psych and through tree-sitter (which has a pair
  node). Sequences, scalars and flow collections are text.
- A key written twice pairs by occurrence. It is not a failure.

## Not in this slice

- Sequences as groups. A sequence item has no identity the profile can name
  for every document.
- A final line with no line terminator. A side that adds a line below it
  changes that line, as it does for Git.
