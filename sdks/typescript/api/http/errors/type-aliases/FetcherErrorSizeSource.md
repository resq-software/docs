# Type Alias: FetcherErrorSizeSource

> **FetcherErrorSizeSource** = `"content-length"` \| `"stream"`

Defined in: [packages/http/src/errors.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L55)

Where a `too-large` failure learned the body's size: its declared
`Content-Length` (the body was not read), or the bytes read when reading
stopped.
