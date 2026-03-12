# Extraction Patterns by Language

Reference guide for the `generate-kb` skill. When analyzing a codebase, use the patterns
for the detected language to correctly identify modules, classes, exports, and imports.

---

## TypeScript / JavaScript

### Module Discovery
- A module is a **directory under `src/`** that contains an `index.ts` or `index.js`
- Glob pattern: `src/*/index.ts` or `src/*/index.js`
- Alternative: `lib/*/index.ts`, `packages/*/src/index.ts` (monorepos)

### Entry Point
- `src/index.ts` → TypeScript
- `src/index.js` or `index.js` → JavaScript
- Check `package.json` `main` and `exports` fields for non-standard entry points

### Class Inheritance
```
grep pattern: class \w+ extends \w+
grep pattern: abstract class \w+ extends \w+
grep pattern: class \w+ implements \w+
```
Example: `class UserService extends BaseService`

### Exported Symbols
```
grep pattern: ^export (function|class|interface|type|enum|const|abstract class|default)
grep pattern: ^export \{ .* \}   (re-exports from barrel files)
```

### Internal Imports (dependency mapping)
```
grep pattern: from ['"][./]    (relative imports = internal)
grep pattern: import ['"][./]  (dynamic imports)
```
Exclude: `from 'lodash'`, `from '@external/...'` (these are external deps)

### Feature Flags
```
grep pattern: getIs\w+Enabled(Value)?
grep pattern: flags\?\.\w+
grep pattern: featureFlag\w*\.\w+
grep pattern: isEnabled\(
grep pattern: useFlag\(
```

### Test Files
- Glob: `**/*.spec.ts`, `**/*.test.ts`, `**/*.spec.js`, `**/*.test.js`
- Vitest config: `vitest.config.ts` or `vitest.config.js`
- Jest config: `jest.config.ts`, `jest.config.js`

### TypeScript-Specific
- Path aliases: check `tsconfig.json` `paths` — these map short imports like `@/utils` to `src/utils`
- Declaration merging: `interface X {}` appearing in multiple files extends the same type

---

## Python

### Module Discovery
- A module is a **directory containing `__init__.py`**
- Glob pattern: `*/__init__.py` or `src/*/__init__.py`
- Packages without `__init__.py` (namespace packages) are also valid in Python 3

### Entry Point
- `src/__init__.py` or `__init__.py`
- `main.py` or `app.py` for application entry
- `setup.py` / `pyproject.toml` `[project.scripts]` for CLI entry points

### Class Inheritance
```
grep pattern: ^class \w+\([\w, ]+\):    (class with parent(s))
grep pattern: ^class \w+:               (class without explicit parent)
```
Example: `class UserService(BaseService):`

### Exported Symbols
- Check `__all__` list in `__init__.py` — this is the explicit public API
- Public symbols: names NOT starting with `_`
- `grep pattern: ^def [a-zA-Z]` (top-level public functions)
- `grep pattern: ^class [A-Z]` (public classes — PEP8 convention)

### Internal Imports (dependency mapping)
```
grep pattern: ^from \.\w+       (relative imports = internal)
grep pattern: ^from \. import   (from current package)
grep pattern: ^import \.\w+     (relative module import)
```

### Feature Flags
```
grep pattern: settings\.(USE_|ENABLE_|FEATURE_)\w+
grep pattern: feature_flags\.\w+
grep pattern: os\.environ\.get\(
grep pattern: config\.\w+_enabled
```

### Test Files
- Glob: `**/test_*.py`, `**/*_test.py`, `tests/**/*.py`
- pytest config: `pytest.ini`, `pyproject.toml [tool.pytest]`

---

## Rust

### Module Discovery
- Modules are declared via `mod` statements in `src/lib.rs` or `src/main.rs`
- File-based modules: `src/<name>.rs` or `src/<name>/mod.rs`
- Glob pattern: `src/**/*.rs` then look for `pub mod` declarations

### Entry Point
- Library: `src/lib.rs`
- Binary: `src/main.rs`
- Multiple binaries: `src/bin/*.rs`

### Class Inheritance (Traits)
Rust uses traits instead of class inheritance:
```
grep pattern: impl \w+ for \w+     (trait implementation)
grep pattern: pub trait \w+        (trait definition)
grep pattern: \w+: \w+ \+          (trait bounds)
```
Build an "implements traits" tree rather than inheritance tree.

### Exported Symbols
```
grep pattern: ^pub (fn|struct|enum|trait|type|const|mod|use)
grep pattern: ^pub\(crate\)        (crate-visible exports)
```

### Internal Imports (dependency mapping)
```
grep pattern: use crate::          (internal module reference)
grep pattern: use super::          (parent module reference)
grep pattern: mod \w+;             (module declaration)
```

### Feature Flags
```
grep pattern: #\[cfg(feature = "  (compile-time feature flags)
grep pattern: cfg!(feature =       (runtime feature check)
```
Also check `Cargo.toml` `[features]` section for all defined features.

### Test Files
- Inline tests: files containing `#[cfg(test)]` and `#[test]`
- Integration tests: `tests/**/*.rs`
- Benchmark: `benches/**/*.rs`

---

## Go

### Module Discovery
- A module is a **directory containing `.go` files with a `package` declaration**
- The package name is the first line: `package <name>`
- Glob pattern: `**/*.go` then group by directory

### Entry Point
- `main.go` or `cmd/<name>/main.go` (for binaries)
- Root package files (for libraries)
- Check `go.mod` for module name

### Class Inheritance (Interfaces + Embedding)
Go uses structural typing and struct embedding:
```
grep pattern: type \w+ struct \{    (struct definition)
grep pattern: type \w+ interface    (interface definition)
grep pattern: \w+ \w+              (embedded struct — field with type name only, no field name)
```
Build an "implements interfaces" map and an "embeds structs" map.

### Exported Symbols
- **Go convention**: Capitalized names are exported, lowercase are unexported
```
grep pattern: ^func [A-Z]\w+       (exported function)
grep pattern: ^type [A-Z]\w+       (exported type)
grep pattern: ^var [A-Z]\w+        (exported variable)
grep pattern: ^const [A-Z]\w+      (exported constant)
```

### Internal Imports (dependency mapping)
```
grep pattern: "<module-path>/      (imports from same module — prefix match module name from go.mod)
```
External imports are anything NOT starting with the module path from `go.mod`.

### Feature Flags
```
grep pattern: os\.Getenv\(         (environment-based flags)
grep pattern: viper\.Get\(         (viper config library)
grep pattern: flag\.\w+            (stdlib flags package)
```

### Test Files
- Go convention: files ending in `_test.go`
- Glob: `**/*_test.go`
- Integration tests: usually in `integration/` or tagged with `//go:build integration`

---

## General Heuristics (Language-Agnostic)

### Finding "Key Files" to Read in Detail
Prioritize files for deep reading using these signals:
1. Files with the most export statements (grep count)
2. Files referenced in the module's entry point
3. Files that appear in the inheritance/trait tree as base classes
4. Files with the most internal imports from other modules (highly connected = important)
5. Files with "base", "core", "main", "index", "root" in their name

### Test Coverage Mapping
Map test files back to source using naming conventions:
- `foo.spec.ts` → tests `foo.ts`
- `test_foo.py` → tests `foo.py`
- `foo_test.go` → tests `foo.go`
- `foo_test.rs` → tests `foo.rs`

### Dependency Graph Direction
Always record imports as **consumer → provider**:
```
charts module imports data module
→ charts DEPENDS ON data
→ data is a DEPENDENCY of charts
```

### Version / Migration Patterns
Look for these indicators of versioned implementations:
- Directories named `v1/`, `v2/`, `legacy/`, `new/`, `compat/`
- Files with `V2`, `New`, `Legacy`, `Old`, `Deprecated` in the name
- Comments like `// TODO: migrate to v2`, `// Deprecated: use X instead`
- Feature flag names containing `new`, `v2`, `enable`, `migrate`
