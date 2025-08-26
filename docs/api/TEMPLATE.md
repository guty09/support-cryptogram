## <Module or Component Name>

### Summary
Concise description of what this API provides and when to use it.

### Installation
- Package name and version constraints
- Peer dependencies, if any

### Import/Usage
```ts
// JavaScript/TypeScript
import { <ExportedSymbol> } from "<package-or-module>";
```
```python
# Python
from <package_or_module> import <ExportedSymbol>
```

### Exports

#### <Function or Class Name>
- Signature: `<name>(paramA: TypeA, options?: Options): Result`
- Parameters:
  - `paramA`: What it is and constraints
  - `options`: Optional configuration
- Returns: What is returned and its shape
- Errors: Known error cases and how to handle
- Examples:
```ts
const result = <FunctionName>("input", { strategy: "frequency" });
```
```python
result = <function_name>("input", strategy="frequency")
```
- Performance notes: Complexity or memory considerations, if relevant
- Versioning: Since vX.Y.Z. Deprecations/replacements if any

Repeat the subsection above for each exported symbol.

### CLI (if applicable)
- Command name and synopsis
- Options/flags and examples

### Related
- Links to higher-level guides, tutorials, or design docs