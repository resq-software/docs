# Interface: RetryBudgetFields

Defined in: [packages/http/src/retry-budget.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L61)

What a [RetryBudget](../type-aliases/RetryBudget) shows: its settings and the tokens it holds now.

## Properties

### initial

> `readonly` **initial**: `number`

Defined in: [packages/http/src/retry-budget.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L65)

Tokens the budget started with.

***

### max

> `readonly` **max**: `number`

Defined in: [packages/http/src/retry-budget.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L67)

The most tokens the budget holds.

***

### ratio

> `readonly` **ratio**: `number`

Defined in: [packages/http/src/retry-budget.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L63)

Tokens a call earns; see [RetryBudgetOptions.ratio](./RetryBudgetOptions#ratio).

***

### tokens

> `readonly` **tokens**: `number`

Defined in: [packages/http/src/retry-budget.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L73)

The tokens available now, for metrics. Kept exactly, so it can show
floating-point error (ten earnings of `0.1` read `0.9999999999999999`,
which pays for a retry).
