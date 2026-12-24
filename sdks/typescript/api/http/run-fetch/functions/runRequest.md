# Function: runRequest()

> **runRequest**\<`T`\>(`init`, `client`, `headWithoutData`): [`ResponseEffect`](../type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/run-fetch.ts:127](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/run-fetch.ts#L127)

**`Internal`**

The call `request()` and `requestResponse()` make: `init` is the options, and
holds the `url`, `method`, `params` and `body` too, read once each when the
call runs and checked before the options are. Its body is sent under 4.0's
rules. Anything but an options object it can read is refused, with the
client's defaults (its `onError` included) as the run's options.

## Type Parameters

### T

`T`

## Parameters

### init

`unknown`

### client

[`ClientDefaults`](../../defaults/interfaces/ClientDefaults) \| `undefined`

### headWithoutData

`boolean`

Resolve a `HEAD` call with no data, as
  `headResponse()` does (`requestResponse()`); otherwise its data is `null`,
  as `head()`'s is (`request()`).

## Returns

[`ResponseEffect`](../type-aliases/ResponseEffect)\<`T`\>
