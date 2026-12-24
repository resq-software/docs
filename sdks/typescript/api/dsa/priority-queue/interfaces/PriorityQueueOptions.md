# Interface: PriorityQueueOptions\<T\>

Defined in: [priority-queue.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L44)

Options for priority-queue configuration.

## Type Parameters

### T

`T`

## Properties

### compareFn?

> `optional` **compareFn?**: [`CompareFn`](../type-aliases/CompareFn)\<`T`\>

Defined in: [priority-queue.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L46)

Custom comparison function (default: min-heap with numeric comparison)

***

### initialCapacity?

> `optional` **initialCapacity?**: `number`

Defined in: [priority-queue.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L48)

Initial capacity for the underlying array
