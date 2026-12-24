# Type Alias: RedirectMode

> **RedirectMode** = `"transport"` \| `"follow"` \| `"refuse"`

Defined in: [packages/http/src/redirect.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L59)

How one request treats redirects.

- `transport`: whatever the HttpClient does by default (`fetch` follows).
- `follow`: the transport does not follow; each hop is checked and followed
  here, up to the hop limit.
- `refuse`: the transport does not follow, and nothing else does. Used in
  browsers and workers, where a manual redirect hides its target.
