# Interface: RetryBudgetOptions

Defined in: [packages/http/src/retry-budget.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L40)

What [retryBudget](../functions/retryBudget) accepts. Every field is optional; each must be a
finite, non-negative number, and `initial` may not exceed `max`.

## Properties

### initial?

> `readonly` `optional` **initial?**: `number`

Defined in: [packages/http/src/retry-budget.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L52)

Tokens the budget starts with, so a burst of failures right after start-up
can still retry.

#### Default

```ts
10
```

***

### max?

> `readonly` `optional` **max?**: `number`

Defined in: [packages/http/src/retry-budget.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L57)

The most tokens the budget holds, however many calls succeed.

#### Default

```ts
100
```

***

### ratio?

> `readonly` `optional` **ratio?**: `number`

Defined in: [packages/http/src/retry-budget.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L46)

Tokens a call earns when it ends with an answer the service gave
properly (see [RetryBudget](../type-aliases/RetryBudget)).

#### Default

```ts
0.1
```
