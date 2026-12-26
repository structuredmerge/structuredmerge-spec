# Slice 1062 — Declared names, and the head of a destination

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting TypeScript onto the walk showed three things the contract did not say.

1. Imports are keyed by the module they read, so that a name added to an
   import is an edit of that import. Two imports of one name from two modules
   are then two children, and a merge kept both: the output parses and binds
   the name twice. A line merge leaves a conflict there.
2. A template-only child with no sibling above it was placed above everything
   the destination has, including a header comment that belongs to no child.
3. A template's first child, added below a destination that does not end its
   last line, was written on that line.

## Contract changes

- `The merge tree`: a profile may declare the names a keyed child declares in
  the scope its siblings share.
- `Without a base`: a template-only child that declares a name the destination
  declares under another identity is not added; a template-only child with no
  sibling above it goes below the unkeyed children the destination opens
  with; a child that begins its revision began a line.
- `Accepting a result`: a fourth check. No group of the output has two
  children with different identities declaring one name, unless a merged side
  has. A three-way result that fails it is the text profile's result.

## Not in this slice

- A conflict scoped to the two children in a three-way merge. The text
  profile's result stands in for it.
- Names for Go and Rust profiles. TypeScript imports are the first use.
- Whether what a template adds uses a name the destination binds differently.
