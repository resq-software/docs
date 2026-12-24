# Interface: ThreatScanOptions

Defined in: [threats/engine.ts:94](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L94)

Controls what [scanForThreats](../functions/scanForThreats) evaluates and how it grades the outcome.

## Properties

### contexts?

> `readonly` `optional` **contexts?**: readonly [`ThreatContext`](../../types/type-aliases/ThreatContext)[]

Defined in: [threats/engine.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L109)

Sinks the value is destined for.

Defaults to `["general_text"]`, which enables only the universal rules — bidi
overrides, invisible characters, control characters. Any caller that wants
injection detection must name the sink it is protecting; that requirement is
the package's primary false-positive control, not an inconvenience.

***

### event?

> `readonly` `optional` **event?**: [`EventContext`](../../types/interfaces/EventContext)

Defined in: [threats/engine.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L100)

Correlation metadata, echoed onto the result untouched.

Affects nothing about detection. See [EventContext](../../types/interfaces/EventContext) for why it exists.

***

### excludeRuleIds?

> `readonly` `optional` **excludeRuleIds?**: readonly `string`[]

Defined in: [threats/engine.ts:124](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L124)

Rule IDs to skip. The tuning knob to reach for first: silencing one noisy rule
on one route beats disabling a whole category.

***

### maxLength?

> `readonly` `optional` **maxLength?**: `number`

Defined in: [threats/engine.ts:111](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L111)

Truncation bound. Defaults to [MAX\_SCAN\_LENGTH](../variables/MAX_SCAN_LENGTH).

***

### minSeverity?

> `readonly` `optional` **minSeverity?**: [`ThreatSeverity`](../../types/type-aliases/ThreatSeverity)

Defined in: [threats/engine.ts:119](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L119)

Drop findings below this severity before scoring. Defaults to `"low"`.

***

### policy?

> `readonly` `optional` **policy?**: [`ThreatPolicy`](../../types/interfaces/ThreatPolicy)

Defined in: [threats/engine.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L126)

Score thresholds. Defaults to [DEFAULT\_THREAT\_POLICY](../../types/variables/DEFAULT_THREAT_POLICY).

***

### scanVariants?

> `readonly` `optional` **scanVariants?**: `boolean`

Defined in: [threats/engine.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L117)

Scan encoded representations in addition to the raw string. Defaults to `true`.
Pass `false` when the caller has already decoded the value and re-decoding
would misrepresent it.
