---
'rapid-fuzzy': patch
---

The native addons and the WebAssembly build use pin-project-lite 0.2.19 (through `futures-util`), which fixes soundness bugs: 0.2.17 and 0.2.18 were yanked for them.
