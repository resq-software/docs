# Function: isValidUrl()

> **isValidUrl**(`url`): `url is SafeUrl`

Defined in: [sanitize.ts:1022](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L1022)

Validates if a string is a safe URL using Effect Schema.

Narrows the input to [SafeUrl](../type-aliases/SafeUrl) on success.

## Parameters

### url

`string`

The string to validate.

## Returns

`url is SafeUrl`

true if valid and safe URL, false otherwise.
