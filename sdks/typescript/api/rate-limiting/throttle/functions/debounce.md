# Function: debounce()

> **debounce**\<`T`\>(`func`, `wait`, `options?`): ((...`args`) =&gt; `void`) & `object`

Defined in: [throttle.ts:254](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L254)

Debounce a function so it executes only after `wait` ms have elapsed with no
further calls.

The returned wrapper is **stateful**: it closes over the pending call's
arguments and `this`, the last-call and last-invoke timestamps, plus a live
`setTimeout`. Reads the wall clock and (re)arms a timer on every call, so it
is effectful and non-deterministic. `func`'s return value is discarded — the
wrapper returns `void`. Each call replaces the pending arguments, so the
eventual invocation always receives the **latest** call's arguments.

- `leading: true` invokes `func` on the first call of a burst. Following
  lodash, that call is **not** replayed on the trailing edge: the trailing
  invocation happens only if the wrapper was called again during the wait
  (with that later call's arguments). A single call therefore invokes `func`
  exactly once, and `flush()` right after it does not invoke it again.
- `maxWait` is a hard ceiling: the pending call is invoked no later than
  `maxWait` ms after the first call that has not been invoked yet, even if
  calls keep arriving faster than `wait`. Such a forced invocation fires
  before `wait` ms of quiet and runs with the latest arguments. A `maxWait`
  smaller than `wait` shortens every deferral to that ceiling.
- `cancel()` drops the pending call without invoking `func`.
- `flush()` invokes the pending call immediately with its latest arguments
  and clears its timer; it is a no-op when nothing is pending (including
  right after a lone leading-edge invocation).

## Type Parameters

### T

`T` *extends* `AnyFunction`

## Parameters

### func

`T`

Function to debounce.

### wait

`number`

Quiet interval, in milliseconds, that must pass before firing.

### options?

Leading-edge behaviour and optional `maxWait` ceiling.

#### leading?

`boolean` = `...`

Whether to invoke on the leading edge of the debounce window.

#### maxWait?

`number` = `...`

Upper bound, in milliseconds, on how long invocation may be deferred.

## Returns

((...`args`) =&gt; `void`) & `object`

The debounced wrapper, with `cancel()` and `flush()` controls.

## Example

```ts
const search = debounce((query) => fetchSearchResults(query), 300);
search('a'); // Waiting...
search('ab'); // Waiting...
search('abc'); // Executes after 300ms of no calls
search.flush(); // ...or run the pending call right now
```
