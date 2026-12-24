# Function: not()

## Call Signature

> **not**\<`A`, `B`\>(`guard`): [`Refinement`](../type-aliases/Refinement)\<`A`, `Exclude`\<`A`, `B`\>\>

Defined in: [packages/types/src/predicate.ts:924](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L924)

Negation.

**When to use**

Use it to express "anything but this" as a reusable value, and to subtract a
member from a union domain.

**Details**

At runtime this is exact. At the type level it is **partial by nature, and this
doc block is the contract**: TypeScript has no negated types, so the result is
`Exclude<A, B>`, which actually subtracts only when `A` is a union. Negating a
guard over `unknown` or over `string` gives back the input type unchanged. That
is the honest outcome rather than a lie — the runtime behavior is exact and no
type information you had is lost.

Arity 1, so it is already pipe-able as `pipe(isString, not)` and is deliberately
**not** dualized.

**Example** (Subtracting from a union domain)

```ts doctest
import { not, type Refinement } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

type Animal = "cat" | "dog" | "fish";
const isCat: Refinement<Animal, "cat"> = (value): value is "cat" => value === "cat";

const notCat = not(isCat);
const notString = not(isString);

notCat("dog"); // => true
notString(1); // => true
```

### Type Parameters

#### A

`A`

The input type.

#### B

`B`

What the guard proves, and therefore what gets excluded.

### Parameters

#### guard

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

The guard to invert, in the narrowing overload.

### Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `Exclude`\<`A`, `B`\>\>

A guard proving `Exclude<A, B>`, or a plain predicate for the second overload.

### See

 - [noneOf](../variables/noneOf)
 - [nand](../variables/nand)

### Since

0.2.0

## Call Signature

> **not**\<`A`\>(`predicate`): [`Predicate`](../type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/predicate.ts:925](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L925)

Negation.

**When to use**

Use it to express "anything but this" as a reusable value, and to subtract a
member from a union domain.

**Details**

At runtime this is exact. At the type level it is **partial by nature, and this
doc block is the contract**: TypeScript has no negated types, so the result is
`Exclude<A, B>`, which actually subtracts only when `A` is a union. Negating a
guard over `unknown` or over `string` gives back the input type unchanged. That
is the honest outcome rather than a lie — the runtime behavior is exact and no
type information you had is lost.

Arity 1, so it is already pipe-able as `pipe(isString, not)` and is deliberately
**not** dualized.

**Example** (Subtracting from a union domain)

```ts doctest
import { not, type Refinement } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

type Animal = "cat" | "dog" | "fish";
const isCat: Refinement<Animal, "cat"> = (value): value is "cat" => value === "cat";

const notCat = not(isCat);
const notString = not(isString);

notCat("dog"); // => true
notString(1); // => true
```

### Type Parameters

#### A

`A`

The input type.

### Parameters

#### predicate

[`Predicate`](../type-aliases/Predicate)\<`A`\>

The predicate to invert, in the non-narrowing overload.

### Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

A guard proving `Exclude<A, B>`, or a plain predicate for the second overload.

### See

 - [noneOf](../variables/noneOf)
 - [nand](../variables/nand)

### Since

0.2.0
