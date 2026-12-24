# Interface: LogErrorOptions

Defined in: [logger.types.ts:181](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L181)

Options for the `@LogError` decorator.

## Properties

### includeStack?

> `optional` **includeStack?**: `boolean`

Defined in: [logger.types.ts:187](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L187)

Whether to log the stack trace (default: `true`).

***

### message?

> `optional` **message?**: `string`

Defined in: [logger.types.ts:185](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L185)

Custom error message prefix.

***

### rethrow?

> `optional` **rethrow?**: `boolean`

Defined in: [logger.types.ts:183](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L183)

Whether to rethrow the error after logging (default: `true`).
