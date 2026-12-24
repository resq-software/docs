# Type Alias: HostPattern

> **HostPattern** = `Lowercase`\<`string`\> \| `` `*.${string}` ``

Defined in: [packages/http/src/url.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L45)

A host-matching pattern for the SSRF allow/block lists
(`FetcherOptions.allowedHosts`, `FetcherOptions.blockedHosts`).

Either an exact hostname (`"api.example.com"`) or a wildcard-subdomain
pattern (`` `*.example.com` ``).

The two members document the supported shapes, but this is **not** a
compile-time SSRF guarantee: `Lowercase<string>` evaluates to `string`, so
the union widens to `string` and does not reject uppercase or otherwise
malformed literals at the type level. Case-insensitive matching and host
normalization are enforced at **runtime** (both the pattern and the request
host are lowercased before comparing), so an entry like `"API.example.com"`
still matches correctly.
