# Variable: lazy

> `const` **lazy**: \<`A`, `B`\>(`get`) =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

Defined in: [packages/types/src/predicate.ts:1690](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1690)

Defer construction of a guard until it is first called.

**When to use**

Use it for recursive shapes. A self-referential [structOf](./structOf) — a tree node
whose children are tree nodes, a `JsonValue` whose members are `JsonValue`s — is
otherwise impossible to write, because the guard would have to reference itself
before its own initializer has run.

**Details**

The thunk is called on **every** test and its result is not memoized, so a thunk
that builds a fresh guard each time pays that cost per value. Hoist the
construction outside the thunk when that matters.

Arity 1, so it is already pipe-able and is deliberately not dualized.

**Example** (A recursive tree guard)

```ts doctest
import { arrayOf, lazy, structOf, type TypeGuard } from "@resq-systems/types/predicate";
import { isNumber } from "@resq-systems/types/guards";

type Tree = { value: number; children: readonly Tree[] };

const isTree: TypeGuard<Tree> = structOf({
  value: isNumber,
  children: arrayOf(lazy(() => isTree)),
});

isTree({ value: 1, children: [{ value: 2, children: [] }] }); // => true
```

## Type Parameters

### A

`A`

The input type.

### B

`B` *extends* `A`

What the deferred guard proves.

## Parameters

### get

() =&gt; [`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

Thunk returning the real guard. Called on every test.

## Returns

[`Refinement`](../type-aliases/Refinement)\<`A`, `B`\>

A guard with the same type as the one the thunk returns.

## See

 - [structOf](./structOf)
 - [arrayOf](./arrayOf)

## Since

0.2.0
