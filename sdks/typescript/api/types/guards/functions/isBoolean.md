# Function: isBoolean()

> **isBoolean**(`value`): `value is boolean`

Defined in: [packages/types/src/guards.ts:394](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L394)

Narrow `unknown` to `boolean`.

**When to use**

Use as a field guard inside `predicate.ts#structOf`, as a JSON leaf check, and
anywhere a flag arrives from outside the type system.

**Details**

Strictly the `typeof` answer: falsy is not boolean, and neither is `"true"`.

**Example** (Falsy is not boolean)

```ts doctest
import { isBoolean } from "@resq-systems/types/guards";

isBoolean(false); // => true
isBoolean(0); // => false
isBoolean("true"); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is boolean`

`true` when `value` is `true` or `false`.

## See

[isPrimitive](./isPrimitive)

## Since

0.2.0
