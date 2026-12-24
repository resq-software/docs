# Function: stripInvisibleCharacters()

> **stripInvisibleCharacters**(`input`): `string`

Defined in: [unicode/index.ts:312](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L312)

Remove invisible formatting and bidirectional control characters.

## Parameters

### input

`string`

String to clean.

## Returns

`string`

The string without those code points. Non-string input yields `""`.
