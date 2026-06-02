# Formatting Exports

Outcome: checked.

`toSimpleString` exports and record `toJSON` methods already use lean
`format*IsoAuto` helpers. The heavier `toString` exports retain option parsing,
rounding, calendar display, offset display, and time-zone display because their
public API accepts options.

Representative sizes:

```text
fns/instant toString              5563
fns/instant toSimpleString        1057
fns/zoneddatetime toString        2828
fns/zoneddatetime toSimpleString  1511
```

No change applied.
