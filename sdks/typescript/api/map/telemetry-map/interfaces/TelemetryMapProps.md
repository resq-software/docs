# Interface: TelemetryMapProps

Defined in: [telemetry-map.tsx:36](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L36)

## Properties

### children?

> `optional` **children?**: `ReactNode`

Defined in: [telemetry-map.tsx:50](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L50)

Markers, sources, and layers.

***

### cursor?

> `optional` **cursor?**: `string`

Defined in: [telemetry-map.tsx:44](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L44)

CSS cursor over the canvas.

***

### initialViewState?

> `optional` **initialViewState?**: `object`

Defined in: [telemetry-map.tsx:40](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L40)

Initial camera.

#### latitude

> **latitude**: `number`

#### longitude

> **longitude**: `number`

#### zoom

> **zoom**: `number`

***

### interactive?

> `optional` **interactive?**: `boolean`

Defined in: [telemetry-map.tsx:42](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L42)

Disable pan/zoom for a static display.

***

### mapStyle?

> `optional` **mapStyle?**: `string`

Defined in: [telemetry-map.tsx:38](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L38)

Basemap style URL; falls back to a token-free dark basemap.

***

### onClick?

> `optional` **onClick?**: (`event`) =&gt; `void`

Defined in: [telemetry-map.tsx:46](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L46)

Map click handler.

#### Parameters

##### event

###### lngLat

\{ `lat`: `number`; `lng`: `number`; \}

###### lngLat.lat

`number`

###### lngLat.lng

`number`

#### Returns

`void`

***

### style?

> `optional` **style?**: `CSSProperties`

Defined in: [telemetry-map.tsx:48](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L48)

Container style; defaults to filling the positioned parent.
