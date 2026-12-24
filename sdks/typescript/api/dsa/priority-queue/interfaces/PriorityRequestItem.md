# Interface: PriorityRequestItem

Defined in: [priority-queue.ts:461](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L461)

A schedulable request with a deadline and priority level, used by the
queue factory helpers below.

## Properties

### deadline

> **deadline**: `Date`

Defined in: [priority-queue.ts:465](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L465)

Response deadline

***

### id

> **id**: `string`

Defined in: [priority-queue.ts:463](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L463)

Request ID

***

### metadata?

> `optional` **metadata?**: `Record`\<`string`, `unknown`\>

Defined in: [priority-queue.ts:471](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L471)

Additional metadata

***

### priority

> **priority**: `number`

Defined in: [priority-queue.ts:467](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L467)

Priority level (1 = highest)

***

### status

> **status**: `string`

Defined in: [priority-queue.ts:469](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L469)

Request status
