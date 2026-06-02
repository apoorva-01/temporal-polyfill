# Now Exports

Outcome: checked.

Measured sizes:

```text
fns/now zonedDateTimeISO 5656
fns/now plainDateTimeISO 5297
fns/now plainDateISO     5106
fns/now plainTimeISO     4803
fns/now instant          1519
fns/now timeZoneId        196
```

The date/time Now exports retain current epoch lookup, time-zone ID
canonicalization, time-zone querying, ISO conversion, record construction, and
`_str_` formatting. No local change applied.
