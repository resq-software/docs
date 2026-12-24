# Interface: RetryBudgetFields

Defined in: packages/http/src/retry-budget.ts:61

What a [RetryBudget](../type-aliases/RetryBudget) shows: its settings and the tokens it holds now.

## Properties

### initial

> `readonly` **initial**: `number`

Defined in: packages/http/src/retry-budget.ts:65

Tokens the budget started with.

***

### max

> `readonly` **max**: `number`

Defined in: packages/http/src/retry-budget.ts:67

The most tokens the budget holds.

***

### ratio

> `readonly` **ratio**: `number`

Defined in: packages/http/src/retry-budget.ts:63

Tokens a call earns; see [RetryBudgetOptions.ratio](./RetryBudgetOptions#ratio).

***

### tokens

> `readonly` **tokens**: `number`

Defined in: packages/http/src/retry-budget.ts:73

The tokens available now, for metrics. Kept exactly, so it can show
floating-point error (ten earnings of `0.1` read `0.9999999999999999`,
which pays for a retry).
