# Slice 1070 — An input the profile refuses is merged as text

- **Status:** Proposed
- **Parent contract:** `RECURSIVE_MERGE_CONTRACT.md`

## Problem

Some inputs parse and are still not files of the requested dialect: a
comment in strict JSON, JSON5 syntax in JSONC. The parser reads a superset.
A 3-way merge of such a file failed, where a text merge tool would have
merged it. An input the parser rejects is already merged as text with a
warning.

## Contract changes

- `An input the parser rejects`: an input its parser accepts and its profile
  refuses is treated the same way in a 3-way merge. The warning carries the
  profile's own code for the refusal and names the source.

## Consequences

- The result is a text merge: byte evidence only, no parse of the output
  claimed.
- One warning per refused source.

## Not in this slice

- 2-way merges. They stop with an error on input that is rejected or
  refused.
