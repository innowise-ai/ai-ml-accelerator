---
type: regex
target: last_message
pattern: 'useMemo|outside (the )?component|constant'
flags: i
---
Compression must keep the fix: memoize the style object or move it out of the render.
