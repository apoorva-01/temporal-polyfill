# Calendar Unused Record Constructors

Outcome: applied.

The function API calendar record factories create instances with
`Object.create(CalendarRecord.prototype)` and then call the slot setter. The
class constructors in both native and shim calendar records were not called, but
their bodies still appeared in bundled output.

Measured effect:

```text
getAnyCalendar     5889 -> 5858
getIntlCalendar    5759 -> 5726
getCoreCalendar     872 -> 843
getGregoryCalendar  720 -> 693
getIsoCalendar      720 -> 689
```

The global size command output stayed flat.
