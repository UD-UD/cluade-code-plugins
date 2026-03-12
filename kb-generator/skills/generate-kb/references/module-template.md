# {Module Name}

> **Layer 1** — Module summary. For class-level details see [Deep Dives](#deep-dives) below.

**Path:** `{relative/path/to/module/}`
**Purpose:** {One clear paragraph describing what this module is responsible for and what problem it solves within the codebase.}

---

## Exports

Key symbols exported from this module:

| Symbol | Kind | Signature / Description |
|--------|------|------------------------|
| `{SymbolName}` | class / function / type / interface / enum | `{signature or brief description}` |

*Total exported symbols: {count}*

---

## Dependencies

**Internal modules this module depends on:**
- `{module-name}` — {why it uses it}

**Key external packages:**
- `{package-name}` — {what it provides}

---

## Key Types

Types defined or re-exported from this module that consumers need to know:

```typescript
// {brief explanation of what this type represents}
{TypeName}: {type definition or description}
```

---

## Gotchas

{Only include this section if gotchas were found in domain-hints.yaml or clearly observed in the code.}

- {Gotcha description — e.g., "Class X does NOT extend BaseY despite the naming convention"}
- {Gotcha description — e.g., "Setting v2 is only active when feature flag `getIsChartSettingsV2EnabledValue()` returns true"}

---

## Test Coverage

**{count}** test files at `{test/path/pattern}/**/*.spec.ts`

Test frameworks used: {vitest / jest / pytest / etc.}

---

## Deep Dives

For class-level details, read the Layer 2 files:

- [`deep/{module}/{ClassName}.md`](../deep/{module}/{ClassName}.md) — {one-line description of this class}
- [`deep/{module}/{AnotherClass}.md`](../deep/{module}/{AnotherClass}.md) — {one-line description}
