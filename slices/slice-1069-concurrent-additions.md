# Slice 1069 — The caller chooses what concurrent additions are

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

In an ordered group, two sides that add different children at one place
conflict, because their order cannot be proven. For a program that is right.
For a list it is not: two developers who each add a gem at the same line of
a Gemfile want both gems. One profile reads both files, so the profile
cannot decide.

## Contract changes

- `Order`: what two different additions at one place of an ordered group
  become is chosen per operation: `conflict` (the default) or `keep_both`,
  ours first.
- The choice applies to the groups a profile declares. The lines of a text
  and the tokens of a line always conflict.
- A value the engine does not know is an unsupported policy.

## Consequences

- With `keep_both`, a Gemfile where each side adds a gem below the same line
  merges, ours' gem first. Without it, it conflicts, as before.
- A method body both sides extend at one place conflicts under either
  choice: its lines are a text.
- An `unordered` group already keeps both; the choice does not change it.
- 2-way merges have no concurrent additions and are unaffected.

## Not in this slice

- A default per profile or per file name. The caller chooses.
- Ordering the kept additions by anything but side.
