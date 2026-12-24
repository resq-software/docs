# Function: isPathContained()

> **isPathContained**(`baseDirectory`, `candidatePath`, `options?`): `boolean`

Defined in: [paths.ts:124](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/paths.ts#L124)

Boolean form of [resolveContainedPath](./resolveContainedPath).

## Parameters

### baseDirectory

`string`

Directory the candidate must stay within.

### candidatePath

`string`

Path to test.

### options?

[`ContainmentOptions`](../interfaces/ContainmentOptions)

See [ContainmentOptions](../interfaces/ContainmentOptions).

## Returns

`boolean`

`true` when the candidate resolves inside the base.
