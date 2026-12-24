# Function: runPreflight()

> **runPreflight**(`input`, `options`, `params`, `redactedQueryNames`, `readAll`): [`Preflight`](../type-aliases/Preflight)

Defined in: [packages/http/src/preflight.ts:210](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L210)

**`Internal`**

Validates the options, builds and resolves the request URL, and applies the
host lists, all before any I/O.

## Parameters

### input

`string`

### options

[`PreflightOptions`](../type-aliases/PreflightOptions)

The run's options, as `readOnce` (options.ts) wraps them: each read
  once, so what pre-flight checks is what the run uses.

### params

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \} \| `undefined`

### redactedQueryNames

readonly (`string` \| `RegExp`)[]

Names to redact in a rejection's URL and message
  (see [currentQueryRedactionNames](./currentQueryRedactionNames)).

### readAll

() =&gt; `void`

Reads every option not read yet; called once every option
  check has passed, before a `baseUrl` function is called, so a function that
  changes the options affects the next run, not this one.

## Returns

[`Preflight`](../type-aliases/Preflight)
