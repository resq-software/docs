# Function: isKeyOf()

> **isKeyOf**\<`T`\>(`obj`, `key`): `key is keyof T`

Defined in: [packages/types/src/guards.ts:2083](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2083)

Narrow an arbitrary PropertyKey to `keyof T`.

**When to use**

Use to turn a string you did not author — a config value, a route segment, a
column name — into a safe index into a closed record, without the cast that
goes wrong when the record's shape changes.

**Details**

Implemented with `Object.hasOwn` rather than `in`, because `in` would happily
report `"toString"` as a key of `{ a: 1 }` and hand you a function where the
type promised `1`. The trade-off: a class method living on the prototype is
`keyof T` but is **not** accepted here.

*Soundness caveat, inherent to structural typing and unfixable at runtime.* A
value of type `T` may legally carry own properties `T` does not declare, and
this guard proves `keyof T` from the *runtime* keys. So the narrowing is only
sound when `T` enumerates everything `obj` actually owns — an object literal, an
`as const` map, a sealed record. Reached through a wider interface it is not:
`interface Config { retries: number }` bound to `{ retries: 3, name: "x" }`
narrows `"name"` to `"retries"`, and `config[key]` is then typed `number` while
holding a string. For open objects, prefer an explicit allow-list —
`isOneOf(...Object.keys(palette))`.

**Gotchas**

The type predicate is on the **second** parameter (`key is keyof T`), unlike
every other export in this module, where the first parameter is the value under
test. `isKeyOf(palette, name)` narrows `name`, not `palette`.

**Example** (A config string becomes a safe index)

```ts doctest
import { isKeyOf } from "@resq-systems/types/guards";

const palette = { primary: 1, accent: 2 } as const;
const name: string = "accent";
const chosen = isKeyOf(palette, name) ? palette[name] : 0;

chosen; // => 2
isKeyOf(palette, "toString"); // => false
```

## Type Parameters

### T

`T` *extends* `object`

The object whose keys are being tested.

## Parameters

### obj

`T`

The object to inspect.

### key

`PropertyKey`

The candidate key.

## Returns

`key is keyof T`

`true` when `key` is an own key of `obj`.

## See

 - [hasOwn](./hasOwn)
 - [isOneOf](./isOneOf)

## Since

0.2.0
