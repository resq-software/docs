# Function: runDetached()

> **runDetached**(`hook`): `void`

Defined in: [\_utils.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L129)

Invoke a fire-and-forget hook so its failure can never alter the outcome of the
call that triggered it.

Both failure shapes, a synchronous throw and a rejection of a returned
thenable, are reported to `console.error` and otherwise contained: the
decorated method still runs and returns normally. Nothing is re-raised,
because an unobserved rejection is an `unhandledRejection`, which terminates
Node 15+ and Bun by default; one broken logging hook must not take the process
down. Effectful: runs `hook` synchronously.

## Parameters

### hook

() =&gt; `unknown`

The hook to run, already bound to its receiver.

## Returns

`void`
