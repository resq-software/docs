# Function: composeObservers()

> **composeObservers**\<`Args`\>(`first`, `second`): (...`args`) =&gt; `Effect`\<`void`, `unknown`\>

Defined in: [packages/http/src/hooks.ts:246](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/hooks.ts#L246)

**`Internal`**

One observer hook made of two, for a `makeFetcher` client whose defaults and
call both set it. Calling it calls `first`, then `second`, at once, so their
synchronous parts run in that order, and `second`'s even when `first` throws.
The Effect it returns waits for both results together, so a slow `first` does
not hold `second` back. It fails when either failed, with every failure, and
[runObserver](./runObserver) then records it under the hook's name and drops it, as for
one hook; an interruption of either passes through the same way.

## Type Parameters

### Args

`Args` *extends* readonly `unknown`[]

## Parameters

### first

(...`args`) =&gt; `unknown`

### second

(...`args`) =&gt; `unknown`

## Returns

(...`args`) =&gt; `Effect`\<`void`, `unknown`\>
