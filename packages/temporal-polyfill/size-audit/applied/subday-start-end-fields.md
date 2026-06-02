# PlainDateTime And ZonedDateTime Sub-Day Start/End Fields

Outcome: applied.

PlainDateTime sub-day start helpers and ZonedDateTime sub-day start/end helpers
still used generic `compute*Floor` callbacks. The kept change replaces those
callbacks with direct time-field objects while preserving the existing wrapper
logic.

For ZonedDateTime, the direct objects remain inside `alignedZonedTime`, so
repeated/skipped wall times still use the existing offset and disambiguation
logic.

Measured effect:

```text
dist/global.min.js 65145 -> 65145
gzip               21083 -> 21083

fns/plaindatetime startOfHour         1895 -> 1839
fns/plaindatetime startOfMinute       1889 -> 1838
fns/zoneddatetime startOfHour         3764 -> 3717
fns/zoneddatetime endOfHour           3791 -> 3742
fns/zoneddatetime endOfMicrosecond    3774 -> 3750
```

Additional DST tests were added for repeated-hour and spring-forward gap cases.
