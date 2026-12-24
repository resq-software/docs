# Function: redirectModeFor()

> **redirectModeFor**(`originEntries`, `hostLists`, `idempotencyKey?`, `checked?`): [`RedirectMode`](../../redirect/type-aliases/RedirectMode)

Defined in: [packages/http/src/redirect-policy.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L65)

**`Internal`**

Chooses how redirects are handled. Origin-scoped headers, host lists and an
idempotency key need every hop checked, which only works where a manual
redirect exposes its target: outside browsers and workers. In a page, a request
with origin headers refuses redirects; one with only host lists or a key keeps
the browser's own following (a key is not a credential, so it may go with
every hop there). Under `future.checkedRedirects` (`checked`) every request
outside a page is followed here, so `maxRedirects` and the hop checks always
apply there.

## Parameters

### originEntries

[`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders)

### hostLists

`boolean`

### idempotencyKey?

`boolean` = `false`

### checked?

`boolean` = `false`

## Returns

[`RedirectMode`](../../redirect/type-aliases/RedirectMode)
