# Function: getIndexAbove()

> **getIndexAbove**(`below?`): [`IndexKey`](../type-aliases/IndexKey)

Defined in: [reordering.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/reordering.ts#L158)

Mint a single key that sorts after `below` (i.e. a new last item).

Jittered (non-deterministic string) outside `NODE_ENV=test`; see
[getIndicesBetween](./getIndicesBetween).

## Parameters

### below?

[`IndexKey`](../type-aliases/IndexKey) \| `null` \| `undefined` = `null`

The current last key, or `null` for an empty list.

## Returns

[`IndexKey`](../type-aliases/IndexKey)

A key greater than `below`.

## Throws

When `below` is a non-canonical order key.
