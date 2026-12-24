# Function: containsPathTraversal()

> **containsPathTraversal**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:221](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L221)

Detect path-traversal payloads — `../`, its percent-encoded and double-encoded
forms, NUL truncation, and references to sensitive system paths.

**Not the control.** Use `resolveContainedPath` from
`@resq-systems/security/paths`, which resolves the candidate against a base
directory and verifies containment — a check that also catches absolute paths and
separator tricks no signature enumerates.

## Parameters

### input

`string`

String to scan.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or one finding of type `"path_traversal"`.
