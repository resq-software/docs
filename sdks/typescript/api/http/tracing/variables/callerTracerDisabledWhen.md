# Variable: callerTracerDisabledWhen

> `const` **callerTracerDisabledWhen**: `Effect.Effect`\<`DisabledWhen`\>

Defined in: [packages/http/src/tracing.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/tracing.ts#L100)

**`Internal`**

The caller's `HttpClient.TracerDisabledWhen`. Inside another call's send step
(a fetcher call a client makes to fetch a token, say) the ambient value is
that call's override, so the predicate it replaced is returned instead: the
nested call is its own call, and follows its own `tracing` option.
