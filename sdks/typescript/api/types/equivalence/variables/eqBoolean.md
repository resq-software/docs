# Variable: eqBoolean

> `const` **eqBoolean**: [`Equivalence`](../type-aliases/Equivalence)\<`boolean`\> = `strictEquals`

Defined in: [packages/types/src/equivalence.ts:638](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L638)

`===` over booleans.

**When to use**

Use it wherever a boolean field takes part in a composed relation — it is the
thing to hand [mapInput](./mapInput) or [structOf](./structOf), so the composition reads
uniformly instead of mixing relations with a bare `===`.

**Details**

Lawful, and trivially so: the domain has two inhabitants.

**Example** (Boolean equality)

```ts doctest
import { eqBoolean } from "@resq-systems/types/equivalence";

eqBoolean(true, true); // => true
eqBoolean(true, false); // => false
```

## See

[structOf](./structOf)

## Since

0.2.0
