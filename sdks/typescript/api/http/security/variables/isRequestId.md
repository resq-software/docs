# Variable: isRequestId

> `const` **isRequestId**: (`value`) =&gt; `value is RequestId` = `requestIdRefiner.is`

Defined in: [packages/http/src/security.ts:161](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/security.ts#L161)

Type guard: narrows a `string` to [RequestId](../type-aliases/RequestId) when it already consists
solely of the safe charset and is within the length bound.

## Parameters

### value

`string`

## Returns

`value is RequestId`
