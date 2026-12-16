# wuvuh design notes

These design notes explain why wuvuh keeps its noscript check report sorted, small and free of runtime dependencies.

Goal: noscript check for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A canonical link only helps when it points to a reachable page, so this case is handled explicitly.
