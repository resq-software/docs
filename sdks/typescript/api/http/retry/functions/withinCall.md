# Function: withinCall()

> **withinCall**(`deadlineAt`, `signal`): (`wait`) =&gt; `Effect`\<`void`\>

Defined in: [packages/http/src/retry.ts:829](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L829)

**`Internal`**

Bounds the wait for a hook that runs once the call has its outcome (the
terminal `onError`, `onSettled`): within what is left of the deadline and
until the signal fires, so the call never outlives its deadline for the hook.
Once the deadline has passed or the signal has fired, the wait is cut off at
once, after the hook has started. A `deadline` failure decided early (the
next wait would not fit) leaves the hook the time up to the deadline.

## Parameters

### deadlineAt

`number` \| `undefined`

When the deadline ends; `undefined` for none (no
  `deadline`, or a call that ended before its first attempt).

### signal

`AbortSignal` \| `undefined`

The call's signal, if it has one.

## Returns

(`wait`) =&gt; `Effect`\<`void`\>
