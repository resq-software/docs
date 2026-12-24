# Type Alias: MemberByTagOr\<U, K, T\>

> **MemberByTagOr**\<`U`, `K`, `T`\> = \[`Extract`\<`U`, `Record`\<`K`, `T`\>\>\] *extends* \[`never`\] ? `U` & `Record`\<`K`, `T`\> : `Extract`\<`U`, `Record`\<`K`, `T`\>\>

Defined in: [packages/types/src/union.ts:261](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L261)

[MemberByTag](./MemberByTag) with the `never` floor removed — the type the **runtime tag
guards** narrow to.

**When to use**

Use wherever the thing being narrowed might be an *open* record rather than a
union you enumerated: the result of [hasTag](../functions/hasTag), a parsed wire payload, a
plugin registry. For a closed union you own, [MemberByTag](./MemberByTag) says the same
thing more directly.

**Details**

`Extract` is the right answer for a closed union you named yourself, and
[MemberByTag](./MemberByTag) keeps that behavior: asking for a tag no member carries
should collapse to `never`. But a *guard* must never prove `never` for a check
that can succeed at runtime, and `never` is assignable to everything, so a
bottomed-out proof silently disables every downstream check. That is exactly
what happens to the shape [hasTag](../functions/hasTag) produces: `Record<K, PropertyKey>` has
no literal members to extract, so `Extract` finds nothing.

When the extraction is empty this falls back to `U & Record<K, T>` — the honest
statement that the value is still whatever it was, and its tag slot now holds
`T`.

**Example** (Keeping a guard's proof off the `never` floor)

```ts doctest
import type { MemberByTagOr } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

// A closed union behaves exactly like `MemberByTag`.
const closed: MemberByTagOr<Shape, "kind", "circle"> = { kind: "circle", radius: 2 };

// An open record stays inhabitable — plain `Extract` would bottom out at `never`.
const open: MemberByTagOr<Record<"kind", PropertyKey>, "kind", "circle"> = { kind: "circle" };

[closed.kind, open.kind]; // => ["circle", "circle"]
```

## Type Parameters

### U

`U`

The union (or open record) being narrowed.

### K

`K` *extends* `PropertyKey`

The discriminant key.

### T

`T`

The tag value to select.

## See

 - [MemberByTag](./MemberByTag)
 - [isTaggedWith](../functions/isTaggedWith)
 - [hasTag](../functions/hasTag)

## Since

0.2.0
