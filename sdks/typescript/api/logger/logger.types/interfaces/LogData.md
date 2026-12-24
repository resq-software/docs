# Interface: LogData

Defined in: [logger.types.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/logger.types.ts#L39)

Structured data attached to a log message — an open bag of key-value pairs.

Values should be JSON-serializable: the console formatter and
JsonTransport render this bag via `JSON.stringify`, and a value that
cannot be stringified (circular references, `BigInt`, …) is replaced with an
unserializable marker rather than throwing. Keys are not namespaced, so a
caller-supplied `error` key collides with the one [Logger.error](../../logger/classes/Logger#error) injects.

## Indexable

> \[`key`: `string`\]: `unknown`

Arbitrary key-value pairs to include in the log.
