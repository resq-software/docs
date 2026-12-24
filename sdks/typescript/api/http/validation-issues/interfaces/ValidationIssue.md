# Interface: ValidationIssue

Defined in: [packages/http/src/validation-issues.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L71)

One problem a schema found in a response body, safe to log: it carries no
part of the body.

## Properties

### code

> `readonly` **code**: [`ValidationIssueCode`](../type-aliases/ValidationIssueCode)

Defined in: [packages/http/src/validation-issues.ts:80](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L80)

***

### expected?

> `readonly` `optional` **expected?**: `string`

Defined in: [packages/http/src/validation-issues.ts:88](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L88)

What the schema expected, from the schema itself: its `identifier`
annotation, a type name such as `number`, a union's members, or a check's
own description. Left out when the schema gives none, and never built
from the response or from a custom filter's message. At most 200
characters.

***

### path

> `readonly` **path**: readonly (`string` \| `number`)[]

Defined in: [packages/http/src/validation-issues.ts:79](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L79)

Where the problem is: property names the schema declares, indexes the
decoder reported into array and tuple schemas, and `"[key]"` for any other
key (a record key, an excess key, any number in a custom check's own path),
which may come from the response. Empty for the body itself; at most 64
segments.

***

### summary

> `readonly` **summary**: `string`

Defined in: [packages/http/src/validation-issues.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/validation-issues.ts#L90)

A fixed sentence for [code](#code).
