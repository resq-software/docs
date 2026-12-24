# Interface: ThreatTypeSummary

Defined in: [threats/scoring.ts:111](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L111)

One category's contribution to a scan result.

## Properties

### count

> `readonly` **count**: `number`

Defined in: [threats/scoring.ts:115](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L115)

How many findings carried this category.

***

### score

> `readonly` **score**: `number`

Defined in: [threats/scoring.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L117)

Summed score contribution, before per-rule deduplication.

***

### type

> `readonly` **type**: [`ThreatType`](../../types/type-aliases/ThreatType)

Defined in: [threats/scoring.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L113)

The weakness category.
