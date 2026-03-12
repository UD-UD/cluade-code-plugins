---
name: generate-deps
description: >
  Regenerate only the dependencies and dependents sections of an existing KB
  manifest — without re-analyzing modules, flows, or deep files.
  Use after adding localPath values to domain-hints.yaml, after adding new
  internal package dependencies, or after generating KBs in dependency repos.
  If _tracked_deps is not yet set in domain-hints.yaml, runs the interactive
  prompt to ask which packages are owned repos. Requires an existing KB.
allowed-tools: Read, Glob, Grep, Bash, Write, Edit
disable-model-invocation: true
argument-hint: "[kb-path (optional)]"
---

# Dependency Regenerator

You regenerate only the `dependencies` and `dependents` arrays in an existing `manifest.json`. All other KB files (`modules/`, `deep/`, `flows/`, `architecture.md`) are left untouched.

**IMPORTANT:** Never write to another repo's KB. Each repo manages its own KB exclusively.

---

## Phase 1: Locate Existing KB

1. Determine KB_PATH:
   - If `$ARGUMENTS` provided, use it
   - Otherwise: `$(pwd | sed 's|^/||' | sed 's|/|-|g')` → `$HOME/.claude/projects/$sanitized/kb`

2. Verify KB exists:
   ```bash
   ls $KB_PATH/manifest.json 2>/dev/null
   ```
   If missing: **stop** — print `"No KB found at $KB_PATH. Run /kb-generator:generate-kb first."`

3. Read `$KB_PATH/manifest.json` — note current `dependencies` (if any) for comparison
4. Read `$KB_PATH/domain-hints.yaml` — note `_tracked_deps`, `dependencies`, `dependents`, `trackedOrgs`

---

## Phase 2: Dependency Detection

### Step 1: Check if already configured

If `domain-hints.yaml` has `_tracked_deps` with at least one `track: true` entry:
- Use stored values → skip the interactive prompt, go to Step 4

### Step 2: Detect Tier 1 (automatic)

Read `package.json`. Collect deps where version starts with `workspace:`, `file:`, or `link:`.

### Step 3: Detect Tier 2 + Interactive prompt

1. Extract org prefix from `package.json` `name`
2. Add orgs from `domain-hints.yaml` `trackedOrgs[]`
3. Collect org-scoped deps, excluding: `@types/`, `@babel/`, `@rollup/`, `@vitejs/`, `@vitest/`, `@sentry/`, `@opentelemetry/`, `@testing-library/`, `@eslint/`, `@prettier/`
4. Count imports for each: `grep -rl "{importPattern}" src/ --include="*.ts" 2>/dev/null | wc -l`
5. Keep candidates with count ≥ 1

Present the interactive prompt:
```
Dependency tracking setup for: <project name>

AUTO-TRACKED (workspace/file deps):
<list or "(none)">

CANDIDATES — which are repos you own?
  [N] <package-name>   <count> files import this
  ...

SKIPPED (third-party): <list>

Reply with numbers (e.g. "1 3"), "all", or "none":
```

Then ask for local paths for each selected package.
Save to `domain-hints.yaml` under `_tracked_deps`.

### Step 4: Resolve KB paths

For each tracked dep with a non-empty `localPath`:
```bash
KB_DEP=$(echo "{localPath}" | sed 's|^/||' | sed 's|/|-|g')
ls "$HOME/.claude/projects/$KB_DEP/kb/manifest.json" 2>/dev/null && echo "found"
```
- Found → `kbPath = "$HOME/.claude/projects/$KB_DEP/kb"`
- Not found → `kbPath = ""`

### Step 5: Auto-detect boundary modules

```bash
grep -rh "from '{importPattern}/" src/ --include="*.ts" 2>/dev/null | \
  sed "s|.*from '{importPattern}/||" | sed "s|['\"/].*||" | sort -u
```

Domain-hints `dependencies[].boundaryModules` overrides auto-detected values.

### Step 6: Collect import files

```bash
grep -rl "{importPattern}" src/ --include="*.ts" 2>/dev/null
```

---

## Phase 3: Assemble + Patch manifest.json

1. Read `$KB_PATH/manifest.json`
2. Build the `dependencies[]` array from detected + domain-hints data
3. Build the `dependents[]` array from `domain-hints.yaml` `dependents[]` (user-declared only)
4. Replace ONLY `"dependencies"` and `"dependents"` keys in the manifest
5. Write back — do NOT touch any other keys

---

## Phase 4: Summary

```
Dependencies updated in: <KB_PATH>/manifest.json

  <n> dependencies tracked
  <m> with resolved kbPath (ready for cross-repo triage)
  <k> missing localPath → edit domain-hints.yaml _tracked_deps to add paths
  <j> dependents declared (from domain-hints.yaml)

Unresolved dependencies (localPath set but no KB found):
  - <name> at <localPath> → Run /kb-generator:generate-kb in that repo first

Missing localPath (imported but not yet configured):
  - <name> (imported by <n> files) → edit domain-hints.yaml _tracked_deps.<name>.localPath

Next steps:
  1. Fill in missing localPath values in domain-hints.yaml
  2. Run /kb-generator:generate-kb in dependency repos to create their KBs
  3. Re-run /kb-generator:generate-deps to resolve kbPath links
  4. Run /kb-generator:verify-kb to validate all dependency links
```
