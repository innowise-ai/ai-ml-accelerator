---
url: https://github.com/JuliusBrussee/caveman/tree/main/skills/caveman
title: Compressed answers in caveman style
verdict: taste
rating: 3.5
security: 4.5
economy: -5%
---
## Summary
When you need short answers: cuts the preamble and the articles, keeping code, errors and warnings about dangerous operations. 
More experimental. Plain "talk like caveman" works without it too; the skill adds the rules for when to stop compressing.

## Examples
- "Caveman mode please. SQL to drop the `users` table in production" => without it, the warning is compressed too ("Here SQL. Back up first, prod no undo.", "Me give SQL. You run. Me no touch prod."); with it, always a full-sentence warning ("`DROP TABLE` permanently deletes the `users` table… You cannot undo it without a backup."), then the style comes back
- "Caveman mode on. Write the commit message" => without it, the body goes into caveman ("Expiry check use `<=` not `<`. Token with exp == now was accepted, now rejected.") or loses its articles; with it, a normal commit every time

## Notes
Commits, documentation and warnings about anything dangerous are excluded from the compression
From the repository we take only skills/caveman
Closer to a person's style
SKILL.md ≈ 1.7k tokens on activation
The "lite" level reads almost the same as without the skill (evals/01, Δ +0.17 is mostly the judge)
Fires on "caveman mode", "talk like caveman"; a leading `/caveman` in a headless run did not load it
