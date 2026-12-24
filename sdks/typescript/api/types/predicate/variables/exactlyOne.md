# Variable: exactlyOne

> `const` **exactlyOne**: \<`A`\>(...`predicates`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/predicate.ts:1349](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1349)

Passes when **exactly one** of any number of predicates passes.

**When to use**

Use it for "exactly one of these options may be set" configuration rules, where
both zero and two are errors.

**Details**

Returns a [Predicate](../type-aliases/Predicate) and never a [Refinement](../type-aliases/Refinement), because "exactly one
of n" is not expressible as a TypeScript type — pretending otherwise would be
exactly the kind of unchecked promise this module exists to eliminate. Named
`exactlyOne` rather than `oneOf` so the membership sense of "one of" stays free
for `isOneOf` in `@resq-systems/types/guards`. Every predicate always runs; there
is nothing to short-circuit when the answer is a count.

Variadic, so it is structurally ineligible for a data-last form.

**Gotchas**

At arity two this is exclusive-or: `exactlyOne(p, q)` is `not(eqv(p, q))`, which
is why no separate `xor` export exists. **Past arity two the two diverge.**
Parity-XOR of three predicates is `true` when one *or all three* pass;
`exactlyOne` is `true` only for a count of exactly one. The counting reading is
the useful one for configuration rules, and it is the one implemented here. Zero
predicates never pass.

**Example** (Exactly one credential source)

```ts doctest
import { exactlyOne } from "@resq-systems/types/predicate";

type Creds = {
  readonly token?: string;
  readonly keyFile?: string;
  readonly env?: string;
};

const hasOneCredential = exactlyOne<Creds>(
  (c) => c.token !== undefined,
  (c) => c.keyFile !== undefined,
  (c) => c.env !== undefined,
);

hasOneCredential({ token: "t" }); // => true
hasOneCredential({ token: "t", env: "E" }); // => false
hasOneCredential({}); // => false
```

## Type Parameters

### A

`A`

The input type.

## Parameters

### predicates

...readonly [`Predicate`](../type-aliases/Predicate)\<`A`\>[]

The predicates to count. Zero predicates never pass.

## Returns

[`Predicate`](../type-aliases/Predicate)\<`A`\>

A predicate that passes when the pass-count is exactly one.

## See

 - [eqv](./eqv)
 - [anyOf](./anyOf)

## Since

0.2.0
