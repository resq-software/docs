# Function: isOneOf()

> **isOneOf**\<`T`\>(...`values`): [`TypeGuard`](../../predicate/type-aliases/TypeGuard)\<`T`\[`number`\]\>

Defined in: [packages/types/src/guards.ts:2127](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2127)

Build a guard that accepts only the listed values.

**When to use**

Use for an allow-list that gets reused — a log level, an enum off the wire, a
feature flag — where the guard should narrow `unknown` all the way down to the
literal union.

**Details**

The reusable, storable form of an allow-list check — remeda calls it
`isIncludedIn`. The `const` type parameter keeps the literals, so the guard
narrows to the union rather than to `string`. Membership uses `Set` semantics
(SameValueZero), so `NaN` matches `NaN` and `+0` matches `-0`.

Not to be confused with `predicate.ts#exactlyOne`, which is the boolean
"exactly one of these *predicates* holds" combinator. This one is about values;
that one is about logic.

**Example** (Parsing a log level with a fallback)

```ts doctest
import { isOneOf } from "@resq-systems/types/guards";

const isLevel = isOneOf("debug", "info", "warn", "error");
const raw: unknown = "warn";
const level = isLevel(raw) ? raw : "info";

level; // => "warn"
isLevel("trace"); // => false
```

## Type Parameters

### T

`T` *extends* readonly `unknown`[]

The tuple of accepted values.

## Parameters

### values

...`T`

The accepted values.

## Returns

[`TypeGuard`](../../predicate/type-aliases/TypeGuard)\<`T`\[`number`\]\>

A guard narrowing `unknown` to the union of `values`.

## See

 - [isKeyOf](./isKeyOf)
 - [isInRange](./isInRange)

## Since

0.2.0
