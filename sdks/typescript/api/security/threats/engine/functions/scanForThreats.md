# Function: scanForThreats()

> **scanForThreats**(`input`, `options?`): [`ThreatScanResult`](../interfaces/ThreatScanResult)

Defined in: [threats/engine.ts:230](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/engine.ts#L230)

Scan a value against the rules for its declared sinks.

Every applicable rule is evaluated against every applicable representation, so the
finding list may contain one rule more than once with different `variant` values.
Scoring collapses those — see [calculateThreatScore](../../scoring/functions/calculateThreatScore) — so an encoded payload
is not penalized twice merely for being encoded.

Non-string input (`null`, `undefined`, a number) is reported safe rather than
throwing: this is a detector, and rejecting the wrong *type* belongs to the
caller's schema layer.

## Parameters

### input

`string`

The candidate value.

### options?

[`ThreatScanOptions`](../interfaces/ThreatScanOptions) = `{}`

Contexts and tuning. See [ThreatScanOptions](../interfaces/ThreatScanOptions).

## Returns

[`ThreatScanResult`](../interfaces/ThreatScanResult)

A [ThreatScanResult](../interfaces/ThreatScanResult). Never throws.

## Example

**Scoping to the actual sink**

```ts
const bio = "I maintain build scripts under C:\\Windows\\System32";

scanForThreats(bio, { contexts: ["general_text"] }).verdict; // "allow"
scanForThreats(bio, { contexts: ["filesystem"] }).verdict;   // "review"
```
