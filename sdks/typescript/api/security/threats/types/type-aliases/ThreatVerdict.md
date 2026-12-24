# Type Alias: ThreatVerdict

> **ThreatVerdict** = `"allow"` \| `"review"` \| `"block"`

Defined in: [threats/types.ts:357](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L357)

Policy outcome derived from the anomaly score.

Scoring rather than first-match rejection is deliberate: any individual signature
produces false positives, so a single low-confidence hit should raise a signal,
not reject a form submission. This mirrors how OWASP CRS uses anomaly scoring with
tunable thresholds instead of one-rule-one-block.
