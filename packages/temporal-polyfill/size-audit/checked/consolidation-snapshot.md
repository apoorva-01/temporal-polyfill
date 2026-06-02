# Consolidation Snapshot

Outcome: checked.

Final broad size snapshot after kept changes and rejected experiment reverts:

```text
dist/global.min.js 65145
gzip               21083
```

Relative to the original audit baseline:

```text
dist/global.min.js 65239 -> 65145
gzip               21109 -> 21083
```

The final broad command was `pnpm run size --raw --all`.
