# Interface: RetryHooks

Defined in: [packages/http/src/retry.ts:174](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L174)

**`Internal`**

The hooks that observe the retry loop, taken from [FetcherOptions](../../types/interfaces/FetcherOptions).

## Properties

### budget?

> `readonly` `optional` **budget?**: [`RetryBudget`](../../retry-budget/type-aliases/RetryBudget)

Defined in: [packages/http/src/retry.ts:188](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L188)

The call's `retryBudget`, as pre-flight accepted it. Not a hook: asked
once a retry is decided, before `onAttemptError` (see [RetryBudget](../../retry-budget/type-aliases/RetryBudget)).

***

### onAttempt?

> `readonly` `optional` **onAttempt?**: (`attempt`) =&gt; `unknown`

Defined in: [packages/http/src/retry.ts:179](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L179)

The call's `onAttempt`, given the attempt that is about to start: run as a
hook before each attempt, inside the deadline and the signal race.

#### Parameters

##### attempt

`number`

#### Returns

`unknown`

***

### onAttemptError?

> `readonly` `optional` **onAttemptError?**: (`error`, `context`) =&gt; [`FetcherHookResult`](../../types/type-aliases/FetcherHookResult)

Defined in: [packages/http/src/retry.ts:180](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L180)

#### Parameters

##### error

[`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError)

##### context

[`AttemptErrorContext`](../../types/interfaces/AttemptErrorContext)

#### Returns

[`FetcherHookResult`](../../types/type-aliases/FetcherHookResult)

***

### onError?

> `readonly` `optional` **onError?**: (`error`) =&gt; `unknown`

Defined in: [packages/http/src/retry.ts:203](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L203)

The call's `onError`, set only under `future.terminalOnError`: run once,
as a hook, with the failure the run ends with. Its wait counts against the
deadline and ends with the signal, like the hooks between attempts.

#### Parameters

##### error

[`AttemptFailure`](../type-aliases/AttemptFailure)

#### Returns

`unknown`

***

### onRetry?

> `readonly` `optional` **onRetry?**: (`event`) =&gt; [`FetcherHookResult`](../../types/type-aliases/FetcherHookResult)

Defined in: [packages/http/src/retry.ts:181](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L181)

#### Parameters

##### event

[`RetryEvent`](../../types/interfaces/RetryEvent)

#### Returns

[`FetcherHookResult`](../../types/type-aliases/FetcherHookResult)

***

### originPermit?

> `readonly` `optional` **originPermit?**: \<`A`\>(`attempt`, `effect`) =&gt; `Effect`\<`A`, [`AttemptFailure`](../type-aliases/AttemptFailure) \| [`OriginRefusal`](../classes/OriginRefusal)\>

Defined in: [packages/http/src/retry.ts:194](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L194)

Runs one attempt (its `onAttempt` and its send) under the call's
`originLimit` permit. Not a hook: it fails with an [OriginRefusal](../classes/OriginRefusal)
when the limit refuses the call, which the loop unwraps.

#### Type Parameters

##### A

`A`

#### Parameters

##### attempt

`number`

##### effect

`Effect`\<`A`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

#### Returns

`Effect`\<`A`, [`AttemptFailure`](../type-aliases/AttemptFailure) \| [`OriginRefusal`](../classes/OriginRefusal)\>

***

### progress?

> `readonly` `optional` **progress?**: [`CallProgress`](./CallProgress)

Defined in: [packages/http/src/retry.ts:183](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L183)

Where the loop records its attempts and its deadline for `onSettled`.
