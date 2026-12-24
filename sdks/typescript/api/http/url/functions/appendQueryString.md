# Function: appendQueryString()

> **appendQueryString**(`url`, `queryString`): `string`

Defined in: [packages/http/src/url.ts:174](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L174)

Appends an already-serialised query string to `url`: before any fragment, and
joined with `&` when the URL already carries a query.

## Parameters

### url

`string`

Absolute or relative URL, optionally with a query and a fragment.

### queryString

`string`

Serialised `key=value` pairs without a leading `?`.

## Returns

`string`

The URL with the pairs added; `url` unchanged when `queryString` is empty.
