# Class: Queue\<T\>

Defined in: [queue.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L42)

A generic FIFO (First In, First Out) queue data structure.
Implements queue operations using a linked list for efficient O(1) enqueue and dequeue.

## Type Parameters

### T

`T`

The type of elements stored in the queue.

## Constructors

### Constructor

> **new Queue**\<`T`\>(): `Queue`\<`T`\>

#### Returns

`Queue`\<`T`\>

## Methods

### dequeue()

> **dequeue**(): `T` \| `null`

Defined in: [queue.ts:83](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L83)

Remove and return the item at the front of the queue. O(1).

#### Returns

`T` \| `null`

The dequeued value, or `null` if the queue is empty.

***

### enqueue()

> **enqueue**(`item`): `void`

Defined in: [queue.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L62)

Append an item to the back of the queue. O(1).

#### Parameters

##### item

`T`

Value to store. The queue does not copy or freeze it.

#### Returns

`void`

***

### getSize()

> **getSize**(): `number`

Defined in: [queue.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L48)

#### Returns

`number`

The number of items currently in the queue.

***

### isEmpty()

> **isEmpty**(): `boolean`

Defined in: [queue.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L53)

#### Returns

`boolean`

`true` if the queue contains no items.
