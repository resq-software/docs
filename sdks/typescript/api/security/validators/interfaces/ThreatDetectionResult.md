# Interface: ThreatDetectionResult

Defined in: [validators.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L50)

Outcome of [detectThreatPatterns](../functions/detectThreatPatterns).

`isSafe` is the boolean shortcut; `threats` carries the findings. Prefer
[scanForThreats](../../threats/engine/functions/scanForThreats), whose result adds a numeric score and an allow/review/block
verdict instead of collapsing everything into one boolean.

## Properties

### isSafe

> **isSafe**: `boolean`

Defined in: [validators.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L52)

`true` when no detector fired. Equivalent to `threats.length === 0`.

***

### threats

> **threats**: [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L54)

Findings from the enabled detectors, at most one per weakness category.
