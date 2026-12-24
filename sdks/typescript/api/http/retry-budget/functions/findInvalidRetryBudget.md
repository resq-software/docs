# Function: findInvalidRetryBudget()

> **findInvalidRetryBudget**(`value`): `string` \| `undefined`

Defined in: [packages/http/src/retry-budget.ts:198](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L198)

**`Internal`**

Checks the `retryBudget` option.

## Parameters

### value

`unknown`

The option as passed; `undefined` means "no budget".

## Returns

`string` \| `undefined`

A message naming the option and what it got, or `undefined` when the
  value is absent or a budget.
