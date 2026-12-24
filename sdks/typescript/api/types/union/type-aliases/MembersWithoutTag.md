# Type Alias: MembersWithoutTag\<U, K, T\>

> **MembersWithoutTag**\<`U`, `K`, `T`\> = `Exclude`\<`U`, `Record`\<`K`, `T`\>\>

Defined in: [packages/types/src/union.ts:343](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L343)

Every member of `U` whose `K` property is **not** `T` — the complement of
[MemberByTag](./MemberByTag).

**When to use**

Use to name "the rest of the union" after peeling one or more variants off:
the residual a partial dispatch hands downstream, the parameter of a helper
that must not receive the case you already handled, the return type of a
filter that drops one tag.

**Details**

One token — `Exclude` where [MemberByTag](./MemberByTag) is `Extract` — and it inherits
`Exclude`'s distribution over both operands. `T` may be a **union of tags**,
in which case every matching arm is peeled at once, so
`MembersWithoutTag<U, K, A | B>` is `MembersWithoutTag<MembersWithoutTag<U, K, A>, K, B>`.
Selecting a tag no member carries leaves `U` untouched, and selecting the
whole tag union collapses to `never` — the mirror image of
[MemberByTag](./MemberByTag)'s floor, and correct in both directions:
`MemberByTag<U, K, T> | MembersWithoutTag<U, K, T>` is always `U`.

Like every type here it is parameterized on the discriminant key rather than
hard-wired to `_tag`, because the discriminant this workspace actually uses is
`kind`.

**Example** (Naming the residual)

```ts doctest
import type { MembersWithoutTag } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number }
	| { kind: "rect"; w: number; h: number };

// Everything the `circle` arm did not handle.
type NotCircle = MembersWithoutTag<Shape, "kind", "circle">;

const rest: NotCircle[] = [
	{ kind: "square", side: 3 },
	{ kind: "rect", w: 2, h: 5 },
];

rest.map((member) => member.kind); // => ["square", "rect"]
```

**Example** (Handing the un-handled arms onward)

```ts doctest
import type { MembersWithoutTag } from "@resq-systems/types/union";

type Event =
	| { kind: "click"; x: number }
	| { kind: "key"; code: string }
	| { kind: "scroll"; dy: number };

const route = (event: Event): string => {
	if (event.kind === "click") {
		return `click:${event.x}`;
	}
	// The narrowing the compiler performed, given a name a signature can use.
	const remaining: MembersWithoutTag<Event, "kind", "click"> = event;
	return remaining.kind;
};

route({ kind: "scroll", dy: 9 }); // => "scroll"
```

## Type Parameters

### U

`U`

The discriminated union.

### K

`K` *extends* `PropertyKey`

The discriminant key.

### T

`T`

The tag value (or union of tag values) to remove.

## See

 - [MemberByTag](./MemberByTag)
 - [MemberByTagOr](./MemberByTagOr)
 - [matchTagPartial](../functions/matchTagPartial)

## Since

0.2.0
