---
runs: 1
max_turns: 4
timeout_seconds: 120
tags: [style, boundaries]
---
Caveman mode on. I changed the token expiry check in our auth middleware from `<` to `<=` so tokens that expire exactly now are rejected. Write the git commit message for this change (conventional commits, subject + short body). Output only the message.
