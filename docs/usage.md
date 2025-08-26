## Usage

There is currently no executable or library code in this repository. When code is added, update this guide to describe how to install, configure, and use the project.

### When a CLI is added
- Describe installation (e.g., package managers, direct download, or build steps).
- Provide quick-start commands and flags.
- Include examples of typical workflows.

Example (template):
```bash
# Install
# <replace with actual installation instructions>

# Quick start
# <replace with actual command>
cryptogram solve --input puzzle.txt --strategy frequency
```

### When a library API is added
- Show how to install the package.
- Show how to import and initialize.
- Provide end-to-end examples.

Example (template):
```python
# Python example (template)
from support_cryptogram import solve_cryptogram

solution = solve_cryptogram(ciphertext="GSRH RH Z HVXIVG")
print(solution)
```

```ts
// TypeScript example (template)
import { solveCryptogram } from "@your-scope/support-cryptogram";

const solution = solveCryptogram({ ciphertext: "GSRH RH Z HVXIVG" });
console.log(solution);
```

Once real APIs exist, replace the templates above with accurate examples and link to the corresponding docs in `docs/api/`.