# tuzot-escape-lint design notes

These design notes explain why tuzot-escape-lint keeps its escape lint report sorted, small and free of runtime dependencies.

Goal: escape lint for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Keys outside any section are accepted by some parsers and rejected by others, so this case is handled explicitly.
