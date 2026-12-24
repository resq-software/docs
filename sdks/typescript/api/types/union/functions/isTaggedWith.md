# Function: isTaggedWith()

> **isTaggedWith**\<`K`, `T`\>(`key`, `tag`): \<`U`\>(`value`) =&gt; `value is MemberByTagOr<U, K, T>`

Defined in: [packages/types/src/union.ts:814](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L814)

Bind a discriminant key **and** a tag value, and get back a reusable guard.

**When to use**

Use for any union that does not discriminate on `_tag` — the general form of
[isTagged](./isTagged). When a whole module works with one union, [byTag](./byTag) binds
the key a stage earlier so it is not repeated on every line.

**Details**

Curried on purpose. A guard that is a *value* can be named once and reused
everywhere — including as the callback to `filter`, where the narrowed element
type flows into the resulting array type. The proof is [MemberByTagOr](../type-aliases/MemberByTagOr),
so it lands on the union **member** with its payload, and does not bottom out
at `never` when the input is an open record.

**Example** (Minting a variant guard for an arbitrary discriminant)

```ts doctest
import { isTaggedWith } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

const shapes: Shape[] = [
	{ kind: "circle", radius: 2 },
	{ kind: "square", side: 3 },
];

const isCircle = isTaggedWith("kind", "circle");

// Narrowed inside a block, and through `filter` into the array's element type.
const radii = shapes.filter(isCircle).map((circle) => circle.radius);
radii; // => [2]
```

## Type Parameters

### K

`K` *extends* `PropertyKey`

The discriminant key.

### T

`T` *extends* `PropertyKey`

The literal tag, preserved by the `const` modifier.

## Parameters

### key

`K`

The discriminant property.

### tag

`T`

The tag value to match.

## Returns

A guard narrowing its argument to [MemberByTagOr](../type-aliases/MemberByTagOr).

\<`U`\>(`value`) =&gt; `value is MemberByTagOr<U, K, T>`

## See

 - [byTag](./byTag)
 - [isTagged](./isTagged)
 - [MemberByTagOr](../type-aliases/MemberByTagOr)

## Since

0.2.0
