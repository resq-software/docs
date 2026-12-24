# Interface: QueryComplexityLimits

Defined in: [controls/query.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L95)

Limits applied by [analyzeQueryComplexity](../functions/analyzeQueryComplexity).

## Extended by

- [`GraphQLRequestLimits`](./GraphQLRequestLimits)

## Properties

### maxAliases?

> `readonly` `optional` **maxAliases?**: `number`

Defined in: [controls/query.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L99)

Maximum aliased fields. Defaults to 50.

***

### maxDepth?

> `readonly` `optional` **maxDepth?**: `number`

Defined in: [controls/query.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L97)

Maximum nesting depth. Defaults to 10.

***

### maxFields?

> `readonly` `optional` **maxFields?**: `number`

Defined in: [controls/query.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L101)

Maximum selected fields overall. Defaults to 500.

***

### maxLength?

> `readonly` `optional` **maxLength?**: `number`

Defined in: [controls/query.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L103)

Maximum characters. Defaults to 20 000.
