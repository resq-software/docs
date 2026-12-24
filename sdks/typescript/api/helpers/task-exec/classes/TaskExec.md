# Class: TaskExec

Defined in: [packages/helpers/src/task-exec.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/task-exec.ts#L56)

Earliest-deadline-first task scheduler backed by a binary heap.

Add work via [\`exec(func, ttl)\`](#exec); the scheduler keeps a
single active `setTimeout` armed for the next-due task and re-arms
it after each fire. Tasks scheduled with shorter `ttl` than what is
currently armed pre-empt the current timer (the existing timer is
cleared and re-scheduled for the new earliest deadline).

Compared to manually calling `setTimeout` per task, this avoids
holding many concurrent timers and keeps wall-clock ordering
deterministic when many tasks queue at once.

## Example

```ts
const sched = new TaskExec();
sched.exec(() => flush(), 5_000);    // run in ~5s
sched.exec(() => log("now"), 0);     // runs immediately
sched.exec(() => report(), 60_000);  // run in ~60s
```

## See

[\`@resq-systems/types/order\`](https://www.npmjs.com/package/@resq-systems/types)
  — the heap's `compareFn` is a loose `(a, b) => number` subtraction
  comparator, which is what `@resq-systems/dsa`'s `CompareFn<T>` asks for and
  is deliberately left as is. If it ever needs to become a typed `Order<T>`,
  `fromCompare` is the sanctioned normalizer — it clamps any numeric result to
  `-1 | 0 | 1` and maps `NaN` to `0`.

## Constructors

### Constructor

> **new TaskExec**(): `TaskExec`

#### Returns

`TaskExec`

## Methods

### exec()

> **exec**(`func`, `ttl`): `void`

Defined in: [packages/helpers/src/task-exec.ts:81](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/task-exec.ts#L81)

Schedule a callback to run no sooner than `ttl` milliseconds from
now. Multiple tasks can be queued; each fires at its own deadline.

Mutates the internal heap and arms/re-arms a single `setTimeout`, so
this is an effectful call tied to the event loop and the clock.

#### Parameters

##### func

() =&gt; `unknown`

Callback to run; receives no arguments. Return value
  is ignored. A synchronous throw still bubbles out of the timer
  callback (per `setTimeout` semantics, so it surfaces as an uncaught
  exception), but the scheduler re-arms for the remaining queued tasks
  first, so one faulty task never strands the others, provided the host
  keeps running. With default Node exception handling the process exits
  before the next timer fires; install an `uncaughtException` handler if
  the remaining tasks must still run.

##### ttl

`number`

Delay in milliseconds. Pass `0` for "run on the next
  tick". Negative values are clamped to `0`.

#### Returns

`void`
