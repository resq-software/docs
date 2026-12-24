# Function: attackPatternsForCwe()

> **attackPatternsForCwe**(`cwe`): readonly [`AttackPattern`](../interfaces/AttackPattern)[]

Defined in: [threats/capec.generated.ts:676](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L676)

Attack patterns related to a weakness.

## Parameters

### cwe

`number`

CWE identifier, typically a rule's `cwe` field.

## Returns

readonly [`AttackPattern`](../interfaces/AttackPattern)[]

Related patterns, or an empty array when none is mapped. Empty means MITRE
  publishes no Standard or Detailed pattern for that weakness — not that the weakness
  is unimportant.
