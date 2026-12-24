# Type Alias: RequireAtLeastOne\<T, K\>

> **RequireAtLeastOne**\<`T`, `K`\> = `Omit`\<`T`, `K`\> & `{ [P in K]-?: Required<Pick<T, P>> & Partial<Pick<T, Exclude<K, P>>> }`\[`K`\]

Defined in: [packages/types/src/object.ts:114](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L114)

Require **at least one** of the keys `K` of `T` (the rest stay optional).
Models "you must supply one of `apiKey` or `token`, and may supply both".

## Type Parameters

### T

`T`

### K

`K` *extends* keyof `T` = keyof `T`
