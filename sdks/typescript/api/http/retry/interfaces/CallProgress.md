# Interface: CallProgress

Defined in: packages/http/src/retry.ts:140

**`Internal`**

What one run has done so far, kept for `onSettled`, which the run reports
once it has ended, outside the retry loop. The loop writes it; nothing else
does.

## Properties

### attempts

> **attempts**: `number`

Defined in: packages/http/src/retry.ts:142

The attempts started so far.

***

### deadlineAt

> **deadlineAt**: `number` \| `undefined`

Defined in: packages/http/src/retry.ts:144

When the deadline ends, set once the first attempt starts.
