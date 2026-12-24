# Interface: StoppingDistanceInput

Defined in: [derived.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L69)

Inputs to a stopping-distance estimate. Every term is supplied by the caller.

## Properties

### brakingMs2

> **brakingMs2**: `number`

Defined in: [derived.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L75)

Achievable braking deceleration, metres per second squared. Must be positive.

***

### latencyS

> **latencyS**: `number`

Defined in: [derived.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L73)

Total sense-to-actuate latency, seconds.

***

### marginM

> **marginM**: `number`

Defined in: [derived.ts:77](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L77)

Additional safety margin, metres.

***

### speedMs

> **speedMs**: `number`

Defined in: [derived.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L71)

Current speed, metres per second.
