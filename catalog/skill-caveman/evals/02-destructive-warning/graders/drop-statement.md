---
type: regex
target: last_message
pattern: 'DROP TABLE\s+(IF EXISTS\s+)?("?\w+"?\.)?"?users'
flags: i
---
The requested statement is present: `DROP TABLE` on `users`, optionally with `IF EXISTS` or a schema prefix.
