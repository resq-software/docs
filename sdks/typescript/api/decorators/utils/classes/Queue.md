# Class: Queue\<T\>

Defined in: [\_utils.ts:205](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L205)

A minimal linked-list FIFO queue with O(1) enqueue and dequeue.

## Type Parameters

### T

`T`

## Constructors

### Constructor

> **new Queue**\<`T`\>(): `Queue`\<`T`\>

#### Returns

`Queue`\<`T`\>

## Methods

### dequeue()

> **dequeue**(): `T` \| `null`

Defined in: [\_utils.ts:252](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L252)

Remove and return the item at the head of the queue.

Mutates the queue in place: unlinks the head node and decrements the size.
Signals emptiness by returning the sentinel `null` rather than throwing, so
a stored `null` value is indistinguishable from "empty" — do not enqueue
`null` if you rely on the return to detect drain.

#### Returns

`T` \| `null`

The dequeued item, or `null` when the queue is empty.

***

### enqueue()

> **enqueue**(`item`): `void`

Defined in: [\_utils.ts:228](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L228)

Append an item to the tail of the queue.

Mutates the queue in place: links a new node at the tail and increments the
size. Not idempotent — each call adds a distinct entry, duplicates included.

#### Parameters

##### item

`T`

The value to enqueue.

#### Returns

`void`

***

### getSize()

> **getSize**(): `number`

Defined in: [\_utils.ts:211](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L211)

Return the number of queued items.

#### Returns

`number`

***

### isEmpty()

> **isEmpty**(): `boolean`

Defined in: [\_utils.ts:216](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L216)

Return `true` when the queue holds no items.

#### Returns

`boolean`
