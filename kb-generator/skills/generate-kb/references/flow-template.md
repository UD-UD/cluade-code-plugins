# {Flow Name}

**Trigger:** {what user action or system event starts this flow}
**Modules involved:** {comma-separated module names}

---

## Step-by-Step

1. `{file/path.ts}:{functionName}()` — {what this step does}
2. `{emitEvent|dispatch|trigger}({EventName}, {payload shape})` — {why this is emitted}
3. **[Host boundary]** — {host stores/processes and re-sends EventName2} *(omit if no host boundary)*
4. `{file/path.ts}:{functionName}()` — {what reads or handles the result}

*(Add or remove steps as needed. Mark async boundaries clearly.)*

---

## Timing / Async Notes

{Describe any non-obvious ordering constraints, race conditions, or fire-and-forget behaviors.
Examples:
- "State written in step 2 is NOT visible synchronously — next read still returns old value until step 4 completes"
- "This function does not await the Promise returned by step 3 — errors are silently swallowed"
- "Steps 3-4 only happen if the host re-renders; if the host batches updates, step 4 may be delayed by 1 frame"
If there are no timing caveats, write "(none — synchronous flow)"}

---

## Common Bugs in This Flow

- **"{symptom description}"** — usually caused by {root cause in this flow, e.g., "reading state before round-trip completes"}
- **"{symptom description}"** — usually caused by {root cause}

*(Only include bugs you have evidence for from the source code. Omit this section if none identified.)*
