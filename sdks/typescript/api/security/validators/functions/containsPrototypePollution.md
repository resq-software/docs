# Function: containsPrototypePollution()

> **containsPrototypePollution**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:165](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L165)

Detect prototype-pollution payloads — `__proto__`, `constructor.prototype`, and the
nested-object forms that arrive through a JSON body or query-string expansion.

**Not the control.** Reject unknown keys with schema validation, build lookup
objects with `Object.create(null)`, and use a merge that skips `__proto__`,
`constructor`, and `prototype`.

## Parameters

### input

`string`

String to scan.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or a single finding of type `"prototype_pollution"`.
