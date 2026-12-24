# Function: isSafeInput()

> **isSafeInput**(`input`, `config?`): `boolean`

Defined in: [validators.ts:339](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L339)

Boolean shortcut over [detectThreatPatterns](./detectThreatPatterns).

## Parameters

### input

`string`

String to test.

### config?

[`ThreatDetectionConfig`](../interfaces/ThreatDetectionConfig)

Optional detector toggles.

## Returns

`boolean`

`true` when no detector fires.
