# Variable: PROMPT\_INJECTION\_RULES

> `const` **PROMPT\_INJECTION\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/markup.ts:284](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/markup.ts#L284)

LLM prompt injection.

These are the weakest signatures in the catalog by construction — prompt injection
is expressed in natural language, so no finite pattern set bounds it. They are
graded accordingly (mostly `medium` confidence) and are useful as telemetry and as
a tripwire for human review, never as an authorization decision.
