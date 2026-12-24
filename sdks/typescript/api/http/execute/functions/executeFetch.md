# Function: executeFetch()

> **executeFetch**\<`T`\>(`preflight`, `method`, `options`, `body`, `redactedQueryNames`, `progress?`): `Effect`\<[`FetcherResponse`](../../types/interfaces/FetcherResponse)\<`T`, `number`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/execute.ts:81](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/execute.ts#L81)

**`Internal`**

Sends a pre-flighted request: encodes the body, runs the attempts with retry,
the deadline and the final `onError`, all inside the sanitised client span.
Resolves to the call's [FetcherResponse](../../types/interfaces/FetcherResponse), which every verb maps over: the
plain verbs to its `data`.

## Type Parameters

### T

`T`

## Parameters

### preflight

#### _tag

`"Ready"`

#### bodyType

[`BodyType`](../../options/type-aliases/BodyType)

How the body is sent, read once from `bodyType`.

#### clientSpan

`boolean`

Whether Effect's own client span is made, read once from `tracing`.

#### future

[`ResolvedFuture`](../../options/type-aliases/ResolvedFuture)

The 4.0 opt-ins, each read once from `future`.

#### idempotencyKey

`string` \| `undefined`

The call's `Idempotency-Key`, made for this run, when the option is set.

#### numbers

[`NumericOptions`](../../options/type-aliases/NumericOptions)

The numeric options (`retries`, `deadline`, `timeout`, ...), each read
once and validated here; execution uses these, not `options`, so what
runs is what pre-flight checked.

#### originEntries

[`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders)

#### responseType

[`ResponseType`](../../types/type-aliases/ResponseType)

How a `2xx` body is read, read once from `responseType`.

#### retryJitter

`"none"` \| `"full"` \| `undefined`

`retryJitter`, read once and validated here, like numbers;
`undefined` when unset.

#### target

[`RequestTarget`](../../url/interfaces/RequestTarget)

#### validationErrors

[`ValidationMode`](../../options/type-aliases/ValidationMode)

How the schema reports a rejected body, read once from `validation`.

### method

`"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

### body

[`CallBody`](../../request-body/interfaces/CallBody)

### redactedQueryNames

readonly (`string` \| `RegExp`)[]

Names redacted wherever the call reports its URL
  (see `currentQueryRedactionNames`); the same list pre-flight used.

### progress?

[`CallProgress`](../../retry/interfaces/CallProgress)

Where the retry loop records its attempts and deadline,
  for the run's `onSettled`.

## Returns

`Effect`\<[`FetcherResponse`](../../types/interfaces/FetcherResponse)\<`T`, `number`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>
