# Variable: nullishOf

> `const` **nullishOf**: \<`B`\>(`guard`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<`B` \| `null` \| `undefined`\>

Defined in: [packages/types/src/predicate.ts:2130](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L2130)

Widen a guard to accept both `null` and `undefined`.

**When to use**

Use it for mixed-nullability payloads, where a field may be absent *or* explicitly
null and the caller treats the two the same.

**Details**

The third variant earns its slot: mixed-nullability payloads are common enough
that forcing `anyOf(isNullish, guard)` at every site is worse than one more
four-line export. Named `nullishOf` rather than `nullishOr` to stay in the `*Of`
family.

**Example** (Accepting both absent and null)

```ts doctest
import { nullishOf } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const isMaybeName = nullishOf(isString);

isMaybeName(null); // => true
isMaybeName(undefined); // => true
isMaybeName(0); // => false
```

## Type Parameters

### B

`B`

What the inner guard proves.

## Parameters

### guard

[`TypeGuard`](../type-aliases/TypeGuard)\<`B`\>

The guard for the present, non-null case.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<`B` \| `null` \| `undefined`\>

A guard proving `B | null | undefined`.

## See

 - [optionalOf](./optionalOf)
 - [nullableOf](./nullableOf)

## Since

0.2.0
