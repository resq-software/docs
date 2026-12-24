# Interface: Coordinates3D

Defined in: [distance.ts:93](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L93)

3D coordinates with latitude, longitude, and altitude.

## Extends

- [`Coordinates2D`](./Coordinates2D)

## Properties

### alt

> **alt**: `number`

Defined in: [distance.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L95)

Altitude in meters

***

### lat

> **lat**: `number` & `Brand`\<`"Latitude"`\>

Defined in: [distance.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L84)

Latitude in degrees, branded to `[-90, 90]` — see [Latitude](../../schemas/type-aliases/Latitude).

#### Inherited from

[`Coordinates2D`](./Coordinates2D).[`lat`](./Coordinates2D#lat)

***

### lng

> **lng**: `number` & `Brand`\<`"Longitude"`\>

Defined in: [distance.ts:86](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L86)

Longitude in degrees, branded to `[-180, 180]` — see [Longitude](../../schemas/type-aliases/Longitude).

#### Inherited from

[`Coordinates2D`](./Coordinates2D).[`lng`](./Coordinates2D#lng)
