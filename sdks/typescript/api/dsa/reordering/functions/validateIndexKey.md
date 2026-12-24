# Function: validateIndexKey()

> **validateIndexKey**(`index`): `asserts index is IndexKey`

Defined in: [reordering.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/reordering.ts#L68)

Assert that an externally-sourced string is a canonical [IndexKey](../type-aliases/IndexKey),
narrowing it in place on success.

## Parameters

### index

`string`

The candidate key (e.g. read from storage or a request).

## Returns

`asserts index is IndexKey`

## Throws

With message `invalid index: <index>` when `index` is the
  reserved smallest-integer key or otherwise not a canonical order key.
