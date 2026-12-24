# Function: quickSearch()

> **quickSearch**(`text`, `pattern`, `caseInsensitive?`): `number`[]

Defined in: [rabin-karp.ts:598](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/rabin-karp.ts#L598)

Convenience wrapper around [RabinKarp.search](../classes/RabinKarp#search) for simple one-off
lookups that only need match positions.

## Parameters

### text

`string`

Text to search in.

### pattern

`string`

Pattern to find.

### caseInsensitive?

`boolean` = `true`

Whether to ignore case. Defaults to `true`.

## Returns

`number`[]

The starting indices of each match.
