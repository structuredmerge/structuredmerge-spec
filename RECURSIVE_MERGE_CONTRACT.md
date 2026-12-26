# Recursive Merge Contract

- **Status:** Proposed
- **Slice:** [1056](slices/slice-1056-recursive-merge.md)
- **Shared examples:** `text/slice-1056-recursive-merge/` and `go/slice-1056-recursive-merge/` in the fixtures repository

## Why this exists

StructuredMerge merges trees. The two-way template merge has always descended
the tree. The three-way merge was added later as a separate engine that lists
the top-level owners of a file, compares each one whole, and stops. When both
tips edit one function it reports a conflict, even where a text merge would
not.

This contract defines one walk. Two-way and three-way merges are the same walk
with different inputs. A line merge is the same walk over a tree whose nodes
are lines. Nothing here is specific to a language.

## The merge tree

The merge runs on the TreeHaver normalized tree, read through a **merge
profile**. A family provides a profile. It does not provide merge code.

A profile assigns every node kind one of two shapes:

- **Container.** The node has one or more **child groups**. A child group is a
  list of children the merge matches, compares and orders.
- **Atom.** The node is compared whole. The merge never descends into it.

A profile declares, for each child group:

- **Identity.** How a child is recognised across revisions. Either a key the
  profile names (a declaration's name, a map key, an import path, a signature)
  or the child's own content.
- **Order.** `ordered`, `unordered`, or `policy_ordered` with a named policy.
  Order is declared. It is never inferred from syntax.

Facts a profile needs that a backend knows natively travel as roles and
metadata on the normalized node. A merge implementation MUST NOT read a
backend's native tree.

### Text is a profile, and it is the floor

The **text profile** applies to any node that has no structural profile:

- a text node is a container whose children are its lines, identified by
  content, `ordered`;
- a line is a container whose children are its tokens, identified by content,
  `ordered`;
- a token is an atom.

A plain-text merge is the walk with the file as a text node. A function body a
profile does not describe further is a text node. So is a comment. There is no
separate line-merge fallback: lines are what the walk reaches when structure
runs out.

A profile MAY declare a kind an atom to stop the walk there, for a construct
where a line-by-line result would be unsafe.

## Matching children

Within one child group, across the revisions present:

1. Children with a key identity pair by key.
2. Children that share one key pair by occurrence: first with first, second
   with second. A repeated key is not an error.
3. Children with content identity pair by a longest common subsequence.

## The walk

At a node present in every revision, with `base`, `ours` and `theirs`:

1. `ours` equals `theirs`: take it.
2. `ours` equals `base`: take `theirs`.
3. `theirs` equals `base`: take `ours`.
4. Otherwise both changed it. If the node is a container, match its children
   and apply the walk to each. If it is an atom, it is a conflict.

For a child that is not in every revision:

- added on one side: keep it;
- added on both sides: it is a matched child with no base, and the walk
  applies with an empty base;
- removed on one side, unchanged on the other: remove it;
- removed on one side, changed on the other: a delete/edit conflict.

### Order

- In an `ordered` group, an added child sits between the matched neighbours it
  had in its own revision. When both sides add different children between the
  same two neighbours, their order cannot be proven: an insert/insert
  conflict.
- In an `unordered` group, both additions are kept. The profile's order policy
  places them.
- A `policy_ordered` group applies its named policy.

### Without a base

A two-way merge has a `template` and a `destination`. The walk is the same
with these changes:

- a child present in both and different is descended into when it is a
  container;
- where it cannot be descended further, the configured preference decides, at
  that node and no wider;
- a child present on one side only follows the configured policy
  (`add_template_only_nodes`, removal mode).

A preference MUST NOT replace a container whose children can be walked.

## Layout and comments

Blank-line gaps and comments between children are not children. The layout
ownership rules assign each one to an owner. They apply to every child group
at every depth, not only to the top level of a file. A child that is kept,
added, moved or removed takes what it owns with it.

## Conflicts

A conflict belongs to the node where the walk decided it. The rest of the file
is merged. A conflict report names the node, the child group it was found in,
and the kind: `edit_edit`, `delete_edit`, `insert_insert`.

## Accepting a result

An implementation accepts a clean result only when:

1. every output byte is copied from one input revision, and the evidence says
   which;
2. the output parses with the parser that read the inputs;
3. the output's children, by identity and occurrence, are the ones the walk
   kept.

## Never worse than the text profile

The same inputs merged with the file as a single text node are the
**baseline**. A structured result with more conflicts than the baseline, or a
conflict covering more of the file, MUST be replaced by the baseline. The
report says that it was, and why. An implementation MAY use an equivalent
external text merge as the baseline.

## Evidence

Every decision records the path of the nearest keyed owner, the child group,
the child, and the rule applied. The shared examples list these under
`decisions`. Addressing of content-identified children below the nearest keyed
owner is not yet fixed by this contract.

## What a family still owns

- its profile: shapes, child groups, identities, order;
- the backend facts the profile needs, carried on the normalized tree;
- rulesets and options that choose policies.

A family does not own matching, classification, ordering, layout, conflict
scope or acceptance.

## Open

- Token boundaries for the text profile in source code. The examples use
  whitespace-separated words; a profile may need lexical tokens.
- Move and rename detection across child groups. The existing rename and move
  slices remain an explicit capability and are not changed here.
- Rendering of scoped conflict markers. `CONFLICT_REVIEW_PLACEMENT.md` governs
  placement; marker text for nested scopes is not yet specified.
