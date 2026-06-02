# Constructor Helper Inlines

Outcome: rejected.

Inlining or bypassing `construct*Slots` in function API `create` exports made
narrow bundles smaller, but duplicated constructor validation that belongs in
`internal/construct`.

Measured narrow effects:

```text
fns/instant create         1663 -> 1660
fns/zoneddatetime create   5787 -> 5762
fns/plaindate create       2686 -> 2669
fns/plaindatetime create   3071 -> 3048
fns/plainyearmonth create  2092 -> 2074
fns/plainmonthday create   2615 -> 2595
```

`PlainTimeFns.create` worsened:

```text
fns/plaintime create 1695 -> 1699
```

All constructor-helper inlines were reverted because the maintenance cost was
not worth the narrow size win.
