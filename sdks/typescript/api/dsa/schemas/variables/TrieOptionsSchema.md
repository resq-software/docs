# Variable: TrieOptionsSchema

> `const` **TrieOptionsSchema**: `Struct`\<\{ `caseInsensitive`: `optional`\<`Boolean`\>; `maxResults`: `optional`\<`Int`\>; \}\>

Defined in: [schemas.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L37)

Construction options for Trie.

- `caseInsensitive` — fold case during insert and lookup.
- `maxResults`      — cap returned matches (positive integer).
