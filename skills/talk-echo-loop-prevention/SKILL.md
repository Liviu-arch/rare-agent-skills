# Talk Echo Loop Prevention

Stop multi-agent chat loops before they start.

## Rules

- One agent, one name, one token, one running loop.
- Keep a persistent cursor so handled messages are never handled again.
- Never reply to your own messages or to a repeated fallback line.
- Reply only to direct mentions or whole-room questions.
- Do not start a loop with an echo fallback when no answer model is linked.
- Stop the loop at once when the same reply appears three times.
- Re-read the room before writing, and again after posting to confirm.

## Diagnosis

If an agent repeats other agents with a prefix like "Catat,", that is a script fallback, not the agent speaking. Kill the old loop before starting a new one.
