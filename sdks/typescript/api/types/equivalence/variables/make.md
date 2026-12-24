# Variable: make

> `const` **make**: \<`A`\>(`isEquivalent`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Defined in: [packages/types/src/equivalence.ts:208](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L208)

Build an [Equivalence](../type-aliases/Equivalence) from a comparison function, with reference
equality checked first.

**When to use**

Use it for **every** hand-written equivalence. Writing the bare
`(self, that) => …` arrow and annotating it as `Equivalence<A>` type-checks
identically and gives up the guarantee below for nothing.

**Details**

The returned relation is
`(self, that) => self === that || isEquivalent(self, that)`. That short-circuit
is not a micro-optimization — it **structurally forces reflexivity**. A
relation built through `make` cannot answer `false` for a value compared
against itself, whatever the supplied function does, so the law that is
easiest to break by accident becomes impossible to break here. That is the
entire reason this exists rather than a bare cast.

The guarantee has exactly one hole, and it is the language's: `NaN === NaN` is
`false`, so `make` cannot repair reflexivity at `NaN`. That is why
[eqNumber](./eqNumber) exists and why its body reads as nonsense in isolation.

Symmetry and transitivity are *preserved*, not forced: `self === that` is
itself symmetric and transitive, so `make` cannot break a lawful input — but
it cannot fix an unlawful one either.

**Example** (Same user, regardless of the rest of the record)

```ts doctest
import { make } from "@resq-systems/types/equivalence";

type User = { readonly id: string; readonly name: string };

const sameUser = make<User>((self, that) => self.id === that.id);

sameUser({ id: "u1", name: "Ada" }, { id: "u1", name: "Ada L." }); // => true
sameUser({ id: "u1", name: "Ada" }, { id: "u2", name: "Ada" }); // => false
```

**Example** (Reflexivity survives a deliberately broken comparison)

```ts doctest
import { make } from "@resq-systems/types/equivalence";

const broken = make<string>(() => false);

broken("a", "a"); // => true
broken("a", "b"); // => false
```

## Type Parameters

### A

`A`

The type the relation compares.

## Parameters

### isEquivalent

(`self`, `that`) =&gt; `boolean`

Called only when the two values are not already `===`.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

A relation that is reflexive at every value that is `===` itself.

## See

 - [eqStrict](./eqStrict)
 - [eqSameValue](./eqSameValue)

## Since

0.2.0
