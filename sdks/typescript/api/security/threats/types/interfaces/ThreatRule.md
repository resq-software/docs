# Interface: ThreatRule

Defined in: [threats/types.ts:231](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L231)

A single signature in the catalog.

## Remarks

`pattern` **must not** carry the global (`g`) or sticky (`y`) flag. Those flags
make `RegExp` objects stateful via `lastIndex`, and the catalog is module-scoped
and shared across every call — a stateful rule would silently skip matches on
alternating invocations. `assertRuleCatalogIsValid` enforces this at load time.

## Properties

### confidence

> `readonly` **confidence**: [`ThreatConfidence`](../type-aliases/ThreatConfidence)

Defined in: [threats/types.ts:241](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L241)

Likelihood the match is real rather than benign lookalike content.

***

### contexts

> `readonly` **contexts**: readonly [`ThreatContext`](../type-aliases/ThreatContext)[]

Defined in: [threats/types.ts:237](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L237)

Sinks for which this rule is meaningful. Never empty.

***

### cwe?

> `readonly` `optional` **cwe?**: `number`

Defined in: [threats/types.ts:245](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L245)

MITRE CWE identifier for the weakness, when one applies cleanly.

***

### description

> `readonly` **description**: `string`

Defined in: [threats/types.ts:243](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L243)

One-line description for operators and log lines. Not user-facing.

***

### id

> `readonly` **id**: `string`

Defined in: [threats/types.ts:233](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L233)

Stable identifier (e.g. `PATH-TRAVERSAL-ENCODED-001`). Never reused once retired.

***

### pattern

> `readonly` **pattern**: `RegExp`

Defined in: [threats/types.ts:253](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L253)

The signature. Must be non-global and non-sticky — see the remark above.

***

### primaryControl

> `readonly` **primaryControl**: `string`

Defined in: [threats/types.ts:251](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L251)

The control that actually prevents this weakness. Signatures detect; they do
not prevent. Surfaced on findings so a reviewer reading an alert is pointed at
the fix rather than at a tighter regex.

***

### severity

> `readonly` **severity**: [`ThreatSeverity`](../type-aliases/ThreatSeverity)

Defined in: [threats/types.ts:239](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L239)

Impact if the match is real.

***

### type

> `readonly` **type**: [`ThreatType`](../type-aliases/ThreatType)

Defined in: [threats/types.ts:235](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L235)

Weakness category this rule evidences.

***

### variants?

> `readonly` `optional` **variants?**: readonly [`InputVariantKind`](../type-aliases/InputVariantKind)[]

Defined in: [threats/types.ts:259](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L259)

Restrict this rule to specific input representations. Defaults to every
variant. Used by rules whose whole purpose is detecting an encoding (e.g. the
percent-encoded traversal rule, which is only meaningful against `raw`).
