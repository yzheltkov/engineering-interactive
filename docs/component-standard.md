# Interactive Component Standard

Version 1.0.0

## Design

- Prefer standalone HTML, CSS, JavaScript and SVG, with no external dependencies or network requests by default.
- Use neutral gray (#858585) and meaningful semantic accent colors. Support light and dark themes, responsive layouts, keyboard controls and readable labels.
- Include a learning objective, adjustable inputs, visible output, reset, reference examples and a textual explanation.
- Default teaching language is Russian with English technical terminology.
- Never include secrets, private workspace links or employer data.

## Layout

Each component has its own kebab-case directory within its subject domain, with index.html, README.md, version information and acceptance checks. Use shared styles/components only when useful; published standalone artifacts must include their dependencies.

## Testing

Verify mathematics against reference values; test input updates, reset, keyboard access, both themes, mobile layout and operation in the target embed. Report untested behavior explicitly. Automated numerical checks do not replace browser acceptance testing.

## Publishing

Commit the standalone HTML and documentation to GitHub. Upload the exact version as a native Notion HTML embed. Record the source commit privately in the academy. Re-upload on updates; native embeds do not automatically synchronize. External hosting is optional for more complex applications.

## Versioning

Use semantic versioning for each component. Document changes and record the commit containing the published HTML.
