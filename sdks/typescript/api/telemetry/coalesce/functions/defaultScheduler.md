# Function: defaultScheduler()

> **defaultScheduler**(`flush`): () =&gt; `void`

Defined in: [coalesce.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L101)

One animation frame where there is a compositor, otherwise a macrotask.

The branch is chosen by capability, not by visibility. The macrotask fallback
covers hosts with no compositor — Node, and tests. A background browser tab
still defines `requestAnimationFrame`, so it takes the first branch and its
flushes pause until the tab is shown again; frames keep folding in memory
meanwhile and the newest one publishes on the first tick after that.

## Parameters

### flush

() =&gt; `void`

## Returns

() =&gt; `void`
