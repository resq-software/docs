# Function: matchTagPartial()

> **matchTagPartial**\<`U`, `K`, `H`, `R`\>(`value`, `key`, `handlers`, `fallback`): `R` \| `ReturnType`\<`NonNullable`\<`H`\[keyof `H`\]\>\>

Defined in: [packages/types/src/union.ts:1192](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L1192)

[matchTag](./matchTag) for genuinely open unions: handle the tags you care about and
route everything else to `fallback`.

**When to use**

Use for a union you do not own — a wire protocol, a plugin registry, a schema
whose producer deploys ahead of you. A union you own should never need it; this
is the escape valve that lets [matchTag](./matchTag) stay strict.

**Details**

The result is the union of the supplied arms' return types and the fallback's,
so a partial match never silently claims to produce more than it does.

As with [matchTag](./matchTag), handler lookup considers **own properties only** — a
payload tagged `"toString"` routes to `fallback`, not to the inherited
`Object.prototype` method.

The value under test is the **first** parameter and the arity is 4, so this is
never dualized — see the module overview.

**Example** (Handling the known tags, routing the rest)

```ts doctest
import { matchTagPartial } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

// number | string — the arms' results plus the fallback's.
const size = (shape: Shape) =>
	matchTagPartial(shape, "kind", { circle: (c) => c.radius }, () => "unknown");

size({ kind: "circle", radius: 2 }); // => 2
size({ kind: "square", side: 3 }); // => "unknown"
```

## Type Parameters

### U

`U` *extends* `Record`\<`K`, `PropertyKey`\>

The discriminated union, inferred from `value`.

### K

`K` *extends* `string` \| `number` \| `symbol`

The discriminant key, inferred from `key`.

### H

`H` *extends* `Partial`\<[`ExhaustiveHandlers`](../type-aliases/ExhaustiveHandlers)\<`U`, `K`, `unknown`\>\>

The partial handler record, inferred from `handlers`.

### R

`R`

The fallback's return type.

## Parameters

### value

`U`

The union member to dispatch on.

### key

`K`

The discriminant property.

### handlers

`H`

Zero or more handlers, each receiving its narrowed member.

### fallback

(`member`) =&gt; `R`

Invoked with the un-narrowed member when no arm matched.

## Returns

`R` \| `ReturnType`\<`NonNullable`\<`H`\[keyof `H`\]\>\>

The selected handler's result, or the fallback's.

## See

 - [matchTag](./matchTag)
 - [PartialHandlers](../type-aliases/PartialHandlers)

## Since

0.2.0
