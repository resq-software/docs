# Type Alias: NonEmptyString

> **NonEmptyString** = [`Brand`](../../brand/type-aliases/Brand)\<`string`, `"NonEmptyString"`\>

Defined in: [packages/types/src/guards.ts:781](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L781)

A `string` that has been proven non-empty.

**When to use**

Use as a parameter type when a function genuinely cannot do its job with `""` —
a display name, a cache key, a log channel — so the call site is forced to
produce the proof rather than promise it.

**Details**

Without the brand, [isNonEmptyString](../functions/isNonEmptyString) would have the predicate
`value is string` — proving nothing, narrowing nothing, a lie by omission. The
brand makes "this string was checked" into a type a function can *require*,
exactly as `./numeric.js` does for `PositiveInt`. Branded strings stay
assignable to `string`, so no existing call site is inconvenienced.

**Example** (A bare string is not proof)

```ts doctest
import { isNonEmptyString, type NonEmptyString } from "@resq-systems/types/guards";

const setDisplayName = (name: NonEmptyString): string => `Hello, ${name}`;

const input: unknown = "Ada";
const greeting = isNonEmptyString(input) ? setDisplayName(input) : "anonymous";

greeting; // => "Hello, Ada"
```

## See

[isNonEmptyString](../functions/isNonEmptyString)

## Since

0.2.0
