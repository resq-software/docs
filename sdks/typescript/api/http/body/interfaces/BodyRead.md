# Interface: BodyRead

Defined in: packages/http/src/body.ts:74

A body read within its limit.

## Properties

### bytes

> `readonly` **bytes**: `Uint8Array`

Defined in: packages/http/src/body.ts:76

The whole body, or its first `maxBytes` bytes when truncated.

***

### truncated

> `readonly` **truncated**: `boolean`

Defined in: packages/http/src/body.ts:78

Whether the body went on past the bytes kept (`truncate` only).
