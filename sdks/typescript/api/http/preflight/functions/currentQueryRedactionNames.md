# Function: currentQueryRedactionNames()

> **currentQueryRedactionNames**(`perCall`, `client?`): `Effect`\<readonly (`string` \| `RegExp`)[]\>

Defined in: [packages/http/src/preflight.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L186)

**`Internal`**

The query-parameter names one call redacts wherever it reports a URL: the
fiber's `UrlParams.CurrentRedactedNames` (which `createHttpRedactionLayer`
extends), the package defaults, a `makeFetcher` client's `redactedQueryParams`
and the call's own.

Read once per run, before pre-flight, and handed to both pre-flight and
execution, so rejections, attempt errors, transport messages and span
attributes all redact with the same list.

## Parameters

### perCall

readonly (`string` \| `RegExp`)[] \| `undefined`

### client?

[`ClientPolicy`](../../options/interfaces/ClientPolicy) \| `undefined` = `undefined`

## Returns

`Effect`\<readonly (`string` \| `RegExp`)[]\>
