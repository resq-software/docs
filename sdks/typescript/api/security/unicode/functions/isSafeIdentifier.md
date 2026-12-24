# Function: isSafeIdentifier()

> **isSafeIdentifier**(`input`, `maximumLevel?`): `boolean`

Defined in: [unicode/index.ts:402](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L402)

Policy check over [analyzeIdentifier](./analyzeIdentifier).

## Parameters

### input

`string`

Candidate identifier.

### maximumLevel?

[`IdentifierRestrictionLevel`](../type-aliases/IdentifierRestrictionLevel) = `"moderately_restrictive"`

Least restrictive level to accept. Defaults to
  `"moderately_restrictive"`, which admits ordinary multilingual identifiers while
  rejecting Latin/Cyrillic and Latin/Greek mixes.

## Returns

`boolean`

`true` when the identifier sits at or below `maximumLevel` and carries no
  bidirectional controls.
