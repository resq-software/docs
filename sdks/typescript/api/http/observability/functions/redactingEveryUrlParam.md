# Function: redactingEveryUrlParam()

> **redactingEveryUrlParam**\<`A`, `E`, `R`\>(`effect`): `Effect`\<`A`, `E`, `R`\>

Defined in: [packages/http/src/observability.ts:279](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L279)

Provide `UrlParams.CurrentRedactedNames` matching every query parameter for
the duration of an Effect, ensuring every query value in outgoing requests,
spans, and errors is redacted.

## Type Parameters

### A

`A`

Effect success type.

### E

`E`

Effect error type.

### R

`R`

Effect environment requirements.

## Parameters

### effect

`Effect`\<`A`, `E`, `R`\>

The Effect to run with full query-parameter redaction enabled.

## Returns

`Effect`\<`A`, `E`, `R`\>

A new Effect with all URL query values redacted in telemetry and errors.
