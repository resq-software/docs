# Type Alias: TagMapOf\<U, K\>

> **TagMapOf**\<`U`, `K`\> = `{ [T in TagValueOf<U, K> & PropertyKey]: MemberByTag<U, K, T> }`

Defined in: [packages/types/src/union.ts:479](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L479)

A tag-to-member lookup table.

**When to use**

Use to type registries, per-variant configuration, and reducer maps whose value
type must track the variant its key selects.

**Details**

The inverse direction of [ExhaustiveHandlers](./ExhaustiveHandlers): same key set, but the
values are the members themselves rather than functions over them.

Named `TagMapOf` and not `…Entries` so it does not read as a variant of
`Entries` from `@resq-systems/types/object`, which is a different shape.

**Example** (Indexing variants by tag)

```ts doctest
import type { TagMapOf } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

type ByKind = TagMapOf<Shape, "kind">;

const circle: ByKind["circle"] = { kind: "circle", radius: 2 };

circle.radius; // => 2
```

## Type Parameters

### U

`U`

The discriminated union.

### K

`K` *extends* `PropertyKey`

The discriminant key.

## See

 - [TaggedUnionOf](./TaggedUnionOf)
 - [MemberByTag](./MemberByTag)

## Since

0.2.0
