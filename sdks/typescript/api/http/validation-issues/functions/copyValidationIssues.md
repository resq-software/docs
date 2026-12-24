# Function: copyValidationIssues()

> **copyValidationIssues**(`given`, `givenTruncated`): [`CollectedValidationIssues`](../interfaces/CollectedValidationIssues)

Defined in: [packages/http/src/validation-issues.ts:615](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L615)

**`Internal`**

The issues a FetcherValidationError keeps from its constructor's
metadata: at most [MAX\_VALIDATION\_ISSUES](../variables/MAX_VALIDATION_ISSUES), each copied by
copyIssue, frozen. `truncated` is `true` when `givenTruncated` is, or
when anything was left out: entries past the limit, entries that are not
issues, or path segments past the limit.

## Parameters

### given

readonly [`ValidationIssue`](../interfaces/ValidationIssue)[] \| `undefined`

### givenTruncated

`boolean` \| `undefined`

## Returns

[`CollectedValidationIssues`](../interfaces/CollectedValidationIssues)
