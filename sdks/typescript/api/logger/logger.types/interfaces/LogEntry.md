# Interface: LogEntry

Defined in: [logger.types.ts:110](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L110)

A structured log entry as delivered to every registered [LogTransport](./LogTransport).

Assembled fresh per emitted log after level filtering; the same object
instance is handed to every transport, so a transport must treat it as
read-only rather than mutate the shared entry.

## Properties

### context

> **context**: `string`

Defined in: [logger.types.ts:116](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L116)

Logger context/category that emitted the entry.

***

### data?

> `optional` **data?**: [`LogData`](./LogData)

Defined in: [logger.types.ts:123](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L123)

Structured payload. Absent when no data was passed *or* the passed object
was empty — an empty bag is dropped rather than emitted as `{}`.

***

### environment

> **environment**: `"client"` \| `"server"`

Defined in: [logger.types.ts:128](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L128)

Where the entry originated, derived from `typeof window`: `"server"` when
`window` is undefined, otherwise `"client"`.

***

### level

> **level**: [`LogLevelString`](../type-aliases/LogLevelString)

Defined in: [logger.types.ts:114](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L114)

Severity level of the entry.

***

### message

> **message**: `string`

Defined in: [logger.types.ts:118](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L118)

Human-readable log message.

***

### timestamp

> **timestamp**: `string`

Defined in: [logger.types.ts:112](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L112)

UTC timestamp in ISO-8601 (`Date#toISOString`), captured at dispatch time.
