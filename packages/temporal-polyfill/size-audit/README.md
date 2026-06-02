# Function API Size Audit

Notes from the function API bundle-size audit. Each file records one audited
change or experiment, grouped by outcome.

## Outcomes

```text
applied   Implemented and kept in this changeset.
rejected  Tried or measured, then reverted because it worsened size, increased
          maintenance cost, or was not worth the tradeoff.
deferred  Promising, but intentionally postponed because it needs deeper
          internal rearchitecture or conflicts with current constraints.
checked   Audited with no code change kept. These are "looked here; nothing
          actionable remains" notes.
```

## Final Snapshot

```text
dist/global.min.js 65239 -> 65145
gzip               21109 -> 21083
```

The final broad check was `pnpm run size --raw --all`. No active audit `todo`
rows remain.
