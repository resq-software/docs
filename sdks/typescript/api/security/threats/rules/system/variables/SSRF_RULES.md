# Variable: SSRF\_RULES

> `const` **SSRF\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/system.ts:413](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/system.ts#L413)

Server-side request forgery.

These signatures cover literal addresses only. A hostname whose DNS record
resolves to `169.254.169.254` passes every rule here — which is exactly why
SSRF\_CONTROL names resolution and egress control as the real defense.
