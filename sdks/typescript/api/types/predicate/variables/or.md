# Variable: or

> `const` **or**: \{\<`A`, `C`\>(`that`): \{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B` \| `C` & `S`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}; \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` \| `C`\>; \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` \| `C` & `A`\>; \<`A`\>(`that`): \<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>; \<`A`\>(`self`, `that`): [`Predicate`](../type-aliases/Predicate)\<`A`\>; \}

Defined in: [packages/types/src/predicate.ts:856](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L856)

Disjunction: passes when either guard passes, and the proofs union.

**When to use**

Use it whenever "one of these shapes" needs to be a *value* rather than an
expression. An inline `isString(v) || isNumber(v)` narrows only at that
expression; `or(isString, isNumber)` is something you can name, store, pass to
[arrayOf](./arrayOf), and reuse — and it still narrows to `string | number` at every
call site.

**Details**

Evaluation short-circuits: `that` never runs when `self` returned `true`. The
narrowing overload is the entire point; two plain predicates degrade to a plain
predicate.

Available data-last (`or(that)`) as well as data-first (`or(self, that)`).

**Gotchas**

The two call shapes are told apart by argument *count*, not by type: one
argument is data-last, two or more is data-first, and arguments past the second
are ignored (so `predicates.reduce(or)` keeps working). Calling with zero
arguments throws a `TypeError`.

**Example** (Naming a union guard)

```ts doctest
import { or } from "@resq-systems/types/predicate";
import { isNumber, isString } from "@resq-systems/types/guards";

const isScalar = or(isString, isNumber);

isScalar("a"); // => true
isScalar(1); // => true
isScalar(true); // => false
```

## Call Signature

> \<`A`, `C`\>(`that`): \{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B` \| `C` & `S`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}

### Type Parameters

#### A

`A`

#### C

`C`

### Parameters

#### that

[`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

### Returns

\{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B` \| `C` & `S`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}

## Call Signature

> \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` \| `C`\>

### Type Parameters

#### A

`A`

#### B

`B`

#### C

`C`

### Parameters

#### self

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

#### that

[`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

### Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `B` \| `C`\>

## Call Signature

> \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` \| `C` & `A`\>

### Type Parameters

#### A

`A`

#### B

`B`

#### C

`C`

### Parameters

#### self

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

#### that

[`Refinement`](../type-aliases/Refinement)\<`unknown`, `C`\>

### Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `B` \| `C` & `A`\>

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

## Type Param

**B**

What `self` proves.

## Type Param

**C**

What `that` proves.

## Param

**self**

The guard evaluated first.

## Param

**that**

The guard evaluated only when `self` failed.

## Returns

A guard proving `B | C`, or a plain predicate for the non-narrowing overloads.

## See

 - [and](./and)
 - [anyOf](./anyOf)
 - [noneOf](./noneOf)

## Since

0.2.0
