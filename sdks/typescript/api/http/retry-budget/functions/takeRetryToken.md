# Function: takeRetryToken()

> **takeRetryToken**(`budget`): `Effect`\<`boolean`\>

Defined in: [packages/http/src/retry-budget.ts:218](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry-budget.ts#L218)

**`Internal`**

Takes one token for a retry: `true` when there was one (within
WHOLE\_TOKEN\_TOLERANCE), `false` when the retry is vetoed. One step, so
concurrent calls cannot both take the last token. A count never drops below
zero.

## Parameters

### budget

[`RetryBudget`](../type-aliases/RetryBudget)

## Returns

`Effect`\<`boolean`\>
