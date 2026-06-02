# Record Setter Inlining

Outcome: rejected.

Inlining one-use `setPlainYearMonthShimRecordSlots` and
`setPlainMonthDayShimRecordSlots` into record factories preserved `_str_`
behavior but made narrow exports larger.

Measured effect:

```text
fns/plainyearmonth create      2092 -> 2100
fns/plainyearmonth fromFields  3480 -> 3489
fns/plainmonthday create       2615 -> 2623
fns/plainmonthday fromFields   4520 -> 4528
```

The helper boundary compresses better than repeated direct calls.
