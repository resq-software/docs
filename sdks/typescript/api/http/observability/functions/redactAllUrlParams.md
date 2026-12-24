# Function: redactAllUrlParams()

> **redactAllUrlParams**(`url`): `string`

Defined in: [packages/http/src/observability.ts:264](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L264)

Redact userinfo and **every** query-parameter value in a URL string, regardless
of parameter name.

Useful for operator-configured webhook or callback URLs where credentials may
live under an arbitrary parameter name.

## Parameters

### url

`string`

Raw URL or relative path.

## Returns

`string`

The URL string with all query values replaced by `REDACTED`.

## Example

```ts
redactAllUrlParams("https://hooks.example.com/cb?custom=secret&id=42");
// → "https://hooks.example.com/cb?custom=REDACTED&id=REDACTED"
```
