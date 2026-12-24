# Function: flattenDelta()

> **flattenDelta**(`delta`): `Map`\<`string`, `unknown`\>

Defined in: [packages/ui/src/adapters/signalk.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/signalk.ts#L95)

Flatten a delta into the path/value pairs it carries.

## Parameters

### delta

`Readonly`\<[`SignalKDelta`](../interfaces/SignalKDelta)\>

## Returns

`Map`\<`string`, `unknown`\>

## Example

```ts
flattenDelta({ updates: [{ values: [{ path: "navigation.headingTrue", value: 0.7 }] }] });
// → Map { "navigation.headingTrue" => 0.7 }
```
