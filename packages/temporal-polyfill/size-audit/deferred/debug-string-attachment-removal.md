# Debug String Attachment Removal

Outcome: deferred.

Changing `attachDebugString` to a no-op lets Terser drop formatter paths used
only to compute the non-standard `_str_` debug property.

Measured effect:

```text
dist/global.min.js 65239 -> 65053
gzip               21109 -> 21017

fns/plainyearmonth create       2092 -> 2034
fns/plainyearmonth toPlainDate  4469 -> 4407
fns/plainmonthday create        2615 -> 2553
fns/plainmonthday toPlainDate   4478 -> 4415
```

Deferred because `_str_` is intentionally required for cross-environment console
debugging.
