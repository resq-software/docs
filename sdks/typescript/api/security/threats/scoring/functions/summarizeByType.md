# Function: summarizeByType()

> **summarizeByType**(`findings`): readonly [`ThreatTypeSummary`](../interfaces/ThreatTypeSummary)[]

Defined in: [threats/scoring.ts:130](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L130)

Summarize findings by weakness category, highest score first.

Useful for dashboards and alert routing, where "three SQL findings and one XSS
finding" is more actionable than a flat list.

## Parameters

### findings

readonly [`ThreatFinding`](../../types/interfaces/ThreatFinding)[]

Findings from one scan.

## Returns

readonly [`ThreatTypeSummary`](../interfaces/ThreatTypeSummary)[]

Category totals sorted by descending score, then by category name so ties
  are ordered deterministically.
