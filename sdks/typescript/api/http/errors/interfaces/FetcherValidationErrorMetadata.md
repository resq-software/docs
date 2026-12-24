# Interface: FetcherValidationErrorMetadata

Defined in: [packages/http/src/errors.ts:221](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L221)

Optional diagnostic metadata attached to a [FetcherValidationError](../classes/FetcherValidationError).

## Properties

### issues?

> `readonly` `optional` **issues?**: readonly [`ValidationIssue`](../../validation-issues/interfaces/ValidationIssue)[]

Defined in: [packages/http/src/errors.ts:225](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L225)

The structured issues; see [FetcherValidationError.issues](../classes/FetcherValidationError#issues). Defaults to none.

***

### issuesTruncated?

> `readonly` `optional` **issuesTruncated?**: `boolean`

Defined in: [packages/http/src/errors.ts:227](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L227)

Whether `issues` was cut at a limit; see [FetcherValidationError.issuesTruncated](../classes/FetcherValidationError#issuestruncated).

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: [packages/http/src/errors.ts:223](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L223)

Active Effect span trace ID, or upstream `traceparent` trace ID when present.
