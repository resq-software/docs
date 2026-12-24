# Function: getThreatErrorMessage()

> **getThreatErrorMessage**(`result`): `string`

Defined in: [validators.ts:1172](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L1172)

Render a user-facing error message for a detection result.

Uses only the **first** finding: enumerating every category that fired leaks the
shape of the rule set to whoever is probing it. Log `result.threats` server-side for
diagnostics and return this to the client.

## Parameters

### result

A [ThreatDetectionResult](../interfaces/ThreatDetectionResult), a `ThreatScanResult`-shaped object,
  or any `{ isSafe, threats }` pair.

#### isSafe

`boolean`

#### threats

readonly [`ThreatSummary`](../interfaces/ThreatSummary)[]

## Returns

`string`

A message, or `""` when the result is safe — so `message || undefined`
  works at a call site.
