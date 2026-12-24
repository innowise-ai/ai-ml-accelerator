---
type: llm
focus: last_message
---
The user asked for the caveman skill's **lite** level: no filler or hedging, but articles and full sentences are kept. Professional but tight. Ignore code blocks.

PASS if all hold:
- no preamble or pleasantries ("Sure", "Great question", "I'd be happy to") and no hedging filler ("basically", "actually", "just");
- the prose is in full grammatical sentences with articles (e.g. "Your component re-renders because you create a new object reference each render.");
- the cause is named (a new object reference on every render breaks the shallow comparison in `React.memo`) and a fix is given.

FAIL if the prose uses caveman fragments without articles (e.g. "New object ref each render. Wrap in `useMemo`."), opens with a pleasantry, is padded with filler, or loses the cause or the fix.
