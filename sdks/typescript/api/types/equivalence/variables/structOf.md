# Variable: structOf

> `const` **structOf**: \<`R`\>(`fields`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`{ readonly [K in keyof R]: R[K] extends Equivalence<infer A> ? A : never }`\>

Defined in: [packages/types/src/equivalence.ts:950](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L950)

A relation over a record with a known shape, built from one relation per
listed field.

**When to use**

Use it when sameness is decided by a specific set of fields — the identity
columns of a row, the inputs of a memoized call — and the rest of the object
is noise.

**Details**

Only the listed fields are compared; **extra properties on either value are
ignored**. That is not a leak, it is the definition: `structOf` is a
[mapInput](./mapInput) onto the projection that keeps those fields, so it is exactly
as lawful as the field relations it was given.

Fields are compared in `Object.keys` order over the *field map*, and the whole
conjunction short-circuits on the first mismatch — so put the cheapest and
most selective field first.

The field constraint is `Record<string, Equivalence<never>>`; symbol-keyed
fields are outside the type and are not compared. Use [mapInput](./mapInput) for a
symbol key.

Infers precisely: `structOf({ name: eqString, age: eqNumber })` is an
`Equivalence<{ readonly name: string; readonly age: number }>`.

**Example** (Compare two fields)

```ts doctest
import { eqNumber, eqString, structOf } from "@resq-systems/types/equivalence";

const sameUser = structOf({ name: eqString, age: eqNumber });

sameUser({ name: "Ada", age: 36 }, { name: "Ada", age: 36 }); // => true
sameUser({ name: "Ada", age: 36 }, { name: "Bob", age: 36 }); // => false
```

**Example** (Unlisted fields are ignored)

```ts doctest
import { eqString, structOf } from "@resq-systems/types/equivalence";

const sameName = structOf({ name: eqString });
const left = { name: "Ada", email: "ada@example.com" };
const right = { name: "Ada", email: "lovelace@example.com" };

sameName(left, right); // => true
```

## Type Parameters

### R

`R` *extends* `Readonly`\<`Record`\<`string`, [`Equivalence`](../type-aliases/Equivalence)\<`never`\>\>\>

The field map, captured with `const` so the keys survive
  inference.

## Parameters

### fields

`R`

One relation per field to compare.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`{ readonly [K in keyof R]: R[K] extends Equivalence<infer A> ? A : never }`\>

A relation over the record those fields describe.

## See

 - [recordOf](./recordOf)
 - [mapInput](./mapInput)

## Since

0.2.0
