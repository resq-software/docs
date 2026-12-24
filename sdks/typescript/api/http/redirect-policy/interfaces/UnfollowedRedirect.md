# Interface: UnfollowedRedirect

Defined in: [packages/http/src/redirect-policy.ts:281](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L281)

**`Internal`**

Why a redirect reached the fetcher unfollowed.

## Properties

### location?

> `readonly` `optional` **location?**: `string`

Defined in: [packages/http/src/redirect-policy.ts:291](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L291)

On `redirect-limit`, the absolute URL the redirect pointed at, not yet
redacted.

***

### message

> `readonly` **message**: `string`

Defined in: [packages/http/src/redirect-policy.ts:282](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L282)

***

### reason

> `readonly` **reason**: `"redirect-refused"` \| `"redirect-unfollowable"` \| `"redirect-invalid-location"` \| `"redirect-limit"`

Defined in: [packages/http/src/redirect-policy.ts:283](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L283)
