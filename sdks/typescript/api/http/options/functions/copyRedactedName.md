# Function: copyRedactedName()

> **copyRedactedName**(`entry`): \{ `name`: `string` \| `RegExp`; `ok`: `true`; \} \| \{ `ok`: `false`; `unreadable`: `boolean`; \}

Defined in: [packages/http/src/options.ts:516](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L516)

**`Internal`**

One `redactedQueryParams` entry as the fetcher keeps it: a name as given, or a
new `RegExp` made from a `RegExp`'s own source and flags. Matching (Effect's
`isRedactedName` calls `name.search(pattern)`) then cannot throw while a URL
is redacted, whatever the caller passed: a `Proxy` around a `RegExp`, an
object that only inherits from `RegExp.prototype`, or a `RegExp` whose `exec`
was replaced. `new RegExp` copies a real one from its internal slots and
throws for the others, so they are refused (`unreadable`), as a revoked
`Proxy` is, whose `instanceof` check throws.

## Parameters

### entry

`unknown`

## Returns

\{ `name`: `string` \| `RegExp`; `ok`: `true`; \} \| \{ `ok`: `false`; `unreadable`: `boolean`; \}
