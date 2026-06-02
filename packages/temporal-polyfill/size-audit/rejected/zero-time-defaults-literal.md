# Zero Time Defaults Literal

Outcome: rejected.

Replacing `timeFieldDefaults = zipPropsConst(timeFieldNamesAsc, 0)` with a
direct literal saved a few bytes in some narrow start/end exports, but increased
global raw and gzip size.

Measured effect:

```text
fns/zoneddatetime startOfDay  3010 -> 3009
fns/plaindatetime startOfDay  1857 -> 1851

dist/global.min.js 65239 -> 65299
gzip               21109 -> 21124
```

Several nearby exports also regressed, so the experiment was reverted.
