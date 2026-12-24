# Type Alias: ThreatConfidence

> **ThreatConfidence** = `"low"` \| `"medium"` \| `"high"`

Defined in: [threats/types.ts:170](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L170)

How likely a match is to be a real attack rather than benign content that
happens to look like one.

- `low` — fires on ordinary content regularly (e.g. the substring `1=1`).
- `medium` — unusual in ordinary content but not impossible.
- `high` — has essentially no benign explanation in the declared context.
