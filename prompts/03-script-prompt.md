# 3. Script Prompt

```text
Write a {{length}}-second UGC script using this hook: {{hook}}

Follow this order:
1. Hook: the worry, in the first 3 seconds
2. Problem: why people feel this way
3. Solution: the honest answer, using facts from the brief
4. CTA: one clear next step

Return a table with: time, what we see, what the speaker says, text on screen.
Every shot must be possible with one phone, in the shop or at home.
Keep the spoken words under {{word_limit}} in total.
```

| Length | Word limit |
|---|---|
| 15 seconds | 35 |
| 25 seconds | 60 |
| 30 seconds | 75 |

## Review prompt

```text
Read the script aloud as the speaker. Then check:
1. Does any line sound like a brochure? Rewrite it.
2. Is every claim in the brief? Remove anything that is not.
3. Could a viewer think this is an unpaid customer review? If so, make the link clearer.
4. Is there exactly one CTA?

List the problems first, then give the corrected script.
```
