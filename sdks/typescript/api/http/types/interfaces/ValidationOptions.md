# Interface: ValidationOptions

Defined in: [packages/http/src/types.ts:198](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L198)

How a schema reports a response body it rejects; see
[FetcherOptions.validation](./FetcherOptions#validation).

## Properties

### errors?

> `readonly` `optional` **errors?**: `"first"` \| `"all"`

Defined in: [packages/http/src/types.ts:203](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L203)

`"first"` (the default) stops at the first problem; `"all"` collects every
issue, up to the limits of [FetcherValidationError.issues](../../errors/classes/FetcherValidationError#issues).
