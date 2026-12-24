# Interface: JsonPayloadReport

Defined in: [controls/payload.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L42)

Result of [checkJsonPayloadLimits](../functions/checkJsonPayloadLimits).

## Properties

### arrayLength

> `readonly` **arrayLength**: `number`

Defined in: [controls/payload.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L46)

Largest array seen, by entry count.

***

### depth

> `readonly` **depth**: `number`

Defined in: [controls/payload.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L44)

Deepest container nesting reached.

***

### exceeded

> `readonly` **exceeded**: readonly `string`[]

Defined in: [controls/payload.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L60)

Names of the bounds exceeded; empty when `withinLimits`.

***

### length

> `readonly` **length**: `number`

Defined in: [controls/payload.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L56)

Character length of the payload.

***

### objectKeys

> `readonly` **objectKeys**: `number`

Defined in: [controls/payload.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L48)

Largest object seen, by key count.

***

### stringLength

> `readonly` **stringLength**: `number`

Defined in: [controls/payload.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L54)

Longest string value seen, measured in raw source characters between the quotes. An
escape sequence counts at its written width (`\\"` is 2, `\\u00e9` is 6), so this can
exceed the decoded length but never undercounts it.

***

### withinLimits

> `readonly` **withinLimits**: `boolean`

Defined in: [controls/payload.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L58)

`true` when every bound is satisfied.
