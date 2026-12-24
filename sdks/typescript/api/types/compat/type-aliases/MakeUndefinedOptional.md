# Type Alias: MakeUndefinedOptional\<T\>

> **MakeUndefinedOptional**\<`T`\> = [`Simplify`](../../object/type-aliases/Simplify)\<`{ [K in keyof T as undefined extends T[K] ? never : K]: T[K] }` & `{ [K in keyof T as undefined extends T[K] ? K : never]?: T[K] }`\>

Defined in: [packages/types/src/compat.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/compat.ts#L98)

Rewrite `T` so that any property whose type includes `undefined` becomes
genuinely **optional** (`?`), while properties that cannot be `undefined` stay
required. Bridges the gap between "value may be `undefined`" and "key may be
omitted", which TypeScript otherwise treats as distinct.

The `extends object` bound is required because the mapping keys over `T`; pass
an object shape, not a primitive or union.

## Type Parameters

### T

`T` *extends* `object`

The object type to relax; must be an object shape.

## Example

```ts
type Raw = { id: string; note: string | undefined };
type Relaxed = MakeUndefinedOptional<Raw>;
//   ^? { id: string; note?: string | undefined }
```
