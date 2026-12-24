# Type Alias: TypeGuard\<B\>

> **TypeGuard**\<`B`\> = [`Refinement`](./Refinement)\<`unknown`, `B`\>

Defined in: [packages/types/src/predicate.ts:541](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L541)

A guard that starts at `unknown` — the shape roughly every real guard has,
because real guards run at the boundary where the data came from `JSON.parse`, a
`catch` binding, `process.env`, or a message from another process.

**When to use**

Use it as the declared type of any guard that validates untrusted input, and as
the bound on anything that will *call* a guard with a value read out of an
`unknown`. Every factory in this module returns one.

**Details**

Kept as a flat `type` alias rather than an interface: it hosts no namespace, so
the merging constraint that forces [Predicate](./Predicate) and [Refinement](./Refinement) to
be interfaces does not apply here.

**Example** (A hand-written boundary guard)

```ts doctest
import { type TypeGuard } from "@resq-systems/types/predicate";

const isPort: TypeGuard<number> = (value): value is number =>
  typeof value === "number" && value > 0 && value < 65_536;

isPort(8080); // => true
isPort("8080"); // => false
```

## Type Parameters

### B

`B`

The type the guard proves.

## See

[Refinement](./Refinement)

## Since

0.2.0
