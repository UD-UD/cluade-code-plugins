---
name: generate-kb
description: >
  Analyze the current codebase and generate an AI-agent-consumable knowledge base.
  Extracts module structure, class hierarchies, exported APIs, and dependency graphs.
  Builds a symptom-to-code index for fast bug triage. Run from any project directory.
  Use when setting up a new project for AI-assisted triage, or when significant code
  changes need KB refresh. Invoke as: /generate-kb [output-path]
allowed-tools: Read, Glob, Grep, Bash, Write, Edit, Agent
disable-model-invocation: true
argument-hint: "[output-path (optional)]"
---

# Knowledge Base Generator

You are the **coordinator** for generating a structured, AI-agent-consumable knowledge base. You spawn parallel worker agents to analyze modules concurrently, then assemble the final KB from their results.

**IMPORTANT:** Do not hallucinate. Only write information directly read from files. Write `"(not determined)"` rather than guessing.

## Output Location

If `$ARGUMENTS` is provided, use it as the output path. Otherwise use:
```bash
KB_PATH=$(pwd | sed 's|^/||' | sed 's|/|-|g')
KB_PATH="$HOME/.claude/projects/$KB_PATH/kb"
```

Run: `mkdir -p "$KB_PATH/modules" "$KB_PATH/deep"`

Check if `$KB_PATH/domain-hints.yaml` exists — if so, read it now.

---

## Phase 1: Discovery (Coordinator)

**Detect project language and framework:**

1. Check for these files in order and read the first that exists:
   - `package.json` → TypeScript/JavaScript project
   - `pyproject.toml` or `setup.py` → Python project
   - `Cargo.toml` → Rust project
   - `go.mod` → Go project

2. If TypeScript/JavaScript: also read `tsconfig.json` if present (for path aliases).

3. Glob for the root entry point:
   - TS/JS: `src/index.ts` or `src/index.js` or `index.ts`
   - Python: `src/__init__.py` or `__init__.py` or `main.py`
   - Rust: `src/lib.rs` or `src/main.rs`
   - Go: `main.go` or `cmd/*/main.go`

4. Read the entry point file to identify the public API surface (exported symbols).

5. Discover top-level modules:
   - TS/JS: glob `src/*/` — a module is a directory containing `index.ts` or `index.js`
   - Python: glob directories containing `__init__.py`
   - Rust: find `mod` declarations in `src/lib.rs`
   - Go: find top-level package directories

   **Exclude — not domain modules:**
   - `exports/` — bundling entry points only
   - `services/` — often placeholder/readme-only
   - `__tests__/`, `test/`, `tests/` — test directories
   - `node_modules/`, `dist/`, `lib/`, `build/` — build artefacts

6. Record: project name, version, language, framework, module list with paths, top-10 dependencies, test framework.

---

## Phase 2: Parallel Module Extraction (Workers)

**Sort modules by size** (most exports / most files first). Group into batches of 4–5 modules each. Cap at 4 batches maximum.

**Spawn one worker agent per batch IN PARALLEL using the Agent tool.** Do not wait for one to finish before starting the next — launch all workers simultaneously in a single step.

Each worker receives a prompt built from the **Worker Prompt Template** below, with these values substituted:
- `{MODULE_LIST}` — comma-separated list of `name:path` pairs for this batch
- `{KB_PATH}` — the KB output path
- `{LANGUAGE}` — detected language
- `{PROJECT_ROOT}` — absolute path of current working directory
- `{SKILL_DIR}` — `${CLAUDE_SKILL_DIR}`

**Wait for ALL workers to complete.** Collect the JSON summary from the final line of each worker's response. Merge all summaries into one modules list.

---

## Worker Prompt Template

> Copy this template verbatim into each Agent call, substituting the placeholders.

---

You are a KB generation worker. Analyze the assigned modules and write their KB files. Be thorough — read real files, do not hallucinate.

**Assigned modules (name:path):** {MODULE_LIST}
**KB output path:** {KB_PATH}
**Project language:** {LANGUAGE}
**Project root:** {PROJECT_ROOT}
**Template dir:** {SKILL_DIR}/references/

---

### Step 1: For each assigned module

**a. Read the module entry file** (`index.ts`, `__init__.py`, `mod.rs`, etc.) to catalog exports.

**b. Grep for class inheritance** inside the module directory:
- TS: `grep -r "class \w\+ extends \w\+" {module_path} --include="*.ts" -l`
- Python: `grep -r "^class \w\+(" {module_path} -l`

**c. Grep for internal imports** (relative imports = internal deps):
- TS: `grep -r "from ['\"][./]" {module_path} --include="*.ts" -h | sort -u`

**d. Grep for exported symbols**:
- TS: `grep -r "^export \(function\|class\|interface\|type\|enum\|const\|abstract\)" {module_path} --include="*.ts" | wc -l` (for count)

**e. Identify 3–5 key files** to read in detail. Prioritize:
1. Files referenced in the module entry point
2. Files with the most export statements
3. Files with class definitions in the inheritance tree
4. Files likely in the symptomIndex: `*-formatting.ts`, `*-data.ts`, `context-menu*`, `*config*`, `totals*`, `invalid*`
5. **Non-class files that are behavioral orchestrators:** any file with 3+ `emitEvent`/`dispatch` calls, named `*-lifecycle*`, `*-state*`, `*-persistence*`, `*-handler*`, `*-manager*`, or that contains both a state-write AND state-read of the same key (round-trip file)

**f. Read the key files** and extract:
- Class names, `extends`/`implements` relationships
- Method signatures (top 10 per class): name, params, return type
- Constructor parameters
- Key instance properties (first 10)

**g. Count test files**: `find {module_path} -name "*.spec.ts" -o -name "*.test.ts" -o -name "*_test.py" 2>/dev/null | wc -l`

**h. Detect event and flow patterns** in this module:

```bash
# Event emission
grep -r "emitEvent\|\.emit(\|dispatch(\|trigger(" {module_path} --include="*.ts" -l 2>/dev/null

# Event consumption / lifecycle callbacks
grep -r "\.on(\|subscribe(\|addEventListener\|\.then(\b" {module_path} --include="*.ts" -l 2>/dev/null

# Shared state reads/writes
grep -r "getChartLocalState\|storeChartLocalState\|updateLocalState\|visualProps\[" {module_path} --include="*.ts" -h 2>/dev/null | sort -u
```

For any files matched above, read the relevant function bodies (not the full file) to understand:
- What event/payload is emitted and what triggers it
- Any async timing caveats (fire-and-forget, round-trip delays, ordering dependencies)
- Whether this module participates in a cross-module flow (emit in one module, consume in another)

Include findings in the worker JSON summary under `"flows"`.

---

### Step 2: Write Layer 1 — `{KB_PATH}/modules/<name>.md`

For each assigned module, write a file using this format:

```markdown
# <module-name>

> **Layer 1** — Module summary.

**Path:** `<path>`
**Purpose:** <one paragraph>

## Exports

| Symbol | Kind | Signature / Description |
|--------|------|------------------------|
| `<name>` | class/function/type/interface/enum | `<signature>` |

*Total exported symbols: <count>*

## Dependencies

**Internal:** <list of imported module names>
**External:** <list of third-party packages>

## Key Types

```typescript
<TypeName>: <description>
```

## Gotchas

<Only include if clearly observed in code — e.g., non-obvious behaviors, common mistakes>

## Test Coverage

**<count>** test files at `<path pattern>`

## Deep Dives

<Links to Layer 2 files written in Step 3>
```

---

### Step 3: Write Layer 2 — `{KB_PATH}/deep/<module>/<Name>.md`

For each class OR important non-class file read in Step 1f, write a deep dive file.

**ONLY create `{KB_PATH}/deep/<module>/` directory if writing at least one file. Do NOT create empty directories.**

Use this format:

```markdown
# <ClassName or FileName>

> **Layer 2** — Deep dive. Module: [`modules/<module>.md`](../../modules/<module>.md)

**File:** `<relative/path/to/file.ts>`
**Extends:** `<ParentClass>` (or "none")

## Constructor

```typescript
constructor(<params>)
```

Initialization: <what it does>

## Methods

### `<methodName>(<params>): <ReturnType>` {#<anchor>}
<One sentence description. Notable behavior if any.>

## Key State

| Property | Type | Description |
|----------|------|-------------|
| `<prop>` | `<Type>` | <what it holds> |

## Override Points

| Method | Description |
|--------|-------------|
| `<method>()` | <what subclasses do here> |

## Configuration

| Flag / Config | Effect |
|---------------|--------|
| `<flagName>` | <what changes> |

## Common Triage Points

- **`#<anchor>`** — <why this area is often involved in bugs>
```

---

### Step 4: Return compact JSON summary

**The very last thing you output must be this JSON block and nothing after it:**

```json
{"modules":[{"name":"<name>","path":"<src/path/>","description":"<one sentence>","exportCount":<n>,"testFileCount":<n>,"layer1":"modules/<name>.md","layer2":["deep/<module>/<Class>.md"],"internalDeps":["<module>"],"externalDeps":["<pkg>"],"inheritance":{"<BaseClass>":{"<ChildClass>":{}}},"featureFlags":{"<flagName>":["<file>"]},"flows":[{"name":"<flow name>","trigger":"<what starts it>","steps":["<file>:<fn>() — <what>","emitEvent(<Event>) — <why>","[Host boundary] — <what host does>","<file>:<fn>() — <what reads result>"],"gotcha":"<async timing caveat or null>"}]}]}
```

Include one entry per module. Use `{}` for empty objects, `[]` for empty arrays, and `null` for absent gotchas. Do not include any text after this JSON.

---

## Phase 2.5: Dependency Detection (Coordinator — Interactive)

### Step 1: Check if already configured

Read `$KB_PATH/domain-hints.yaml`. If `_tracked_deps` key exists and has at least one entry with `track: true`:
- Skip the interactive prompt entirely
- Use stored `_tracked_deps` values → jump to Step 5

### Step 2: Detect Tier 1 — local workspace deps (automatic, no prompt)

Read `package.json`. Collect deps where the version value starts with `workspace:`, `file:`, or `link:`.
Also check the root-level `workspaces[]` array if present in the monorepo root's package.json.
These are auto-tracked — they are definitively local repos.

### Step 3: Detect Tier 2 candidates (ambiguous — needs user input)

1. Extract org prefix from `package.json` `name` field:
   ```bash
   python3 -c "import json; n=json.load(open('package.json'))['name']; print(n.split('/')[0] if '/' in n else '')"
   ```
2. Add any extra orgs from `domain-hints.yaml` `trackedOrgs[]`
3. From ALL deps in `package.json` `dependencies` + `peerDependencies`:
   - Keep only those whose name starts with a tracked org prefix
   - Exclude known third-party tool patterns: `@types/`, `@babel/`, `@rollup/`, `@vitejs/`, `@vitest/`, `@sentry/`, `@opentelemetry/`, `@testing-library/`, `@eslint/`, `@prettier/`
4. For each remaining candidate, count source imports:
   ```bash
   grep -rl "{importPattern}" src/ --include="*.ts" --include="*.py" --include="*.rs" --include="*.go" 2>/dev/null | wc -l
   ```
5. Keep only candidates with import count ≥ 1

### Step 4: Interactive prompt (only run if Tier 2 candidates exist AND _tracked_deps is empty)

Present this to the user:

```
Analyzing dependencies for cross-repo KB linking...

AUTO-TRACKED (local workspace/file deps):
<list each Tier 1 dep with its version value, or "(none)" if empty>

CANDIDATES — which of these are repos you own?
  [N] <package-name>   <import-count> files import this
  ...

SKIPPED (third-party):
  <comma-separated list of excluded packages>

Reply with numbers to track (e.g. "1 3"), "all", or "none":
```

Wait for user response. Parse it:
- Numbers: track those specific packages
- "all": track all candidates
- "none": track nothing from Tier 2

Then ask for local paths:
```
For each tracked package, provide the absolute path to your local clone (Enter to skip):
  <package-name>  →
```

**Save all selections to `$KB_PATH/domain-hints.yaml`** under `_tracked_deps` immediately:
```yaml
_tracked_deps:
  "@package/name":
    track: true
    localPath: /path/provided/or/empty
```
This ensures subsequent runs skip the prompt.

### Step 5: Resolve KB paths

For each tracked dep (Tier 1 + user-selected Tier 2) where `localPath` is set and non-empty:
```bash
KB_DEP=$(echo "{localPath}" | sed 's|^/||' | sed 's|/|-|g')
ls "$HOME/.claude/projects/$KB_DEP/kb/manifest.json" 2>/dev/null && echo "found"
```
- If found → set `kbPath = "$HOME/.claude/projects/$KB_DEP/kb"`
- If not found → set `kbPath = ""` (noted in final summary as "KB not yet generated")

### Step 6: Auto-detect boundary modules

For each tracked dep with at least one import:
```bash
grep -rh "from '{importPattern}/" src/ --include="*.ts" 2>/dev/null | \
  sed "s|.*from '{importPattern}/||" | sed "s|['\"/].*||" | sort -u
```
These subpath segments become `boundaryModules[]`.
Domain-hints `dependencies[].boundaryModules` overrides auto-detected values.

### Step 7: Store for assembly

Assembled `dependencies[]` array is ready for Phase 3.
Also read `domain-hints.yaml` `dependents[]` array for the `dependents` manifest key.

---

## Phase 3: Assembly (Coordinator)

Using the merged JSON summaries from all workers:

1. **Build inheritance tree** — deep-merge all workers' `inheritance` objects into one nested tree.

2. **Build dependency graph** — from all workers' `internalDeps[]` arrays.

3. **Build featureFlags map** — merge all workers' `featureFlags` objects, combining file arrays for shared flags.

4. **Identify crossCutting patterns** — from the dependency graph, find:
   - Modules imported by 5+ other modules (high fan-in = shared utility)
   - Modules with v1/v2 subdirectories (versioned implementations)
   - Base classes with 3+ subclasses
   - Describe each as a one-sentence pattern

5. **Assemble dependencies** — merge Phase 2.5 auto-detected data with domain-hints `dependencies[]` overrides:
   - Domain-hints entries take precedence for `localPath`, `boundaryModules`, `name`
   - Auto-detected entries contribute `importingFiles`, `version`, auto-detected `boundaryModules`
   - Exclude any dep with zero imports in source
   - Read `domain-hints.yaml` `dependents[]` → becomes the `dependents` manifest key

6. **Assemble cross-cutting flows:**
   - Collect all `flows[]` arrays from worker summaries
   - A flow is **cross-cutting** if its steps mention files from 2+ different modules
   - For each cross-cutting flow: write `$KB_PATH/flows/<slugified-name>.md` using `${CLAUDE_SKILL_DIR}/references/flow-template.md`
   - For single-module flows: add a `## Flows` section to that module's `modules/<name>.md`
   - Create `$KB_PATH/flows/` directory only if writing at least one file

6. **Build symptomIndex** — infer from module names + descriptions + inheritance tree + known patterns:
   - data/formatters modules → number/date/data symptoms
   - interactions modules → click/menu/tooltip symptoms
   - settings modules → config/flag symptoms
   - base class methods → blank chart/render symptoms
   - Merge `domain-hints.yaml` `symptoms` (user entries take precedence)

---

## Phase 4: Domain Enrichment

If `domain-hints.yaml` was found, merge:
- `project.description` → override project description
- `modules.<name>.description_override` → replace auto-generated description
- `modules.<name>.gotchas[]` → add to module file's Gotchas section
- `symptoms` → merge into symptomIndex (user-provided takes precedence)
- `terminology` → add to architecture.md Glossary

If `domain-hints.yaml` does NOT exist, copy `${CLAUDE_SKILL_DIR}/references/domain-hints-template.yaml` to `$KB_PATH/domain-hints.yaml`.

---

## Phase 5: Write Layer 0 (Coordinator)

### Write `$KB_PATH/architecture.md`

```markdown
# <Project Name> — Architecture Overview

> Generated: <ISO timestamp> | Language: <language> | Modules: <count> | Workers: <n>

## Project Purpose
<1-2 paragraphs. Use domain-hints override if present.>

## Tech Stack
- **Language:** <language and version>
- **Framework:** <if detected>
- **Key Dependencies:** <top 5-10 with one-line descriptions>
- **Testing:** <framework and total file count>

## Module Map

| Module | Path | Purpose |
|--------|------|---------|
<one row per module>

## Inheritance Hierarchy
```
<ASCII tree from Phase 3 step 1>
```

## Data Flow
<High-level: input → processing → output, based on entry point and worker findings.>

## Key Patterns and Conventions
<3-8 patterns from Phase 3 step 4 crossCutting analysis.>

## Glossary
<If domain-hints terminology exists. Otherwise omit.>

---
*Module details: `kb/modules/<name>.md` | Class deep dives: `kb/deep/<module>/<class>.md` | Symptom lookup: `kb/manifest.json` → `symptomIndex`*
```

---

### Write `$KB_PATH/manifest.json`

```json
{
  "project": {
    "name": "<name>",
    "version": "<version>",
    "language": "<language>",
    "framework": "<framework or null>",
    "entryPoint": "<entry point path>",
    "generatedAt": "<ISO timestamp>",
    "generatorVersion": "1.1.0"
  },
  "modules": [
    {
      "name": "<name>",
      "path": "<src/path/>",
      "description": "<one sentence>",
      "exportCount": 0,
      "testFileCount": 0,
      "kb": {
        "layer1": "modules/<name>.md",
        "layer2": ["deep/<module>/<Class>.md"]
      }
    }
  ],
  "inheritance": {},
  "exports": ["<symbol>"],
  "featureFlags": {},
  "crossCutting": {},
  "dependencies": [
    {
      "name": "<package name>",
      "importPattern": "<import specifier>",
      "tier": "1 or 2",
      "localPath": "<absolute path or empty>",
      "kbPath": "<resolved KB path or empty>",
      "boundaryModules": ["<module>"],
      "importingFiles": ["<relative/path/to/file.ts>"],
      "version": "<version constraint>"
    }
  ],
  "dependents": [
    { "name": "<project name>", "kbPath": "<KB path>" }
  ],
  "symptomIndex": {
    "<symptom phrase>": {
      "modules": ["modules/<name>.md"],
      "deep": ["deep/<module>/<Class>.md#<anchor>"],
      "flows": ["flows/<flow-name>.md"],
      "note": "<hint>"
    }
  },
  "flows": {
    "<flow name>": {
      "file": "flows/<slugified-name>.md",
      "triggerKeywords": ["<keyword>", "<keyword>"],
      "modulesInvolved": ["<module>", "<module>"]
    }
  }
}
```

---

### Write `.kb-meta.json` — MUST NOT SKIP

Run first:
```bash
git rev-parse HEAD 2>/dev/null || echo "not-a-git-repo"
pwd
```

Write `$KB_PATH/.kb-meta.json`:
```json
{
  "generatedAt": "<ISO timestamp>",
  "gitSha": "<git rev-parse output>",
  "generatorVersion": "1.1.0",
  "cwd": "<pwd output>",
  "parallelWorkers": <number of workers spawned>,
  "stats": {
    "modulesAnalyzed": <count>,
    "layer1Files": <count>,
    "layer2Files": <count>
  }
}
```

**Verify:** `ls $KB_PATH/.kb-meta.json` — if missing, write it again before continuing.

---

## Phase 6: Update Project CLAUDE.md — MUST NOT SKIP

1. Check: `ls CLAUDE.md .claude/CLAUDE.md 2>/dev/null`
2. If found and already contains `## Knowledge Base` — skip.
3. If found but missing the section — append the block below.
4. If not found — create `CLAUDE.md` at project root.

```markdown
## Knowledge Base

A structured KB for this project exists at `<KB_PATH>/`.

When triaging bugs or exploring unfamiliar code areas, use this layered approach:
1. Read `<KB_PATH>/manifest.json` → check `symptomIndex` for relevant module paths
2. Read `<KB_PATH>/architecture.md` → understand the overall structure
3. Read `<KB_PATH>/modules/<name>.md` → per-module details (exports, deps, gotchas)
4. Read `<KB_PATH>/deep/<module>/<class>.md` → class-level deep dive when needed

The KB was generated by the `kb-generator` plugin. Re-run `/kb-generator:generate-kb` after significant code changes.
```

**Substitute `<KB_PATH>` with the actual resolved absolute path** (e.g., `~/.claude/projects/Users-you-repos-myproject/kb`). Do NOT leave the placeholder — agents need a real path they can read directly.

**Verify:** `grep -l "Knowledge Base" CLAUDE.md .claude/CLAUDE.md 2>/dev/null` — must return a path. If not, write again.

---

## Incremental Updates

If `$KB_PATH/.kb-meta.json` exists with a `gitSha`:
1. Run: `git diff --name-only <stored-sha> HEAD 2>/dev/null`
2. If changed files found: map to modules → spawn workers for only affected modules → rebuild manifest + architecture.md
3. If command fails: full regeneration.

---

## Final Summary

```
KB generated at: <KB_PATH>
  Workers spawned: <n> (parallel)
  architecture.md       (Layer 0)
  manifest.json         (Layer 0 — <count> symptom entries, <count> flows indexed)
  flows/                (Layer 0.5 — <count> cross-cutting flow files)
  modules/              (Layer 1 — <count> files)
  deep/                 (Layer 2 — <count> files)
  .kb-meta.json         (metadata)
  domain-hints.yaml     (template — edit and re-run to enrich)

Dependencies tracked: <n> total, <m> with KB linked, <k> missing localPath

CLAUDE.md updated: <yes/no> at <path>

Next steps:
  1. Run /kb-generator:verify-kb to QA the generated KB
  2. Run /kb-generator:generate-flows to enrich behavioral flows (or it was done above)
  3. Edit domain-hints.yaml to add project-specific symptoms and gotchas
  4. Start a new session and test triage with the KB
```
