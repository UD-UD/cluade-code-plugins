# kb-generator — Claude Code Plugin

AI-agent-consumable knowledge base generator for codebases. Produces a 3-layer KB (manifest → modules → deep dives) that reduces triage context from full codebase to ~30KB.

## Project Structure

```
skills/
├── generate-kb/           Core generator — parallel workers, all 3 layers
│   ├── SKILL.md           Coordinator + worker prompt template (~600 lines)
│   └── references/        Templates and schemas (shared by all skills)
│       ├── manifest-schema.json
│       ├── module-template.md
│       ├── deep-template.md
│       ├── flow-template.md
│       ├── extraction-patterns.md
│       └── domain-hints-template.yaml
├── generate-flows/        Behavioral flow regeneration (incremental)
├── generate-deps/         Cross-repo dependency linking (incremental)
├── verify-kb/             QA — parallel verifiers, auto-fixes
└── update-kb/             Session learning feedback loop
```

## Skill Architecture

Each skill is a structured prompt (`SKILL.md`) with YAML frontmatter + phased markdown body. All use `disable-model-invocation: true`.

**Parallelism pattern**: `generate-kb`, `generate-flows`, and `verify-kb` spawn worker agents via the Agent tool. Workers are batched (4-5 modules per worker, max 4 workers) and launched simultaneously — never sequentially.

**Worker contract**: Each worker writes files to disk AND returns a compact JSON summary as the last line of output. The coordinator merges all JSON summaries.

**Incremental pattern**: Skills that modify `manifest.json` read the full JSON first, patch only their target keys, then write back the entire file. Never overwrite unrelated keys.

## KB Output Location

```
~/.claude/projects/<sanitized-cwd>/kb/
```

Where `<sanitized-cwd>` = `pwd | sed 's|^/||' | sed 's|/|-|g'`

## Key Files in Generated KB

| File | Survives Regen? | Edited By |
|------|----------------|-----------|
| `manifest.json` | Rebuilt | generate-kb, generate-flows, generate-deps, verify-kb, update-kb |
| `architecture.md` | Rebuilt | generate-kb only |
| `modules/*.md` | Rebuilt | generate-kb, update-kb (gotcha patches) |
| `deep/<module>/*.md` | Rebuilt | generate-kb only |
| `flows/*.md` | Rebuilt | generate-flows, update-kb |
| `.kb-meta.json` | Rebuilt | generate-kb, update-kb |
| `domain-hints.yaml` | **Survives** | generate-kb (template), generate-deps (_tracked_deps), update-kb (enrichments) |

**Critical**: `domain-hints.yaml` is the only file that survives full KB regeneration. All durable user knowledge must go here.

## Dependency Tier System

- **Tier 1 (auto)**: `workspace:*`, `file:../`, `link:` in package.json → always tracked
- **Tier 2 (prompted)**: Same org-scope packages with ≥1 import → user confirms, saved to `_tracked_deps`
- **Tier 3 (skipped)**: Everything else (lodash, react, @sentry/*, etc.)

Excluded org patterns: `@types/`, `@babel/`, `@rollup/`, `@vitejs/`, `@vitest/`, `@sentry/`, `@opentelemetry/`, `@testing-library/`, `@eslint/`, `@prettier/`

## Conventions When Modifying Skills

1. **Never hallucinate**: Skills must instruct "only write information directly read from files" and use `"(not determined)"` for unknowns
2. **No empty directories**: Only `mkdir` if writing at least one file inside
3. **Domain-hints precedence**: User entries always override auto-generated content
4. **Cross-repo isolation**: Never write to another repo's KB directory
5. **Verification guards**: Critical writes (`.kb-meta.json`, `CLAUDE.md` update) must include post-write `ls` verification
6. **Worker JSON must be last**: Worker prompt templates must end with "The very last thing you output must be this JSON block and nothing after it"

## Adding a New Skill

1. Create `skills/<name>/SKILL.md` with frontmatter:
   ```yaml
   ---
   name: <name>
   description: >
     <multi-line description>
   allowed-tools: Read, Glob, Grep, Bash, Write, Edit  # add Agent if spawning workers
   disable-model-invocation: true
   argument-hint: "[kb-path (optional)]"
   ---
   ```
2. Phase 1 should always locate KB using the standard `$ARGUMENTS` or `pwd`-derived path
3. If patching manifest.json: read full JSON, patch target keys only, write back
4. Update `README.md` skills table and directory tree

## Supported Languages

TypeScript/JavaScript tested. Python, Rust, Go extraction patterns defined in `extraction-patterns.md` but not yet tested.

## Testing

No automated tests — this is a prompt-only plugin (no executable code). Validation is done by:
1. Running `/generate-kb` on a real project
2. Running `/verify-kb` to check quality
3. Inspecting generated KB files for accuracy against source
