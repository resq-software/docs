# Interface: ThreatFinding

Defined in: [threats/types.ts:263](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L263)

A rule that matched, plus where and in which representation.

## Properties

### confidence

> `readonly` **confidence**: [`ThreatConfidence`](../type-aliases/ThreatConfidence)

Defined in: [threats/types.ts:271](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L271)

Copied from the rule.

***

### cwe?

> `readonly` `optional` **cwe?**: `number`

Defined in: [threats/types.ts:275](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L275)

Copied from the rule, when present.

***

### description

> `readonly` **description**: `string`

Defined in: [threats/types.ts:273](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L273)

Copied from the rule. Operator-facing; never render to end users.

***

### end?

> `readonly` `optional` **end?**: `number`

Defined in: [threats/types.ts:285](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L285)

Match end offset (exclusive) within the matched variant.

***

### matchedPattern?

> `readonly` `optional` **matchedPattern?**: `string`

Defined in: [threats/types.ts:281](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L281)

Matched substring, truncated to 50 characters so logs cannot be flooded.

***

### primaryControl

> `readonly` **primaryControl**: `string`

Defined in: [threats/types.ts:277](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L277)

Copied from the rule — the control that actually fixes this.

***

### ruleId

> `readonly` **ruleId**: `string`

Defined in: [threats/types.ts:265](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L265)

[ThreatRule.id](./ThreatRule#id) of the rule that fired.

***

### severity

> `readonly` **severity**: [`ThreatSeverity`](../type-aliases/ThreatSeverity)

Defined in: [threats/types.ts:269](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L269)

Copied from the rule.

***

### start?

> `readonly` `optional` **start?**: `number`

Defined in: [threats/types.ts:283](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L283)

Match start offset *within the matched variant*, not within the raw input.

***

### type

> `readonly` **type**: [`ThreatType`](../type-aliases/ThreatType)

Defined in: [threats/types.ts:267](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L267)

Copied from the rule — the weakness category.

***

### variant

> `readonly` **variant**: [`InputVariantKind`](../type-aliases/InputVariantKind)

Defined in: [threats/types.ts:279](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L279)

Which representation matched.
