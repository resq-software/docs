# Type Alias: PrepareRequest

> **PrepareRequest** = (`request`) =&gt; `HttpClientRequest.HttpClientRequest` \| [`RedirectRefusal`](../classes/RedirectRefusal)

Defined in: [packages/http/src/redirect.ts:159](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L159)

Prepares one outgoing request: returns it (possibly with headers added), or a
[RedirectRefusal](../classes/RedirectRefusal) saying why it must not be sent.

## Parameters

### request

`HttpClientRequest.HttpClientRequest`

## Returns

`HttpClientRequest.HttpClientRequest` \| [`RedirectRefusal`](../classes/RedirectRefusal)
