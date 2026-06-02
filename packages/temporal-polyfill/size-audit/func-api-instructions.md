# Function API Bundle Size Auditing

This guide is for agents doing targeted bundle-size work on the tree-shakeable
function API exports. Keep the work scoped to `packages/temporal-polyfill`.

## Goal

Find small, local changes that let unused implementation paths tree-shake out of
individual `fns/*` exports. Prefer re-plumbing over redesign.

Good changes usually look like:

- Moving construction/validation logic from a retained record class constructor
  into the public `create(...)` export.
- Splitting a broad helper into a smaller helper for a provably narrower case.
- Inlining tiny helpers when only one export family needs them.
- Passing already-computed slots/fields to an existing factory instead of going
  through a heavier public construction path.
- Removing newly unused helpers after DRY-up or inlining.

Avoid changes that require broad architecture changes, change public semantics,
or rewrite core algorithms just to reduce bytes. The upper bound for acceptable
algorithmic change is roughly a small special-case like a `startOf*` function
that only clears time fields on an already-valid record and can skip a generic
bounds-checking path.

## Commands

Run commands from `packages/temporal-polyfill` unless noted.

If the export-size package has not been built in this worktree, build it first:

```sh
cd ../export-size
pnpm run build
```

Before measuring, always build `temporal-polyfill`:

```sh
cd ../temporal-polyfill
pnpm run build
```

Generate raw size output for one Temporal type:

```sh
pnpm run size --raw fns/plaindatetime --output
```

The local shell may have `pn` as an alias for `pnpm run`, so this is equivalent
in that environment:

```sh
pn size --raw fns/plaindatetime --output
```

Do not run bare `pnpm run size`; use `--raw`, and usually pass one explicit
entrypoint while auditing.

Common entrypoints:

```sh
fns/instant
fns/plaindate
fns/plaintime
fns/plaindatetime
fns/plainyearmonth
fns/plainmonthday
fns/zoneddatetime
fns/duration
fns/calendar
```

## Generated Output

`--output` writes files under:

```text
export-size-output/
  bundled/
  minified/
```

Inspect the readable files in `export-size-output/bundled/` first. Compare
exports in the same method family, for example:

```text
export-size-output/bundled/addSeconds.js
export-size-output/bundled/subtractSeconds.js
export-size-output/bundled/diffYears.js
export-size-output/bundled/roundToHour.js
export-size-output/bundled/startOfHour.js
export-size-output/bundled/equals.js
```

When you see a surprising helper in a bundled output file:

1. Search for the helper in `src/` with `rg`.
2. Identify which exported function pulled it in.
3. Check whether the helper is needed for semantics in this specific export.
4. Prefer moving or splitting plumbing so the helper is only retained by exports
   that need it.
5. Rebuild and rerun the same size command.

## Audit Order

Start with broad, low-risk plumbing patterns before method-specific work:

1. Record construction paths: check whether retained classes carry constructor
   logic that only `create(...)` needs.
2. Shared tiny helpers: inline or simplify helpers after confirming the invariant
   behind them, such as cached calendar identity.
3. Direct slot/record factories: prefer internal factories when inputs are
   already validated/refined.

Then audit by method family. This parallelizes well if each agent owns one
family across all Temporal types:

1. Equality and comparison: `equals`, `compare`.
2. Start/end/rounding: `startOf*`, `endOf*`, `roundTo*`.
3. Add/subtract and unit moves: `add*`, `subtract*`.
4. Difference and totals: `diff*`, `total`, `round` for `Duration`.
5. Field mutation and conversion: `with*`, `toPlain*`, `toZonedDateTime*`,
   `toInstant`.
6. Parsing/creation: `fromString`, `fromFields`, `create`.
7. Formatting last: `toString`, `toLocaleString`, `createFormat`. These often
   retain Intl-related code, and many apparent wins are not worth broad shims.

Within each family, use a simple-to-complex type order:

1. `instant`
2. `plaintime`
3. `plaindate`
4. `plainyearmonth`
5. `plainmonthday`
6. `plaindatetime`
7. `zoneddatetime`
8. `duration`
9. `calendar`

`ZonedDateTime` deserves extra caution. It has real time-zone semantics around
gaps, repeats, offset preference, and transitions. Do not simplify wall-clock
alignment logic unless tests clearly cover the behavior and the semantic
argument is strong.

## Parallel Subagent Plan

This work can be parallelized by method family. A good coordinator should assign
one family to each subagent, ask each subagent to audit that family across all
Temporal types, then do one integration pass.

Suggested work packets:

- Agent A: equality and ordering: `equals`, `compare`.
- Agent B: unit movement: `add*`, `subtract*`.
- Agent C: differences and totals: `diff*`, `total`, `round` for `Duration`.
- Agent D: start/end/rounding: `startOf*`, `endOf*`, `roundTo*`.
- Agent E: mutation and conversion: `with*`, `toPlain*`,
  `toZonedDateTime*`, `toInstant`.
- Agent F: parsing and construction: `fromString`, `fromFields`, `create`.
- Agent G: formatting, only if needed: `toString`, `toLocaleString`,
  `createFormat`.

Subagent rules:

- Own one method family across all types. Do not opportunistically refactor
  unrelated method families.
- Record baseline sizes for the specific exports being audited before editing.
- Inspect the generated `export-size-output/bundled/*.js` files for those
  exports and cite the retained code being targeted.
- Prefer local plumbing changes. Do not introduce broad abstractions just to
  share code across agents.
- Avoid touching shared internals unless the change clearly benefits the owned
  family and has low semantic risk.
- If touching shared internals, explicitly list every method family that might
  be affected so the integrator can rerun the right checks.
- If touching `ZonedDateTime`, cite existing coverage for gaps/repeats/offsets
  or add focused Vitest coverage before claiming the optimization is safe.
- If an optimization looks promising but risky, leave it as a note instead of
  implementing it.

Integrator rules:

- Merge one subagent's changes at a time and resolve conflicts deliberately.
- Re-run `pnpm run lint`, `pnpm run tsc`, `pnpm run vitest`, and
  `pnpm run build` after integration.
- Re-run size for every entrypoint touched by any subagent.
- Check that expected tradeoffs are acceptable. For example, moving construction
  logic into `create` may make `create` larger while shrinking other exports.
- Reject changes that save bytes by weakening option ordering, observability,
  Temporal limits, calendar identity, or time-zone semantics.

## What To Look For

Useful signals in bundled output:

- Public constructors or public `create` logic retained by unrelated exports.
- Generic helpers retained for a narrower export where inputs are already
  validated.
- String formatting, calendar ID, or error-message code retained in a numeric or
  identity-only export.
- Epoch-nano/date bounds code retained by an operation that cannot change the
  date or leave range.
- Spread/destructuring through a public path where an internal tuple/slots path
  already exists.

Be careful with:

- Option ordering and observable property access.
- `Array.prototype[Symbol.iterator]` observability in test262-sensitive paths.
- Null-prototype internal option bags.
- Calendar and time-zone identity/caching invariants.
- Temporal limits near min/max years.
- DST gaps and repeated local times for `ZonedDateTime`.

## Measurement Discipline

For each change or batch:

1. Record the before size table for the entrypoint(s) being audited.
2. Make the smallest source change that explains the retained code.
3. Run:

   ```sh
   pnpm run lint
   pnpm run tsc
   pnpm run vitest
   pnpm run build
   pnpm run size --raw fns/<type> --output
   ```

4. Inspect the regenerated `export-size-output/bundled/*.js` file that motivated
   the change.
5. Note both wins and tradeoffs. It is normal for `create` to grow slightly when
   construction logic moves there.

For risky changes, add or expand Vitest coverage before relying on size output.
For test262-related fixes, remember that test262 uses built output, so run
`pnpm run build` before `pnpm run test262`.

## Reporting

A good handoff summary includes:

- Which entrypoint and method family were audited.
- The before/after size for the affected exports.
- Which generated bundled files were inspected.
- The source files changed.
- Tests run, including any skipped native project caveat when
  `globalThis.Temporal` is unavailable.
- Any rejected optimization ideas and why they were too risky.
