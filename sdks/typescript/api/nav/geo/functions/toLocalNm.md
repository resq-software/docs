# Function: toLocalNm()

> **toLocalNm**(`origin`, `point`): [`LocalOffset`](../interfaces/LocalOffset)

Defined in: [geo.ts:145](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/geo.ts#L145)

Project a position into a local east/north frame centred on `origin`, in
nautical miles. Equirectangular — intended for the short ranges over which a
constant-velocity collision assessment is meaningful, not for navigation.

## Parameters

### origin

[`LatLon`](../interfaces/LatLon)

### point

[`LatLon`](../interfaces/LatLon)

## Returns

[`LocalOffset`](../interfaces/LocalOffset)
