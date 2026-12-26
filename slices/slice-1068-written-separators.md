# Slice 1068 — A separator no source has is written

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`
- **Amends:** slice 1066, rule 5

## Problem

Slice 1066 said a merge writes no byte: a separator a member needs is a copy
of another member's. When no revision has one, there is nothing to copy.
`{"x":{"add":2}}` merged into `{"x":{"keep":1}}` then produced
`{"x":{"add":2"keep":1}}`, which does not parse, so the text profile decided
and the template's member was lost.

Adding a member to a group is adding a node to a tree. A tree that gains a
second member gains the separator between the two. The rule against writing
was protecting byte evidence, not the result.

## Contract changes

- `Separators`, rule 5: with no separator to copy, the merge writes the one
  the member's group declares. It is the only byte a merge writes.
- `Evidence`: a written separator is recorded as written, with its text and
  the place it goes, and no source range. An output is accepted only when
  every other byte is a copy and every written text is a separator the
  profile declares. A text merge writes none.

## Consequences

- The copy rules of slice 1066 are unchanged and come first, so a file that
  has a separator keeps its own spacing.
- A written separator has no space after it. `{"keep":1}` gains
  `,"add":2`, not `, "add":2`.
- A profile with no declared separator is unaffected.

## Not in this slice

- Writing anything else: indentation, line ends, brackets.
- An empty TOML inline table to which each side adds its first pair.
