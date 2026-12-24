# Function: sanitizeJson()

> **sanitizeJson**(`jsonString`): `unknown`

Defined in: [sanitize.ts:697](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L697)

Sanitizes and safely parses a JSON string, removing suspicious syntax elements that could
potentially result in JSON polyglot exploits or prototype pollution.

The result is returned as `unknown` — this function performs **no** schema
validation, so it cannot honestly promise any concrete shape for
attacker-controlled input. Narrow the result yourself, or prefer
[parseJsonWithSchema](./parseJsonWithSchema), which validates against an Effect Schema and
returns a typed `Option`.

## Parameters

### jsonString

`string`

The JSON string to sanitize and parse.

## Returns

`unknown`

The parsed value (as `unknown`) if valid, or `null` if invalid.

## Example

```typescript
const obj = sanitizeJson('{"foo":"bar"}');
// obj: unknown — narrow before use, or use parseJsonWithSchema
```
