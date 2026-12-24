# Function: runWithRetries()

> **runWithRetries**\<`T`\>(`runAttempt`, `policy`, `deadlineMs`, `deadlineFailure`, `abort?`, `hooks?`): `Effect`\<`T`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

Defined in: [packages/http/src/retry.ts:592](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L592)

**`Internal`**

Runs attempts until one succeeds, the policy stops, or the deadline passes.

A manual loop rather than `Effect.retry`: the decision to wait needs the
failed attempt's `Retry-After`, the remaining deadline and the final delay
together, so a wait that cannot fit fails immediately instead of sleeping. The
deadline also bounds the whole run, so an attempt still in flight when it
passes is interrupted.

The caller's signal, when given, ends the run wherever it is: before the first
attempt (nothing is sent once it has fired), with an attempt in flight, or
during a wait. The run races a listener on the signal, so the loser is
interrupted (the transport request, the body read or the sleep) and the
listener is removed whichever way the run ends.

After an attempt fails, the order is fixed: the retry decision
([FetcherOptions.retryOn](../../types/interfaces/FetcherOptions#retryon) and the deadline check included), then
`onAttemptError`, then `onRetry` and the wait when the fetcher retries. The
hooks run through [runObserver](../../hooks/functions/runObserver), so they cannot change the outcome;
their time counts against the deadline, which (like the signal) still ends
them, and a wait that no longer fits once they finish fails at once with the
deadline error. An attempt cut off by the deadline or the signal did not fail
on its own, so it reaches no hook.

A retry budget, when the call has one, is asked after the decision and
before `onAttemptError`: an empty budget turns the decision into a stop (see
[RetryBudget](../../retry-budget/type-aliases/RetryBudget)). A token taken for a retry that then never sends goes
back, and the run's outcome decides what the call earns.

State (the attempt in progress and the last failure) is created per run, so
the returned effect can be run more than once.

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### runAttempt

(`attempt`) =&gt; `Effect`\<`T`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

Runs attempt `n` (1-based).

### policy

[`RetryPolicy`](../interfaces/RetryPolicy)

### deadlineMs

`number` \| `undefined`

The call's deadline, or `undefined` for none.

### deadlineFailure

(`state`) =&gt; `Effect`\<`never`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

The failure to end with once the deadline passes.

### abort?

[`AbortWatch`](../interfaces/AbortWatch)

The caller's signal and the failure to end with once it fires,
  or `undefined` for none.

### hooks?

[`RetryHooks`](../interfaces/RetryHooks) = `{}`

The hooks that observe the run (`onAttempt`, `onAttemptError`,
  `onRetry`, the terminal `onError`), where it records its progress, and the
  call's retry budget, if any.

## Returns

`Effect`\<`T`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

## Throws

Whatever [FetcherOptions.retryOn](../../types/interfaces/FetcherOptions#retryon) throws, as a defect, after
  `onAttemptError` has seen the attempt's failure (with `willRetry: false`).
