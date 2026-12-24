# Type Alias: ThreatType

> **ThreatType** = `"xss"` \| `"sql_injection"` \| `"nosql_injection"` \| `"command_injection"` \| `"path_traversal"` \| `"prototype_pollution"` \| `"homoglyph"` \| `"header_injection"` \| `"ldap_injection"` \| `"xpath_injection"` \| `"xml_injection"` \| `"template_injection"` \| `"file_inclusion"` \| `"ssrf"` \| `"formula_injection"` \| `"log_injection"` \| `"prompt_injection"` \| `"parameter_pollution"` \| `"credential_exposure"` \| `"jwt_tampering"` \| `"double_encoding"` \| `"resource_abuse"`

Defined in: [threats/types.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/types.ts#L46)

The closed set of weakness categories the engine recognizes.

Serves as the discriminant of [ThreatFinding](../interfaces/ThreatFinding) and drives the exhaustive
`switch` in `getThreatErrorMessage` — adding a variant here without a matching
`case` there is a compile error via `assertNever`.

Categories follow the OWASP Web Security Testing Guide's input-validation chapter
so findings map onto an established taxonomy rather than package-local names.
