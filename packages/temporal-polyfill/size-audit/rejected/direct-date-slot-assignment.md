# Direct Date Slot Assignment

Outcome: rejected.

Direct `year`/`month`/`day` assignment in date slot factories helped a few
narrow exports but increased global size.

Measured effect:

```text
fns/plaindate withCalendar      1431 -> 1351
fns/plaindate toPlainYearMonth  3415 -> 3359

dist/global.min.js 65239 -> 65314
gzip               21109 -> 21114
```

Rejected until a broader slot-field cleanup can remove more generic plucking
machinery at once.
