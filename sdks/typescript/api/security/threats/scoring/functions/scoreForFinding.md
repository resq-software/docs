# Function: scoreForFinding()

> **scoreForFinding**(`finding`): `number`

Defined in: [threats/scoring.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L50)

Points a single finding contributes: severity weight scaled by confidence.

## Parameters

### finding

[`ThreatFinding`](../../types/interfaces/ThreatFinding)

The finding to weigh.

## Returns

`number`

A non-negative score contribution.
