# Interface: FetcherValidationErrorSafeJSON

Defined in: [packages/http/src/errors.ts:264](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L264)

What [FetcherValidationError.toSafeJSON](../classes/FetcherValidationError#tosafejson) returns: the failure without the
decoded body or the schema's problem text, safe to log.

## Properties

### \_tag

> `readonly` **\_tag**: `"FetcherValidationError"`

Defined in: [packages/http/src/errors.ts:265](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L265)

***

### attempt?

> `readonly` `optional` **attempt?**: `number`

Defined in: [packages/http/src/errors.ts:270](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L270)

***

### issues?

> `readonly` `optional` **issues?**: readonly [`ValidationIssue`](../../validation-issues/interfaces/ValidationIssue)[]

Defined in: [packages/http/src/errors.ts:277](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L277)

The structured issues, which carry no part of the body. `toSafeJSON()`
always sets this and [issuesTruncated](#issuestruncated); both are optional in this type
so 3.x code that builds the object itself keeps compiling.

***

### issuesTruncated?

> `readonly` `optional` **issuesTruncated?**: `boolean`

Defined in: [packages/http/src/errors.ts:279](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L279)

Whether [issues](#issues) was cut at a limit. Always set by `toSafeJSON()`.

***

### kind

> `readonly` **kind**: `"validation"`

Defined in: [packages/http/src/errors.ts:266](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L266)

***

### message

> `readonly` **message**: `string`

Defined in: [packages/http/src/errors.ts:267](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L267)

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: [packages/http/src/errors.ts:271](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L271)

***

### url

> `readonly` **url**: `string`

Defined in: [packages/http/src/errors.ts:269](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L269)

The redacted request URL.
