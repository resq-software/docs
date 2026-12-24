# Variable: JWT\_RULES

> `const` **JWT\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/protocol.ts:232](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/protocol.ts#L232)

JWT tampering.

Scoped to the unsecured-token case alone. `kid`, `jku`, and `x5u` injection are
*already covered* — extract the claim and declare its real sink, and the existing
rules fire: `kid=../../../../dev/null` with `filesystem` hits PATH-TRAVERSAL-001,
`jku=http://169.254.169.254/` with `url` hits SSRF-METADATA-001. Re-scanning a whole
opaque token with every detector would be the run-everything-against-everything
anti-pattern the engine exists to avoid.
