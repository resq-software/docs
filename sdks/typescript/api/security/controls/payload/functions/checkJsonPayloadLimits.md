# Function: checkJsonPayloadLimits()

> **checkJsonPayloadLimits**(`text`, `limits?`): [`JsonPayloadReport`](../interfaces/JsonPayloadReport)

Defined in: [controls/payload.ts:127](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/payload.ts#L127)

Measure a JSON payload's structure without parsing it.

`JSON.parse` allocates the whole object graph before a caller can inspect anything, so
a body designed to exhaust memory has already succeeded by the time validation runs.
This is one linear pass over the *text*: it counts nesting, container sizes and string
lengths, and never builds a value.

Reporting rather than enforcing, deliberately. It returns what it measured and which
bounds were exceeded; the caller decides. Schema validation remains the real control
for shape — this only bounds the cost of getting there.

Malformed JSON is not diagnosed. The scanner is a bracket counter, so an invalid or
truncated payload yields whatever it measured before running out; use `JSON.parse` for
validity, once this has bounded the cost.

## Parameters

### text

`string`

The raw JSON text, before parsing.

### limits?

[`JsonPayloadLimits`](../interfaces/JsonPayloadLimits) = `{}`

See [JsonPayloadLimits](../interfaces/JsonPayloadLimits).

## Returns

[`JsonPayloadReport`](../interfaces/JsonPayloadReport)

The measured [JsonPayloadReport](../interfaces/JsonPayloadReport). Never throws.

## Example

```ts
const report = checkJsonPayloadLimits(await request.text());
if (!report.withinLimits) {
  return new Response(`Payload rejected: ${report.exceeded.join(", ")}`, { status: 413 });
}
```
