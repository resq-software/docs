# Type Alias: TagValueOf\<U, K\>

> **TagValueOf**\<`U`, `K`\> = `U` *extends* `Record`\<`K`, infer T\> ? `T` : `never`

Defined in: [packages/types/src/union.ts:165](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L165)

The union of tag values carried at key `K`.

**When to use**

Use when you need the set of tags a union can carry — the set you must cover to
be exhaustive, and the key set of both [ExhaustiveHandlers](./ExhaustiveHandlers) and
[TagMapOf](./TagMapOf).

**Details**

Named `TagValueOf` rather than the obvious `TagsOf` because
`@resq-systems/types/brand` already exports a `Tag` interface through the same
barrel; the two concepts are unrelated and must not read as siblings.

**Example** (Listing every tag a union can carry)

```ts doctest
import type { TagValueOf } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number }
	| { kind: "rect"; w: number; h: number };

// "circle" | "square" | "rect"
const witness: TagValueOf<Shape, "kind"> = "circle";

witness; // => "circle"
```

## Type Parameters

### U

`U`

The discriminated union.

### K

`K` *extends* `PropertyKey`

The discriminant key.

## See

 - [DiscriminantKeys](./DiscriminantKeys)
 - [ExhaustiveHandlers](./ExhaustiveHandlers)
 - [TagMapOf](./TagMapOf)

## Since

0.2.0
