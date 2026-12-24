# Interface: ThreatSummary

Defined in: [validators.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L64)

Minimal shape [getThreatErrorMessage](../functions/getThreatErrorMessage) needs.

Deliberately narrower than [ThreatFinding](../../threats/types/interfaces/ThreatFinding) so callers can pass a hand-built
summary — or a finding from an older version of this package — without having to
populate the full record.

## Properties

### description?

> `readonly` `optional` **description?**: `string`

Defined in: [validators.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L68)

Operator-facing description, if available.

***

### matchedPattern?

> `readonly` `optional` **matchedPattern?**: `string`

Defined in: [validators.ts:70](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L70)

Matched excerpt, if available.

***

### type

> `readonly` **type**: [`ThreatType`](../../threats/types/type-aliases/ThreatType)

Defined in: [validators.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L66)

Weakness category. The only field the message depends on.
