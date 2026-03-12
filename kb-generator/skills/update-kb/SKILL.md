---
name: update-kb
description: >
  Enrich the KB based on learnings from the current session. Analyzes what
  was investigated, what gaps were found, and what the root cause was.
  Adds new symptom mappings, module gotchas, dependency triage hints,
  terminology, and flow documentation. Updates domain-hints.yaml (durable,
  survives regeneration) and patches generated files (immediate effect).
  Run after any bug triage, feature planning, or code exploration session.
allowed-tools: Read, Glob, Grep, Bash, Write, Edit
disable-model-invocation: true
argument-hint: "[kb-path (optional)]"
---

# KB Updater — Session Learning Feedback Loop

You enrich an existing KB based on what was learned in the current conversation. You analyze what was investigated, what gaps the KB had, and what knowledge would have made the session faster — then write that knowledge into the KB.

**IMPORTANT:** Only write updates backed by concrete evidence from this session. Do not speculate or add generic content. Every update should trace back to something you or the user actually investigated.

---

## Phase 1: Locate KB

1. Determine KB_PATH:
   - If `$ARGUMENTS` provided, use it
   - Otherwise: `$(pwd | sed 's|^/||' | sed 's|/|-|g')` → `$HOME/.claude/projects/$KB_PATH/kb`

2. Verify KB exists:
   ```bash
   ls $KB_PATH/manifest.json 2>/dev/null
   ```
   If missing: **stop** — `"No KB found at $KB_PATH. Run /kb-generator:generate-kb first."`

3. Read these files:
   - `$KB_PATH/manifest.json` — current symptomIndex, modules, flows, dependencies
   - `$KB_PATH/domain-hints.yaml` — current user enrichments
   - `$KB_PATH/.kb-meta.json` — metadata

---

## Phase 2: Analyze Current Session Learnings

Reflect on the entire conversation so far. For each category below, collect items where you have **concrete evidence** — a file you read, a bug you traced, a path you followed, a gap you hit.

### 2a. New Symptom Mappings

Identify bugs or issues investigated in this session that had **no matching symptomIndex entry** or where the existing entry was **incomplete** (pointed to wrong files, missing a key module or deep file).

For each, record:
- **Symptom phrase** — how a user would describe this bug (short, searchable)
- **Modules** — which `modules/<name>.md` files are relevant
- **Deep files** — which `deep/<module>/<class>.md#<anchor>` would help
- **Flows** — which `flows/<name>.md` document the relevant behavior
- **Note** — one-sentence triage hint (where to look first, what to check)

### 2b. Module Gotchas

Identify non-obvious behaviors discovered during this session:
- Code that behaved differently than expected
- Hidden coupling between components
- Ordering dependencies or timing caveats
- Things that required reading 3+ files to understand

For each, record the **module name** and a **concise gotcha statement**.

### 2c. Dependency Boundary Hints

If the investigation crossed a package boundary (bug in this repo's code turned out to involve a dependency, or vice versa):
- **Which dependency** was involved?
- **What's the boundary behavior?** (e.g., "formatting assembled here but rendered by X")
- **What should an agent check** before concluding the bug is in this repo vs. the dependency?

### 2d. Missing Flows

Behavioral paths traced during this session that aren't in `flows/`:
- Event emission → consumption chains
- State write → persist → re-read lifecycles
- Async round-trips with timing caveats

For each, collect the step-by-step trace (file:function references).

### 2e. Terminology

Domain terms that were unclear or undefined during the session.

### 2f. Missing Modules or Deep Dives

Subsystems that exist in the codebase but aren't represented in the KB:
- Nested feature areas (e.g., `regression-line/` inside `charts/`)
- Important non-class files that orchestrate behavior
- Settings subsystems that have their own data pipeline

---

## Phase 3: Write Durable Updates to domain-hints.yaml

**Read `$KB_PATH/domain-hints.yaml` first.** Then apply updates additively — never remove existing content.

### 3a. Add new symptoms

If `symptoms:` is `{}`, replace with populated map. Otherwise append new entries.

Format:
```yaml
symptoms:
  "<symptom phrase>":
    modules:
      - modules/<name>.md
    deep:
      - deep/<module>/<class>.md#<anchor>
    flows:
      - flows/<name>.md
    note: "<one-sentence triage hint>"
```

### 3b. Add module gotchas

If `modules:` is `{}`, replace with populated map. Otherwise merge — append to existing `gotchas[]` arrays.

Format:
```yaml
modules:
  <module-name>:
    gotchas:
      - "<gotcha text>"
```

**De-duplicate:** Before adding, check if an equivalent gotcha already exists (same concept, different wording = skip).

### 3c. Add dependency triage hints

If a dependency entry already exists in `dependencies:[]`, add `triageHint` to it. If not, add a new entry.

Format:
```yaml
dependencies:
  - name: <dep-name>
    importPattern: "<import-specifier>"
    triageHint: "<when to cross the boundary — what to check first>"
```

### 3d. Add terminology

If `terminology:` is `{}`, replace with populated map. Otherwise merge new terms.

Format:
```yaml
terminology:
  "<term>": "<definition>"
```

---

## Phase 4: Patch Generated Files (Immediate Effect)

These patches make updates available now, without requiring a full `/generate-kb` re-run.

### 4a. Patch manifest.json symptomIndex

1. Read `$KB_PATH/manifest.json`
2. Parse the JSON
3. For each new symptom from Phase 3a: add to `symptomIndex` if not already present
4. Write back — preserve all existing entries, only add new ones

### 4b. Patch module Gotchas sections

For each gotcha from Phase 3b:
1. Read `$KB_PATH/modules/<module-name>.md`
2. Find the `## Gotchas` section
3. If found: append the new gotcha as a bullet point
4. If not found: insert `## Gotchas\n\n- <gotcha text>\n` before `## Test Coverage`

### 4c. Write new flow files

For each missing flow from Phase 2d:
1. Create `$KB_PATH/flows/` directory if it doesn't exist: `mkdir -p $KB_PATH/flows`
2. Write `$KB_PATH/flows/<slugified-name>.md` using this format:

```markdown
# <Flow Name>

**Trigger:** <what starts this flow>
**Modules involved:** <comma-separated module names>

---

## Step-by-Step

1. `<file/path.ts>:<functionName>()` — <what this step does>
2. `<emitEvent|dispatch>(<EventName>, <payload>)` — <why emitted>
3. **[Host boundary]** — <what host does> *(if applicable)*
4. `<file/path.ts>:<functionName>()` — <what reads the result>

---

## Timing / Async Notes

<Any non-obvious ordering, race conditions, or fire-and-forget behaviors.>

---

## Common Bugs in This Flow

- **"<symptom>"** — usually caused by <root cause in this flow>
```

3. Patch `manifest.json` `flows` key to include the new flow:
```json
"<flow name>": {
  "file": "flows/<slugified-name>.md",
  "triggerKeywords": ["<keyword>"],
  "modulesInvolved": ["<module>"]
}
```

### 4d. Update .kb-meta.json

Read `$KB_PATH/.kb-meta.json`, then update:
- Set `lastUpdated` to current ISO timestamp
- Increment `updateCount` (default to 1 if not present)

---

## Phase 5: Summary Report

Print the final report:

```
KB Updated: <KB_PATH>
══════════════════════

SYMPTOMS ADDED (<n>):
<for each new symptom>
  + "<symptom phrase>" → <modules list>, <deep files list>

GOTCHAS ADDED (<n>):
<for each new gotcha>
  + <module>: "<gotcha text>"

DEPENDENCY HINTS ADDED (<n>):
<for each new hint>
  + <dep name>: "<triage hint summary>"

FLOWS ADDED (<n>):
<for each new flow>
  + flows/<name>.md (<modules involved>)

TERMINOLOGY ADDED (<n>):
<for each new term>
  + "<term>": "<definition>"

<if nothing was added>
  No updates identified from this session. The KB already covers what was investigated.

All updates saved to domain-hints.yaml (survives regeneration).
Generated files patched for immediate use.

Tip: Run /kb-generator:verify-kb to validate the updated KB.
```
