# Function: verdictForScore()

> **verdictForScore**(`score`, `policy?`): [`ThreatVerdict`](../../types/type-aliases/ThreatVerdict)

Defined in: [threats/scoring.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L101)

Map a score onto a policy band.

## Parameters

### score

`number`

Output of [calculateThreatScore](./calculateThreatScore).

### policy?

[`ThreatPolicy`](../../types/interfaces/ThreatPolicy) = `DEFAULT_THREAT_POLICY`

Thresholds. Defaults to [DEFAULT\_THREAT\_POLICY](../../types/variables/DEFAULT_THREAT_POLICY) — `review`
  at 4, `block` at 8.

## Returns

[`ThreatVerdict`](../../types/type-aliases/ThreatVerdict)

`"allow"`, `"review"`, or `"block"`.
