---
'rapid-fuzzy': patch
---

The WebAssembly build uses serde_json 1.0.157, which fixes RUSTSEC-2026-0649 and RUSTSEC-2026-0650, and serde 1.0.230 in place of the yanked 1.0.229. The WASI build depends on `@emnapi/core` and `@emnapi/runtime` 2.0.0-beta.6 and `@napi-rs/wasm-runtime` ~1.3.0.
