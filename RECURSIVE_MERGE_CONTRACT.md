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

A profile MAY also declare, for a keyed child, the **names it declares** in
the scope its siblings share: what an import binds, for one. Two siblings
with different identities MUST NOT declare one name in a merged result unless
a merged side already does.

**A line is never split between two children.** Children of a group that
share a line are one text child, from the first of them through the end of the
last. That child holds the identity of each child on it: it counts, for the
rule on declared names, as declaring each of those identities. The other
children of the group keep their shapes.

Some parsers list a mapping's keys and values as alternating children, each
on a named edge, with no node for the entry. A profile MAY name the two
edges. A key and the value that follows it are then one child: it spans both,
its identity is the key's text, and its shape is the value's.

The space a parser leaves at the end of a node's span is not the node's. A
child ends where its last non-space byte does; some parsers end a block where
the next token begins.

A child group MAY declare a **separator**: the token a grammar puts between
two members (`,` in JSON). A member of such a group ends where its own text
does. What follows it on its line, the separator and any comment after it, is
the member's **tail**. The tail is not part of the member; `Separators` says
who owns it.

A profile MAY hand a node's group over to the rule of a node it reaches: a
member whose value is an object is shaped as an object, one whose value is an
array as an array, and any other is text.

A group with no member is still a group. The line that closes it is apart
from what opens it, so a member can be added between them.

A profile MAY name kinds of children that are part of the line a node opens
with. Such a child is not a member of the node's group: its line is text
above the members. This is for a grammar that gives a container no body node
to step to, where the header's own parts are siblings of the members (the key
in a TOML table header).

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
  same two neighbours, their order cannot be proven. What they become is the
  caller's choice, per operation:
  - `conflict` (the default): an insert/insert conflict;
  - `keep_both`: both are kept, ours first.
  The choice applies to the groups a profile declares. The lines of a text
  and the tokens of a line always conflict. A value the engine does not know
  is an unsupported policy, not a merge.
- In an `unordered` group, both additions are kept. The profile's order policy
  places them.
- A `policy_ordered` group applies its named policy.

### Ours stands

A caller MAY ask a three-way merge to settle its own conflicts for ours. The
merge is then always clean:

- Where both sides changed one place differently, ours stands, even when ours
  deleted what theirs edited.
- An item of a list that one side removed says nothing about the items beside
  it: what theirs adds there is added. Where both sides put items of their own
  in place of one the base held, ours' stand, as in a contested spot of a list
  without a base.

This is how a template is applied again: the base is the template a file was
last merged with, ours the file, and theirs the new template. Only what is new
in the template reaches the file, and applying the same template twice changes
nothing.

### Keyed children whose order carries no meaning

When every child of an unordered group is keyed, the group is merged by
identity: a child that moved is the same child, not one removed and one added.

1. The children every revision holds are cut into stretches each revision
   keeps together. A stretch has ours' order, or theirs' when ours kept the
   base's order. Reorders that do not meet are therefore both kept; where
   they meet, ours' order is kept. Order is never a conflict here.
2. A child only one side holds follows the sibling before it on that side.
   Where both sides put a child at one place, ours' comes first.
3. Each child is then merged on its own: kept, removed, or walked.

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

Pairing and placement without a base:

- **Keyed children pair by identity** wherever each side has them. A keyed
  child the destination moved is the same child; the destination's order is
  kept.
- **Unkeyed children that differ**, between two children both sides hold, are
  the same children changed when each side has as many, and are paired in
  order. Otherwise they are the preferred side's run, whole.
- **An item of a list is known by its value**, wherever it is. A list is an
  ordered group of values: a YAML sequence, a JSON or TOML array, a Ruby array
  literal. See "Lists without a base". An item with a name of its
  own, such as a workflow step, is known by that name.
- **A template-only child follows the paired template sibling before it**,
  once the destination has reached that sibling and every paired template
  sibling before it. A template-only child before the first paired sibling
  comes first, below the unkeyed, unpaired children the destination opens
  with: a comment that belongs to no child heads the destination's group and
  stays its head.
- **A template-only child that declares a name the destination declares**
  under another identity is not added. The destination's declaration stands.
  With the template preferred, the template's child replaces the
  destination's, unless the destination's declares other names too.
- **A child that only heads a section** (Ruby's `private`) is not added when
  none of the template's children below it is.
- **A line is never mixed from two sides.** A line that differs is the
  preferred side's line, whole.
- **An added child begins its own line.** When the output so far does not end
  a line and the child began one in its own revision, a line end is copied
  before it. The copy is an input byte like any other. A child that begins
  its revision began a line.

With the destination preferred, every destination byte is kept, in order.

A template-only child is never held back to the end of the destination's
children. `Ast::Merge::TrailingGroups` in the Ruby implementation does that
for children after the last paired sibling; it was a stopgap and is not part
of this contract. Where a language needs more than "after the sibling before
it", its profile declares an order policy for the group.

**Order of kinds.** A profile MAY rank the kinds of a group: a lower rank
comes before a higher one, and an unranked kind may sit anywhere. A ranked
template-only child is moved, as little as possible, to sit after every
destination child of a lower rank and before every one of a higher rank.
Destination children are never moved. Go ranks the package clause, then
imports, then every other declaration.

#### Lists without a base

These rules are one contract for every family. The shared fixture is
`polyglot/ast-merge/two_way_list_items.json`; a family with lists MUST pass
every case.

1. An item the destination has elsewhere in the list is the same item. It is
   not added again, and the destination's order is kept. A value written twice
   pairs by occurrence.
2. The items both sides hold in the same order divide the list into spots.
   Where only the template has items in a spot, they are added.
3. Where both sides have items of their own in one spot, the spot is
   contested, and the preferred side's items stand. The other side's are not
   added beside them, whatever their number. When there are as many on each
   side, they pair in order, so an object in an array is still merged member
   by member.
4. Items with a name follow the same rules, with one exception: a preferred
   template never removes a named item of the destination's. Both stay.
5. A comment between items is not an item and does not contest a spot.
6. When one side writes the list on one line and the other on several, the
   destination's layout stands. The items the template adds take it.

With the destination preferred, `[1, 2]` into `[1]` is `[1, 2]`, into `[1, 3]`
it is `[1, 3]`, and into `[2, 1]` it is `[2, 1]`. With the template preferred,
only the second differs: it is `[1, 2]`.

Why a contested item is not added (reviewed 2026-12-30). A missing item
is easy to see and to add; a wrong one changes what a file says. Kettle-jem's
templates were compared with 13 of the gems they template. Eleven lists were
contested, and nine were a gem's chosen licences against the template's default:
adding the item put `MIT` beside `AGPL-3.0-only` in all nine. In the history of
14 repositories, 67 edits put a different item where another stood, and no
later version of any of those lists held both. A change to these rules needs
evidence that outweighs this, and changes the shared fixture.

A caller MAY leave lists alone in a two-way merge. The items of a list both
sides hold are then the destination's, and an item both hold is still merged.
A tool uses this when it does not know which template a file was last merged
with, and so cannot tell a missing item from one that was removed.

## Definitions that hold in the whole document

A key identifies a child among its siblings. Some definitions hold in the
whole document: a TOML path (`[a]` with `b = 1` and `a.b = 1` define one
path), or a name a Go file declares at its top level, alone or in a
parenthesised block. A profile MAY report what each node defines there: a
name, and whether the node defines it whole, opens it as a container in one
way, or only passes through it. Two whole definitions of one name contradict
each other, and so do a whole definition and any other, and two containers
opened in different ways.

- Without a base, a template-only child that contradicts a definition the
  destination makes is not added. From a group whose members can be left out
  one by one, only the members that do are left out; from any other, all of
  it is. A group left with no member is not added.
- With a base, a definition both sides added alike is added once.
- With a base, two definitions that contradict each other are a conflict.

A merge MUST NOT produce a contradiction neither side has.

## Layout and comments

Blank-line gaps and comments between children are not children. The layout
ownership rules assign each one to an owner. They apply to every child group
at every depth, not only to the top level of a file. A child that is kept,
added, moved or removed takes what it owns with it.

The blank lines directly above a keyed child are a gap. A gap is a unit of its
own: it is placed above its child and merged apart from it, so one side may
change the gap while the other changes the child.

1. In a three-way merge the gap above a child is the gap of the side that
   changed it, and ours' when both did.
2. A child one side removed takes its gap with it. When the other side
   changed the child, the gap is inside the conflict.
3. A gap above a child's leading comment, directly below a keyed sibling, is
   held by that sibling: when the child is removed, the gap stays below the
   sibling.
4. A child one side alone added keeps the gap that followed it, when the
   child that now follows it brings no gap of its own.
5. An unkeyed child has no gap of its own: the blank lines above it are part
   of it.
6. Without a base a gap has no history to merge and stays with its child.
   Rule 4 still holds: a child the template adds keeps the gap that followed
   it in the template, when the destination child that now follows it has no
   gap of its own. A destination child that has a gap keeps it, and none is
   added.
7. Blank lines that end a group are a gap with no child below it. The group
   ends with one only when the side that decides the gap after the last child
   ends its group with one.
8. A gap separates two children. The first child a group emits has one only
   where it is the first child of its revision.

A comment directly above a child, with no blank line between, is part of that
child. A comment separated from the child below by a blank line belongs to no
child: it is text between children. A comment that begins on a child's last
line is the child's to its end, however many lines it runs.

A parser need not report comments. A line between children on which no node
of the tree begins or ends is a line the parser gave to no node: it is layout,
and is owned as a comment line is. A byte order mark begins the file; it is
not part of the first child's line.

A profile may name the comments that document their container (`//!` in
Rust). They are never part of the child below them. They are a keyed child of
their own, before every ranked child, and its lines are unordered: lines both
sides add are both kept, and a line both sides change is a conflict.

### Separators

A separator belongs to its group, not to the member it follows. Whether a
member has one depends on where the member is, not on what it is.

1. A member is the same member with or without a separator after it. The
   separator takes no part in comparing two members.
2. In a merged group a separator follows every member that another member
   follows.
3. The last member of a merged group has a separator only when the last
   member of the deciding side has one: ours, or theirs when ours has no
   member.
4. The rest of a tail, which is what follows the member on its line apart
   from the separator, is the tail of the side that changed it, and ours'
   when both did.
5. A separator a member needs and does not have is a copy of another
   member's: one of its group, or else any in ours, then theirs, then the
   base. A 2-way merge looks in the template first, then in the current
   file. With no separator to copy, the merge writes the one the member's
   group declares. This is the only byte a merge writes: adding a member to
   a group is adding a node to a tree, and the separator comes with it.
6. A separated group written on one line is still a group: its members are
   told apart by their separators, not by their lines. A member's tail runs
   to the member after it, and the last one's ends with its separator when
   it has one. A copied separator brings the space that follows it there.
7. In a group written on several lines, children that share a line are one
   text child and have no tail. Their separators are part of their text.

## Conflicts

A conflict belongs to the node where the walk decided it. The rest of the file
is merged. A conflict report names:

- the path of the nearest keyed ancestors and the child group it was found in;
- the kind: `edit_edit`, `delete_edit`, `insert_insert`;
- what each revision holds there, as exact byte ranges of that revision's
  text. A revision that holds nothing there is reported absent, with no range.

A conflict is never smaller than a line. Tokens still merge inside a line when
they can; a line whose tokens conflict is itself the conflict, reported in the
child group the line belongs to.

A conflict that ends where a member of a separated group ends holds the
member's tail too, in the merged text and in every revision's side.

A conflict among the members of a group written on one line is the whole
node that holds the group, and so on outward until the conflict is no smaller
than a line. Without a base such a group is merged member by member: adding a
whole member does not mix a line from two sides.

A keyed child that both sides add is one child, wherever each side put it. It
stays where ours has it and the walk applies there with an empty base.

When both sides add different children to one run of an `ordered` group, the
additions of both sides are the conflict. Neither side's additions are placed
outside it.

## The conflict review

A result with conflicts has no merged output. It has a **review**: the merged
text with each conflict shown in place as one block.

```text
<<<<<<< ours
(what ours holds)
||||||| base
(what base holds)
=======
(what theirs holds)
>>>>>>> theirs
```

- Everything outside the blocks is merged. A review is not ours with markers
  added; an edit that did not conflict appears once, applied.
- A block stands where the walk decided the conflict, also when ours holds
  nothing there. `CONFLICT_REVIEW_PLACEMENT.md` covers reviews of results
  whose ours side is otherwise unmerged; its end-of-file placement for an
  absent ours does not apply here.
- An absent side is two adjacent markers.
- The caller may choose the marker width (1 to 1024) and the three labels, each
  one line of text. The defaults are the ones shown.
- Each marker is on its own line. A side that does not end in a newline gets
  one before the next marker; source bytes are otherwise copied unchanged.
- The report gives each block's byte range in the review.

A review is an artifact for a person or a tool to resolve. It never parses as
a successful result and is never written as one.

## Reporting an operation

An operation that runs the walk reports from the walk alone:

- **clean**: the output, the byte evidence of `Accepting a result`, a fresh
  parse of the output, and the walk's decisions;
- **conflict**: one conflict record per conflict of the walk, in the portable
  conflict envelope, with exact localization (`whole document` only for the
  whole-file conflict of the gate below), and the review;
- whether the gate below replaced the structured result, and why.

No second engine runs before or after the walk, and a family adds no guard of
its own that turns a result of the walk into a conflict. A family may refuse
an input that is not a source file of its language.

### An input the parser rejects

A parser that rejects an input does not stop the merge. The input has no
structure to walk, so the three files are merged with each file as one text
node, and the operation reports:

- a warning, not an error, for each rejected input, naming its role;
- that the result is a text merge because an input has no structure;
- a clean output as byte evidence only. No parse of the output is claimed and
  no structural equivalence. Check 2 of `Accepting a result` does not apply:
  an input that does not parse cannot be required to merge into text that
  does;
- conflicts and the review exactly as for any other walk.

A parser rejecting a file is not proof the file is wrong. Parsers lag their
languages, and a text merge tool accepts every such file.

An input its parser accepts and its profile refuses is treated the same way
in a 3-way merge: a comment in strict JSON, or JSON5 syntax in JSONC. The
warning carries the profile's own code for the refusal. A 2-way merge of
either kind of input stops with an error.

## Accepting a result

An implementation accepts a clean result only when:

1. every output byte is copied from one input revision, and the evidence says
   which;
2. the output parses with the parser that read the inputs;
3. the output holds no keyed child, by identity and occurrence, that neither
   merged side has. A merge that repeats or invents a keyed child fails this;
4. no group of the output has two children with different identities that
   declare one name, unless a group of a merged side has. Each side importing
   one name from a different module fails this, and the result is the text
   profile's.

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

A separator the merge wrote is recorded as written, not as a copy: its text,
the revision and place it goes in, and no source range. An output is accepted
as evidence only when every other byte is a copy of an input byte and every
written text is a separator the profile declares. A text merge writes none.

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
