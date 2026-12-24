# Variable: STATUS\_ERROR\_HEADERS

> `const` **STATUS\_ERROR\_HEADERS**: readonly \[`"cache-control"`, `"content-type"`, `"etag"`, `"last-modified"`, `"link"`, `"location"`, `"retry-after"`\]

Defined in: [packages/http/src/errors.ts:144](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L144)

The response headers a `status` failure keeps, by lowercase name: the
validators a conditional request needs, where the resource is, when to come
back, and how the body was typed. Any other header is dropped, so nothing such
as `set-cookie` or `www-authenticate` reaches an error.
