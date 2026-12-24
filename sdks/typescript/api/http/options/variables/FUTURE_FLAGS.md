# Variable: FUTURE\_FLAGS

> `const` **FUTURE\_FLAGS**: `ReadonlyArray`\<keyof [`ResolvedFuture`](../type-aliases/ResolvedFuture)\>

Defined in: [packages/http/src/options.ts:463](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L463)

**`Internal`**

The keys `FetcherOptions.future` accepts, in the order its message lists them.
A flag missing here is refused as unknown; one missing from
[resolveFuture](../functions/resolveFuture)'s result is a type error.
