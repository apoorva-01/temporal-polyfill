# PlainTime Direct Time/Nanosecond Conversion

Outcome: deferred.

Specializing PlainTime unit movement in `funcApi/shim/plainTime.ts` avoided
generic `timeFieldsToNano`, `nanoToTimeAndDay`, `createTimeSlots`, and
field/unit conversion helpers in narrow add/subtract exports.

Measured effect:

```text
about 234-237 min+gzip bytes saved per affected PlainTime add/subtract export
```

Deferred because the first version duplicated logic in the function API layer.
The later internal specialization also helped narrow exports, but increased raw
global size while generic `unitMath` was still retained elsewhere.
