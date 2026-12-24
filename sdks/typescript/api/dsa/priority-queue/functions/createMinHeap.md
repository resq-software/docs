# Function: createMinHeap()

> **createMinHeap**\<`T`\>(...`args`): [`PriorityQueue`](../classes/PriorityQueue)\<`T`\>

Defined in: [priority-queue.ts:537](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L537)

Creates a min-heap priority queue (lowest value = highest priority).

For Comparable elements no options are required; for non-comparable
elements a `compareFn` is required (see [PQArgs](../type-aliases/PQArgs)).

## Type Parameters

### T

`T`

## Parameters

### args

...[`PQArgs`](../type-aliases/PQArgs)\<`T`\>

## Returns

[`PriorityQueue`](../classes/PriorityQueue)\<`T`\>

Min-heap priority queue
