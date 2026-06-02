# Remaining Direct Slot/Record Factories

Outcome: checked.

After the Calendar constructor cleanup, the remaining record factories mostly
serve required roles:

```text
1. Create the record returned by the public function export.
2. Preserve `_str_` debug string attachment.
3. Preserve the shim/native-specific record access layer.
```

No further direct factory/accessor rewrite was applied.
