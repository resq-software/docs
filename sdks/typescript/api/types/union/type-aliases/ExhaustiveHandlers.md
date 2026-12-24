# Type Alias: ExhaustiveHandlers\<U, K, R\>

> **ExhaustiveHandlers**\<`U`, `K`, `R`\> = `{ [T in TagValueOf<U, K> & PropertyKey]: (member: MemberByTag<U, K, T>) => R }`

Defined in: [packages/types/src/union.ts:391](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L391)

A handler record covering every tag of `U`, where each arm receives its own
**already-narrowed** member.

**When to use**

Use to type a hand-rolled dispatch table you build once and apply many times,
or to constrain a caller-supplied arm set. [matchTag](../functions/matchTag) applies this
constraint for you at the call site.

**Details**

Omitting an arm is a compile error, which is the whole point: no `default`
branch means no place for a newly-added union member to quietly fall through.
The key set is [TagValueOf](./TagValueOf) and each arm's parameter is
[MemberByTag](./MemberByTag), so the payload is available without a second narrowing
step.

**Example** (A table that cannot silently lose a variant)

```ts doctest
import type { ExhaustiveHandlers } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number }
	| { kind: "rect"; w: number; h: number };

// ✗ compile error if any arm is dropped.
const handlers: ExhaustiveHandlers<Shape, "kind", number> = {
	circle: (c) => c.radius, // c is narrowed, not Shape
	square: (q) => q.side,
	rect: (r) => r.w * r.h,
};

handlers.rect({ kind: "rect", w: 4, h: 5 }); // => 20
```

## Type Parameters

### U

`U`

The discriminated union.

### K

`K` *extends* `PropertyKey`

The discriminant key.

### R

`R`

The common return type of every arm.

## See

 - [PartialHandlers](./PartialHandlers)
 - [matchTag](../functions/matchTag)

## Since

0.2.0
