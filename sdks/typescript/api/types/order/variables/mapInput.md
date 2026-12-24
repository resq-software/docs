# Variable: mapInput

> `const` **mapInput**: \<`A`, `B`\>(`self`, `f`) =&gt; [`Order`](../type-aliases/Order)\<`B`\>

Defined in: [packages/types/src/order.ts:605](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L605)

Contravariant pullback: order values of one type by projecting them into
another that already has an order.

**When to use**

Use it to sort records by a field without writing a comparator — "sort users
by `user.age`" is `mapInput(orderNumber, (u: User) => u.age)`. It is the
primary way orders are built in practice, and the input to most
[combineAll](../functions/combineAll) folds.

**Details**

Same name as `predicate.mapInput` and `equivalence.mapInput`: one name, one
concept, three types. There is deliberately no `contramap`, `on`, or `by`
alias.

The projection must be pure and deterministic. A projection that returns a
different value each call breaks reflexivity and, with it, every downstream
guarantee.

**Gotchas**

The one arity-2 combinator here with no data-last form, and it is excluded for
the same reason `predicate.mapInput` is. Its second parameter is an arbitrary
`(value: B) => A`, a shape that *every* `Order`, `Equivalence`, and
`Predicate` structurally satisfies. A data-last `mapInput(o)` would therefore
typecheck with a nonsense `A` and resolve to a branch nobody intended — the
one failure mode argument-count dispatch cannot catch. It fails rule 2 of the
dual eligibility rule and stays data-first only.

**Example** (Sorting records by a field)

```ts doctest
import { mapInput, orderNumber } from "@resq-systems/types/order";

type Row = { readonly age: number };

const byAge = mapInput(orderNumber, (row: Row) => row.age);

byAge({ age: 20 }, { age: 30 }); // => -1
byAge({ age: 30 }, { age: 30 }); // => 0
```

## Type Parameters

### A

`A`

The type the existing order covers.

### B

`B`

The type of the resulting order.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order to reuse.

### f

(`value`) =&gt; `A`

Projection from the new type to the ordered one.

## Returns

[`Order`](../type-aliases/Order)\<`B`\>

An order over `B`.

## See

[combineAll](../functions/combineAll)

## Since

0.2.0
