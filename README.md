# wang-noise

English | [简体中文](README-CN.md)

Deterministic value noise, FBM and Worley noise.

## APIs

- `Value`/`Fbm`/`Worley` seeded deterministic sampling
- Integer hash based, no global state
- Value is in [-1, 1]; fBm with positive finite gain/lacunarity is a weighted average; Worley is a nonnegative F1 distance

## Test

```bash
CWANG=0 wang test tests/*.test.wang
CWANG=0 wang test --native tests/*.test.wang
```
