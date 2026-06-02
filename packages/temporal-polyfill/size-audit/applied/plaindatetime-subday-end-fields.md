# PlainDateTime Sub-Day End Fields

Outcome: applied.

PlainDateTime end-of-unit helpers at or below day used a generic alignment path
that floored fields, converted to epoch nanoseconds, added a final nanosecond
delta, then converted back. For these units the ISO date never changes, so the
kept change sets the final time fields directly.

Measured effect:

```text
fns/plaindatetime endOfDay          2936 -> 1865
fns/plaindatetime endOfHour         3001 -> 1884
fns/plaindatetime endOfMinute       2996 -> 1881
fns/plaindatetime endOfSecond       2989 -> 1875
fns/plaindatetime endOfMillisecond  2976 -> 1871
fns/plaindatetime endOfMicrosecond  2969 -> 1865
```

Shared max-time object/helper variants were tried and reverted because they made
the narrow exports larger.
