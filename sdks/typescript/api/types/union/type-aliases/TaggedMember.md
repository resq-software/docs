# Type Alias: TaggedMember\<U, T\>

> **TaggedMember**\<`U`, `T`\> = \[`U`\] *extends* \[`Record`\<`"_tag"`, `PropertyKey`\>\] ? [`MemberByTagOr`](./MemberByTagOr)\<`U`, `"_tag"`, `T`\> : `object`

Defined in: [packages/types/src/union.ts:648](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L648)

What [isTagged](../functions/isTagged) proves about a value of type `U`.

**When to use**

Use to name the result of a `_tag` narrowing — in a signature that forwards a
guard's proof, or in a type-level test. Direct callers rarely need it;
[TaggedGuard](./TaggedGuard) applies it for them.

**Details**

Two cases, chosen by whether the input already advertises a `_tag`. When it
does, this selects the matching **member, payload included**. When it does not
— `unknown` at a boundary — there is nothing to select from, so the proof is the
bare `{ readonly _tag: T }` shape, which is exactly what the runtime check
establishes.

That first case is not a nicety. `Array.prototype.filter`'s narrowing overload
requires the proven type to be a **subtype of the element type**, and
`{ readonly _tag: "TimeoutError" }` is not a subtype of a `TimeoutError` member
that also carries `ms`. TypeScript reports nothing — it silently falls back to
the non-narrowing overload and hands back the un-narrowed array. Since every
real `Data.TaggedError` carries a payload, that is every real call site.

The outer test is wrapped in a tuple (`[U] extends [...]`) so it does **not**
distribute: `Extract` has to see the whole union at once, or each member would
be tested against the tag in isolation and the non-matching ones would come
back as `HttpError & Record<"_tag", "TimeoutError">` instead of dropping out.

**Example** (Member with payload, versus the bare shape from `unknown`)

```ts doctest
import type { TaggedMember } from "@resq-systems/types/union";

type TimeoutError = { readonly _tag: "TimeoutError"; readonly ms: number };
type ParseError = { readonly _tag: "ParseError"; readonly at: number };
type AppError = TimeoutError | ParseError;

// The input advertises `_tag`, so this is the whole member — `ms` included.
const member: TaggedMember<AppError, "TimeoutError"> = { _tag: "TimeoutError", ms: 30 };

// The input is `unknown`, so the honest proof is just the tag slot.
const shape: TaggedMember<unknown, "TimeoutError"> = { _tag: "TimeoutError" };

[member.ms, shape._tag]; // => [30, "TimeoutError"]
```

## Type Parameters

### U

`U`

The input type being narrowed.

### T

`T` *extends* `PropertyKey`

The literal `_tag` value being matched.

## See

 - [TaggedGuard](./TaggedGuard)
 - [isTagged](../functions/isTagged)
 - [MemberByTagOr](./MemberByTagOr)

## Since

0.2.0
