# Function: containsNoSQLInjection()

> **containsNoSQLInjection**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:190](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L190)

Detect NoSQL operator injection — `$where`, `$ne`, `$regex`, and the object and
array forms that bypass authentication filters in document stores.

## Parameters

### input

`string`

String to scan.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or one finding of type `"nosql_injection"`.
