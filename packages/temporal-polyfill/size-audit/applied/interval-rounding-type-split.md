# Interval Rounding Type Split

Outcome: applied.

`roundDateTimeToInterval` was shared by PlainDate, PlainDateTime, and
PlainYearMonth. It had to branch on whether the input carried time fields.

The kept split uses:

```text
roundDateToInterval      date-only callers, via isoDateToEpochMilli
roundDateTimeToInterval  PlainDateTime callers, via isoDateTimeToEpochNano
```

Measured effect:

```text
fns/plaindate roundToYear       3815 -> 3814
fns/plaindate roundToMonth      3926 -> 3929
fns/plaindate roundToWeek       3951 -> 3951
fns/plaindatetime roundToYear   4039 -> 4024
fns/plaindatetime roundToMonth  4153 -> 4139
fns/plaindatetime roundToWeek   4178 -> 4163
fns/plainyearmonth roundToYear  3512 -> 3386
```

The PlainDate month export grew by 3 bytes, but the family is net smaller.
