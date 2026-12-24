# Function: releaseBody()

> **releaseBody**(`response`): `Effect`\<`void`\>

Defined in: [packages/http/src/redirect.ts:128](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L128)

Releases a response whose body will not be read, so its connection is not
held until garbage collection. Bodies that are not `fetch` bodies are left to
the HttpClient's own cleanup.

## Parameters

### response

`HttpClientResponse`

## Returns

`Effect`\<`void`\>
