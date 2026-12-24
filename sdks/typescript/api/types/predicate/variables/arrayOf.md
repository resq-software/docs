# Variable: arrayOf

> `const` **arrayOf**: \<`B`\>(`guard`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<readonly `B`[]\>

Defined in: [packages/types/src/predicate.ts:1804](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1804)

Lift a guard over elements into a guard over arrays of them.

**When to use**

Use it for the most common composite by a wide margin: a list whose elements all
have to satisfy the same check.

**Details**

The result is `readonly B[]` on purpose: an `unknown` that turned out to be an
array was never yours to mutate, and a readonly result sidesteps the
long-standing `Array.isArray` trap where narrowing a `readonly T[]` destroys its
readonly-ness. An empty array passes — vacuous truth.

**Gotchas**

Every index is read explicitly rather than through `Array.prototype.every`, which
**skips holes**: `every` lets `new Array(2)` and `["a", , "c"]` satisfy any
element guard at all, and a `for…of` over the "proven" result then hands the
caller `undefined` typed as `B`. [tupleOf](./tupleOf) already read positionally; this
brings the two into line.

**Example** (An array of strings, and a sparse array that must not pass)

```ts doctest
import { arrayOf } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const isStrings = arrayOf(isString);

isStrings(["a", "b"]); // => true
isStrings(["a", 1]); // => false
isStrings(new Array(2)); // => false
```

## Type Parameters

### B

`B`

The element type.

## Parameters

### guard

[`TypeGuard`](../type-aliases/TypeGuard)\<`B`\>

The per-element guard.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<readonly `B`[]\>

A guard proving `readonly B[]`.

## See

 - [tupleOf](./tupleOf)
 - [recordOf](./recordOf)

## Since

0.2.0
