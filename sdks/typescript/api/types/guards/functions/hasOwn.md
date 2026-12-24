# Function: hasOwn()

> **hasOwn**\<`P`\>(`obj`, `key`): `obj is Record<P, unknown>`

Defined in: [packages/types/src/guards.ts:1977](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1977)

Narrow an object to one known to carry `key` as its **own** property.

**When to use**

Use in new code wherever the legacy [hasOwnProperty](./hasOwnProperty) would have been
reached for — this one narrows, which is the entire difference.

**Details**

`Object.hasOwn` under the hood, which is prototype-pollution-safe (a global
`Object.prototype.isAdmin = true` does not make `hasOwn(user, "isAdmin")` true)
and immune to an object that shadows `hasOwnProperty`.

**Example** (Inherited does not count)

```ts doctest
import { hasOwn } from "@resq-systems/types/guards";

const config: object = { retries: 3 };

hasOwn(config, "retries") ? config.retries : 0; // => 3
hasOwn({}, "toString"); // => false
```

## Type Parameters

### P

`P` *extends* `PropertyKey`

The literal key type, preserved into the narrowed record.

## Parameters

### obj

`object`

The object to inspect.

### key

`P`

The key to look for.

## Returns

`obj is Record<P, unknown>`

`true` when `obj` owns `key` directly.

## See

 - [hasKey](./hasKey)
 - [hasOwnProperty](./hasOwnProperty)

## Since

0.2.0
