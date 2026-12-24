# Interface: ThreatPolicy

Defined in: [threats/types.ts:360](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L360)

Score thresholds separating [ThreatVerdict](../type-aliases/ThreatVerdict) bands.

## Properties

### blockAt

> `readonly` **blockAt**: `number`

Defined in: [threats/types.ts:364](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L364)

Score at or above which the verdict becomes `block`. Default `8`.

***

### reviewAt

> `readonly` **reviewAt**: `number`

Defined in: [threats/types.ts:362](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L362)

Score at or above which the verdict becomes `review`. Default `4`.
