# Variable: and

> `const` **and**: \{\<`A`, `C`\>(`that`): \{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B` & `C`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}; \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` & `C`\>; \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` & `C`\>; \<`A`, `B`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>; \<`P`\>(`that`): \{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}; \<`A`\>(`that`): \<`S`\>(`self`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>; \<`A`\>(`self`, `that`): [`Predicate`](../type-aliases/Predicate)\<`A`\>; \}

Defined in: [packages/types/src/predicate.ts:757](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L757)

Conjunction: passes only when both guards pass, and the proofs intersect.

**When to use**

Use it to require two conditions of the *same* input while keeping both proofs.
When the second guard only accepts what the first one proves, reach for
[compose](./compose) instead.

**Details**

Evaluation short-circuits: `that` never runs when `self` returned `false`.
Composing two guards intersects what they prove; composing two plain predicates
degrades to a plain predicate rather than failing to compile.

The domain comes from `self`. `that` may be a guard over a *wider* domain —
every guard in `./guards` is written over `unknown` — and its proof is still
intersected in rather than dropped, so `and(isCat, isString)` proves `"cat"`
rather than collapsing to a bare `Predicate`.

`that` may also be a *plain rule* over exactly what `self` proved — an inline
`(text) => text.length > 0`, or an ordering predicate such as
`isLessThan(orderNumber)(10)`. Such a rule proves nothing new, so the result
proves `B` unchanged; what matters is that `B` survives at all. Adding a length
check to `isString` still yields a `Refinement<unknown, string>` that narrows an
`unknown` in an `if` and drops into `Array.prototype.filter`, rather than a
`Predicate<string>` that has forgotten the proof *and* stopped accepting the
input the guard was written for.

Available data-last (`and(that)`) as well as data-first (`and(self, that)`), so
it can be dropped into a `pipe`. Both call forms produce the *same* type,
including when the two operands' domains differ — that equivalence is pinned in
`predicate.test-d.ts` and is the whole contract of the data-last overloads.

**Gotchas**

The two call shapes are told apart by argument *count*, not by type: one
argument is data-last, two or more is data-first. Arguments past the second are
ignored — which is exactly what keeps `predicates.reduce(and)` working, since
`Array.prototype.reduce` hands its reducer four arguments. Calling with zero
arguments throws a `TypeError` rather than returning an unusable curried
function.

An inline arrow passed as `that` needs its parameter annotated —
`and(isString, (text: string) => text.length > 0)`, not `(text) => …`. The
overloads that accept a *guard* as `that` are tried first, and they contextually
type an unannotated parameter as `unknown`; the call still resolves to the right
overload and the right type, but the abandoned attempt leaks a `'text' is of
type 'unknown'` diagnostic from inside the arrow body. Annotating the parameter,
or hoisting the rule to a `Predicate<B>` binding, removes it.

**Example** (Requiring two conditions of one value)

```ts doctest
import { and } from "@resq-systems/types/predicate";
import { isNumber } from "@resq-systems/types/guards";

const isPositive = (value: unknown): value is number =>
  typeof value === "number" && value > 0;

const isPositiveNumber = and(isNumber, isPositive);

isPositiveNumber(1); // => true
isPositiveNumber(-1); // => false
isPositiveNumber("1"); // => false
```

**Example** (The data-last form)

```ts doctest
import { and } from "@resq-systems/types/predicate";
import { isNumber } from "@resq-systems/types/guards";

const isPositive = (value: unknown): value is number =>
  typeof value === "number" && value > 0;

const requirePositive = and(isPositive);
const isPositiveNumber = requirePositive(isNumber);

isPositiveNumber(2); // => true
```

**Example** (Adding a plain rule without losing the proof)

```ts doctest
import { and } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const isNonEmptyString = and(isString, (text: string) => text.length > 0);

isNonEmptyString("ada"); // => true
isNonEmptyString(""); // => false
isNonEmptyString(42); // => false

// The `string` proof survived the plain rule, so `filter` still narrows.
const mixed: readonly unknown[] = ["ada", "", 42];
mixed.filter(isNonEmptyString); // => ["ada"]
```

## Call Signature

> \<`A`, `C`\>(`that`): \{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B` & `C`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}

### Type Parameters

#### A

`A`

#### C

`C`

### Parameters

#### that

[`Refinement`](../type-aliases/Refinement)\<`A`, `C`\>

### Returns

\{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B` & `C`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}

## Call Signature

> \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` & `C`\>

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

[`Refinement`](../type-aliases/Refinement)\<`A`, `B` & `C`\>

## Call Signature

> \<`A`, `B`, `C`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B` & `C`\>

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

[`Refinement`](../type-aliases/Refinement)\<`A`, `B` & `C`\>

## Call Signature

> \<`A`, `B`\>(`self`, `that`): [`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

### Type Parameters

#### A

`A`

#### B

`B`

### Parameters

#### self

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

#### that

[`Predicate`](../type-aliases/Predicate)\<`B`\>

### Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

## Call Signature

> \<`P`\>(`that`): \{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}

### Type Parameters

#### P

`P`

### Parameters

#### that

[`Predicate`](../type-aliases/Predicate)\<`P`\>

### Returns

\{\<`S`, `B`\>(`self`): [`Refinement`](../type-aliases/Refinement)\<`S`, `B`\>; \<`S`\>(`self`): [`Predicate`](../type-aliases/Predicate)\<`S`\>; \}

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

What `that` proves, when `that` is itself a guard.

## Type Param

**P**

The domain of `that` in the data-last form, when `that` is a plain rule.

## Param

**self**

The guard evaluated first.

## Param

**that**

The guard, or plain rule over `B`, evaluated only when `self` passed.

## Returns

A guard proving `B & C`; a guard still proving `B` when `that` is a plain rule over
  `B`; or a plain predicate for the non-narrowing overloads.

## See

 - [or](./or)
 - [nand](./nand)
 - [allOf](./allOf)
 - [compose](./compose)

## Since

0.2.0
