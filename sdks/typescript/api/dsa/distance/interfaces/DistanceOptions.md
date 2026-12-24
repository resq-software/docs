# Interface: DistanceOptions

Defined in: [distance.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L113)

Options for distance calculations.

## Properties

### p?

> `optional` **p?**: `number`

Defined in: [distance.ts:121](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/distance.ts#L121)

Minkowski norm order. Must be strictly positive (`> 0`); `Infinity` is
accepted and yields Chebyshev distance. Defaults to `2` when omitted.
- p=1: Manhattan distance
- p=2: Euclidean distance
- p=Infinity: Chebyshev distance
