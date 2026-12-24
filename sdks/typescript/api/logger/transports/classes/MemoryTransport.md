# Class: MemoryTransport

Defined in: [transports.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L47)

Buffers log entries in memory for inspection or testing.

Optionally bounded: once `capacity` entries are held, the oldest are dropped
(a ring buffer), so it is safe to leave attached in long-running processes.

## Example

```ts
const mem = new MemoryTransport({ capacity: 100 });
const off = Logger.addTransport(mem);
logger.info("hi");
expect(mem.entries.at(-1)?.message).toBe("hi");
off();
```

## Implements

- [`LogTransport`](../../logger.types/interfaces/LogTransport)

## Constructors

### Constructor

> **new MemoryTransport**(`options?`): `MemoryTransport`

Defined in: [transports.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L56)

#### Parameters

##### options?

Optional transport `name` and buffer `capacity`; a
  non-positive or omitted capacity means unbounded.

###### capacity?

`number`

###### name?

`string`

#### Returns

`MemoryTransport`

## Properties

### name

> `readonly` **name**: `string`

Defined in: [transports.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L48)

Transport name, used for identification and removal by name.

#### Implementation of

[`LogTransport`](../../logger.types/interfaces/LogTransport).[`name`](../../logger.types/interfaces/LogTransport#name)

## Accessors

### entries

#### Get Signature

> **get** **entries**(): readonly [`LogEntry`](../../logger.types/interfaces/LogEntry)[]

Defined in: [transports.ts:77](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L77)

A snapshot of the buffered entries, oldest first.

##### Returns

readonly [`LogEntry`](../../logger.types/interfaces/LogEntry)[]

## Methods

### clear()

> **clear**(): `void`

Defined in: [transports.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L82)

Discard all buffered entries.

#### Returns

`void`

***

### write()

> **write**(`entry`): `void`

Defined in: [transports.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L69)

Append an entry, evicting the oldest entries once `capacity` is exceeded.

#### Parameters

##### entry

[`LogEntry`](../../logger.types/interfaces/LogEntry)

The log entry to buffer.

#### Returns

`void`

#### Implementation of

[`LogTransport`](../../logger.types/interfaces/LogTransport).[`write`](../../logger.types/interfaces/LogTransport#write)
