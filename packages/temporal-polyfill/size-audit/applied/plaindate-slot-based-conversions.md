# PlainDate Slot-Based Conversions

Outcome: applied.

`PlainDateFns.toPlainYearMonth` and `PlainDateFns.toPlainMonthDay` previously
used class-API-oriented conversion helpers that read fields back from the public
record. Function API shim records already have internal slots, so the kept
change computes calendar-facing fields from slots and calls the existing
`createPlainYearMonthFromFields` / `createPlainMonthDayFromFields` helpers.

Measured effect:

```text
fns/plaindate toPlainYearMonth 3415 -> 2999
fns/plaindate toPlainMonthDay  4357 -> 4001
```

Global size stayed flat.
