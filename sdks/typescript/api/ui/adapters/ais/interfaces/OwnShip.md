# Interface: OwnShip

Defined in: [packages/ui/src/adapters/ais.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L68)

Own vessel's position and motion, needed to make reports relative.

## Extends

- [`LatLon`](../../interfaces/LatLon)

## Properties

### course?

> `optional` **course?**: `number`

Defined in: [packages/ui/src/adapters/ais.ts:70](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L70)

Own course over ground in degrees true.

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

### speed?

> `optional` **speed?**: `number`

Defined in: [packages/ui/src/adapters/ais.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L72)

Own speed over ground in knots.
