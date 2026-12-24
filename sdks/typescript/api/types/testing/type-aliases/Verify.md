# Type Alias: Verify\<T, U\>

> **Verify**\<`T`, `U`\> = `U`

Defined in: [packages/types/src/testing.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/testing.ts#L75)

Assert that `U` is assignable to `T` (a one-way subtype/constraint check) and
pass `U` through. Unlike [Equal](./Equal), which demands exact identity, this
only checks assignability — use it to lock "X still satisfies contract Y":

## Type Parameters

### T

`T`

### U

`U` *extends* `T`

## Example

```ts
type _ok = Verify<{ id: string }, { id: string; extra: number }>; // ✓
type _no = Verify<{ id: string }, { id: number }>;                 // ✗ compile error
```
