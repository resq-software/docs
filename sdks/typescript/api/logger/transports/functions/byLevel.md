# Function: byLevel()

> **byLevel**(...`levels`): (`entry`) =&gt; `boolean`

Defined in: [transports.ts:166](https://github.com/resq-software/npm/blob/@resq-systems/logger@0.3.1/packages/logger/src/transports.ts#L166)

Predicate factory for [createFilterTransport](./createFilterTransport): matches entries whose
`level` is one of `levels`.

## Parameters

### levels

...[`LogLevelString`](../../logger.types/type-aliases/LogLevelString)[]

The levels to admit.

## Returns

A predicate that is `true` only for entries at one of `levels`.

(`entry`) =&gt; `boolean`
