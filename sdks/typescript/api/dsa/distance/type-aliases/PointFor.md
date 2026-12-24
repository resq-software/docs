# Type Alias: PointFor\<F\>

> **PointFor**\<`F`\> = `F` *extends* `"threed"` ? [`Coordinates3D`](../interfaces/Coordinates3D) : [`Coordinates2D`](../interfaces/Coordinates2D)

Defined in: [distance.ts:105](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L105)

The point shape a given formula requires. Every formula operates on 2D
coordinates except `"threed"`, which needs an altitude component. Used to
make [Distance.calculate](../classes/Distance#calculate) reject 2D points for the 3D formula at the
type level.

## Type Parameters

### F

`F` *extends* [`DistanceFormula`](./DistanceFormula)
