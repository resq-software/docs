# Variable: tupleOf

> `const` **tupleOf**: \<`T`\>(...`guards`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<`{ [I in keyof T]: Out<T[I]> }`\>

Defined in: [packages/types/src/predicate.ts:2008](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L2008)

Build a fixed-arity tuple guard from positional guards.

**When to use**

Use it when the position of an element carries meaning — a `[name, count]` pair,
a `[lat, lon]` coordinate, a fixed-shape wire frame.

**Details**

The homomorphic mapped type over `T` preserves arity, so the proven type's
`length` is the literal element count and destructuring stays safe even under
`noUncheckedIndexedAccess` — which is precisely what a plain `unknown[]` check
cannot give you. Length is checked exactly, so an over-long input is rejected.

As with [structOf](./structOf), the positional guards must be [TypeGuard](../type-aliases/TypeGuard)s: they
are handed values read out of an `unknown`, so a guard with a narrower domain
would be called with input it never agreed to accept.

Variadic, so it is structurally ineligible for a data-last form.

**Example** (A name/count pair)

```ts doctest
import { tupleOf } from "@resq-systems/types/predicate";
import { isNumber, isString } from "@resq-systems/types/guards";

const isPair = tupleOf(isString, isNumber);

isPair(["a", 1]); // => true
isPair(["a"]); // => false
isPair(["a", 1, true]); // => false
```

## Type Parameters

### T

`T` *extends* readonly [`TypeGuard`](../type-aliases/TypeGuard)\<`unknown`\>[]

The tuple of positional guards.

## Parameters

### guards

...`T`

One guard per position, in order.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<`{ [I in keyof T]: Out<T[I]> }`\>

A guard proving a tuple of exactly that arity and those element types.

## See

 - [structOf](./structOf)
 - [arrayOf](./arrayOf)

## Since

0.2.0
