# PlainYearMonth/PlainMonthDay ToPlainDate Split Helper

Outcome: rejected.

Splitting `convertPlainYearMonthToDate` and `convertPlainMonthDayToDate` so
function API shim records could pass receiver fields directly did not pay off.

Measured effect:

```text
fns/plainyearmonth toPlainDate 4469 -> 4473
fns/plainmonthday  toPlainDate 4478 -> 4489

dist/global.min.js 65239 -> 65275
gzip               21109 -> 21117
```

The experiment was reverted.
