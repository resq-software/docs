# Interface: LogMethodOptions

Defined in: [logger.types.ts:155](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L155)

Options for the `@Log` decorator.

## Properties

### level?

> `optional` **level?**: [`SimpleLogLevel`](../type-aliases/SimpleLogLevel)

Defined in: [logger.types.ts:163](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L163)

Log level to use (default: `"debug"`); `"error"` is excluded — see [SimpleLogLevel](../type-aliases/SimpleLogLevel).

***

### logArgs?

> `optional` **logArgs?**: `boolean`

Defined in: [logger.types.ts:157](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L157)

Whether to log method arguments (default: `true`).

***

### logResult?

> `optional` **logResult?**: `boolean`

Defined in: [logger.types.ts:159](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L159)

Whether to log the return value (default: `false`).

***

### message?

> `optional` **message?**: `string`

Defined in: [logger.types.ts:161](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L161)

Custom message prefix.
