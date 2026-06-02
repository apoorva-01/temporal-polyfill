# Intl Slot-Map Branding

Outcome: rejected.

Tried replacing `getTemporalBrandingAndSlots()` returning `[branding, slots]`
with a function returning the matching internal WeakMap. The shared
`Intl.DateTimeFormat` adapter then used map identity to detect mismatched
Temporal types and called `.get()` on the returned map to read slots.

Baseline, after building `packages/export-size` and `temporal-polyfill`:

```text
global.min.js min+gzip: 21109
Intl:                   26644
toTemporalInstant:      25936
Temporal:               25879
```

Best correct direct-map variant:

```text
global.min.js min+gzip: 21101  (-8)
Intl:                   26668  (+24)
toTemporalInstant:      25931  (-5)
Temporal:               25878  (-1)
```

Other variants tried:

- Eager exported `temporalSlotsMaps` and parallel format-config arrays gave
  better size (`global.min.js` 21089, `Intl` 26642), but bundled ESM crashed on
  import with a TDZ error because Rollup evaluated the array before all imported
  slot maps were initialized.
- Lazy slot/config arrays fixed the TDZ crash, but grew output
  (`global.min.js` 21120, `Intl` 26679).
- Attaching the format config to the WeakMap also passed the smoke check, but
  was worse (`global.min.js` 21115, `toTemporalInstant` 26009,
  `Temporal` 25956).

Smoke check used:

```sh
node -e "import('./dist/index.js').then(({Temporal, Intl}) => { const dtf=new Intl.DateTimeFormat('en-US'); console.log(dtf.format(Temporal.PlainDate.from('2020-01-02'))); try { dtf.formatRange(Temporal.PlainDate.from('2020-01-02'), Temporal.PlainTime.from('12:00')); } catch (err) { console.log(err.constructor.name); } })"
```

Rejected because the safe versions added more complexity than the byte savings
justified. Avoid this approach unless a future bundling/layout change makes the
eager array safe or removes the separate format-config lookup cost.
