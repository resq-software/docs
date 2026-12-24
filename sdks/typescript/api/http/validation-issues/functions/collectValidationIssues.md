# Function: collectValidationIssues()

> **collectValidationIssues**(`root`): [`CollectedValidationIssues`](../interfaces/CollectedValidationIssues)

Defined in: [packages/http/src/validation-issues.ts:438](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L438)

**`Internal`**

Turns Effect's schema issue tree into at most [MAX\_VALIDATION\_ISSUES](../variables/MAX_VALIDATION_ISSUES)
log-safe [ValidationIssue](../interfaces/ValidationIssue)s, in the tree's order.

The walk visits at most [MAX\_ISSUE\_NODES](../variables/MAX_ISSUE_NODES) nodes and none deeper than
[MAX\_ISSUE\_DEPTH](../variables/MAX_ISSUE_DEPTH). When it stops at a limit, `truncated` is `true`; if
it found no issue by then, the result holds a single `truncated` issue at the
path where the walk was first cut.

The result, each issue and each path are frozen.

## Parameters

### root

`Issue`

The `issue` of the `SchemaError` a decode failed with.

## Returns

[`CollectedValidationIssues`](../interfaces/CollectedValidationIssues)
