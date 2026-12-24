# Type Alias: Equivalence\<A\>

> **Equivalence**\<`A`\> = (`self`, `that`) =&gt; `boolean`

Defined in: [packages/types/src/equivalence.ts:141](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L141)

A binary "same for this purpose" relation over `A`.

**When to use**

Use it as the parameter type wherever a function must compare two values and
the *definition* of sameness belongs to the caller — a de-duplicator, a memo
cache, a change detector, a set-like collection.

**Details**

A lawful instance is reflexive, symmetric and transitive. Nothing in the type
enforces that; [make](../variables/make) enforces as much of it as a constructor can, and
the rest is on the author. Every combinator in this module preserves all three
laws when its inputs are lawful.

`in A` is the same house style as `Predicate<in A>` and
`Refinement<in A, out B>`: variance is declared natively rather than carried by
a phantom marker property. It also makes contravariance a checked assertion —
`Equivalence<unknown>` is assignable to `Equivalence<string>`, and adding an
`A` in output position would become an error here rather than a surprise at a
distant call site.

Declared as an interface with a call signature rather than as a function type
alias, matching `Predicate`. Biome's `useShorthandFunctionType` offers to
rewrite it; the rewrite is **declined**, not suppressed — it reports as an info
and does not gate `biome check`. Note that `biome check --write` *will* apply
it, so if this line ever appears as a `type` alias in a diff, that is what
happened and it should be reverted rather than accepted. The two forms are
otherwise equivalent, `in`/`out` annotations included.

Structurally identical to `@resq-systems/dsa`'s comparison callbacks and to any
hand-rolled `(a, b) => boolean`, so interop needs no adapter and no dependency
edge in either direction.

**Gotchas**

A `Predicate<A>` — `(value: A) => boolean` — is **structurally assignable** to
`Equivalence<A>`, because a function of fewer parameters is assignable to one
of more. Passing a predicate where an equivalence is wanted therefore compiles,
and the resulting relation silently ignores the second value and is almost
never transitive. The compiler will not catch this; a law test will.

**Example** (Comparing by length rather than by content)

```ts doctest
import type { Equivalence } from "@resq-systems/types/equivalence";

const sameLength: Equivalence<string> = (self, that) => self.length === that.length;

sameLength("abc", "xyz"); // => true
sameLength("abc", "wxyz"); // => false
```

## Type Parameters

### A

`A`

The type the relation compares.

## Parameters

### self

`A`

### that

`A`

## Returns

`boolean`

## See

 - [make](../variables/make)
 - [mapInput](../variables/mapInput)

## Since

0.2.0
