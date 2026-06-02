# Narrow Date And DateTime Diffs

Outcome: applied.

The shared diff helper accepted date-only, date-time, and zoned marker shapes.
Narrow function API exports were retaining generic marker conversion and runtime
shape checks they did not need.

Kept changes:

```text
PlainDate diffDays/diffWeeks use direct ISO day distance.
PlainDate/PlainYearMonth large-unit diffs use a date-only path.
PlainDateTime diffs use DateTime-only epoch conversion and movement.
```

Measured effect:

```text
fns/plaindate diffDays            2362 -> 1941
fns/plaindate diffWeeks           2363 -> 1944
fns/plaindate diffYears           5085 -> 4810
fns/plaindate diffMonths          5090 -> 4813
fns/plaindatetime diffYears       5091 -> 5023
fns/plaindatetime diffMonths      5094 -> 5026
fns/plainyearmonth diffYears      5085 -> 4816
fns/plainyearmonth diffMonths     5090 -> 4819
```

Global size stayed flat for this family.
