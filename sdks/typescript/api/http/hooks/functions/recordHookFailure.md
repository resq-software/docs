# Function: recordHookFailure()

> **recordHookFailure**(`name`): `Effect`\<`void`\>

Defined in: packages/http/src/hooks.ts:232

**`Internal`**

Records a failure of `name` on the current span, as [runObserver](./runObserver) does
for a hook it runs: by name only, never the failure itself, and a tracer that
throws is ignored. For `retryOn`, which runs synchronously inside the retry
decision rather than as an observer.

## Parameters

### name

[`HookName`](../type-aliases/HookName)

## Returns

`Effect`\<`void`\>
