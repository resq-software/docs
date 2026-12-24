# Function: retryBudget()

> **retryBudget**(`options?`): [`RetryBudget`](../type-aliases/RetryBudget)

Defined in: [packages/http/src/retry-budget.ts:145](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L145)

Makes a retry budget: a token bucket that calls share to limit how many
retries they make together. See [RetryBudget](../type-aliases/RetryBudget) for how it takes and
earns tokens.

```ts
const budget = retryBudget({ ratio: 0.1, initial: 10, max: 100 });
const api = makeFetcher({ retries: 3, retryBudget: budget });
```

## Parameters

### options?

[`RetryBudgetOptions`](../interfaces/RetryBudgetOptions) = `{}`

The budget's `ratio`, `initial` and `max`; each defaults as
  [RetryBudgetOptions](../interfaces/RetryBudgetOptions) says.

## Returns

[`RetryBudget`](../type-aliases/RetryBudget)

## Throws

A `TypeError` naming the field when `options` is not an object (or
  one that cannot be read), names a field it does not know, or holds one that
  cannot be read or is not a finite, non-negative number, or when `initial`
  exceeds `max`. A field that could not be read is kept as the `cause`.
