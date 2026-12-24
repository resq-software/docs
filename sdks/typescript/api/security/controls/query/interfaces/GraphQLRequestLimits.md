# Interface: GraphQLRequestLimits

Defined in: [controls/query.ts:277](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L277)

Limits for [analyzeGraphQLRequest](../functions/analyzeGraphQLRequest).

## Extends

- [`QueryComplexityLimits`](./QueryComplexityLimits)

## Properties

### maxAliases?

> `readonly` `optional` **maxAliases?**: `number`

Defined in: [controls/query.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L99)

Maximum aliased fields. Defaults to 50.

#### Inherited from

[`QueryComplexityLimits`](./QueryComplexityLimits).[`maxAliases`](./QueryComplexityLimits#maxaliases)

***

### maxDepth?

> `readonly` `optional` **maxDepth?**: `number`

Defined in: [controls/query.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L97)

Maximum nesting depth. Defaults to 10.

#### Inherited from

[`QueryComplexityLimits`](./QueryComplexityLimits).[`maxDepth`](./QueryComplexityLimits#maxdepth)

***

### maxDocuments?

> `readonly` `optional` **maxDocuments?**: `number`

Defined in: [controls/query.ts:286](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L286)

Documents permitted in one batch. Defaults to 10.

***

### maxFields?

> `readonly` `optional` **maxFields?**: `number`

Defined in: [controls/query.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L101)

Maximum selected fields overall. Defaults to 500.

#### Inherited from

[`QueryComplexityLimits`](./QueryComplexityLimits).[`maxFields`](./QueryComplexityLimits#maxfields)

***

### maxLength?

> `readonly` `optional` **maxLength?**: `number`

Defined in: [controls/query.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L103)

Maximum characters. Defaults to 20 000.

#### Inherited from

[`QueryComplexityLimits`](./QueryComplexityLimits).[`maxLength`](./QueryComplexityLimits#maxlength)

***

### maxOperations?

> `readonly` `optional` **maxOperations?**: `number`

Defined in: [controls/query.ts:284](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L284)

Top-level operations permitted across the whole request. Defaults to 10.

The bound [analyzeQueryComplexity](../functions/analyzeQueryComplexity) cannot express, because it measures one
document and a batch is many.
