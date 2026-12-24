# Type Alias: CompiledOriginHeaders

> **CompiledOriginHeaders** = `ReadonlyArray`\<readonly \[`origin`: `string`, `headers`: `Readonly`\<`Record`\<`string`, `string`\>\>\]\>

Defined in: [packages/http/src/url.ts:389](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L389)

Origin-scoped headers with their keys validated and normalised to WHATWG
origins. Built once per request by [compileOriginHeaders](../functions/compileOriginHeaders).
