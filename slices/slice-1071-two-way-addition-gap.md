# Slice 1071 — A template addition keeps the gap that followed it

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`
- **Amends:** `Layout and comments`, rule 6

## Problem

Rule 4 gives a child one side alone added the gap that followed it. Rule 6
said that without a base a gap stays with the child below it, and the
two-way walk applied rule 6 alone. The template's `gem "a"`, a blank line,
`gem "b"`, merged into a file that opens with `# mine` above `gem "b"`,
put `gem "a"` directly above `# mine`. The blank line was the template's
way of keeping its addition apart from what follows. Without it the
addition is joined to a destination block it may have nothing to do with.

## Contract changes

- Rule 6: rule 4 holds without a base. A child the template adds keeps the
  gap that followed it in the template, when the destination child that now
  follows it has no gap of its own.

## Consequences

- The destination child that follows may be the template child's pair or a
  child only the destination has.
- A destination child with its own gap keeps it. No gap is doubled.
- A template with no blank line below its addition adds none.
- The lines of a text and the tokens of a line are not members and have no
  gaps.

## Not in this slice

- The gap above a template addition. It is the addition's own and was
  already kept.
