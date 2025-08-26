## Contributing to Documentation

Thank you for improving the docs! This guide explains style and the PR process.

### Style
- Prefer clear, concise language. Avoid jargon where possible.
- Use sentence case for headings.
- Use fenced code blocks with language tags for syntax highlighting.
- Show complete, runnable snippets when feasible.
- Document parameters, return values, and error cases for each public API.

### Structure
- API references live in `docs/api/` and follow `docs/api/TEMPLATE.md`.
- Tutorials and how-to guides go in `docs/examples/`.
- High-level usage stays in `docs/usage.md`.

### Process
1. For new APIs, include docs in the same PR as the code.
2. Update the API index at `docs/api/README.md`.
3. Run a quick spell check and link check if available.
4. Keep changelogs/version notes near the API entries.

### Versioning
- If introducing breaking changes, note them prominently in the relevant API docs.
- Add "Since vX.Y.Z" near each new symbol.