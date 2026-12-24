# Function: provideHttpClient()

> **provideHttpClient**\<`E`\>(`client`): \<`A`, `E2`, `R`\>(`self`) =&gt; `Effect`\<`A`, `E2`, `Exclude`\<`R`, `HttpClient`\>\>

Defined in: [packages/http/src/client.ts:371](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/client.ts#L371)

Provides `client` as the `HttpClient` service to `self`, through
[asHttpClient](./asHttpClient):
`get("/api/users/1").pipe(provideHttpClient(client))`.

## Type Parameters

### E

`E` = `never`

## Parameters

### client

`With`\<`HttpClientError` \| `E`, `never`\>

Any client whose requests need no further services, and whose
  error type admits `HttpClientError`, as for [asHttpClient](./asHttpClient).

## Returns

\<`A`, `E2`, `R`\>(`self`) =&gt; `Effect`\<`A`, `E2`, `Exclude`\<`R`, `HttpClient`\>\>
