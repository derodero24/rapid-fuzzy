---
"rapid-fuzzy": patch
---

The WASI fallback build now turns a lone UTF-16 surrogate into U+FFFD like the native and browser builds, instead of swallowing the character after it. This comes from updating emnapi to 2.0.0-rc.1. The JS loader also skips reading the platform package's version unless `NAPI_RS_ENFORCE_VERSION_CHECK` is set (@napi-rs/cli 3.13.0).
