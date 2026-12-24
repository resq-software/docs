# Interface: AisPositionReport

Defined in: [packages/ui/src/adapters/ais.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L54)

The fields an AIS position report needs to be plottable.

## Extends

- [`LatLon`](../../interfaces/LatLon)

## Properties

### cog?

> `optional` **cog?**: `number`

Defined in: [packages/ui/src/adapters/ais.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L58)

Course over ground in degrees true.

***

### latitude

> **latitude**: `number`

Defined in: packages/nav/lib/geo.d.ts:19

#### Inherited from

[`LatLon`](../../interfaces/LatLon).[`latitude`](../../interfaces/LatLon#latitude)

***

### longitude

> **longitude**: `number`

Defined in: packages/nav/lib/geo.d.ts:20

#### Inherited from

[`LatLon`](../../interfaces/LatLon).[`longitude`](../../interfaces/LatLon#longitude)

***

### mmsi

> **mmsi**: `string` \| `number`

Defined in: [packages/ui/src/adapters/ais.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L56)

Maritime Mobile Service Identity.

***

### name?

> `optional` **name?**: `string`

Defined in: [packages/ui/src/adapters/ais.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L62)

Vessel name, preferred over the MMSI as a display id.

***

### observedAt?

> `optional` **observedAt?**: `number`

Defined in: [packages/ui/src/adapters/ais.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L64)

Epoch milliseconds the report was received, carried into [Approach](./Approach).

***

### sog?

> `optional` **sog?**: `number`

Defined in: [packages/ui/src/adapters/ais.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L60)

Speed over ground in knots.
