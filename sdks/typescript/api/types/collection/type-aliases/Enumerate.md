# Type Alias: Enumerate\<N, Acc\>

> **Enumerate**\<`N`, `Acc`\> = `Acc`\[`"length"`\] *extends* `N` ? `Acc`\[`number`\] : `Enumerate`\<`N`, \[`...Acc`, `Acc`\[`"length"`\]\]\>

Defined in: [packages/types/src/collection.ts:180](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L180)

The union of non-negative integer literals strictly below `N` —
`Enumerate<3>` is `0 | 1 | 2`. The engine behind [NumberRange](./NumberRange). Bounded
by the TypeScript recursion limit, so keep `N` below ~1000. `Enumerate<0>` is
`never` (no literals below zero). The `Acc` parameter is an internal
tuple-length accumulator; do not pass it.

## Type Parameters

### N

`N` *extends* `number`

### Acc

`Acc` *extends* `number`[] = \[\]
