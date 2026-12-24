# Type Alias: MemberByTag\<U, K, T\>

> **MemberByTag**\<`U`, `K`, `T`\> = `Extract`\<`U`, `Record`\<`K`, `T`\>\>

Defined in: [packages/types/src/union.ts:207](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L207)

The single member of `U` whose `K` property is `T`.

**When to use**

Use to give a variant you refer to repeatedly a name, instead of spelling out
an inline `Extract<…>` at every site.

**Details**

The primitive every other export here is built on. It keeps `Extract`'s `never`
floor: asking for a tag no member carries collapses to `never`, which is the
right answer for a closed union you named yourself. The **runtime tag guards**
deliberately do not narrow to this type — see [MemberByTagOr](./MemberByTagOr) for why a
proof must never bottom out.

**Example** (Naming one variant)

```ts doctest
import type { MemberByTag } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

type Circle = MemberByTag<Shape, "kind", "circle">;

const witness: Circle = { kind: "circle", radius: 2 };

witness.radius; // => 2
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

The tag value to select.

## See

 - [MemberByTagOr](./MemberByTagOr)
 - [TagMapOf](./TagMapOf)

## Since

0.2.0
