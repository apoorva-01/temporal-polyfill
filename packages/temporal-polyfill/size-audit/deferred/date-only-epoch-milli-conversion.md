# Date-Only Epoch Milli Conversion

Outcome: deferred.

The experiment added a date-only inverse to `isoDateToEpochMilli`, tentatively
named `epochMilliToIsoDate`, and routed date-only movement through it. The goal
was to avoid using the heavier date-time conversion helper when the caller only
needs `year`, `month`, and `day`.

The main affected paths were:

```text
internal/move.ts
  moveByDays
  dateAddWithOverflow

funcApi/shim/moveUtils.ts
  moveByYears
  moveByMonths
```

Those functions currently end up near date-time conversion machinery because the
shared epoch conversion path returns a full ISO date-time shape. Date-only
function API exports then pay for fields and helper code that are not observable
in the result.

The experiment helped narrow date movement exports because they could round-trip
through epoch milliseconds and come back with a date-only record shape directly.

Measured narrow effects:

```text
fns/plaindate addDays          2646 -> 2603
fns/plaindate addMonths        3327 -> 3285
fns/plaindate withDayOfMonth   3040 -> 2997
fns/plainyearmonth addMonths   4075 -> 4036
fns/plainyearmonth fromString  4148 -> 4110
```

But the standalone internal helper increased global size:

```text
dist/global.min.js 65239 -> 65412
gzip               21109 -> 21140
```

The reason is that the new helper mostly sat beside the existing date-time
converter instead of replacing it. Other code paths still retained the generic
date-time conversion graph, so global bundles paid for both shapes.

This should be revisited as an internal rearchitecture, not as a one-off
function API optimization. A better future pass would:

```text
1. Split epoch -> ISO date and epoch -> ISO date-time conversion intentionally.
2. Route date-only operations through the date-only helper everywhere possible.
3. Keep date-time conversion only for callers that really need time fields.
4. Re-measure both narrow fns/* exports and dist/global.min.js before keeping it.
```

The key threshold for accepting it later is replacement. If the date-only helper
can remove enough use of the date-time converter, this should become a net win.
If it only adds another helper next to the current one, it is likely to repeat
the global-size regression above.
