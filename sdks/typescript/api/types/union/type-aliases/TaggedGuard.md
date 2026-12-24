# Type Alias: TaggedGuard\<T\>

> **TaggedGuard**\<`T`\> = \<`U`\>(`value`) =&gt; `value is U & TaggedMember<U, T>`

Defined in: [packages/types/src/union.ts:702](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L702)

The guard [isTagged](../functions/isTagged) returns.

**When to use**

Use to annotate a stored or passed-around `_tag` guard — a module-level
constant, a record of guards, a parameter that accepts one — so the narrowing
survives the annotation instead of collapsing to `(value: unknown) => boolean`.

**Details**

Deliberately **one** generic call signature rather than two overloads. When a
callback with multiple call signatures is passed to a generic function,
TypeScript infers from the *last* one only — so an overload pair would fix
direct calls and leave `filter`, the case this exists for, still broken. A
single signature whose result is computed by [TaggedMember](./TaggedMember) covers both,
which is what makes the proof land on the union **member** (payload included)
rather than on the bare tag shape.

The `U &` is what makes the predicate provably assignable to the parameter
while `U` is still generic; TypeScript reduces it away at every instantiation
(`Err & TimeoutError` is `TimeoutError`, `unknown & { _tag: T }` is
`{ _tag: T }`), so it never shows up in hover output.

**Example** (Naming a stored guard without losing the narrowing)

```ts doctest
import { isTagged, type TaggedGuard } from "@resq-systems/types/union";

type TimeoutError = { readonly _tag: "TimeoutError"; readonly ms: number };
type ParseError = { readonly _tag: "ParseError"; readonly at: number };

const failures: ReadonlyArray<TimeoutError | ParseError> = [
	{ _tag: "TimeoutError", ms: 30 },
	{ _tag: "ParseError", at: 7 },
];

const isTimeout: TaggedGuard<"TimeoutError"> = isTagged("TimeoutError");

// The annotation keeps `filter` narrowing to the member, so `.ms` is reachable.
const waits = failures.filter(isTimeout).map((failure) => failure.ms);
waits; // => [30]
```

## Type Parameters

### T

`T` *extends* `PropertyKey`

The literal `_tag` value being matched.

## Type Parameters

### U

`U`

## Parameters

### value

`U`

## Returns

`value is U & TaggedMember<U, T>`

## See

 - [isTagged](../functions/isTagged)
 - [TaggedMember](./TaggedMember)

## Since

0.2.0
