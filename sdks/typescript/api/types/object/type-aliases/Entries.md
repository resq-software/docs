# Type Alias: Entries\<T\>

> **Entries**\<`T`\> = `{ [K in keyof T]: [K, T[K]] }`\[keyof `T`\]

Defined in: [packages/types/src/object.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L52)

Strongly-typed `Object.entries` shape: the tuple union `[K, T[K]]` for each
own key, rather than `[string, unknown]`.

## Type Parameters

### T

`T`
