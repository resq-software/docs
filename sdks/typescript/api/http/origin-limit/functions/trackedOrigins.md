# Function: trackedOrigins()

> **trackedOrigins**(`limit`): `number`

Defined in: [packages/http/src/origin-limit.ts:195](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L195)

**`Internal`**

How many origins `limit` is tracking: those with a call holding or waiting
for a permit. An origin is forgotten once its last call leaves, so a limit
used with many origins does not grow without bound.

## Parameters

### limit

[`OriginLimit`](../type-aliases/OriginLimit)

## Returns

`number`
