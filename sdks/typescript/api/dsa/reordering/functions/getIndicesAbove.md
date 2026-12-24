# Function: getIndicesAbove()

> **getIndicesAbove**(`below`, `n`): [`IndexKey`](../type-aliases/IndexKey)[]

Defined in: [reordering.ts:110](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/reordering.ts#L110)

Generate `n` keys that all sort after `below`, evenly spaced.

Jittered (non-deterministic strings) outside `NODE_ENV=test`; see
[getIndicesBetween](./getIndicesBetween).

## Parameters

### below

[`IndexKey`](../type-aliases/IndexKey) \| `null` \| `undefined`

Lower bound, or `null`/`undefined` to append from the start.

### n

`number`

How many keys to mint. `0` returns an empty array.

## Returns

[`IndexKey`](../type-aliases/IndexKey)[]

`n` keys in ascending order, each greater than `below`.

## Throws

When `below` is a non-canonical order key.
