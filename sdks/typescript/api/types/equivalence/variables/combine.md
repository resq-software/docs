# Variable: combine

> `const` **combine**: \<`A`\>(`self`, `that`) =&gt; [`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Defined in: [packages/types/src/equivalence.ts:390](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L390)

Logical AND of two relations: their intersection.

**When to use**

Use it to say "same by *both* of these" — same id **and** same revision, same
shape **and** same units. Build the parts with [mapInput](./mapInput) and join them
here rather than writing one comparison that reaches into several fields.

**Details**

The **intersection of two equivalence relations is itself an equivalence
relation**, so all three laws are preserved: reflexivity because both parts
hold at `(a, a)`, symmetry and transitivity because conjunction distributes
over both. That is a theorem, not a convention, and it is why `combine` is the
only binary combinator this module can offer — see the module overview for why
there is no `or`.

Short-circuits: `that` never runs when `self` answered `false`. The result is
routed through [make](./make), so identical references answer `true` without
calling either part.

Data-first only. See the module overview for why nothing here is dualized.

**Example** (Same person by name and by age)

```ts doctest
import { combine, eqNumber, eqString, mapInput } from "@resq-systems/types/equivalence";

type Person = { readonly name: string; readonly age: number };

const byName = mapInput(eqString, (person: Person) => person.name);
const byAge = mapInput(eqNumber, (person: Person) => person.age);
const samePerson = combine(byName, byAge);

samePerson({ name: "Ada", age: 36 }, { name: "Ada", age: 36 }); // => true
samePerson({ name: "Ada", age: 36 }, { name: "Ada", age: 41 }); // => false
```

## Type Parameters

### A

`A`

The type both relations compare.

## Parameters

### self

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Evaluated first.

### that

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

Evaluated only when `self` answered `true`.

## Returns

[`Equivalence`](../type-aliases/Equivalence)\<`A`\>

The relation that holds exactly when both hold.

## See

 - [combineAll](../functions/combineAll)
 - [mapInput](./mapInput)

## Since

0.2.0
