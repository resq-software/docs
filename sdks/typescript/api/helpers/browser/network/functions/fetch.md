# Function: fetch()

> **fetch**(`input`, `init?`): `Promise`\<`Response`\>

Defined in: [packages/helpers/src/browser/network.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/network.ts#L44)

**`Internal`**

Just a wrapper around `window.fetch` that sets the `referrerPolicy` to `strict-origin-when-cross-origin`.

Performs a network request (side effect). `init` is spread after the default
`referrerPolicy`, so a caller-supplied `init.signal` is forwarded and native
cancellation is honoured — but a caller-supplied `referrerPolicy` also
overrides the secure default. Failure surfaces as a rejected promise, exactly
as `window.fetch` rejects.

## Parameters

### input

`RequestInfo` \| `URL`

A Request object or string containing the URL to fetch

### init?

`RequestInit`

Optional request initialization options

## Returns

`Promise`\<`Response`\>

Promise that resolves to the Response object
