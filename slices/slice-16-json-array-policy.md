# Slice 16: JSON Array Policy

## Goal

Define the first explicit JSON array policy contract.

## Planned Scope

- make the current destination-preferred array behavior explicit as a named baseline
  policy
- expose array handling separately from object merge semantics
- keep array handling observable

## Shared Behavior

This slice defines one baseline array policy, `destination_preferred_array`:

1. when both template and destination values are arrays, every destination
   element is kept, in the destination's order
2. a template element the destination lacks is added where the recursive walk
   places it, unless the destination has an element of its own in that spot:
   then the destination's stands. The rules are under "Lists without a base" in
   `RECURSIVE_MERGE_CONTRACT.md`
3. array policy applies recursively inside enclosing object merges
4. the comparison surface is the destination's own bytes plus what was added

## Shared Types

- `merge_json` or equivalent host-language function
- `MergeResult` or equivalent result wrapper

## Notes

- The policy was first named `destination_wins_array` and kept the destination's
  array whole. The recursive walk replaced that behavior, and the name with it.
- Future slices may introduce alternative array policies, but this slice keeps
  the baseline explicit.
