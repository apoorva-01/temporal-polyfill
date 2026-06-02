# PlainDate-Like Compare Without Epoch Conversion

Outcome: deferred.

The experiment changed `compareIsoDateFields` from epoch-millisecond comparison
to direct lexicographic ISO field comparison.

The current shape converts both valid ISO date records through JavaScript's
legacy `Date` bridge:

```ts
compareNumbers(
  isoDateToEpochMilli(isoFields0)!,
  isoDateToEpochMilli(isoFields1)!,
)
```

For already-valid ISO date records, chronological order is equivalent to
lexicographic order by:

```text
year
month
day
```

So the experimental implementation compared those fields directly and avoided
retaining the epoch-millisecond conversion path in narrow compare/equality
exports. This is especially appealing for function API compare helpers because
they already operate on internal slots; they are not reading arbitrary user
objects at this point.

The helper is shared by several PlainDate-like comparisons, so one internal
change affected multiple narrow export families:

```text
PlainDate compare/equality
PlainDateTime compare/equality date portion
PlainYearMonth compare/equality
PlainMonthDay compare/equality
```

Measured effect:

```text
fns/plaindate compare 562 -> 365
fns/plaindate equals  588 -> 391
```

Other PlainDate-like compare/equality exports also benefited, but the broad size
command showed a raw global regression:

```text
dist/global.min.js 65239 -> 65277
gzip               21109 -> 21109
```

The likely reason is that direct comparison added a new comparison shape while
the epoch conversion path was still retained elsewhere. The narrow exports got
smaller, but the global bundle paid for both paths.

This should be revisited only as part of deeper internal cleanup. A future pass
should aim to:

```text
1. Use direct field comparison for valid ISO date records consistently.
2. Remove or reduce date-only comparison's dependency on epoch conversion.
3. Confirm no caller relies on epoch conversion for validation or coercion.
4. Re-measure raw global size, not just narrow compare/equality exports.
```

The key acceptance criterion is raw global size. Gzip stayed flat in the
experiment, but the raw increase makes it a poor standalone change right now.
