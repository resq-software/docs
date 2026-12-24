# Interface: QueryComplexity

Defined in: [controls/query.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L107)

Measured shape of a query.

## Properties

### aliases

> `readonly` **aliases**: `number`

Defined in: [controls/query.ts:111](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L111)

Count of `alias: field` constructs. Approximate — see the function note.

***

### depth

> `readonly` **depth**: `number`

Defined in: [controls/query.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L109)

Deepest brace nesting reached.

***

### exceeded

> `readonly` **exceeded**: readonly `string`[]

Defined in: [controls/query.ts:119](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L119)

Names of the limits exceeded; empty when `withinLimits`.

***

### fields

> `readonly` **fields**: `number`

Defined in: [controls/query.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L113)

Approximate count of selected fields.

***

### length

> `readonly` **length**: `number`

Defined in: [controls/query.ts:115](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L115)

Character length.

***

### withinLimits

> `readonly` **withinLimits**: `boolean`

Defined in: [controls/query.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L117)

`true` when every limit is satisfied.
