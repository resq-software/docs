# Type Alias: EncodedRequest

> **EncodedRequest** = \{ `_tag`: `"Encoded"`; `request`: `HttpClientRequest.HttpClientRequest`; \} \| \{ `_tag`: `"Refused"`; `cause?`: `unknown`; `message`: `string`; `reason`: `Extract`\<[`FetcherErrorReason`](../../errors/type-aliases/FetcherErrorReason), `"body-encoding"` \| `"body-type-mismatch"` \| `"body-not-allowed"`\>; \}

Defined in: packages/http/src/request-body.ts:57

**`Internal`**

A request with its body attached, or why the body could not be encoded.
