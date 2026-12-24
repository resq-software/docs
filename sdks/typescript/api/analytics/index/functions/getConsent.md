# Function: getConsent()

> **getConsent**(): [`ConsentState`](../../consent/type-aliases/ConsentState)

Defined in: [index.ts:1008](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L1008)

The visitor's current consent state on the shared [analytics](../variables/analytics) singleton.

## Returns

[`ConsentState`](../../consent/type-aliases/ConsentState)

`"granted"`, `"denied"`, or `"unset"` before the visitor has chosen.
