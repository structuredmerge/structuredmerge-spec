# Slice 1072 — Definitions that hold in the whole document

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`
- **Amends:** `The walk`, `Without a base`

## Problem

The walk pairs children of one group. `serde = { ... }` in `[dependencies]`
and the table `[dependencies.serde]` are in different groups and define one
path, so a merge kept both and wrote a file no TOML reader accepts. Go's
`import "os"` and `import ("os")` failed the same way.

Two more cases had no rule. With the template preferred, a template child that
declares a name the destination declares under another identity was dropped:
the preference was ignored. And a template's `private` was added with no
method below it.

## Contract changes

- New section, `Definitions that hold in the whole document`.
- `Without a base`: a preferred template's child replaces the destination's
  that declares the same names, and a child that only heads a section is added
  only with a child of that section.

## Consequences

- A two-way merge that prefers the destination still keeps every destination
  byte.
- In a three-way merge the same import added by both sides, once alone and
  once in a block, appears once.
- What a Go function declares inside itself is not a definition of the file.
