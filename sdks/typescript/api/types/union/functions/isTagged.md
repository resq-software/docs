# Function: isTagged()

> **isTagged**\<`T`\>(`tag`): [`TaggedGuard`](../type-aliases/TaggedGuard)\<`T`\>

Defined in: [packages/types/src/union.ts:756](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L756)

Build a guard for the Effect-ecosystem `_tag` convention.

**When to use**

Use whenever you are discriminating a `Data.TaggedClass`, `Data.TaggedError`,
or `Schema.TaggedStruct`. Reach for [isTaggedWith](./isTaggedWith) instead when the
discriminant is anything other than `_tag`.

**Details**

`Data.TaggedClass`, `Data.TaggedError`, and `Schema.TaggedStruct` all
discriminate on `_tag`, and both `@resq-systems/http` and
`@resq-systems/rate-limiting` sit on Effect — so this one special case earns
its own export rather than making every call site spell out
`isTaggedWith("_tag", …)`.

Curried, so the result is a reusable value that drops straight into
`Array.prototype.filter` or a predicate combinator. The proof is the union
**member**, payload included (see [TaggedMember](../type-aliases/TaggedMember)), which is what makes it
narrow correctly through `filter` rather than silently falling back to the
non-narrowing overload.

**Example** (Filtering one error variant out of a union)

```ts doctest
import { isTagged } from "@resq-systems/types/union";

type TimeoutError = { readonly _tag: "TimeoutError"; readonly ms: number };
type ParseError = { readonly _tag: "ParseError"; readonly at: number };

const failures: ReadonlyArray<TimeoutError | ParseError> = [
	{ _tag: "TimeoutError", ms: 30 },
	{ _tag: "ParseError", at: 7 },
];

const isTimeout = isTagged("TimeoutError");

const waits = failures.filter(isTimeout).map((failure) => failure.ms);
waits; // => [30]
```

## Type Parameters

### T

`T` *extends* `string`

The literal tag, preserved by the `const` modifier.

## Parameters

### tag

`T`

The `_tag` value to match.

## Returns

[`TaggedGuard`](../type-aliases/TaggedGuard)\<`T`\>

A [TaggedGuard](../type-aliases/TaggedGuard) — narrows a `_tag`-carrying union to the matching
  member, and narrows `unknown` to `{ readonly _tag: T }`.

## See

 - [isTaggedWith](./isTaggedWith)
 - [TaggedGuard](../type-aliases/TaggedGuard)
 - [TaggedMember](../type-aliases/TaggedMember)

## Since

0.2.0
