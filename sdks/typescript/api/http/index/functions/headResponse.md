# Function: headResponse()

> **headResponse**(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

Defined in: [packages/http/src/response-verbs.ts:429](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L429)

Issue an HTTP HEAD and resolve to the [FetcherResponse](../../types/interfaces/FetcherResponse) with no data: its
`status`, `headers` (`Content-Length`, `ETag`, ...), URLs and attempts. A
non-2xx status fails with a [FetcherError](../../errors/classes/FetcherError), as [head](../../fetcher/functions/head) does. A `HEAD`
has no body, so it takes no `schema`.

## Parameters

### url

`string`

### options?

`Omit`\<[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`unknown`\>, `"schema"`\> = `{}`

### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

## Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

## Example

```ts
const { headers } = yield* headResponse("/files/report.pdf");
const size = Number(headers["content-length"]);
```
