# Interface: ObserverRun

Defined in: [packages/http/src/hooks.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/hooks.ts#L56)

**`Internal`**

How [runObserver](../functions/runObserver) runs one hook.

## Properties

### limitWait?

> `readonly` `optional` **limitWait?**: (`wait`) =&gt; `Effect`\<`void`\>

Defined in: [packages/http/src/hooks.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/hooks.ts#L64)

Bounds the wait for what the hook returns. When it cuts the wait short,
the hook's fiber is interrupted in the background, as when the caller
interrupts the call. The hook has always been started by then, so its
synchronous part runs whatever the bound. Defaults to waiting until the
hook ends.

#### Parameters

##### wait

`Effect`\<`void`\>

#### Returns

`Effect`\<`void`\>

***

### record?

> `readonly` `optional` **record?**: `boolean`

Defined in: [packages/http/src/hooks.ts:70](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/hooks.ts#L70)

Whether a failure is recorded on the current span (default `true`). Off
where the call has no span of its own, so the mark does not land on a span
of the caller's.
