# Type Alias: FetcherHookResult

> **FetcherHookResult** = `void` \| `PromiseLike`\<`unknown`\> \| `Effect.Effect`\<`unknown`, `unknown`\>

Defined in: [packages/http/src/types.ts:192](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L192)

What [FetcherOptions.onAttemptError](../interfaces/FetcherOptions#onattempterror), [FetcherOptions.onRetry](../interfaces/FetcherOptions#onretry),
[FetcherOptions.onAttempt](../interfaces/FetcherOptions#onattempt) and [FetcherOptions.onSettled](../interfaces/FetcherOptions#onsettled)
may return: nothing, a promise, or an Effect that needs no services. The
fetcher waits for a promise or an Effect before it goes on, unlike
[FetcherOptions.onError](../interfaces/FetcherOptions#onerror), which is never awaited (except under
[FutureOptions.terminalOnError](../interfaces/FutureOptions#terminalonerror)). What either resolves
to is ignored, and a rejection or failure is handled like a throw.

Any other value is refused by the type, so an Effect that still needs a
service cannot slip through. A one-expression hook whose expression has a
value (`() => counter++`, `() => list.push(x)`) needs braces or `void`:
`() => { counter++; }`.
