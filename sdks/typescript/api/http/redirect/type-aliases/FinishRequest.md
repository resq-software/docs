# Type Alias: FinishRequest

> **FinishRequest** = (`request`) =&gt; `Effect.Effect`\<`HttpClientRequest.HttpClientRequest`\>

Defined in: [packages/http/src/redirect.ts:170](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L170)

**`Internal`**

A last step for every request the client sends, after [PrepareRequest](./PrepareRequest)
accepted it: the package's trace headers under `clientSpan: false`. It runs
in the send step, so it sees the references Effect's own client reads.

## Parameters

### request

`HttpClientRequest.HttpClientRequest`

## Returns

`Effect.Effect`\<`HttpClientRequest.HttpClientRequest`\>
