# Class: Trie\<T\>

Defined in: [trie.ts:156](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L156)

Trie (Prefix Tree) for efficient prefix-based autocomplete

Time Complexity:
- insert: O(k) where k is word length
- search: O(k) for exact match
- startsWith: O(k + m) where m is number of results
- delete: O(k)

Space Complexity: O(ALPHABET_SIZE * k * n) where n is number of words

## Example

```ts
const trie = new Trie<{ id: string }>();
trie.insert('hello', { id: '1' });
const results = trie.searchByPrefix('hel');
```

## Type Parameters

### T

`T`

Type of data stored with each word

## Constructors

### Constructor

> **new Trie**\<`T`\>(`options?`): `Trie`\<`T`\>

Defined in: [trie.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L168)

Creates a new Trie instance.

#### Parameters

##### options?

Configuration options.

###### caseInsensitive?

`boolean` = `...`

###### maxResults?

`number` = `...`

#### Returns

`Trie`\<`T`\>

#### Throws

If options validation fails.

## Accessors

### length

#### Get Signature

> **get** **length**(): `number`

Defined in: [trie.ts:325](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L325)

Returns the number of words in the Trie.

##### Returns

`number`

## Methods

### clear()

> **clear**(): `void`

Defined in: [trie.ts:332](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L332)

Clears all words from the Trie.

#### Returns

`void`

***

### delete()

> **delete**(`word`): `boolean`

Defined in: [trie.ts:316](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L316)

Deletes a word from the Trie, pruning now-empty nodes.

#### Parameters

##### word

`string`

#### Returns

`boolean`

`true` if the word existed and was deleted.

***

### getAllWords()

> **getAllWords**(): `object`[]

Defined in: [trie.ts:340](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L340)

Gets every word in the Trie with its associated data, unordered.

#### Returns

`object`[]

***

### has()

> **has**(`word`): `boolean`

Defined in: [trie.ts:259](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L259)

Checks whether an exact word exists in the Trie.

#### Parameters

##### word

`string`

#### Returns

`boolean`

***

### insert()

> **insert**(`word`, `data`): `this`

Defined in: [trie.ts:204](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L204)

Inserts a word with associated data into the Trie. Invalid (empty) words
are silently ignored rather than throwing.

Re-inserting an existing word replaces its stored data but does **not**
change `length` or any prefix score: only a new word increments the
frequencies along its path, mirroring [Trie.delete](#delete), which decrements
them once. `null` is a valid payload when `T` includes it; the word is
still counted, found by [Trie.has](#has), and listed by
[Trie.getAllWords](#getallwords) / [Trie.searchByPrefix](#searchbyprefix) (note
[Trie.search](#search) returns `null` both for absent words and `null` data,
so use `has` to tell them apart).

#### Parameters

##### word

`string`

##### data

`T`

#### Returns

`this`

This Trie instance, for chaining.

***

### insertMany()

> **insertMany**(`entries`): `this`

Defined in: [trie.ts:239](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L239)

Bulk-inserts multiple `[word, data]` entries.

#### Parameters

##### entries

\[`string`, `T`\][]

#### Returns

`this`

This Trie instance, for chaining.

***

### search()

> **search**(`word`): `T` \| `null`

Defined in: [trie.ts:251](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L251)

Searches for an exact word match.

#### Parameters

##### word

`string`

#### Returns

`T` \| `null`

The associated data, or `null` if the word is not present.

***

### searchByPrefix()

> **searchByPrefix**(`prefix`, `limit?`): [`TrieSearchResult`](../interfaces/TrieSearchResult)\<`T`\>[]

Defined in: [trie.ts:286](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L286)

Finds all words starting with the given prefix, ranked by frequency.

Cost: `O(S log limit)` time, where `S` is the number of nodes in the
prefix's subtree. The top `limit` results are kept in a bounded heap
(`O(limit)` result storage) rather than sorting every match; the
traversal itself is iterative, with an explicit stack bounded by the
subtree's branching (not by call-stack depth), so deep keys are safe. Ties keep traversal
order, identical to a stable full sort.

#### Parameters

##### prefix

`string`

The prefix to search for.

##### limit?

`number`

Maximum number of results. Defaults to the `maxResults`
  constructor option.

#### Returns

[`TrieSearchResult`](../interfaces/TrieSearchResult)\<`T`\>[]

Search results sorted by descending relevance score.

***

### startsWith()

> **startsWith**(`prefix`): `boolean`

Defined in: [trie.ts:267](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/trie.ts#L267)

Checks whether any stored word starts with the given prefix.

#### Parameters

##### prefix

`string`

#### Returns

`boolean`
