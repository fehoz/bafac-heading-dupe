# bafac-heading-dupe design notes

These design notes explain why bafac-heading-dupe keeps its heading dupe report sorted, small and free of runtime dependencies.

Goals: heading dupe for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- HTML blocks inside Markdown switch the parser into a different mode, so the parser treats that case explicitly.
