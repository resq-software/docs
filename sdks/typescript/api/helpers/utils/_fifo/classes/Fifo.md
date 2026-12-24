# Class: Fifo\<T\>

Defined in: [packages/helpers/src/utils/\_fifo.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/_fifo.ts#L48)

**`Internal`**

A first-in, first-out buffer whose [Fifo.take](#take) is O(1) amortized.

`Array#shift` re-indexes every remaining element, so draining `n` items with it
costs O(n²) on engines that cannot shift in place: on Node 26, releasing 200,000
`Semaphore` waiters that way took about 12 s. This buffer reads from a head index
instead, clears each taken slot so the item can be collected, and compacts only
when the consumed prefix is both at least MIN\_COMPACT\_HEAD long and at
least half the array, which keeps the copying linear overall.

`undefined` is reserved as the "empty" result of [Fifo.take](#take), so do not
store it as an item.

## Type Parameters

### T

`T`

The item type. Must not include `undefined`.

## Constructors

### Constructor

> **new Fifo**\<`T`\>(): `Fifo`\<`T`\>

#### Returns

`Fifo`\<`T`\>

## Accessors

### capacity

#### Get Signature

> **get** **capacity**(): `number`

Defined in: [packages/helpers/src/utils/\_fifo.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/_fifo.ts#L62)

Length of the backing array: the waiting items plus taken slots that have
not been compacted away yet. Exposed so tests can pin when compaction runs.

##### Returns

`number`

***

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [packages/helpers/src/utils/\_fifo.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/_fifo.ts#L54)

Number of items waiting to be taken.

##### Returns

`number`

## Methods

### clear()

> **clear**(): `void`

Defined in: [packages/helpers/src/utils/\_fifo.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/_fifo.ts#L98)

Drop every waiting item.

#### Returns

`void`

***

### push()

> **push**(`item`): `void`

Defined in: [packages/helpers/src/utils/\_fifo.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/_fifo.ts#L71)

Append an item at the back.

#### Parameters

##### item

`T`

The item to enqueue.

#### Returns

`void`

***

### take()

> **take**(): `T` \| `undefined`

Defined in: [packages/helpers/src/utils/\_fifo.ts:80](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/_fifo.ts#L80)

Remove and return the oldest item.

#### Returns

`T` \| `undefined`

The oldest item, or `undefined` when the buffer is empty.
