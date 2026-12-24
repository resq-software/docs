# Interface: ClientDefaults

Defined in: packages/http/src/defaults.ts:80

**`Internal`**

A client's defaults as [compileDefaults](../functions/compileDefaults) checked and copied them.

## Properties

### policy

> `readonly` **policy**: [`ClientPolicy`](../../options/interfaces/ClientPolicy)

Defined in: packages/http/src/defaults.ts:84

The host lists and redaction names, applied on top of each call's own.

***

### values

> `readonly` **values**: `ReadonlyMap`\<`DefaultName`, `unknown`\>

Defined in: packages/http/src/defaults.ts:82

Each option the defaults set, other than the host lists and redaction names.
