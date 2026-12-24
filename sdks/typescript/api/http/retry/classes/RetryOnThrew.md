# Class: RetryOnThrew

Defined in: [packages/http/src/retry.ts:479](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L479)

**`Internal`**

Carries a throw from [FetcherOptions.retryOn](../../types/interfaces/FetcherOptions#retryon) out of [decideRetry](../functions/decideRetry),
so the run can tell it apart from a throw of its own or of the jitter
sampler. The run unwraps it, so it never reaches a caller.

## Constructors

### Constructor

> **new RetryOnThrew**(`thrown`): `RetryOnThrew`

Defined in: [packages/http/src/retry.ts:480](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L480)

#### Parameters

##### thrown

`unknown`

#### Returns

`RetryOnThrew`

## Properties

### thrown

> `readonly` **thrown**: `unknown`

Defined in: [packages/http/src/retry.ts:480](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L480)
