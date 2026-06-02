# PlainDate-Like Compare Without Epoch Conversion

Outcome: deferred.

Lexicographic ISO date comparison is equivalent for valid ISO date records and
made compare/equality exports much smaller.

Measured effect:

```text
fns/plaindate compare 562 -> 365
fns/plaindate equals  588 -> 391
```

But raw global size increased:

```text
dist/global.min.js 65239 -> 65277
gzip               21109 -> 21109
```

Deferred until deeper internal cleanup reduces the epoch-conversion path
elsewhere.
