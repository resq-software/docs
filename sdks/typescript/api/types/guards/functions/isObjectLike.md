# Function: isObjectLike()

> **isObjectLike**(`value`): `value is object`

Defined in: [packages/types/src/guards.ts:967](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L967)

Narrow `unknown` to the `object` keyword — anything that is not a primitive.

**When to use**

Use for the handful of APIs whose parameter really is typed `object`:
[hasOwn](./hasOwn), [hasOwnProperty](./hasOwnProperty), `Object.hasOwn`, `Reflect.ownKeys`,
`WeakMap` keys.

**Details**

Unlike [isObject](./isObject) this **includes functions**, because a function is an
object in both JavaScript and TypeScript. Exactly the complement of
[isPrimitive](./isPrimitive).

**Example** (Reaching an own-property check)

```ts doctest
import { hasOwn, isObjectLike } from "@resq-systems/types/guards";

const target: unknown = { id: 7 };
const id = isObjectLike(target) && hasOwn(target, "id") ? target.id : undefined;

id; // => 7
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is object`

`true` when `value` is a non-null object or a function.

## See

 - [isObject](./isObject)
 - [isPrimitive](./isPrimitive)

## Since

0.2.0
