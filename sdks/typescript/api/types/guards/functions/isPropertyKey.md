# Function: isPropertyKey()

> **isPropertyKey**(`value`): `value is PropertyKey`

Defined in: [packages/types/src/guards.ts:551](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L551)

Narrow `unknown` to `string | number | symbol` — anything usable as an object
key.

**When to use**

Use as the precondition for indexing with a value you did not author: a key
read from config, a discriminant name off the wire, a dynamic lookup.

**Details**

The runtime companion to `union.ts#hasTag`. Note that property *access* coerces
numbers to strings, so `obj[1]` and `obj["1"]` hit the same slot; this guard
reports what the value is, not what it will become.

**Example** (From an unknown key to a safe read)

```ts doctest
import { hasKey, isPropertyKey } from "@resq-systems/types/guards";

const payload: unknown = { id: "abc" };
const key: unknown = "id";
const found = isPropertyKey(key) && hasKey(payload, key) ? payload[key] : undefined;

found; // => "abc"
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is PropertyKey`

`true` when `value` is a string, number, or symbol.

## See

 - [hasKey](./hasKey)
 - [isKeyOf](./isKeyOf)

## Since

0.2.0
