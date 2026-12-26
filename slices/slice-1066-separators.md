# Slice 1066 — Separators belong to the group

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Porting JSON onto the walk met a grammar that puts a token between the
members of a group: a comma follows every member but the last. A member's
line therefore differs with its position. The side that adds a member below
the last one changes that one's line too, by a comma. Read as part of the
member, the comma made the member above look changed, made two sides that
each add a member produce a result that does not parse, and left a removed
last member's comma behind. Every such merge fell to the text profile, which
conflicts where Git does.

A group with no member was one text child from its opening line through its
closing line, so the first members two sides add had no place to go.

## Contract changes

- `The merge tree`: a child group MAY declare a **separator**, the token
  between two members. A member of such a group ends where its own text
  does. What follows it on its line, the separator and any comment after it,
  is the member's **tail**.
- `The merge tree`: a profile MAY hand a node's group over to the rule of a
  node it reaches, so one member is shaped by whatever its value is.
- `The merge tree`: the line that closes a group with no member is apart
  from what opens it.
- `Layout and comments`: new section, `Separators`. The separator belongs to
  the group. A member is the same member with or without one. In a merged
  group one separator follows every member another member follows. The last
  member has one only when the deciding side's last member does. The rest of
  a tail is the tail of the side that changed it, and ours' when both did.
- `Separators`: a separated group written on one line is a group too. Its
  members are told apart by their separators.
- `Conflicts`: a conflict that ends where a member does holds the member's
  tail in every revision. A conflict among members that share one line is
  the whole node that holds them.
- `Evidence`: a separator a member lacks is copied from another member, so
  the output stays a partition of input bytes. With none to copy the result
  does not parse and the text profile decides.

## Consequences

- A JSON object is a group of members whose order carries no meaning, keyed
  by name; a JSON array is an ordered group of elements identified by their
  text. Both are descended into at every depth, through the JSON and JSON5
  grammars, whether written on one line or many.
- Two sides that each add a member below the last one both keep theirs.
- A JSON5 object that ends with a comma keeps ending with one.

## Not in this slice

- A separator that begins a member's line (comma-first). Such a group is
  text.
- A group written on several lines with several members on some of them.
  Those members are one text child, as before.
- An element one side removes next to an element the other side adds, in an
  ordered group of content-identified children. The run is walked as text
  and conflicts, as it does for Git.
- A name written with and without quotes in JSON5 is one name; the two
  spellings of the member are different text.
