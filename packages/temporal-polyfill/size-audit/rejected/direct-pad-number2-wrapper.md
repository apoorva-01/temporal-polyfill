# Direct padNumber2 Wrapper

Outcome: rejected.

Replacing `padNumber2 = bindArgs(padNumber, 2)` with a direct one-argument arrow
helped many narrow formatting-heavy exports, but increased raw global size.

Measured effect:

```text
fns/instant create                1663 -> 1638
fns/instant toSimpleString        1057 -> 1034
fns/zoneddatetime startOfDay      3010 -> 2983
fns/zoneddatetime toSimpleString  1511 -> 1487

dist/global.min.js 65239 -> 65242
gzip               21109 -> 21109
```

Rejected because raw global size increased.
