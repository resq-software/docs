# Interface: RunState

Defined in: packages/http/src/retry.ts:113

**`Internal`**

Where a call stands when its deadline passes or its signal fires.

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: packages/http/src/retry.ts:118

The attempt in progress, or the last one when a wait was cut short; `0`
before the first attempt starts.

***

### lastFailure

> `readonly` **lastFailure**: [`AttemptFailure`](../type-aliases/AttemptFailure) \| `undefined`

Defined in: packages/http/src/retry.ts:120

The failure of the most recent attempt that failed, if any did.
