# Type Alias: ResolvedFuture

> **ResolvedFuture** = `{ readonly [Flag in keyof Required<FutureOptions>]: boolean }`

Defined in: [packages/http/src/options.ts:412](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L412)

**`Internal`**

`FetcherOptions.future` as the call reads it: every flag, on or off. Typed
from [FutureOptions](../../types/interfaces/FutureOptions), so a flag added there must be read here.
