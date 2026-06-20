# mermaid-ascii — `flowchart TB`: middle of three labeled out-edges silently drops its label

In a top-down (`TB`/`TD`) flowchart, when a single node has three labeled out-edges, the middle edge's label is silently dropped from the rendered output. The edge itself is still drawn — only its label vanishes, with no error. The same graph in `LR` renders all three labels, isolating this to TB connector-label placement rather than parsing or data loss.

## Reproduction

```bash
mermaid-ascii -f repro-tb.mmd
```

`repro-tb.mmd`:

```mermaid
flowchart TB
    A -->|alpha| B
    A -->|beta| C
    A -->|gamma| D
```

## Expected

Every labeled edge renders its label regardless of layout direction. In `TB`, the `beta` label on A→C should appear on that connector just as it does in `LR`.

## Actual

`alpha` (A→B) and `gamma` (A→D) render, but `beta` (A→C, the middle edge) is missing. The A→C edge is still drawn — only its label is gone.

```
┌───────┐
│   A   ├─gamma─┬─┐
└───┬───┘       └─┼─────────┐
    │             │         │
  alpha           │         │
    │             ▼         ▼
    ▼           ┌───┐     ┌───┐
┌───────┐       │ C │     │ D │
│   B   │       └───┘     └───┘
└───────┘
```

### Contrast: same graph as `LR` renders all three labels

Run `mermaid-ascii -f contrast-lr.mmd` (same input, only `TB` → `LR`): `alpha`, `beta`, and `gamma` are all present. This is the same tool on the same graph, so it isolates the bug to TB layout.

## Valid Mermaid

This is valid Mermaid — the snippet renders correctly (all three labels) in [mermaid.js](https://mermaid.live) and in `mmdr` (the Rust renderer; all three labels confirmed present).

## Versions

- mermaid-ascii: git rev `6fffb8e` (`1.2.0-unstable`, built 2026-04-27). No `--version` flag; the git rev is the identifier.
- OS: Linux x86_64

## Related Issue

https://github.com/AlexanderGrooff/mermaid-ascii/issues/70
