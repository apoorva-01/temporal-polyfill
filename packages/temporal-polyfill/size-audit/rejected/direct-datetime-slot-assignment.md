# Direct DateTime Slot Assignment

Outcome: rejected.

Directly assigning every DateTime slot field in `createDateTimeSlots` looked
promising for PlainDateTime start/end helpers, but compressed worse than the
existing shared `combineDateAndTime`/plucking path while that path is still used
elsewhere.

Measured effect:

```text
dist/global.min.js 65239 -> 65384
gzip               21109 -> 21135
```

Rejected as a standalone internal change.
