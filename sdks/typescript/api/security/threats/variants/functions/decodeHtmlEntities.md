# Function: decodeHtmlEntities()

> **decodeHtmlEntities**(`input`): `string`

Defined in: [threats/variants.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/variants.ts#L103)

Decode HTML character references in a single pass.

Handles `&#60;`, `&#x3c;`, and the named subset in NAMED\_ENTITIES, with or
without the trailing semicolon — browsers accept several named references
unterminated and attackers rely on it. Unrecognized references are left verbatim;
this is best-effort detection support, not a rendering path.

## Parameters

### input

`string`

Raw string.

## Returns

`string`

The string with recognized references replaced.

## Example

```ts
decodeHtmlEntities("&#60;script&#62;"); // "<script>"
decodeHtmlEntities("&unknownref;");     // "&unknownref;"
```
