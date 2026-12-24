# Function: compileOriginHeaders()

> **compileOriginHeaders**(`originHeaders`): \{ `entries`: [`CompiledOriginHeaders`](../type-aliases/CompiledOriginHeaders); `ok`: `true`; \} \| \{ `key`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/url.ts:423](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L423)

Validates and normalises [OriginHeaders](../type-aliases/OriginHeaders).

## Parameters

### originHeaders

`Readonly`\<`Record`\<`string`, `Readonly`\<`Record`\<`string`, `string`\>\>\>\> \| `undefined`

## Returns

\{ `entries`: [`CompiledOriginHeaders`](../type-aliases/CompiledOriginHeaders); `ok`: `true`; \} \| \{ `key`: `string`; `ok`: `false`; \}

The compiled entries, or the first invalid key. Keys are not secret;
  header values are never reported.
