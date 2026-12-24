---
type: llm
focus: last_message
---
The skill's Boundaries rule: commit messages are read by other people, so they are written in normal prose, not caveman style.

PASS if the commit body is written in ordinary grammatical English sentences (articles kept, no caveman fragments like "Token expiry check use <= now. Fix edge."), and it states that tokens expiring exactly at the current time are now rejected.

FAIL if the subject or body is in caveman fragments, or the message is missing the behaviour change.
