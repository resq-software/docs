# ~~Function: validateSafeName()~~

> **validateSafeName**(`input`): `boolean`

Defined in: [validators.ts:1120](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L1120)

Validate a human name field.

## Parameters

### input

`string`

Candidate name.

## Returns

`boolean`

`true` when the value is a plausible name.

## Deprecated

Renamed to [validatePersonName](./validatePersonName). The old name implied a general
  "safe name" check and was implemented as one, running injection and homoglyph
  detectors against people's names. Behaviour now matches
  [validatePersonName](./validatePersonName).
