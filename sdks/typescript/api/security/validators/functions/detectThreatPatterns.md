# ~~Function: detectThreatPatterns()~~

> **detectThreatPatterns**(`input`, `config?`): [`ThreatDetectionResult`](../interfaces/ThreatDetectionResult)

Defined in: [validators.ts:306](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L306)

Run the enabled detectors against `input` and aggregate findings.

## Parameters

### input

`string`

The candidate string.

### config?

[`ThreatDetectionConfig`](../interfaces/ThreatDetectionConfig) = `{}`

Detector toggles. Everything except command injection defaults on.

## Returns

[`ThreatDetectionResult`](../interfaces/ThreatDetectionResult)

`{ isSafe, threats }`.

## Deprecated

Prefer [scanForThreats](../../threats/engine/functions/scanForThreats), which takes explicit contexts and returns
  a score and verdict rather than one boolean. This wrapper maps the legacy toggles
  onto contexts and keeps the one-finding-per-category shape.

Non-string input (`null`, `undefined`, a number) is reported safe — wrap your own
type validation around this if you need to reject those.
