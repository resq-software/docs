# Interface: Asset

Defined in: [asset.ts:33](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L33)

A positional entity to place on the map.

## Properties

### altitude?

> `optional` **altitude?**: `number`

Defined in: [asset.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L49)

Altitude, when present.

***

### battery?

> `optional` **battery?**: `number`

Defined in: [asset.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L51)

Battery percentage, when present.

***

### heading?

> `optional` **heading?**: `number`

Defined in: [asset.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L47)

Heading in degrees clockwise from north, normalised to `[0, 360)`.

Absent when the frame did not report one. It is deliberately not defaulted to `0`:
that is a real bearing — due north — and a marker drawn from it points confidently
in a direction nothing ever measured.

***

### id

> **id**: `string`

Defined in: [asset.ts:35](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L35)

Stable identifier.

***

### latitude

> **latitude**: `number`

Defined in: [asset.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L39)

Latitude in degrees.

***

### longitude

> **longitude**: `number`

Defined in: [asset.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L37)

Longitude in degrees.

***

### status?

> `optional` **status?**: `string`

Defined in: [asset.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset.ts#L53)

Free-form status, when present.
