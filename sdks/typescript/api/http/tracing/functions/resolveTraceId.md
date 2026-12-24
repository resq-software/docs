# Function: resolveTraceId()

> **resolveTraceId**(`responseHeaders?`): `Effect`\<`string` \| `undefined`\>

Defined in: [packages/http/src/tracing.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/tracing.ts#L52)

**`Internal`**

The trace ID to put on an error: the upstream `traceparent`'s when the
response carried one, otherwise the active span's.

## Parameters

### responseHeaders?

`Headers`

Headers of the response, when one arrived.

## Returns

`Effect`\<`string` \| `undefined`\>
