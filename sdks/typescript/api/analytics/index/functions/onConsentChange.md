# Function: onConsentChange()

> **onConsentChange**(`listener`): () =&gt; `void`

Defined in: [index.ts:1016](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L1016)

Subscribe to consent changes on the shared [analytics](../variables/analytics) singleton.

## Parameters

### listener

[`ConsentListener`](../type-aliases/ConsentListener)

Called with the new state after every decision.

## Returns

A function that removes the listener.

() =&gt; `void`
