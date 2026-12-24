# Function: calculateThreatScore()

> **calculateThreatScore**(`findings`): `number`

Defined in: [threats/scoring.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/scoring.ts#L71)

Total anomaly score for a set of findings.

Each **rule** counts once no matter how many variants it matched in. Without that
collapse a payload written as `%3Cscript%3E` would score twice — once for `raw` and
once for `percent_decoded` — penalizing an input for being encoded rather than for
what it contains.

## Parameters

### findings

readonly [`ThreatFinding`](../../types/interfaces/ThreatFinding)[]

Findings from one scan.

## Returns

`number`

The summed score; `0` for an empty list.

## Example

```ts
// one high/high finding (4 × 1.5) plus one medium/low finding (2 × 0.5)
calculateThreatScore(findings); // 7
```
