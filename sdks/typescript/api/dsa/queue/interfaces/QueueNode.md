# Interface: QueueNode\<T\>

Defined in: [queue.ts:29](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L29)

A cell in the queue's singly-linked chain. Exposed because [Queue](../classes/Queue)
fields reference it, but callers rarely construct one directly.

## Type Parameters

### T

`T`

## Properties

### next

> **next**: `QueueNode`\<`T`\> \| `null`

Defined in: [queue.ts:31](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L31)

The next node toward the back of the queue, or `null` at the tail.

***

### value

> **value**: `T`

Defined in: [queue.ts:33](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/queue.ts#L33)

The stored element, held by reference.
