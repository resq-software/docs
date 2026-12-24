# Type Alias: AnyTrue\<T\>

> **AnyTrue**\<`T`\> = `true` *extends* `T`\[`number`\] ? `true` : `false`

Defined in: [packages/types/src/logic.ts:506](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L506)

Variadic disjunction — `true` when at least one member of the tuple is `true`.

**When to use**

Use to ask whether *any* of a list of computed conditions holds; the type-level
counterpart to a runtime `anyOf` predicate combinator.

**Details**

An empty tuple is `false`, the dual of [AllTrue](./AllTrue)'s vacuous `true`.

Note the reversed operand order in the implementation: `true extends T[number]`
rather than the naive `T[number] extends true`. Asking whether the literal
`true` is a member of the element union is a membership test; writing it the
other way round answers a different — and here, wrong — question.

**Example** (Asking whether any probe holds)

```ts doctest
import type { AnyTrue } from "@resq-systems/types/logic";

const someHold: AnyTrue<[false, true]> = true;
const noneHold: AnyTrue<[false, false]> = false;
const empty: AnyTrue<[]> = false;
```

## Type Parameters

### T

`T` *extends* readonly `boolean`[]

A tuple of boolean literals.

## See

 - [Or](./Or)
 - [AllTrue](./AllTrue)

## Since

0.2.0
