# Variable: mapInput

> `const` **mapInput**: \<`A`, `B`\>(`self`, `f`) =&gt; [`Predicate`](../type-aliases/Predicate)\<`B`\>

Defined in: [packages/types/src/predicate.ts:1589](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1589)

Contravariant map: run an existing predicate against a projection of the input.

**When to use**

Use it to reuse a rule written for one type on any type that can produce it —
validate a user by validating `user.email` — without rewriting the rule. When the
projection is a property access and you *do* want narrowing, use
[refineOn](./refineOn).

**Details**

Deliberately returns a [Predicate](../type-aliases/Predicate): narrowing cannot survive an arbitrary
projection, since knowing something about `f(value)` says nothing about the type
of `value`.

**Gotchas**

This is the one arity-2 combinator in the module with **no data-last form**, and
the asymmetry is deliberate rather than an oversight. Its second parameter is an
arbitrary function `(value: B) => A`, and *every* `Predicate<X>` structurally
satisfies that shape with `A = boolean`. So `mapInput(p)` would typecheck as a
data-last call with a nonsense `A`, and overload resolution would silently pick a
branch the author did not intend — the one failure mode argument-count dispatch
cannot be made to catch. It fails rule 2 of the dual eligibility rule in this
module's overview and stays data-first only.

**Example** (Validating a field through a projection)

```ts doctest
import { mapInput, type Predicate } from "@resq-systems/types/predicate";

type User = { readonly email: string };

const isValidEmail: Predicate<string> = (value) => value.includes("@");
const hasValidEmail = mapInput(isValidEmail, (user: User) => user.email);

hasValidEmail({ email: "a@b.com" }); // => true
hasValidEmail({ email: "nope" }); // => false
```

## Type Parameters

### A

`A`

The input type of the existing predicate.

### B

`B`

The input type of the resulting predicate.

## Parameters

### self

[`Predicate`](../type-aliases/Predicate)\<`A`\>

The predicate to reuse.

### f

(`value`) =&gt; `A`

Projection from the new input type to the old one.

## Returns

[`Predicate`](../type-aliases/Predicate)\<`B`\>

A predicate over `B`.

## See

 - [refineOn](./refineOn)
 - [compose](./compose)

## Since

0.2.0
