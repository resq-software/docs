# Function: originLimit()

> **originLimit**(`options`): [`OriginLimit`](../type-aliases/OriginLimit)

Defined in: [packages/http/src/origin-limit.ts:133](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L133)

Makes a per-origin limit that calls share to cap how many attempts they have
in flight to each origin. See [OriginLimit](../type-aliases/OriginLimit) for what a permit covers.

```ts
const limit = originLimit({ concurrency: 8 });
const api = makeFetcher({ originLimit: limit });
```

## Parameters

### options

[`OriginLimitOptions`](../interfaces/OriginLimitOptions)

The limit's `concurrency` and `maxQueue` (see
  [OriginLimitOptions](../interfaces/OriginLimitOptions)).

## Returns

[`OriginLimit`](../type-aliases/OriginLimit)

## Throws

A `TypeError` naming the field when `options` is not an object (or
  one that cannot be read), names a field it does not know, or holds one that
  cannot be read, a `concurrency` that is not a positive integer, or a
  `maxQueue` that is neither a non-negative integer nor `Infinity`. A field
  that could not be read is kept as the `cause`.
