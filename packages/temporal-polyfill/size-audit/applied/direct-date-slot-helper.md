# Direct Date Slot Helper

Outcome: applied.

`createYearMonthSlots` and `createMonthDaySlots` duplicated the implementation
of `createDateSlots`. Exported aliases reduced raw global size but made narrow
exports larger, so the kept version removes the duplicate helpers and points
call sites directly at `createDateSlots`.

Measured effect:

```text
dist/global.min.js 65239 -> 65145
gzip               21109 -> 21083
```

Representative narrow effects:

```text
fns/plainyearmonth addMonths     4075 -> 4073
fns/plainyearmonth startOfYear   1818 -> 1820
fns/plainmonthday  withFields    4874 -> 4871
fns/plainmonthday  create        2615 -> 2613
```
