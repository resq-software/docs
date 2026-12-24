# Function: createDeadlineQueue()

> **createDeadlineQueue**(): [`PriorityQueue`](../classes/PriorityQueue)\<[`PriorityRequestItem`](../interfaces/PriorityRequestItem)\>

Defined in: [priority-queue.ts:480](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L480)

Creates a priority queue of [PriorityRequestItem](../interfaces/PriorityRequestItem)s ordered purely by
`deadline`, so the soonest deadline is dequeued first.

## Returns

[`PriorityQueue`](../classes/PriorityQueue)\<[`PriorityRequestItem`](../interfaces/PriorityRequestItem)\>

A deadline-ordered priority queue.
