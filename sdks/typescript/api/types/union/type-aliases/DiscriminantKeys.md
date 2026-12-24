# Type Alias: DiscriminantKeys\<U, K\>

> **DiscriminantKeys**\<`U`, `K`\> = `K` *extends* `unknown` ? \[`U`\[`K`\]\] *extends* \[`PropertyKey`\] ? `K` : `never` : `never`

Defined in: [packages/types/src/union.ts:120](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L120)

The keys of `U` that could actually serve as a discriminant.

**When to use**

Use to constrain a key parameter — your own or a caller's — to the properties
that could genuinely discriminate `U`, so a key that is merely present on one
member, or that holds a value no record can be keyed by, is rejected at the
signature rather than at a lookup.

**Details**

A candidate must be present on **every** member of the union (which `keyof U`
over a union already guarantees) *and* carry a `PropertyKey` value, since only
strings, numbers, and symbols can key a handler record.

Deliberately written as a distributive conditional over `K` rather than as a
mapped type — a homomorphic mapped type would distribute over `U` itself and
hand back each member's own keys instead of the shared ones, which is the
opposite of what a discriminant is.

**Example** (Selecting the shared tag key)

```ts doctest
import type { DiscriminantKeys } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

// "kind" — `radius` and `side` are not shared, so they never qualify.
const witness: DiscriminantKeys<Shape> = "kind";

witness; // => "kind"
```

## Type Parameters

### U

`U`

The union to inspect.

### K

`K` *extends* keyof `U` = keyof `U`

Internal distribution parameter; leave it defaulted.

## See

 - [TagValueOf](./TagValueOf)
 - [MemberByTag](./MemberByTag)

## Since

0.2.0
