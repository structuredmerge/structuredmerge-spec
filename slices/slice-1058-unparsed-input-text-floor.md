# Slice 1058 — An input the parser rejects is merged as text

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Go `merge3` failed closed when the parser rejected any input. On 1,199 files
from real merges, 4 were refused this way. All 4 are valid Go that the
tree-sitter grammar does not accept, and Git merges all 4 cleanly. Refusing a
file a text merge handles is worse than the tool this contract must beat, and
it contradicts `Text is a profile, and it is the floor`.

## Contract changes

`RECURSIVE_MERGE_CONTRACT.md`, new section `An input the parser rejects`:

1. A rejected input does not stop the merge. The three files are merged with
   each file as one text node.
2. Each rejected input is reported as a warning naming its role.
3. A clean output is claimed as byte evidence only: no output parse, no
   structural equivalence.
4. Conflicts and the review are those of any other walk.

## Shared examples

`fixtures/go/slice-114-native/merge3-one-sided-parser-failure.json`: every
case gains `expected_merge`; two cases merge cleanly.

## Not in this slice

- Two-way merges.
- Recovering structure from the parts of a rejected input that did parse.
