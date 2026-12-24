# Interface: MemoizeConfig\<T, D\>

Defined in: [memoize/memoize.types.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L95)

Configuration for the `@memoize` decorator and memoizeFn.

## Example

```ts
const config: MemoizeConfig<MyService, User> = {
  cache: new LRUCache<string, User>(100),
  keyResolver: (id) => `user-${id}`,
  expirationTimeMs: 300000, // Five minutes.
};
```

## Type Parameters

### T

`T`

The class type a `keyof T` key resolver resolves against.

### D

`D`

The return type of the decorated method.

## Properties

### cache?

> `optional` **cache?**: [`Cache`](./Cache)\<`D`\>

Defined in: [memoize/memoize.types.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L97)

Custom cache; when omitted, a fresh `Map` is used.

***

### expirationTimeMs?

> `optional` **expirationTimeMs?**: `number`

Defined in: [memoize/memoize.types.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L109)

Per-entry time-to-live in milliseconds, measured from insertion (not refreshed
on read). When omitted, entries never expire.

***

### keyResolver?

> `optional` **keyResolver?**: [`KeyResolver`](../type-aliases/KeyResolver) \| keyof `T`

Defined in: [memoize/memoize.types.ts:104](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize/memoize.types.ts#L104)

How cache keys are derived. A [KeyResolver](../type-aliases/KeyResolver) is called with the
arguments; a `keyof T` names an instance method resolved and bound to `this`
at call time. When omitted, the key is a type-aware `JSON.stringify` of the
arguments (`null`, `undefined`, `NaN`, `±Infinity` and bigints stay distinct).
