# Function: runObserver()

> **runObserver**(`name`, `invoke`, `run?`): `Effect`\<`void`\>

Defined in: [packages/http/src/hooks.ts:193](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/hooks.ts#L193)

**`Internal`**

Runs an observing hook and waits for what it returns: an Effect is run and a
promise awaited, both within the call, so their time counts against the
deadline; anything else is ignored. Whatever the hook throws, rejects with,
fails with or dies with is recorded under `name` and dropped. An interruption
propagates.

The hook's declared type allows only Effects that need no services. One that
needs a service anyway (from untyped code) dies for the missing service, and
that defect is dropped like any other.

The hook runs on a detached fiber that inherits the call's context (span,
tracer, clock, random) and that the call joins. The join can be interrupted,
so when the deadline or the signal ends the call, the call interrupts the
hook's fiber without waiting for it to stop: a hook that returns an
uninterruptible Effect cannot hold the call open, and runs on in the
background until it ends. The hook's synchronous part runs before the fork
returns, so its order relative to the call is unchanged.

## Parameters

### name

[`ObserverName`](../type-aliases/ObserverName)

The hook's option name, the only thing recorded on a failure.

### invoke

() =&gt; `unknown`

Calls the hook with its arguments.

### run?

[`ObserverRun`](../interfaces/ObserverRun) = `{}`

How long to wait for it, and whether its failure is recorded.

## Returns

`Effect`\<`void`\>
