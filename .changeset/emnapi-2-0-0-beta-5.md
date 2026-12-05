---
'rapid-fuzzy': patch
---

The WASI build depends on `@emnapi/core` and `@emnapi/runtime` 2.0.0-beta.5, up from 2.0.0-beta.3. The native addons and the WebAssembly build use pin-project-lite 0.2.19 (through `futures-util`), which fixes soundness bugs: 0.2.17 and 0.2.18 were yanked for them.
