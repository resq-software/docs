# Interface: LogTimingOptions

Defined in: [logger.types.ts:169](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L169)

Options for the `@LogTiming` decorator.

## Properties

### label?

> `optional` **label?**: `string`

Defined in: [logger.types.ts:171](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L171)

Custom label for timing logs.

***

### level?

> `optional` **level?**: [`LogLevelString`](../type-aliases/LogLevelString)

Defined in: [logger.types.ts:175](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L175)

Log level to use (default: `"info"`).

***

### threshold?

> `optional` **threshold?**: `number`

Defined in: [logger.types.ts:173](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L173)

Threshold in ms — only log when execution exceeds this (default: `0`).
