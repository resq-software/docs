# Function: containsSQLInjection()

> **containsSQLInjection**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:179](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L179)

Detect SQL-injection patterns in a value bound for a query.

**Not a replacement for parameterized queries.** A bound parameter is safe whatever
keywords it contains; an interpolated one is unsafe however many signatures it
dodges. Use this for telemetry alongside binding, never instead of it.

## Parameters

### input

`string`

String to scan. Truncated at 100 000 characters.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or one finding of type `"sql_injection"`.
