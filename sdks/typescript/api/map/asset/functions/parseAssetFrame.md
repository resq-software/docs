# Function: parseAssetFrame()

> **parseAssetFrame**(`raw`): [`Asset`](../interfaces/Asset) \| `null`

Defined in: [asset.ts:104](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L104)

Parse a telemetry frame into an [Asset](../interfaces/Asset), or `null` when it lacks an id
or a finite position.

## Parameters

### raw

`string` \| `Frame`

## Returns

[`Asset`](../interfaces/Asset) \| `null`

## Example

```ts
parseAssetFrame('{"drone_id":"UNIT-1","lat":38.9,"lon":-77,"heading_deg":120}');
// → { id: "UNIT-1", latitude: 38.9, longitude: -77, heading: 120 }
```
