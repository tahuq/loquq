# loquq design notes

These design notes explain why loquq keeps its cdata sort report sorted, small and free of runtime dependencies.

Goal: cdata sort for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Namespace prefixes are arbitrary; only the URI identifies the namespace, so this case is handled explicitly.
