# Variable: nand

> `const` **nand**: \{\<`A`\>(`that`): \<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>; \<`A`\>(`self`, `that`): [`Predicate`](../type-aliases/Predicate)\<`A`\>; \}

Defined in: [packages/types/src/predicate.ts:991](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L991)

Negated conjunction: passes unless **both** predicates pass.

**When to use**

Use it for mutual-exclusion rules — "these two options may not be set together"
— where the interesting case is the forbidden overlap rather than either
condition on its own.

**Details**

Equivalent to `not(and(self, that))`, and short-circuits the same way: `that`
never runs when `self` returned `false`. Cannot narrow, and returns a
[Predicate](../type-aliases/Predicate) for that reason — "not both" says nothing about what the value
*is*.

Available data-last (`nand(that)`) as well as data-first.

**Gotchas**

The two call shapes are told apart by argument *count*, not by type: one
argument is data-last, two or more is data-first, and arguments past the second
are ignored (so `predicates.reduce(nand)` keeps working). Calling with zero
arguments throws a `TypeError`.

**Example** (Two mutually exclusive options)

```ts doctest
import { nand, type Predicate } from "@resq-systems/types/predicate";

type Creds = { readonly token?: string; readonly keyFile?: string };

const hasToken: Predicate<Creds> = (c) => c.token !== undefined;
const hasKeyFile: Predicate<Creds> = (c) => c.keyFile !== undefined;

const notBoth = nand(hasToken, hasKeyFile);

notBoth({ token: "t" }); // => true
notBoth({ token: "t", keyFile: "k" }); // => false
```

## Call Signature

> \<`A`\>(`that`): \<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>

### Type Parameters

#### A

`A`

### Parameters

#### that

[`Predicate`](../type-aliases/Predicate)\<`A`\>

### Returns

\<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>

## Call Signature

> \<`A`\>(`self`, `that`): [`Predicate`](../type-aliases/Predicate)\<`A`\>

### Type Parameters

#### A

`A`

### Parameters

#### self

[`Predicate`](../type-aliases/Predicate)\<`A`\>

#### that

[`Predicate`](../type-aliases/Predicate)\<`A`\>

### Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

## Type Param

**A**

The shared input type.

## Param

**self**

The predicate evaluated first.

## Param

**that**

The predicate evaluated only when `self` passed.

## Returns

A predicate that fails only when both pass.

## See

 - [and](./and)
 - [not](../functions/not)
 - [noneOf](./noneOf)

## Since

0.2.0
