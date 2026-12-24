# Function: matchTag()

> **matchTag**\<`U`, `K`, `H`\>(`value`, `key`, `handlers`): `ReturnType`\<`H`\[keyof `H`\]\>

Defined in: [packages/types/src/union.ts:1126](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L1126)

Dispatch on a tag with **compile-time exhaustiveness**, as an expression.

**When to use**

Use for any union you own, in place of a `switch` whose `default` arm you have
to remember to make exhaustive. Reach for [matchTagPartial](./matchTagPartial) only when the
union is genuinely open.

**Details**

Each handler receives its own narrowed member, and a missing arm is a compile
error — so there is no `default` branch for a newly-added union member to fall
through. The return type is computed from the handlers themselves: uniform
arms give you that type, mixed arms give you the honest union.

The signature captures the whole handler record as `H` rather than taking a
free result parameter `R`. That is not stylistic: `R` is not inferable through
a mapped type with computed keys, and resolves to `unknown` at every call site.

Handler lookup considers **own properties only**, so a payload tagged
`"toString"` or `"constructor"` throws rather than dispatching into the
inherited `Object.prototype` method of the same name.

The value under test is the **first** parameter and the arity is 3, so this is
never dualized — see the module overview.

**Gotchas**

An *extra* arm for a tag that does not exist on `U` is **not rejected** —
excess-property checking does not apply in this inference position — and it
widens the computed return type. A misspelled tag is still caught, but it
surfaces as a *missing arm* error for the tag you meant, not as an unknown-key
error for the one you typed.

**Example** (Dispatching to an honest union of arm results)

```ts doctest
import { matchTag } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number }
	| { kind: "rect"; w: number; h: number };

// number | string | null — the honest union, not `unknown`.
const label = (shape: Shape) =>
	matchTag(shape, "kind", {
		circle: (c) => c.radius, // number
		square: (q) => `${q.side}`, // string
		rect: () => null, // null
	});

label({ kind: "square", side: 3 }); // => "3"
label({ kind: "rect", w: 4, h: 5 }); // => null
```

## Type Parameters

### U

`U` *extends* `Record`\<`K`, `PropertyKey`\>

The discriminated union, inferred from `value`.

### K

`K` *extends* `string` \| `number` \| `symbol`

The discriminant key, inferred from `key`.

### H

`H` *extends* [`ExhaustiveHandlers`](../type-aliases/ExhaustiveHandlers)\<`U`, `K`, `unknown`\>

The handler record, inferred from `handlers`.

## Parameters

### value

`U`

The union member to dispatch on.

### key

`K`

The discriminant property.

### handlers

`H`

One handler per tag; each receives its narrowed member.

## Returns

`ReturnType`\<`H`\[keyof `H`\]\>

Whatever the selected handler returned.

## Throws

When the tag has no handler — only reachable from
  untyped callers, or from data whose tag drifted from its declared type.

## See

 - [matchTagPartial](./matchTagPartial)
 - [ExhaustiveHandlers](../type-aliases/ExhaustiveHandlers)
 - [UnhandledTagError](../classes/UnhandledTagError)

## Since

0.2.0
