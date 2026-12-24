# Function: getRulesForContexts()

> **getRulesForContexts**(`contexts`): readonly [`ThreatRule`](../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/index.ts:203](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/index.ts#L203)

Collect the rules applicable to a set of sinks.

A rule declaring several contexts is returned once even when the caller names more
than one of them, so a value bound for both `html` and `url` is not double-scored
by a scheme rule that covers both.

## Parameters

### contexts

readonly [`ThreatContext`](../../types/type-aliases/ThreatContext)[]

Sinks the value is destined for.

## Returns

readonly [`ThreatRule`](../../types/interfaces/ThreatRule)[]

Deduplicated rules in [THREAT\_RULES](../variables/THREAT_RULES) order — stable regardless of
  the order the caller listed contexts in.
