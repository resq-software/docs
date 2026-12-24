# Type Alias: Preflight

> **Preflight** = \{ `_tag`: `"Ready"`; `bodyType`: [`BodyType`](../../options/type-aliases/BodyType); `clientSpan`: `boolean`; `future`: [`ResolvedFuture`](../../options/type-aliases/ResolvedFuture); `idempotencyKey`: `string` \| `undefined`; `numbers`: [`NumericOptions`](../../options/type-aliases/NumericOptions); `originEntries`: [`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders); `responseType`: [`ResponseType`](../../types/type-aliases/ResponseType); `retryJitter`: [`FetcherOptions`](../../types/interfaces/FetcherOptions)\[`"retryJitter"`\]; `target`: [`RequestTarget`](../../url/interfaces/RequestTarget); `validationErrors`: [`ValidationMode`](../../options/type-aliases/ValidationMode); \} \| \{ `_tag`: `"Rejected"`; `error`: [`FetcherError`](../../errors/classes/FetcherError); `terminalOnError`: `boolean`; \}

Defined in: [packages/http/src/preflight.ts:120](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L120)

**`Internal`**

Result of [runPreflight](../functions/runPreflight): a request ready to send, or why it must not be.

## Union Members

### Type Literal

\{ `_tag`: `"Ready"`; `bodyType`: [`BodyType`](../../options/type-aliases/BodyType); `clientSpan`: `boolean`; `future`: [`ResolvedFuture`](../../options/type-aliases/ResolvedFuture); `idempotencyKey`: `string` \| `undefined`; `numbers`: [`NumericOptions`](../../options/type-aliases/NumericOptions); `originEntries`: [`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders); `responseType`: [`ResponseType`](../../types/type-aliases/ResponseType); `retryJitter`: [`FetcherOptions`](../../types/interfaces/FetcherOptions)\[`"retryJitter"`\]; `target`: [`RequestTarget`](../../url/interfaces/RequestTarget); `validationErrors`: [`ValidationMode`](../../options/type-aliases/ValidationMode); \}

#### \_tag

> `readonly` **\_tag**: `"Ready"`

#### bodyType

> `readonly` **bodyType**: [`BodyType`](../../options/type-aliases/BodyType)

How the body is sent, read once from `bodyType`.

#### clientSpan

> `readonly` **clientSpan**: `boolean`

Whether Effect's own client span is made, read once from `tracing`.

#### future

> `readonly` **future**: [`ResolvedFuture`](../../options/type-aliases/ResolvedFuture)

The 4.0 opt-ins, each read once from `future`.

#### idempotencyKey

> `readonly` **idempotencyKey**: `string` \| `undefined`

The call's `Idempotency-Key`, made for this run, when the option is set.

#### numbers

> `readonly` **numbers**: [`NumericOptions`](../../options/type-aliases/NumericOptions)

The numeric options (`retries`, `deadline`, `timeout`, ...), each read
once and validated here; execution uses these, not `options`, so what
runs is what pre-flight checked.

#### originEntries

> `readonly` **originEntries**: [`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders)

#### responseType

> `readonly` **responseType**: [`ResponseType`](../../types/type-aliases/ResponseType)

How a `2xx` body is read, read once from `responseType`.

#### retryJitter

> `readonly` **retryJitter**: [`FetcherOptions`](../../types/interfaces/FetcherOptions)\[`"retryJitter"`\]

`retryJitter`, read once and validated here, like numbers;
`undefined` when unset.

#### target

> `readonly` **target**: [`RequestTarget`](../../url/interfaces/RequestTarget)

#### validationErrors

> `readonly` **validationErrors**: [`ValidationMode`](../../options/type-aliases/ValidationMode)

How the schema reports a rejected body, read once from `validation`.

***

### Type Literal

\{ `_tag`: `"Rejected"`; `error`: [`FetcherError`](../../errors/classes/FetcherError); `terminalOnError`: `boolean`; \}

#### \_tag

> `readonly` **\_tag**: `"Rejected"`

#### error

> `readonly` **error**: [`FetcherError`](../../errors/classes/FetcherError)

#### terminalOnError

> `readonly` **terminalOnError**: `boolean`

Whether `future.terminalOnError` is on, so `onError` runs as a hook for
the rejection. `false` when `future` itself is invalid.
