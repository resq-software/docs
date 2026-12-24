# Function: applyDelta()

> **applyDelta**(`previous`, `delta`): `Map`\<`string`, `unknown`\>

Defined in: [packages/ui/src/adapters/signalk.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/signalk.ts#L109)

Fold a delta over previously accumulated paths, returning a **new** map.
Callers holding the result in React state can compare by identity.

## Parameters

### previous

[`SignalKPaths`](../type-aliases/SignalKPaths)

### delta

`Readonly`\<[`SignalKDelta`](../interfaces/SignalKDelta)\>

## Returns

`Map`\<`string`, `unknown`\>
