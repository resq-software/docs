# Variable: PROTOTYPE\_POLLUTION\_RULES

> `const` **PROTOTYPE\_POLLUTION\_RULES**: readonly [`ThreatRule`](../../../types/interfaces/ThreatRule)[]

Defined in: [threats/rules/web.ts:299](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/web.ts#L299)

Prototype-pollution signatures.

Deliberately its own [ThreatRule.type](../../../types/interfaces/ThreatRule#type) rather than a subcategory of XSS:
this is an object-graph manipulation weakness, not a markup one, and it is fixed
by different controls (`Object.create(null)` dictionaries, schema validation that
rejects unknown keys, merge helpers that skip inherited and forbidden keys).

The patterns match structural property paths, so `__proto__` reached via bracket
notation or as a quoted JSON key is caught while prose that merely mentions the
word is not.
