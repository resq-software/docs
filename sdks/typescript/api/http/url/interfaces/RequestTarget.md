# Interface: RequestTarget

Defined in: [packages/http/src/url.ts:77](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L77)

A request resolved once, before any I/O, so every check judges the same URL.

## Properties

### checkHosts

> `readonly` **checkHosts**: `boolean`

Defined in: [packages/http/src/url.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L98)

Whether the host allow/block lists apply. Always for an absolute input; for
a relative input only when it resolved off the trusted origin (for example
`//evil.com/x` in a browser).

***

### parsed

> `readonly` **parsed**: `URL`

Defined in: [packages/http/src/url.ts:87](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L87)

[url](#url) parsed as the HttpClient will parse it, or against a placeholder
origin when the transport could not resolve it either.

***

### trustedOrigin

> `readonly` **trustedOrigin**: `string` \| `undefined`

Defined in: [packages/http/src/url.ts:92](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L92)

Origin that relative paths resolve against: the base URL's origin, otherwise
the page origin in a browser, otherwise `undefined`.

***

### url

> `readonly` **url**: `string`

Defined in: [packages/http/src/url.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L82)

The request URL as built, fragment included: absolute, or still relative in
a browser where no base applies. Used for display and redaction.
