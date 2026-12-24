# Function: capitalize()

> **capitalize**(`str`): `string`

Defined in: [packages/helpers/src/formatting/string.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/string.ts#L40)

Upper-case the first character of a string and leave the rest
unchanged. ASCII-aware; for full Unicode title-casing use
`Intl.Segmenter` plus locale-aware case mapping.

## Parameters

### str

`string`

Input string. Empty input returns `""`.

## Returns

`string`

The string with its first character upper-cased.

## Example

```ts
capitalize("hello");      // → "Hello"
capitalize("hELLO");      // → "HELLO" (only first char changes)
capitalize("");           // → ""
```
