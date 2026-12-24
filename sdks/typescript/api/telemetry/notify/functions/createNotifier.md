# Function: createNotifier()

> **createNotifier**(`onError?`): \<`T`\>(`subscriber`, `deliver`) =&gt; `void`

Defined in: [notify.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/notify.ts#L60)

Build a function that invokes one subscriber callback in isolation.

A consumer that throws must not affect any other consumer, nor the
transport's own state machine. The error is handed to `onError`, or reported
to `console.error` when no handler is given; if `onError` itself throws, that
error is reported to `console.error` too, so neither can break delivery or
crash the process.

## Parameters

### onError?

[`SubscriberErrorHandler`](../type-aliases/SubscriberErrorHandler)

Optional handler for errors thrown by subscribers.

## Returns

A function that runs `deliver(subscriber)` with that isolation.

\<`T`\>(`subscriber`, `deliver`) =&gt; `void`
