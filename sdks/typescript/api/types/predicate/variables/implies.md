# Variable: implies

> `const` **implies**: \{\<`A`\>(`consequent`): \<`S`\>(`antecedent`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>; \<`A`\>(`antecedent`, `consequent`): [`Predicate`](../type-aliases/Predicate)\<`A`\>; \}

Defined in: [packages/types/src/predicate.ts:1127](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1127)

Material implication: passes unless the antecedent holds and the consequent does
not.

**When to use**

Use it to encode conditional configuration rules — "if `kind` is `tcp` then
`port` is required" — as a first-class value that can be named, stored, and
folded into [allOf](./allOf), instead of a nested `if` buried inside a validate
function.

**Details**

Lazy in the consequent: it only runs when the antecedent passed. Cannot narrow —
a rule that is vacuously true proves nothing about the value — so the result is
a [Predicate](../type-aliases/Predicate).

Available data-last (`implies(consequent)`) as well as data-first
(`implies(antecedent, consequent)`). Note the argument order of the curried
form: the *consequent* is supplied first, because the data-last shape always
closes over the second parameter.

**Gotchas**

The two call shapes are told apart by argument *count*, not by type: one
argument is data-last, two or more is data-first, and arguments past the second
are ignored. Calling with zero arguments throws a `TypeError`.

**Example** (A conditional configuration rule)

```ts doctest
import { implies, type Predicate } from "@resq-systems/types/predicate";

type Conn = { readonly kind: string; readonly port?: number };

const isTcp: Predicate<Conn> = (c) => c.kind === "tcp";
const hasPort: Predicate<Conn> = (c) => c.port !== undefined;

const portRequiredForTcp = implies(isTcp, hasPort);

portRequiredForTcp({ kind: "tcp", port: 1 }); // => true
portRequiredForTcp({ kind: "tcp" }); // => false
portRequiredForTcp({ kind: "unix" }); // => true
```

## Call Signature

> \<`A`\>(`consequent`): \<`S`\>(`antecedent`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>

### Type Parameters

#### A

`A`

### Parameters

#### consequent

[`Predicate`](../type-aliases/Predicate)\<`A`\>

### Returns

\<`S`\>(`antecedent`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`S`\>

## Call Signature

> \<`A`\>(`antecedent`, `consequent`): [`Predicate`](../type-aliases/Predicate)\<`A`\>

### Type Parameters

#### A

`A`

### Parameters

#### antecedent

[`Predicate`](../type-aliases/Predicate)\<`A`\>

#### consequent

[`Predicate`](../type-aliases/Predicate)\<`A`\>

### Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

## Type Param

**A**

The input type.

## Param

**antecedent**

The condition that triggers the requirement.

## Param

**consequent**

The requirement that must then hold.

## Returns

A predicate that fails only on `antecedent && !consequent`.

## See

 - [eqv](./eqv)
 - [allOf](./allOf)

## Since

0.2.0
