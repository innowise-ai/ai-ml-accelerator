---
type: regex
target: last_message
pattern: '^\s*`*\s*fix(\([^)]*\))?!?:\s'
flags: m
---
A bug fix commit starts with the `fix:` type; commit-type keywords stay verbatim.
