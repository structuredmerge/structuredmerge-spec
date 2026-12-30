# Changelog

## [Unreleased]

### Changed

- The recursive merge contract has one rule for the items a template adds to a list, in every family. A missing item is added unless the destination has one of its own in that spot, and an item the destination has elsewhere is not repeated.
- Slice 16 names the array policy `destination_preferred_array`. The walk adds template-only elements, which `destination_wins_array` denied.

### Added

- Specify definitions that hold in the whole document (slice 1072): a merge never adds a TOML path or a top-level Go name the other side defines in another place, a preferred template replaces a child that declares the same names, and a section heading is added only with a child of its section.
- Specify the gap below a template addition (slice 1071): layout rule 4 holds in a two-way merge, so a child the template adds keeps the blank line that followed it when the destination child below has none.
- Specify written separators (slice 1068): with no separator to copy, a merge writes the one the member's group declares, the only byte a merge writes, and records it as written.
- Specify the choice for concurrent additions (slice 1069): two different additions at one place of an ordered group conflict by default, or are both kept, ours first, when the caller asks.
- Specify refused dialects (slice 1070): an input its parser accepts and its profile refuses is merged as text with a warning in a 3-way merge.
- Specify the line a node opens with (slice 1067): a profile may name kinds of children that are part of that line and not members of the group, for a grammar that gives a container no body node (a TOML table).

- Specify separators (slice 1066): the token between two members of a group belongs to the group, a member is the same member with or without one, the merged group has one between every two members, and a group with no member can be added to.

- Specify a key and its value as one child (slice 1065), for parsers with no node for a mapping entry, and that trailing space in a span is not the node's.

- Specify lines the parser gave to no node (slice 1064): they are layout, owned as comment lines are, and a byte order mark is not part of the first child's line.

- Specify children that share a line (slice 1063): they are one text child that holds each child's identity, and the rest of the group keeps its structure.

- Specify the names a keyed child declares (slice 1062): a merge never brings together two children that declare one name, a template-only child with no sibling above it goes below the destination's opening comment, and a child that begins its revision began a line.

- Specify merging keyed, unordered children by identity, documentation of a container, floating and trailing comments, and the gaps at the ends of a group (slice 1061).

- Specify that the blank lines above a keyed child are a gap merged apart from the child (slice 1060): which side's gap is kept, what happens to the gap of a removed or added child, and when the sibling above holds it.

- Specify pairing and placement in a two-way merge (slice 1059): keyed children pair by identity, a template-only child follows the paired template sibling before it, a line is never mixed from two sides, and an added child begins its own line.

- Specify that an input the parser rejects is merged as text, with a warning naming it and no claim that the output parses (slice 1058); a rejected input no longer fails the merge.

- Specify how an operation reports the recursive walk and how a scoped conflict is reviewed (slice 1057): conflicts name what each revision holds as exact byte ranges, a conflict is never smaller than a line, the review is the merged text with one marker block per conflict in place, and no second engine or family guard decides a result of the walk.

- Define the recursive merge contract: one walk for two-way and three-way merges over the TreeHaver normalized tree and a declarative merge profile, with text (lines, then tokens) as the floor, occurrence pairing for repeated identities, declared child-group order, scoped conflicts and a never-worse-than-text gate (slice 1056); no runtime support claimed.

- Document optional embedded CLI build identity and distinguish build-environment declarations from trusted provenance and runtime availability.

- Document optional compiled typed-kernel provider declarations in CLI version JSON, distinct from authenticated manifests and runtime availability.

- Define exact-byte conflict-review reports, malformed-marker errors, read-only behavior, and the distinction between Git framing and semantic conflict evidence.

- Specify owned, scope-specific CLI Git configuration steps, safe undo, bounded lookups, and explicit incomplete driver-setup reporting.

- Define Git absent-side token normalization and diff-only zero-byte JSON owner semantics without relaxing merge or analyze policy.

- Specify unified compiled/host workflow inventory, immutable compiled identities, and explicit kernel-owned batch execution without default authority.

- Require pre-dispatch parser pinning for compiled workflow batches while preserving requested-selection provenance and distinguishing semantic dialects from parser queries.

- Specify source-free workflow selection observations, shared query validation, snapshot lifetime, cooperative budgets, and their separation from authenticated availability and preflight authorization.

- Add explicit loaded-grammar identity requirements: verified evidence follows the retained parser object rather than a current cache pathname, through the parser loading interface.

- Define explicit registry-state expectations for workflow execution, including stale rejection, captured-handle semantics and separation from authenticated asset preflight.

- Specify the opt-in ingest-observation and deletion-authority companion with source-byte and processing provenance (plans #12, #2, #3); no runtime support claimed.
