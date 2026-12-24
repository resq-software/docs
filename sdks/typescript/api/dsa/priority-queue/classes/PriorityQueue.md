# Class: PriorityQueue\<T\>

Defined in: [priority-queue.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L126)

Priority queue implemented as a binary heap.

By default this is a min-heap where the smallest element has highest
priority. Supply a custom `compareFn` for a max-heap or bespoke ordering.

Time Complexity:
- enqueue (insert): O(log n)
- dequeue (extractMin/Max): O(log n)
- peek: O(1)
- contains: O(n)
- updatePriority: O(n + log n)

Space Complexity: O(n)

## Example

```ts
// Min-heap by deadline
const requestQueue = new PriorityQueue<Request>({
  compareFn: (a, b) => a.deadline.getTime() - b.deadline.getTime()
});

requestQueue.enqueue({ id: '1', deadline: new Date('2025-01-15') });
requestQueue.enqueue({ id: '2', deadline: new Date('2025-01-10') });

const mostUrgent = requestQueue.dequeue();
// Returns request with deadline 2025-01-10
```

## Type Parameters

### T

`T`

Type of elements in the queue

## Constructors

### Constructor

> **new PriorityQueue**\<`T`\>(...`args`): `PriorityQueue`\<`T`\>

Defined in: [priority-queue.ts:137](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L137)

Creates a new priority queue.

#### Parameters

##### args

...[`PQArgs`](../type-aliases/PQArgs)\<`T`\>

#### Returns

`PriorityQueue`\<`T`\>

#### Throws

If options validation fails.

## Accessors

### isEmpty

#### Get Signature

> **get** **isEmpty**(): `boolean`

Defined in: [priority-queue.ts:175](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L175)

Whether the queue currently holds no elements.

##### Returns

`boolean`

***

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [priority-queue.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L168)

Returns the number of elements in the queue.

##### Returns

`number`

## Methods

### clear()

> **clear**(): `void`

Defined in: [priority-queue.ts:325](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L325)

Removes all elements from the queue.

#### Returns

`void`

***

### contains()

> **contains**(`element`, `equalsFn?`): `boolean`

Defined in: [priority-queue.ts:279](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L279)

Checks whether an element exists in the queue. Linear scan, `O(n)`.

#### Parameters

##### element

`T`

Element to find.

##### equalsFn?

(`a`, `b`) =&gt; `boolean`

Equality predicate. Defaults to strict `===`.

#### Returns

`boolean`

`true` if a matching element exists.

***

### dequeue()

> **dequeue**(): `T` \| `undefined`

Defined in: [priority-queue.ts:210](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L210)

Removes and returns the highest-priority element.

#### Returns

`T` \| `undefined`

The highest-priority element, or `undefined` if the queue is
  empty.

***

### drain()

> **drain**(): `T`[]

Defined in: [priority-queue.ts:289](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L289)

Removes and returns all elements in priority order, emptying the queue.

#### Returns

`T`[]

The elements in priority order.

***

### enqueue()

> **enqueue**(`element`): `this`

Defined in: [priority-queue.ts:185](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L185)

Adds an element to the queue, restoring the heap invariant.

#### Parameters

##### element

`T`

Element to add.

#### Returns

`this`

This queue, for chaining.

***

### enqueueAll()

> **enqueueAll**(`elements`): `this`

Defined in: [priority-queue.ts:197](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L197)

Adds multiple elements to the queue.

#### Parameters

##### elements

`T`[]

Elements to add.

#### Returns

`this`

This queue, for chaining.

***

### getStats()

> **getStats**(): [`PriorityQueueStats`](../interfaces/PriorityQueueStats)

Defined in: [priority-queue.ts:334](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L334)

Snapshot of queue statistics (size, capacity, emptiness).

#### Returns

[`PriorityQueueStats`](../interfaces/PriorityQueueStats)

The current [PriorityQueueStats](../interfaces/PriorityQueueStats).

***

### peek()

> **peek**(): `T` \| `undefined`

Defined in: [priority-queue.ts:232](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L232)

Returns the highest-priority element without removing it.

#### Returns

`T` \| `undefined`

The highest-priority element, or `undefined` if the queue is
  empty.

***

### remove()

> **remove**(`element`, `equalsFn?`): `boolean`

Defined in: [priority-queue.ts:243](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L243)

Removes a specific element from the queue, wherever it sits in the heap.

#### Parameters

##### element

`T`

Element to remove.

##### equalsFn?

(`a`, `b`) =&gt; `boolean`

Equality predicate. Defaults to strict `===`.

#### Returns

`boolean`

`true` if the element was found and removed.

***

### toArray()

> **toArray**(): `T`[]

Defined in: [priority-queue.ts:308](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L308)

Returns a shallow copy of the elements without draining the queue.

The order reflects internal heap layout and is **not** priority order —
use [PriorityQueue.toSortedArray](#tosortedarray) when order matters.

#### Returns

`T`[]

A copy of the internal array.

***

### toSortedArray()

> **toSortedArray**(): `T`[]

Defined in: [priority-queue.ts:317](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L317)

Returns the elements in priority order without modifying the queue.

#### Returns

`T`[]

The elements in priority order.

***

### updatePriority()

> **updatePriority**(`oldElement`, `newElement`, `equalsFn?`): `boolean`

Defined in: [priority-queue.ts:264](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L264)

Updates an element's priority by removing it and re-inserting its
replacement.

#### Parameters

##### oldElement

`T`

Element to replace.

##### newElement

`T`

New element carrying the updated priority.

##### equalsFn?

(`a`, `b`) =&gt; `boolean`

Equality predicate used to locate `oldElement`.

#### Returns

`boolean`

`true` if the old element was found and updated.

***

### from()

> `static` **from**\<`T`\>(`elements`, ...`args`): `PriorityQueue`\<`T`\>

Defined in: [priority-queue.ts:350](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L350)

Creates a new priority queue pre-loaded with the given elements.

#### Type Parameters

##### T

`T`

#### Parameters

##### elements

`T`[]

Initial elements.

##### args

...[`PQArgs`](../type-aliases/PQArgs)\<`T`\>

Queue options (a `compareFn` is required for non-comparable
  element types; see [PQArgs](../type-aliases/PQArgs)).

#### Returns

`PriorityQueue`\<`T`\>

A new priority queue containing `elements`.
