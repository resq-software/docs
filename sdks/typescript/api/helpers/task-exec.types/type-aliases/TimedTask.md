# Type Alias: TimedTask

> **TimedTask** = `object`

Defined in: [packages/helpers/src/task-exec.types.ts:31](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/task-exec.types.ts#L31)

A unit of deferred work tracked by TaskExec.

Tasks are ordered by `execTime` (a Unix epoch millisecond) — the
earliest-due task is always at the head of the priority queue.

## Properties

### execTime

> **execTime**: `number`

Defined in: [packages/helpers/src/task-exec.types.ts:35](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/task-exec.types.ts#L35)

Earliest time (epoch ms) at which `func` should run.

***

### func

> **func**: () =&gt; `unknown`

Defined in: [packages/helpers/src/task-exec.types.ts:33](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/task-exec.types.ts#L33)

Callback to invoke when the task fires. Invoked with no arguments; return value is ignored.

#### Returns

`unknown`
