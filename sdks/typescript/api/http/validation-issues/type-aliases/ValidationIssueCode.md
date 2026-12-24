# Type Alias: ValidationIssueCode

> **ValidationIssueCode** = `"invalid_type"` \| `"invalid_value"` \| `"check_failed"` \| `"missing_key"` \| `"unexpected_key"` \| `"forbidden"` \| `"one_of"` \| `"truncated"`

Defined in: [packages/http/src/validation-issues.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L57)

What kind of problem a [ValidationIssue](../interfaces/ValidationIssue) reports. A closed set:

- `invalid_type`: the value has the wrong type (a string where the schema
  wants a number, a value no member of a union accepts).
- `invalid_value`: the value has the right type but is not allowed (a failed
  transformation, for example).
- `check_failed`: a check on the value failed (`isMinLength`, a custom filter).
- `missing_key`: a required key or tuple element is missing.
- `unexpected_key`: a key the schema does not allow, reported only by a
  schema whose own parse options reject excess keys (the fetcher sets none).
- `forbidden`: the schema cannot process the value (an asynchronous step run
  synchronously, for example).
- `one_of`: the value matches more than one member of an exclusive union.
- `truncated`: the issue tree was cut at a limit before any other issue was
  found.
