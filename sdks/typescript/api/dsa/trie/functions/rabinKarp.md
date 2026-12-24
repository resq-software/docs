# Function: rabinKarp()

> **rabinKarp**(`text`, `pattern`): `number`[]

Defined in: [trie.ts:442](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L442)

Finds all occurrences of a pattern in text using the Rabin-Karp rolling hash
algorithm. Matching is exact and case-sensitive.

## Parameters

### text

`string`

The text to search in.

### pattern

`string`

The pattern to search for.

## Returns

`number`[]

The zero-based starting indices of every occurrence, in ascending
  order. Returns an empty array when `pattern` is empty or longer than
  `text` — the sentinel for "no matches".
