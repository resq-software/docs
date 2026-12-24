# Type Alias: PQArgs\<T\>

> **PQArgs**\<`T`\> = \[`T`\] *extends* \[`Comparable`\] ? \[`options?`: [`PQOptions`](./PQOptions)\<`T`\>\] : \[`options`: [`PQOptions`](./PQOptions)\<`T`\>\]

Defined in: [priority-queue.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L75)

Constructor/factory argument tuple derived from [PQOptions](./PQOptions). The tuple
makes the options argument optional for Comparable elements but
required for non-comparable ones, so `new PriorityQueue<Task>()` (object
element, no comparator) is a compile error while `new PriorityQueue<number>()`
keeps working.

## Type Parameters

### T

`T`
