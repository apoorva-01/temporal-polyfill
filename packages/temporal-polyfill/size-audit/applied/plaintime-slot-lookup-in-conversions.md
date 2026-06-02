# PlainTime Slot Lookup In Conversions

Outcome: applied.

`PlainDate.toPlainDateTime`, `PlainDate.toZonedDateTime`, and
`PlainDateTime.withPlainTime` used or retained PlainTime class-layer access just
to distinguish a PlainTime function record from an already-shaped `TimeFields`
object. The kept change uses the existing WeakMap slot lookup where the API
allows either shape.

Measured effect:

```text
fns/plaindate toPlainDateTime    2676 -> 2599
fns/plaindate toZonedDateTime    6034 -> 6028
fns/plaindatetime withPlainTime  2653 -> 2571
```

The `ZonedDateTime.withPlainTime` alias-bypass variant saved only 5 bytes and
was rejected because it bypassed the intended shim-specific accessor.
