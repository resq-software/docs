# Function: signalToPromise()

> **signalToPromise**(`signal`): `object`

Defined in: [packages/helpers/src/utils/manual-promise.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/manual-promise.ts#L117)

Bridge an AbortSignal to a promise that resolves when the signal
aborts. Returns the `promise` plus a `dispose` callback that detaches the
internal listener — always call `dispose` (e.g. in a `finally`) to avoid
leaking a listener on a long-lived signal.

If the signal is already aborted, the promise is already resolved and
`dispose` is a no-op.

## Parameters

### signal

`AbortSignal`

## Returns

`object`

### dispose

> **dispose**: () =&gt; `void`

#### Returns

`void`

### promise

> **promise**: `Promise`\<`void`\>

## Example

```ts
const { promise, dispose } = signalToPromise(controller.signal);
try {
  await Promise.race([work(), promise]);
} finally {
  dispose();
}
```
