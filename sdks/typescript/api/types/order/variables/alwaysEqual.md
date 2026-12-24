# Variable: alwaysEqual

> `const` **alwaysEqual**: \<`A`\>() =&gt; [`Order`](../type-aliases/Order)\<`A`\>

Defined in: [packages/types/src/order.ts:397](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L397)

The order under which every value is equal to every other.

**When to use**

Use it as the identity element for [combine](./combine) folds and as the neutral
value for an optional configuration slot: `options.order ?? alwaysEqual()`.

**Details**

It is exactly what [combineAll](../functions/combineAll) returns for an empty collection, and
`combine(O, alwaysEqual())` is `O` for every `O`. Named to pair with
`predicate.alwaysTrue` / `predicate.alwaysFalse` rather than following
Effect's naming.

A function rather than a constant, unlike `alwaysTrue`: `Order` is
contravariant, so a single `Order<unknown>` would be assignable everywhere —
but the call form reads better beside the other order-producing constructors
and keeps the inference site explicit.

**Example** (The empty fold)

```ts doctest
import { alwaysEqual, combineAll } from "@resq-systems/types/order";

const nothing = alwaysEqual<string>();
nothing("a", "b"); // => 0

combineAll<string>([])("a", "b"); // => 0
```

## Type Parameters

### A

`A`

The type being ordered.

## Returns

[`Order`](../type-aliases/Order)\<`A`\>

An order that answers `0` for every pair.

## See

 - [combine](./combine)
 - [combineAll](../functions/combineAll)

## Since

0.2.0
