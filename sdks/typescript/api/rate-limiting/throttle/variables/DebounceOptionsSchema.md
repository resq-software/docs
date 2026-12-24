# Variable: DebounceOptionsSchema

> `const` **DebounceOptionsSchema**: `Struct`\<\{ `leading`: `optional`\<`Boolean`\>; `maxWait`: `optional`\<`Number`\>; \}\>

Defined in: [throttle.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/rate-limiting@1.1.0/packages/rate-limiting/src/throttle.ts#L52)

Effect Schema for [debounce](../functions/debounce) options, exported so callers can
runtime-validate options that arrive as untyped JSON.
