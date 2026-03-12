---
name: verify-kb
description: >
  Verify quality and completeness of an existing KB by cross-checking it
  against actual source code. Spawns parallel verifier agents per module,
  auto-fixes dangling references and missing exports, and reports gaps that
  need manual enrichment or a generate-flows run. Run after generate-kb or
  generate-flows to ensure the KB is accurate before using it for triage.
allowed-tools: Read, Glob, Grep, Bash, Write, Edit, Agent
disable-model-invocation: true
argument-hint: "[kb-path (optional)]"
---

# KB Verifier

You verify that an existing knowledge base accurately reflects the current state of the source code. You auto-fix what you can, and report what needs manual attention.

**IMPORTANT:** Fix only what you can verify is wrong. Do not rewrite correct content.

---

## Phase 1: Load KB State

1. Determine KB_PATH:
   - If `$ARGUMENTS` provided, use it
   - Otherwise: `$(pwd | sed 's|^/||' | sed 's|/|-|g')` → `$HOME/.claude/projects/$sanitized/kb`

2. Check: `ls $KB_PATH/manifest.json 2>/dev/null`
   - If missing: **stop** — `"No KB found at $KB_PATH. Run /kb-generator:generate-kb first."`

3. Read `$KB_PATH/manifest.json` — note:
   - Module list + their layer1/layer2 paths
   - symptomIndex entries + their module/deep/flow references
   - `flows` key (if present)

4. Read `$KB_PATH/.kb-meta.json` — note generatedAt and stats.

---

## Phase 2: Parallel Module Verification (Verifier Agents)

Spawn one verifier agent per module IN PARALLEL (no batching — each module is one agent).

Each verifier receives this prompt:

---

You are a KB verifier. Check that the KB accurately reflects the actual source code for one module. Fix what you can; report what you cannot.

**Module:** {MODULE_NAME}
**Module path:** {MODULE_PATH}
**KB Layer 1 file:** {KB_PATH}/modules/{MODULE_NAME}.md
**KB Layer 2 files:** {LAYER2_FILES}
**KB path:** {KB_PATH}

### Check 1: Export accuracy
```bash
grep -r "^export " {MODULE_PATH} --include="*.ts" | grep -v "^Binary" | wc -l
```
Compare the count to the `exportCount` in manifest.json and the exports table in the Layer 1 file.

Also: `grep -r "^export \(function\|class\|interface\|type\|enum\|const\)" {MODULE_PATH} --include="*.ts" -h | sort`

Flag any exported symbols in the source that are missing from the KB table.

### Check 2: Layer 2 file existence
For each Layer 2 file listed in manifest.json for this module:
```bash
ls {KB_PATH}/{layer2_path} 2>/dev/null
```
Flag any referenced files that do not exist on disk.

### Check 3: Gotcha accuracy
Read the `## Gotchas` section in the Layer 1 file (if present).
Read the actual source entry file + 1-2 key files.
Flag any gotchas that are contradicted by the source code.

### Check 4: Missed non-class files
```bash
grep -rl "emitEvent\|storeChartLocalState\|getChartLocalState" {MODULE_PATH} --include="*.ts" 2>/dev/null
```
If files with event/state patterns exist but no Layer 2 files cover them, flag them as "missing behavioral deep dives".

### Check 5: Test count accuracy
```bash
find {MODULE_PATH} -name "*.spec.ts" -o -name "*.test.ts" 2>/dev/null | wc -l
```
Compare to `testFileCount` in manifest.json.

### Auto-fix what you can:
- If exports are missing from the KB table: add them to `{KB_PATH}/modules/{MODULE_NAME}.md` exports table
- If testFileCount is wrong: update manifest.json (patch only that field)
- If a Layer 2 file is referenced but missing: write a minimal stub at the correct path with "(stub — needs population)" note

### Return JSON verdict:
```json
{"module":"<name>","exportCountCorrect":<bool>,"autoFixed":["<description of fix>"],"manualReviewNeeded":["<description of gap>"]}
```

---

## Phase 2.5: Verify Dependencies

Skip this phase if `manifest.json` has no `dependencies[]` or the array is empty.

For each entry in `dependencies[]`:

### Check 1: Import pattern still exists in source
```bash
grep -rl "{importPattern}" src/ --include="*.ts" --include="*.py" 2>/dev/null | wc -l
```
If count is 0: flag — `"dependency '{name}' no longer imported — consider removing from domain-hints"`

### Check 2: localPath is accessible
```bash
ls {localPath}/package.json 2>/dev/null || ls {localPath}/pyproject.toml 2>/dev/null || ls {localPath}/Cargo.toml 2>/dev/null
```
If nothing found and `localPath` is non-empty: flag — `"localPath invalid or inaccessible for '{name}'"`

### Check 3: Dependency KB exists and is not stale
```bash
ls {kbPath}/manifest.json 2>/dev/null
cat {kbPath}/.kb-meta.json 2>/dev/null | python3 -c "import json,sys; print(json.load(sys.stdin).get('generatedAt','unknown'))"
```
- If `kbPath` empty: flag — `"kbPath not resolved for '{name}' — run /kb-generator:generate-deps after setting localPath"`
- If manifest not found: flag — `"KB not found at kbPath for '{name}' — run /kb-generator:generate-kb in {localPath}"`
- If generatedAt is older than 30 days: warn — `"dependency KB for '{name}' may be stale (generated {date})"`

### Check 4: Boundary modules still exist in dependency
If `kbPath` is resolved and KB exists:
```bash
python3 -c "
import json
with open('{kbPath}/manifest.json') as f:
    m = json.load(f)
print('\n'.join(mod['name'] for mod in m.get('modules', [])))
"
```
For each entry in `boundaryModules[]`: flag any that are not in the dependency's module list.

### Check 5: Bidirectional link (informational only)
If `kbPath` is resolved:
```bash
python3 -c "
import json
with open('{kbPath}/manifest.json') as f:
    m = json.load(f)
names = [d.get('name','') for d in m.get('dependents', [])]
print('\n'.join(names))
"
```
Check if THIS project's name appears in that list.
If missing: **do NOT auto-fix** — just report:
`"Bidirectional link missing: run /kb-generator:generate-deps in {localPath} and add this project to its domain-hints.yaml dependents[]"`

### Auto-fix for this phase:
- Update `importingFiles[]` if current grep results differ from stored values (patch manifest.json)
- No other auto-fixes — dependency KB paths are managed by each repo independently

Add to Phase 6 report:
```
DEPENDENCIES (<n> checked):
  ✓ <name> — KB linked, <m> boundary modules valid
  ⚠ <name> — <issue>
```

---

## Phase 3: Verify flows/

For each file in `$KB_PATH/flows/` (if directory exists):

1. Read the flow file
2. For each `file:function()` reference in the Step-by-Step section:
   - Check the file exists: `ls {PROJECT_ROOT}/{file} 2>/dev/null`
   - If missing: flag as broken reference (file may have been renamed/moved)
3. For each module listed in `modulesInvolved`:
   - Check a corresponding `modules/*.md` exists
4. Auto-fix: update broken file references if you can find the new path via `find {PROJECT_ROOT}/src -name "{basename}" 2>/dev/null`

---

## Phase 4: Verify symptomIndex

For each entry in `manifest.json` `symptomIndex`:

1. Check each `modules[]` reference: `ls $KB_PATH/{path} 2>/dev/null`
2. Check each `deep[]` reference: `ls $KB_PATH/{path_without_anchor} 2>/dev/null`
3. Check each `flows[]` reference: `ls $KB_PATH/{path} 2>/dev/null`
4. Collect all dangling references

Auto-fix: remove dangling references from manifest.json symptomIndex (patch in place, do not remove the symptom entry itself).

---

## Phase 5: Auto-Fix manifest.json

Collect all fixes from Phases 2-4. Apply to `$KB_PATH/manifest.json` in one write:
- Updated `exportCount` / `testFileCount` values
- Removed dangling symptomIndex references
- Updated flow references

---

## Phase 6: Verification Report

Print the final report:

```
KB Verification Report
══════════════════════
KB path:         <KB_PATH>
Generated:       <date from .kb-meta.json>
Modules checked: <n>/<total>

AUTO-FIXED (<m> total):
<for each fix>
  ✓ <module or file> — <what was fixed>

MANUAL REVIEW NEEDED (<k> total):
<for each gap>
  ⚠ <location> — <what is missing or incorrect>
    → Suggested action: <run generate-flows | add domain-hints | re-run generate-kb>

<if no issues>
  ✓ KB looks accurate. No issues found.
```

---

## Incremental Verification

If `.kb-meta.json` has a `gitSha`, first run:
```bash
git diff --name-only <stored-sha> HEAD 2>/dev/null
```

If changed files are found: only spawn verifiers for modules containing changed files. Report "N modules skipped (no source changes since last generation)".
