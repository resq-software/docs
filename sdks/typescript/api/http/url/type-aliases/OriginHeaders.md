# Type Alias: OriginHeaders

> **OriginHeaders** = `Readonly`\<`Record`\<`string`, `Readonly`\<`Record`\<`string`, `string`\>\>\>\>

Defined in: [packages/http/src/url.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L72)

Request headers attached only when the request's origin equals the key.

Keys are bare origins (`"https://app.example.com"`, optionally with a port and a
trailing `/`). They are compared as WHATWG origins, so scheme and host case,
IDN spelling and default ports are normalised, while a different scheme, port,
subdomain or a trailing-dot host never matches. A key with a path, query,
fragment or credentials fails the request before it is sent. Header values are
never included in error messages.
