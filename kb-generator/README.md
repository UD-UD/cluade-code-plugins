# kb-generator

A Claude Code plugin that generates an AI-agent-consumable knowledge base for any codebase.

## What It Does

Analyzes the current project and writes a **3-layer knowledge base** that enables AI agents to triage bugs quickly — loading only relevant context rather than the entire codebase.

| Layer | Files | Size | When Loaded |
|-------|-------|------|-------------|
| **0** | `manifest.json`, `architecture.md` | ~15-20KB | Always — first thing agents read |
| **1** | `modules/*.md` | ~2KB each | When investigating a specific module |
| **2** | `deep/<module>/*.md` | ~4KB each | When doing a class-level deep dive |

A typical triage session loads under **30KB of context** instead of the full codebase.

## Installation

Add this plugin to Claude Code in your settings:

```json
// ~/.claude/settings.json or via Claude Code settings UI
{
  "plugins": [
    "/path/to/kb-generator"
  ]
}
```

## Usage

Navigate to any project directory and run:

```
/generate-kb
```

Or with a custom output path:

```
/generate-kb /path/to/kb/output
```

The plugin will:
1. Detect the language (TypeScript, JavaScript, Python, Rust, Go)
2. Discover all top-level modules
3. Extract class hierarchies, exported APIs, dependency graphs
4. Build a symptom-to-code index
5. Write the KB to `~/.claude/projects/<project-path>/kb/`
6. Update your project's `CLAUDE.md` with KB discovery instructions

## Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| **generate-kb** | `/kb-generator:generate-kb` | Full KB generation (parallel workers, all layers) |
| **generate-flows** | `/kb-generator:generate-flows` | Regenerate behavioral flow docs only |
| **generate-deps** | `/kb-generator:generate-deps` | Regenerate cross-repo dependency links only |
| **verify-kb** | `/kb-generator:verify-kb` | QA the KB — auto-fixes + gap report |
| **update-kb** | `/kb-generator:update-kb` | Enrich KB from current session learnings |

### Recommended Workflow

```
/generate-kb          # Initial generation
/verify-kb            # Check quality
# ... use the KB for triage / planning ...
/update-kb            # Feed learnings back into KB
/generate-flows       # Enrich behavioral docs after code changes
/generate-deps        # Refresh cross-repo links after dependency changes
```

## Enriching the KB with Domain Hints

On first run, the plugin creates a `domain-hints.yaml` template in your KB directory. Edit it to add:

- Project-specific symptom mappings (`"login fails silently" → auth/session modules`)
- Module gotchas (`"Token refresh is a singleton — concurrent requests share one promise"`)
- Domain terminology (`"saga": "a long-running process coordinating multiple services"`)

Then re-run `/generate-kb` to rebuild with your enrichments.

## KB Output Location

By default, the KB is written to:

```
~/.claude/projects/<sanitized-project-path>/kb/
```

This keeps it outside the project repo (no git conflicts) while being project-scoped.

## Re-generating / Incremental Updates

Re-running `/generate-kb` on a project with an existing KB performs an **incremental update**:
- Detects which files changed since last generation (via git diff)
- Regenerates only the affected module and deep files
- Always rebuilds `manifest.json` and `architecture.md`

If git history is unavailable, performs a full regeneration.

## Supported Languages

| Language | Module Discovery | Class Patterns | Tested |
|----------|-----------------|----------------|--------|
| TypeScript | `src/*/index.ts` | `class X extends Y` | ✓ |
| JavaScript | `src/*/index.js` | `class X extends Y` | ✓ |
| Python | `*/__init__.py` | `class X(Base):` | planned |
| Rust | `mod` declarations | `impl X for Y` | planned |
| Go | package directories | `type X struct` | planned |

## Directory Structure

```
kb-generator/
├── .claude-plugin/
│   └── plugin.json                          # Plugin manifest
├── skills/
│   ├── generate-kb/
│   │   ├── SKILL.md                         # Generator skill (core logic)
│   │   └── references/
│   │       ├── manifest-schema.json         # JSON schema for manifest.json
│   │       ├── module-template.md           # Template for Layer 1 files
│   │       ├── deep-template.md             # Template for Layer 2 files
│   │       ├── flow-template.md             # Template for behavioral flows
│   │       ├── extraction-patterns.md       # Per-language extraction heuristics
│   │       └── domain-hints-template.yaml   # Template for domain hints
│   ├── generate-flows/
│   │   └── SKILL.md                         # Behavioral flows regenerator
│   ├── generate-deps/
│   │   └── SKILL.md                         # Cross-repo dependency linker
│   ├── verify-kb/
│   │   └── SKILL.md                         # KB quality verifier
│   └── update-kb/
│       └── SKILL.md                         # Session learning feedback loop
└── README.md
```

## How It Works

Each skill is a **structured prompt** (`SKILL.md`) that guides Claude through phased analysis. No external tools or APIs — it uses Claude's semantic understanding to produce high-quality descriptions, symptom mappings, and behavioral documentation.

**`generate-kb`** — Coordinator + parallel worker architecture:
1. **Discovery** — detect language, read entry point, find modules
2. **Parallel Extraction** — spawn worker agents (4 max) to analyze module batches concurrently
3. **Dependency Detection** — 3-tier system: auto-track workspace deps, prompt for org-scoped deps, skip third-party
4. **Assembly** — merge worker results into inheritance tree, dependency graph, feature flags, symptomIndex
5. **Domain Enrichment** — merge domain-hints.yaml overrides
6. **Write KB** — all 3 layers + flows + metadata + CLAUDE.md update

**`update-kb`** — Session feedback loop:
1. Analyzes what was investigated in the current conversation
2. Identifies gaps: missing symptoms, gotchas, dependency hints, flows, terminology
3. Writes durable updates to `domain-hints.yaml` (survives regeneration)
4. Patches generated files for immediate effect
