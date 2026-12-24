# Interface: DepthFromPressureOptions

Defined in: [packages/ui/src/adapters/mavlink.ts:105](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L105)

Options for converting pressure to depth.

## Properties

### surfacePressureHpa?

> `optional` **surfacePressureHpa?**: `number`

Defined in: [packages/ui/src/adapters/mavlink.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L107)

Surface pressure in hectopascals. Defaults to 1013.25.

***

### waterDensity?

> `optional` **waterDensity?**: `number`

Defined in: [packages/ui/src/adapters/mavlink.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L109)

Water density in kg/m³. Defaults to 1025 (seawater); use 1000 for fresh.
