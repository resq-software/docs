# Function: toTrackGeoJSON()

> **toTrackGeoJSON**(`points`): `FeatureCollection`\<`LineString`\>

Defined in: [track.ts:70](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/track.ts#L70)

Convert ordered positions into a GeoJSON `FeatureCollection` of `LineString` features,
suitable for a react-map-gl `<Source type="geojson">`. A track that crosses the
antimeridian is split into one feature per side. Invalid positions are dropped. Identical
consecutive vertices are only collapsed around the dateline (a `+180`/`-180` pair, or a
crossing that lands on a fix); a stationary track keeps both of its points.

## Parameters

### points

readonly [`LngLat`](../interfaces/LngLat)[]

## Returns

`FeatureCollection`\<`LineString`\>
