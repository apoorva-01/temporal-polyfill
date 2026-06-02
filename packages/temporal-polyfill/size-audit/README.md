# Size Audit

Notes from bundle-size audits for `temporal-polyfill`. Each file records one
audited change or experiment, grouped by outcome.

## Instructions

Use [`func-api-instructions.md`](func-api-instructions.md) for the specific
workflow, measurement discipline, and subagent guidance for function API export
audits. Other size-audit work can still use the outcome folders below for
recording applied, rejected, deferred, and checked experiments.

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
