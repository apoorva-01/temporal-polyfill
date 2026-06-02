# Date-Only Epoch Milli Conversion

Outcome: deferred.

Adding `epochMilliToIsoDate` and routing date-only move paths through it made
several narrow exports smaller.

Measured narrow effects:

```text
fns/plaindate addDays          2646 -> 2603
fns/plaindate addMonths        3327 -> 3285
fns/plaindate withDayOfMonth   3040 -> 2997
fns/plainyearmonth addMonths   4075 -> 4036
```

But the standalone internal helper increased global size:

```text
dist/global.min.js 65239 -> 65412
gzip               21109 -> 21140
```

Deferred until the epoch conversion layer can be split more deeply so the
date-only helper replaces, rather than sits beside, the DateTime converter.
