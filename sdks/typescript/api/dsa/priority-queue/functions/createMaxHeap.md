# Function: createMaxHeap()

> **createMaxHeap**\<`T`\>(...`args`): [`PriorityQueue`](../classes/PriorityQueue)\<`T`\>

Defined in: [priority-queue.ts:515](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L515)

Creates a max-heap priority queue (highest value = highest priority).

For Comparable elements the ordering is derived automatically. For
non-comparable elements a `compareFn` is required (min-ordering semantics);
it is wrapped so the largest element sits at the head.

## Type Parameters

### T

`T`

## Parameters

### args

...[`PQArgs`](../type-aliases/PQArgs)\<`T`\>

## Returns

[`PriorityQueue`](../classes/PriorityQueue)\<`T`\>

Max-heap priority queue
