# Type Alias: Awaitable\<T\>

> **Awaitable**\<`T`\> = `T` \| `PromiseLike`\<`T`\>

Defined in: [packages/types/src/compat.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/compat.ts#L57)

A value that may be delivered synchronously or asynchronously: `T` itself, or
anything `await`-able that resolves to `T`. Use it to type a parameter or
return that a caller is free to make either sync or `async` — `await`-ing an
`Awaitable<T>` always yields `T`.

## Type Parameters

### T

`T`

The resolved value type.
