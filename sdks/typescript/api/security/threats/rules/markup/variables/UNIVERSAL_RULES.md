# Variable: UNIVERSAL\_RULES

> `const` **UNIVERSAL\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/markup.ts:401](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/markup.ts#L401)

Rules that apply in every context, including `general_text`.

The bar for membership is high: a rule belongs here only if there is no legitimate
reason for the character to appear in *any* user-supplied value. Bidirectional
overrides (the "Trojan Source" class, CVE-2021-42574), zero-width characters used
to spoof identity, and C0 control characters all clear it. SQL keywords and `../`
emphatically do not, which is why they are context-scoped instead.
