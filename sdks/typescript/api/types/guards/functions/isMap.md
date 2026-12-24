# Function: isMap()

> **isMap**(`value`): `value is Map<unknown, unknown>`

Defined in: [packages/types/src/guards.ts:1273](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1273)

Narrow `unknown` to `Map<unknown, unknown>`, across realms.

**When to use**

Use on any `Map` that may have crossed a boundary — a worker message, an
iframe, a `vm` context, `structuredClone` — where `instanceof Map` is `false`
for a perfectly good `Map`.

**Details**

Each realm has its own `Map` constructor, so `instanceof` is unreliable; the
species tag survives all of those. The `size` accessor probe then confirms the
object really owns the `[[MapData]]` internal slot, so a
`{ [Symbol.toStringTag]: "Map" }` decoy is rejected rather than handed to code
that will immediately call `.get`.

**Example** (Tag plus internal slot)

```ts doctest
import { isMap } from "@resq-systems/types/guards";

isMap(new Map([["a", 1]])); // => true
isMap({ [Symbol.toStringTag]: "Map" }); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Map<unknown, unknown>`

`true` when `value` is a genuine `Map` from any realm.

## See

 - [isSet](./isSet)
 - [isInstanceOf](./isInstanceOf)

## Since

0.2.0
