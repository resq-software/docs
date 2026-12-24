# Interface: EvaluateOptions

Defined in: [packages/math/src/evaluate.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/evaluate.ts#L57)

Options to configure execution boundaries and limits.

## Properties

### maxDepth?

> `readonly` `optional` **maxDepth?**: `number`

Defined in: [packages/math/src/evaluate.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/evaluate.ts#L59)

Maximum recursion depth before a [RecursionLimitError](../../error/classes/RecursionLimitError) is thrown. Defaults to 200.

***

### maxSteps?

> `readonly` `optional` **maxSteps?**: `number`

Defined in: [packages/math/src/evaluate.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/evaluate.ts#L61)

Maximum evaluation steps before an [ExecutionLimitError](../../error/classes/ExecutionLimitError) is thrown. Defaults to 10000.
