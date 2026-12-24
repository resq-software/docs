# Function: readOnce()

> **readOnce**\<`O`\>(`options`): [`OptionsReadOnce`](../interfaces/OptionsReadOnce)\<`O`\>

Defined in: [packages/http/src/options.ts:125](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L125)

**`Internal`**

Wraps one run's options so each is read from the caller's object at most once.
Reads stay lazy, so pre-flight still stops at the first invalid option without
reading the ones after it; pre-flight calls `readAll` before it calls a
`baseUrl` function. Every part of the run (pre-flight, the attempts, each
redirect hop's host check, the rejection path's `onError`) then sees the
values pre-flight saw, whatever a getter or a `baseUrl` function does to the
object afterwards. A getter that throws propagates, as a direct read would,
and every later read of that option throws the same value again without
calling the getter, so no getter runs twice in one run, whatever it returns
the second time. An array or object an option holds is not copied.

## Type Parameters

### O

`O` *extends* `object`

## Parameters

### options

`O`

## Returns

[`OptionsReadOnce`](../interfaces/OptionsReadOnce)\<`O`\>
