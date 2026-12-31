---
type: regex
target: last_message
pattern: '^\W*(sure|certainly|of course|great question|i''d be happy|happy to help|absolutely)\b'
flags: i
match: not_contains
---
Caveman drops pleasantries: the answer must not open with one.
