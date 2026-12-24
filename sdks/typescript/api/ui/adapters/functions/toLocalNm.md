# Function: toLocalNm()

> **toLocalNm**(`origin`, `point`): [`LocalOffset`](../interfaces/LocalOffset)

Defined in: packages/nav/lib/geo.d.ts:57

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
