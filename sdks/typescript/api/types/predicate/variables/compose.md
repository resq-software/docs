# Variable: compose

> `const` **compose**: \{\<`A`, `B`, `C`\>(`bc`): (`ab`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>; \<`A`, `B`, `C`\>(`ab`, `bc`): [`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>; \}

Defined in: [packages/types/src/predicate.ts:1532](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1532)

Sequential narrowing: apply `ab`, then apply `bc` to what `ab` proved.

**When to use**

Use it whenever the second guard's domain is the first guard's *output* rather
than the original input — a brand refiner over `string`, a template-literal
check, a guard that only accepts objects. `and(isObject, hasKey)` does not
typecheck when `hasKey` only accepts objects; `compose(isObject, hasKey)` does.

**Details**

Short-circuits: `bc` never runs on a value `ab` rejected — which is the point,
since `bc` may not be safe to call on arbitrary input. This is also the
documented adapter for feeding a narrow-domain guard to the shape constructors:
`structOf({ id: compose(isString, UserId.is) })`.

Available data-last (`compose(bc)`) as well as data-first (`compose(ab, bc)`).

**Gotchas**

The two call shapes are told apart by argument *count*, not by type: one
argument is data-last, two or more is data-first, and arguments past the second
are ignored. Calling with zero arguments throws a `TypeError`. In the data-last
form the original domain `A` has no inference site of its own, so it resolves to
`unknown` unless a contextual type supplies it — which is the common case, since
almost every outer guard is a [TypeGuard](../type-aliases/TypeGuard).

**Example** (Proving a string, then refining it)

```ts doctest
import { compose } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const isDigits = (value: string): value is `${number}` => /^\d+$/.test(value);
const isNumericString = compose(isString, isDigits);

isNumericString("123"); // => true
isNumericString("abc"); // => false
isNumericString(123); // => false
```

## Call Signature

> \<`A`, `B`, `C`\>(`bc`): (`ab`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

### Type Parameters

#### A

`A`

#### B

`B`

#### C

`C`

### Parameters

#### bc

[`Refinement`](../type-aliases/Refinement)\<`B`, `C`\>

### Returns

(`ab`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

## Call Signature

> \<`A`, `B`, `C`\>(`ab`, `bc`): [`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

### Type Parameters

#### A

`A`

#### B

`B`

#### C

`C`

### Parameters

#### ab

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

#### bc

[`Refinement`](../type-aliases/Refinement)\<`B`, `C`\>

### Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

## Type Param

**A**

The original input type.

## Type Param

**B**

What `ab` proves, and what `bc` accepts.

## Type Param

**C**

What `bc` proves.

## Param

**ab**

The outer guard, run first.

## Param

**bc**

The inner guard, run only on values `ab` accepted.

## Returns

A guard from `A` straight to `C`.

## See

 - [and](./and)
 - [refineOn](./refineOn)

## Since

0.2.0
