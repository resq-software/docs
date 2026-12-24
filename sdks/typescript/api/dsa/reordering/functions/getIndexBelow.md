# Function: getIndexBelow()

> **getIndexBelow**(`above?`): [`IndexKey`](../type-aliases/IndexKey)

Defined in: [reordering.ts:172](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/reordering.ts#L172)

Mint a single key that sorts before `above` (i.e. a new first item).

Jittered (non-deterministic string) outside `NODE_ENV=test`; see
[getIndicesBetween](./getIndicesBetween).

## Parameters

### above?

[`IndexKey`](../type-aliases/IndexKey) \| `null` \| `undefined` = `null`

The current first key, or `null` for an empty list.

## Returns

[`IndexKey`](../type-aliases/IndexKey)

A key less than `above`.

## Throws

When `above` is a non-canonical order key.
