# Variable: PARAMETER\_POLLUTION\_RULES

> `const` **PARAMETER\_POLLUTION\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/protocol.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/protocol.ts#L44)

Parameter pollution.

Only the *injected-parameter* half is detectable here. Duplicate-key pollution —
`?id=1&id=2` exploiting parser disagreement between ASP.NET, PHP, and Servlet
stacks — is not: the engine sees one string and never the parameter map, and
duplicate keys are legal and routine (`?tag=a&tag=b`). That half is a parsing
decision, documented as such rather than faked with a signature.
