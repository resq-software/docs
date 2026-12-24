# Interface: ThreatScanResult

Defined in: [threats/engine.ts:130](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L130)

Outcome of a scan.

## Properties

### event?

> `readonly` `optional` **event?**: [`EventContext`](../../types/interfaces/EventContext)

Defined in: [threats/engine.ts:136](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L136)

The [EventContext](../../types/interfaces/EventContext) the caller supplied, echoed verbatim.

Present only when one was passed. The scanner neither resolves nor validates it.

***

### findings

> `readonly` **findings**: readonly [`ThreatFinding`](../../types/interfaces/ThreatFinding)[]

Defined in: [threats/engine.ts:144](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L144)

Every finding, in catalog order then variant order.

***

### isSafe

> `readonly` **isSafe**: `boolean`

Defined in: [threats/engine.ts:138](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L138)

`true` when nothing fired at all — strictly stronger than `verdict === "allow"`.

***

### score

> `readonly` **score**: `number`

Defined in: [threats/engine.ts:140](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L140)

Anomaly score. See [calculateThreatScore](../../scoring/functions/calculateThreatScore).

***

### truncated

> `readonly` **truncated**: `boolean`

Defined in: [threats/engine.ts:148](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L148)

`true` when the input exceeded `maxLength` and the tail went unscanned.

***

### types

> `readonly` **types**: readonly [`ThreatType`](../../types/type-aliases/ThreatType)[]

Defined in: [threats/engine.ts:146](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L146)

Distinct weakness categories present, in first-seen order.

***

### verdict

> `readonly` **verdict**: [`ThreatVerdict`](../../types/type-aliases/ThreatVerdict)

Defined in: [threats/engine.ts:142](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L142)

Policy band derived from [ThreatScanResult.score](#score).
