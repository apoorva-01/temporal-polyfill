# PlainDate Start/End Bounds Shortcut

Outcome: rejected.

PlainDate start/end helpers route through construction paths that check ISO date
bounds. Removing that looked attractive because the input record is already
valid.

Rejected because the aligned result can move outside Temporal's supported range.
For example, a valid min-range PlainDate can have a start-of-year or
start-of-month before the lower bound.
