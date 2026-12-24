# Function: byTag()

> **byTag**\<`K`\>(`key`): \<`T`\>(`tag`) =&gt; \<`U`\>(`value`) =&gt; `value is MemberByTagOr<U, K, T>`

Defined in: [packages/types/src/union.ts:870](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L870)

Bind the discriminant key once per union, then mint guards cheaply.

**When to use**

Use in a module that works with a single union and would otherwise repeat its
discriminant key on every line. For a one-off guard, [isTaggedWith](./isTaggedWith) is
one call instead of two.

**Details**

The same machinery as [isTaggedWith](./isTaggedWith), split one stage earlier. Each
minted guard narrows to [MemberByTagOr](../type-aliases/MemberByTagOr), so the member's payload survives
into a `filter` result exactly as it does for the two-argument form.

**Example** (One key, many variant guards)

```ts doctest
import { byTag } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number }
	| { kind: "rect"; w: number; h: number };

const shapes: Shape[] = [
	{ kind: "circle", radius: 2 },
	{ kind: "rect", w: 4, h: 5 },
];

const byKind = byTag("kind");
const isRect = byKind("rect");

const areas = shapes.filter(isRect).map((r) => r.w * r.h); // r is the rect member
areas; // => [20]
```

## Type Parameters

### K

`K` *extends* `PropertyKey`

The discriminant key.

## Parameters

### key

`K`

The discriminant property to bind.

## Returns

A factory taking a tag value and returning a guard.

\<`T`\>(`tag`) =&gt; \<`U`\>(`value`) =&gt; `value is MemberByTagOr<U, K, T>`

## See

 - [isTaggedWith](./isTaggedWith)
 - [isTagged](./isTagged)

## Since

0.2.0
