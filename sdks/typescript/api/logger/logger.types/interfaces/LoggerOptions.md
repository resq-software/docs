# Interface: LoggerOptions

Defined in: [logger.types.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L52)

Configuration options for a [Logger](../../logger/classes/Logger) instance.

Only [LoggerOptions.minLevel](#minlevel) currently influences behavior; the
remaining fields are accepted but not yet applied by the console formatter —
timestamps are always emitted and output is never colorized regardless of what
is passed. Treat the formatting/file fields as reserved surface.

## Properties

### colorize?

> `optional` **colorize?**: `boolean`

Defined in: [logger.types.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L62)

Reserved: console output is not currently colorized.

***

### filePath?

> `optional` **filePath?**: `string`

Defined in: [logger.types.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L66)

Reserved: only meaningful alongside [LoggerOptions.logToFile](#logtofile).

***

### includeTimestamp?

> `optional` **includeTimestamp?**: `boolean`

Defined in: [logger.types.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L60)

Reserved: timestamps are currently emitted unconditionally.

***

### logToFile?

> `optional` **logToFile?**: `boolean`

Defined in: [logger.types.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L64)

Reserved: file output is not currently implemented (server-side intent).

***

### minLevel?

> `optional` **minLevel?**: [`LogLevel`](../../logger/enumerations/LogLevel)

Defined in: [logger.types.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L58)

Minimum level a message must meet to be emitted. When omitted, the
constructor falls back to the `LOG_LEVEL`/`BUN_LOG_LEVEL` env var, then to a
`NODE_ENV`-based default (`ERROR` in production, `ALL` otherwise).
