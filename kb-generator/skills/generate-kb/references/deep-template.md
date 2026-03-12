# {ClassName}

> **Layer 2** — Class deep dive. Parent module: [`modules/{module}.md`](../../modules/{module}.md)

**File:** `{relative/path/to/file.ts}`
**Extends:** `{ParentClass}` *(or "none" if no parent)*
**Implements:** `{InterfaceName}` *(omit if none)*

---

## Constructor

```typescript
constructor({param1}: {Type1}, {param2}: {Type2})
```

**Initialization sequence:**
1. {First thing the constructor does}
2. {Second step — e.g., "Calls super() passing chartContext"}
3. {Key setup — e.g., "Initializes settingsV2 if feature flag is enabled"}

---

## Methods

Key methods in order of importance (public API first, then protected override points):

### `{methodName}({params}): {ReturnType}` {#method-anchor}

{One or two sentences describing what this method does and when it is called.}

**Parameters:**
- `{param}` — {description}

**Notable behavior:** {Any non-obvious side effects, conditions, or gotchas. Omit if straightforward.}

---

### `{anotherMethod}({params}): {ReturnType}` {#another-anchor}

{Description.}

---

*(List the top 8-12 most important methods. Omit trivial getters/setters.)*

---

## Key State

Instance properties that carry important state:

| Property | Type | Description |
|----------|------|-------------|
| `{propertyName}` | `{Type}` | {What it stores and when it changes} |

---

## Override Points {#override-points}

Methods intended to be overridden by subclasses:

| Method | Description |
|--------|-------------|
| `{methodName}()` | {What subclasses typically do here} |

---

## Configuration {#configuration}

Feature flag branches and configuration points in this class:

| Flag / Config | Effect |
|---------------|--------|
| `{flagName}` | {What changes when this flag is true/false} |
| `{settingName}` | {How this setting affects behavior} |

---

## Common Triage Points

{Only include if there are specific areas of this class commonly involved in bugs.}

- **`#{anchor}`** — {Why this area is often involved in bugs: e.g., "render-lifecycle: all rendering begins here; blank chart bugs often trace to this method"}
