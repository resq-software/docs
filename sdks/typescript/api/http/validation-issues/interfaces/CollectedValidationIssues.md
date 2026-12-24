# Interface: CollectedValidationIssues

Defined in: [packages/http/src/validation-issues.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L98)

**`Internal`**

What [collectValidationIssues](../functions/collectValidationIssues) returns.

## Properties

### issues

> `readonly` **issues**: readonly [`ValidationIssue`](./ValidationIssue)[]

Defined in: [packages/http/src/validation-issues.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L100)

At most [MAX\_VALIDATION\_ISSUES](../variables/MAX_VALIDATION_ISSUES) issues, in the tree's order.

***

### truncated

> `readonly` **truncated**: `boolean`

Defined in: [packages/http/src/validation-issues.ts:102](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L102)

Whether the walk stopped at a limit and left part of the tree out.
