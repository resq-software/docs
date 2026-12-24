# Type Alias: RequireExactlyOne\<T, K\>

> **RequireExactlyOne**\<`T`, `K`\> = `Omit`\<`T`, `K`\> & `{ [P in K]-?: Required<Pick<T, P>> & { [Q in Exclude<K, P>]?: never } }`\[`K`\]

Defined in: [packages/types/src/object.ts:122](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L122)

Require **exactly one** of the keys `K` of `T` (the others become forbidden).
Models mutually-exclusive discriminated config, e.g. a rate limiter that
takes either a sync counter or an async counter but never both.

## Type Parameters

### T

`T`

### K

`K` *extends* keyof `T` = keyof `T`
