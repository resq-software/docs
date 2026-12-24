# Function: computeApproach()

> **computeApproach**(`own`, `target`): [`Approach`](../interfaces/Approach) \| `null`

Defined in: [packages/ui/src/adapters/ais.ts:104](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ais.ts#L104)

Closest-point-of-approach solution between own vessel and a contact.

Returns `null` when either vessel's motion is unknown — a CPA computed from a
guessed course is worse than no CPA at all.

## Parameters

### own

`Readonly`\<[`OwnShip`](../interfaces/OwnShip)\>

### target

`Readonly`\<[`AisPositionReport`](../interfaces/AisPositionReport)\>

## Returns

[`Approach`](../interfaces/Approach) \| `null`

## Example

```ts
// Head-on at a combined 20 knots, one mile apart: collision in three minutes.
computeApproach(
  { course: 0, latitude: 0, longitude: 0, speed: 10 },
  { cog: 180, latitude: 1 / 60, longitude: 0, mmsi: 1, sog: 10 },
); // → { cpa: 0, tcpa: 3 }
```
