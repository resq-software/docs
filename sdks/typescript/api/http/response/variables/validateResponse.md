# Variable: validateResponse

> `const` **validateResponse**: \<`T`\>(...`args`) =&gt; `Effect`\<`T`, [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `never`\>

Defined in: [packages/http/src/response.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L67)

**`Internal`**

Validates response data using the provided Effect schema.

A rejected body fails with a [FetcherValidationError](../../errors/classes/FetcherValidationError) whose `issues`
are built from the schema's issue tree (see [collectValidationIssues](../../validation-issues/functions/collectValidationIssues)).

## Type Parameters

### T

`T`

## Parameters

### args

...\[`data`: `unknown`, `attempt`: `number`, `url`: `string`, `schema?`: [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`T`\>, `onError?`: (`error`) =&gt; `void`, `traceId?`: `string`, `errors`: [`ValidationMode`](../../options/type-aliases/ValidationMode), `bodyFree`: `boolean`\]

## Returns

`Effect`\<`T`, [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `never`\>
