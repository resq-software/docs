# Type Alias: SanitizedString

> **SanitizedString** = *typeof* `SanitizedStringSchema.Type`

Defined in: [sanitize.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L158)

A string carrying the [SanitizedStringSchema](../variables/SanitizedStringSchema) contract. The schema is
`S.String` alone, so decoding asserts only that the value is a string —
the actual escaping is applied separately by the sanitization helpers
(e.g. [escapeHtml](../functions/escapeHtml)). The type name signals intent, not a proof of
escaping.
