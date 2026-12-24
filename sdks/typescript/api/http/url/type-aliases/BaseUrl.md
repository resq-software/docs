# Type Alias: BaseUrl

> **BaseUrl** = `string` \| (() =&gt; `string` \| `undefined`)

Defined in: [packages/http/src/url.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L60)

Where relative request paths are resolved: an absolute `http(s)` URL, or a
function evaluated each time a request runs (never when the effect is built).

- A string, or a function's string result, is used as given (trailing slashes
  removed). `""` keeps relative paths relative, even on the server.
- A function returning `undefined` falls back to the default resolution: no
  prefix in a browser; otherwise `VITE_SITE_URL`, then `SITE_URL`, then
  `http://localhost:5173`.

Anything else, such as a value without an `http://` or `https://` scheme, fails
the request before it is sent.
