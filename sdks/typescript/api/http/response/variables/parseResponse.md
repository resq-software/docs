# Variable: parseResponse

> `const` **parseResponse**: (...`args`) =&gt; `Effect`\<`unknown`, [`FetcherError`](../../errors/classes/FetcherError), `never`\>

Defined in: [packages/http/src/response.ts:237](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L237)

**`Internal`**

Parses the response, handling HTTP errors and JSON parsing. The body is read
once, by the counting reader, within `limits`.

## Parameters

### args

...\[`response`: `HttpClientResponse`, `url`: `string`, `attempt`: `number`, `retryAfterMs`: `number`, `limits`: [`ResponseReading`](../interfaces/ResponseReading)\]

## Returns

`Effect`\<`unknown`, [`FetcherError`](../../errors/classes/FetcherError), `never`\>
