# Variable: nullableOf

> `const` **nullableOf**: \<`B`\>(`guard`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<`B` \| `null`\>

Defined in: [packages/types/src/predicate.ts:2090](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L2090)

Widen a guard to also accept `null`.

**When to use**

Use it wherever the wire format says "explicitly null" rather than "absent".

**Details**

Distinct from [optionalOf](./optionalOf) because the wire formats that matter — JSON, SQL
result sets, protobuf, REST — separate "absent" from "explicitly null", and
collapsing them at the guard layer throws that distinction away before the caller
can act on it.

**Example** (A nullable name field)

```ts doctest
import { nullableOf } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const isNullableName = nullableOf(isString);

isNullableName(null); // => true
isNullableName(undefined); // => false
```

## Type Parameters

### B

`B`

What the inner guard proves.

## Parameters

### guard

[`TypeGuard`](../type-aliases/TypeGuard)\<`B`\>

The guard for the non-null case.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<`B` \| `null`\>

A guard proving `B | null`.

## See

 - [optionalOf](./optionalOf)
 - [nullishOf](./nullishOf)

## Since

0.2.0
