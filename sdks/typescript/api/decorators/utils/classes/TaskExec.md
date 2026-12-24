# Class: TaskExec

Defined in: [\_utils.ts:332](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L332)

A minimal timer-backed scheduler that fires queued tasks in due-time order,
keeping a single active `setTimeout` for the nearest pending task.

Pending tasks live in a binary min-heap ordered by `(execTime, insertion order)`,
so scheduling and firing are O(log n) each. Scheduling one task per cached entry
(as TTL memoization does) therefore stays near-linear overall.

## Constructors

### Constructor

> **new TaskExec**(`options?`): `TaskExec`

Defined in: [\_utils.ts:339](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L339)

#### Parameters

##### options?

[`TaskExecOptions`](../interfaces/TaskExecOptions) = `{}`

See [TaskExecOptions](../interfaces/TaskExecOptions).

#### Returns

`TaskExec`

## Methods

### exec()

> **exec**(`func`, `ttl`): `void`

Defined in: [\_utils.ts:356](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L356)

Schedule `func` to run after `ttl` milliseconds.

Effectful: reads the wall clock (`Date.now`), pushes onto the internal
min-heap, and arms a single `setTimeout` for the nearest due task
(rescheduling the shared timer). `ttl` is a relative delay in milliseconds
from the moment of the call, not an absolute timestamp. Tasks fire in
due-time order regardless of insertion order; ties fire in insertion order.

#### Parameters

##### func

(...`args`) =&gt; `unknown`

The callback to run once its delay elapses.

##### ttl

`number`

Delay before execution, in milliseconds from now.

#### Returns

`void`

#### Throws

When `ttl` is not a finite number.
