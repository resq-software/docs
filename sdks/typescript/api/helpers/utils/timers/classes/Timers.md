# Class: Timers

Defined in: [packages/helpers/src/utils/timers.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L53)

A utility class for managing timeouts, intervals, and animation frames with context-based organization and automatic cleanup.
Helps prevent memory leaks by organizing timers into named contexts that can be cleared together.

Browser-only: schedules through `window.setTimeout` / `window.setInterval` /
`window.requestAnimationFrame`, so it requires a `window` global. Each schedule
call mutates the instance's internal per-context registries; [dispose](#dispose) and
[disposeAll](#disposeall) cancel and forget them.

## Example

```ts
const timers = new Timers()

// Set timers with context organization
timers.setTimeout('ui', () => console.log('Auto save'), 5000)
timers.setInterval('ui', () => console.log('Refresh'), 1000)
timers.requestAnimationFrame('ui', () => console.log('Render'))

// Clear all timers for a context
timers.dispose('ui')

// Or get context-bound functions
const uiTimers = timers.forContext('ui')
uiTimers.setTimeout(() => console.log('Contextual timeout'), 1000)
```

## Constructors

### Constructor

> **new Timers**(): `Timers`

Defined in: [packages/helpers/src/utils/timers.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L67)

Creates a new Timers instance with bound methods for safe callback usage.

#### Returns

`Timers`

#### Example

```ts
const timers = new Timers()
// Methods are pre-bound, safe to use as callbacks
element.addEventListener('click', timers.dispose)
```

## Methods

### dispose()

> **dispose**(`contextId`): `void`

Defined in: [packages/helpers/src/utils/timers.ts:189](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L189)

Disposes of all timers associated with the specified context.
Clears all timeouts, intervals, and animation frames for the given context ID.

#### Parameters

##### contextId

`string`

The context identifier whose timers should be cleared.

#### Returns

`void`

#### Example

```ts
const timers = new Timers()
timers.setTimeout('ui', () => console.log('timeout'), 1000)
timers.setInterval('ui', () => console.log('interval'), 500)

// Clear all 'ui' context timers
timers.dispose('ui')
```

***

### disposeAll()

> **disposeAll**(): `void`

Defined in: [packages/helpers/src/utils/timers.ts:217](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L217)

Disposes of all timers across all contexts.
Clears every timeout, interval, and animation frame managed by this instance.

Visits every context present in any of the timeout, interval, or animation
frame registries, including contexts that registered only intervals or
animation frames.

#### Returns

`void`

#### Example

```ts
const timers = new Timers()
timers.setTimeout('ui', () => console.log('ui'), 1000)
timers.setTimeout('background', () => console.log('bg'), 2000)

// Clear everything
timers.disposeAll()
```

***

### forContext()

> **forContext**(`contextId`): `object`

Defined in: [packages/helpers/src/utils/timers.ts:248](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L248)

Returns an object with timer methods bound to a specific context.
Convenient for getting context-specific timer functions without repeatedly passing the contextId.

#### Parameters

##### contextId

`string`

The context identifier to bind the returned methods to.

#### Returns

`object`

An object with setTimeout, setInterval, requestAnimationFrame, and dispose methods bound to the context.

##### dispose

> **dispose**: () =&gt; `void`

###### Returns

`void`

##### requestAnimationFrame

> **requestAnimationFrame**: (`callback`) =&gt; `number`

###### Parameters

###### callback

`FrameRequestCallback`

###### Returns

`number`

##### setInterval

> **setInterval**: (`handler`, `timeout?`, ...`args`) =&gt; `number`

###### Parameters

###### handler

`TimerHandler`

###### timeout?

`number`

###### args

...`unknown`[]

###### Returns

`number`

##### setTimeout

> **setTimeout**: (`handler`, `timeout?`, ...`args`) =&gt; `number`

###### Parameters

###### handler

`TimerHandler`

###### timeout?

`number`

###### args

...`unknown`[]

###### Returns

`number`

#### Example

```ts
const timers = new Timers()
const uiTimers = timers.forContext('ui')

// These are equivalent to calling timers.setTimeout('ui', ...)
uiTimers.setTimeout(() => console.log('timeout'), 1000)
uiTimers.setInterval(() => console.log('interval'), 500)
uiTimers.requestAnimationFrame(() => console.log('frame'))

// Dispose only this context
uiTimers.dispose()
```

***

### requestAnimationFrame()

> **requestAnimationFrame**(`contextId`, `callback`): `number`

Defined in: [packages/helpers/src/utils/timers.ts:149](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L149)

Requests an animation frame that will be tracked under the specified context.

#### Parameters

##### contextId

`string`

The context identifier to group this animation frame under.

##### callback

`FrameRequestCallback`

The function to execute on the next animation frame.

#### Returns

`number`

The request ID that can be used with cancelAnimationFrame.

#### Example

```ts
const timers = new Timers()
const id = timers.requestAnimationFrame('render', () => draw())
// Animation frame will be automatically cancelled when 'render' context is disposed
```

***

### setInterval()

> **setInterval**(`contextId`, `handler`, `timeout?`, ...`args`): `number`

Defined in: [packages/helpers/src/utils/timers.ts:125](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L125)

Creates an interval that will be tracked under the specified context.

#### Parameters

##### contextId

`string`

The context identifier to group this timer under.

##### handler

`TimerHandler`

The function to execute repeatedly.

##### timeout?

`number`

The delay in milliseconds between executions (default: 0).

##### args

...`unknown`[]

Additional arguments to pass to the handler.

#### Returns

`number`

The interval ID that can be used with clearInterval.

#### Example

```ts
const timers = new Timers()
const id = timers.setInterval('refresh', () => updateData(), 1000)
// Interval will be automatically cleared when 'refresh' context is disposed
```

***

### setTimeout()

> **setTimeout**(`contextId`, `handler`, `timeout?`, ...`args`): `number`

Defined in: [packages/helpers/src/utils/timers.ts:89](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/timers.ts#L89)

Creates a timeout that will be tracked under the specified context.

#### Parameters

##### contextId

`string`

The context identifier to group this timer under.

##### handler

`TimerHandler`

The function to execute when the timeout expires.

##### timeout?

`number`

The delay in milliseconds (default: 0).

##### args

...`unknown`[]

Additional arguments to pass to the handler.

#### Returns

`number`

The timer ID that can be used with clearTimeout.

#### Example

```ts
const timers = new Timers()
const id = timers.setTimeout('autosave', () => save(), 5000)
// Timer will be automatically cleared when 'autosave' context is disposed
```
