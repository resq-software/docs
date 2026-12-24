# Interface: BodyRead

Defined in: [packages/http/src/body.ts:74](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L74)

A body read within its limit.

## Properties

### bytes

> `readonly` **bytes**: `Uint8Array`

Defined in: [packages/http/src/body.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L76)

The whole body, or its first `maxBytes` bytes when truncated.

***

### truncated

> `readonly` **truncated**: `boolean`

Defined in: [packages/http/src/body.ts:78](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L78)

Whether the body went on past the bytes kept (`truncate` only).
