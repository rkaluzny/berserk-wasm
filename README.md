# Berserk — WASM release assets

Standalone release repository for the browser build of **Berserk**
(C, licence: GPL-3.0+). The engine source and reproducible
build script live in the main Ultra Analysis repository
(`engines/` and `scripts/build-berserk.sh`).

## Release files

Ultra Analysis needs these generated files at runtime; they are uploaded to a
GitHub Release and intentionally **gitignored** here:

- `engine.js`
- `engine.wasm`

Network files and build tools (if any) are build inputs, not runtime files —
the network is embedded in or fetched alongside the WASM module by the worker.


## Licence

GPL-3.0+. Keep the upstream licence notice with the release.
