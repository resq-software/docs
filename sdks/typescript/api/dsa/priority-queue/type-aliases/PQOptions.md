# Type Alias: PQOptions\<T\>

> **PQOptions**\<`T`\> = \[`T`\] *extends* \[`Comparable`\] ? [`PriorityQueueOptions`](../interfaces/PriorityQueueOptions)\<`T`\> : [`PriorityQueueOptions`](../interfaces/PriorityQueueOptions)\<`T`\> & `Required`\<`Pick`\<[`PriorityQueueOptions`](../interfaces/PriorityQueueOptions)\<`T`\>, `"compareFn"`\>\>

Defined in: [priority-queue.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L64)

Options refined by element type. For Comparable elements the default
numeric/lexicographic comparator is sound, so `compareFn` stays optional. For
every other element type (objects, tuples, unions, …) a `compareFn` is
**required** — otherwise the default comparator would stringify elements and
silently mis-order them, which is dangerous for a triage/dispatch queue.

## Type Parameters

### T

`T`
