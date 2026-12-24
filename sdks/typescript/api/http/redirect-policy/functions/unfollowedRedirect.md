# Function: unfollowedRedirect()

> **unfollowedRedirect**(`response`, `mode`, `maxRedirects`, `hop?`): [`UnfollowedRedirect`](../interfaces/UnfollowedRedirect) \| `undefined`

Defined in: [packages/http/src/redirect-policy.ts:218](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L218)

**`Internal`**

Explains a redirect response that reached the fetcher unfollowed, when the
fetcher was responsible for following it: the hop limit was hit, the
`Location` was unusable, or the runtime hid the target.

## Parameters

### response

`HttpClientResponse`

### mode

[`RedirectMode`](../../redirect/type-aliases/RedirectMode)

### maxRedirects

`number`

### hop?

Under `future.checkedRedirects`, the call's target and options: a
  redirect left at the hop limit whose target a hop could not go to fails as
  `redirect-refused` (without a `location`) rather than `redirect-limit`.

#### options

[`PreflightOptions`](../../preflight/type-aliases/PreflightOptions)

#### target

[`RequestTarget`](../../url/interfaces/RequestTarget)

## Returns

[`UnfollowedRedirect`](../interfaces/UnfollowedRedirect) \| `undefined`

The failure message and its reason, or `undefined` when `response`
  is not such a redirect.
