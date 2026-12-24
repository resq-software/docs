# Type Alias: XOR\<T, U\>

> **XOR**\<`T`, `U`\> = `T` \| `U` *extends* `object` ? [`Without`](./Without)\<`T`, `U`\> & `U` \| [`Without`](./Without)\<`U`, `T`\> & `T` : `T` \| `U`

Defined in: [packages/types/src/object.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L186)

Exclusive-or of two object types: a value matching `T` **or** `U` but never a
mix of both. Stronger than a plain union — it forbids the keys of the other
branch, so excess/mixed properties are a compile error. The two-type
counterpart of [RequireExactlyOne](./RequireExactlyOne).

## Type Parameters

### T

`T`

### U

`U`

## Example

```ts
type ById = { id: string };
type ByEmail = { email: string };
declare function lookup(q: XOR<ById, ByEmail>): void;
lookup({ id: "1" });                 // ✓
lookup({ email: "a@b.com" });        // ✓
lookup({ id: "1", email: "a@b.com" }); // ✗ — can't be both
```
