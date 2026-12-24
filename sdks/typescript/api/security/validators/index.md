# validators

## Interfaces

- [~~ThreatDetectionConfig~~](./interfaces/ThreatDetectionConfig)
- [ThreatDetectionResult](./interfaces/ThreatDetectionResult)
- [ThreatSummary](./interfaces/ThreatSummary)

## Variables

- [THREAT\_DETECTED\_MESSAGE](./variables/THREAT_DETECTED_MESSAGE)

## Functions

- [containsCommandInjection](./functions/containsCommandInjection)
- [containsHomoglyphs](./functions/containsHomoglyphs)
- [containsNoSQLInjection](./functions/containsNoSQLInjection)
- [containsPathTraversal](./functions/containsPathTraversal)
- [containsPrototypePollution](./functions/containsPrototypePollution)
- [containsSQLInjection](./functions/containsSQLInjection)
- [containsXSSPatterns](./functions/containsXSSPatterns)
- [~~detectThreatPatterns~~](./functions/detectThreatPatterns)
- [encodeJsonForScript](./functions/encodeJsonForScript)
- [encodeLogValue](./functions/encodeLogValue)
- [escapeCsvField](./functions/escapeCsvField)
- [escapeHtmlAttribute](./functions/escapeHtmlAttribute)
- [escapeHtmlText](./functions/escapeHtmlText)
- [getThreatErrorMessage](./functions/getThreatErrorMessage)
- [isSafeInput](./functions/isSafeInput)
- [~~normalizeUnicode~~](./functions/normalizeUnicode)
- [~~sanitizeForDisplay~~](./functions/sanitizeForDisplay)
- [toCsvRow](./functions/toCsvRow)
- [validatePersonName](./functions/validatePersonName)
- [validateSafeEmail](./functions/validateSafeEmail)
- [~~validateSafeName~~](./functions/validateSafeName)
- [validateSafeText](./functions/validateSafeText)

## References

### ThreatFinding

Re-exports [ThreatFinding](../threats/types/interfaces/ThreatFinding)

***

### ThreatType

Re-exports [ThreatType](../threats/types/type-aliases/ThreatType)
