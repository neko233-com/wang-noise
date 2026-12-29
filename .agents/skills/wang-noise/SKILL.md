---
name: wang-noise
description: "Generate deterministic seeded value/FBM/Worley noise for Wang tools."
---

<!-- wang-library-agent-skill:v1 -->
# wang-noise

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-noise`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `c8c60f821ea44fe194aaf727ca4980f371c19705` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `noise = { git = "https://github.com/neko233-com/wang-noise", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import noise;`. Do not silently update an existing lock.

## Choose the API

`Value`, `Fbm`, `Worley`

- Supply explicit seed and coordinates, verify deterministic samples and output range over small grids.

## Boundaries

- Noise primitives, not full procedural world generator or hardware sampling/performance claim.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Noise.test.wang`.
- Example from repo root: `wang test tests/Noise.test.wang --strict -j 1` and `wang test tests/Noise.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
