# Type Alias: IsBooleanLiteral\<B\>

> **IsBooleanLiteral**\<`B`\> = [`If`](./If)\<[`IsAny`](../../testing/type-aliases/IsAny)\<`B`\>, `false`, `NarrowerThan`\<`B`, `boolean`\>\>

Defined in: [packages/types/src/logic.ts:853](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L853)

`true` when `B` is exactly `true` or exactly `false`, and `false` for the
widened `boolean`.

**When to use**

Use to verify that a boolean-valued type parameter was actually resolved before
it is fed to [If](./If), which would otherwise silently take the `Else` branch.

**Details**

Needed as its own export because `boolean` is internally the union
`true | false`, which trips every naive literal check — a bidirectional
`extends` against `boolean` passes for `true` *and* for `boolean` unless the
comparison is tuple-wrapped, as it is here.

**Example** (Catching an unresolved condition)

```ts doctest
import type { IsBooleanLiteral } from "@resq-systems/types/logic";

const resolvedTrue: IsBooleanLiteral<true> = true;
const resolvedFalse: IsBooleanLiteral<false> = true;
// The case every naive check fails.
const unresolved: IsBooleanLiteral<boolean> = false;
```

## Type Parameters

### B

`B`

The type to interrogate.

## See

 - [IsLiteral](./IsLiteral)
 - [If](./If)

## Since

0.2.0
