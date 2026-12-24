# Function: containsXSSPatterns()

> **containsXSSPatterns**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:150](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L150)

Detect XSS payloads — script tags, inline event handlers, dangerous URI schemes,
markup sinks — in a value bound for an HTML context.

## Parameters

### input

`string`

String to scan. Truncated at 100 000 characters.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or a single finding of type `"xss"`.

## Remarks

Prototype-pollution patterns (`__proto__`, `constructor[`) no longer surface here.
They are a distinct weakness class with distinct controls and now report as
`prototype_pollution` — see [containsPrototypePollution](./containsPrototypePollution).

## Example

```ts
containsXSSPatterns(`<img src=x onerror="alert(1)">`);
// → [{ ruleId: "XSS-EVENT-HANDLER-001", type: "xss", severity: "high", … }]
```
