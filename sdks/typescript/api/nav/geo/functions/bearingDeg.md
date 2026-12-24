# Function: bearingDeg()

> **bearingDeg**(`from`, `to`): `number`

Defined in: [geo.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/geo.ts#L129)

Initial great-circle bearing from one position to another, in degrees
clockwise from true north.

## Parameters

### from

[`LatLon`](../interfaces/LatLon)

### to

[`LatLon`](../interfaces/LatLon)

## Returns

`number`

## Example

```ts
bearingDeg({ latitude: 0, longitude: 0 }, { latitude: 1, longitude: 0 }); // 0
```
