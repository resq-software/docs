# Function: createPriorityLevelQueue()

> **createPriorityLevelQueue**(): [`PriorityQueue`](../classes/PriorityQueue)\<[`PriorityRequestItem`](../interfaces/PriorityRequestItem)\>

Defined in: [priority-queue.ts:493](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L493)

Creates a priority queue of [PriorityRequestItem](../interfaces/PriorityRequestItem)s ordered by
`priority` level (lower number = higher priority), breaking ties by earliest
`deadline`.

## Returns

[`PriorityQueue`](../classes/PriorityQueue)\<[`PriorityRequestItem`](../interfaces/PriorityRequestItem)\>

A priority-then-deadline ordered priority queue.
