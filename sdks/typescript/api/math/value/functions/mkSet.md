# Function: mkSet()

> **mkSet**(`xs`): [`Value`](../type-aliases/Value)

Defined in: [packages/math/src/value.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L84)

Wrap an iterable of numbers as a `set`-sorted value.

Copies `xs` into a fresh `Set`, so the value is a snapshot: later mutation of
the source is not observable through it, and duplicate elements collapse.

## Parameters

### xs

`Iterable`\<`number`\>

## Returns

[`Value`](../type-aliases/Value)
