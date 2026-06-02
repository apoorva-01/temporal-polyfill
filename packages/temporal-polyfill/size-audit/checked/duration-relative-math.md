# Duration Relative Math

Outcome: checked.

`Duration.add` and `Duration.subtract` already use the no-`relativeTo` path.
`Duration.total`, `Duration.compare`, and `Duration.round` are large because one
public export must support fixed day-time math and relative calendar/zoned math.

Representative sizes:

```text
fns/duration round     8082
fns/duration total     5705
fns/duration compare   5073
fns/duration subtract  2402
fns/duration add       2398
```

No change applied.
