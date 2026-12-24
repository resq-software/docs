# Variable: refineOn

> `const` **refineOn**: \<`K`\>(`key`) =&gt; \<`B`\>(`guard`) =&gt; \<`A`\>(`value`) =&gt; `value is A & Record<K, B>`

Defined in: [packages/types/src/predicate.ts:1639](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1639)

The narrowing-preserving counterpart to [mapInput](./mapInput): lift a guard onto a
property, proving something about the object that contains it.

**When to use**

Use it when a value's type depends on one of its fields and the narrowing has to
reach the *container* — discriminant checks, "this record's `kind` is a string",
per-field validation that keeps the object's other fields intact.

**Details**

Curried in three stages, and that is not stylistic. A single-call `(key, guard)`
form has no inference site for the object type — it appears in no parameter — so
the key degenerates to `keyof object` and the whole thing stops typechecking at
real call sites. Deferring the object to the final call lets it infer from the
value being tested.

Already curried on configuration, so it sits outside the dual question entirely.

**Example** (Proving a discriminant field)

```ts doctest
import { refineOn } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const kindIsString = refineOn("kind")(isString);
const record: { kind: unknown } = { kind: "tcp" };

if (kindIsString(record)) {
  const shouted = record.kind.toUpperCase();
  shouted; // => "TCP"
}
```

## Type Parameters

### K

`K` *extends* `PropertyKey`

The property key.

## Parameters

### key

`K`

The property to inspect.

## Returns

A function taking the property guard, which returns the object guard.

\<`B`\>(`guard`) =&gt; \<`A`\>(`value`) =&gt; `value is A & Record<K, B>`

## See

 - [mapInput](./mapInput)
 - [structOf](./structOf)

## Since

0.2.0
