# ZonedDateTime Start/End/Rounding

Outcome: checked.

The remaining ZonedDateTime start/end/round exports are large because they are
time-zone protocol operations. They retain machinery for matching instants,
start-of-day, skipped and repeated wall times, custom time-zone protocol
validation, and offset preservation.

The only kept local change in this family was replacing sub-day time-field floor
callbacks with direct objects while preserving `alignedZonedTime`. No broader
rounding rewrite was applied.
