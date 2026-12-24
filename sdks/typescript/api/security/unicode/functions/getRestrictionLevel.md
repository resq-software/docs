# Function: getRestrictionLevel()

> **getRestrictionLevel**(`input`): [`IdentifierRestrictionLevel`](../type-aliases/IdentifierRestrictionLevel)

Defined in: [unicode/index.ts:212](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L212)

Classify a string against the UTS #39 restriction levels.

## Parameters

### input

`string`

String to classify.

## Returns

[`IdentifierRestrictionLevel`](../type-aliases/IdentifierRestrictionLevel)

The most restrictive level the string satisfies.
