# Variable: optionalOf

> `const` **optionalOf**: \<`B`\>(`guard`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<`B` \| `undefined`\>

Defined in: [packages/types/src/predicate.ts:2052](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L2052)

Widen a guard to also accept `undefined`.

**When to use**

Use it as the building block for optional fields inside [structOf](./structOf), so
nobody has to hand-write `anyOf(isUndefined, guard)` at every call site.

**Details**

Accepts `undefined` and nothing else beyond what the inner guard accepts — in
particular `null` is still rejected. See [nullishOf](./nullishOf) when both belong.

**Example** (An optional numeric field)

```ts doctest
import { optionalOf } from "@resq-systems/types/predicate";
import { isNumber } from "@resq-systems/types/guards";

const isMaybePort = optionalOf(isNumber);

isMaybePort(undefined); // => true
isMaybePort(null); // => false
```

## Type Parameters

### B

`B`

What the inner guard proves.

## Parameters

### guard

[`TypeGuard`](../type-aliases/TypeGuard)\<`B`\>

The guard for the present case.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<`B` \| `undefined`\>

A guard proving `B | undefined`.

## See

 - [nullableOf](./nullableOf)
 - [nullishOf](./nullishOf)

## Since

0.2.0
