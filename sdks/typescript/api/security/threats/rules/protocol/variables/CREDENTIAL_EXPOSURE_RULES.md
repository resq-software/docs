# Variable: CREDENTIAL\_EXPOSURE\_RULES

> `const` **CREDENTIAL\_EXPOSURE\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/protocol.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/protocol.ts#L103)

Credential material appearing where it will be stored, logged, or sent onward.

A generic `password=…` / `api_key: …` assignment rule was written and then dropped:
it produced false positives on every realistic log line of the form
`"api_key: required for this endpoint"` and `"validation failed: password: too_short"`.
Shipping it weakened would trade the category's credibility for coverage.
