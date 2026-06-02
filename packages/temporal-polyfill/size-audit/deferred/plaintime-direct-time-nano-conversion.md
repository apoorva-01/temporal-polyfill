# PlainTime Direct Time/Nanosecond Conversion

Outcome: deferred.

The first experiment specialized PlainTime unit movement directly inside
`funcApi/shim/plainTime.ts`. It targeted these narrow exports:

```text
addHours / subtractHours
addMinutes / subtractMinutes
addSeconds / subtractSeconds
addMilliseconds / subtractMilliseconds
addMicroseconds / subtractMicroseconds
addNanoseconds / subtractNanoseconds
```

The existing helper converts the full time record to nanoseconds, adds the unit
delta, wraps within one ISO day, then converts back through shared field
helpers:

```text
timeFieldsToNano(...)
nanoToTimeAndDay(...)[0]
createTimeSlots(...)
```

That path is general and reusable, but narrow PlainTime add/subtract exports
retain more machinery than they really need, including:

```text
givenFieldsToBigNano
nanoToGivenFields
unitNanoMap
unitNameMap
unitNamesAsc
timeFieldNamesAsc
createTimeSlots
pluckProps
divTrunc / modTrunc
```

The function-API-only experiment used direct PlainTime slot arithmetic:

```text
1. Convert known slots to a number nanosecond count with fixed multipliers.
2. Reduce huge finite unit deltas modulo the number of units per day.
3. Wrap the result inside one day.
4. Convert the wrapped nanosecond count back to fixed time fields directly.
```

That was behaviorally attractive for PlainTime because there is no date
component: overflow past midnight wraps within the wall-clock day and discards
the day delta.

Measured effect:

```text
about 234-237 min+gzip bytes saved per affected PlainTime add/subtract export
```

The experiment was reverted because it duplicated conversion and wrapping logic
inside the function API layer. That is the wrong place to maintain the deeper
time-field arithmetic.

A second experiment moved the idea into `internal/timeFieldMath` instead. That
was architecturally better and still improved some narrow PlainTime exports, but
it increased raw global size because the generic `unitMath` path remained needed
by other duration/math code. In other words, the new specialized path sat beside
the old generic path instead of replacing enough of it.

This should be revisited as part of a broader internal time-field math cleanup.
A future pass should aim to:

```text
1. Split exact known-time-field conversion from generic unit-field conversion.
2. Route PlainTime and other fixed time-field callers through the exact helper.
3. Keep generic unit math only for callers that need arbitrary unit maps.
4. Preserve BigInt handling for enormous finite unit deltas before converting
   back to Number.
5. Re-measure fns/plaintime exports and dist/global.min.js together.
```

The important acceptance criterion is global replacement. If the specialized
time conversion can remove enough generic `unitMath` retention, it may become a
good internal change. If it only adds another path next to the generic one, it
will likely repeat the raw global-size regression.
